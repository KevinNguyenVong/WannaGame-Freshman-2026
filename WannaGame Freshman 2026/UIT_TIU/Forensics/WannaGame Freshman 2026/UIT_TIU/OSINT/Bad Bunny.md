# WannaGame Freshman 2026 - Bad Bunny

### Category: OSINT

### Description:
>Author: winky
>
>Hãy tìm vị trí của người chụp đang đứng chụp tấm ảnh này. Nộp tọa độ theo định dạng W1{kinh độ, vĩ độ} (ví dụ W1{100.10,99.99}), làm tròn đến hai chữ số thập phân.

## Solution

Sau khi tải file `bad_bunny.jpg` về, em quan sát thấy phía sau bức tượng thỏ, bên trong lớp kính cửa hàng có mô hình đầu thỏ và các kệ trưng bày giày. Kết hợp với phần chữ `"Jo"` in trên mặt kính, em suy đoán đây là một cửa hàng **Jordan Store** tại Trung Quốc.

Ngoài ra, bức tượng chính là nhân vật **Bugs Bunny** trong bộ phim *Space Jam* (có sự góp mặt của huyền thoại bóng rổ Michael Jordan).

Từ các manh mối này, em kết hợp các từ khóa `"Jordan Store"`, `"China"`, `"Space Jam"`, `"Bugs Bunny"` để tìm kiếm trên Google và phát hiện một bài đăng trên Instagram trùng khớp:

>https://www.instagram.com/p/Df4k_gDG9Py/?img_index=2

Đối chiếu các chi tiết xung quanh với ảnh đề bài, em xác nhận đây chính xác là địa điểm cần tìm.

Dựa vào thông tin vị trí gắn trên bài đăng là `Jordan 139 NANDONG`, em tìm kiếm trên Google Maps và thấy địa danh tương ứng là `139 Nanjing Rd` (Thượng Hải). Kiểm tra đối chiếu hai địa điểm này trên bản đồ xác nhận chúng là cùng một cửa hàng.

### Final action

Em sử dụng chế độ Street View (hình nộm vàng) trên Google Maps để xác định chính xác vị trí người chụp đứng trước cửa hàng và thu được tọa độ lần lượt là `121.4865903, 31.2380378`. Làm tròn đến hai chữ số thập phân theo yêu cầu đề bài, em thu được flag.

### Flag
W1{121.49,31.24}