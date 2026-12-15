# Đồng bộ log ký số từ các cụm moet về kho Mongo tập trung qua endpoint JWT, cảnh báo Telegram, chạy trên IIS

Dự án: services_alert_log (QI.LogKySoTelegram) + web moet (.NET 4.8) · 2026-11-04 đến 2026-12-07 · phiên 80dfccfb

## Tóm tắt

- Phiên dài (hơn một tháng) xoay quanh service .NET 10 quét log ký số và đẩy cảnh báo Telegram. Cách cũ là đọc thẳng Mongo của từng Sở.
- Đổi sang kiến trúc mới. Mỗi cụm moet mở endpoint `log.ashx` bảo vệ bằng JWT (hạn 5 phút). Service gọi từng endpoint, ghi log nguyên văn vào một collection tập trung `LogKySoTongHop`, rồi gửi Telegram.
- Làm theo quy trình brainstorm, viết spec, viết plan, rồi thực thi TDD ở cả hai repo (service và moet). Có nhiều vòng review bằng subagent và sửa theo review.
- Về sau phát sinh nhiều việc vận hành: lỗi HTTPS và IP khi cụm đứng sau F5, tin Telegram bị gửi trùng, tăng tốc đồng bộ, tự xóa log cũ, lọc mức log, chuyển sang chạy trên IIS, viết tài liệu HTML.
- Ràng buộc xuyên suốt: không `git commit` ở cả hai repo, không đọc hoặc in file chứa secret, code moet mới viết không có comment.

## Các việc đã làm (theo trình tự)

1. **Đổi tên service trong README (11-04).**
   - Yêu cầu: đổi `LogKySoTelegram` thành `QI.LogKySoTelegram`, đổi đường dẫn cài trên server.
   - Claude sửa `README.md`: lệnh `sc.exe`, `Get-Service`, bảng đầu file. Bọc đường dẫn có khoảng trắng trong dấu nháy. Lệnh `sc.exe create` chạy qua `cmd /c` để giữ nháy trong `binPath`.
   - Giữ nguyên tên project, tên file `.exe` và nguồn Event Log vì chúng lấy từ code.

2. **Giải thích cảnh báo "Chưa cấu hình Telegram:BotToken / ChatId".**
   - Nguồn: `QuetLogWorker` (BackgroundService chạy cùng process với web, đăng ký bằng `AddHostedService`). Không phải project Worker riêng.
   - Nguyên nhân thường gặp: `appsettings.Local.json` không nằm cạnh file `.exe` mà service đang chạy, hoặc file bị lưu thành `.json.txt`. Claude đưa ba lệnh PowerShell để kiểm tra.
   - File Local được nạp lại tự động, không cần restart service.

3. **Thiết kế tính năng đồng bộ qua endpoint (11-06).**
   - Yêu cầu: mỗi cụm moet có endpoint `/chukydientu/log`. Service khai báo danh sách endpoint trong appsettings, gọi từng cụm, ghi về Mongo dev rồi đẩy Telegram. Endpoint phải dùng JWT hết hạn sau 5 phút.
   - Claude đọc repo moet và phát hiện endpoint đã được viết sẵn nhưng chưa commit. Có `LogKySoDongBoBO.cs`, `LogKySoDongBoModule.cs`, lấy token qua `/token` bằng client_id/client_secret, JWT HS256 hạn 300 giây, khóa IP sau 10 lần sai trong 15 phút, tối đa 2000 bản ghi hoặc 8 MB mỗi trang, phân trang theo `_id`.
   - Quyết định chốt với user:
     - Giữ nguyên hướng endpoint đã viết.
     - Mongo dev là kho tập trung, giữ vĩnh viễn, chống trùng theo `_id`.
     - Ghi kho trước rồi mới gửi Telegram.
     - Log về muộn được vét lại mỗi 10 phút, đọc lại 70 phút gần nhất.
     - Cụm mới bắt đầu từ thời điểm thêm vào.
     - Môi trường dev của moet được coi như một cụm thật.
     - Bỏ hẳn cách đọc thẳng Mongo của Sở.
   - Claude viết spec `docs/superpowers/specs/2026-11-06-dong-bo-log-qua-endpoint-design.md`, nhờ subagent rà soát, rồi viết plan 9 việc (A1, A2 phía moet; B1 đến B7 phía service).

