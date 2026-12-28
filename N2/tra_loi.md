# Trả lời bài N2 – Nhà thi đấu cầu lông Lông Vũ

## 1. Chiều cao phần đầu trang

| Chiều rộng màn hình | Chiều cao `.site-header` |
|---:|---:|
| 390 px | **168 px** |
| 768 px | **113,6 px** |
| 1024 px | **72 px** |
| 1280 px | **72 px** |

Giải thích:
- Ở 390 px, header vẫn dùng bố cục cột của quy tắc gốc nên tên, form tìm sân và thanh điều hướng xếp thành ba hàng.
- Ở 768 px, header chuyển sang Flexbox theo hàng nhưng ba khối chưa đủ chỗ trên cùng một hàng, vì vậy chúng tự xuống dòng.
- Ở 1024 px và 1280 px, ba khối nằm gọn trên một hàng nên header chỉ còn chiều cao của hàng cao nhất cộng padding trên/dưới.

## 2. Bề rộng nhỏ nhất để ba khối nằm trên một hàng

Khi kiểm tra bằng DevTools, chọn chế độ thiết bị và kéo rộng viewport từ 768 px lên. Ghi nhận ngưỡng tại đó tên câu lạc bộ, form tìm sân và thanh điều hướng cùng nằm trên một hàng.

**Lưu ý:** Ngưỡng này không mặc định là 768 px. `@media (min-width: 768px)` chỉ bật cách bố trí Flexbox theo hàng và cho phép xuống dòng; nó không đảm bảo ba khối luôn vừa ở đúng 768 px. Bề rộng cần thiết phụ thuộc vào độ rộng nội tại của chữ, form nhập liệu, nút và các liên kết điều hướng. Vì vậy, số đo cuối cùng cần được xác nhận trực tiếp trong DevTools trên trình duyệt dùng để chấm.

## 3. Những chỗ đã thêm vào `css/style.css`

Không sửa bất kỳ quy tắc gốc nào. Chỉ thêm hai khối media query ở cuối tệp.

### Khối 1 – từ 768 px

```css
@media (min-width: 768px) {
  .site-header {
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
  }

  .site-nav ul {
    justify-content: flex-start;
    gap: 1rem;
  }
}
```

- `.site-header`: `flex-direction: row` xếp các khối theo hàng.
- `flex-wrap: wrap` cho phép tự xuống dòng khi không đủ chỗ.
- `justify-content: space-between` đẩy khối đầu và khối cuối ra hai mép.
- `align-items: center` căn giữa các khối theo trục dọc.
- `.site-nav ul`: `justify-content: flex-start` dồn liên kết về đầu dòng; `gap: 1rem` tạo khoảng cách.

### Khối 2 – từ 1024 px

```css
@media (min-width: 1024px) {
  .site-nav ul {
    gap: 2rem;
  }

  h1 {
    font-size: 2.25rem;
  }
}
```

- Tăng khoảng cách giữa các liên kết từ `1rem` lên `2rem`.
- Tăng cỡ chữ tiêu đề `h1` lên `2.25rem`.

## 4. Phần cần tự đo khi hoàn thiện

Mục (2) yêu cầu một số đo thực tế theo trình duyệt. Mình không tự điền một con số phỏng đoán vào đây: hãy kéo viewport trong DevTools đến ngưỡng ba khối vừa cùng một hàng, rồi ghi số pixel hiển thị vào mục 2.
