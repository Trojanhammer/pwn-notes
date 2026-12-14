# Stack Frame & Buffer Overflow — Notes

---

## 1. Core Registers

| Register | Role |
| :--- | :--- |
| `rip` | Instruction Pointer — next instruction CPU nak execute (dari `.text`) |
| `rsp` | Stack Pointer — puncak stack (low address). Bergerak setiap push/pop/call/ret |
| `rbp` | Base Pointer — lantai frame semasa. Diam sebagai titik rujukan untuk local vars |

**Arah penting:**
- Stack membesar ke atas → `low address` (nilai makin kecil)
- Input buffer tulis ke bawah → `high address` (makin besar, melimpah ke arah `rbp` & return address)

---

## 2. Full Stack Layout

```text
▲  LOW ADDRESS — puncak stack (siling)
│
│  0x0f68 | [ ... ruang kosong ...          ]  ← rsp (lepas sub rsp, 0x50)
│  0x0f78 | [ input[0]                      ]  ← [rbp - 0x40] (mula read() tulis sini)
│          | [   │                          ]
│          | [   ▼ input tulis ke bawah     ]
│  0x0fa8 | [ win_variable (4B) + pad (4B)  ]  ← [rbp - 0x10]
│  0x0fb0 | [ Stack Canary (8B)             ]  ← [rbp - 0x08]  (LSB selalu 0x00)
│  --------┼----------------------------------  ← garisan lantai frame
│  0x0fb8 | [ Saved RBP (8B)               ]  ← [rbp + 0x00]  (push rbp masa prologue)
│  0x0fc0 | [ Return Address / RIP (8B)    ]  ← [rbp + 0x08]  (push oleh call)
│          | [ frame main() & _start       ]
│  0x0fe8 | [ argc                         ]
│  0x0ff0 | [ argv                         ]
│  0x1000 | [ envp                         ]  ← OS setup sebelum _start
│
▼  HIGH ADDRESS — pangkal stack (lantai asal)
```

---

## 3. Stack Lifecycle Step-by-Step

**1. Before `_start` (Kernel setup):**
OS letak `envp`, `argv`, `argc` kat high address, set `rsp` tepat kat atas `argc`.

**2. `call func` (function call):**
CPU auto buat `push rip` — simpan return address (next instruction dalam caller) ke stack. `rsp` turun 8.

**3. Function prologue (masuk function):**
```asm
push rbp          ; simpan rbp lama
mov rbp, rsp      ; set lantai frame baru
sub rsp, 0x50     ; buka ruang local variables (rsp naik ke low address)
```

**4. Input & overflow (`read` / `gets`):**
Data ditulis dari `[rbp - 0x40]` ke bawah (high address). Kalau takde had panjang, boleh melanggar `win_variable` → `canary` → `saved rbp` → `return address`.

**5. Function epilogue (keluar function):**
```asm
leave    ; = mov rsp, rbp  +  pop rbp  (buang local vars, pulih rbp lama)
ret      ; = pop rip  (ambil return address, lompat ke sana)
```

---

## 4. Buffer Overflow — Offset Calculation

Cari offset buffer input ke target variable dalam GDB:

```text
(gdb) disas challenge       # tengok [rbp - X] untuk buffer (rsi) dan target var
(gdb) p 0x40 - 0x10        # offset = beza dua offsets tu (= 48 bytes)
```

Contoh layout:
```text
[rbp - 0x40]  ← input buffer mula di sini
[rbp - 0x10]  ← win_variable duduk di sini

offset = 0x40 - 0x10 = 0x30 = 48 bytes
→ tulis 48 bytes padding, lepas tu nilai yang nak overwrite
```

---

## 5. Important Mechanics

### Padding & Alignment

CPU 64-bit baca RAM dalam blok 4 bytes atau 8 bytes. Compiler insert padding supaya variables duduk kat aligned address:

```text
char input[32]  → tamat kat [rbp - 0x26]
                   compiler tambah 2 bytes padding
int win_var     → mula kat [rbp - 0x24]  (aligned to 4 bytes)
```

Urutan variables dalam `.c` source tak tentukan order kat stack — selalu semak `[rbp - 0x...]` dalam assembly.

### Stack Canary

8-byte random value antara local vars dan saved rbp. LSB selalu `0x00` (halang leak melalui string functions yang berhenti kat null byte).

Kalau tertimpa semasa overflow → program crash dengan `*** stack smashing detected ***` sebelum `ret` sempat jalan.

```text
[rbp - 0x08]  ← canary (kena tepat sama, tak boleh ubah)
[rbp + 0x00]  ← saved rbp
[rbp + 0x08]  ← return address  ← target overflow
```

### Little-Endian & `\n`

- **LSB** = Least Significant Byte — byte paling kecil nilainya (hujung kanan nombor)
- **MSB** = Most Significant Byte — byte paling besar nilainya (hujung kiri nombor)
- x86-64 simpan bytes terbalik dalam register — LSB kat alamat terendah
- `\n` (Enter) = `0x0a` = 1 byte — kira sebagai input, boleh melimpah masuk ke variable sebelah kalau hantar tepat kat sempadan offset

---

## 6. Function Arguments (sebelum `call`)

```text
rdi (edi)  → arg 1
rsi        → arg 2  (dalam read() = alamat buffer)
rdx (edx)  → arg 3  (dalam read() = max bytes)
```

Semak dalam GDB sebelum `call read@plt`:
```text
(gdb) info registers rdi rsi rdx
```

---

## 7. Quick Exploit Workflow

```bash
# 1. analyse binary
gdb /challenge/target
(gdb) disas challenge       # cari offsets

# 2. calculate offset
(gdb) p 0x40 - 0x10        # = 48 bytes

# 3. test overflow
python3 -c 'import sys; sys.stdout.buffer.write(b"A" * 48 + b"\x01\x00\x00\x00")' \
  | /challenge/target

# 4. one-liner kalau target cuma nak nilai tertentu
python3 -c 'print("A" * 49)' | /challenge/target
```

**Kenapa `sys.stdout.buffer.write` bukan `print`?**
`print` auto-append `\n` dan encode as text. `buffer.write` hantar raw bytes terus — penting bila payload ada null bytes atau nilai non-printable.