4. **Thực thi plan theo kiểu native, TDD (11-06 đến 11-09).**
   - Moet A1/A2: viết test MSTest cho endpoint, thêm `PROXY_TIN_CAY` (chỉ tin header `X-Forwarded-*` khi request đến từ proxy tin cậy). Thêm thuộc tính vào `SIGNING_REMOTE_API_DOMAIN.cs`.
   - Service B1: cấu hình cụm (`DsNguon`) và `MongoTongHop`, thêm validator (`CauHinhValidator.cs`). Xóa reader đọc thẳng Mongo của Sở.
   - B2: `EndpointCumClient` (xin token, giữ lại để dùng tiếp, thử lại một lần khi 401).
   - B3: `KhoTongHop` (ghi unordered, bỏ qua lỗi trùng khóa 11000). Test chạy trên `mongod` thật lấy từ gói `EphemeralMongo7` qua fixture tự viết (vì API gói cần driver 2.x, không dùng chung với driver 3.x).
   - B4: `DongBoService` (đồng bộ theo mốc, vét lại). Phát hiện `Sao` của state store không sao chép trường mới, đã sửa kèm test.
   - B5: nối hai chặng (đồng bộ và cảnh báo) vào worker, tách đăng ký DI sang `DangKyDichVu.cs`.
   - B6: trang tổng quan hiển thị trạng thái đồng bộ.
   - B7: cập nhật README (Phần B viết lại, thêm D10 hướng dẫn chuyển đổi), `TAI-LIEU-KY-THUAT.md`, file mẫu `deploy/appsettings.Local.mau.json`.
   - Chặng cảnh báo đọc kho theo `ID_NHAN` (ObjectId do service gán theo thứ tự về kho), để log về muộn vẫn được gửi và mỗi giao dịch chỉ gửi một lần.

5. **Review code lần 1 và sửa (11-09).**
   - Critical: chặng cảnh báo dựa vào `ID_NHAN`, nên log cũ nhiều ngày chép bù sau sự cố sẽ bị gửi dồn lên Telegram. Sửa bằng cách bỏ qua log có thời điểm gốc (theo `_id`) cũ hơn `TonDongToiDaGio`.
   - Important: vét lại bị cắt ở 10.000 bản ghi mà không báo gì. Thêm con trỏ `IdVetLaiDangDo` để đọc tiếp.
   - Important phía moet: proxy cùng máy (loopback) kèm header proxy vẫn bị coi là local và bỏ qua kiểm tra HTTPS. Sửa để loopback có header proxy chỉ được tin khi `127.0.0.1` nằm trong `PROXY_TIN_CAY`.

6. **Sửa lỗi 404 của endpoint mà không đụng `Web.config` (11-09).**
   - Triệu chứng: gọi `/chukydientu/log` trả 404 rỗng.
   - Nguyên nhân: module đăng ký bằng `PreApplicationStartMethod` và `RegisterModule`, cộng với routing, không bao giờ chạy với URL không có đuôi. IIS trả 404 trước khi tới code .NET.
   - Cách sửa: dùng file `ChuKyDienTu\log.ashx` một dòng trỏ tới `LogKySoDongBoHandler`. URL đổi thành `log.ashx` (lấy log) và `log.ashx/token`. Phân biệt token và log theo phần path sau `log.ashx`. Service đổi đường dẫn trong `EndpointCumClient`. Đã gọi thử trọn luồng trên site dev.

7. **Đổi sang một collection chung `LogKySoTongHop` (11-09).**
   - Yêu cầu: kho tập trung là một bảng `LogKySoTongHop`, còn `LogKySo` ở cụm tiếp tục tự xóa sau 30 ngày.
   - Thay vì mỗi cụm một collection `LogKySo_<Ma>`, giờ tất cả ghi chung, phân biệt bằng `MA_CUM`. Khóa mới `MongoTongHop:Collection` (mặc định `LogKySoTongHop`). Cấm đặt tên `LogKySo`, tên rỗng, ký tự lạ hoặc bắt đầu bằng `system.`. Thêm index `MA_CUM_1_ID_NHAN_1`, trang tổng quan hiện `database / collection`.
   - Quy tắc "không được dùng database `BGD_CHU_KY_DIEN_TU_LOG`" bị bỏ vì sai: TTL của moet chỉ gắn trên collection `LogKySo`, không gắn lên cả database. Dùng chung database để test là an toàn.
   - Khi user báo "không thấy log", Claude kiểm tra và thấy có hai collection khác nhau chỉ vì hoa/thường (`LogKySoTongHop` có dữ liệu, `logkysotonghop` rỗng). Ngoài ra service chỉ chép log từ lúc bắt đầu. Claude đưa lệnh mongosh để backfill.

