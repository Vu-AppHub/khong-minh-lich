# Hướng dẫn làm việc trong repo

## Quy trình sản phẩm và kỹ thuật VU AppHub

### Trao đổi bằng tiếng Việt trước khi triển khai

- Làm việc trực tiếp với Product Owner bằng tiếng Việt. Đọc repo và các hướng dẫn theo thư mục, xác định người dùng, mục tiêu sản phẩm, nguyên nhân gốc, ràng buộc và tiêu chí nghiệm thu. Phản biện giả định, so sánh phương án và đánh đổi, rồi đề xuất cách làm đơn giản nhất đạt mục tiêu.
- Dùng tư duy nguyên lý đầu tiên, TRIZ để nhận diện và giải mâu thuẫn, STC để thử thay đổi quy mô, thời gian và chi phí khi có ích. Phân tích sản phẩm, UX và kiến trúc trong cùng cuộc trao đổi.
- Khi đang thảo luận, chỉ nghiên cứu, đọc và đề xuất. Chỉ sửa file, viết code, tạo nhánh hoặc PR sau khi chủ sở hữu phê duyệt rõ phạm vi triển khai, ví dụ “Chốt, triển khai đi”. Xin phê duyệt lại khi phạm vi thay đổi đáng kể. Phê duyệt triển khai công việc và phê duyệt production là hai quyết định riêng.

### Phát triển theo yêu cầu trên cloud

- Dùng Codex Cloud, GitHub và tích hợp gốc Cloudflare Pages hoặc Workers Builds khi phù hợp. GitHub lưu mã nguồn, PR, kết quả kiểm thử và bằng chứng phát hành. Dùng môi trường cloud của ứng dụng, hạn mức sẵn có và tài nguyên miễn phí hiện hữu. Không mua credit/API, không phụ thuộc máy cá nhân, không yêu cầu ChatGPT–Codex Bridge hoặc Ubuntu Bridge, không lập lịch tự phát sinh công việc phát triển.
- Giữ hành vi hiện có ngoài phạm vi được duyệt. Làm trên nhánh riêng và mở PR nháp. Chạy lint, test, build và kiểm thử trình duyệt theo repo và phạm vi thay đổi. Ghi kết quả, tiêu chí nghiệm thu, hướng dẫn triển khai và cách rollback khi áp dụng.
- Với thay đổi cần Preview, xác nhận đúng repo, tài khoản, dự án và nhánh, môi trường Preview cách ly khỏi production và sử dụng dữ liệu thử. Ghi URL HTTPS, commit SHA trùng PR head, trạng thái provider và kết quả smoke test. Nếu thiếu quyền hoặc bằng chứng, báo chính xác phần chưa xác minh.
- Xác nhận nhánh production, cơ chế auto-deploy và các trigger trước khi thao tác có thể phát hành. Chỉ merge nhánh có thể phát hành hoặc deploy production khi chủ sở hữu phê duyệt riêng cho SHA đã kiểm thử. Mọi thay đổi auto-deploy production cần phê duyệt rõ ràng.

### Chuẩn phát hành VU AppHub

- Với mỗi bản phát hành ứng dụng, đồng bộ version trong `package.json`, lockfile và `.apphub/app.json`, cùng nhãn phiên bản frontend và health endpoint nếu repo có. Ghi ngày, tính năng mới, cải tiến, sửa lỗi và thay đổi không tương thích trong `CHANGELOG.md`. Đặt công việc chờ phát hành dưới Unreleased khi cần. Thay đổi chỉ về tài liệu không tự tạo bản phát hành, tăng phiên bản hay tạo tag.
- Duy trì `.apphub/features.json` và `.apphub/roadmap.json`. Giữ ID ổn định, phản ánh tính năng thực tế và các mốc tiếp theo, bổ sung tiêu chí nghiệm thu đo được. `app.json` là đối tượng. Features và roadmap là mảng tối đa 200 mục mỗi file, mỗi mục có `id` và `title`. Các trường hỗ trợ gồm `state`, `description`, `version`; roadmap còn hỗ trợ `priority`, `date`, `progress`, `criteria`.
- Lưu token, khóa riêng và mật khẩu trong kho bí mật của nhà cung cấp. Metadata chỉ ghi tên môi trường hoặc tham chiếu cần thiết. Giữ quyền tối thiểu, tách credential đọc theo dõi khỏi credential triển khai, tách Preview khỏi production và Pages khỏi Workers khi ứng dụng có cả hai.
- Phân biệt phiên bản nguồn, bản đã kiểm thử và bản đang phục vụ production. Trước khi phát hành, ghi deployment hiện tại và điểm khôi phục phù hợp. Sau khi được duyệt, đối chiếu deployment production thực sự đang phục vụ với đúng SHA/version và Git tag hoặc release duy nhất trên commit đó. Ghi URL, deployment ID, phiên bản/traffic Worker nếu có, thời điểm xác minh và kết quả smoke test. Với Direct Upload, lưu thêm hash artifact và liên kết với SHA. Thiếu bằng chứng hoặc SHA không xác định duy nhất thì chưa đánh dấu deployed. Đồng bộ bằng chứng GitHub và Cloudflare để AppHub phản ánh release.
