# monagamestudio.github.io

Trang web của Mona Game Studio (GitHub Pages): hỗ trợ, chính sách quyền riêng tư, điều khoản và xoá tài khoản cho từng game.
Đẩy lên nhánh `main` là trang tự cập nhật sau vài phút tại https://monagamestudio.github.io/

```
index.html            trang studio: danh sách game + email liên hệ
style.css             định dạng chung cho mọi trang
home.css              định dạng riêng của trang chủ (ảnh nền, logo, thẻ game)
game.css              trang giới thiệu từng game (tranh nền + bảng nội dung)
legal.css             nền mờ cho trang chính sách, điều khoản, xoá tài khoản
assets/               logo, ảnh nền, biểu tượng game
tim-do-vat/
  index.html          trang của game
  privacy.html        chính sách quyền riêng tư (Việt + Anh)
  terms.html          điều khoản sử dụng
  delete-account.html cách xoá tài khoản (link cho Google Play → Data safety)
ve-nha/               như trên; chính sách và trang xoá tài khoản có thêm tiếng Hàn
```

## Thêm game mới

1. Chép thư mục `tim-do-vat/` thành thư mục mới (tên không dấu, vd. `game-moi/`).
2. Sửa tên game và phần dữ liệu thu thập trong `privacy.html` cho đúng game đó.
3. Thêm một thẻ vào danh sách game trong `index.html` ở gốc, kèm biểu tượng 216×216 trong `assets/`.

## Khi nào phải sửa chính sách

- Đổi email hỗ trợ: thay `monagamestudiosupport@gmail.com` trong mọi file HTML.
- Game thêm quảng cáo, thống kê, đăng nhập Google/Apple hoặc mua hàng thật: cập nhật mục 1 và 3 của `privacy.html` **trước khi** phát hành bản đó, đổi ngày "Cập nhật lần cuối", khai báo lại Data safety / App Privacy trên store.
- Nội dung soạn theo thực tế game; nên nhờ người có chuyên môn pháp lý xem lại trước khi phát hành chính thức.
