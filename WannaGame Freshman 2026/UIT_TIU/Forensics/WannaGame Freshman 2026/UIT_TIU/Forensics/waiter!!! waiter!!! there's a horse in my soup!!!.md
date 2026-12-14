# WannaGame Freshman 2026 - waiter!!! waiter!!! there's a horse in my soup!!!

### Category: Forensics

### Description:
>Author: devobass
>
>my horse opened a server to the public and ahrial hacked it!!!!!! why would you do that!!!!!!!

## Solution

Sau khi tải về file `HorseHeist.7z`, em tiến hành giải nén thành thư mục `HorseHeist`. Bên trong thư mục này có một thư mục `HorseHeist` khác chứa file `Evidence.7z` và file `capture.pcapng`.

Mở file `capture.pcapng` bằng Wireshark và lọc theo `tcp.stream eq 0` để kiểm tra luồng dữ liệu đầu tiên, em thấy đoạn script xử lý key và giải mã lệnh:

![tcp.stream eq 0](./images/1.png)

Trong script có dòng tạo khóa từ giá trị băm MD5 của chuỗi `"helloguysitsmehorsehorse"`:

>KEY="$(printf "helloguysitsmehorsehorse" | md5sum | awk '{print $1}')"

Em chạy lệnh này để lấy khóa `KEY`:

>printf "helloguysitsmehorsehorse" | md5sum | awk '{print $1}'

Kết quả thu được là:

>d17e6bddd0754693f07ac93e40650719

![findkey](./images/2.png)

Tiếp theo, dựa vào câu lệnh giải mã trong luồng:

>COMMAND=$(echo "$msg" | base64 -d | openssl aes-128-ecb -d -K "$KEY" 2>/dev/null)

Em thấy dữ liệu `msg` được mã hóa Base64 của bản mã `aes-128-ecb` với khóa `KEY` vừa tìm được. Lọc các luồng `tcp.stream` từ `4` đến `12`, em thu được các chuỗi Base64 và lần lượt giải mã bằng lệnh:

>echo "$msg" | base64 -d | openssl aes-128-ecb -d -K "d17e6bddd0754693f07ac93e40650719" 2>/dev/null

![base64decode](./images/3.png)

![base64decode](./images/4.png)

![base64decode](./images/5.png)

![base64decode](./images/6.png)

![base64decode](./images/7.png)

![base64decode](./images/8.png)

![base64decode](./images/9.png)

![base64decode](./images/10.png)

![base64decode](./images/11.png)

Qua các nội dung giải mã được, em chú ý đến câu lệnh mã hóa file flag:

>KKEY=$(printf "%s|%s|%s" "$USER" "$(hostname)" "toiyeuphunu" | md5sum | awk '{print $1}') && openssl aes-128-ecb -K "$KEY" -in flag.txt -out flag.txt.enc

Như vậy khóa mã hóa `flag.txt.enc` được tạo bằng MD5 của chuỗi `"$USER|$(hostname)|toiyeuphunu"`. Từ dữ liệu thu thập được, em xác định được `hostname` là:

>very_strong_computer_for_horses

![findhostname](./images/13.png)

Để tìm `$USER`, em giải mã chuỗi tương ứng bằng lệnh:

>echo "jzPl/ElWirssIfv/HaSpdA==" | base64 -d | openssl aes-128-ecb -d -K "d17e6bddd0754693f07ac93e40650719" 2>/dev/null

Kết quả trả về là:

>root

![finduser](./images/12.png)

Có đủ các thành phần (`root`, `very_strong_computer_for_horses`, `toiyeuphunu`), em tính khóa giải mã `flag.txt.enc`:

>printf "%s|%s|%s" "root" "very_strong_computer_for_horses" "toiyeuphunu" | md5sum | awk '{print $1}'

Kết quả thu được là:

>681237610f8b6c144388ec4cf11b3431

![findkey](./images/14.png)

### Final command

Sử dụng khóa `681237610f8b6c144388ec4cf11b3431` (AES-128-ECB) trên [CyberChef](https://gchq.github.io/CyberChef/) để giải mã file `flag.txt.enc` và lấy flag.

![findflag](./images/15.png)

### Flag
W1{h0ns3_hon53_4tt4ck_0r_g1_d0_t0i_k0_bi3t_1259idkanything}