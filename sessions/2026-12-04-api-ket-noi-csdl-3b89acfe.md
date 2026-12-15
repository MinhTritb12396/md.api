# Thiết kế MongoDB và kế hoạch cho worker gửi chữ ký số của trường lên Cổng Giáo dục số

Dự án `api_ket_noi_csdl` · 2026-12-04 đến 2026-12-14 · phiên `3b89acfe`

## Tóm tắt

- Phiên bắt đầu từ việc đọc spec "Tích hợp vệ tinh giai đoạn 1" và ghi chú thiết kế của người dùng. Mục tiêu là thêm một worker .NET 8 gửi dữ liệu lên Cổng Giáo dục số của tỉnh, ký HMAC-SHA256.
- Hai loại sự kiện gửi lên Cổng: "chữ ký số của trường" (mã nội bộ `CKS_TRUONG`, `digital-record.school-signature.v1`) và "tiến độ học bạ theo lớp" (`TIEN_DO_HOC_BA`, `digital-record.class-status.v1`).
- Phần lớn phiên dành cho thiết kế collection MongoDB (database `CHU_KY_DIEN_TU`). Nhiều vòng review độc lập đã sửa liên tục tài liệu thiết kế `thiet_ke_collection_ckdt_goi_tin_v4.txt`, file cấu trúc và script `tao_collection_ckdt_goi_tin.js`.
- Cuối phiên, nhánh bắt đầu triển khai theo plan (cấu hình, DTO, client Cổng, builder, service Mongo, service gửi, project worker). Người dùng chọn không commit nên không có commit mới ngoài một commit mốc.
- Ngày 2026-12-14 phát hiện 5 file thiết kế `document/mongo` đã bị commit và push từ trước. Đã gỡ khỏi git index và exclude cục bộ, chưa động vào remote.

## Các việc đã làm

1. **Cấu trúc solution.** Thêm vào `Area/WORKER/CKDT/CKDT.sln` các solution folder 1. Core, 2. Infrastructure, 4. Worker. Giải thích solution folder là thư mục ảo, không tạo thư mục trên đĩa. File `.sln` từng bị Visual Studio ghi đè thành rỗng, phải ghi lại và Reload.
2. **Đọc spec.** Artifact của spec không đọc được (báo không có quyền), nên dùng file HTML đã lưu (`saved_resource.html`) làm nguồn.
3. **Chốt các quyết định đầu phiên.**
   - `hasOrganizationCertificate` = còn hiệu lực + đã duyệt + còn hạn.
   - `teacherCodes` = `IS_HIEU_LUC=1` + `IS_DANG_KY_THANH_CONG=1` + còn hạn.
   - Gửi toàn bộ hằng ngày.
   - Làm worker và Mongo trước, API cho giao diện sau.
4. **Viết plan và script.**
   - Skill `writing-plans` tạo `docs/superpowers/plans/2026-12-04-worker-ckdt-school-signature.md` (8 task).
   - `document/mongo/tao_collection_ckdt_goi_tin.js` (script mongosh, chỉ kiểm bằng `node --check`).
5. **Thiết kế collection.**
   - Bốn collection: `CKDT_GOI_TIN`, `CKDT_GOI_TIN_CHI_TIET_CHU_KY_SO`, `CKDT_GOI_TIN_CHI_TIET_THONG_KE`, `CKDT_GOI_TIN_DATA`. Nội dung request/response nằm ở GridFS bucket `CKDT_GOI_TIN_DATA_FS`.
   - `MA_GOI_TIN` là UUID v7. .NET 8 chưa có `Guid.CreateVersion7` nên viết helper riêng.
   - Bỏ `KIEU_GUI`, `OCCURRED_AT`, `HTTP_STATUS` ở gói.
   - Bảng data đổi tên cột: `DATA_GUI` thành `REQUEST_MODEL`, `KET_QUA` thành `RESPONSE_MODEL`, `PHAN_HOI_LOI` thành `STATUS_CODE`.
   - `RECORD_INDEX` khớp `items[].index` của Cổng.
   - Cột nén GZip dạng binData subtype 0: `DATA_CHU_KY_SO`, `DATA_THONG_KE`. Đã đo nén từng lớp (171 xuống 146 byte) nên không nén thừa.
   - TTL qua `NGAY_TU_DONG_XOA`. Validator `$jsonSchema` với `validationLevel: moderate`.
   - `MA_SO_GD` bắt buộc ở bảng chi tiết, vì DB Mongo dùng chung giữa nhiều Sở. `MA_NAM_HOC` bắt buộc ở gói.
   - Mã trạng thái gói/chi tiết 01 đến 06: 01 chờ gửi, 02 đã nhận, 03 từ chối hoặc lỗi dữ liệu, 04 lỗi gửi, 05 chờ gửi lại hoặc lỗi kết nối, 06 đã xử lý hoặc dừng.
   - `MA_LOAI_GOI_TIN` dùng mã riêng (`CKS_TRUONG`, `TIEN_DO_HOC_BA`), bỏ ý tưởng danh mục `DM_LOAI_GOI_TIN`.
