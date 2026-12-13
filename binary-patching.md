# ELF Binary Patching — Notes

Modify binary terus kat disk untuk tukar behaviour program — tanpa source code.

---

## 1. Core Concepts

**ELF file = raw hex bytes.** Takde magic, takde encryption — boleh open dengan hex editor dan tukar terus.

**Jangan delete bytes** — kalau padam, semua memory address selepasnya lari dan program crash. Selalu **overwrite** bytes sedia ada supaya saiz fail kekal sama.

**`NOP` (0x90)** — "No Operation". CPU baca, tak buat apa-apa, terus ke next instruction. Guna untuk matikan check atau jump yang tak diingini.

**Workflow untuk system binaries** (macam `/challenge/`):
- Milik root, read-only — tak boleh edit terus
- Copy ke home directory dulu, edit sana, `chmod +x`, run

---

## 2. Inspect Binary

Dalam GDB:

```text
disas main                    # tengok assembly main
disas /r main                 # assembly + raw hex bytes sekaligus
x/15i 0x401150                # 15 instructions dari address specific
x/24xb 0x401150               # 24 raw hex bytes dari address tu
info functions                # list semua function names + addresses
```

Cari pattern specific dalam binary:

```bash
xxd target | grep "83 f8"     # cari cmp eax, N
```

---

## 3. Python Patch Template

```python
data = bytearray(open("original", "rb").read())

# patch kat offset specific
data[0x1234] = 0x90

# atau cari pattern dulu
pos = data.find(b"\x83\xf8\x01")   # cari bytes tu
data[pos + 2] = 0x05               # tukar byte ke-3 dalam pattern tu

open("patched", "wb").write(data)
```

`rb`/`wb` = read/write binary — elak Python parse machine code sebagai UTF-8.
`bytearray` = mutable, boleh edit ikut index. `bytes` biasa = read-only.

---

## 4. Scenario A — Tukar Nilai Comparison

`if (x == 1)` → nak buat `if (x == 5)`:

```text
401156:   83 f8 01    cmp eax, 0x1
401159:   75 12       jne 40116d <fail>
```

Patch: tukar `0x01` (immediate value dalam `cmp`) jadi `0x05`:

```python
pos = data.find(b"\x83\xf8\x01")
data[pos + 2] = 0x05    # byte ke-3 = nilai comparison
```

---

## 5. Scenario B — NOP-kan Conditional Jump

Bypass check sepenuhnya — terus jalan tanpa check:

```text
401180:   85 c0       test eax, eax
401182:   74 1a       je 40119e <access_denied>
401184:   e8 47 ...   call <grant_access>
```

Patch: `je` (`74 1a`) → dua NOP (`90 90`):

```python
pos = data.find(b"\x74\x1a")
data[pos]     = 0x90
data[pos + 1] = 0x90
```

Lepas patch, execution tak lompat ke `access_denied` — terus masuk `grant_access`.

---

## 6. Scenario C — Balikkan Jump Logic

Tukar `je` ↔ `jne` (flip condition):

```text
401204:   39 d8   cmp eax, ebx
401206:   74 0e   je 401216 <win>
```

Patch: tukar opcode `0x74` (`je`) → `0x75` (`jne`), offset `0x0e` kekal:

```python
pos = data.find(b"\x74\x0e")
data[pos] = 0x75    # je → jne
```

Common jump opcode pairs:

| Original | Opcode | Flip to | Opcode |
| :--- | :--- | :--- | :--- |
| `je` | `0x74` | `jne` | `0x75` |
| `jne` | `0x75` | `je` | `0x74` |
| `jl` | `0x7c` | `jge` | `0x7d` |
| `jg` | `0x7f` | `jle` | `0x7e` |
| `jz` | `0x74` | `jnz` | `0x75` |

---

## 7. Scenario D — Tukar Hardcoded String

String dalam `.rodata` section — boleh patch direct:

```text
402004:   4f 4c 44 5f 4b 45 59 00    "OLD_KEY\0"
```

Patch: replace dengan string sama panjang:

```python
data = data.replace(b"OLD_KEY", b"NEW_KEY")   # sama panjang = OK
```

Jangan replace dengan string lagi panjang — overflow ke bytes sebelah, corrupt data lain.

---

## 8. Full Workflow

```bash
# 1. copy binary
cp /challenge/program ~/patched

# 2. inspect dalam gdb
gdb ~/patched
# (gdb) disas /r main

# 3. tulis patch script
nano patch.py

# 4. run patch
python3 patch.py

# 5. bagi permission
chmod +x ~/patched

# 6. test
~/patched
```

---

## 9. `.find()` Gotcha — Pattern Tak Unique

Kalau `data.find(b"\x74\x0e")` jumpa lebih dari satu tempat, patch tempat salah:

```python
# check berapa kali pattern wujud
import sys
pattern = b"\x74\x0e"
positions = [i for i in range(len(data)) if data[i:i+len(pattern)] == pattern]
print(positions)   # kalau lebih satu, kena cari context lebih panjang
```

Fix: guna context lebih panjang untuk `.find()`:
```python
pos = data.find(b"\x39\xd8\x74\x0e")   # cmp + je together = more unique
data[pos + 2] = 0x75                    # offset 2 = je byte
```
