# Reverse Engineering: Binary File Format — Notes

Bila reverse engineer binary yang parse fail, kena faham macam mana data disusun dalam fail tu (byte layout), pastu tiru struktur tu dalam Python untuk craft input yang betul.

---

## 1. Byte Layout — Tiada Padding

Fail binari susun data rapat-rapat, tiada ruang kosong antara fields:

```text
Offset:  0x00  0x01  0x02  0x03 | 0x04  0x05 | 0x06  0x07 | 0x08  0x09 | 0x0A ...
        +------------------------+------------+------------+------------+---------
Data:   |  'c'   'm'   '6'   'e' | 0x87  0x00 |   Width    |   Height   | Pixels
        +------------------------+------------+------------+------------+---------
        |<------ 4 Bytes ------->|<-- 2 B --->|<-- 2 B --->|<-- 2 B --->|
              Magic Number          Version       Width        Height
```

| Field | Offset | Size | Notes |
| :--- | :--- | :--- | :--- |
| Magic Number | 0x00 | 4 bytes | `char[4]` — baca char-by-char, order kekal asal |
| Version | 0x04 | 2 bytes | `uint16_t` — little-endian |
| Width | 0x06 | 2 bytes | `uint16_t` — little-endian |
| Height | 0x08 | 2 bytes | `uint16_t` — little-endian |
| Pixels | 0x0A | varies | ASCII chars atau RGB bytes |

---

## 2. Magic Number vs Version — Beza Cara Baca

**Magic Number** (`char[4]`) — semak satu char at a time, order kekal:
```text
Dalam fail: 63 6d 36 65  →  'c' 'm' '6' 'e'  ✓ (no reversal)
```

**Version** (`uint16_t`) — stored little-endian, baca sebagai nombor:
```text
Dalam fail: 87 00  →  uint16_t = 0x0087 = 135
```
Sebab tu dalam fail nampak `\x87\x00` tapi dalam kod compare `header.version != 0x87` — CPU dah auto-flip waktu load.

---

## 3. C Struct dengan `__attribute__((packed))`

Tanpa `packed`, compiler insert padding bytes antara fields untuk alignment. `packed` paksa compiler susun rapat-rapat, exactly macam dalam fail:

```c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>

struct cimg_header {
    char     magic_number[4];   // 4 bytes @ offset 0x00
    uint16_t version;           // 2 bytes @ offset 0x04
    uint16_t width;             // 2 bytes @ offset 0x06
    uint16_t height;            // 2 bytes @ offset 0x08
} __attribute__((packed));

int main(int argc, char **argv) {
    struct cimg_header header;

    read_exact(0, &header, sizeof(header), "ERROR: Failed to read header!", -1);

    // semak magic number char-by-char
    if (header.magic_number[0] != 'c' || header.magic_number[1] != 'm' ||
        header.magic_number[2] != '6' || header.magic_number[3] != 'e') {
        puts("ERROR: Invalid magic number!");
        exit(-1);
    }

    // semak version (CPU auto-handle little-endian)
    if (header.version != 0x87) {
        puts("ERROR: Invalid version!");
        exit(-1);
    }

    win();
    return 0;
}
```

---

## 4. Assembly → Python `struct.pack` Reference

Masa debug dalam GDB, nampak `cmp WORD PTR [rax], 0x87` — kena tahu saiz data tu untuk craft bytes yang betul dalam Python:

| GDB (`cmp`) | Size | C type | Python `struct.pack` | Contoh nilai `1` |
| :--- | :--- | :--- | :--- | :--- |
| `BYTE PTR` | 1 byte | `uint8_t` / `char` | `struct.pack("<B", 1)` | `b"\x01"` |
| `WORD PTR` | 2 bytes | `uint16_t` / `short` | `struct.pack("<H", 1)` | `b"\x01\x00"` |
| `DWORD PTR` | 4 bytes | `uint32_t` / `int` | `struct.pack("<I", 1)` | `b"\x01\x00\x00\x00"` |
| `QWORD PTR` | 8 bytes | `uint64_t` / `long` | `struct.pack("<Q", 1)` | `b"\x01\x00\x00\x00\x00\x00\x00\x00"` |

`<` = little-endian. Selalu letak `<` kecuali ada sebab specific nak big-endian (`>`).

### Kenapa `B`, `H`, `I`, `Q` — Bukan nama assembly?

`struct` module Python pakai nama jenis C, bukan nama assembly (`WORD`, `DWORD`):

| Format char | C type | Size | Kenapa huruf tu? |
| :--- | :--- | :--- | :--- |
| `B` | `unsigned char` | 1 byte | **B**yte |
| `H` | `unsigned short` | 2 bytes | s**H**ort — `S` dah reserved untuk `char[]` string |
| `I` | `unsigned int` | 4 bytes | unsigned **I**nt |
| `Q` | `unsigned long long` | 8 bytes | **Q**uad-word |

### Golden Rule — Teks vs Nombor

Tengok cara program compare data:

```text
Ada quotation mark  → teks/char  → tulis b"..." terus, no struct
Tiada quotation mark → nombor    → wajib struct.pack("<B/H/I/Q", value)
```

Contoh:
```python
# cmp al, 'c'  atau  == b"cm6e"  → ada quotation mark, teks, tulis terus
magic = b"cm6e"

# cmp eax, 0x4f  atau  == 79  → tiada quotation mark, nombor, kena pack
version = struct.pack("<H", 0x87)   # jangan tulis b"\x87" terus kalau >1 byte
```

---

## 5. Craft File dengan Python

Contoh buat `.cimg` file yang pass semua checks:

```python
import struct
import sys

magic   = b"cm6e"                    # char[4] — tulis terus, no packing needed
version = struct.pack("<H", 0x87)    # uint16_t little-endian
width   = struct.pack("<H", 10)      # uint16_t
height  = struct.pack("<H", 10)      # uint16_t
pixels  = b"#" * (10 * 10)          # 100 pixel chars

payload = magic + version + width + height + pixels
sys.stdout.buffer.write(payload)
```

```bash
python3 craft.py > input.cimg
./challenge < input.cimg
```

---

## 6. Quick Debug Flow

```text
1. Run binary in GDB, set breakpoint before read/parse
2. Look at cmp instructions:
   - cmp BYTE PTR  → 1 byte check
   - cmp WORD PTR  → 2 byte check (little-endian)
   - cmp DWORD PTR → 4 byte check (little-endian)
3. Note the expected value from cmp
4. Build payload byte-by-byte using struct.pack("<H/I/Q", value)
5. Magic numbers = raw bytes, no struct needed
```
