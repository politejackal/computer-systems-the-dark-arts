Memory is nothing but a long street of boxes. Each box has its own address, which is just its number on the street. And when a program needs to remember an address, it stores it in boxes too. Wait, not in one box, but in several boxes, because an address is long and does not fit in only one box! Now, these boxes are just bytes. So memory is a long street of bytes, and an address takes up 8 of them.

1. Every byte has an address, starting from 0, all the way up. Yes, the first address is 0, but you probably won't see it.
2. Addresses are long (8 bytes on x86-64), so they are written in hex.
3. Every single piece of data that is currently being used, including the code of running programs, videos and songs, lives in memory.
4. You can definitely have a value bigger than a byte, one which cannot fit in one box. This is done by storing the parts of that value in different bytes, one after another.

For example, here is an 8-byte value stored in memory, starting at address `0x4000`:

| Address | `0x4000` | `0x4001` | `0x4002` | `0x4003` | `0x4004` | `0x4005` | `0x4006` | `0x4007` |
|---|---|---|---|---|---|---|---|---|
| Byte | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |

It takes up 8 boxes, from `0x4000` to `0x4007`. We say the value is at `0x4000`, the address of its first byte. In which order the parts are stored is a story for later!

## Walk the street!

Run `/challenge/run`. It will show you a piece of memory, with the address of every byte, and ask you a few questions about it.
