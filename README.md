# Nề Nếp · 0.5.5

Phần mềm giúp bố mẹ giữ nề nếp dùng máy tính cho con trên Windows 10/11: lịch dùng máy theo độ tuổi, giải trí chỉ cuối tuần, giờ ngủ có nhắc trước và tự khoá hoặc tắt máy, mọi thay đổi cấu hình cần mật khẩu phụ huynh. Bố mẹ quản lý từ máy của mình qua Tailscale.

## Có gì

| Phần | Việc làm |
|---|---|
| `NeNep.Service` | Dịch vụ Windows (LocalSystem) trên máy của con. Tính lịch mỗi 2 giây, đếm phút dùng máy, đóng app giải trí ngoài giờ, khoá phiên khi hết giờ, giờ ngủ (nghiêm hoặc chỉ nhắc), tắt máy khi cố tình vi phạm, Logon Hours, khoá Task Manager, Registry, CMD, Run, Control Panel, USB. **Mới:** chặn cài app (đóng bộ cài và app chạy từ Downloads, thư mục cá nhân, USB, Microsoft Store), lọc web (DNS gia đình, ép SafeSearch Google/Bing/YouTube qua file hosts, tắt ẩn danh và DNS-over-HTTPS trên Chrome, Edge, Cốc Cốc, Firefox), bài tập chưa xong thì chưa mở giải trí, ghi app đang dùng để báo cáo, kênh quản lý từ xa chỉ nhận địa chỉ Tailscale. |
| **0.3** | Chặn mạng xã hội (TikTok, Facebook, Instagram, X, Discord, Telegram, VPN, web proxy…; Zalo và Zoom luôn dùng được), chặn tạo profile mới, chế độ khách, cài tiện ích trên Chrome/Edge/Cốc Cốc/Firefox. Báo bố mẹ ngay khi con bật máy (ntfy về điện thoại, Gmail), khoá khi bật máy chờ bố mẹ mở, khởi động lại và đăng xuất từ xa. Đóng băng ổ C cho tài khoản của con, điều khiển Deep Freeze từ xa. Quét lịch sử web và app mới cài, gửi báo cáo 4 tiếng một lần. Xem [docs/ThongBao-DongBang.md](docs/ThongBao-DongBang.md). |
| **0.4** | Icon mới, giao diện mới cho cả hai app (thanh điều hướng bên trái, thẻ số liệu). **Widget luôn nổi** trên màn hình của con (thời gian còn lại, YouTube giải trí; bấm để xem chi tiết và xin thêm giờ; không đóng, không thu nhỏ, không ẩn được) và widget nhỏ cho bố mẹ (mỗi máy một dòng). **YouTube:** video học tập xem thoải mái, video giải trí thứ 2–6 tối đa 30 phút/ngày, thứ 7 và Chủ nhật 3 giờ; hết phút thì tự đóng tab trên Chrome và Edge; các trình duyệt khác bị đóng. **Giới hạn dùng máy cứng:** tối đa 3 giờ/ngày thứ 2–6, 6 giờ/ngày cuối tuần (chồng lên lịch theo tuổi). App phụ huynh tự chạy cùng Windows cho mọi tài khoản, không có nút Thoát. Xem [docs/YouTube-Widget.md](docs/YouTube-Widget.md). |
| **0.5** | **Widget 4 thẻ cho con:** Hôm nay (giờ dùng máy, YouTube, giải trí, giờ ngủ và giờ tắt máy muộn nhất), Nhắn bố mẹ (chat, nút **SOS** bấm 2 lần gửi ngay về điện thoại qua ntfy và Gmail **kèm ảnh màn hình**), Con (hồ sơ, tuổi, đếm ngày đến sinh nhật, lớp, số điện thoại bố mẹ), Máy (CPU, nhiệt độ, RAM, ổ C, pin, thời gian bật, Internet). **Tắt máy an toàn:** mọi lần tắt hoặc khởi động lại đều báo trước ít nhất 3 phút (mặc định 5 phút) bằng chữ to, nhắc lại khi còn 60 giây, Windows đóng từng app cho app kịp lưu, 90 giây sau mới ép tắt. Nút **+15 phút** bấm nhiều lần để xin nhiều hơn, ngừng bấm 15 giây thì tự gửi; bố mẹ đồng ý là huỷ tắt máy. Biểu tượng khay hệ thống riêng: xanh ngọc trên máy con, tím trên máy bố mẹ. App Phụ huynh có thẻ **Tin nhắn** và **Hồ sơ của con**, báo ngay khi con nhắn hoặc bấm SOS. **Sửa lỗi:** app Phụ huynh không kết nối được máy con qua Tailscale (lỗi nhận kết nối của kênh từ xa), Gmail báo hết thời gian (đổi sang MailKit, thử cổng 587 rồi 465, ưu tiên IPv4), ntfy đến chậm (không còn phải xếp hàng sau email). |
| **0.5.5** | Rà soát và sửa lỗi: widget cuộn dọc được; xin thêm giờ liên tiếp (gộp yêu cầu); kết quả từng nút riêng; báo cáo phiên không lộ mật khẩu và không gửi chữ gõ qua ntfy; sửa các lỗi quyền admin tạm thời và widget bảo vệ. |
| **0.5.4** | **Quản lý bằng điện thoại** (cài Tailscale trên điện thoại): nút **Duyệt / Từ chối / Mở khoá / Trả lời** ngay trong thông báo ntfy; **bảng điều khiển web** để chat với con, duyệt yêu cầu, khoá/mở, +phút, tắt máy, xem màn hình con và báo cáo phiên. |
| **0.5.3** | **Tự cập nhật** từ GitHub khi máy con khởi động. **App tự chạy cho con** (UniKey/EVKey một chạm, chép vào Program Files, mở bằng tài khoản con). **Widget không tắt được** (chạy ở mức bảo vệ). **Xin quyền admin có thời hạn** (tài khoản quản trị tạm, tự xoá khi hết giờ). **Báo cáo phiên chi tiết** gửi khi con tắt máy: con làm gì, gõ gì, ở app nào (không ghi khi nhập mật khẩu). **Ảnh màn hình** kèm email/ntfy. Mở **Zalo bằng app**. Thiết kế lại **Góc của con**. |
| `NeNep.Agent` | Màn hình của con: thẻ nhỏ góc phải, nhắc 30 và 15 phút, đếm ngược 5 phút cuối, xin thêm giờ. **Mới:** Góc của con với Bài tập (chép bài cô giao trên Zalo, đánh dấu xong), Góc học tập (trang bố mẹ chọn theo độ tuổi), Tìm kiếm an toàn (lọc từ khoá xấu, mở Google ở chế độ an toàn, bố mẹ xem được). Báo khi app bị chặn. |
| `NeNep.Admin` | Ứng dụng phụ huynh, dùng ngay trên máy của con hoặc từ máy bố mẹ qua Tailscale. Hôm nay, yêu cầu, **báo cáo**, **bài tập**, lịch và giờ ngủ, app giải trí, **app & cài đặt**, **lọc web**, **góc học tập**, khoá hệ thống và kết nối từ xa, nhật ký, mật khẩu. Chạy ở khay hệ thống, báo khi con xin thêm giờ hoặc vi phạm giờ ngủ. |
| `NeNep.Ctl` | Dòng lệnh cho phụ huynh và kiểm thử tự động (`NeNep.Ctl help`), thêm `--host <máy>` để điều khiển từ xa. |
| `NeNep.Core` | Lịch, giờ ngủ, mật khẩu, chữ ký chính sách, kênh IPC. Có test. |

