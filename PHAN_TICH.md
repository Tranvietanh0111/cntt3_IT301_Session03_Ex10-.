# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1\. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `format_money` | number | str | 
Bẫy 1 :  0 → "0", 950 → "950".

Bẫy 2 : 1005 → "1.005", 1000005 → "1.000.005"

Bẫy 3 : -1500000 → "-1.500.000", -999 → "-999".

Bẫy 4 : 2500000000 → "2.500.000.000"

 |
| `receipt_line` | name:str  
amout :number | str | Bẫy 5 : (" ", 20000) → "Chuyển tiền cho Không rõ người nhận: 20.000đ" |

## 2\. Ba câu hỏi kiểm tra cho format\_money

\- Khi amount \< 1000  thì trả về str, không còn gì để chia nhỏ hơn

\- format\_money(amount // 1000) nối "." nối ba chữ số cuối là amount % 1000 được bù số 0 cho đủ ba chữ số 

\-Đối số giảm từ amount xuống amount // 1000, nhỏ đi 1.000 lần và luôn không âm, nên sau hữu hạn lần sẽ rơi xuống dưới 1.000

## 3\. Chạy tay format\_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
| --- | --- | --- | --- | --- |
| 1 | 1005000 | 1005000 // 1000 = 1005 | "000" | "1.005.000" |
| 2 | 1005 | 1005 // 1000 = 1 | "005" | "1.005" |
| 3 | 1 | k chia | k có | "1" |

Đi xuống: lời gọi 1 → 2 → 3. Quay lên: lời gọi 3 trả `"1"`, lời gọi 2 trả `"1.005"`, lời gọi 1 trả `"1.005.000"`

Bước làm cách viết nhanh ra 1.5.0:

cách viết nhanh nối thẳng str(amount % 1000) mà không bù số 0. Ở lời gọi 2, 1005 % 1000 = 5 nên ghi "5" thay vì "005", thành "1.5". Ở lời gọi 1, 1005000 % 1000 = 0 nên ghi "0" thay vì "000", thành "1.5" + "." + "0" = "1.5.0". Gốc lỗi: phép % 1000 làm mất các chữ số 0 đứng đầu của nhóm. Cách sửa: bù số 0 cho nhóm ba chữ số, nhưng chỉ cho các nhóm sau nhóm đầu

## 4\. Xử lý số âm ở đâu

Xử lý trước khi đệ quy, ở đầu hàm: if amount \< 0: return "-" + format\_money(-amount). Lý do:

 -Nếu để ở trường hợp cơ sở, -1500000 // 1000 trong Python là -1500 và -1500000 % 1000 là 0, rồi -999 // 1000 = -1 (chia làm tròn xuống) nên phần đầu và phần dư lệch khỏi trực giác, dễ sai số.

 -Nếu để ở phần ghép, dấu - sẽ bị thêm ở mọi tầng đệ quy, hoặc bị dấu chấm chen giữa dấu - và chữ số (đúng cái bẫy 3 cấm).

 -Xử lý ở đầu hàm thì dấu - được thêm đúng một lần, phần còn lại chỉ làm việc với số không âm nên phép // và % đúng như mong đợi. Lời gọi format\_money(-amount) luôn dương nên không lặp vô hạn.

## 5\. Số lời gọi với số có d chữ số

Mỗi lần gọi bỏ ba chữ số, nên số có d chữ số cần ⌈d / 3⌉ lời gọi (tối thiểu 1), cộng thêm 1 lời gọi nếu là số âm. Ví dụ 1005000 (d = 7) cần 3 lời gọi; 2500000000 (d = 10) cần 4 lời gọi.

Không cần lo RecursionError: Python mặc định giới hạn khoảng 1.000 tầng, mà số 64 bit tối đa 19 chữ số chỉ cần 7 lời gọi. Muốn chạm giới hạn phải có số khoảng 3.000 chữ số, không có ở số tiền thực tế.

### So sánh với cách str(amount) rồi chèn dấu chấm từ phải sang

Cách này không cần đệ quy: đổi số sang chuỗi, rồi duyệt hoặc cắt từng nhóm ba ký tự từ phải sang (vòng lặp, hoặc cắt chuỗi).

*   Ưu điểm: dễ đọc hơn, không bị lỗi mất số 0 đầu nhóm (kiểu 1.5.0) vì các chữ số được đếm theo vị trí chứ không qua % và //, và không chịu giới hạn độ sâu đệ quy.
*   Nhược điểm: làm việc trên ký tự chứ không trên giá trị số; phải tự tách dấu - trước khi chèn (nếu không, chuỗi "-123456" có 7 ký tự nên nhóm bị tính lệch, có thể ra dấu chấm sát dấu -); và không còn theo mô tả "phần đầu + ba chữ số cuối" của nhóm nên khó kiểm tra bằng ba câu hỏi đệ quy.

## 6\. Độ phức tạp

Gọi d là số chữ số, n là giá trị số tiền:

*   Theo d: số lời gọi là ⌈d / 3⌉ = O(d); mỗi lời gọi làm một số phép chia, nối chuỗi trên số có tối đa 19 chữ số nên coi là O(1), vậy thời gian O(d). (Với số nguyên lớn tùy ý, nối chuỗi từng tầng có thể làm tổng thành O(d²), nhưng số tiền thực tế thì d nhỏ và cố định.)
*   Theo n: vì d = ⌊log₁₀ n⌋ + 1 nên O(d) = O(log n).
*   Hai cách ghi đều đúng vì chỉ là hai cách đo cùng một đại lượng: d và log n tỉ lệ với nhau (chênh nhau một hằng số), nên O(d) và O(log n) là cùng một lớp. Khác với O(n), tức là tuyến tính theo _giá trị_, thì ở đây thời gian chỉ tăng thêm một lời gọi mỗi khi số tiền lớn lên 1.000 lần.