8. **Review lần 2 (collection chung) và sửa.**
   - Sửa validator tên collection (không được bắt đầu bằng `.`), kiểm tra `Database` (không dấu cách, `.`, `/`, `$`, tối đa 63 ký tự, tự cắt khoảng trắng). Thêm test với `Collection` tùy biến.
   - Phát hiện hai cụm cùng nguồn thì log bị gán nhầm `MA_CUM`. Đã sửa:
     - Trùng `Url` bị validator bắt.
     - Cùng Mongo moet nhưng khác URL thì phát hiện lúc ghi: `GhiAsync` trả `KetQuaGhi(SoMoi, DsCumKhac)` và hiện lỗi lên dashboard.
   - Mặc định `Database` giữ là `BGD_CHU_KY_DIEN_TU_LOG`, tài liệu và file mẫu đã đồng bộ lại.

9. **Review code moet (11-09) và sửa.**
   - JWT, so sánh hằng thời gian, phân trang theo `_id`, fail-closed khi thiếu cấu hình đều được đánh giá tốt.
   - Hai điểm nên sửa, đã sửa:
     - `IP` để trống thì cho mọi IP. Nay bắt buộc điền, muốn mở thì ghi `IP="*"`.
     - `TaoJson` nằm ngoài `try`, nên một bản ghi hỏng làm kẹt đồng bộ cụm. Nay trả 503 `loi_doc_mongo` và log `_id`.
   - Các điểm nhỏ đã sửa:
     - Int64 giữ kiểu bằng `$numberLong`.
     - `X-Forwarded-Proto` kiểu `https, https`.
     - Đọc `client_secret` qua `Request.Unvalidated`.
     - Giới hạn log cảnh báo IP lạ theo 15 phút.
     - Timeout Mongo 20 giây.
     - `tu`/`den` ngoài 1970 đến 2106 trả 400.
     - Đọc dư 1 bản ghi để `conNua` chính xác.
     - NaN/Infinity ghi dạng `$numberDouble`.
     - Gộp IPv6 theo /64.
     - UUID kiểu 04 giữ nguyên.
     - `X-Forwarded-For` có giá trị không phải IP thì từ chối.

10. **Bảy cải tiến theo yêu cầu (11-09).**
    - Moet:
      - Xóa bộ đếm sai khi đăng nhập đúng (`BoDemSaiDangNhap`).
      - Bỏ port khi so IP (`ChuanHoaIp`).
      - Nén gzip trang log.
    - Service:
      - Đồng bộ song song bằng `SemaphoreSlim`, khóa `QuetLog:SoCumDongBoSongSong` (mặc định 5, cho phép 1 đến 16).
      - Chu kỳ riêng từng cụm: cụm ít log quét thưa (`ChuKyThuaGiay`), cụm lỗi backoff 30, 60, 120, 240 rồi tối đa 300 giây, 429 tạm ngừng 15 phút.
      - Thêm index `MA_GIAO_DICH`, `{MA_TRUONG, THOI_GIAN_TAO}`, `{LOG_LEVEL, THOI_GIAN_TAO}` và vài index khác.
      - Trang tra cứu `/TraCuu`: lọc theo cụm, trường, mã giao dịch, mức log, khoảng thời gian; xem chi tiết `REQUEST_MODEL`/`RESPONSE_MODEL`. Không có đăng nhập nên chỉ mở trên server.

