# Triển khai worker `QI.Worker.ChuKyDienTu`, review, API và giao diện quản lý giao dịch

Dự án `api_ket_noi_csdl` · 2026-12-07 đến 2026-12-15 · phiên `dd8436a0`

## Tóm tắt

- Triển khai worker `QI.Worker.ChuKyDienTu` (thư mục `Area/WORKER/CKDT/`) gửi hai loại sự kiện lên Cổng Giáo dục số: "chữ ký số của trường" và "tiến độ học bạ theo lớp". Làm bằng subagent theo từng task, có review độc lập sau mỗi chặng.
- Qua nhiều vòng review (`/qig-dev-dotnet:review-code`, `/superpowers:requesting-code-review`), sửa các lỗi logic gửi (cờ "đã gửi hôm nay", 401, Mongo mất kết nối, trùng gói, so khớp mã), dọn code thừa và comment.
- Test ổn định ở 379, rồi 392, 396 và 440 test CKDT pass. Worker build 0 lỗi.
- Ngày 2026-12-10 đến 12-14: thiết kế giao diện quản lý giao dịch gửi Cổng, viết bộ API `api/cong-gd-so/giao-dich` (6 endpoint), dựng giao diện HTML/JS/CSS, chạy thử với dữ liệu Mongo dev và tách sang nhánh riêng.
- Ngày 2026-12-15: bổ sung 7 index Mongo cho API giao dịch vào script tạo collection. Người dùng chưa thấy index vì mới chỉ ghi vào script, chưa chạy trên DB.

## Các việc đã làm

### Chặng 1. Triển khai worker (2026-12-07 đến 12-09)

1. Đổi `CKDT.sln` sang `CKDT.slnx` (3 project, đường dẫn `../../../`), xoá `.vs/CKDT`. Giải thích khác biệt `.sln` và `.slnx`, và vì sao worker không cần `QI.Presentation.Common`.
2. Tách bảng chi tiết thành `CKDT_GOI_TIN_CHI_TIET_CHU_KY_SO` và `CKDT_GOI_TIN_CHI_TIET_THONG_KE`, nén JSON và GZip (tái dùng `CompressStringHelper.Zip/Unzip` cho `JsonGzipHelper`). Đổi tên `Nen/GiaiNen` thành `Compress/Decompress`, `CongGdEvent` thành `GatewayEvent`.
3. Task 5/5b (SQL): đọc `CKDT_TRUONG_CON_DAU`, `CKDT_NHAN_SU_CHU_KY`, `CKDT_HOC_BA_DIEN_TU`, `LOP`, `NHAN_SU`. Dùng `KhongCoConnectionNamHocException` để phân biệt "DB rỗng" với lỗi SQL tạm thời.
4. Task 9: một tiến trình gửi nhiều Sở tuần tự, mỗi Sở có scope DI riêng, secret khai theo mã Sở. Lỗi kết nối dừng bước của Sở đó. Tiến độ học bạ chưa tạo hết gói thì trả `LoiKhac` (thử lại tối đa 6 lần mỗi ngày).
5. Task 10: log ra console, giá trị mặc định đặt trong code (`DA_DUYET`, `DA_KY`, `GuiSoHocBaThuHoi=true`). Thêm rồi bỏ chế độ chạy thử `ChayThu`.
6. Task 11 (dọn code thừa): xoá `IsLoiKetNoi`, `GoiDaXuLyXong`, `KiemTra()` và getter cũ; gộp hai service tra DB thành một; gộp hằng số; thu gọn interface chỉ còn `ChayChuKyAsync`. Giữ package `Microsoft.Extensions.Http` 9.0.10 ở csproj worker (bỏ ở `QI.Service` làm worker chạy bản 8.0).
7. Task 12: gộp `CongGdChuoi`, `CongGdThoiGian`, `LoaiGoiTin`, `UuidV7` vào `QI.Core/Helper/GatewayHelper.cs`.
8. Đối chiếu với mã C# mẫu của Cổng: xác nhận `/push-scopes` trả mảng trong `data`, thêm test bộ dữ liệu thử `POST /events`, đổi tên hàm theo mẫu (`SendSignedAsync`, `MessageOf`, `MaxAttempts`, `MaxDelaySeconds`, `Sign`).
9. Sắp xếp theo quy tắc đặt tên của người dùng: `CongGdClient` thành `CongGdClientService`, `CongGdSigner` thành `CongGdHelper.Sign`; thay "4.14/4.15" bằng tên sự kiện ở log, comment và README (111 chỗ trong 26 file).
10. Review toàn bộ bằng agent độc lập và sửa theo từng đợt:
    - Sắp `GetGoiTinCanGuiLaiAsync` theo `NGAY_GUI_GAN_NHAT` tăng dần.
    - Log số gói bị bỏ; encoder `UnsafeRelaxedJsonEscaping`; `Retry-After` kẹp 1 đến 60 giây; push-scopes chỉ nhận 200; bỏ qua gói của loại sự kiện đang tắt; `CancellationToken` cho đọc Mongo; lỗi validator Mongo (mã 121) hoặc body quá lớn thì chuyển 03 với `INVALID_EVENT`; `log4net` mức `INFO`.
    - Dừng loạt khi 5xx hoặc 429 kéo dài (`CkdtGoiTinHelper.LaLoiCongTamThoi`).
    - Đổi `GuiNhieuSoService` thành `CkdtDieuPhoiService`, cuối cùng `CkdtMultiSoService`.
