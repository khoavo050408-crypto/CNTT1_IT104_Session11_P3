# P3. Đoán rồi đo: năm lưới thẻ của trạm cứu hộ mèo

## 1 & 2. Bảng dự đoán và kết quả đo (số thẻ mỗi dòng)

| Lưới | Dự đoán ở 390 / 600 / 700 / 768 / 1024 / 1280 px | Đo được | Đúng/Sai | Ghi chú / Giải thích nhanh |
| --- | --- | --- | --- | --- |
| A | 1 / 1 / 1 / 2 / 4 / 4 | 1 / 1 / 1 / 2 / 4 / 4 | Đúng | Mobile-first chuẩn, đúng thứ tự khối `min-width`. |
| B | 1 / 1 / 1 / 2 / 4 / 4 | 1 / 1 / 1 / 2 / 4 / 4 | Đúng | Desktop-first, hiển thị giống hệt lưới A nhưng ngược quy ước môn. |
| C | 1 / 1 / 1 / 2 / 4 / 4 | 1 / 2 / 3 (hoặc 2) / 2 / 4 / 4 | Sai (ở 600, 700 px) | Trộn `max-width: 599px` và `min-width: 768px`, bỏ trống khoảng 600–767 px nên `flex-basis` về `auto` (co theo nội dung). |
| D | 1 / 1 / 1 / 2 / 4 / 4 | 1 / 1 / 1 / 2 / 2 / 2 | Sai (từ 1024 px) | Đặt khối `min-width: 768px` **sau** `min-width: 1024px`, cùng độ ưu tiên nên `48%` luôn ghi đè `23%`. |
| E | 1 / 1 / 1 / 2 / 4 / 4 | 1 / 1 / 2 / 2 / 3 / 4 | Sai (ở 700, 1024 px) | Dùng `flex-basis: 300px` cố định với `gap: 1rem` (16 px) trong vùng `main` có lề trong `2rem` (32 px): ở 700 px còn 668 px (vừa 2 thẻ = 616 px); ở 1024 px còn 992 px (chỉ vừa 3 thẻ = 932 px, thiếu chỗ cho thẻ thứ 4 = 1248 px). |

*(Lưu ý khi tự kiểm tra bằng DevTools ở chế độ Responsive: có thể đọc thuộc tính `y` của từng `.cat-card` để xác nhận các thẻ cùng dòng có cùng giá trị `y`.)*

---

## 3. Đếm số quy tắc đặt `flex-basis` khớp thẻ đầu của lưới A và lưới B

Trong ngăn **Styles** của DevTools (tính cả các quy tắc đang bị gạch ngang do bị ghi đè):

| Bề rộng | Lưới A (mobile-first) | Lưới B (desktop-first) |
| --- | --- | --- |
| **390 px** | **1 quy tắc** (gốc `100%`) | **3 quy tắc** (gốc `23%` bị gạch, `max-width: 1023px` `48%` bị gạch, `max-width: 767px` `100%` đang áp dụng) |
| **1280 px** | **3 quy tắc** (gốc `100%` bị gạch, `min-width: 768px` `48%` bị gạch, `min-width: 1024px` `23%` đang áp dụng) | **1 quy tắc** (gốc `23%`) |

---

## 4. Nguyên nhân lỗi và cách sửa ít dòng nhất (theo hướng mobile-first)

### Lưới C (sai ở 600 và 700 px)

* **Nguyên nhân:** Trộn hai hướng truy vấn phương tiện (`max-width: 599px` và `min-width: 768px`). Trong khoảng `600px`–`767px`, không có quy tắc nào gán `flex-basis`, nên trình duyệt dùng giá trị mặc định `auto` (bề rộng thẻ phụ thuộc vào độ dài chữ bên trong, xếp 2 hoặc 3 thẻ lộn xộn).
* **Cách sửa ít dòng nhất (mobile-first):** Bỏ điều kiện `@media screen and (max-width: 599px)` và dấu `}` đóng của nó, để `.grid-c .cat-card { flex-basis: 100%; }` làm quy tắc gốc cho mọi màn hình nhỏ hơn `768px`.

```css
/* Lưới C sau khi sửa */
.grid-c .cat-card {
  flex-basis: 100%;
}
```

### Lưới D (sai từ 1024 px trở lên)

* **Nguyên nhân:** Sai thứ tự khối `min-width`. Khi bề rộng màn hình từ `1024px` trở lên, cả hai khối `@media screen and (min-width: 1024px)` và `@media screen and (min-width: 768px)` đều khớp và có cùng độ ưu tiên. Do khối `768px` nằm **sau**, giá trị `flex-basis: 48%` ghi đè `flex-basis: 23%`.
* **Cách sửa ít dòng nhất (mobile-first):** Đảo vị trí hai khối `@media` để khối nhỏ (`768px`) đứng trước, khối lớn (`1024px`) đứng sau.

```css
/* Lưới D sau khi sửa */
.grid-d .cat-card {
  flex-basis: 100%;
}

@media screen and (min-width: 768px) {
  .grid-d .cat-card {
    flex-basis: 48%;
  }
}

@media screen and (min-width: 1024px) {
  .grid-d .cat-card {
    flex-basis: 23%;
  }
}
```

### Lưới E (sai ở 1024 px)

* **Nguyên nhân:** Dùng bề rộng cố định `flex-basis: 300px` kết hợp `gap: 1rem` (`16px`). Ở `1024px`, sau khi trừ `padding` hai bên của `main` (`1rem * 2 = 32px`), vùng chứa `.grid-e` chỉ còn `992px`. Ba thẻ chiếm `3 * 300 + 2 * 16 = 932px`, còn bốn thẻ cần `4 * 300 + 3 * 16 = 1248px` nên thẻ thứ tư bị rớt xuống dòng.
* **Cách sửa ít dòng nhất (mobile-first):** Thay `flex-basis: 300px` bằng `flex-basis: 100%` ở quy tắc gốc và thêm hai khối `min-width` (`768px` -> `48%`, `1024px` -> `23%`) theo đúng điểm ngắt của môn.

```css
/* Lưới E sau khi sửa */
.grid-e {
  justify-content: flex-start;
  gap: 1rem;
}

.grid-e .cat-card {
  flex-basis: 100%;
  margin-bottom: 0;
}

@media screen and (min-width: 768px) {
  .grid-e .cat-card {
    flex-basis: 48%;
  }
}

@media screen and (min-width: 1024px) {
  .grid-e .cat-card {
    flex-basis: 23%;
  }
}
```