Lịch mẫu theo độ tuổi (bố mẹ chỉnh được):

| Tuổi | Ngày đi học | Cuối tuần | Giải trí cuối tuần | Giờ ngủ |
|---|---|---|---|---|
| 3–5 | 16:00–19:00, 30 phút | 08:00–19:00, 90 phút | 60 phút | 19:30 |
| 6–8 | 16:00–20:00, 90 phút | 08:00–20:00, 180 phút | 120 phút | 20:00 |
| 9–11 | 16:00–21:00, 120 phút | 08:00–21:00, 210 phút | 120 phút (08:00–11:30, 14:00–20:00) | 21:00 |
| 12–14 | 16:00–22:00, 150 phút | 08:00–22:00, 240 phút | 150 phút | 22:00 |
| 15–17 | 15:00–23:00, 180 phút | 08:00–23:00, 300 phút | 180 phút | 23:00 |

Ngày đi học không có giờ giải trí.

## Giờ ngủ hoạt động thế nào

1. Trước giờ ngủ 30 và 15 phút: biểu ngữ nhắc. 5 phút cuối: đếm ngược toàn màn hình (con được xem lại 45 giây để lưu bài).
2. Trong 30 phút cuối con được xin thêm 15 phút làm bài, mỗi tối một lần. Bố mẹ duyệt trong ứng dụng phụ huynh. Giờ thêm chỉ để học: app giải trí vẫn bị đóng.
3. Đến giờ ngủ: khoá phiên (bài đang mở không mất). Bố mẹ có thể chọn tắt máy thay vì khoá.
4. Cố tình vi phạm thì tắt máy và ghi một lỗi: đăng nhập lại sau khi đã khoá, cố đăng nhập sai nhiều lần, hoặc tắt màn hình Nề Nếp gần giờ ngủ. Máy để ở màn hình đăng nhập quá 2 phút trong giờ ngủ cũng tự tắt (không tính lỗi).
5. Tuần có từ 2 lỗi thì tuần sau giờ ngủ và giờ giải trí bớt 30 phút. Bố mẹ có thể bỏ qua.

Đổi múi giờ không có tác dụng: giờ được tính từ UTC theo múi giờ trong chính sách.

## Bảo mật