11. Lưu thông tin chứng thư (serial, tên chủ thể, nhà phát hành, ngày hiệu lực và hết hạn) vào `DATA_CHU_KY_SO` (`DS_CHUNG_THU_TO_CHUC`, `DS_CHUNG_THU_NHAN_SU`), chỉ ở Mongo, không gửi Cổng. Lý do: hợp đồng sự kiện của Cổng chỉ có 4 trường, cấm gửi khoá riêng và bị giới hạn body. Không lưu `APP_SECRET`, `PUBLIC_KEY`, `CHU_KY_SO_DATA`, ảnh, `CHU_THE_CMND`.
12. Thêm cờ dừng theo lượt cho từng Sở (kết quả mới `BoQuaLoiCong`), khoá gộp chứng thư không serial, ghi chú ngày hiệu lực theo giờ Việt Nam.
13. Đổi thời gian giữ dữ liệu Mongo từ 180 ngày về 30 ngày cho cả gói và chi tiết (`SoNgayGiuGoi`, `SoNgayGiuChiTiet`). Bản ghi cũ giữ ngày xoá cũ, cần một lệnh `updateMany` do DBA chạy (đã ghi ở mục 29 của tài liệu thiết kế, chưa chạy).
14. Đổi `CkdtQuyetDinhGuiHelper` thành `CkdtXuLyGuiHelper` (dùng `git mv`).
15. Giải thích cấu hình: `GioGuiToanBo` là giờ trong ngày theo giờ Việt Nam (HH:mm), `ChuKyQuetPhut` là chu kỳ quét; `TimeoutGiay` 30 (kẹp 5 đến 120); `SoLanTuGuiLaiLoiKetNoi` 10 (1 đến 50, tính cả lần gửi đầu); `NguongGiamToiDaPhanTram` 30 (1 đến 100, chỉ áp dụng cho chữ ký số của trường).

### Chặng 2. Review `/qig-dev-dotnet:review-code` (2026-12-10)

Ba agent review song song khoảng 5.000 dòng; kết quả: 1 mục chặn (secret trong `appsettings.json` của worker, người dùng nói sẽ tự gỡ trước khi commit), 9 cảnh báo, vài gợi ý. Người dùng yêu cầu sửa tất cả trừ mục chặn. Đã sửa:

