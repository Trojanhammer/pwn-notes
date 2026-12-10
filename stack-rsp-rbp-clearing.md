# Stack Internals: `rsp`, `rbp` & Clearing — Notes

---

## 0. Cara Senang Ingat — Terbalik dari Dunia Real

```text
Dunia real:           Memory stack:

   [kotak C]          [ LOW ADDRESS ]  <- rsp (top of stack)
   [kotak B]          [kotak C]  <- masuk last
   [kotak A]          [kotak B]
   =========          [kotak A]  <- masuk dulu
   (lantai)           [ HIGH ADDRESS ]
```

Dunia real tambah kotak dari bawah ke atas. Memory stack = terbalik — tambah dari atas ke bawah (high ke low address). `rsp` selalu duduk kat paling bawah (low address) = kotak paling baru.

- `rbp` = penanda "mula dari sini" untuk function semasa — tapak tetap, tak bergerak
- `rsp` = "pintu keluar-masuk" stack — setiap `push` dan `pop` wajib melalui `rsp`, dan `rsp` bergerak naik/turun mengikutnya

---

## 1. Full Stack Layout — `rsp` vs `rbp`

```text
[ HIGH ADDRESS ]  (e.g. 0x7fffffffe100)
┌──────────────────────────────────────────────────────┐
│  Frame main() / caller()                             │  ← [rsp + 0x10], dll
├──────────────────────────────────────────────────────┤
│  Return Address (balik ke caller)                    │  ← [rbp + 0x08]
├──────────────────────────────────────────────────────┤
│  Saved rbp (rbp milik caller)                        │  ← rbp sekarang (STATIK)
├──────────────────────────────────────────────────────┤
│  Local Variable 1  (e.g. int a = 10)                 │  ← [rbp - 0x08]
│  Local Variable 2  (e.g. int b = 20)                 │  ← [rbp - 0x10]
│  ... (256 bytes dibuka oleh `sub rsp, 256`)          │
╠══════════════════════════════════════════════════════╣
│                     ← rsp sekarang (DINAMIK)         │
├──────────────────────────────────────────────────────┤
│  [rsp - 0x08]  bekas data function lama (STALE)      │
│  [rsp - 0x10]  bekas char flag[] lama (STALE)        │
└──────────────────────────────────────────────────────┘
[ LOW ADDRESS ]   (e.g. 0x7fffffffe000)
```

---

## 2. `rsp` — The Dynamic Pointer

`rsp` selalu duduk tepat kat **sempadan bawah** stack yang aktif. Dia bergerak setiap kali ada push/pop/call/ret.

| Operation | rsp movement | Description |
| :--- | :--- | :--- |
| `sub rsp, 256` | turun 256 | buka ruang baru untuk local vars |
| `push rax` | turun 8 | simpan register |
| `pop rax` | naik 8 | pulihkan register |
| `call func` | turun 8 | auto-push return address |
| `ret` | naik 8 | auto-pop return address |
| `[rsp + 8]` | **tak bergerak** | intai data kat atas (caller's data) |
| `[rsp - 8]` | **tak bergerak** | intai stale data bawah (function lama) |

Penting: `[rsp + N]` / `[rsp - N]` tu **baca sahaja** — rsp tak move langsung.

---

## 3. `rbp` — The Static Anchor

Kalau `rsp` tu marker yang sentiasa bergerak, `rbp` = **tiang penanda tetap** kat pangkal frame.

Sebab ada `rbp`: senang nak refer local variables guna offset tetap (`[rbp - 0x08]`) tanpa perlu tahu `rsp` kat mana sekarang — especially lepas `sub rsp, N` atau banyak push/pop.

### Standard Function Prologue/Epilogue

```asm
; === Prologue (masuk function) ===
push rbp          ; simpan rbp caller
mov rbp, rsp      ; set rbp baru kat sini
sub rsp, 0x20     ; buka ruang variables (rsp turun, rbp stay diam)

; === Badan function ===
mov [rbp - 0x08], rax   ; local var 1
mov [rbp - 0x10], rbx   ; local var 2

; === Epilogue (keluar function) ===
mov rsp, rbp      ; buang semua local vars sekaligus
pop rbp           ; pulihkan rbp caller
ret
```

Compiler modern kadang skip `rbp` dan guna `rsp`-relative addressing terus — tapi GCC default masih generate prologue ni.

---

## 4. Lazy Deletion — Kenapa Stale Data Wujud

Bila function `ret`, CPU **tak zero-out** memori tu. Dia cuma naikkan `rsp` semula dan tandakan ruang tu sebagai "boleh overwrite".

```text
Sebelum ret:               Selepas ret:
                           
[rsp - 0x10]  flag[]       [rsp - 0x18]  flag[]  ← shift naik 8
[rsp - 0x08]  secret       [rsp - 0x10]  secret  ← shift naik 8
[rsp + 0x00]  ret_addr     (gone — rsp naik 8, ret_addr consumed)
              ↑ rsp        [rsp + 0x00]  ← rsp baru
```

Sama konsep macam delete fail kat PC / quick format — OS cuma padam entry dalam index, data sebenar masih dalam storage sampai ada benda baru tindih. Sebab tu forensic tools boleh recover, dan CTF challenges boleh leak uninitialized variables.

---

## 5. Clearing Stack Frame — Dua Cara

Bila kena bersihkan stack sebelum pakai (elak leak stale data ke caller):

### Cara A — Manual Loop

```text
[ rsp + 256 ]  ← rcx (sempadan atas, penamat loop)
      ↑
      |  add rax, 8 each iteration
      |
[ rsp + 0x00 ] ← rax mula dari sini, isi 0 naik ke atas
```

```asm
sub rsp, 256
mov rax, rsp           ; pointer mula dari bawah (rsp)
lea rcx, [rsp + 256]   ; sempadan atas

zero_loop:
    mov qword ptr [rax], 0   ; tulis 0, 8 bytes sekaligus
    add rax, 8               ; gerak naik 8 bytes
    cmp rax, rcx             ; dah sampai sempadan?
    jne zero_loop

add rsp, 256
ret
```

### Cara B — `rep stosq` (Faster)

`rep stosq` = repeat store qword — auto-loop tulis `rax` ke `[rdi]`, `rcx` kali.

```asm
sub rsp, 256
mov rdi, rsp    ; rdi = alamat mula (wajib rdi untuk stosq)
xor rax, rax    ; rax = 0 (nilai nak tulis)
mov rcx, 32     ; rcx = counter (256 bytes / 8 bytes = 32 iterations)
rep stosq       ; tulis 0 sebanyak 32x, auto-increment rdi
add rsp, 256
ret
```

**Beza A vs B:**

| | Manual Loop | `rep stosq` |
| :--- | :--- | :--- |
| Code length | Panjang | 5 baris je |
| Speed | Standard | Optimized (CPU microcode) |
| Flexibility | Boleh letak logic dalam loop | Straight zero-fill sahaja |
| Readability | Lagi senang faham | Kena ingat wiring rdi/rax/rcx |

Compiler biasanya generate `rep stosq` untuk `memset(buf, 0, n)` — boleh nampak pattern ni dalam Ghidra.
