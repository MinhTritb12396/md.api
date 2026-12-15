# Nhật ký debug ký số MobiFone CA — 15/12/2026

Nhánh: nhánh tính năng ký số MobiFone · Dịch vụ: Chữ Ký Điện Tử Remote Signing (ApiSigning + SigningWorker)

> Mật khẩu, API key, Basic auth, CCCD/identify_no và serial chứng thư đã được che (`***`).

---

## Kết luận nhanh

| Vấn đề | Nguyên nhân | Trạng thái |
|---|---|---|
| Worker log `RabbitMQ mất kết nối`, `SocketException 10061` | Server RabbitMQ server RabbitMQ nội bộ tắt/khởi động lại hoặc mất VPN — không phải lỗi code | Đã tự kết nối lại khi server/VPN thông |
| `get-sign-status` trả `410 Record not found` | Worker gọi `/sign` chỉ chờ **15 giây** rồi tự cắt kết nối. Không có `return_url` thì MobiFone xử lý đồng bộ: giữ kết nối tới khi người dùng xác nhận và trả chữ ký ngay trong response. Cắt sớm → mất kết quả, MobiFone không lưu bản ghi | **Chưa sửa** (user yêu cầu để nguyên) |
| `GetTransaction` trả `maTrangThaiKy: null` | Hệ quả của lỗi trên: giao dịch kẹt ở trạng thái chờ, worker gọi lại `get-sign-status` mỗi 6 giây mãi mãi. Mongo/Redis ghi bình thường | **Chưa sửa** |
| `sign_type: "file"` | MobiFone trả `502 "Loại ký không được hỗ trợ"` — chỉ `"hash"` chắc chắn dùng được | Dùng `hash` |

---

## 1. RabbitMQ mất kết nối

Log worker:

```
[09:16:19 INF] RabbitMQ (Worker) kết nối thành công
[09:18:44 WRN] RabbitMQ (Worker) mất kết nối: Unexpected Exception
System.Net.Sockets.SocketException (10061): No connection could be made because the target machine actively refused it.
```

- `10061` = máy chủ có phản hồi nhưng cổng `5672` không có dịch vụ → RabbitMQ đang tắt/khởi động lại.
- Lúc kiểm tra: ping server RabbitMQ nội bộ timeout, cổng `5672`/`15672` không vào được → mất mạng/VPN tới server.
- Code tự kết nối lại (`WorkerRabbitmqService.TryConnect`) chạy đúng, không cần sửa.
- Sau đó RabbitMQ (`5672`) và Redis (`6379`) thông lại; worker local là consumer của queue `SigningRemoteWorkerQueue_testmobifone` (5 consumer = 1 worker).

Cách xử lý khi gặp lại:
1. Kiểm tra VPN / mạng: `Test-NetConnection <ip-rabbitmq> -Port 5672`
2. Trên server: `systemctl status rabbitmq-server` hoặc `docker ps -a | grep rabbit`, restart, xem log (hay gặp: chạm ngưỡng RAM/ổ đĩa).
3. Không có Docker → có thể cài RabbitMQ trực tiếp trên Windows (`winget install Erlang.ErlangOTP`, `winget install RabbitMQ.RabbitMQ`) và Redis tương thích (Memurai), rồi trỏ `HostName` về `localhost`.

---

## 2. `get-sign-status` trả 410 — nguyên nhân chính

### Log worker (Elasticsearch, data stream `signing-service-dev-logs-app-default`)

Giao dịch `c0ac4360-5453-4d42-8605-a4239570b3b3`:

```
10:40:28  Tải file thành công
10:40:30  get-certs OK
10:40:30  Gửi yêu cầu ký MobiFone, transaction_id=6a7face2...
10:40:45  SignHash lỗi kết nối/timeout          ← cắt sau 15 giây
10:40:45  get-sign-status → 410
10:40:52  get-sign-status → 410   (lặp mỗi 6 giây)
```

Giao dịch `1f2519a1-d355-4057-84ae-99847063dc34` (file Sổ chủ nhiệm thật):

```
10:59:03  Gửi yêu cầu ký MobiFone (transaction_id=67ab6718...)
10:59:19  SignHash lỗi kết nối/timeout
10:59:19  Update mongoFS thành công             ← Mongo ghi bình thường
10:59:19  get-sign-status → 410 Record not found
...       lặp mỗi 6 giây, tới 11:01:37 vẫn 410
```

Body thực tế worker gửi `/sign` (không có `return_url` vì config worker để trống):

```json
{"identify_no":"***","serial_number":"***","transaction_id":"67ab6718...","origin":"",
 "sign_files":[{"doc_id":"SoChuNhiem-7A1.xml","sign_type":"hash","data_to_be_signed":"3HVvW56UB358NQJKVf0dcB4a3GXCMIcp2pfzQ8ujRjw=","file_type":"cms"}]}
```

### Phân tích

- `ReturnUrl` trong `SigningWorker/appsettings.json` để trống → luồng đồng bộ.
- `MobifoneSignService.ThoiGianChoSign = 15s` → hết 15 giây cắt kết nối, người dùng gần như không kịp xác nhận.
- Kết nối bị cắt → chữ ký mất; `get-sign-status` không có bản ghi → `410`.
- `LOI_TAM_THOI_KHI_KIEM_TRA_TRANG_THAI` coi `410` là "đang chờ" → worker poll mãi, giao dịch không bao giờ kết thúc.
- "Lần trước có file" nhiều khả năng do lần đó xác nhận trên app trong vòng 15 giây.
- Ghi chú: `ApiSigning/appsettings.json` lại có `ReturnUrl = https://remote-signing.mobifone.ai` — lệch với worker.

