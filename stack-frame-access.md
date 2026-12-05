# Stack Frame Access — Notes

Bila function tengah run, stack bukan cuma milik dia — data caller ada kat atas, dan sisa data function lama ada kat bawah. Knowing both directions = boleh intai frame orang lain atau kutip stale data.

---

## 1. Stack Direction — Rule Asas

Stack **tumbuh ke bawah** (arah alamat rendah):

| Operation | Effect on `rsp` | Description |
| :--- | :--- | :--- |
| `push` | `rsp - 8` | Tolak data masuk, rsp turun |
| `pop` | `rsp + 8` | Ambil data keluar, rsp naik |
| `call` | `rsp - 8` | Auto-push return address |
| `ret` | `rsp + 8` | Auto-pop return address |

**Baca data berdasarkan arah:**
- `[rsp + offset]` → intai **ke atas** = frame caller (data yang masih aktif)
- `[rsp - offset]` → intai **ke bawah** = frame function lama (stale data, belum dipadam)

---

## 2. Full Stack Layout

```text
Alamat Tinggi (Start Program)
┌───────────────────────────────────────────────────────┐
│  [rsp + 0x118]  Local variables milik main()          │
├───────────────────────────────────────────────────────┤
│  [rsp + 0x110]  Return address → balik ke main        │
├───────────────────────────────────────────────────────┤
│  [rsp + 0x40]   char flag[]    ← caller's frame       │
│  [rsp + 0x08]   Local vars lain milik caller          │
├───────────────────────────────────────────────────────┤
│  [rsp + 0x00]   Return address → balik ke caller      │
│                 ← rsp sekarang (current function)     │
╠═══════════════════════════════════════════════════════╣
│  [rsp - 0x08]   Bekas return address (function lama)  │
│  [rsp - 0x10]   Bekas secret 8-byte (stale)           │
│       ...                                             │
│  [rsp - 0x88]   Bekas buffer flag (stale string)      │
└───────────────────────────────────────────────────────┘
Alamat Rendah (RAM kosong / sisa)
```

CPU **tak padam** RAM bila function `ret` — data lama masih duduk kat situ sampai ada function lain overwrite.

---

## 3. Level A — Reaching Into Caller's Frame (`[rsp + offset]`)

**Situasi:** `caller()` simpan flag dalam local var dia kat `[rsp + 0x40]`, pastu dia `call solve()`.

Dari dalam `solve`, `rsp` dah turun — tapi flag caller masih ada kat `[rsp + 0x40]` (relative to solve's rsp).

```asm
.intel_syntax noprefix
.global solve

solve:
    lea rsi, [rsp + 0x40]   ; alamat flag dalam caller's frame (guna lea, bukan mov!)
    mov rdi, 1              ; stdout
    mov rdx, 128            ; bytes nak print
    mov rax, 1              ; sys_write
    syscall
    ret
```

**Kenapa `lea` bukan `mov`?**
- `lea rsi, [rsp + 0x40]` → rsi = **address** kat offset tu
- `mov rsi, [rsp + 0x40]` → rsi = **value** (8 bytes) yang duduk kat situ

`sys_write` nak pointer ke data, bukan data tu sendiri — so kena `lea`.

---

## 4. Level B — Loading Stale 8-byte (`[rsp - offset]`)

**Situasi:** `solve(load_secret)` dapat function pointer dalam `rdi`. Function tu letak secret 8-byte dalam stack dia, pastu `ret`. RAM tak bersih — data tu masih ada kat `[rsp - 0x10]`.

```asm
.intel_syntax noprefix
.global solve

solve:
    call rdi                         ; call load_secret — dia letak secret dalam stack dia
    mov rax, qword ptr [rsp - 0x10]  ; kutip 8-byte stale dari bawah rsp
    ret                              ; rax auto jadi return value
```

**Kenapa `[rsp - 0x10]` dan bukan `-0x08`?**

Bila `load_secret` `ret`, dia pop return address dulu (`rsp + 8`). Jadi stack dia shift naik sikit — secret yang dia letak sebelum ret dah ada kat `-0x10` relative to current rsp.

---

## 5. Level C — Stealing Stale String Buffer (`[rsp - offset]`)

**Situasi:** Sama macam Level B tapi function yang di-call baca seluruh string `/flag` masuk dalam buffer kat stack dia sebelum `ret`.

```asm
.intel_syntax noprefix
.global solve

solve:
    call rdi                  ; call function yang baca flag ke dalam stack dia
    lea rsi, [rsp - 0x88]     ; ambil alamat buffer flag yang tertinggal
    mov rdi, 1                ; stdout
    mov rdx, 128              ; bytes nak print
    mov rax, 1                ; sys_write
    syscall
    ret
```

Offset `-0x88` tu specific to challenge — kena tengok assembly function tu dalam Ghidra untuk tau exactly berapa besar buffer dia allocated.

---

## 6. Quick Reference — `lea` vs `mov` untuk Stack Access

```text
Goal                              Instruction
─────────────────────────────────────────────────────
Ambil VALUE (8 bytes) dari stack  mov rax, [rsp + 0x40]
Ambil ADDRESS sesuatu di stack    lea rsi, [rsp + 0x40]
Print string dari stack           lea rsi → sys_write (rsi = pointer)
Return 8-byte value               mov rax → ret
```

---

## 7. Stack After `ret` — Kenapa Data Masih Ada?

```text
Sebelum ret:          Selepas ret:
                      
[rsp - 0x08] secret   [rsp - 0x10] secret  ← shift naik 8
[rsp + 0x00] ret_addr [rsp + 0x00] (old ret_addr, now gone)
                      ← rsp naik 8 sebab ret pop ret_addr
```

`ret` = `pop rip` — rsp naik 8, tapi `secret` yang ada sebelum tu dah jadi `[rsp - 0x10]`. CPU tak zero-out memori tu, so kutip je terus.
