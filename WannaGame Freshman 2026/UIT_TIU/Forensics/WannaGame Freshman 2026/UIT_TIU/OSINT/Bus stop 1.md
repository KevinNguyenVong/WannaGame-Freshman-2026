# WannaGame Freshman 2026 - Bus stop 1

### Category: OSINT

### Description:
>Author: winky
>
>Đây là trạm xe buýt nào? Format flag: W1{[a-z0-9_]+}

## Solution

Sau khi tải file `bus_stop_1.jpg` về và mở lên, em nhận ra khung cảnh này giống một trạm xe buýt nằm cạnh công viên tại Thành phố Hồ Chí Minh.

Em tiến hành rà soát các công viên lớn trên địa bàn TP.HCM (như công viên Tao Đàn, công viên Lê Văn Tám...) và tìm thấy một bài viết trên Facebook chia sẻ về trạm xe buýt ở công viên Gia Định:

>https://www.facebook.com/cauduongvietnam.vn/posts/c%C3%B4ng-vi%C3%AAn-gia-%C4%91%E1%BB%8Bnh-tphcm-di%E1%BB%87n-m%E1%BA%A1o-tr%E1%BA%A1m-xe-bu%C3%BDt-hi%E1%BB%87n-%C4%91%E1%BA%A1i-v%E1%BB%9Bi-gam-m%C3%A0u-xanh-n%E1%BB%95i-b%E1%BA%ADt/1628297882642984/

Đối chiếu các chi tiết thực tế trên ảnh như biển báo, bó vỉa/cục đá và vạch kẻ đường, em xác nhận chính xác địa điểm là khu vực công viên Gia Định.

Tiếp theo, để tìm tên trạm chuẩn xác, em mở ứng dụng **Multigo** và tra cứu các tuyến xe buýt đi qua khu vực công viên Gia Định.

### Final action

Kiểm tra danh sách các trạm dừng trên tuyến xe buýt đi qua công viên Gia Định, em thấy có tên trạm là `Cuối công viên Gia Định`. Chuẩn hóa theo định dạng `W1{[a-z0-9_]+}` của đề bài, em thu được flag.

### Flag
W1{cuoi_cong_vien_gia_dinh}