- 401 từ Cổng dừng phần còn lại của lượt cho Sở đó, kể cả bước gửi lại; đổi tên `La401` thành `LaLoiXacThucCong`.
- Chữ ký số của trường gặp `LoiKhac` thử lại tối đa 6 lần mỗi ngày (hằng `SoLanThuLaiLoiKhacMoiNgay`). Cờ "đã gửi hôm nay" chỉ gán khi Cổng đã nhận ít nhất một gói.
- Mongo mất kết nối thì dừng loạt, log lỗi tối đa một lần mỗi ngày.
- `POST /events` thử tối đa 3 lần, chỉ khi chưa kết nối được hoặc nhận 429/503; timeout, 500, 502, 504 không thử lại ngay vì Cổng có thể đã nhận (bước 3 gửi lại cùng `eventId` ở chu kỳ sau). `GET push-scopes` vẫn 5 lần. HttpClient không theo redirect, đọc response tối đa 2 MB.
- So khớp mã trạng thái và mã trường không phân biệt hoa thường, có trim.
- Tra `LOP` hoặc `NHAN_SU` có ID mà không ra dòng nào thì báo `LoiKhac`.
- Validator từ chối ghi kết quả thì không ghi đè lỗi thật của chi tiết 04.
- Job dọn `CKDT_GOI_TIN_DATA` đọc theo cursor, thêm 2 index, dọn chunk GridFS mồ côi mỗi tuần; giành gói trước khi gửi để hai worker không gửi trùng; tính mốc "giảm đột ngột" theo lô; `GuiNamHocTruocDenNgay` chỉ nhận 08-01 đến 12-31; truyền `CancellationToken` xuống SQL.
- Không sửa: đường dẫn ký HMAC (`/events`, đúng theo spec). Sau đó người dùng yêu cầu chuyển `LopNhanSuBoGiaoDucDBService` vào `LopDBService` và `NhanSuDBService` (mỗi service thêm một constructor ngắn để worker không phải đăng ký thêm). Kết quả: 392 test pass.

### Chặng 3. Câu SQL kiểm tra dữ liệu và đối chiếu dữ liệu thật (2026-12-10 đến 12-11)

- Viết câu truy vấn đếm theo từng trường: số chữ ký số của trường (CKS) và số chứng thư nhân sự (CTS), dùng cùng điều kiện lọc với worker. Sửa lỗi "Cannot perform an aggregate function on an expression containing an aggregate or a subquery" bằng cách tính cờ hợp lệ trong subquery trước khi `SUM`. Công cụ SQL của người dùng chỉ cho một câu `SELECT` duy nhất (không `DECLARE`, không `;`), nên viết bản một câu. Làm tương tự cho tiến độ học bạ (2026-12-14).
- Worker không lấy được connection CKDT năm học vì `root_database.json` không nằm cạnh file `.csproj` của worker. Hướng dẫn chép file từ project worker cũ sang thư mục project mới (không chép vào `bin`).
- Theo yêu cầu, worker lấy connection Mongo từ `root_database.json`, mục `BGD_CHU_KY_DIEN_TU_CONNECTIONS` rồi `MONGODB_CONNECTIONS`. Worker dùng `CONNECTION_WRITE` (không có thì `DefaultConnection`); API tra cứu dùng `CONNECTION_READ`, gửi lại dùng `CONNECTION_WRITE`. Có thêm test DI trong `WorkerDiTest`.
- Hướng dẫn xem dữ liệu nén trong Compass/mongosh: dữ liệu `DATA_CHU_KY_SO` là JSON nén GZip rồi base64 (chuỗi bắt đầu `H4sI`); nội dung request/response nằm ở GridFS bucket `CKDT_GOI_TIN_DATA_FS`.
- Giải thích mã trả về của Cổng: HTTP 202 kèm `message: "OK"` là thành công (nhận trước, xử lý sau); kết quả thật nằm ở `data.results[0].status` (`ACCEPTED`, `PARTIALLY_ACCEPTED`, `REJECTED`). Lỗi được ghi ở `ERROR_CODE {CODE, MESSAGE}` của gói và chi tiết.
- Sửa lỗi tiếng Việt thành dấu `?` trên console: `Program.cs` chuyển console sang UTF-8.
- Chiều 2026-12-11 worker báo timeout tới cả SQL và Mongo dev. Kết luận: lỗi mạng tới server dev (VPN, IP bị đổi hoặc firewall), không phải lỗi code; sáng cùng ngày vẫn chạy.

### Chặng 4. Giao diện và API quản lý giao dịch (2026-12-10 đến 12-14)

