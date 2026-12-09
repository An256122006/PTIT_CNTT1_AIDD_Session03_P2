# Trả lời bài S03-P2: Hai yêu cầu, một việc

## 1. Chấm từng phần theo bảng kiểm lại của Lesson 02

Theo bảng kiểm lại (Mục 2.1 và Mục 4.3 của Lesson 02):
- **Mục tiêu**: Có vế *"để làm gì"* (làm gì, để làm gì).
- **Bối cảnh**: Nêu thứ phụ thuộc vào kết quả, nằm ngoài code (agent không tự thấy).
- **Ràng buộc**: Gọi tên file, dòng/phần giữ nguyên, kèm lý do.
- **Tiêu chí hoàn thành**: Lệnh chạy được kèm kết quả mong đợi.

### 1.1. Yêu cầu của Nam (`ban_nam`)

> *"Cho lệnh chạy nhận ngày kiểu 11/12/2026, chị Linh quen gõ vậy."*

| Phần | Đánh giá | Câu quyết định & giải thích |
|---|---|---|
| **Mục tiêu** | **Yếu** | *"Cho lệnh chạy nhận ngày kiểu 11/12/2026, chị Linh quen gõ vậy."* — Có nêu lý do ngắn (*"chị Linh quen gõ vậy"*), nhưng chỉ viết *"nhận ngày kiểu 11/12/2026"* chứ không nói rõ *"nhận thêm"* hay giữ dạng cũ, khiến agent hiểu thành thay thế hoàn toàn định dạng `YYYY-MM-DD`. |
| **Bối cảnh** | **Thiếu** | Không có câu nào nêu ngày được đọc ở `src/app.js`, giờ cố định `17:00`, hay lịch nhắc tự động của nhóm vẫn chạy `node src/app.js 2026-12-11` mỗi chiều thứ Sáu. |
| **Ràng buộc** | **Thiếu** | Không gọi tên file cần sửa (`src/app.js`), không yêu cầu giữ dạng ngày cũ `2026-12-11`, không nhắc giữ nguyên test hay phạm vi thay đổi. |
| **Tiêu chí hoàn thành** | **Thiếu** | Không có bất kỳ lệnh chạy nào kèm kết quả mong đợi để kiểm chứng. |

### 1.2. Yêu cầu của Hà (`ban_ha`)

| Phần | Đánh giá | Câu quyết định & giải thích |
|---|---|---|
| **Mục tiêu** | **Có** | *"Mục tiêu: Lệnh chạy báo cáo nhận thêm ngày dạng ngày/tháng/năm (ví dụ 11/12/2026), để chị Linh gõ đúng thói quen, không phải đổi sang 2026-12-11."* — Nêu rõ việc cần làm (*nhận thêm*) và có đầy đủ vế *"để làm gì"*. |
| **Bối cảnh** | **Yếu** | *"Bối cảnh: Ngày được đọc ở src/app.js, giờ báo cáo cố định 17:00. Lịch nhắc tự động của nhóm vẫn chạy node src/app.js 2026-12-11 mỗi chiều thứ Sáu."* — Đã nêu tốt bối cảnh ngoài code về lịch nhắc tự động chạy `2026-12-11`, nhưng còn hở bối cảnh nhập liệu thực tế của người dùng: chị Linh có thể gõ ngày/tháng 1 chữ số (như `1/12/2026`) và vẫn dùng tham số tên người phía sau. |
| **Ràng buộc** | **Yếu** | *"Ràng buộc: Chỉ sửa src/app.js. Giữ dạng ngày cũ. Không sửa test, đừng làm gì thừa."* — Có gọi tên file (`src/app.js`), yêu cầu giữ dạng cũ và giữ test, nhưng chưa nêu **lý do** vì sao không sửa các file/test khác, chưa ràng buộc việc hỗ trợ ngày/tháng 1 chữ số, và cụm *"đừng làm gì thừa"* còn chung chung. |
| **Tiêu chí hoàn thành** | **Yếu** | Ba dòng tiêu chí (`node src/app.js 11/12/2026`, `node src/app.js 2026-12-11`, `npm test`) đều là lệnh kèm kết quả mong đợi, nhưng thiếu lệnh kiểm tra ca biên ngày/tháng 1 chữ số (`node src/app.js 1/12/2026`) và lệnh kèm tên người (`node src/app.js 11/12/2026 Nam`). |

