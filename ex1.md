# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

**Đáp án lựa chọn:** **C**

---

## Phân tích chi tiết
Phương án C là tối ưu nhất vì nó phân bổ công cụ theo đúng thế mạnh và phạm vi ngữ cảnh của từng loại trợ lý, đồng thời hạn chế tối đa việc chuyển đổi ngữ cảnh:

- **Tài liệu API (API Guide):** Web Chat có khả năng lập luận ngôn ngữ mạnh, phù hợp để phác thảo tài liệu hướng dẫn bằng Markdown.
- **Refactor lớp Book:** Trợ lý lập trình cấp cao (Repository-wide Assistant) có thể phân tích toàn bộ dự án, hiểu mối quan hệ giữa các file, và cập nhật đồng bộ cấu trúc Book trên nhiều tệp tin. Điều này tận dụng khả năng quản lý ngữ cảnh rộng, tránh việc phải copy-paste thủ công.
- **Sửa lỗi cú pháp nhỏ:** Inline Code Assistant ngay trong IDE là công cụ nhanh nhất, vì nó hoạt động trực tiếp tại dòng code đang mở, không cần chuyển đổi ngữ cảnh.

Cách phân bổ này giúp **giảm thiểu context switching**, tận dụng **đúng phạm vi hiểu ngữ cảnh** của từng công cụ, và nâng cao năng suất lập trình.

---

## Nhược điểm của các phương án khác
- **Phương án A:** Dùng Web Chat cho cả 3 tác vụ khiến lập trình viên phải liên tục copy-paste code từ IDE sang trình duyệt, gây mất thời gian và dễ sai sót. Ngoài ra, Web Chat không có khả năng quản lý ngữ cảnh toàn bộ dự án, nên việc refactor nhiều file sẽ thiếu chính xác.
- **Phương án B:** Dùng Inline Code Assistant cho cả 3 tác vụ không phù hợp. Công cụ này mạnh trong việc gợi ý code tại chỗ, nhưng không giỏi viết tài liệu dài bằng Markdown, và không thể phân tích đồng bộ nhiều file trong dự án.

---

## Kết luận
Phương án C là lựa chọn đúng đắn nhất vì nó **tối ưu hóa hiệu năng theo từng loại công cụ**, **hạn chế chuyển đổi ngữ cảnh**, và đảm bảo chất lượng cho cả ba loại tác vụ khác nhau trong dự án.
