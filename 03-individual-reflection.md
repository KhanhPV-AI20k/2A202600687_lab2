# 03 - Individual Reflection

## Tôi đã tham gia vào phần nào?

| Hoạt động | Tôi đã làm gì? | Kết quả / ảnh hưởng |
|---|---|---|
| Scan cá nhân | Em dùng Codex để đọc worksheet, scan 5 problems và chọn top 3 problems. | Có file `01-individual-problem-scan.md` với 5 problems, top 3 và Problem Cards. |
| Pitch Problem Card | Em chuẩn bị 3 candidate problems để trình bày trong nhóm. | 3 candidates của em được đưa vào Bước 3.1 cùng 9 candidates khác của nhóm. |
| Challenge bài của bạn khác | Em nhìn các bài theo actor, bottleneck, metric, scope và mức AI phù hợp. | Giúp so sánh idea tìm nhà của em với các bài khác như đối chiếu bill, lọc CV, recap họp, đọc paper. |
| Gom trùng / cluster | Nhóm gom 12 candidates thành 4 cụm: trích xuất/tổng hợp tài liệu, xử lý dữ liệu đầu vào lộn xộn, tổng hợp deadline/task, và matching 2 phía. | Idea tìm nhà của em nằm ở cụm matching 2 phía; nhóm thấy scope lớn hơn bài đối chiếu bill. |
| Chọn candidate problem | Nhóm chọn **Đối chiếu bill ảnh chuyển khoản** của Nguyễn Dương Hiếu làm candidate chính. | Bài này có actor rõ, workflow ngắn, bottleneck cụ thể, impact đo được bằng phút/tiền và có thể pilot nhanh. |
| Validation / research | Nhóm xác định rủi ro cần kiểm chứng là OCR có đọc tốt ảnh bill từ Zalo không, nhất là ảnh mờ/mất góc. | Việc validation tiếp theo nên là test với ảnh bill thật để đo tỷ lệ nhận diện sai và thời gian tiết kiệm. |
| Workflow nhóm | Em đã tạo workflow cho 3 cards cá nhân; với bài nhóm, workflow chính là quản lý nhận ảnh bill, đọc mắt, nhập Excel, dò bill trùng và kiểm tra lệch tiền. | Bài nhóm có workflow before/after rõ: từ đọc/nhập tay sang OCR + phát hiện trùng + người quản lý review. |
| Problem Statement | Em hiểu Problem Statement nhóm nên tập trung vào quản lý ca/chủ cửa hàng nhỏ phải đối chiếu hàng chục ảnh bill chuyển khoản cuối ca. | Bottleneck là đọc mắt + nhập tay + dò bill trùng; success metric có thể là giảm thời gian đối chiếu và giảm lỗi nhập/trùng bill. |
| Rule / Workflow / Agent | Nhóm thiên về **Workflow**, không cần Agent. | OCR và dedup xử lý bước lặp lại; con người vẫn review các bill nghi ngờ hoặc ảnh chất lượng thấp. |
| Decision | Nhóm ưu tiên bài đối chiếu bill ảnh chuyển khoản hơn các bài còn lại. | Lý do: scope vừa lab, data mẫu dễ chuẩn bị, kỹ thuật rõ, boundary AI rõ và không phải xây platform lớn. |

## Bảng dùng AI trong reflection

