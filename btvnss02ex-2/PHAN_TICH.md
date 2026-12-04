CÂU 1 
LỆNH LAM THAY ĐỔI THỨ TỰ NIÊM YẾT LÀ 
prices.sor(reverse=True)
Lệnh này sắp xếp trực tiếp list prices từ cao xuống thấp làm thay đổi thứ tự sản phẩm ban đầu
VIẾT LẠI 
ranked = sorted(prices, reverse=True)
return ranked[:k]
Bộ nhớ phụ là O(n) vì phải tạo một list mới chứa n phần tử.

CÂU 2 
Nếu viết ranked = prices.sort(reverse=True) thì sao?
Ví dụ:
ranked = prices.sort(reverse=True)return ranked[:k]
Kết quả sẽ xảy ra lỗi TypeError.
Nguyên nhân:
 sort() sắp xếp trực tiếp list ban đầu
 Hàm sort() trả về None, không trả về list đã sắp xếp
 Vì vậy, không thể sử dụng ranked[:k]

CAU 3 
Bộ nhớ của average_price
Code cũ:
copy = prices[:]
Nếu gian hàng có 100.000 sản phẩm thì lệnh này tạo thêm một list chứa 100.000 phần tử
Hàm không cần bản sao vì chỉ cần tính tổng các giá trị trong list ban đầu
Trước khi sửa: Bộ nhớ phụ O(n)
 Sau khi sửa: Bộ nhớ phụ O(1)

phương pháp sửa 
total = 0
for p in prices:
   total += p


Câu 4 Lỗi khi average_price([])
Code cũ thực hiện:
return total / len(copy)



Khi danh sách rỗng:
- total = 0.
- len(copy) = 0.
- Chương trình thực hiện phép chia cho 0.
Vì vậy xảy ra lỗi ZeroDivisionError.

Cách sửa:
if len(prices) == 0:  
  return None
Sau đó mới tính giá trung bình.

Câu 5. Lỗi trong cheapest_after_discount
Code cũ:
discounted = prices
discounted và prices không phải hai list khác nhau. Chúng là hai tên cùng tham chiếu đến một list.
Lệnh làm giá niêm yết bị giảm:
discounted[i] = discounted[i] * (100 - percent) // 100
Vì discounted và prices cùng trỏ đến một list nên khi sửa discounted, prices cũng thay đổi.

Câu 6. Sửa cheapest_after_discount
Không cần tạo list mới chứa giá sau giảm vì chỉ cần tìm giá thấp nhất.
Ta có thể sử dụng một biến cheapest để lưu giá thấp nhất sau khi giảm.
Code sửa:
def cheapest_after_discount(prices, percent):   
 if len(prices) == 0:       
  return None  
    cheapest = None   
     for p in prices:   
          discounted = p * (100 - percent) // 100        if cheapest is None or discounted<cheapest:     
               
              cheapest = discounted  
            return cheapest



Giải thích:
 Duyệt lần lượt từng giá trong danh sách.
 Tính giá sau giảm bằng phép chia //.
So sánh và lưu giá thấp nhất vào biến cheapest.
 Không thay đổi list prices.
Bộ nhớ phụ là O(1) vì chỉ sử dụng một số biến đơn, không tạo thêm list.


Câu 7. Bảng độ phức tạp Big-O
Đây là bảng bạn cần ghi vào file Markdown:
Tên hàm	Thời gian	Bộ nhớ phụ
top_prices	O(n log n)	O(n)
average_price	O(n)	O(1)
cheapest_after_discount	O(n)	O(1)

Giải thích:
top_prices: Phải sắp xếp danh sách nên thời gian O(n log n), tạo bản sao nên bộ nhớ O(n).
 average_price: Duyệt n phần tử để tính tổng nên O(n), chỉ dùng biến tổng nên O(1).
 cheapest_after_discount: Duyệt n phần tử để tìm giá thấp nhất nên O(n), chỉ dùng biến đơn nên O(1).