11. **Review lần 3 (service và moet) và sửa.**
    - S1: lỗi một index tra cứu không còn làm dừng đồng bộ. Lúc ghi chỉ tạo 2 index cần thiết, 5 index tra cứu tạo nền bởi `TaoIndexTraCuuService` (file `Services/IndexTraCuu.cs`) và thử lại sau 10 phút.
    - S2: mỗi cụm đồng bộ xong thì cảnh báo ngay, đi qua một khóa chung để giữ khoảng cách tin.
    - s1 đến s8: backoff cho lỗi "sauId không tiến", reset lịch khi đổi cấu hình cụm (lưu dấu băm, không lưu secret), chỉ cụm khai báo sau bị bỏ khi trùng, trang tra cứu báo lỗi gọn (503, không lộ mật khẩu), sắp xếp phụ theo `_id`, sửa tài liệu và thêm test.
    - Phía moet: file test `LogKySoDongBoBOUnitTest.cs` bị mất trên ổ đĩa (không rõ nguyên nhân). Claude khôi phục từ object git, chép lại vào repo, rồi sửa các điểm nhỏ.

12. **Sự cố vận hành trên cụm dev (11-10).**
    - Câu hỏi HTTPS: gọi qua F5 vẫn bị 403 `can_https` (xem mục Lỗi bên dưới). Claude thêm cờ `BO_KIEM_TRA_HTTPS` ở moet (`SIGNING_REMOTE_API_DOMAIN.cs`, `LogKySoDongBoBO.cs` hàm `BoKiemTraHttps`, `LogKySoDongBoModule.cs`).
    - Tin Telegram bị gửi trùng: xem mục Lỗi.
    - INFO vẫn về kho: thêm khóa `QuetLog:MucLogDongBo` (mặc định `ERROR,WARN`, để trống thì chép mọi mức) và lọc ngay trước khi ghi kho, ở `DongBoService.GhiKhoAsync`. Mốc vẫn tiến qua các log INFO bị bỏ.
    - Theo yêu cầu "nếu có mức log rồi thì bỏ": gỡ `Telegram:MucLog`. Chặng Telegram dùng chung `QuetLog:MucLogDongBo`.

13. **Tăng tốc đồng bộ (11-10 đến 11-11).**
    - Đo thực tế: log về kho trễ 164 đến 194 giây vì endpoint moet có `KHOANG_LUI_AN_TOAN` cố định 3 phút khi đọc theo `THOI_GIAN_GHI`.
    - Thử cách A (đọc nhanh theo `_id` kèm con trỏ thời điểm ghi). User không muốn gọi hai lần nên đã gỡ A bằng cách sửa tay từng chỗ, vì `git checkout` bị chặn.
    - Cuối cùng chỉ sửa một dòng ở moet: `KHOANG_LUI_AN_TOAN = TimeSpan.FromSeconds(90)` (từ 3 phút). Lý do: lớn hơn thời gian chờ ghi Mongo tối đa của moet (60 giây) cộng 30 giây dư cho lệch giờ. Log về sau khoảng 90 đến 105 giây.
    - Đã thử rồi gỡ biến thể `KHOANG_LUI_GIAY` cấu hình được.

14. **Gộp dòng trùng trong tin Telegram (11-10 đến 11-11).**
    - Sửa `TinTelegramBuilder.TaoNoiDung`: các dòng cùng mức và cùng nội dung chỉ hiện một lần, kèm số lần (ví dụ `✗ Lỗi ×3`). Dòng đầu tin vẫn đếm đủ. Sửa test cắt tin quá dài cho dùng nội dung khác nhau.

15. **Chú thích appsettings (11-11).** Ghi chú inline từng khóa trong `src/LogKySoTelegram.Web/appsettings.json` (đúng ý user "ghi chú viết song song với hàng"). Thêm test nạp file thật để chắc chú thích không làm hỏng việc đọc cấu hình.

16. **Tài liệu HTML (11-18).**
    - Viết `docs/log-ky-so-van-hanh.html` theo bố cục mẫu (mục lục trái, sơ đồ Mermaid, bảng). Gồm tổng quan, phía moet, phía service, cấu hình, cài đặt service, cài CI/CD (Bitbucket Pipelines), vận hành, xử lý sự cố, giới hạn, vị trí code.
    - Số liệu được soát lại từ code.
    - Phần cài đặt gộp chung vào cùng file (mục 11 và 12).

17. **Mức log mặc định ở moet (11-25).** Không khai báo `LOG_KY_SO_LEVEL` thì chỉ ghi `ERROR`. Thêm `MUC_LOG_MAC_DINH`, `LaMucLogDuocGhi` trong `LogKySoBO.cs`, `IsLogLevelEnabled` gọi hàm này. Cập nhật tài liệu HTML.