---

## 2. Kết quả chạy thật trên `ban_nam` và `ban_ha`

Chạy trực tiếp trong hai thư mục `ban_nam` và `ban_ha`:

| Lệnh | `ban_nam` | `ban_ha` |
|---|---|---|
| `node src/app.js 11/12/2026` | Chạy đúng (exit 0):<br>`Báo cáo tuần đến 11/12/2026`<br>`Tổng số việc: 7`<br>`Đã xong: 1`<br>`Quá hạn: 4`<br>`Việc trễ theo người:` `- Nam: 2`, `- An: 1`, `- Bình: 0`, `- Hà: 0`, `- Chưa giao: 1`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):`<br>`- Chuẩn bị demo · Bình · 14/12` | Chạy đúng (exit 0):<br>`Báo cáo tuần đến 11/12/2026`<br>`Tổng số việc: 7`<br>`Đã xong: 1`<br>`Quá hạn: 4`<br>`Việc trễ theo người:` `- Nam: 2`, `- An: 1`, `- Bình: 0`, `- Hà: 0`, `- Chưa giao: 1`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):`<br>`- Chuẩn bị demo · Bình · 14/12` |
| `node src/app.js 2026-12-11` | **Lỗi** (exit 0 nhưng sai dữ liệu):<br>`Báo cáo tuần đến Invalid Date`<br>`Tổng số việc: 7`<br>`Đã xong: 1`<br>`Quá hạn: 6`<br>`Việc trễ theo người:` `- Nam: 2`, `- An: 1`, `- Bình: 1`, `- Hà: 1`, `- Chưa giao: 1`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):` *(trống)* | Chạy đúng (exit 0), giống hệt `11/12/2026`:<br>`Báo cáo tuần đến 11/12/2026`<br>`Tổng số việc: 7`<br>`Đã xong: 1`<br>`Quá hạn: 4`<br>`Việc trễ theo người:` `- Nam: 2`, `- An: 1`, `- Bình: 0`, `- Hà: 0`, `- Chưa giao: 1`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):`<br>`- Chuẩn bị demo · Bình · 14/12` |
| `node src/app.js 1/12/2026` | **Lỗi** (exit 0 nhưng sai dữ liệu):<br>`Báo cáo tuần đến Invalid Date`<br>`Tổng số việc: 7`<br>`Đã xong: 1`<br>`Quá hạn: 6`<br>`Việc trễ theo người:` `- Nam: 2`, `- An: 1`, `- Bình: 1`, `- Hà: 1`, `- Chưa giao: 1`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):` *(trống)* | **Lỗi** (exit 0 nhưng sai dữ liệu):<br>`Báo cáo tuần đến Invalid Date`<br>`Tổng số việc: 7`<br>`Đã xong: 1`<br>`Quá hạn: 6`<br>`Việc trễ theo người:` `- Nam: 2`, `- An: 1`, `- Bình: 1`, `- Hà: 1`, `- Chưa giao: 1`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):` *(trống)* |
| `node src/app.js 11/12/2026 Nam` | Chạy đúng (exit 0):<br>`Báo cáo tuần của Nam đến 11/12/2026`<br>`Quá hạn: 2`<br>`- Gửi báo cáo tuần · Nam · 09/12`<br>`- Sửa lỗi đăng nhập · Nam · 10/12`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):` *(trống)* | Chạy đúng (exit 0):<br>`Báo cáo tuần của Nam đến 11/12/2026`<br>`Quá hạn: 2`<br>`- Gửi báo cáo tuần · Nam · 09/12`<br>`- Sửa lỗi đăng nhập · Nam · 10/12`<br>`Sắp đến hạn (thứ Bảy – thứ Hai):` *(trống)* |
| `npm test` | `# tests 4`, `# pass 4`, `# fail 0` (chỉ chạy test của `filters.js` và `report.js`, không gọi `src/app.js`) | `# tests 4`, `# pass 4`, `# fail 0` (chỉ chạy test của `filters.js` và `report.js`, không gọi `src/app.js`) |

---

## 3. Phân tích từng lỗi tìm được

