# WannaGame Freshman 2026 - Suspicious transfer

### Category: Forensics

### Description:
>Author: NG_Bao
>
>We caught something on the network but we can't open it, please help us...

## Solution

Sau khi tải file `suspicious_transper.rar` của đề bài về, em giải nén thành thư mục `suspicious_transfer`.

Truy cập vào thư mục `suspicious_transfer`, em thấy file `Challenge.pcapng` nên mở bằng Wireshark.

![file](./images/16.png)

Sau khi mở bằng Wireshark, em thấy danh sách các gói tin như hình dưới:

![file_open](./images/17.png)

Dựa vào mô tả đề bài, có một thứ gì đó được truyền qua mạng nhưng không thể mở được. Vì vậy, em vào **File** -> **Export Objects** -> **HTTP**.

![object](./images/18.png)

Ở đây em thấy file `Secret.png` nên tải về máy. Sau đó em thử mở lên nhưng ảnh bị hỏng, không xem được.

![corrupted_image](./images/19.png)

Em nghi ngờ file đã bị chỉnh sửa byte nên dùng công cụ **HxD** để kiểm tra hex.

![hxd_image](./images/21.png)

Không ngoài dự đoán, chunk `IHDR` bị sửa thành `ihdr`. Em sửa lại thành `IHDR` cho đúng chuẩn định dạng ảnh PNG.

![true_image](./images/20.png)

### Final action

Mở file `Secret.png` sau khi sửa và đọc dòng chữ trên ảnh để lấy flag.

![read_flag](./images/22.png)

### Flag
W1{C0ngr4tulat10n!!_Y0U_FouNd_our_FL4g}