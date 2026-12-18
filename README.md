# Xử lý công việc ĐHTT

Phần mềm cho máy tính Windows, giúp xử lý công việc trên hệ thống Điều hành trực tuyến (ĐHTT) nhanh hơn: tự tải tài liệu của công việc về máy, xem nhiều tài liệu ngay trong phần mềm, lập báo cáo theo mẫu Word với chức năng tự động điền, rồi gửi kết quả lên ĐHTT.

> Kho này là nơi **phát hành** phần mềm (bộ cài và các bản cập nhật). trong thời gian tới, Kho sẽ chuyển sang chế độ riêng tư, chỉ tài khoản được cấp quyền mới tải được. Phần mềm chỉ dành cho nội bộ đơn vị, không phân phối rộng rãi.

## Chức năng chính

- **Tải công việc theo đường dẫn**: dán đường dẫn công việc trên ĐHTT, phần mềm tải về toàn bộ tài liệu đính kèm (kể cả tài liệu trong phần trao đổi) vào một thư mục riêng cho công việc.
- **Tự phát hiện công việc mới**: định kỳ kiểm tra công việc mới được giao, hiện bảng cho bạn chọn việc ưu tiên, việc bỏ qua, đặt tên thư mục rồi tải về.
- **Xem tài liệu nhiều khung**: mở PDF, Word, Excel ngay trong phần mềm, chia hai khung để đối chiếu tài liệu.
- **Lập báo cáo theo mẫu**: tạo, sửa, quản lý mẫu báo cáo Word; nhiều ô tự động điền từ thông tin công việc và file phiếu trình / tờ trình. Lưu nháp, xuất DOCX, xuất PDF.
- **Kiểm tra chính tả tiếng Việt** ngay trong form nhập.
- **Gửi lên ĐHTT**: đăng nội dung thảo luận và đính kèm báo cáo lên công việc mà không cần mở trình duyệt, có bước xem lại trước khi gửi.
- **Sao lưu, khôi phục dữ liệu** khi đổi máy tính.
- **Tự cập nhật**: có bản mới thì phần mềm tải về và dùng từ lần mở sau; dữ liệu và mẫu của bạn được giữ nguyên.

## Yêu cầu

- Máy tính Windows 10 hoặc 11.
- Trình duyệt **Microsoft Edge** (có sẵn trên Windows).
- Để xem Word, Excel và xuất PDF: cài Microsoft Word, Excel (hoặc LibreOffice).
- **Không cần quyền quản trị (admin)** để cài đặt.

## Tải về và cài đặt

1. Vào mục **Releases** của kho này.
2. Mở bản có tên **"Bo cai &lt;số phiên bản&gt;"** (ví dụ *Bo cai 1.2.3*; đây là bản tiền phát hành, đánh dấu *Pre-release*).
3. Ở phần **Assets**, tải file **`XuLyCV_Setup.exe`**.
4. Chạy file vừa tải và làm theo các bước. Phần mềm được cài riêng cho tài khoản Windows của bạn tại thư mục `%LOCALAPPDATA%\Programs\XuLyCV`, kèm lối tắt ở Start Menu (và màn hình nền nếu bạn chọn).
5. Nếu Windows hiện cảnh báo bảo mật cho file lạ, chọn **Thông tin thêm → Vẫn chạy** (do bộ cài chưa có chữ ký số của nhà phát hành).

Cài đè lên bản cũ không làm mất dữ liệu. Muốn gỡ phần mềm: **Cài đặt Windows → Ứng dụng → Xử lý công việc ĐHTT → Gỡ cài đặt**. Dữ liệu của bạn không bị xóa khi gỡ.

Các bản có tên dạng **v1.2.x** trong Releases là **bản cập nhật tự động** của phần mềm, bạn không cần tải thủ công.

## Thiết lập lần đầu

Lần mở đầu tiên, phần mềm hiện bảng **Thiết lập ban đầu**:

1. Nhập **địa chỉ trang ĐHTT** của đơn vị (bắt đầu bằng `https://`).
2. Nhập **ID đăng nhập** và **mật khẩu** ĐHTT. Mật khẩu được lưu trong Windows Credential Manager của tài khoản máy này, không ghi vào file của phần mềm.
3. Chọn **thư mục gốc lưu công việc** (mặc định `Documents\CongViec_DHTT`). Mỗi công việc có một thư mục con riêng trong đó.
4. Bấm **Lưu và đăng nhập**.

