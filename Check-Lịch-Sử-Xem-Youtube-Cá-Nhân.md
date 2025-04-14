

# Hướng Dẫn Nhập Lịch Sử Xem YouTube

Bạn có thể nhập lịch sử xem YouTube của mình liên kết với tài khoản Google vào tiện ích [**_YouTube View Tracker_**](https://github.com/GiangHung59/Extenion/blob/962d316352b1ff6f86726e5b7cfde8329c5279af/youtube-history-extension%20kh%C3%A1%20%E1%BB%95n.zip) của tôi. Điều này sẽ giúp bạn theo dõi số lượt xem video cá nhân và xem khi nào bạn lần đầu tiên xem mỗi video. Hướng dẫn dưới đây sẽ hướng dẫn bạn từng bước để tải lịch sử xem và nhập vào tiện ích của mình.

**Lưu ý**: Việc nhập lịch sử chỉ nhập vào số lần video đã được mở (opened count), không bao gồm thời gian xem (watched time). Quá trình nhập sẽ chỉ lấy dữ liệu cho các ngày mà không có dữ liệu được ghi lại bởi tiện ích.

Nếu bạn muốn nhập toàn bộ lịch sử YouTube, bao gồm các ngày mà tiện ích mở rộng đã ghi nhận dữ liệu, bạn có thể **đặt lại cài đặt** trong trang cài đặt tiện ích.

## Quy Trình

**1. Mở Google Takeout**
   - Truy cập vào [Google Takeout](https://takeout.google.com).
2. **Bỏ chọn tất cả các tuỳ chọn**
   - Nhấn **Deselect all** để bỏ chọn tất cả các dữ liệu.
![Xem ảnh](https://github.com/GiangHung59/Extenion/blob/092b207d18be99a0ef29bdaccacf3ed79c0ca953/HD1.png)
3. **Chọn Dữ Liệu YouTube**
   - Cuộn xuống và tìm mục **YouTube**. Đánh dấu vào ô kiểm **YouTube and YouTube Music**.
![Tiếp](https://github.com/GiangHung59/Extenion/blob/092b207d18be99a0ef29bdaccacf3ed79c0ca953/HD2.png)
4. **Chọn Dữ Liệu Lịch Sử**
   - Nhấn vào **Multiple formats**, cuộn xuống và chọn **History**. Sau đó, chuyển sang định dạng **JSON**.
   - Nếu bạn muốn nhập toàn bộ dữ liệu, bạn có thể chọn **All YouTube data included** và chỉ chọn mục **History**.
![Tiếp](https://github.com/GiangHung59/Extenion/blob/092b207d18be99a0ef29bdaccacf3ed79c0ca953/3.png)
![](https://github.com/GiangHung59/Extenion/blob/092b207d18be99a0ef29bdaccacf3ed79c0ca953/4.png)
![](https://github.com/GiangHung59/Extenion/blob/092b207d18be99a0ef29bdaccacf3ed79c0ca953/6.png)
5. **Chọn Lịch Sử YouTube**
   - Đảm bảo rằng bạn đã chọn **history** để xuất dữ liệu lịch sử xem video của bạn.
![](https://github.com/GiangHung59/Extenion/blob/092b207d18be99a0ef29bdaccacf3ed79c0ca953/7.png)
6. **Tiến hành Tạo Tệp Xuất**
   - Nhấn vào nút **Next Step**.
   - Tiếp theo, nhấn **Create archive** để bắt đầu quá trình tạo tệp xuất dữ liệu.

7. **Chờ Xuất Dữ Liệu**
   - Quá trình tạo tệp có thể mất một chút thời gian. Khi tệp đã sẵn sàng, bạn sẽ nhận được một email hoặc thông báo trong trang Takeout với liên kết tải về.

8. **Tải Tệp JSON**
   - Mở email hoặc trang Google Takeout và tải tệp xuất về. Tệp sẽ có tên là **watch-history.json**.
   - Giải nén tệp và tìm tệp **watch-history.json** trong thư mục `Takeout/YouTube/history`.

9. **Nhập Dữ Liệu vào Tiện Ích**
   - Mở tiện ích của bạn 
   - Nhấn vào nút 
![image](https://github.com/user-attachments/assets/7632bcfd-e486-493a-a032-73bef8adbcd9)

   - Chọn tệp **watch-history.json** mà bạn vừa tải về từ Google Takeout.

10. **Hoàn Thành**
    - Sau khi tệp đã được nhập, tiện ích của bạn sẽ sử dụng dữ liệu từ **watch-history.json** để phân tích và hiển thị lịch sử xem video của bạn.

## Lưu Ý Quan Trọng

- **Bảo mật**: Tệp JSON này chứa thông tin nhạy cảm về lịch sử xem của bạn. Đảm bảo rằng bạn không chia sẻ tệp này với người khác để bảo vệ quyền riêng tư của bạn.
- **Dữ Liệu**: Quá trình nhập dữ liệu này sẽ chỉ bao gồm các video mà tiện ích đã ghi nhận. Nếu bạn muốn nhập dữ liệu của tất cả các video đã xem, bạn cần phải đặt lại cài đặt trong tiện ích.

## Tham Khảo

- [Google Takeout](https://takeout.google.com)
- [YouTube Help Center](https://support.google.com/youtube)
