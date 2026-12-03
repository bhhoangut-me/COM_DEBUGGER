# COM DEBUGGER — Bo gỡ lỗi UART / RS-485 hai kênh dùng Raspberry Pi Pico

![Altium Designer](https://img.shields.io/badge/Altium%20Designer-24.1-A5915F)
![Layers](https://img.shields.io/badge/PCB-2%20l%E1%BB%9Bp-2E7D32)
![DRC](https://img.shields.io/badge/DRC-0%20vi%20ph%E1%BA%A1m-2E7D32)
![Revision](https://img.shields.io/badge/Revision-FabRev%20(02%2F12%2F2026)-1565C0)

**COM DEBUGGER** là bo giao tiếp nối tiếp hai kênh, dùng **Raspberry Pi Pico (RP2040)** làm vi điều khiển. Mỗi kênh có thể làm việc ở **UART mức TTL 3,3 V** hoặc ở **RS-485 bán song công**. Chế độ của từng kênh được chọn bằng jumper. Bo có màn hình **OLED 0,96" (I²C)**, ba nút nhấn và hai LED trạng thái để thao tác và hiển thị ngay trên bo. Nguồn lấy từ cổng **USB-C 5 V**, có cầu chì tự phục hồi và công tắc nguồn.

Repository này chứa toàn bộ thiết kế phần cứng trên Altium Designer: project, schematic, thư viện footprint, layout PCB và bộ file gia công (Gerber RS-274X và NC Drill).

> Thiết kế: **Bùi Huy Hoàng**. Silkscreen trên bo ghi *Author: Bui Huy Hoang*.

---

## Mục lục

1. [Tính năng chính](#tính-năng-chính)
2. [Thông số kỹ thuật](#thông-số-kỹ-thuật)
3. [Cấu trúc thư mục](#cấu-trúc-thư-mục)
4. [Sơ đồ khối](#sơ-đồ-khối)
5. [Khối nguồn](#khối-nguồn)
6. [Phân bổ chân Raspberry Pi Pico](#phân-bổ-chân-raspberry-pi-pico)
7. [Đầu nối, jumper và test point](#đầu-nối-jumper-và-test-point)
8. [Danh sách linh kiện (BOM)](#danh-sách-linh-kiện-bom)
9. [Thông số PCB](#thông-số-pcb)
10. [Kiểm tra luật thiết kế (DRC)](#kiểm-tra-luật-thiết-kế-drc)
11. [Hướng dẫn mở project](#hướng-dẫn-mở-project)
12. [Hướng dẫn đặt gia công](#hướng-dẫn-đặt-gia-công)
13. [Lưu ý trước khi sản xuất](#lưu-ý-trước-khi-sản-xuất)
14. [Lịch sử phiên bản](#lịch-sử-phiên-bản)

---

## Tính năng chính

- **Hai kênh nối tiếp độc lập (A và B).** Kênh A dùng UART0, kênh B dùng UART1 của RP2040.
- **Mỗi kênh có hai cổng vật lý:**
  - UART TTL 3,3 V qua đầu nối JST-XH 3 chân (TX, RX, GND). Mỗi đường có điện trở nối tiếp 100 Ω để bảo vệ.
  - RS-485 qua transceiver **SP3485EN** (3,3 V, tối đa 10 Mbps), nối ra cọc vít 5,0 mm (A, B, GND).
- **Chọn chế độ bằng jumper** (J10 cho kênh A, J12 cho kênh B): cắm vị trí 1-2 để dùng UART, vị trí 3-4 để dùng RS-485.
- **Điện trở kết thúc 120 Ω** cho từng đường RS-485, bật hoặc tắt bằng jumper (J3, J8).
- **Phân cực fail-safe** cho bus RS-485: A kéo lên 3,3 V, B kéo xuống GND, mỗi đường qua điện trở 330 Ω.
- **OLED 0,96" 128×64** giao tiếp I²C0.
- **3 nút nhấn** và **2 LED trạng thái** (đỏ, xanh) do firmware điều khiển, thêm 1 LED báo nguồn.
- **Nguồn USB-C 5 V**, có cầu chì PTC 500 mA, công tắc gạt ON/OFF, LDO 3,3 V riêng cho transceiver và diode Schottky cấp VSYS cho Pico.
- **9 test point** cho nguồn và tín hiệu TX/RX của cả hai kênh.
- **4 lỗ bắt vít Ø4,0 mm** không mạ ở bốn góc.

## Thông số kỹ thuật

| Hạng mục | Giá trị |
|---|---|
| Vi điều khiển | Raspberry Pi Pico (RP2040, Arm Cortex-M0+ hai nhân) |
| Nguồn vào | 5 V qua USB-C (USB4125-GF-A, chỉ có chân nguồn) |
| Bảo vệ | Cầu chì PTC MF-MSMF050-2: dòng giữ 500 mA, 15 V |
| Ổn áp 3,3 V | LM1117MPX-3.3 (tối đa 800 mA, SOT-223) |
| Transceiver RS-485 | 2 × SP3485EN-L/TR: 3,3 V, bán song công, 10 Mbps |
| Hiển thị | OLED DM-OLED096-636, 0,96", 128×64, I²C |
| Mức logic UART | 3,3 V (TTL) |
| Số linh kiện | 44 |
| Kích thước PCB | 76,7 × 70,7 mm, bo góc R5,08 mm |
| Số lớp | 2 (Top và Bottom), đổ đồng GND cả hai mặt |
| Phần mềm thiết kế | Altium Designer 24.1.2 |

## Cấu trúc thư mục

```
Project4/
├── Project4.PrjPcb                 # File project Altium
├── Project4_Fabrication.OutJob     # Cấu hình xuất file gia công
├── Sheet2.SchDoc                   # Sơ đồ nguyên lý
├── PCB2_FabRev.PcbDoc              # Layout PCB (bản FabRev, dùng để đặt mạch)
├── PCB21.PcbLib                    # Thư viện footprint
├── PCB22.PcbLib                    # Thư viện footprint
├── PCB23.PcbLib                    # Thư viện footprint
├── Gerber/                         # Gerber RS-274X (inch, định dạng 2:5)
│   ├── PCB2_FabRev.GTL / .GBL      # Lớp đồng Top / Bottom
│   ├── PCB2_FabRev.GTS / .GBS      # Solder mask Top / Bottom
│   ├── PCB2_FabRev.GTO / .GBO      # Silkscreen Top / Bottom
│   ├── PCB2_FabRev.GTP / .GBP      # Paste (stencil) Top / Bottom
│   ├── PCB2_FabRev.GM1             # Mechanical 1: viền bo
│   ├── PCB2_FabRev.GKO             # Keep-Out
│   ├── PCB2_FabRev.GM13 / .GM15    # Mechanical 13 / 15
│   ├── PCB2_FabRev.GPT / .GPB      # Pad Master Top / Bottom
│   └── *.apr, *.REP, *.EXTREP, *.RUL, *.APR_LIB   # Báo cáo và aperture
└── NC Drill/                       # File khoan Excellon
    ├── PCB2_FabRev-RoundHoles-Plated.TXT      # Lỗ tròn có mạ
    ├── PCB2_FabRev-RoundHoles-NonPlated.TXT   # Lỗ tròn không mạ (lỗ bắt vít)
    ├── PCB2_FabRev-SlotHoles-Plated.TXT       # Lỗ oval có mạ (chân USB-C)
    ├── PCB2_FabRev.DRR                        # Báo cáo khoan
    └── PCB2_FabRev.LDP                        # Layer pair
```

## Sơ đồ khối

```mermaid
flowchart LR
    USB["J2 USB-C 5V"] --> F1["F1 PTC 500 mA"] --> S2["S2 Công tắc nguồn"] --> VIN(("VIN"))
    VIN --> D3["D3 1N5819"] --> PICO["U2 Raspberry Pi Pico<br/>RP2040"]
    VIN --> VR1["VR1 LM1117-3.3"] --> V33(("3V3"))
    V33 --> U3["U3 SP3485 (kênh A)"]
    V33 --> U4["U4 SP3485 (kênh B)"]

    PICO -- "UART0 GP0/GP1" --> J1["J1 UART-A (JST-XH)"]
    PICO -- "UART0 GP16/GP17 + DE/RE GP6" --> U3 --> J4["J4 RS485-A (cọc vít)"]
    PICO -- "UART1 GP4/GP5" --> J7["J7 UART-B (JST-XH)"]
    PICO -- "UART1 GP20/GP21 + DE/RE GP7" --> U4 --> J9["J9 RS485-B (cọc vít)"]

    PICO -- "I2C0 GP8/GP9" --> OLED["U1 OLED 0.96in"]
    PICO -- "GP10-12" --- SW["SW1-SW3 Nút nhấn"]
    PICO -- "GP14/GP15" --> LED["D1/D2 LED"]
    J10["J10 Chọn chế độ A"] -- "GP2/GP3" --> PICO
    J12["J12 Chọn chế độ B"] -- "GP18/GP19" --> PICO
```

## Khối nguồn

```
USB-C VBUS (J2 A9/B9) ─► F1 PTC 500 mA ─► S2 (ON/OFF) ─► VIN ─┬─► D3 1N5819HW ─► VSYS (Pico)
                                                             ├─► VR1 LM1117-3.3 ─► 3V3 ─► U3, U4, mạch phân cực RS-485
                                                             ├─► D4 LED nguồn (qua R15)
                                                             └─► C2 100 µF, C4 100 nF
```

- **VIN** là điện áp sau công tắc S2. Test point **VIN** nằm cạnh các test point **3V3** và **GND**.
- **3V3** do VR1 tạo ra. Đường này cấp cho hai transceiver SP3485 và mạch phân cực bus RS-485. Lọc bằng C1 (100 µF), C3, C5 và C6 (100 nF).
- **OLED** lấy nguồn từ chân **3V3 (OUT)** của Pico, không lấy từ VR1.
- **D3** (Schottky) ngăn dòng đi ngược từ VSYS về VIN. Vì vậy bạn có thể cắm cáp micro-USB vào Pico để nạp firmware và debug trong khi bo vẫn đang cấp nguồn qua USB-C.
- Cổng USB-C **chỉ dùng để cấp nguồn**. Hai chân CC (A5, B5) nối xuống GND qua R8 và R7. Bo không đưa đường dữ liệu USB ra cổng này. Nạp và giao tiếp USB với máy tính đi qua cổng micro-USB có sẵn trên Pico.

## Phân bổ chân Raspberry Pi Pico

| GPIO | Chức năng ngoại vi RP2040 | Kết nối trên bo | Ghi chú |
|---|---|---|---|
| GP0 | UART0 TX | J1.1 qua R1 100 Ω | TX của kênh A ở chế độ UART |
| GP1 | UART0 RX | J1.2 qua R2 100 Ω | RX của kênh A ở chế độ UART |
| GP2 | GPIO vào | J10.3 | Chọn chế độ A: RS-485 (jumper 3-4) |
| GP3 | GPIO vào | J10.1 | Chọn chế độ A: UART (jumper 1-2) |
| GP4 | UART1 TX | J7.1 qua R3 100 Ω | TX của kênh B ở chế độ UART |
| GP5 | UART1 RX | J7.2 qua R4 100 Ω | RX của kênh B ở chế độ UART |
| GP6 | GPIO ra | U3 chân 2 (/RE) và chân 3 (DE) | Điều khiển hướng truyền RS-485 kênh A |
| GP7 | GPIO ra | U4 chân 2 (/RE) và chân 3 (DE) | Điều khiển hướng truyền RS-485 kênh B |
| GP8 | I2C0 SDA | U1 chân 4 | OLED |
| GP9 | I2C0 SCL | U1 chân 3 | OLED |
| GP10 | GPIO vào | SW1 | Nhấn thì về GND |
| GP11 | GPIO vào | SW3 | Nhấn thì về GND |
| GP12 | GPIO vào | SW2 | Nhấn thì về GND |
| GP14 | GPIO ra | D2 (xanh) qua R10 680 Ω | LED trạng thái |
| GP15 | GPIO ra | D1 (đỏ) qua R9 680 Ω | LED trạng thái |
| GP16 | UART0 TX | U3 chân 4 (DI) | TX của kênh A ở chế độ RS-485 |
| GP17 | UART0 RX | U3 chân 1 (RO) | RX của kênh A ở chế độ RS-485 |
| GP18 | GPIO vào | J12.1 | Chọn chế độ B: UART (jumper 1-2) |
| GP19 | GPIO vào | J12.3 | Chọn chế độ B: RS-485 (jumper 3-4) |
| GP20 | UART1 TX | U4 chân 4 (DI) | TX của kênh B ở chế độ RS-485 |
| GP21 | UART1 RX | U4 chân 1 (RO) | RX của kênh B ở chế độ RS-485 |

**Ghi chú cho firmware:**

- Nút nhấn và jumper chọn chế độ đều kéo chân xuống GND, còn bo **không có điện trở kéo lên**. Firmware cần bật **pull-up nội** cho GP2, GP3, GP10, GP11, GP12, GP18 và GP19. Mức đọc được là **0** khi nút đang nhấn hoặc jumper đang cắm.
- Mỗi kênh đưa cùng một khối UART ra hai cặp chân: UART0 ra GP0/GP1 và GP16/GP17, UART1 ra GP4/GP5 và GP20/GP21. Sau khi đọc jumper chế độ, firmware gán khối UART vào **đúng một cặp chân** bằng `gpio_set_function`. Cặp chân còn lại để ở trạng thái GPIO vào (high-Z).
- Ở chế độ RS-485, đặt DE/RE (GP6 hoặc GP7) lên **mức 1** trước khi truyền. Chờ byte cuối truyền xong hẳn rồi mới đưa về **mức 0** để nhận.
- Thứ tự nút **không theo thứ tự GPIO**: SW1 nối GP10, SW2 nối GP12, SW3 nối GP11.

## Đầu nối, jumper và test point

Số chân trong bảng theo **số chân trong schematic**.

### Đầu nối

| Designator | Loại | Chân |
|---|---|---|
| J2 | USB-C USB4125-GF-A (chỉ có chân nguồn) | A9/B9 VBUS → F1. A12/B12 và vỏ S1–S4 nối GND. A5/B5 (CC) qua R8/R7 xuống GND |
| J1 | JST-XH 3P (B3B-XH-A), **UART kênh A** | 1 TX (ra), 2 RX (vào), 3 GND |
| J7 | JST-XH 3P (B3B-XH-A), **UART kênh B** | 1 TX (ra), 2 RX (vào), 3 GND |
| J4 | Cọc vít 3P, bước 5,0 mm (TB003-500-P03GY), **RS-485 kênh A** | 1 A, 2 B, 3 GND |
| J9 | Cọc vít 3P, bước 5,0 mm (TB003-500-P03GY), **RS-485 kênh B** | 1 A, 2 B, 3 GND |

> TX và RX được đặt tên theo phía bo. Khi nối với thiết bị cần debug, cắm **TX của bo vào RX của thiết bị** và ngược lại. Nhớ nối chung GND.

### Jumper

| Designator | Loại | Chức năng |
|---|---|---|
| J10 | Header 4P 2,54 mm (61300411121) | **Chọn chế độ kênh A.** 1-2 (GP3–GND) là UART, 3-4 (GP2–GND) là RS-485. Silkscreen: *1-2 UART / 3-4 RS485* |
| J12 | Header 4P 2,54 mm (61300411121) | **Chọn chế độ kênh B.** 1-2 (GP18–GND) là UART, 3-4 (GP19–GND) là RS-485. Silkscreen: *1-2 UART / 3-4 RS485* |
| J3 | Header 2P 2,54 mm (61300211121) | Cắm jumper để bật điện trở kết thúc **120 Ω (R5)** giữa A và B của kênh A |
| J8 | Header 2P 2,54 mm (61300211121) | Cắm jumper để bật điện trở kết thúc **120 Ω (R6)** giữa A và B của kênh B |

> Chỉ bật điện trở kết thúc 120 Ω khi bo nằm ở **một trong hai đầu** của bus RS-485.

### Giao diện người dùng

| Designator | Linh kiện | Chức năng |
|---|---|---|
| U1 | OLED 0,96" 128×64 I²C | 1 GND, 2 VCC (3V3 của Pico), 3 SCL (GP9), 4 SDA (GP8) |
| SW1, SW2, SW3 | Nút nhấn SMT 6×6 mm (430182043816) | Nối với GP10, GP12, GP11 |
| D1 | LED đỏ 0805 (LTST-C170KRKT) | GP15 qua R9 680 Ω |
| D2 | LED xanh 0805 (LTST-C170KGKT) | GP14 qua R10 680 Ω |
| D4 | LED xanh 0805 (LTST-C170GKT) | Báo nguồn VIN, qua R15 |
| S2 | Công tắc gạt SPDT (SS12D07VG4) | Bật/tắt nguồn USB-C tới VIN |

### Test point

| Nhóm | Test point | Net |
|---|---|---|
| Nguồn | VIN, 3V3, GND | VIN, đầu ra VR1, GND |
| Kênh A | TX, RX, GND (TP_TX_A, TP_RX_A, TP_GND_A) | J1.1, J1.2, GND |
| Kênh B | TX, RX, GND (TP_TX_B, TP_RX_B, TP_GND_B) | J7.1, J7.2, GND |

## Danh sách linh kiện (BOM)

| # | Designator | SL | Mã linh kiện (MPN) | Mô tả | Footprint |
|---|---|---|---|---|---|
| 1 | U2 | 1 | RASPBERRY_PI_PICO | Raspberry Pi Pico, RP2040 | Pico, THT 40 chân |
| 2 | U3, U4 | 2 | SP3485EN-L/TR | Transceiver RS-485 3,3 V, bán song công | SOIC-8 |
| 3 | VR1 | 1 | LM1117MPX-3.3 | LDO 3,3 V, 800 mA | SOT-223 |
| 4 | U1 | 1 | DM-OLED096-636 | OLED 0,96" 128×64, I²C | Module 4 chân |
| 5 | J2 | 1 | USB4125-GF-A | Đầu USB-C chỉ có chân nguồn | GCT USB4125 |
| 6 | F1 | 1 | MF-MSMF050-2 | Cầu chì PTC 500 mA / 15 V | 1812 |
| 7 | S2 | 1 | SS12D07VG4 | Công tắc gạt SPDT | THT |
| 8 | D3 | 1 | 1N5819HW-7-F | Diode Schottky 40 V, 1 A | SOD-123 |
| 9 | D1 | 1 | LTST-C170KRKT | LED đỏ | 0805 |
| 10 | D2 | 1 | LTST-C170KGKT | LED xanh | 0805 |
| 11 | D4 | 1 | LTST-C170GKT | LED xanh (báo nguồn) | 0805 |
| 12 | C1, C2 | 2 | EEEHA1C101WP | Tụ nhôm 100 µF, 16 V | SMD can |
| 13 | C3, C4, C5, C6 | 4 | CL21B104KBCNNNC | Tụ gốm 100 nF, 50 V, X7R | 0805 |
| 14 | R1, R2, R3, R4, R7, R8, R15 | 7 | RC0805FR-07100RL | Điện trở 100 Ω, 1 % | 0805 |
| 15 | R5, R6 | 2 | *(xem lưu ý)* | Điện trở 120 Ω, 1 %: kết thúc bus RS-485 | 0805 |
| 16 | R9, R10 | 2 | *(xem lưu ý)* | Điện trở 680 Ω, 1 %: hạn dòng LED | 0805 |
| 17 | R11, R12, R13, R14 | 4 | *(xem lưu ý)* | Điện trở 330 Ω, 1 %: phân cực bus RS-485 | 0805 |
| 18 | SW1, SW2, SW3 | 3 | 430182043816 | Nút nhấn 6×6 mm, SMT, cao 4,3 mm | SMT |
| 19 | J1, J7 | 2 | B3B-XH-A | JST-XH 3P, bước 2,5 mm | THT |
| 20 | J4, J9 | 2 | TB003-500-P03GY | Cọc vít 3P, bước 5,0 mm | THT |
| 21 | J3, J8 | 2 | 61300211121 | Header 2P, bước 2,54 mm | THT |
| 22 | J10, J12 | 2 | 61300411121 | Header 4P, bước 2,54 mm | THT |
| | | **44** | | | |

## Thông số PCB

| Thông số | Giá trị |
|---|---|
| Kích thước | 3020 × 2785 mil (76,7 × 70,7 mm), bo góc R200 mil (5,08 mm) |
| Số lớp đồng | 2 (Top Layer, Bottom Layer) |
| Đổ đồng | GND ở cả Top và Bottom |
| Độ rộng track tín hiệu | 10 mil (0,254 mm) |
| Độ rộng track nguồn | 24 mil (0,61 mm) ở các net nguồn VIN, 3V3, VBUS và VSYS. Track GND từ 10 đến 20 mil |
| Clearance tối thiểu | 10 mil (0,254 mm). Riêng vùng đổ đồng GND với net khác là 20 mil (0,508 mm) |
| Via | 28 via, lỗ 0,711 mm (23 via) và 0,508 mm (5 via) |
| Pad Raspberry Pi Pico | Pad 1,6 mm, lỗ 1,0 mm |
| Lỗ bắt vít | 4 × Ø4,0 mm, không mạ |
| Định dạng Gerber | RS-274X, đơn vị inch, 2:5 |
| Định dạng khoan | Excellon, đơn vị inch, 2:5 |

**Bảng khoan** (lấy từ `NC Drill/PCB2_FabRev.DRR`):

| Tool | Đường kính | Loại | Số lỗ | Mạ |
|---|---|---|---|---|
| T1 | 0,508 mm | Tròn | 5 | PTH |
| T2 | 0,70 mm | Slot | 6 | PTH |
| T3 | 0,711 mm | Tròn | 23 | PTH |
| T4 | 0,80 mm | Tròn | 3 | PTH |
| T5 | 1,00 mm | Tròn | 50 | PTH |
| T6 | 1,10 mm | Tròn | 12 | PTH |
| T7 | 1,40 mm | Tròn | 6 | PTH |
| T8 | 2,00 mm | Tròn | 4 | PTH |
| T9 | 4,00 mm | Tròn | 4 | NPTH |
| | | | **113** | |

## Kiểm tra luật thiết kế (DRC)

Lần chạy DRC trên `PCB2_FabRev.PcbDoc` ngày **02/12/2026** cho kết quả **0 vi phạm, 0 cảnh báo**. Các luật được kiểm tra:

| Luật | Giá trị |
|---|---|
| Clearance (toàn bo) | 10 mil |
| Clearance: vùng đổ đồng GND với net khác | 20 mil |
| Short-Circuit | Không cho phép |
| Un-Routed Net | Bắt buộc đi dây đủ |
| Width: mặc định | 10 mil |
| Width: GND | 10–20 mil, ưu tiên 20 mil |
| Width: net nguồn | 10–50 mil, ưu tiên 24 mil |
| Width: 3V3 cấp cho OLED | 10–16 mil, ưu tiên 16 mil |
| Power Plane Connect | Relief, 4 nhánh, rộng 10 mil, air gap 10 mil |
| Hole Size | 1–160 mil |
| Hole To Hole Clearance | 10 mil |
| Minimum Solder Mask Sliver | 10 mil |
| Silk To Solder Mask | 10 mil |
| Silk To Silk | 10 mil |
| Net Antennae | Dung sai 0 mil |
| Height | Tối đa 1000 mil |

## Hướng dẫn mở project

1. Cài **Altium Designer 24** trở lên.
2. Clone repository:
   ```bash
   git clone https://github.com/bhhoangut-me/COM_DEBUGGER.git
   ```
3. Mở `Project4.PrjPcb`. Project tham chiếu các tài liệu theo đường dẫn tương đối, nên mọi file cần nằm cùng thư mục như trong repository.
4. Trong panel **Projects**:
   - `Sheet2.SchDoc` là sơ đồ nguyên lý.
   - `PCB2_FabRev.PcbDoc` là layout.
   - `PCB21/22/23.PcbLib` là thư viện footprint của project.
5. Để xuất lại file gia công, mở `Project4_Fabrication.OutJob` và chạy **Generate Content**.

## Hướng dẫn đặt gia công

1. Nén **toàn bộ** nội dung hai thư mục `Gerber/` và `NC Drill/` vào một file `.zip`.
2. Tải file `.zip` lên trang của nhà sản xuất PCB (JLCPCB, PCBWay, …) rồi kiểm tra lại hình ảnh xem trước của các lớp.
3. Tham số đề xuất khi đặt:

| Tham số | Đề xuất |
|---|---|
| Base material | FR-4 |
| Layers | 2 |
| Dimensions | 76,7 × 70,7 mm |
| PCB thickness | 1,6 mm |
| Outer copper weight | 1 oz |
| Min track / spacing | ≥ 10 / 10 mil (bo đáp ứng mức thông dụng 6/6 mil) |
| Min hole size | 0,5 mm |
| Surface finish | HASL hoặc ENIG |
| Solder mask / Silkscreen | Tùy chọn |

> Viền bo nằm ở lớp **Mechanical 1 (`.GM1`)**. Nếu nhà sản xuất báo lỗi thiếu viền bo, hãy chỉ định `.GM1` là lớp *Board Outline*.

**Lắp ráp:** phần lớn linh kiện dán (0805, SOIC-8, SOT-223, SOD-123, 1812) nằm ở mặt Top. Các linh kiện xuyên lỗ (Pico, header, JST-XH, cọc vít, công tắc gạt) hàn tay sau. Nên hàn Pico qua header cái để tháo ra được.

## Lưu ý trước khi sản xuất

- **Mã linh kiện của điện trở.** Trong thư viện, tất cả điện trở đều gắn mã **RC0805FR-07100RL (100 Ω)**. Mô tả linh kiện và silkscreen thì ghi rõ giá trị 120 Ω (R5, R6), 330 Ω (R11–R14) và 680 Ω (R9, R10). Trước khi xuất BOM hoặc đặt lắp ráp, cần cập nhật MPN cho các điện trở này cho đúng giá trị.
- **Điện trở CC của USB-C (R7, R8).** Theo chuẩn USB Type-C, thiết bị nhận nguồn cần điện trở kéo xuống **5,1 kΩ** trên mỗi chân CC thì nguồn USB-C mới cấp 5 V. Trong thiết kế hiện tại, R7 và R8 đang gắn mã 100 Ω. Nên kiểm tra lại và thay bằng **5,1 kΩ** (ví dụ RC0805FR-075K1L).
- **Dòng LED nguồn D4.** D4 được cấp từ VIN (khoảng 5 V) qua R15. Kiểm tra giá trị R15 để dòng qua LED không vượt định mức của LTST-C170GKT.
- **Gerber và layout.** Bộ Gerber/khoan trong repository được xuất lúc 09:58 ngày 02/12/2026. Nếu sửa `PCB2_FabRev.PcbDoc` sau thời điểm đó, cần chạy lại OutJob trước khi đặt mạch.

## Lịch sử phiên bản

| Ngày | Phiên bản | Nội dung |
|---|---|---|
| 30/11/2026 | Layout ban đầu | Tạo PCB2 từ schematic. Thêm thư viện footprint PCB21 và PCB22 |
| 01/12/2026 | Bản gia công đầu tiên | Hoàn thiện đi dây. Thêm thư viện PCB23. DRC 0 vi phạm. Xuất Gerber, khoan, IPC-2581 |
| 02/12/2026 | **FabRev** *(bản hiện tại)* | Tăng pad của Raspberry Pi Pico lên 1,6 mm (lỗ 1,0 mm) cho dễ hàn. Thêm luật clearance 20 mil giữa vùng đổ đồng GND và các net khác. Đổ đồng lại. DRC 0 vi phạm. Xuất lại Gerber và khoan |

---

**Tác giả:** Bùi Huy Hoàng · Thiết kế bằng Altium Designer