Có thể đổi các thiết lập này bất cứ lúc nào ở **⚙ Cài đặt**. Mã truy cập cập nhật đã được cài sẵn cùng bộ cài, bạn không cần nhập.

## Sử dụng

Hướng dẫn chi tiết có ngay trong phần mềm (nút **?** ở hàng nút phía trên). Tóm tắt:

| Việc cần làm | Cách làm |
|---|---|
| Tải một công việc | Bấm **📂 Mở công việc…**, dán đường dẫn công việc trên ĐHTT |
| Xem công việc mới được giao | Bấm **⟳** (hoặc F5); khi có việc mới sẽ hiện dòng "Có N công việc mới được giao", bấm vào để chọn và tải |
| Lập báo cáo | Mở công việc, chọn mẫu, điền form (nhiều ô tự điền sẵn), bấm **Xuất DOCX** rồi **Xuất PDF** |
| Sửa báo cáo bằng Word | **Mở DOCX để sửa**; xuất DOCX xong mới sửa tay rồi xuất PDF (xuất lại sẽ thay bản đã sửa tay) |
| Gửi lên ĐHTT | **📤 Gửi lên ĐHTT**: nhập nội dung, tick tệp đính kèm, xem lại rồi bấm Gửi (nội dung đã gửi không rút lại được từ phần mềm) |
| Kiểm tra chính tả | Bật nút kiểm tra chính tả ở dưới form (mặc định tắt) |

## Đổi máy tính

Dữ liệu của phần mềm (cài đặt, mẫu báo cáo, bản nháp, thông tin công việc) sao lưu được ngay trong phần mềm. **Thư mục công việc (tài liệu, báo cáo) không nằm trong file sao lưu**, bạn tự sao chép sang máy mới.

1. Máy cũ: **⚙ Cài đặt → 💾 Sao lưu…**, lưu file `.zip`. Sao chép file này và cả thư mục công việc sang máy mới.
2. Máy mới: cài phần mềm, mở lên, bấm **⚙ Cài đặt → 📥 Khôi phục…**, chọn file `.zip`.
3. Chọn thư mục gốc công việc trên máy mới; phần mềm tự nối lại các công việc và báo công việc nào chưa thấy thư mục.
4. Phần mềm đóng lại; mở lại và đăng nhập ĐHTT một lần.

File sao lưu không chứa mật khẩu và phiên đăng nhập.

## Cập nhật

Phần mềm tự kiểm tra bản mới khi mở (có thể tắt trong Cài đặt). Có bản mới thì tải về và dùng từ lần mở sau. Muốn kiểm tra ngay: **⚙ Cài đặt → ⟳ Kiểm tra cập nhật**. Mỗi bản cập nhật có chữ ký số; phần mềm từ chối bản không có chữ ký hợp lệ.

## Câu hỏi thường gặp

**Báo hết phiên đăng nhập, không tải được?** Vào **⚙ Cài đặt**, kiểm tra ID, mật khẩu rồi bấm **🔑 Đăng nhập lại**.

**Một số ô trong form không được điền sẵn?** Số, ngày, nội dung phiếu trình / tờ trình được đọc từ file PDF phiếu trình của công việc. Công việc không có file đó thì nhập tay.

**Xem Word báo "Đang chuyển… sang PDF" rất lâu?** Đóng các cửa sổ Word đang mở rồi thử lại.

**Xuất DOCX báo "File đang mở"?** Đóng file báo cáo trong Word rồi xuất lại.

**Gặp lỗi thì báo thế nào?** Gửi người phụ trách số phiên bản (ở đầu trang hướng dẫn trong phần mềm) và vài dòng cuối của khung **Nhật ký** (góc dưới bên trái cửa sổ).

---

Tác giả: Huỳnh Văn Quang Trung. Phần mềm dùng nội bộ; không chứa và không gửi dữ liệu của bạn đi đâu ngoài hệ thống ĐHTT của đơn vị.
