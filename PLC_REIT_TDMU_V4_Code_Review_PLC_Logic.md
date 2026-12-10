# REIT_TDMU – V4 code review, Modbus map và logic PLC

Ngày: 10/12/2026. Tài liệu đi kèm `dashboard_era_V4.html` và cấu hình E‑Ra mới. Dashboard/tab cũ cùng các device cũ phải được giữ nguyên.

## Kết luận rà soát lỗi trong V3

1. **Nhiệt độ `16880.0 °C`:** giá trị này là dấu hiệu rất rõ đang đọc word cao của REAL IEEE‑754 như INT16. REAL `30.0` có bit pattern `0x41F00000`; word cao `0x41F0` = 16880. PLC hiện phải xuất INT16 theo map mới trước khi số đo có ý nghĩa. V4 chia analog INT×10 cho 10 và ẩn giá trị ngoài dải bằng `--`.
2. **Modbus nhấp nháy đỏ khi tắt mô phỏng:** V3 dùng “giá trị không đổi” làm bằng chứng mất kết nối; nhiệt độ/độ ẩm ổn định vì thế bị đánh dấu offline. Watchdog còn dùng chung thời điểm gói tin cho cả nhóm. V4 bỏ kiểm tra đóng băng, theo dõi riêng dữ liệu ES35 và VFD, tôn trọng bit online `0/1`, và chuyển sang offline nếu không nhận dữ liệu nhóm đó trong 15 giây.
3. **Dữ liệu giả còn lưu sau mô phỏng:** V3 giữ các số mô phỏng, thời gian chạy, log và chart sau khi tắt. V4 chụp và phục hồi trạng thái trước mô phỏng; khi đang mô phỏng, `safeTrigger` chặn mọi lệnh tới E‑Ra để tránh bấm thử mà điều khiển thiết bị thật.
4. **Cảnh báo khi dữ liệu không hợp lệ:** V4 chỉ báo quá nhiệt khi HR16 hợp lệ và ≥450; chỉ báo mất xung khi HR17 hợp lệ và bằng 1. Dữ liệu thiếu/sai định dạng hiển thị trạng thái chờ hoặc `--`, không bị xem nhầm là bình thường.

`Đã nhận cấu hình E‑Ra` chỉ xác nhận iframe tải được cấu hình widget; nó không khẳng định PLC/gateway đang online. Khi mô phỏng tắt, nếu không có PLC phản hồi thì sau 15 giây trạng thái offline là đúng với kết nối thực.

## Quy ước dữ liệu

- PLC phục vụ Modbus TCP cho gateway E‑Ra; E‑Ra đọc bằng FC03 và ghi một thanh ghi bằng FC06.
- Bảng dưới dùng Holding Register 0-based, một biến = một `INT16`, Length 1. Kiểm tra lại offset/unit ID trong cấu hình thiết bị và cách PLC expose DB; không tự suy ra DBW bằng HR nếu chưa xác nhận.
- Analog PLC dùng số nguyên ×10. **V4 tự chia 10 trong HTML. Để Datastream Scale E‑Ra ở 1.0**; không đặt thêm 0.1. Ví dụ `300` → `30.0 °C`, `450` → `45.0 °C`.
- RPM là số nguyên. Trạng thái/command là 0 hoặc 1. Giá trị ngoài dải hợp lý sẽ bị ẩn trên giao diện để lộ lỗi map/kiểu dữ liệu.
- PZEM V0..V5 và reset V6 vẫn đọc/ghi trực tiếp qua ESP32; không đưa vào Holding Register PLC.

## Các biến giám sát – FC03