1. **Thiết kế UI/UX** (artifact tương tác dữ liệu mẫu). Người dùng chỉnh qua nhiều vòng: bố cục bộ lọc 5 ô, tab loại (Tất cả, Chữ ký số của trường, Tiến độ học bạ theo lớp), nút "Tìm kiếm" và "Gửi lại giao dịch lỗi" cùng hàng với tab, popup chi tiết (nút "Gửi lại dữ liệu lỗi (n)", chọn tất cả bản ghi lỗi trên tiêu đề cột, phân trang và cuộn trong grid, cột `#`), trang cố định theo chiều cao màn hình, sắp theo "Gửi gần nhất" mới nhất lên trước. Ô trạng thái, từ ngày, đến ngày lọc ngay khi đổi; ô đếm trạng thái bấm được và đồng bộ với bộ lọc.
2. **API.** Viết spec `docs/superpowers/specs/2026-12-10-ckdt-giao-dich-api-design.md`. API đặt trong `QI.Presentation.WebApi`, controller `CkdtGiaoDichController`, route `api/cong-gd-so/giao-dich`. Sáu endpoint: tìm giao dịch, đếm theo 6 trạng thái, lấy dữ liệu của một giao dịch (phân trang), yêu cầu gửi lại (cả giao dịch và từng bản ghi, chuyển 03/04 sang 05 và ghi người, ngày yêu cầu), xem request/response (chỉ tài khoản ROOT). Worker tự nhặt trạng thái 05 để gửi lại.
3. **Giao diện** (`Area/UI/CKDT/giao-dich/`, chia `css/`, `js/`, `mock/`, có `config.js` với chế độ `dungDuLieuMau`). Tab Request / Response trong popup, nút xem riêng từng bản ghi, cột `ID lớp` thay cột lớp.
4. **Review độc lập** nhắm vào phân quyền theo Sở, chặn không phải ROOT, kiểm tra đầu vào, XSS, truy vấn Mongo. Đã sửa: giới hạn `record_indexes` tối đa 1000 và không âm, chỉ đọc 2 MB đầu file GridFS, cắt không giữa ký tự UTF-8, số trang tối đa 10.000. Test API 64/64.
5. **Tách nhánh.** Phần giao diện và API chuyển sang một nhánh riêng tách từ nhánh worker (qua git worktree, sau đó gộp về một thư mục làm việc bằng `git stash`). Nhánh worker chỉ còn phần worker. Không có commit nào do Claude tạo cho các thay đổi này.
6. **Chạy thử với dữ liệu thật.** Chạy API bằng profile IIS Express hoặc `dotnet run`. Giao diện cần header `X-Client-Id` (khoá của đơn vị ROOT, chỉ lưu bản băm SHA256 trong bảng `CAU_HINH_XAC_THUC_DON_VI`). Để chạy local không đụng DB tài khoản, thêm `DevLocalTaiKhoanMiddleware`: chỉ bật khi đồng thời ở môi trường Development, request từ localhost và header `X-Client-Id: dev-local`.
7. **Hiện bảng rỗng.** API đọc database Mongo khác với nơi worker ghi (tên database lấy từ `MongoDbSettings:DatabaseName` của appsettings API theo môi trường). Giải pháp: đặt biến môi trường `MongoDbSettings__DatabaseName` khi chạy API, kèm `ASPNETCORE_ENVIRONMENT=Development` và `AppSettings__IsBatQuanTriKetNoi`. Biến chỉ tồn tại trong cửa sổ PowerShell đang mở; xem bằng `Get-ChildItem Env:`.

### Chặng 5. Dọn comment, merge, index (2026-12-14 đến 12-15)

- Xoá comment thừa trong 71 file `.cs` của nhánh bằng 4 agent chạy song song, hai lượt: số dòng comment giảm từ 910 xuống 156. Đã so sánh với bản sao lưu để chắc không có dòng code nào đổi (chỉ một chỗ `catch` rỗng cần giữ lại).
- Gặp xung đột merge ở `TruongConDauDBService.cs` (hai nhánh cùng thêm code; dấu xung đột nằm trước BOM nên VS Code không hiện). Đã gộp thủ công, build lại cả ba solution (`CSDL_GATEWAY_DATA.sln`, `CKDT.slnx`, `API_DATA.slnx`) 0 lỗi.
- Giải thích việc không commit phần UnitTest không làm hỏng CI/CD: CI chỉ build `QI.Presentation.WebApi`, `CKDT.slnx` không chứa project UnitTest.
- Cất tạm thay đổi chưa commit bằng `git stash push -u -m ...` thay vì commit tạm; nhắc cần đóng dấu nháy trong lệnh.
- Gỡ 5 file thiết kế `document/mongo` khỏi git (giữ trên máy).
- Bổ sung 7 index cho màn hình giao dịch (3 cho `CKDT_GOI_TIN`, 2 cho `CKDT_GOI_TIN_CHI_TIET_CHU_KY_SO`, và các index cho bảng thống kê), ghi vào `tao_index_ckdt_giao_dich_api.js` và gộp vào `tao_collection_ckdt_goi_tin.js`. Đã kiểm cú pháp bằng `node --check`, chưa chạy trên DB. Đưa sẵn đoạn `createIndex` để dán vào mongosh.

