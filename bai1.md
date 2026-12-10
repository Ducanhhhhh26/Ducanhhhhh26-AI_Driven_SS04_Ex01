# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: ...
Lớp: ...

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán count đếm tất cả hay chỉ việc chưa xong. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp chính, nơi lưu dữ liệu và các lệnh đang có. |
| Ràng buộc | Chưa đạt | Agent phải đoán phạm vi sửa, quyền ghi dữ liệu và việc có được cài thư viện không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán câu lệnh, định dạng kết quả và tình huống biên. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh count để đếm số việc chưa xong.
Bối cảnh: App CLI Node 22, tệp todo.js, lệnh add/list/done; dữ liệu todos.json cùng thư mục, gồm nextId và tasks (id, title, done).
Ràng buộc: Chỉ sửa todo.js; dùng mô-đun có sẵn của Node, không cài npm, không đổi đường dẫn hoặc cấu trúc lưu todos.json; giữ nguyên hành vi add/list/done. Count chỉ đọc, không tạo hoặc ghi đè todos.json.
Tiêu chí hoàn thành:
- Khi chưa có việc nào, `node todo.js count` in `Còn 0 việc chưa xong.` (mã 0).
- Sau khi chạy `node todo.js add A`, `node todo.js add B`, `node todo.js done 1`, `node todo.js count` in `Còn 1 việc chưa xong.`.
- Sau khi chạy `node todo.js done 2`, `node todo.js count` in `Còn 0 việc chưa xong.`.
- So sánh nội dung todos.json trước và sau `node todo.js count`: giống hệt nhau; `node todo.js list` vẫn in `#1 [x] A` và `#2 [x] B`.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