18. **Sửa theo review PR của nhánh log ở moet (11-30).**
    - Danh sách Form và Người dùng lọc theo Từ ngày/Đến ngày (mặc định hôm nay, tối đa 31 ngày).
    - Trần RAM 200 MB khi gom log theo tiến trình, dùng `MemoryCache` riêng.
    - Số ngày lưu log cấu hình qua `LOG_KY_SO_SO_NGAY_LUU` (1 đến 365, mặc định 30, cập nhật TTL bằng `collMod`).
    - Đếm tối đa 10.000 bản ghi, `ToJsonLog` cắt ngay khi dựng JSON.
    - Endpoint giải phóng `RawBsonDocument` và ghi phản hồi theo từng bản ghi.
    - JS gộp lý do ngắt ký thành một lần gọi.
    - Xóa hàm không dùng.
    - Đã bỏ comment do nhánh thêm.
    - Chuyển `LogKySoViewModel` sang `BGD_BO/ChuKyDienTu/Mongo/Model/`. `LogKySoHelper` và handler `GhiLyDoNgatKy` phải ở lại web Trường (dùng `App_Code`).

19. **Tự xóa log cũ ở service (11-30).**
    - Yêu cầu: log trong kho xóa sau một tuần, có cấu hình.
    - Thêm khóa `MongoTongHop:SoNgayLuu` (mặc định 7, 0 đến 3650, 0 là giữ mãi). Service tạo index TTL `THOI_GIAN_NHAN_TTL` trên `THOI_GIAN_NHAN`. Dịch vụ nền `XoaLogCuService` (`Services/XoaLogCu.cs`) kiểm tra index lúc khởi động và mỗi giờ: tạo nếu thiếu, sửa bằng `collMod` nếu khác số ngày, bỏ index nếu 0.
    - 13 test mới, tổng 246/246. Cập nhật README, TAI-LIEU, HTML.

20. **Dọn code service (11-30).**
    - Chuyển các lớp dữ liệu sang `Models/`. Theo yêu cầu sau đó, chỉ giữ `LogTrongKho` và `TrangThaiNguon` ở `Models/`, các lớp khác trả lại file cũ.
    - Lọc toàn bộ comment trong `.cs` và `site.js` (236 comment, 33 file), trừ `appsettings*.json`. Có kiểm tra code ngoài comment không đổi.

21. **Chạy trên IIS thay cho Windows Service (11-30).**
    - Yêu cầu: bật IIS thay vì tạo service, deploy vẫn tự cập nhật code.
    - Claude sửa `deploy/deploy.ps1` (mặc định deploy IIS, có `-CheDo Service` để quay lại) và thêm `deploy/cai-iis.ps1`. Hai script đọc app pool, thư mục và cổng từ site IIS có sẵn tên `SERVICE_LOG` (cổng 3008). Cài một lần: tắt service cũ (Disabled), app pool `AlwaysRunning`, idle timeout 0, không recycle định kỳ, 1 process, Preload, cấp quyền.
    - Sau khi user chạy lệnh, `deploy.ps1` còn được sửa để đặt service cũ về Disabled kể cả khi đang Stopped.
    - Không cần sửa `bitbucket-pipelines.yml`.
    - Claude tư vấn danh sách file cần commit (`deploy.ps1` bắt buộc; `cai-iis.ps1`, README, TAI-LIEU, HTML nên commit).

22. **Giải đáp cấu hình `LOG_KY_SO_DONG_BO` (12-01) và lỗi cụm HCM (12-04).** Xem các mục Lỗi và Quyết định bên dưới.

23. **Kiểm tra bản deploy trên server (12-07).** User thấy thư mục server chỉ có file build, không có `.cs`. Claude xác nhận đó là bình thường (`dotnet publish` biên dịch vào dll). Giờ file dll khớp thời điểm pipeline deploy. Phát hiện `appsettings.json` trên server bị sửa tay, sẽ bị ghi đè ở lần deploy sau; cấu hình riêng phải đặt trong `appsettings.Local.json`.

