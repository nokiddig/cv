
Được, bạn đưa file HTML lên GitHub, bật GitHub Pages (miễn phí), rồi trỏ domain ola.cv về đó. Dưới đây tôi dùng `tenban.cv` và `USERNAME` làm ví dụ, bạn thay bằng domain và tên GitHub của mình.

## Bước 1: Đưa HTML lên GitHub

1. Vào github.com, chọn  **New repository** , đặt tên (ví dụ `website`), chọn **Public** rồi tạo.
2. Chọn  **Add file → Upload files** , kéo file HTML cùng CSS và ảnh (nếu có) vào, rồi bấm  **Commit changes** .
3. Trang chính phải tên là **`index.html`** và nằm ở thư mục gốc của repo.

## Bước 2: Bật GitHub Pages

1. Trong repo, vào  **Settings → Pages** .
2. Ở  **Source** , chọn  **Deploy from a branch** , chọn `main` và `/ (root)`, rồi bấm  **Save** .
3. Đợi vài phút, mở `https://USERNAME.github.io/website/`. Thấy trang rồi mới làm tiếp.

## Bước 3: Khai báo domain trên GitHub

Vẫn ở  **Settings → Pages** , nhập `tenban.cv` vào **Custom domain** rồi bấm  **Save** . Hãy làm bước này **trước** khi sửa DNS, vì GitHub cảnh báo làm ngược lại có thể để người khác chiếm subdomain của bạn. Nếu GitHub báo lỗi DNS lúc này thì là bình thường.

## Bước 4: Sửa DNS trên ola.cv

Đăng nhập ola.cv, mở domain của bạn và tìm mục quản lý DNS (có thể tên là  **Edit DNS Records** ). Tôi không mở được bài hướng dẫn của họ, nên tên menu có thể khác.

Thêm các bản ghi sau, TTL để mặc định:

| Type  | Name    | Value                  |
| ----- | ------- | ---------------------- |
| A     | `@`   | `185.199.108.153`    |
| A     | `@`   | `185.199.109.153`    |
| A     | `@`   | `185.199.110.153`    |
| A     | `@`   | `185.199.111.153`    |
| CNAME | `www` | `USERNAME.github.io` |

* Xóa các bản ghi A, AAAA hoặc CNAME cũ của `@` và `www`. Giữ lại MX và TXT nếu bạn dùng email theo domain.
* CNAME chỉ ghi `USERNAME.github.io`, không kèm tên repo.
* Không tạo bản ghi wildcard `*`.
* Nếu domain đang dùng nameserver của nơi khác (như Cloudflare), hãy thêm các bản ghi này ở đó.

## Bước 5: Kiểm tra và bật HTTPS

1. Chạy lệnh sau trên máy bạn:

   ```
   dig tenban.cv A +short
   digwww.tenban.cv CNAME +short
   ```

   Lệnh đầu phải ra 4 IP ở trên, lệnh sau ra `USERNAME.github.io.`
2. Quay lại **Settings → Pages** và tick  **Enforce HTTPS** . DNS và tùy chọn này đều có thể mất tới 24 giờ mới sẵn sàng.

Xong bước này, ai vào `https://tenban.cv` cũng sẽ thấy web của bạn. Muốn cập nhật, bạn chỉ cần sửa file trên GitHub.

**Lưu ý:** GitHub Pages chỉ chạy web tĩnh (HTML, CSS, JavaScript), không chạy PHP, Node.js hay database. Repo Public thì ai cũng xem được mã nguồn, nên đừng để mật khẩu hay API key trong đó.

Nguồn: [GitHub Docs về custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), [tài liệu DNS của ola.cv](https://docs.ola.cv/dns-records)

Thư mục `0.cv` của bạn đang trống. Nếu chưa có file HTML, bạn cho tôi biết muốn làm trang gì (CV, portfolio...), tôi sẽ tạo `index.html`. Nếu gửi tôi tên domain và username GitHub, tôi sẽ điền sẵn các bản ghi và kiểm tra DNS giúp bạn.
