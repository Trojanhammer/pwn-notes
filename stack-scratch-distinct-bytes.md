# Stack Scratch Frame: Counting Distinct Bytes — Notes

Classic CTF pattern — guna stack sebagai lookup table 256-slot untuk count unique bytes dalam array.

---

## 1. Problem

`solve(rdi, rsi)` terima:
- `rdi` = pointer ke byte array input (e.g. `[0x02, 0x05, 0x02]`)
- `rsi` = panjang array (e.g. `3`)

Return dalam `rax`: berapa banyak **nilai unik** dalam array tu (e.g. `2` — sebab `0x02` repeat).

---

## 2. The Trick — Stack as "Attendance Sheet"

Buka 256-byte frame dalam stack. Setiap slot = satu possible byte value (`0x00` sampai `0xFF`). Kalau byte tu wujud dalam input, tandakan slot tu `1`.

```text
INPUT ARRAY (rdi)              STACK FRAME (rsp, 256 bytes)
panjang = rsi = 3              "Attendance Sheet"

┌──────┬──────┬──────┐         ┌───────────────────────────────┐
│ [0]  │ [1]  │ [2]  │         │ [rsp + 0]   = 0               │
│ 0x02 │ 0x05 │ 0x02 │         │ [rsp + 1]   = 0               │
└──────┴──────┴──────┘         │ [rsp + 2]   = 1  ← ditanda!   │
   │      │      │             │ [rsp + 3]   = 0               │
   │      │      └──────────── │ [rsp + 2]   = 1  (tetap 1)    │
   │      └─────────────────── │ [rsp + 5]   = 1  ← ditanda!   │
   └──────────────────────────▶│    ...      = 0               │
                               │ [rsp + 255] = 0               │
                               └───────────────────────────────┘
```

**3 step:**
1. **Clear** — zero-out semua 256 slots (stack ada stale data)
2. **Scan** — baca tiap byte dari `rdi`, guna nilainya sebagai index, set `[rsp + byte] = 1`
3. **Count** — loop 0–255, tambah semua slots masuk `rax`

---

## 3. Stack Layout Semasa `solve` Run

```text
Alamat Tinggi
┌───────────────────────────────────────┐
│  Frame caller()                       │
├───────────────────────────────────────┤
│  Return Address (balik ke caller)     │  ← [rsp + 256] sebelum sub rsp
╠═══════════════════════════════════════╣
│  [rsp + 255]                          │
│       ...    (256-byte lookup table)  │  ← sub rsp, 256
│  [rsp + 0]                            │  ← rsp sekarang
╠═══════════════════════════════════════╣
Alamat Rendah
```

Kena `add rsp, 256` sebelum `ret` — kalau lupa, CPU baca sampah sebagai return address dan crash.

---

## 4. Full Assembly

```asm
.intel_syntax noprefix
.global solve

solve:
    sub rsp, 256                    ; buka 256-byte scratch frame

    ; --- LOOP 1: CLEAR TABLE ---
    mov rcx, rsp                    ; start dari bawah
    lea rax, [rsp + 256]            ; penamat kat atas
clear_loop:
    mov qword ptr [rcx], 0          ; zero-out 8 bytes sekaligus
    add rcx, 8
    cmp rax, rcx
    jne clear_loop

    ; --- LOOP 2: SCAN INPUT & TANDA ---
    mov rcx, 0                      ; i = 0
scan_loop:
    cmp rcx, rsi                    ; i >= length?
    jge done_scan
    movzx rdx, byte ptr [rdi + rcx] ; ambil 1 byte (zero-extend ke 64-bit)
    mov byte ptr [rsp + rdx], 1     ; tanda slot tu = 1
    inc rcx
    jmp scan_loop
done_scan:

    ; --- LOOP 3: COUNT DISTINCT ---
    mov rax, 0                      ; jawapan
    mov rcx, 0                      ; i = 0
count_loop:
    movzx rdx, byte ptr [rsp + rcx] ; baca slot (0 atau 1)
    add rax, rdx                    ; +0 atau +1
    inc rcx
    cmp rcx, 256
    jne count_loop

    add rsp, 256                    ; tutup frame
    ret                             ; rax = bilangan distinct bytes
```

---

## 5. Key Details

### `movzx` — Wajib Bila Load `byte ptr` ke 64-bit Register

```asm
movzx rdx, byte ptr [rdi + rcx]   ; rdx = 0x0000000000000002  ✓
mov   rdx, byte ptr [rdi + rcx]   ; ERROR — tak boleh mov byte→64-bit terus
```

`movzx` = move with zero-extend. Tanpa ni, 56 bits atas dalam `rdx` kekal garbage dari operasi sebelum — boleh dapat index luar 0–255 dan crash.

### Kenapa 8-byte Clear (`qword ptr`) bukan 1-byte?

```text
1-byte clear: 256 iterations
8-byte clear:  32 iterations  ← 8x laju
```

256 bytes / 8 bytes per qword = 32 iterations je. Same result, lagi efficient.

### Urutan Penting — Frame Mesti Terbuka Sepanjang Loops 2 & 3

```text
sub rsp, 256   ← buka frame
   loop 1 (clear)         guna [rsp + ...]
   loop 2 (scan)          guna [rsp + rdx]
   loop 3 (count)         guna [rsp + rcx]
add rsp, 256   ← tutup frame, BARU boleh ret
ret
```

Kalau `add rsp, 256` terlalu awal, `[rsp + rdx]` dalam loop 2/3 akan refer ke frame caller — corrupt data orang lain.

---

## 6. Quick Reference

```text
Pattern: Stack sebagai lookup table
  sub rsp, 256          → buka 256-slot table
  [rsp + byte_value]    → slot untuk nilai tu
  mov byte ptr [...], 1 → tanda "pernah nampak"
  movzx rdx, byte ptr   → wajib bila load byte ke 64-bit
  add rsp, 256          → tutup sebelum ret

Use case lain: frequency count (ganti `1` dengan `inc byte ptr [rsp+rdx]`)
```