| HR | HTML realtime | Tag PLC | Kiểu/giá trị PLC | Ý nghĩa |
|---:|---:|---|---|---|
| 0 | [6] | `Ambient_Temp_x10` | INT16, °C×10 | Nhiệt độ môi trường |
| 1 | [7] | `Ambient_Humidity_x10` | INT16, %×10 | Độ ẩm |
| 2 | [8] | `VFD_Freq_Actual_x10` | INT16, Hz×10 | Tần số thực |
| 3 | [9] | `Motor_RPM_Actual` | INT16, RPM | Tốc độ thực |
| 4 | [10] | `VFD_Current_x10` | INT16, A×10 | Dòng biến tần |
| 5 | [11] | `VFD_Voltage_x10` | INT16, V×10 | Điện áp biến tần |
| 6 | [12] | `Motor_Switch1_State` | 0/1 | Phản hồi chạy/dừng động cơ |
| 7 | [13] | `Motor_Switch2_State` | 0/1 | Phản hồi Switch 2 |
| 8 | [14] | `Motor_Switch3_State` | 0/1 | Phản hồi Switch 3 |
| 9 | [15] | `Motor_Switch4_State` | 0/1 | Phản hồi Switch 4 |
| 10 | [16] | `Motor_Switch5_State` | 0/1 | Phản hồi Switch 5 |
| 11 | [17] | `SpeedBalance_State` | 0/1 | Cân bằng tốc độ |
| 12 | [18] | `AlarmBuzzer_State` | 0/1 | Trạng thái còi |
| 13 | [19] | `RunMode` | 0/1 | 0=tần số, 1=tốc độ |
| 14 | [20] | `ES35_Modbus_Online` | 0/1 | 1=PLC đọc được ES35, 0=mất kết nối |
| 15 | [21] | `VFD_Modbus_Online` | 0/1 | 1=PLC đọc được VFD, 0=mất kết nối |
| 16 | [22] | `VFD_Temp_x10` | INT16, °C×10 | Raw ≥450 tương đương ≥45.0°C |
| 17 | [23] | `SpeedPulseLoss` | 0/1 | 1=mất xung tốc độ |

## Setpoint và lệnh – FC06

| HR | HTML action | Tag PLC | Dữ liệu ghi | PLC xử lý |
|---:|---:|---|---|---|
| 18 | [15] | `VFD_Freq_Set_x10` | 0..500 = 0.0..50.0 Hz | Validate, chia 10, giới hạn biến tần |
| 19 | [16] | `Motor_RPM_Set` | 0..1390 RPM | Validate, đổi RPM sang tần số theo cấu hình motor |
| 20 | [1]/[2] | `Motor_Switch1_Cmd` | Run=1 / Stop=0 | Lệnh chạy/dừng; dùng chung nút Run/Stop của hai chế độ |
| 21 | [3]/[4] | `Motor_Switch2_Cmd` | ON=1 / OFF=0 | Điều khiển Switch 2 |
| 22 | [5]/[6] | `Motor_Switch3_Cmd` | ON=1 / OFF=0 | Điều khiển Switch 3 |
| 23 | [7]/[8] | `Motor_Switch4_Cmd` | ON=1 / OFF=0 | Điều khiển Switch 4 |
| 24 | [9]/[10] | `Motor_Switch5_Cmd` | ON=1 / OFF=0 | Điều khiển Switch 5 |
| 25 | [11]/[12] | `SpeedBalance_Cmd` | ON=1 / OFF=0 | Bật/tắt cân bằng tốc độ |
| 26 | [13]/[14] | `AlarmBuzzer_Cmd` | ON=1 / OFF=0 | Bật/tắt còi theo logic cảnh báo |

HTML action `[0]` là reset kWh PZEM (`V6=1`) trên ESP32. Tổng cấu hình iframe: 24 realtime (6 PZEM + 18 PLC), 17 actions (1 PZEM + 16 PLC).

## SCL bridge cho S7-1200