6. **Đổi tên cột nhiều lần.** Cuối cùng chỉ còn `ERROR_CODE` dạng object `{CODE, MESSAGE}`. `VI_TRI` thành `ID_BAN_GHI`, `STT_BAN_GHI`, rồi `RECORD_INDEX`. `DU_LIEU` thành `SO_LIEU_NEN`, rồi `DATA_THONG_KE`. `CHU_KY_SO_NEN` thành `DATA_CHU_KY_SO`. `CKDT_GOI_TIN_CHI_TIET` thành `..._CHU_KY_SO`. Bỏ `KHOA_BAN_GHI` và `KHOA_DOI_SOAT`.
7. **Giải thích cho người dùng.** Cột `IS_SYN_BGD` (giá trị 1, 2, null; repo không định nghĩa nghĩa), cách lấy `receivedAt`, một gói chứa nhiều trường (tối đa 500 bản ghi, 1 MB), `STATUS_CODE` khác `ERROR_CODE`, bảng "Xử lý kết quả" trong spec.
8. **Bản thiết kế v4.** Tạo `thiet_ke_collection_ckdt_goi_tin_v4.txt` (để so sánh với bản cũ) rồi tách phần cấu trúc ra `thiet_ke_collection_ckdt_goi_tin_v4_cau_truc.txt`. File v4 giữ luồng xử lý (mục VI) và danh sách thay đổi (VIII). Nội dung chính:
   - `push-scopes` làm bước 0.
   - Cắt gói theo 500 bản ghi hoặc 900.000 byte.
   - Gửi lại theo mã lỗi.
   - Gán `NGAY_TU_DONG_XOA` cho gói 03/04/06 khi chi tiết đã xử lý xong.
   - Gói 05 hết lượt thì chuyển 06.
   - Thứ tự ghi GridFS, DATA, gói, chi tiết.
9. **Cấu hình.** Chọn "cách C": số lần thử trong một lần gửi cố định 5 trong code, chỉ `SoLanTuGuiLaiLoiKetNoi` (mặc định 10) là cấu hình.
10. **Loại tiến độ học bạ.** Thêm bảng chi tiết `CKDT_GOI_TIN_CHI_TIET_THONG_KE` (dạng thống kê chung). Lưu `MA_TRUONG`, `MA_PHAN_HIEU`, `IS_CO_SO_CHINH`, `ID_LOP`, `MA_LOP`; các cột này không gửi Cổng vì spec không có `campusCode`. Sửa index theo Sở và năm học (ví dụ `{MA_SO_GD, TRANG_THAI, MA_NAM_HOC, NGAY_TAO}`).
11. **Review nhiều vòng bằng agent độc lập** (`/superpowers:requesting-code-review`), sửa luôn các lỗi tìm được:
    - Chốt chặn "DB năm học rỗng", "không khớp mã", "giảm đột ngột" (ngưỡng 30%).
    - Giới hạn của Cổng, Mongo và SQL.
    - Script migrate: bước đổi tên bảng không chạy lại được nếu dừng giữa chừng, migration chỉ chuyển bản ghi đúng kiểu (không bịa `false` hay `[]`), điền `MA_NAM_HOC` và `MA_SO_GD` cho dữ liệu cũ, `quit(1)` nếu còn bản ghi vi phạm.
    - Aggregation tính mốc chốt chặn vượt 100 MB nên chia 2 pha.
    - Thêm `[BsonIgnoreExtraElements]` và `[JsonRequired]`.
12. **Triển khai (2026-12-08 đến 2026-12-09).** Người dùng chọn "Không commit" và ban đầu bỏ qua Task 5/5b.
    - Task 2: cấu hình, DTO, `JsonGzipHelper`, `UuidV7`, `LoaiGoiTin`, `CongGdThoiGian`.
    - Task 3: `CongGdSigner`, `CongGdJson`, `CongGdClient`.
    - Task 4/4b: builder chữ ký số của trường và tiến độ học bạ.
    - Task 6: entity Mongo, `CkdtGoiTinMongoService`, `KetQuaMapper`, `QuyetDinhGui`.
    - Task 7: `GuiChuKySoTruongService`.
    - Task 8: project worker, README, test DI.
    - Review cuối toàn nhánh: sửa 3 lỗi quan trọng và 5 lỗi nhỏ.
    - Sau khi người dùng trả lời các câu hỏi mở: làm Task 5/5b (SQL), Task 9 (nhiều Sở trong một tiến trình, `XacThucTheoSo`), Task 10 (log console, giá trị mặc định trong code, dry-run rồi bỏ dry-run theo yêu cầu).
13. **Cuối phiên (2026-12-14).** Người dùng yêu cầu không commit phần đã chụp ảnh. Kiểm tra cho thấy 5 file `document/mongo/` đã nằm trong một commit trước đó và đã push lên nhánh làm việc. Đã `git rm -r --cached document/mongo` và thêm `document/mongo/` vào `.git/info/exclude`.