## Lỗi / nguyên nhân / cách sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Log cũ nhiều ngày bị gửi dồn lên Telegram sau khi cụm hồi phục | Chặng cảnh báo đọc theo `ID_NHAN` (thời điểm về kho), không phải thời điểm gốc | Bỏ qua gửi Telegram nếu thời điểm gốc theo `_id` cũ hơn `TonDongToiDaGio`, vẫn lưu kho |
| Vét lại bỏ sót log trên cụm lớn | Mỗi lượt vét lại đọc lại từ đầu và bị cắt ở 10.000 bản ghi | Lưu con trỏ vét lại `IdVetLaiDangDo` |
| Endpoint trả 404 rỗng khi gọi `/chukydientu/log` | Module tự đăng ký không chạy với URL không có đuôi, IIS trả 404 trước | Dùng `log.ashx`, không sửa `Web.config` |
| `Database` bị chặn dù user muốn dùng chung để test | Quy tắc sai: TTL chỉ gắn trên collection `LogKySo` | Bỏ quy tắc chặn |
| Dashboard thấy `LogKySoTongHop` ít bản ghi hơn `LogKySo` | Có collection `logkysotonghop` viết thường (rỗng), và service chỉ chép log từ lúc bắt đầu | Mở đúng collection; backfill bằng mongosh nếu cần |
| 403 `can_https` khi cụm đứng sau F5 | F5 giải mã TLS rồi chuyển HTTP vào IIS. `PROXY_TIN_CAY` trống và không có `X-Forwarded-Proto: https` | Điền IP F5 vào `PROXY_TIN_CAY` và nhờ quản trị F5 gắn header; hoặc dùng `BO_KIEM_TRA_HTTPS="1"` cho dev |
| 403 `ip_khong_duoc_phep` dù đã điền IP máy service | Khi qua F5 hoặc NAT, moet thấy IP của thiết bị trung gian, không phải IP máy service | Xem dòng log `từ chối IP ...` ở moet để biết IP thật, hoặc dùng `IP="*"` khi thử; không gọi vòng qua F5 nếu service cùng máy (có thể dùng binding `localhost`) |
| Cụm HCM vẫn lỗi dù đã cấu hình | `BO_KIEM_TRA_HTTPS="0"` nghĩa là vẫn kiểm tra HTTPS, và `PROXY_TIN_CAY` trống | Đặt `"1"`, hoặc khai báo F5 trong `PROXY_TIN_CAY`; sửa trên từng máy web rồi recycle app pool (moet cache cấu hình) |
| Tin Telegram giống hệt nhau gửi hai lần | Hai bản service cùng chạy (laptop và server) cùng đọc một kho, mỗi bản có file trạng thái riêng. Nhận ra qua 5 byte tiến trình khác nhau trong `ID_NHAN` | Chỉ chạy một bản; đã đề xuất thêm khóa lease trong Mongo (chưa làm) |
| INFO vẫn về kho dù Telegram chỉ gửi ERROR,WARN | Chặng đồng bộ chép mọi mức, `Telegram:MucLog` chỉ chọn giao dịch để gửi; moet còn cache cấu hình | Thêm `QuetLog:MucLogDongBo`; recycle app pool moet |
| Đồng bộ chậm khoảng 3 phút | Endpoint moet lùi cố định 3 phút khi đọc theo thời điểm ghi | Giảm `KHOANG_LUI_AN_TOAN` còn 90 giây |
| Test project moet không build, file test biến mất | Không rõ (có thể do thao tác git bên user) | Khôi phục từ object git |
| `aspnet_compiler` dừng ở lỗi có sẵn trong `ucSoDiemBoMonV2.ascx` | Lỗi cũ, không do thay đổi này | Không sửa; trang Log ký số cần user mở thử sau khi đăng nhập |
| `appsettings.json` trên server bị mất chỉnh sửa sau deploy | Sửa tay file nằm trong bản publish | Đặt cấu hình riêng trong `appsettings.Local.json` |

## Quyết định & lưu ý quan trọng

