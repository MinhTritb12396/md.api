# Tích hợp ký số từ xa MobiFone CA vào hệ thống Remote Signing (theo khuôn VNPT)

Dự án: dich-vu-chu-ky-dien-tu (.NET 8, Remote Signing) · 2026-11-23 → 2026-12-03 · phiên d6fba536

## Tóm tắt

- Đọc và giải thích `VnptSignService`, vẽ sơ đồ luồng, đọc tài liệu API MobiFone rồi lập kế hoạch và viết code `MobifoneSignService` (2 bước: gửi yêu cầu ký, rồi hỏi trạng thái) theo đúng khuôn VNPT, dùng lại phần chung trong `ASignService`.
- Làm theo TDD (test viết trước), nhiều vòng review bằng subagent độc lập (4 lượt) và sửa theo từng góp ý. Quy tắc xuyên suốt: không `git commit`/`push`, không đụng vùng staged, không ghi credential vào file được git theo dõi.
- Test thật trên UAT MobiFone cho thấy tài liệu lệch với hệ thống thật ở nhiều chỗ (tên trường, vị trí chữ ký trong response, `/sign` treo 90s rồi 504, luồng bất đồng bộ lỗi 500). Code được chỉnh theo hành vi thực tế.
- Cuối phiên: code MobiFone chạy được trọn luồng ký hash (đã ký XML thật, chữ ký xác thực hợp lệ). Còn dở: ký muộn quá mốc chờ của Worker, luồng bất đồng bộ chờ MobiFone sửa, và việc dọn cấu hình test local trước khi commit.

## Các việc đã làm (theo trình tự)

### 1. Đọc code VNPT và vẽ sơ đồ
- Yêu cầu: đọc project, đặc biệt `VnptSignService`, để làm MobiFone tương tự.
- Làm: giải thích kiến trúc ApiSigning → MongoDB + RabbitMQ → SigningWorker → `ISignService.GetService(MaNhaPhatHanh)`. Mỗi CA là một class kế thừa `ASignService<T>`. Lớp cha lo `CreateHashData` (XML: `ComputeDsig`, PDF: `HashPdfData`, HASH: `CreateHash`), `UploadFileAsync`, `AppendSignature`, `SetTrangThaiKy`, `GiaoDichDaBiHuy`.
- Luồng VNPT: `/auth/token` → `/csc/credentials/list` → `/csc/credentials/info` (khớp serial) → `/csc/signature/signhash` → Worker hỏi `/csc/credentials/gettraninfo` (tranStatus 1 = đã ký, 4000 = chờ), đẩy lại queue khoảng 5s/lần, tối đa 330s. Đã vẽ sơ đồ dạng trang artifact.

### 2. Đọc tài liệu MobiFone, so sánh, lập kế hoạch
- Domain UAT `https://remote-signing.mobifone.ai`, PROD `https://kyso.mobifoneca.vn`. Basic Auth bằng tài khoản hệ thống, người ký xác định bằng `identify_no` (CCCD/MST).
- 3 API: `/backend/api/integration/get-certs`, `/sign`, `/get-sign-status`. Không có bước lấy token. Ghép chữ ký theo `doc_id` thay vì theo index.
- Viết kế hoạch chi tiết (đặt ngoài repo), nêu danh sách câu hỏi mở gửi MobiFone: mã "đang chờ", `origin`, `file_type` cho HASH, định dạng `signature_value`.