DB cần import nằm riêng tại [`PLC_REIT_TDMU_EraHolding_DB.scl`](PLC_REIT_TDMU_EraHolding_DB.scl). File khai báo `UDT_EraHolding` gồm 27 biến có tên, tất cả kiểu `INT`, rồi đặt UDT trong `DB_EraHolding.Data`. Thứ tự trường của UDT chính là HR0..HR26 trong hai bảng trên. Sau đó, có thể import [`PLC_REIT_TDMU_S7_1200_EraBridge.scl`](PLC_REIT_TDMU_S7_1200_EraBridge.scl) để thêm FB xử lý telemetry, command và interlock.

Rà soát project TIA `09.12.2026/DEMO_DATN_V1` trên CPU S7‑1214C xác nhận block hiện hữu `FB_Modbus_TCP_Server` gọi `MB_SERVER` với `MB_HOLD_REG := #Data_Share`; instance DB17 đang có `Data_Share : ARRAY[1..20] OF REAL` (offset 278.0). Đây là cấu trúc REAL cũ, không tương thích map INT HR0..26.

- Giữ nguyên project gốc. Tạo bản project PLC mới cho map INT; trong bản sao, import `PLC_REIT_TDMU_EraHolding_DB.scl`, rồi thay operand `#Data_Share` của chân `MB_HOLD_REG` bằng `"DB_EraHolding".Data`. Không để server tiếp tục trỏ vào mảng REAL cũ khi E‑Ra đang đọc HR0..26.
- Đặt `DB_EraHolding` ở chế độ **non-optimized**. 27 biến INT liên tiếp chiếm đúng 54 byte. Siemens yêu cầu `MB_HOLD_REG` trỏ tới global DB non-optimized hoặc vùng M; kiểu tham số `MB_SERVER` hiện tại dùng `CONNECT`/VARIANT. Nối UDT `Data` theo giao diện khối và xác nhận E‑Ra dùng địa chỉ bắt đầu 0. [Tài liệu Siemens MB_SERVER](https://docs.tia.siemens.cloud/r/simatic_s7_1200_manual_collection_enus_20/communication-processor-and-modbus-tcp/modbus-communication/modbus-tcp/modbus-tcp-instructions/mb_server-communicate-using-profinet-as-modbus-tcp-server-instruction)
- Gọi `FB_EraBridge` mỗi chu kỳ OB1; nối tham số `HR` với `DB_EraHolding.Data`, còn các chân input với tag/feedback PLC thật. Đặt instance DB của FB **non-retentive** để bit `RemoteArmed` khởi động FALSE.
- Nối `RunRequest`, `MotorSwitchRequest`, `SpeedBalanceRequest`, `BuzzerRequest`, `FrequencyRef_Hz` và `RPMRef` vào sequence/control hiện hữu. Đây là tín hiệu yêu cầu logic, không phải địa chỉ output Q; kiểm tra sơ đồ điện và liên động trước khi nối.
- Sau khi PLC khởi động hoặc có trip, cần command Stop (`HR20=0`) và điều kiện an toàn phục hồi trước khi cho phép Run. Run yêu cầu VFD online/ready, không lỗi, nhiệt độ hợp lệ, setpoint hợp lệ và khác 0. HR6..HR12 luôn lấy từ feedback thật, không echo command.
- Overheat trip dùng timer 5 giây ở ≥45°C; mất xung dùng timer 5 giây khi motor feedback đang chạy, tần số >0.5 Hz và counter xung không tăng. Trip latch cần Stop và liên động phục hồi để reset. Buzzer ON theo command hoặc trip.
- Ở mode 0, `FrequencyRef_Hz = HR18 / 10`; ở mode 1, `RPMRef = HR19` để logic cân bằng tốc độ hiện có đổi thành tần số. Block không giả định số cực motor, tỉ số truyền hoặc địa chỉ I/O cụ thể.

`FaultCode` chỉ là output chẩn đoán của FB, chưa dành HR riêng: `0` không lỗi; `1` E‑Stop; `2` VFD offline; `3` VFD fault; `4` quá nhiệt; `5` mất xung; `6` mode sai; `7` setpoint sai; `8` cần gửi Stop để arm lại; `9` VFD chưa ready; `10` nhiệt độ VFD chưa hợp lệ.

Đây là block tích hợp mẫu, chưa được import/compile trong TIA Portal và chưa nạp lên PLC. Cần nối đúng tag hiện hữu, kiểm tra chữ ký `MB_SERVER` của project và compile trước khi download.

## Luồng xử lý PLC đề xuất

```mermaid
flowchart TD
    A[Khởi động PLC] --> B[Đưa đầu ra về trạng thái an toàn]
    B --> C[Khởi tạo state và bit lỗi]
    C --> D[Đọc command và setpoint HR18..26]
    D --> E{Giá trị hợp lệ?}
    E -- Không --> F[Không chạy; đặt mã lỗi nội bộ]
    E -- Có --> G{Liên động và quyền điều khiển OK?}
    G -- Không --> F
    G -- Có --> H[Áp dụng mode và điều khiển VFD/relay]
    H --> I[Đọc phản hồi thực tế]
    I --> J[Cập nhật HR0..17]
    F --> J
    J --> D
```

### Chi tiết logic cần lập trình

1. **Khởi động an toàn:** đầu ra Run và relay điều khiển động cơ về OFF; state HR6..HR10/HR11/HR12 phản ánh OFF thực tế. Không tự chạy chỉ vì giá trị command/setpoint còn lưu từ trước. Cho phép điều khiển từ xa sau khi điều kiện an toàn và chế độ điều khiển đã được xác nhận.
2. **Command là yêu cầu, state là phản hồi:** HR20..HR26 là trạng thái yêu cầu mà E‑Ra ghi; HR6..HR12 là phản hồi riêng. Không gán `State := Cmd` ngay khi nhận ghi. Run chỉ lên 1 khi VFD/đầu ra xác nhận đang chạy; Stop chỉ về 0 sau khi đã dừng.
3. **Chọn chế độ:** HR13=0 chọn điều khiển tần số dùng HR18; HR13=1 chọn đặt tốc độ dùng HR19. Từ chối/giới hạn setpoint ngoài dải. Action Run gửi setpoint trước, rồi gửi `Motor_Switch1_Cmd=1`.
4. **Liên động:** kiểm tra E‑Stop, quyền điều khiển, lỗi VFD, mất kết nối, quá nhiệt, mất xung, trạng thái relay và giới hạn tần số/RPM trước khi chạy. Khi liên động lỗi, tắt Run, cập nhật state, giữ mã lỗi đến khi reset hợp lệ; không tự khởi động lại sau khi lỗi được xóa.
5. **Quá nhiệt:** HR16=`VFD_Temp_x10`; `>=450` là từ 45°C. Nếu giữ ngưỡng theo thiết kế cũ, dùng timer 5 giây trước khi trip/còi; reset theo ngưỡng hysteresis đã được duyệt, không tự dùng cảnh báo HTML làm bảo vệ.
6. **Mất xung:** khi đang có lệnh chạy/tần số đặt >0 mà bộ đếm xung không tăng trong khoảng timeout đã chọn (thiết kế cũ đề xuất 5 giây), đặt HR17=1, dừng motor và báo còi. Khi tín hiệu trở lại, yêu cầu reset/cho phép chạy lại theo quy trình an toàn.
7. **Online bits:** HR14/HR15 phản ánh kết quả đọc ES35/VFC3610 từ PLC. Cập nhật 1 khi thiết bị trả lời hợp lệ, 0 khi timeout/lỗi; không lấy giá trị command làm online status.
8. **Tần suất cập nhật:** cập nhật HR0..HR17 sau mỗi chu kỳ đọc/điều khiển; giữ nguyên kiểu INT16, analog ×10. Cần xác nhận đúng Unit ID và địa chỉ start của device E‑Ra trước khi kết nối.

## Giải thích khi tắt mô phỏng

- Khi bật demo, giao diện đánh dấu dữ liệu là mô phỏng, chụp trạng thái trước demo và không gọi `triggerAction` tới thiết bị thật.
- Khi tắt demo, V4 phục hồi dữ liệu/log/đồ thị đã chụp và đặt badge Modbus về trạng thái chờ. Khi nhận gói PLC tiếp theo, trạng thái sẽ lấy từ HR14/HR15.
- Nếu HR14 hoặc HR15 bằng `0`, V4 sẽ báo `PLC báo offline`. Nếu không nhận được dữ liệu thuộc nhóm đó trong 15 giây, watchdog báo `Không nhận dữ liệu PLC`. Lỗi đỏ kéo dài sau demo vì vậy phản ánh bit PLC bằng 0 hoặc gateway không gửi gói; V4 không lặp lệnh hay điều khiển gì khi báo lỗi.
- Chỉ xem badge xanh khi bit online là `1` (hoặc khi có dữ liệu đo hợp lệ nếu chưa cấu hình hai bit online). Không đặt HR14/HR15 cố định bằng `1` chỉ để ẩn cảnh báo; PLC phải cập nhật theo kết quả đọc thiết bị thật.

## Trình tự kiểm tra sau khi nạp PLC

1. Khi chưa chạy động cơ, xem raw HR0..17 và xác nhận đúng INT16/địa chỉ. Ví dụ môi trường 30.0°C phải gửi HR0=`300`; HR16 nhiệt độ biến tần 41.3°C phải gửi `413`.
2. Trong E‑Ra đặt Scale cho datastream HR0, HR1, HR2, HR4, HR5 và HR16 bằng `1.0`; V4 tự chia raw cho 10. Đặt số chữ số thập phân theo đơn vị muốn xem.
3. Xác nhận HR14/HR15 thay đổi theo trạng thái kết nối ES35/VFC3610. Rút kết nối thử chỉ khi an toàn và xác nhận bit về 0; không dùng bit giả để xác nhận kết nối.
4. Bật mô phỏng rồi tắt: trong demo badge phải ghi mô phỏng; sau khi tắt phải trở về chờ, rồi phản ánh trạng thái PLC khi có gói kế tiếp. Nếu PLC/gateway offline, badge đỏ sau timeout là hành vi dự kiến.
5. Trước khi thử ghi, kiểm tra đúng widget V4 và đúng thiết bị Modbus mới. Thử từng lệnh trong điều kiện an toàn: STOP/OFF, setpoint thấp, liên động PLC, rồi mới RUN. Kiểm tra state HR6..HR12 bằng phản hồi thực, không chỉ dựa vào giao diện.

## Trạng thái và phần chưa xác minh

- V4 sửa hiển thị ×10, lọc giá trị ngoài dải, tách watchdog ES35/VFD, phục hồi state khi tắt mô phỏng và chặn action thật trong chế độ demo.
- Đã kiểm tra widget `Dashboard V2 - PLC INT` trong khu vực `Giao dien V2 - PLC INT`: 24 realtime (PZEM `[0..5]`, PLC HR0..17 tại `[6..23]`) và 17 actions đã gắn. URL đã lưu là `https://tailieucuay.github.io/HTML/dashboard_era_V4.html?v=4`; iframe tải V4 thành công.
- Thiết bị, khu vực và iframe cũ vẫn được giữ nguyên; chỉ iframe V2/PLC INT mới trỏ sang V4.
- Chưa xác nhận dữ liệu PLC thật hoặc chương trình INT đã nạp. Ảnh nhiệt độ `16880` phù hợp với việc đọc word cao `0x41F0` của REAL 30.0 như INT16; đây là suy luận từ giá trị ảnh và cách biểu diễn IEEE‑754, chưa phải phép đo trên PLC.
- Trước khi chạy motor: xuất HR0..26 từ PLC, giữ Scale Datastream E‑Ra=`1.0`, kiểm tra mapping/feedback từng biến và xác nhận interlock PLC trong điều kiện an toàn.
