## Hướng dẫn người dịch.

### Cài đặt phần mềm cần thiết:

```shell
npm install --production
apt-get install asciidoc inkscape
```

Đối với người dùng Mac OSX, `asciidoc` có thể được cài bằng port hoặc brew. Còn Inkscape, bạn có thể download và cài từ website chính thức của [Inkscape](https://inkscape.org/download/)

### Biên Dịch và Xem Thử Bằng HTML

```shell
make html
http-server
```

`http-server` là lệnh command line để tạo một thư mục web ảo để xem với localhost trên trình duyệt. Lệnh này có thể được cài với `$ sudo npm install --global http-server`

### Quy Ước Văn Bản Dịch

1. Sử dụng tiếng Việt [Unicode dựng sẵn](http://www.pcworld.com.vn/articles/game/chuyen-muc/2004/01/1185069/ma-dung-san-va-ma-to-hop-ban-them-ve-unicode-va-tcvn/) (mặc định với hầu hết các bộ gõ)
2. Ngắt dòng bằng tay và canh chiều rộng __70__ cho cột văn bản. Lý do là đoạn văn nằm trên nhiều dòng sẽ dễ so sánh những chỉnh sửa thông qua trình quản lý phiên bản và trên Github.
3. Những thuật ngữ chưa có từ tiếng Việt tương đương có thể được giữ nguyên từ tiếng Anh. Chúng ta sẽ thêm phần phục lục để giải thích hoặc tạo 1 wiki để trao đổi và lần lượt dịch các thuật ngữ khó.

### Nhập Môn ASCIIDOC

Mã nguồn của quyển sách này được viết bằng ASCIIDoc, một chuẩn văn bản có quy ước định dạng bằng text thuần. Để tiện cho người dịch dễ tiếp cận, sau đây là ghi chú về một số cú pháp định dạng hay dùng trong sách:

[TBC]