| Phase | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai/hời hợt ở đâu? | Tôi sửa gì bằng nhận định của mình? |
|---|---|---|---|---|
| Scan | Dùng Codex để đọc worksheet và gợi ý cách scan problem. | Giúp tách rõ actor, workflow, bottleneck, metric. | Ban đầu có phần ghi lại đề quá dài. | Em yêu cầu bỏ phần thừa, chỉ giữ nội dung bài làm. |
| Problem Card | Dùng Codex để chuẩn hóa 3 ideas thành Problem Card. | Giúp viết rõ problem, người đau, bước nghẽn và metric. | Một số đoạn ban đầu còn tiếng Việt không dấu. | Em yêu cầu chuyển toàn bộ sang tiếng Việt có dấu. |
| Workflow | Dùng Codex tạo workflow image cho 3 cards. | Giúp render ảnh rõ ràng, có current/future workflow. | Ảnh đầu bị hơi chật và có text không dấu. | Em yêu cầu chỉnh layout và render lại ảnh. |
| Research | Dùng AI ở mức đọc/đối chiếu thông tin nhóm đã có, chưa dùng để bịa số liệu. | Giúp em hiểu vì sao bài bill ảnh chuyển khoản được shortlist mạnh hơn idea tìm nhà. | AI có thể dễ kết luận quá sớm nếu thiếu dữ liệu ảnh bill thật. | Em giữ lại giả định cần validate: OCR với ảnh Zalo mờ/mất góc. |
| Problem Statement | Dùng Codex để soi xem bài nhóm có đủ actor, workflow, bottleneck, metric, boundary chưa. | Giúp thấy bài bill có statement rõ hơn: quản lý ca/chủ cửa hàng đối chiếu bill cuối ca. | Nếu viết quá nhanh sẽ biến thành "làm OCR app" thay vì problem-first. | Em giữ trọng tâm là giảm thời gian và lỗi đối chiếu bill, không phải demo OCR cho đẹp. |
| Rule / Workflow / Agent | Dùng Codex để so sánh No AI / Rule / Workflow / Agent. | Giúp thấy bài này phù hợp Workflow: OCR + dedup + human review. | AI có thể gợi ý Agent không cần thiết. | Em đồng ý không chọn Agent vì các bước khá rõ và cần người kiểm tra kết quả nghi ngờ. |
| Decision | Dùng Codex để tóm tắt logic sau khi nhóm đã chọn candidate. | Giúp diễn đạt lý do chọn: actor rõ, impact đo được, pilot được trong lab. | Không dùng AI để quyết định thay nhóm. | Nhóm vẫn tự chọn bài Đối chiếu bill ảnh chuyển khoản. |

## Reflection câu hỏi mở

Em học được rằng khi nghe top 3 problems của các bạn khác, bài tốt nhất không nhất thiết là bài nghe "lớn" nhất. Idea tìm nhà của em có pain thật nhưng scope rộng, cần platform 2 phía và KYC. Trong khi bài đối chiếu bill ảnh chuyển khoản nhỏ hơn nhưng actor rõ hơn, workflow ngắn hơn và có thể đo impact ngay.

Nhóm có lúc dễ bị solution-first khi nói về AI matching, OCR hoặc agent. Điểm quan trọng là phải kéo về problem: ai đang đau, đang làm gì thủ công, bước nghẽn nào mất bao lâu, nếu sửa thì metric nào tốt hơn. Với bài bill, problem rõ là cuối ca quản lý phải đọc mắt hàng chục ảnh chuyển khoản, nhập Excel và dò lại bill trùng/lệch tiền.

Em thay đổi ý kiến sau khi bị challenge. Ban đầu em muốn pitch idea tìm nhà thuê ở Hà Nội, nhưng khi so với bài bill, em thấy idea của mình khó pilot trong lab vì cần nguồn listing, KYC và network effect. Bài bill có thể test bằng data mẫu ngay, đo thời gian trước/sau và đặt boundary AI rõ hơn.

Đóng góp thật sự của em là chuẩn bị 3 candidates, đưa idea tìm nhà vào nhóm để so sánh, và tham gia nhìn các candidates theo tiêu chí actor/workflow/bottleneck/metric. Em cũng dùng Codex để chuẩn hóa phần cá nhân và giúp em phản tư lại vì sao nhóm chọn bài của Nguyễn Dương Hiếu.

Nếu làm lại, em sẽ challenge nhóm mạnh hơn ở phần evidence: yêu cầu mỗi candidate có ít nhất một baseline cụ thể, ví dụ số phút/lần, số ảnh bill/ca, số lỗi nhập tay hoặc số lần phải dò lại. Với bài bill, em sẽ muốn nhóm test nhanh 10-20 ảnh chuyển khoản thật từ Zalo để biết OCR có đủ tốt không trước khi chốt success metric.
