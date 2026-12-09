# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | months_to_goal(1.800.000, 5.000.000, 800.000)| lỗi|
| 2 | 1.800.000 | months_to_goal(1.800.000, 5.000.000, 800.000)| lỗi|
| 3 | 2.600.000 | months_to_goal(1.800.000, 5.000.000, 800.000)| lỗi|
| 4 | 3.400.000 | months_to_goal(1.800.000, 5.000.000, 800.000)| lỗi|
| 5 | 4.200.000 | months_to_goal(1.800.000, 5.000.000, 800.000)| None|
| 6 | 5.000.000 | đã vào điệu kiện cơ sở là balance == goal nên dừng| 0 |

Tầng trả về None và lý do; vì sao lỗi là TypeError:

tầng thứ 5 trả về none vì khi nhận 0 ở tầng 6 thiếu return nên kết thúc với giá trị là none từ tâng 4 trở lên 1 + none lỗi nên sẽ chỉ hiện lỗi typeerror

## 2. Điều kiện balance == goal và cơ sở đúng

với dữ kiện như đề bài thì điều kiện này sẽ không bao giờ đúng vì khi số dư 900 thì sẽ nhảy lên luôn 1tr2 điều kiện blance == goal sẽ không bao giờ bắt dừng được làm chương trình chạy vô tận nên muốn đúng thì phải sửa thành balance >= goal khi nay nếu quá 1 tr thì sẽ trả về 0 

## 3. Góp 0đ: kiểm tra cần thêm

với mức góp 0đ thì lời gọi đệ quy sẽ không bao giờ tiến về cơ sở muốn tiến về cơ sở chúng ta phải có trường hợp đúng, cần phải xem số số dư sau khi góp tiền tháng vừa rồi có <= 0 hay không nếu có thì tả về none và nhắc nhở người dùng đóng tiền, phải đặt trước dòng gọi đệ quy để kiểm tra su đó mới đến bước đệ quy 

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

với mục tiêu 100tr đồng và góp 50k mỗi tháng thì sẽ cần 2000 tháng vậy phải cần 2001 tầng đệ quy để có thể mới đủ tiền và dừng lại nhưng mà python chỉ cấp phát tối đa khaonrg 1000 thâng lưu trữ nên khi làm đến 2001 thì máy tính sẽ không đủ nơi lưu trữ và thông báo lỗi RecursionError dù cho logic viết có đúng đi chăng nữa 

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0
    if monthly <= 0:
        return None
    months = 0
    while balance < goal:
        balance += monthly  
        months += 1       
    return months

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n) |
| Vòng lặp | O(1) |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)
không nên dùng vì khi dùng sys.setrecursionlimit(100000) thì như kiểu là dán 1 tờ rơi lương 10tr hơn nhưng thực chất lương vẫn chỉ có 5 tr, bên cạnh đó nếu như trên ứng dụng nào đó người dùng lưu trữ 5000 dữ liệu khi 1000 người dùng máy phải lưu siêu nhiều dữ liệu làm sập chương trình chạy và cách này cũng sẽ không được giải quyết trực tiếp từ gốc rễ mà chỉ nâng mức lỗi lên cao có thể bị lại bất kì lúc nào 

số dư vượt mục tiêu: months_to_goal(6000000, 5000000, 500000) -> 0
góp vượt ở tháng cuối: months_to_goal(0, 1000000, 300000) -> 4
góp 0đ mỗi tháng: months_to_goal(1000000, 5000000, 0) -> None
mục tiêu 20.000 tháng: months_to_goal(0, 1000000000, 50000) -> 20000