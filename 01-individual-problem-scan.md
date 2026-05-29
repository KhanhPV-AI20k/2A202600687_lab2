# 01 - Quét vấn đề cá nhân

## Giai đoạn 1 - Bảng scan 5 vấn đề

| # | Lăng kính | Vấn đề quan sát được | Ai đang đau? | Dấu hiệu thật |
|---|---|---|---|---|
| 1 | Tốn thời gian, AI có thể tốt hơn, pain từ người khác | Người tìm thuê căn hộ/phòng ở Hà Nội phải tự lọc quá nhiều tin đăng thiếu thông tin, tin rác, tin hết phòng hoặc chưa được xác minh. | Sinh viên, người mới đi làm, người chuyển đến Hà Nội; đặc biệt ở các khu như Vinhomes Smart City. | Phải đọc nhiều bài trên Facebook group/web bất động sản, chat hỏi lại cùng một bộ câu hỏi, mất nhiều giờ để shortlist nhưng vẫn lo lừa đảo. |
| 2 | Lặp lại, tốn thời gian | Sinh viên trước deadline không biết bài nộp đã đủ field theo rubric hay chưa. | Sinh viên làm lab/assignment. | Phải đọc lại đề bài, rubric và file nộp; dễ sót field như metric, boundary, reflection, workflow. |
| 3 | Lặp lại, AI có thể tốt hơn | Nhóm học tập/dự án bị rơi task và quyết định vì thông tin nằm rải rác ở Zalo, Discord, Google Docs. | Thành viên nhóm, leader nhóm. | Mỗi lần họp xong phải hỏi lại ai làm gì, deadline nào, quyết định cũ nằm ở đâu. |
| 4 | Pain từ người khác, tốn thời gian | Thực tập sinh/người mới vào team phải hỏi lại nhiều quy trình onboarding và tài liệu cũ. | Intern, new hire, buddy/mentor. | Người mới hỏi lặp lại cách setup, quy trình báo cáo, người phụ trách; mentor mất thời gian trả lời lại. |
| 5 | Lặp lại, đời sống cá nhân | Nhóm bạn/roommates khó theo dõi chi tiêu chung, ai đã trả tiền, ai còn nợ bao nhiêu. | Nhóm bạn đi chơi, ở chung, làm project chung. | Bill nằm ở nhiều app/chat; cuối tháng phải tổng hợp lại thủ công, dễ quên hoặc tranh cãi nhỏ. |

## Giai đoạn 2 - Chọn top 3 vấn đề

| Xếp hạng | Vấn đề | Vì sao chọn | Điều còn chưa chắc |
|---|---|---|---|
| 1 | Tìm căn hộ/phòng thuê đã xác minh ở Hà Nội | Pain rõ, actor cụ thể, workflow có nhiều bước, bottleneck lớn ở việc lọc tin và xác minh, AI có thể hỗ trợ matching và tạo listing có cấu trúc. | Cần validate bằng phỏng vấn người từng tìm nhà và người đăng/pass phòng; cần giới hạn khu vực pilot. |
| 2 | AI kiểm tra bài nộp trước deadline | Gần với bối cảnh học tập, workflow rõ, metric dễ đo, phù hợp với LLM đọc rubric và checklist. | Cần cẩn thận để AI không thay sinh viên làm bài; chỉ nên kiểm tra thiếu field/rubric. |
| 3 | Trợ lý tổng hợp task/quyết định trong nhóm | Nhiều nhóm gặp, workflow lặp lại, AI có thể đọc/tóm tắt thông tin rải rác và tạo follow-up. | Cần có data đầu vào đủ rõ; nếu chat quá lớn hoặc quá riêng tư thì khó triển khai. |

Card tôi muốn pitch nhất:

```text
Verified AI Rental Match - Trợ lý tìm căn hộ/phòng thuê đã xác minh ở Hà Nội.
```

Vì sao:

```text
Đây là bài toán có pain mạnh và dễ giải thích: người tìm nhà mất nhiều thời gian lọc tin, sợ lừa đảo, phải chat lặp lại với nhiều người đăng. Ý tưởng cũng có ranh giới rõ: AI chỉ hỗ trợ hỏi đáp, lọc, matching và tạo bài đăng; KYC/xác minh căn nhà vẫn cần con người kiểm tra.
```

## Problem Card #1 - Verified AI Rental Match

```text
┌──────────────────────────────────────────────┐
│ PROBLEM CARD #1                              │
│                                              │
│ Problem 1 câu: Người tìm thuê căn hộ/phòng   │
│ ở Hà Nội mất quá nhiều thời gian lọc tin     │
│ không phù hợp và khó biết tin nào đáng tin.  │
│                                              │
│ Ai đang đau? Sinh viên, người mới đi làm,    │
│ người chuyển đến Hà Nội; chủ nhà/người pass  │
│ phòng cũng phải trả lời lặp lại nhiều câu.   │
│                                              │
│ Workflow hiện tại:                           │
│ 1. Tìm tin → 2. Đọc từng bài → 3. Chat hỏi   │
│ lại → 4. Tự đánh giá rủi ro → 5. Hẹn xem     │
│                                              │
│ Bước nghẽn nhất: Lọc tin và xác minh         │
│ listing  (90-120 phút/lần)                   │
│                                              │
│ Đo thành công bằng gì? Giảm thời gian tạo    │
│ shortlist từ khoảng 120 phút xuống dưới      │
│ 30 phút; 90% listing có đủ field quan trọng. │
│                                              │
│ Quick gut: □ No AI □ Rule ☑ Workflow         │
│            □ Agent □ Chưa biết               │
└──────────────────────────────────────────────┘
```