## Lỗi / nguyên nhân / cách sửa

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `CKDT.sln` bị ghi đè thành rỗng | Visual Studio đang mở file | Ghi lại file, hướng dẫn Reload |
| Không thấy thư mục trên đĩa | Solution folder là ảo | Giải thích, không tạo thư mục |
| Script Python sửa file thiết kế làm hỏng chuỗi và CRLF | Thay thế chuỗi thô | Viết lại script, khôi phục CRLF |
| Helper `UuidV7` và `JsonNenHelper` trùng chức năng có sẵn | Chưa tìm helper cũ | Dùng lại `CompressStringHelper` |
| Đổi tên `CongGdEvent` khi agent đang viết code | Xung đột thay đổi đồng thời | Chờ agent xong rồi đổi một lượt |
| `QI.Presentation.WebApi.xml` bị đổi sau build | Project test tham chiếu WebApi, bật `DocumentationFile` | `git checkout -- QI.Presentation.WebApi/QI.Presentation.WebApi.xml` sau mỗi lần build |
| `ChuanCap` crash khi `MA_CAP_HOC` rỗng hoặc lớp có dòng ở nhiều trường (Task 4b) | Thiếu kiểm null | Sửa hàm chuẩn hoá |
| Mọi `InvalidOperationException` bị coi là "DB rỗng" (Task 7) | Bắt exception quá rộng | Thêm exception riêng |
| Sở mất kết nối làm chậm các Sở sau; secret gắn theo vị trí danh sách (Task 9) | Thiết kế chạy tuần tự, cấu hình theo chỉ số | Dừng bước của Sở đó; thêm `XacThucTheoSo[MaSoGD]` |
| Agent con lỗi mạng và lỗi giới hạn 5 giờ giữa chừng | Hạ tầng | Giao lại, hoặc gửi tiếp qua SendMessage |

## Quyết định và lưu ý quan trọng

- Tên gọi sự kiện thay cho số mục trong spec: dùng "chữ ký số của trường" và "tiến độ học bạ theo lớp".
- Giới hạn gửi: tối đa 500 bản ghi mỗi sự kiện, body tối đa 900.000 byte (Cổng giới hạn 1 MB). Thử lại 5 lần, backoff 1/2/4/8 giây (trần 60), ký lại timestamp mỗi lần. Lỗi 4xx không thử lại; 401, 429, 5xx xử lý riêng.
- Chốt chặn: DB rỗng, không khớp mã, giảm đột ngột (ngưỡng 30%). Chữ ký số của trường gửi toàn bộ hằng ngày (01:00), tiến độ học bạ phải gửi trước 02:00.
- Quy tắc nghiệp vụ tiến độ học bạ (người dùng chốt): chỉ tính dòng `IS_MAX_VERSION_KY_DIEN_TU = 1`; `created` đếm cả `HUY`; các số GVCN ký, hoàn thành ký, phát hành loại học bạ `HUY`; `classId` lấy `LOP.MA_GUID`; cấp học "02"; con dấu đã duyệt là `DA_DUYET`; mã trường và phân hiệu dùng nguyên giá trị trong DB, mã giáo viên đổi sang `NHAN_SU.API_MA_BO` qua `ID_NHAN_SU`.
- Quy tắc đặt tên của người dùng: thư mục `Services` chỉ chứa service; class, model, helper đặt đúng thư mục với tiền tố `Ckdt*` hoặc `CongGd*` và hậu tố theo thư mục; gom các thứ nhỏ cùng mục đích; namespace helper là `QI.Service.Helper.CongGiaoDucSo` vì class `Helpers` có sẵn gây xung đột.
- Phương pháp thực thi: `superpowers:subagent-driven-development` (agent implement từng task, agent review độc lập, review cuối toàn nhánh). Vì chọn "không commit", thay đổi được theo dõi bằng snapshot working tree trong `.superpowers/sdd/...`.
- Người dùng yêu cầu không bao giờ commit hoặc push thay họ. Một commit mốc (chứa `CKDT.slnx` và plan) do Claude tạo để người dùng xem diff.
- Secret, chuỗi kết nối và khoá API không được ghi vào file cấu hình; truyền qua biến môi trường.

## Việc còn dở

- Chạy `tao_collection_ckdt_goi_tin.js` trên Mongo dev, kiểm `explain()` và ghi phiên bản MongoDB.
- Chạy thử SQL trên DB dev, đối chiếu màn hình học bạ, kiểm `ID_NHAN_SU` khớp `NHAN_SU.ID`.
- Chưa có tài khoản Cổng test (ClientId, ClientSecret, BaseUrl) nên chưa gửi thật.
- Quyết định viết lại lịch sử git (cần `git push --force`) để loại 5 file `document/mongo` khỏi commit cũ. Chỉ làm khi người dùng xác nhận.
- Spec Cổng mới là dự thảo 0.14, còn mâu thuẫn về `schoolYear` ở sự kiện chữ ký số của trường.