### Hướng sửa đề xuất (chưa làm)

1. Tăng thời gian chờ `/sign` (vd. 180 giây), đưa vào config (`MobifoneCa:SignTimeoutSeconds`).
2. **Bắt buộc kèm**: đặt `client.Timeout = Timeout.InfiniteTimeSpan` cho request có `thoiGianCho`, vì `HttpClient` mặc định tự cắt ở 100 giây.
3. Hoặc dùng luồng bất đồng bộ: điền `return_url` (cần MobiFone xác nhận giá trị hợp lệ).
4. `/sign` đã timeout mà `get-sign-status` vẫn `410` quá ngưỡng → đánh lỗi giao dịch thay vì poll mãi.
5. Cập nhật unit test (`ThoiGianChoSign_MacDinh15Giay`, các test `return_url`).

Trong phiên đã thử sửa (bỏ `return_url`, timeout 180s, bỏ giới hạn 100s của HttpClient) nhưng **đã hoàn tác theo yêu cầu** — `MobifoneSignService.cs` giữ nguyên như trước.

---

## 3. Gọi API MobiFone trực tiếp

### Ký hash (chạy được)

```bash
curl --location 'https://remote-signing.mobifone.ai/backend/api/integration/sign' \
--max-time 300 \
--header 'Content-Type: application/json' \
--header 'Authorization: Basic ***' \
--data '{
    "identify_no": "***",
    "serial_number": "***",
    "transaction_id": "0010",
    "origin": "EOFFICE",
    "sign_files": [
      {
        "doc_id": "SO-CHU-NHIEM-7A1",
        "sign_type": "hash",
        "data_to_be_signed": "3HVvW56UB358NQJKVf0dcB4a3GXCMIcp2pfzQ8ujRjw=",
        "file_type": "xml"
      }
    ]
  }'
```

Lưu ý:
- Gửi xong phải **xác nhận trên app MobiFone CA**; lệnh chờ tới khi xác nhận. Không để client tự timeout (Postman: Request timeout = 0 hoặc ≥ 300000 ms).
- `transaction_id`, `doc_id` phải khác nhau mỗi lần.
- `data_to_be_signed` = base64 của SHA-256 (32 byte, 44 ký tự) — **dấu vân tay** của file, không chứa nội dung, không dựng lại được file.
- Kết quả: `signature_value` — chỉ là chữ ký, file XML không thay đổi. Muốn file XML có `<Signature>` bên trong phải ký qua hệ thống (worker tính hash chuẩn XMLDSig và ghép chữ ký).

Tính hash file bằng PowerShell:

```powershell
$f = "C:\duong-dan\file.xml"
[Convert]::ToBase64String([Security.Cryptography.SHA256]::Create().ComputeHash([IO.File]::ReadAllBytes($f)))
```

Hash của file `SoChuNhiem (2).xml` (44.241 byte): `3HVvW56UB358NQJKVf0dcB4a3GXCMIcp2pfzQ8ujRjw=`

### Ký nguyên file — không hỗ trợ

`"sign_type": "file"` → `{"success":false,"status_code":502,"message":"Loại ký không được hỗ trợ"}`.
Không có tài liệu MobiFone liệt kê giá trị `sign_type`; cần hỏi MobiFone nếu thật sự cần.

### Kiểm tra trạng thái

```bash
curl --location 'https://remote-signing.mobifone.ai/backend/api/integration/get-sign-status' \
--header 'Content-Type: application/json' \
--header 'Authorization: Basic ***' \
--data '{"identify_no": "***", "transaction_id": "<transaction_id>"}'
```

---

## 4. Ký qua hệ thống (API local)

```bash
curl --location 'http://localhost:48174/Signature/CreateTransaction' \
--header 'ApiKey: ***' \
--header 'Content-Type: application/json' \
--data '{
    "Directory": "test-mobifone",
    "ThongTinGiaoDich": {
        "MaNamHoc": 2026,
        "MaPhanMem": "QUAN_LY_SO_DIEM_VA_HOC_BA",
        "MaNhaPhatHanh": "MOBIFONE",
        "LoaiKy": "HASH",
        "UserName": "***",
        "SeriNumber": "***",
        "Password": "x",
        "DescriptionNotifi": "Test ký số MobiFone - Sổ chủ nhiệm 7A1"
    },
    "ThongTinGiaoDichFileChuaKies": [
        { "FileName": "SoChuNhiem-7A1.xml", "HashData": "3HVvW56UB358NQJKVf0dcB4a3GXCMIcp2pfzQ8ujRjw=" }
    ]
}'
```

Lấy kết quả:

```bash
curl 'http://localhost:48174/Signature/GetTransaction' -H 'ApiKey: ***' -H 'Content-Type: application/json' \
  --data '{"MaGiaoDich":"<MaGiaoDich>"}'
```

Mẹo: gửi tiếng Việt từ Git Bash trên Windows có thể lỗi mã hoá (`400 The JSON value could not be converted to System.String`) → ghi body ra file UTF-8 rồi dùng `--data-binary @body.json`.

---

## 5. Việc còn tồn

- [ ] Sửa timeout `/sign` (mục 2) — đang để nguyên theo yêu cầu.
- [ ] Giao dịch test `c0ac4360...` và `1f2519a1...` vẫn bị worker poll `get-sign-status` mỗi 6 giây.
- [ ] Thống nhất `ReturnUrl` giữa `ApiSigning` và `SigningWorker`.
- [ ] Trước khi commit: trả lại tên queue `SigningRemoteWorkerQueue` (đang là `_testmobifone`) và cấu hình `appsettings` trỏ server nội bộ.
