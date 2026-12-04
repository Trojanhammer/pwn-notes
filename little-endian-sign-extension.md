# Little-Endian & Sign Extension — Notes

## 1. What is Little-Endian?

Simple rule: **dalam RAM, bytes selalu tersusun normal** (low address → high address). Little-endian only "happen" bila CPU **angkut** multi-byte value dari RAM masuk register — CPU flip byte order semasa loading.

```text
TULIS KE RAM (byte-by-byte):        BACA DARI RAM KE REGISTER:

mov BYTE PTR [rsp],   0x41          mov eax, [rsp]
mov BYTE PTR [rsp+1], 0x42
mov BYTE PTR [rsp+2], 0x43               ┌───────────────┐
mov BYTE PTR [rsp+3], 0x44               │  0x44434241   │  ← eax
                                         └───────────────┘
RAM: 41 42 43 44  ← normal order           reversed!
     'A''B''C''D'
```

RAM susun biasa je — `A` dulu, `D` last. Tapi bila CPU load 4 bytes masuk `eax` sekaligus, dia treat byte kat **address terendah** (`0x41`) sebagai **least significant** — so dalam register nampak `0x44434241`.

### RAM vs CPU Register — The Golden Rule

Byte order dalam RAM selalu **terbalik** berbanding dalam register:

```text
   IN RAM (4 adjacent memory slots)       IN CPU REGISTER `eax`
  ┌──────┬──────┬──────┬──────┐           ┌────────────────────┐
  │ 0x41 │ 0x42 │ 0x43 │ 0x44 │  ◄═════►  │     0x44434241     │
  └──────┴──────┴──────┴──────┘           └────────────────────┘
   [+0]   [+1]   [+2]   [+3]
    'A'    'B'    'C'    'D'                      "DCBA"
```

**Strings in RAM** — stored byte-by-byte, so `41 42 43 44` = "ABCD" readable. `write` syscall baca terus dari RAM = print betul, no reversal.

**Numbers in registers** — bila `mov eax, [rdi]` load 4 bytes dari RAM, hasilnya `0x44434241` dalam register — highest address byte (`0x44`) duduk kat kiri.

### Stack (`rsp`) — Tetap Normal Order

`rsp` point ke stack memory — bila tulis byte-by-byte guna `BYTE PTR [rsp+N]`, bytes tersusun **normal** dalam RAM (sama macam string), bukan reversed:

```text
mov BYTE PTR [rsp],   0x2f   ; '/'   → [rsp+0] = 2f
mov BYTE PTR [rsp+1], 0x66   ; 'f'   → [rsp+1] = 66
mov BYTE PTR [rsp+2], 0x6c   ; 'l'   → [rsp+2] = 6c
mov BYTE PTR [rsp+3], 0x61   ; 'a'   → [rsp+3] = 61
mov BYTE PTR [rsp+4], 0x67   ; 'g'   → [rsp+4] = 67

RAM: 2f 66 6c 61 67 → "/flag" ← readable, normal order
```

Reversal only happen kalau load semua bytes sekaligus ke register (`mov rax, [rsp]`). Kalau tulis/baca byte-by-byte, order kekal normal.

---

## 2. Reading Hex in `movabs` / Ghidra

Bila reverse engineer binary dan jumpa pattern macam ni:

```asm
movabs rbx, 0x4e6f6d7541523952   # 8-byte constant loaded into rbx
mov    rax, QWORD PTR [rdi]      # load first 8 bytes of input from RAM
cmp    rax, rbx                  # compare
```

**Shortcut: baca 2 hex digits dari kanan ke kiri:**

```text
0x48 65 6c 6c 6f 57 6f 72
                          ↑ start dari sini

72 → 'r'
6f → 'o'
57 → 'W'
6f → 'o'
6c → 'l'
6c → 'l'
65 → 'e'
48 → 'H'

result: "roWolleH"  ← "HelloWor" reversed
```

**Contrast dengan BYTE PTR writes** — bila tulis byte-by-byte ke RAM, order kekal normal:

```asm
mov BYTE PTR [rsp],   0x2f   # '/'
mov BYTE PTR [rsp+1], 0x66   # 'f'
mov BYTE PTR [rsp+2], 0x6c   # 'l'
mov BYTE PTR [rsp+3], 0x61   # 'a'
mov BYTE PTR [rsp+4], 0x67   # 'g'
# RAM: 2f 66 6c 61 67 → "/flag" ← readable, no reversal
```

---

## 3. Sign Extension (`movsx` & `movsxd`)

Dalam signed integers (Two's Complement), **leftmost bit = sign bit**:
* `0` kat kiri → positive (`0x05` = `0000 0101` = +5)
* `1` kat kiri → negative (`0xfb` = `1111 1011` = -5)

Bila copy signed value kecil masuk 64-bit register, kena **extend sign bit ke semua ruang kosong** kat kiri supaya negative value kekal negative:

```text
0xfb dalam 8-bit:   1111 1011  = -5
extend ke 64-bit:   1111 1111 1111 1111 ... 1111 1011  = still -5 ✓

kalau guna mov biasa (zero-extend):
0xfb extend ke 64-bit:   0000 0000 ... 1111 1011  = +251  ← wrong!
```

| Instruction | Full Name | Source → Dest | Contoh |
| :--- | :--- | :--- | :--- |
| `movsx` | Move with Sign-Extension | 8-bit / 16-bit → 16/32/64-bit | `movsx rax, BYTE PTR [rdi]` → `0xfb` jadi `0xfffffffffffffffb` = -5 |
| `movsxd` | Move with Sign-Extension Doubleword | 32-bit → 64-bit | `movsxd rax, DWORD PTR [rdi]` → `0xffffffff` jadi `0xffffffffffffffff` = -1 |

```asm
# contoh: load signed byte dari memory, compare dengan -5
movsx rax, BYTE PTR [rdi]   # rax = 0xfffffffffffffffb  (-5, properly extended)
cmp   rax, -5               # compare betul
je    match
```

---

## 4. Quick Reference

```text
Little-endian summary:
  RAM:      41 42 43 44  → "ABCD" (low address first)
  Register: 0x44434241  → reversed (high byte on left)

Sign extension:
  movsx  → 8/16-bit signed → bigger register
  movsxd → 32-bit signed   → 64-bit register
  mov    → always zero-extends (unsigned behaviour)

.so reminder:
  always end function with ret — kalau takde, CPU terlajak ke
  unmapped memory → SIGSEGV / status -11
```
