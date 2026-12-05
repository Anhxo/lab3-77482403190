# Tinh tay 13 x 11, W = 4

| cnt | mplier | mplier[0] | mcand | acc truoc | acc sau |
|-----|--------|-----------|-------|-----------|---------|
| 0 | 1011 | 1 | 0000 1101 | 0000 0000 | 0000 1101 |
| 1 | 0101 | 1 | 0001 1010 | 0000 1101 | 0010 0111 |
| 2 | 0010 | 0 | 0011 0100 | 0010 0111 | 0010 0111 |
| 3 | 0001 | 1 | 0110 1000 | 0010 0111 | 1000 1111 |

Ket qua p = 1000 1111 (143).

## Doi chieu make trace

Ca 4 dong tinh tay deu khop ket qua mo phong: acc sau lan luot la 0x0d, 0x27, 0x27 va 0x8f. Ket qua p = 143 (0x8f), bang 13 * 11.

## Tra loi cau hoi

- mcand can 2W bit vi no duoc dich trai sau moi vong. Voi W = 4, o vong 3 mcand = 104 (0110 1000), vuot qua gia tri toi da 15 cua 4 bit. Dung 8 bit de khong mat cac bit cao.
- cnt dem tu 0 den W - 1. Voi W = 4, cnt co 2 bit (0 den 3). Voi W = 16, cnt co 4 bit (0 den 15).