### 3. Viết code MobiFone (TDD, không commit)
- Ban đầu tách `MobifoneApiClient` / `IMobifoneApiClient` / `MobifoneStatus`; theo yêu cầu "làm như cái cũ" đã gộp lại thành một class `MobifoneSignService` (giống `VnptSignService`, gọi HTTP qua `IHttpClientFactory.CreateClient()`), xoá thư mục `Services/Signature/Mobifone/`.
- File chính: `XmlSignningRemote/Services/Signature/MobifoneSignService.cs`, `XmlSignningRemote/Models/Mobifone/MobifoneModels.cs`.
- Hàm chính: `SignAsync` → `GuiYeuCauKyAsync` (get-certs → `ChonChungThu` → kiểm tra hạn X509 → `CreateHashData` → `GiaoDichDaBiHuy` → `BuildSignFiles` → `SignHashAsync`) và `KiemTraTrangThaiKyAsync` (`GetTransactionAsync`); kết quả đi qua `XuLyKetQuaKyAsync` + `Classify` (Success / Pending / Failed), `SapXepChuKy`, `DemChuKyHopLe`, `TimThongBaoLoi`.
- File cũ đã sửa: `Core/Helper/SignHelper.cs` (hằng nhà phát hành), `Core/Setting/AppSettings.cs` (cấu hình `MobifoneCa`, dùng chung class `RemoteSigningConfig` với VNPT: `AppId`/`AppSecret` = Basic Auth), `Core/errorcode.json` (khoảng 26 mã lỗi MobiFone), `ISignService.cs` (case trong `GetService`), đăng ký DI ở `ApiSigning/Startup.cs`, `SigningWorker/Program.cs`, `Test/BaseTest.cs`, `XmlSignningRemote.csproj` (`InternalsVisibleTo` cho project Test), 5 file appsettings (khối `MobifoneCa`), `SigningWorker/Worker.cs` (bỏ ghi cứng `VIETTEL` khi hết thời gian chờ).
- Bỏ named HttpClient/`AllowAutoRedirect=false` riêng cho thống nhất với các CA cũ. Test: `MobifoneSignServiceFlowTest`, `MobifoneSignServiceHttpTest`, `MobifoneSignServiceHelperTest`, `MobifoneStatusTest`, `SigningRemoteMobifoneTest` (UAT, đang `Skip`), `WorkerSupplierAsyncTest`.

### 4. Review lần 1–4 và sửa theo góp ý
- Lần 1: Critical C1 (Worker không gọi `SignAsync` cho MobiFone, rơi vào `Sign()` ném `NotImplementedException`) → tách `Worker.SupplierAsyncs` (static, có test) và thêm MobiFone. C2 (credential nằm trong appsettings bị track) → để rỗng, nhắc `git add` lại.
- Important: timeout/lỗi mạng ở bước gửi `sign` coi là "đang chờ" rồi hỏi `get-sign-status`; lỗi tạm thời khi hỏi trạng thái thì chờ tiếp; `DemChuKyHopLe` chỉ tính chữ ký có `signature_value`; thêm test điều phối `SignAsync` (`UploadFileAsync` đổi thành `virtual` để override trong test).
- Lần 2: sửa phân loại 5xx. `status_code` 500/501/502 trong body là lỗi nghiệp vụ (ví dụ 502 = `SIGN_TYPE_NOT_SUP`) nên báo lỗi ngay; chỉ `HTTP_5xx` khi body không đọc được mới là tạm thời. Sửa message khi exception, thêm `CONNECT_ERROR`, chỉ log "OK" khi mã 200, v.v.
- Lần 3: thêm `ErrorHandlingHelper.TIEN_TO_LOI_CHUNG`, báo lỗi xác thực khi HTTP 401/403, `MISSING_CONFIG` khi thiếu `AppId`/`AppSecret` (không gọi mạng), sửa comment.
- Lần 4: `500` khi hỏi trạng thái là tạm thời; 410 hiển thị "Người dùng chưa xác nhận ký số trên ứng dụng MobiFone"; kiểm tra chứng thư hết hạn (`NotAfter`) trước khi gửi `sign`; xoá trường thừa. Đã thử thêm bộ đếm 410 (lưu qua lần đẩy lại queue, thêm 2 trường vào `SignRequestModel`) rồi gỡ bỏ theo yêu cầu user.
- Dọn comment thừa; đặt mỗi mã MobiFone là một hằng riêng (`THANH_CONG`, `LOI_CHUNG_THU`, `KHONG_TIM_THAY`, `LOI_HE_THONG`); bỏ `NPH`, dùng `SignHelper.NHA_PHAT_HANH_MOBIFONE`; đổi tên "pha 1/pha 2" thành `guiYeuCauKy` / `KiemTraTrangThai...`.