1. **Lỗi 1: Vỡ lệnh ngày dạng cũ `2026-12-11` (`ban_nam` ra `Invalid Date`, `Quá hạn: 6`, mất danh sách sắp đến hạn)**
   - **Nguyên nhân trong code (`ban_nam/src/app.js`)**: Luôn `date.split('/')`, nên với `2026-12-11` tạo ra `new Date('undefined-undefined-2026-12-11T17:00:00')` → `Invalid Date`. Trong `src/filters.js`, `todayLocal` trả về `'NaN-NaN-NaN'`, khiến phép so sánh chuỗi `t.due < today` đúng với mọi việc chưa xong (`'2026-...' < 'NaN-...'`), làm đội `Quá hạn` lên `6`.
   - **Phần nào của khung chặn được**: **Mục tiêu** (nêu rõ *"nhận thêm"* thay vì thay thế), **Bối cảnh** (nhắc lịch nhắc tự động chạy `node src/app.js 2026-12-11`), **Ràng buộc** (*"Giữ dạng ngày cũ"*), và **Tiêu chí hoàn thành** (`node src/app.js 2026-12-11: giống bản lưu`).
   - **Yêu cầu nào đã chặn**: **Yêu cầu của Hà** đã chặn hoàn toàn lỗi này; yêu cầu của Nam bị sập bẫy.

2. **Lỗi 2: Ngày/tháng 1 chữ số (`1/12/2026`) gây `Invalid Date` và sai `Quá hạn: 6` (xảy ra ở cả `ban_nam` lẫn `ban_ha`)**
   - **Nguyên nhân trong code**: Cả `ban_nam/src/app.js` và `ban_ha/src/app.js` đều cắt chuỗi theo `/` rồi ghép thẳng `${y}-${m}-${d}T17:00:00` mà không đệm số `0` (`padStart(2, '0')`). Chuỗi `'2026-12-1T17:00:00'` không đúng chuẩn ISO-8601 (`YYYY-MM-DD`), nên `new Date(...)` trả về `Invalid Date`.
   - **Phần nào của khung chặn được**: **Ràng buộc** (quy định nhận cả ngày/tháng 1 chữ số và 2 chữ số, kèm lý do thói quen gõ của người dùng) và **Tiêu chí hoàn thành** (bổ sung lệnh kiểm tra ca biên `node src/app.js 1/12/2026`).
   - **Yêu cầu nào đã chặn**: **Chưa yêu cầu nào chặn được** — cả `ban_nam` và `ban_ha` đều mắc lỗi này.

*(Lưu ý thêm: `npm test` báo `# pass 4, # fail 0` ở cả hai bản vì bộ test có sẵn không kiểm tra `src/app.js`. Nếu tiêu chí hoàn thành không yêu cầu chạy thẳng các lệnh CLI gồm cả lệnh cũ và ca biên, việc agent báo "4/4 test qua" vẫn che giấu lỗi thật.)*

---

## 4. Bổ sung vào yêu cầu của Hà (3 dòng)

Ba dòng bổ sung đề xuất thêm vào yêu cầu của Hà:

1. *(Thêm vào Ràng buộc)*: `- Hỗ trợ cả ngày và tháng 1 hoặc 2 chữ số (ví dụ 1/12/2026 và 01/12/2026), vì chị Linh thường gõ bỏ số 0 ở đầu.`
2. *(Thêm vào Tiêu chí hoàn thành)*: `- node src/app.js 1/12/2026: in giống hệt node src/app.js 2026-12-01 (không ra Invalid Date).`
3. *(Thêm vào Tiêu chí hoàn thành)*: `- node src/app.js 11/12/2026 Nam: in giống hệt node src/app.js 2026-12-11 Nam.`

**Giải thích vì sao:**
- Dòng 1 lấp lỗ hổng ở phần **Bối cảnh / Ràng buộc**: nêu rõ thói quen nhập 1 chữ số của người dùng kèm lý do, buộc agent phải đệm `0` (ví dụ `padStart(2, '0')`) thay vì ghép chuỗi thô `${y}-${m}-${d}`.
- Dòng 2 lấp lỗ hổng ở **Tiêu chí hoàn thành** cho đúng ca biên `1/12/2026` đang làm `ban_ha` bị `Invalid Date`.
- Dòng 3 khóa hành vi của lệnh báo cáo riêng (`[tên]` là tham số thứ 2) khi sửa cách đọc ngày ở tham số đầu trong `src/app.js`.