- Mật khẩu phụ huynh băm PBKDF2-SHA256 600.000 vòng. Sai 5 lần khoá 15 phút, lần sau gấp đôi, tối đa 24 giờ. Mã khôi phục 24 ký tự, hiện một lần.
- Lệnh quản trị cần cả hai: tiến trình Administrator đã nâng quyền và mã phiên 10 phút từ mật khẩu phụ huynh.
- `C:\ProgramData\NeNep` chỉ SYSTEM và Administrators đọc được. File chính sách có chữ ký HMAC; sửa tay sẽ bị phát hiện và dịch vụ quay về lịch mẫu an toàn.
- Màn hình của con chỉ nói chuyện với kênh do dịch vụ hệ thống giữ (kiểm tra session 0), nên không giả mạo được để lấy mật khẩu.
- Dịch vụ tự khởi động lại khi bị dừng và vẫn chạy trong Safe Mode.

Tài khoản của con phải là tài khoản Standard. Bố mẹ giữ một tài khoản Administrator riêng có mật khẩu.

## Cài đặt (2 máy)

| Máy | Bộ cài |
|---|---|
| Máy của con | `dist\NeNep-Setup-0.5.5.exe` |
| Máy bố mẹ | `dist\NeNep-Admin-Setup-0.5.5.exe` |

**Nâng cấp:** chạy bộ cài mới ngay trên máy con (tài khoản Administrator), không cần gỡ bản cũ. Bộ cài tự đóng widget, app Phụ huynh và dừng dịch vụ, chép bản mới (file nào còn bị giữ thì đổi tên sang một bên), rồi bật lại dịch vụ. Cài đặt, mật khẩu phụ huynh, lịch và dữ liệu của con được giữ nguyên. Có lỗi thì dịch vụ vẫn được bật lại và chi tiết ghi ở `C:\ProgramData\NeNep\install.log`. Máy có Deep Freeze đang đóng băng ổ C thì bộ cài cảnh báo trước, vì bản nâng cấp sẽ mất sau khi khởi động lại.

Hai máy nói chuyện với nhau qua Tailscale: xem hướng dẫn từng bước trong [docs/Tailscale.md](docs/Tailscale.md).

## Build từ mã nguồn

Cần .NET 10 SDK (hoặc Docker: `scripts\build-docker.ps1` build và chạy test trong container).

```powershell
.\scripts\build.ps1
```

Đóng gói hai bộ cài bằng NSIS (`makensis /INPUTCHARSET UTF8 installer\nenep.nsi` và `installer\nenep-admin.nsi`).

Cài thẳng bằng script thay vì bộ cài:

```powershell
.\scripts\install.ps1
```

Rồi mở **Ne Nep - Phu huynh** trong Start menu để chọn tài khoản của con, độ tuổi và đặt mật khẩu phụ huynh.

Gỡ cài đặt (cần mật khẩu phụ huynh để gỡ khoá trước):

```powershell
.\scripts\uninstall.ps1
```

## Thử trong Windows Sandbox

Không cần cài gì lên máy thật. Sandbox tự tải .NET SDK, build, chạy test, cài với chế độ tắt máy giả (chỉ ghi log), tạo tài khoản con `Bin` rồi kiểm tra các luồng chính, chụp màn hình vào `vm\out\run-1`.

```powershell
.\vm\start-sandbox.ps1
```

Sửa code xong muốn chạy lại trong cùng sandbox: tạo file `vm\out\rerun.txt`.

## Giới hạn hiện tại

- YouTube: Nề Nếp phân loại video theo **tiêu đề** cửa sổ trình duyệt (từ khoá học tập/giải trí, bố mẹ thêm được), không xem nội dung video. Video học tập đặt tiêu đề lạ có thể bị tính là giải trí; video giải trí giả tiêu đề học tập có thể lọt. Phút giải trí chỉ tính khi tab YouTube đang là tab hiện tại của cửa sổ.
- Đóng tab YouTube bằng cách đưa cửa sổ lên trước và bấm Ctrl+W; nếu không được sau 3 lần thì đóng cả cửa sổ trình duyệt.
- Chặn cài app dựa vào việc con dùng tài khoản Standard (Windows đã chặn cài vào Program Files) cộng với việc Nề Nếp đóng app chạy từ thư mục con ghi được. Chưa dùng AppLocker/WDAC.
- Lọc web là lọc theo tên miền và tìm kiếm an toàn, không đọc nội dung trang. Con dùng VPN hoặc trình duyệt lạ cài từ USB sẽ bị chặn ở bước chạy app, nhưng web proxy trong trình duyệt thì DNS gia đình chỉ chặn được phần lớn.
- Bài tập Zalo: chép tay vào Góc của con (Zalo không có cách đọc tin nhắn cho ứng dụng khác).
- Chưa có ứng dụng phụ huynh trên điện thoại (điện thoại nhận thông báo qua ntfy, điều khiển cần máy tính có Tailscale).
- Đóng băng của Nề Nếp chỉ trả về tài khoản của con và file con để ở vùng dùng chung, không phải đóng băng cấp ổ đĩa. Muốn đóng băng tuyệt đối dùng Deep Freeze.
- Không bật máy từ xa được. Chặn mạng xã hội theo tên miền và tên app: app lạ đổi tên có thể lọt nếu chạy từ chỗ được phép.
- Lịch sử web đọc từ Chrome, Edge, Cốc Cốc, Brave, Firefox của con; con xoá lịch sử giữa hai lần quét (10 phút) thì mất phần đó.