### 5. Chạy thử và tích hợp với hệ thống gọi (MOET)
- Hướng dẫn chạy: unit test không cần hạ tầng; `GetDanhSachChungThuSo` chỉ cần ApiSigning; ký thật cần MongoDB + Redis + RabbitMQ + SigningWorker.
- Đổi mã nhà phát hành thành `MOBIFONE` cho khớp bên MOET (bảng danh mục nhà phát hành). Sửa để `Message` (MOET đọc trường này) chứa lỗi cụ thể thay vì câu chung, `MessageDetail` giữ mã và message gốc.
- Không dùng `SignBase64` cho MobiFone (gán cứng VNPT, thiếu serial); dùng `CreateTransaction` + `GetTransaction`.
- Cổng: profile ApiSigning là 48178, IIS Express là 48174. Lỗi `HttpRequestException` phía MOET do gọi sai cổng.
- Chạy local qua VPN với Redis/RabbitMQ dev dùng chung: RabbitMQ dev có 5 consumer trên queue cố định, nên tạm đổi tên queue ở máy mình (phương án 2) thay vì dùng chung (xem mục Lưu ý).

### 6. Test thực tế trên UAT MobiFone
- Response `get-certs` thật bọc trong `data`: `data.user_certificates` (model ban đầu đọc ở cấp ngoài nên danh sách luôn rỗng). Đã sửa cả 3 response: đọc `data.*` trước, rồi mới đọc cấp ngoài.
- `sign` luôn treo khoảng 90s rồi nginx trả 504, giao dịch vẫn được tạo sau khoảng 2 phút. Trong lúc đó `get-sign-status` trả 410, sau đó trả `200 PENDING`. Yêu cầu hiện ở mục "Yêu cầu ký số" của app (không phải "Danh sách tài liệu").
- `sign_type=file` trả 502 `SIGN_TYPE_NOT_SUP` (tài liệu ghi hỗ trợ). Chỉ ký được `hash`.
- Ký thành công: `signature_value` là chữ ký RSA 2048 thô (256 byte) trên đúng hash SHA-256 đã gửi (kiểm tra bằng khoá công khai của chứng thư). Chữ ký chỉ lấy được một lần, gọi lại trả 410. Đã ghép thử chữ ký vào XML mẫu, `SignedXml.CheckSignature = True`.
- Chữ ký có thể nằm ở `data.signatures` hoặc `data.sign_files` tuỳ lần gọi; code đọc cả hai (`Signatures ?? SignFiles`).
- Thử luồng bất đồng bộ (gửi `return_url` trong `/sign`): code đã hỗ trợ (cấu hình `MobifoneCa:ReturnUrl`, để trống thì chạy luồng thường), nhưng UAT trả ngay `500 "Ký số không thành công!"` với mọi giá trị `return_url`. Cùng request bỏ `return_url` thì chạy như cũ. Đã trả `ReturnUrl` về rỗng.
- Đổi `doc_id` gửi sang MobiFone thành `FileName` (hàm `TaoDocIds`, đánh số `a.xml`, `a.xml (2)` khi trùng tên, fallback `IdFile`), dùng chung cho gửi và ghép chữ ký.

### 7. Review PR và sửa 8 mục (4 vàng + 4 nit)
- Timeout riêng 15s cho `/sign` (`ThoiGianChoSign`), hết thì coi là đang chờ và chuyển sang hỏi `get-sign-status`.
- Lưu `SignRequestModel.LoiGuiYeuCauKy` để thông báo đúng khi gửi lỗi nhưng sau đó chỉ nhận 410.
- Chữ ký thiếu một phần thì chốt thất bại ngay; chữ ký rỗng hoàn toàn thì vẫn chờ.
- Thông báo lỗi xác thực cho HTTP 401/403; `TimThongBaoLoi` không trả `null`; `using` cho chứng thư; kiểm tra danh sách file rỗng ("Không tải được file cần ký").
- Thử thêm HttpClient riêng chặn redirect rồi bỏ theo yêu cầu (không cần thiết); 3xx giờ ra `HTTP_3xx` và chốt thất bại.
- Review vòng cuối sửa thêm 2 lỗi: HTTP 403 bị hiểu nhầm thành "chứng thư bị thu hồi" (do `FindErrorMessage` không so message khi mã chỉ có một dòng; giờ so khớp cả cặp mã và message), và timeout 15s không còn bị đánh dấu là "gửi lỗi". Kết quả test: code cũ (staged) 153 pass, code mới 174 pass, cùng 9 test cũ fail do cần hạ tầng thật.

