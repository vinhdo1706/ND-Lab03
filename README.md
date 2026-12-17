# ND-Lab03 — GreenMart Retail Network

**Môn học:** Thiết kế mạng (MTH10335)  
**Sinh viên:** Đỗ Thành Vinh — 20110112  
**Lớp:** 24TTH/2  
**Môi trường:** Cisco Packet Tracer 9.0.1.0858

## Mục tiêu

Triển khai mạng GreenMart gồm trụ sở (HQ) và chi nhánh (Branch): phân vùng VLAN, trunk IEEE 802.1Q, định tuyến liên VLAN bằng SVI trên switch Layer 3 tại HQ và router-on-a-stick tại Branch; sử dụng default, summary và floating static route để duy trì kết nối khi WAN chính bị ngắt.

## Cấu trúc repository

| Tệp / thư mục | Nội dung |
|---|---|
| `20110112_DoThanhVinh_ND-Lab03.pkt` | Mô hình Packet Tracer hoàn chỉnh |
| `configs/MLS1.txt` | Running-config của switch Layer 3 Cisco 3560-24PS |
| `configs/R1.txt` | Running-config router HQ Cisco 2911 |
| `configs/R2.txt` | Running-config router Branch Cisco 2911 |
| `configs/SW-A.txt` | Running-config switch HQ Cisco 2960-24TT |
| `configs/SW-B.txt` | Running-config switch Branch Cisco 2960-24TT |

Báo cáo PDF được nộp kèm theo bài thực hành.

## Thiết kế mạng

Mô hình gồm 2 router, 1 multilayer switch, 2 switch Layer 2 và 8 PC.

| Vị trí | VLAN | Mạng | Gateway |
|---|---:|---|---|
| HQ – SALES | 10 | 10.10.10.0/24 | 10.10.10.1 |
| HQ – WAREHOUSE | 20 | 10.10.20.0/24 | 10.10.20.1 |
| HQ – OFFICE | 30 | 10.10.30.0/24 | 10.10.30.1 |
| HQ – MANAGEMENT | 99 | 10.10.99.0/24 | 10.10.99.1 |
| Branch – BR-SALES | 110 | 10.20.110.0/24 | 10.20.110.1 |
| Branch – BR-CASHIER | 120 | 10.20.120.0/24 | 10.20.120.1 |
| Branch – BR-MGMT | 199 | 10.20.199.0/24 | 10.20.199.1 |
| Native | 999 | Không gán IP | — |

| Liên kết | Mạng | Địa chỉ hai đầu |
|---|---|---|
| MLS1–R1 | 172.31.0.0/30 | 172.31.0.1 / 172.31.0.2 |
| WAN chính | 172.31.0.4/30 | 172.31.0.5 / 172.31.0.6 |
| WAN dự phòng | 172.31.0.8/30 | 172.31.0.9 / 172.31.0.10 |

MLS1 dùng default route qua R1. R1 tổng hợp HQ bằng 10.10.0.0/16, Branch bằng 10.20.0.0/16; R2 tổng hợp HQ bằng 10.10.0.0/16. Tuyến WAN dự phòng có Administrative Distance 10; tuyến chính có AD 1.

## Mở và kiểm chứng

1. Mở file `.pkt` bằng Cisco Packet Tracer 9.0.1.0858; chờ các liên kết ổn định.
2. Trên các switch, quan sát `show vlan brief`, `show interfaces trunk`.
3. Trên MLS1 và các router, quan sát `show ip interface brief`, `show ip route`. Trên R1/R2, dùng `show ip route static`.
4. Trên PC-SA1, chạy `ping 10.20.120.11` và `tracert 10.20.120.11`.
5. Để kiểm tra dự phòng, dùng **bản sao** của file mô hình: shutdown R1 G0/1, kiểm tra tuyến AD 10 ở R1/R2 và traceroute qua 172.31.0.10; khôi phục bằng `no shutdown`, kiểm tra AD 1 và kết nối lại. Không lưu trạng thái lỗi đè lên mô hình hoàn chỉnh.
6. Simulation Mode (lọc ICMP/ARP) cho phép quan sát 802.1Q trên trunk, frame không tag trên access và xử lý MAC/TTL khi định tuyến.

Bài thực hành bao gồm T01–T16, ma trận kiểm tra kết nối, phân tích 15 tình huống Problem Solving, 25 câu Interview và Mini CLI Interpretation. Kết quả và các giới hạn của môi trường mô phỏng được trình bày trong báo cáo.

## Toàn vẹn mô hình

SHA-256 của file `20110112_DoThanhVinh_ND-Lab03.pkt`:

```text
8CA1320AF19562B98AB81296336D4D0F3D4921A51F4BFCF92C4CB4EA4C850A91
```