## Lỗi / nguyên nhân / cách sửa

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `QI.Presentation.WebApi.xml` bị đổi sau build | Project test tham chiếu WebApi, `DocumentationFile` bật | `git checkout --` file đó sau mỗi lần build |
| Worker chạy bản `Microsoft.Extensions.Http` 8.0 sau khi bỏ package ở `QI.Service` | Bỏ phụ thuộc | Khai báo lại 9.0.10 ở csproj worker |
| `ChuyenMaBo` làm mất 4 cột chứng thư khi đổi mã nhân sự sang mã Bộ | Hàm tạo bản ghi mới thiếu cột | Sửa, thêm test cấp service |
| Worker không có dữ liệu SQL năm học | `root_database.json` không có cạnh csproj của worker | Chép file vào thư mục project worker |
| Worker không tìm connection Mongo trong `root_database.json` | Code chỉ tìm `MONGODB_CONNECTIONS` ở cấp gốc, file thật lồng trong `BGD_CHU_KY_DIEN_TU_CONNECTIONS` | Tìm mục lồng trước, rồi cấp gốc; thêm 3 test |
| Script mongosh trong Compass báo `Buffer is not defined` và lỗi kiểu `Binary` | Shell nhúng của Compass khác mongosh cài riêng | Lấy `Buffer` qua `require('buffer')`, đọc bytes bằng `base64()` hoặc `buffer` |
| Script đọc GridFS không thấy file | Worker dùng bucket `CKDT_GOI_TIN_DATA_FS` chứ không phải `fs` | Dùng đúng tên bucket |
| Câu SQL: "Cannot perform an aggregate function on an expression containing an aggregate or a subquery" | Subquery nằm trong `SUM` | Tính cờ trong subquery rồi mới `SUM` |
| Câu SQL báo lỗi cú pháp `WITH` sau khi bỏ dòng lọc | Mất dấu `;` ở câu trước | Thêm `;` cuối mỗi câu và `;WITH`, thêm `DROP TABLE IF EXISTS` |
| Console hiện `?` thay cho tiếng Việt | Console Windows mặc định không UTF-8 | Đặt UTF-8 ngay đầu `Main` |
| Giao diện không kết nối được API | Trình duyệt dùng `config.js` cũ trong cache của `http-server` | Chạy `http-server` với `-c-1`, thêm số phiên bản vào file JS (`?v=N`), Ctrl+F5 |
| `npx` bị chặn | ExecutionPolicy của PowerShell | Dùng `npx.cmd`, hoặc cho phép script trong phiên hiện tại |
| API trả "Thiếu thông tin xác thực (X-Client-Id)" | Chưa có khoá đơn vị | Dùng middleware `dev-local` khi chạy Development và localhost |
| Middleware `dev-local` không chạy | API chạy ở Production (do `dotnet run` không nạp profile Development) | Đặt `ASPNETCORE_ENVIRONMENT=Development` |
| Bảng giao dịch rỗng dù Mongo có dữ liệu | API đọc database khác với worker ghi | Biến môi trường `MongoDbSettings__DatabaseName` |
| Worker báo timeout SQL và Mongo chiều 2026-12-11 | Mạng tới server dev (VPN, IP, firewall) | Không sửa code; so khớp host:port giữa công cụ và cấu hình |
| Xung đột merge không hiện trong VS Code | Dấu xung đột nằm trước BOM ở dòng 1 | Gộp thủ công, `git add` |
| Lệnh `git stash -m "giao dien` không chạy | Thiếu dấu nháy đóng | Chạy lại lệnh đúng |
| Không thấy index trên Mongo | Mới chỉ ghi vào script, chưa chạy | Chạy script hoặc đoạn `createIndex` trong mongosh |