## Lỗi / nguyên nhân / cách sửa

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Worker ném `NotImplementedException` với MobiFone | `supplierAsyncs` trong Worker chỉ có VNPT/Viettel/BKAV/MISA | `Worker.SupplierAsyncs` thêm MobiFone, có `WorkerSupplierAsyncTest` |
| Danh sách chứng thư luôn rỗng ("Tài khoản không có chứng thư số hợp lệ") | Response thật bọc `user_certificates` trong `data` | Model đọc `data.*` trước rồi mới đọc cấp ngoài |
| Không thấy chữ ký dù đã ký trên app | Response trả `data.signatures`, tài liệu ghi `sign_files` | Đọc cả hai |
| `sign` timeout 504 sau 90s | Gateway MobiFone cắt kết nối, giao dịch vẫn được tạo | 504/timeout là trạng thái chờ; timeout 15s cho `/sign` rồi hỏi `get-sign-status` |
| 422 "serial_number không được bỏ trống" | Tài liệu ghi `serial_numer` | Tên trường đúng là `serial_number` |
| 502 `SIGN_TYPE_NOT_SUP` | UAT chỉ hỗ trợ `sign_type=hash` | Giữ `hash`; hỏi MobiFone về `file` |
| 410 "Record not found" sau khi lấy chữ ký | Chữ ký chỉ lấy được một lần; bản ghi trễ khoảng 2 phút sau `/sign` | Xử lý ngay lần đầu; 410 coi là đang chờ |
| `CreateTransaction` báo "Gặp lỗi khi thực hiện tạo giao dịch ký số" | Máy local không có Redis và RabbitMQ (Mongo đã ghi xong) | Dùng Redis/RabbitMQ dev qua VPN |
| MOET gọi `localhost:48178` lỗi | Visual Studio chạy profile IIS Express, cổng 48174 | Chọn profile ApiSigning hoặc đổi cổng bên MOET |
| MOET chỉ thấy "Lỗi từ nhà phát hành MobiFone" | Controller chỉ chép `Message`, bỏ `MessageDetail` | MobiFone đặt lỗi cụ thể vào `Message` |
| Ký muộn trên app (>5 phút) thì `GetTransaction` trả `KY_KHONG_THANH_CONG` | Worker chốt sau 330s kể từ `CreateTransaction`, trong khi MobiFone giữ yêu cầu 1 ngày | Chưa giải quyết (xem Việc còn dở) |
| `sed` làm mất CRLF trong `SignRequestModel.cs` | Công cụ sửa file | Khôi phục CRLF, diff chỉ còn 1 dòng thêm |

## Quyết định & lưu ý quan trọng