- **Không commit:** user tự test và commit ở cả hai repo. Claude từng lỡ commit ở moet và service, sau đó gỡ lại (reset về commit cũ, để thay đổi dạng chưa commit). `git checkout` bị chặn nên phải đảo thay đổi bằng script rồi so lại với bản commit.
- **Secret:** không mở hoặc in `appsettings.xml`, `Web.config` của moet, `appsettings.Local.json` của service. `appsettings.xml` từng bị staged và phải bỏ ra bằng `git restore --staged` trước khi commit. `Web.config` của web Trường chứa key hạ tầng và mật khẩu dạng chữ thường trong repo (đã cảnh báo user). Cấu hình mẫu từng bị dán vào chat cùng secret cụm dev; Claude khuyên sinh bộ khóa mới cho cụm thật, không dùng chung với dev.
- **Kiến trúc hai chặng:**
  - Đồng bộ: gọi endpoint, ghi kho, rồi lưu mốc.
  - Cảnh báo: đọc kho theo `ID_NHAN`, giữ nguyên bản ghi và mốc cũ khi gặp trùng khóa.
  - Mỗi cụm có `try/catch` riêng, một cụm lỗi không dừng cụm khác.
- **Chỉ chạy một bản service**, nếu không Telegram nhận mỗi tin hai lần.
- **`IP` vs `PROXY_TIN_CAY`:**
  - `IP` là danh sách máy được phép gọi (máy service), theo IP mà moet nhìn thấy.
  - `PROXY_TIN_CAY` là các thiết bị trung gian mà moet tin header `X-Forwarded-*`.
  - `IP` để trống thì endpoint đóng (404). `IP="*"` cho mọi IP, chỉ còn `CLIENT_SECRET` và JWT bảo vệ.
- **Quy ước code moet:** code mới viết không có comment. Mọi chỉnh sửa moet đều test tạm rồi xóa test tạm, trả `csproj` về nguyên trạng khi test không thuộc phạm vi.
- **Build moet bằng dòng lệnh:** cần `MSBuild /t:Restore` một lần và cờ `/p:GenerateSerializationAssemblies=Off` (lỗi SGEN với Chilkat x64 có từ trước).
- **CI có thể đỏ:** test kho chạy `mongod` bản Linux trong image `dotnet/sdk:10.0` của Bitbucket, chưa kiểm được image có đủ thư viện.
- **Ba hạn chế đã biết:**
  - Log ghi bù muộn hơn 70 phút thì sót.
  - Một giao dịch có thể ra hai tin Telegram nếu log về muộn.
  - Khoảng lùi 90 giây không bao phủ máy web lệch giờ quá 30 giây (khi đó phải chờ lần vét lại, tối đa khoảng 10 phút).
- **Triển khai:** sửa `BGD_BO.dll` thì phải chép lên từng cụm và recycle app pool. Cụm thật cần điền `IP` và nên dùng `LOG_KY_SO_LEVEL=WARN,ERROR` (mặc định mới là chỉ ERROR).
- **Deploy lần đầu của `SoNgayLuu`:** Mongo sẽ xóa ngay log quá 7 ngày. Cần đặt 0 hoặc số lớn hơn trong `appsettings.Local.json` nếu muốn giữ dữ liệu cũ.

## Việc còn dở

- Đề xuất khóa lease trong Mongo để chống chạy hai bản service (user chưa đồng ý làm).
- Nhờ quản trị F5 gắn `X-Forwarded-For` và `X-Forwarded-Proto: https`, rồi chuyển `BO_KIEM_TRA_HTTPS` về `0` ở cụm dev và HCM.
- Đổi `IP="*"` thành IP thật của service ở các cụm thật; sinh bộ `CLIENT_SECRET`/`JWT_KEY` riêng cho cụm HCM và sửa khóa tương ứng ở service.
- Chuyển các chỉnh sửa tay trong `appsettings.json` trên server sang `appsettings.Local.json`.
- Mở thử trang Log ký số trên site dev sau khi đăng nhập (chưa kiểm do site không chạy lúc đó, và `aspnet_compiler` dừng ở lỗi có sẵn).
- Cập nhật `TAI-LIEU-KY-THUAT.md` cho khớp chế độ đồng bộ theo thời điểm ghi (file HTML đã có).
- Chạy pipeline Bitbucket trên nhánh để kiểm tra bước test với `mongod` trên CI.
- Dọn thủ công trong Mongo dev: collection rỗng `logkysotonghop` (viết thường), `LogKySo_HN` (dữ liệu bản cũ), INFO đã chép trước đó (`deleteMany({LOG_LEVEL:"INFO"})`).
