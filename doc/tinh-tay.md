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

## Quan sat waveform (W = 16)

Chay make sim, make wave va make trace A=3 B=32769 W=16.
Phep nhan thu 6: a = 0x0003, b = 0x8001.

| Moc thoi gian (ns) | Su kien |
|--------------------|---------|
| 925 | Canh len nhan yeu cau (req_valid = req_ready = 1); state chuyen IDLE sang CALC, acc = 0, cnt = 0 |
| 935 | Vong cnt = 0, mplier[0] = 1; acc = 0x00000003 |
| 945 - 1075 | Vong cnt = 1 den 14, mplier[0] = 0; acc giu nguyen 0x00000003 |
| 1085 | Vong cnt = 15, mplier[0] = 1, mcand = 0x00018000; acc = p = 0x00018003, state = DONE, resp_valid = 1 |
| 1095 | Nhan ket qua (resp_valid = resp_ready = 1); state ve IDLE |
| 1105 | Nhan yeu cau tiep theo; state sang CALC |

Doi chieu 16 canh len tinh toan trong dump.vcd voi make trace: cnt tu 0 den 15, mcand dich trai, mplier dich phai va acc chi thay doi o vong 0 va 15. Ca 16 vong khop mo hinh; p = 0x00018003 = 98307.

- Chu ky clk: 10 ns.
- Latency tu canh nhan yeu cau den khi resp_valid len 1: 1085 - 925 = 160 ns = 16 chu ky.
- Khoang cach giua hai lan nhan yeu cau (resp_ready luon bang 1): 1105 - 925 = 180 ns = 18 chu ky. Throughput: 1 phep nhan/18 chu ky.
- Hai chu ky them danh cho tra ket qua va nhan yeu cau moi. Neu resp_ready = 0 thi DONE giu nguyen ket qua cho den khi ben nhan san sang.