- **Không commit.** Chỉ sửa working tree; người dùng tự `git add`/commit. Vùng staged có thể là bản cũ (từng chứa credential, và bản staged từng không build được vì thiếu `ReturnUrl` trong `AppSettings.cs`), nên mỗi lần sửa đều nhắc `git add` lại các file đã đổi.
- **Credential:** `AppId`/`AppSecret` (Basic Auth) người dùng tự điền tạm vào appsettings để chạy local và xoá trước khi commit. Nên kiểm tra theo trường rỗng (`"App(Id|Secret)": "[^"]+`), không dựa vào một chuỗi cụ thể (từng kiểm tra sai vì chỉ tìm một tên tài khoản). Chuỗi Basic trong curl giải mã được ra credential, không dán ra ngoài. Đã bỏ phương án biến môi trường theo yêu cầu.
- **Cấu hình test tạm cần trả lại trước khi commit** (đã lưu vào bộ nhớ dự án): tên queue trong `Core/MessageQueue/WorkerRabbitmqService.cs` về `SigningRemoteWorkerQueue` (nếu lỡ commit, Worker production sẽ nghe nhầm queue và ngừng ký), Redis/RabbitMQ trong appsettings về `localhost`, xoá trắng `AppId`/`AppSecret`, `ReturnUrl` về rỗng.
- Không dùng chung RabbitMQ dev vhost `/` vì đã có 5 consumer trên queue cố định; đổi tên queue ở máy mình (hoặc tạo vhost riêng).
- Mã nhà phát hành là `MOBIFONE` (khớp bên MOET); `origin` luôn gửi chuỗi rỗng (`Origin = string.Empty`), không dùng `ProfileId`.
- Mã 401 của MobiFone nghĩa là lỗi chứng thư (`CERT_EXPIRE`, `SERIAL_NOT_FOUND`...), không phải hết hạn token, nên không có cơ chế lấy lại token như VNPT. HTTP luôn 200, mã thật nằm ở `status_code` dạng số trong body; lỗi validate có dạng `{"error_code":422,...}` (chưa đọc).
- Dữ liệu cá nhân: file mẫu `1A1.xml` có dữ liệu thật của học sinh và phụ huynh, nên tạo XML/PDF test dữ liệu giả; không đưa CCCD thật vào test.
- Chứng thư test của MobiFone có hạn ngắn (chứng thư đầu hết hạn 30/11/2026); code tự chặn bằng "Chứng thư số hết hạn" khi `NotAfter` đã qua.
- Phát hiện lỗi có sẵn ngoài phạm vi: mật khẩu VNPT của giáo viên lưu plain text trong Mongo và nằm trong key cache Redis; `ViettelSignServiceV2` gửi chuỗi chữ thay vì giá trị `ProfileId`; dòng sửa `tenNhaPhatHanh` ở Worker làm tag metric hết hạn đổi từ luôn ghi VIETTEL sang đúng nhà phát hành (nên ghi trong commit message).

## Việc còn dở

- **Ký muộn:** MobiFone giữ yêu cầu ký 1 ngày, Worker chỉ chờ 330s (mốc dùng chung, tính từ `CreateTransaction`, trong đó `/sign` từng chiếm 90s). Thử tăng riêng cho MobiFone lên 900s rồi đã hoàn tác theo yêu cầu. Các hướng đang bàn: D (nhờ MobiFone rút thời hạn), E (MOET có nút "gửi lại"), A/B (lưu trạng thái chờ vào Mongo, hỏi lại khi `GetTransaction` hoặc tiến trình quét nền), F (chờ lâu hơn riêng MobiFone, giữ message trong queue trễ RabbitMQ). Chưa chốt.
- **Cần kiểm tra trên UAT:** timeout 15s của `/sign` có làm MobiFone huỷ yêu cầu hoặc mất chữ ký không (tạo giao dịch, chờ hơn 15s rồi mới ký, xem `GetTransaction` có ra `DA_KY`). Nếu không, tăng `ThoiGianChoSign` hoặc chỉ ngắt sớm khi dùng luồng bất đồng bộ.
- **Chờ MobiFone trả lời:** luồng bất đồng bộ (`return_url` đang trả 500), mã "đang chờ" chính thức, giá trị `origin`, `file_type` cho HASH (code đang gửi `cms`, mới thử thật với `pdf`/`xml`), ký theo lô (một lần xác nhận cho nhiều file, tối đa bao nhiêu file, trả từng phần hay cả giao dịch), thời hạn giữ giao dịch, `sign_type=file`.
- **Chưa làm:** đọc dạng lỗi `error_code: 422`; đưa `data.return_url` (link mở app) về MOET; đưa timeout 15s ra cấu hình; hạ mức log khi `/sign` bị ngắt; xác nhận lại URL production với MobiFone.
- **Trước khi commit:** `git add` các file đã sửa (nhất là `Core/Setting/AppSettings.cs`, `MobifoneSignService.cs`, `SignRequestModel.cs`, `Core/Helper/ErrorHandlingHelper.cs`, các file test), trả lại tên queue, `localhost`, xoá credential và `ReturnUrl`.