Ảnh workflow: [01-individual-problem-scan-workflow-card-1.png](01-individual-problem-scan-workflow-card-1.png)

Checklist chọn ý tưởng:

- Actor rõ: người tìm thuê nhà ở Hà Nội, chủ nhà/người pass phòng.
- Workflow hiện tại có thể vẽ được: tìm tin → đọc bài → chat hỏi lại → tự đánh giá rủi ro → hẹn xem.
- Bước nghẽn cụ thể: lọc tin và xác minh độ tin cậy của listing.
- Tác động có thể đo hoặc ước lượng: thời gian shortlist, số tin nhắn hỏi lại, tỷ lệ listing đủ thông tin.
- Có thể so sánh No AI / Rule / Workflow / Agent: có thể dùng form + rule filter, nhưng Workflow AI phù hợp hơn vì cần hiểu nhu cầu người thuê và mô tả listing.
- Không quá rộng cho một buổi lab: pilot trong một khu như Vinhomes Smart City.

## Problem Card #2 - AI kiểm tra bài nộp trước deadline

```text
┌──────────────────────────────────────────────┐
│ PROBLEM CARD #2                              │
│                                              │
│ Problem 1 câu: Sinh viên trước deadline      │
│ thường không chắc bài nộp đã đủ field theo   │
│ đề bài/rubric hay chưa.                      │
│                                              │
│ Ai đang đau? Sinh viên làm lab, assignment   │
│ hoặc project có rubric chi tiết.             │
│                                              │
│ Workflow hiện tại:                           │
│ 1. Mở rubric → 2. Đọc yêu cầu → 3. Mở bài    │
│ làm → 4. Đối chiếu field → 5. Sửa và nộp     │
│                                              │
│ Bước nghẽn nhất: Đối chiếu rubric với bài    │
│ làm thủ công  (30-45 phút/lần)               │
│                                              │
│ Đo thành công bằng gì? Giảm thời gian check  │
│ từ khoảng 45 phút xuống dưới 10 phút; phát   │
│ hiện ít nhất 90% field bắt buộc bị thiếu.    │
│                                              │
│ Quick gut: □ No AI □ Rule ☑ Workflow         │
│            □ Agent □ Chưa biết               │
└──────────────────────────────────────────────┘
```

Ảnh workflow: [01-individual-problem-scan-workflow-card-2.png](01-individual-problem-scan-workflow-card-2.png)

Checklist chọn ý tưởng:

- Actor rõ: sinh viên cần nộp bài đúng rubric.
- Workflow hiện tại có thể vẽ được: mở rubric → đọc yêu cầu → mở bài làm → đối chiếu → sửa và nộp.
- Bước nghẽn cụ thể: đối chiếu rubric với bài làm thủ công.
- Tác động có thể đo hoặc ước lượng: thời gian check bài, số field bắt buộc bị thiếu.
- Có thể so sánh No AI / Rule / Workflow / Agent: checklist/template là phương án non-AI; Workflow AI tốt hơn khi rubric dài và bài làm có nhiều phần text.
- Không quá rộng cho một buổi lab: chỉ tập trung vào check completeness, không để AI viết thay bài.

## Problem Card #3 - Trợ lý tổng hợp task và quyết định trong nhóm

```text
┌──────────────────────────────────────────────┐
│ PROBLEM CARD #3                              │
│                                              │
│ Problem 1 câu: Nhóm học tập/dự án dễ quên    │
│ task và quyết định vì thông tin nằm rải rác  │
│ ở nhiều kênh chat và tài liệu.               │
│                                              │
│ Ai đang đau? Thành viên nhóm, leader nhóm,   │
│ người phụ trách tổng hợp sau buổi họp.       │
│                                              │
│ Workflow hiện tại:                           │
│ 1. Chat nhóm → 2. Ghi notes → 3. Leader đọc  │
│ lại → 4. Hỏi lại owner/deadline → 5. Recap   │
│                                              │
│ Bước nghẽn nhất: Tìm lại task, owner,        │
│ deadline và decision  (20-40 phút/lần)       │
│                                              │
│ Đo thành công bằng gì? Giảm thời gian recap  │
│ từ khoảng 30 phút xuống dưới 10 phút; 100%   │
│ task có owner và deadline.                   │
│                                              │
│ Quick gut: □ No AI □ Rule ☑ Workflow         │
│            □ Agent □ Chưa biết               │
└──────────────────────────────────────────────┘
```

Ảnh workflow: [01-individual-problem-scan-workflow-card-3.png](01-individual-problem-scan-workflow-card-3.png)

Checklist chọn ý tưởng:

- Actor rõ: leader nhóm và các thành viên cần biết task/decision.
- Workflow hiện tại có thể vẽ được: chat nhóm → ghi notes → đọc lại nhiều nguồn → hỏi lại owner/deadline → recap.
- Bước nghẽn cụ thể: tổng hợp task, owner, deadline và quyết định từ nhiều nguồn rải rác.
- Tác động có thể đo hoặc ước lượng: thời gian recap, số task có owner/deadline, số lần hỏi lại.
- Có thể so sánh No AI / Rule / Workflow / Agent: template meeting notes là phương án non-AI; Workflow AI phù hợp khi cần đọc/tóm tắt ngữ cảnh từ chat và notes.
- Không quá rộng cho một buổi lab: chỉ làm recap sau họp, chưa cần quản lý project tự động end-to-end.