## Quyết định và lưu ý quan trọng

- Ràng buộc người dùng đặt ra: không bao giờ `git commit` hay `git push` thay họ; tái dùng helper có sẵn; tên nghiệp vụ tiếng Việt không dấu; gọi sự kiện bằng tên thay vì số mục; agent không được mở `appsettings*.json` (ngoại trừ của worker, và không chép secret), `root_database.json`; không truy cập DB hay mạng, không chạy `dotnet run`.
- Tất cả thời gian lưu trên Mongo là 30 ngày. Hệ quả: lịch sử trên giao diện chỉ còn 30 ngày; mốc "giảm đột ngột" chỉ so được với dữ liệu trong 30 ngày, nên nếu Sở bị chặn liên tục quá 30 ngày thì việc gửi tự mở lại.
- Chữ ký số của trường và tiến độ học bạ theo lớp là hai loại độc lập, mỗi Sở gửi tối đa một lần mỗi ngày cho từng loại. Cờ "đã gửi hôm nay" chỉ lưu trong bộ nhớ, nên khởi động lại worker sau giờ gửi sẽ gửi thêm một lần.
- Bộ API giao dịch lọc theo Sở ở tầng service; tài khoản nhiều Sở mà không chọn Sở thì bị từ chối; chỉ tài khoản ROOT xem được request/response.
- Phần code chạm Mongo thật (giành gói, job dọn dữ liệu, dọn chunk GridFS, các index mới) mới chỉ build, chưa chạy trên Mongo dev vì unit test dùng fake.
- Bảo mật phát hiện được: file `document/scaffold-database.txt` có mật khẩu quản trị DB dạng plaintext (nên xoá và đổi mật khẩu); hàm `ToChungThuSoModel` trong `HoSoGocModelSwapping.cs` trả `APP_SECRET` và `PUBLIC_KEY` ra API (có từ trước, chưa sửa, đề nghị team xem lại).

## Việc còn dở

- `appsettings.json` của worker đang chứa chuỗi kết nối Mongo dev có tài khoản và mật khẩu, và có lúc có cả ClientId/ClientSecret thử. Phải đổi về `""` và truyền qua biến môi trường (`MongoDbSettings__ConnectionString`, `CongGiaoDucSo__XacThucTheoSo__<MaSoGD>__ClientSecret`) trước khi commit; kiểm tra cả bản staged bằng `git diff --cached`. Nếu mật khẩu là thật thì nên đổi.
- Trả `ChuKyQuetPhut` về 5 và `GioGuiToanBo` về `01:00` (đang để giá trị thử nghiệm).
- Phần giới hạn số gói mỗi chu kỳ ở bước gửi lại chưa làm.
- Chạy script tạo collection và index trên Mongo dev, kiểm `explain()`, đo dung lượng thực tế sau khoảng một tuần.
- Chạy lệnh `updateMany` đổi ngày xoá cũ (+180 ngày) sang mốc 30 ngày, do DBA thực hiện sau khi deploy worker mới.
- Chưa có tài khoản Cổng test (ClientId, ClientSecret, BaseUrl) nên chưa gửi thật. Cân nhắc giữ hay bỏ retry 429 (khác code mẫu của Cổng).
- Cập nhật "4.14/4.15" còn sót trong plan và tài liệu thiết kế `document/mongo`.
- Quyết định viết lại lịch sử git cho 5 file `document/mongo` đã push (cần `git push --force`, chỉ làm khi người dùng xác nhận).
- Giao diện quản lý giao dịch và API còn nằm trong working tree/stash, chưa commit; cần merge đúng nhánh và dọn `DevLocalTaiKhoanMiddleware` (chỉ dùng cục bộ) trước khi đưa lên.
- Team cần xem lại việc `ToChungThuSoModel` trả `APP_SECRET` và `PUBLIC_KEY`.
- Spec Cổng mới là dự thảo 0.14, còn mâu thuẫn về `schoolYear` ở sự kiện chữ ký số của trường.
