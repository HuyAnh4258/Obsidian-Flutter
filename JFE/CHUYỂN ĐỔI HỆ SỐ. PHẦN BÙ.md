## Từ thập phân sang nhị phân

- **Phương pháp chia 2**
	- Bước 1: Lấy số thập phân chia cho 2
	- Bước 2: Viết kết quả và số dư (0 hoặc 1)
	- Bước 3: Tiếp tục lấy kết quả chia cho 2 cho đến khi thương số bằng 0
	- Bước 4: Đọc các số từ **dưới lên trên
		- Ví dụ: Chuyển số 13 sang nhị phân
			- $13 \div 2 = 6$ dư **1**
			-  $6 \div 2 = 3$ dư **0**
			- $3 \div 2 = 1$ dư **1**
			- $1 \div 2 = 0$ dư **1**
			- Kết quả: `1101`
## Từ nhị phân sang thập phân

- **Phương pháp lũy thừa**
	- Bước 1: Viết các số nhị phân ra
	- Bước 2: Nhân mỗi chữ số với $2^n$
	- Bước 3: Cộng tất cả các kết quả lại
		- Ví dụ: Chuyển số `1011` sang thập phân	$$1011 = (1 \times 2^3) + (0 \times 2^2) + (1 \times 2^1) + (1 \times 2^0) = 8 + 0 + 2 + 1 = 11$$
>Mẹo tính nhanh: Nhớ dãy `128 | 64 | 32 | 16 | 8 | 4 | 2 | 1`
	- Đổi sang thập phân: Cứ chỗ nào có số 1 thì cộng giá trị tương ứng ở trên lại
	- Ví dụ: `100010` sẽ là $32 + 2 = 34$
# Từ nhị phân sang bát phân (Octal - cơ số 8)
**Gom nhóm 3 bit**
**Bảng quy đổi nhanh (0-7)**

| <div style="text-align: center">Nhị phân</div> | <div style="text-align: center">Bát phân</div> |
| ---------------------------------------------- | ---------------------------------------------- |
| 000                                            | 0                                              |
| 001                                            | 1                                              |
| 010                                            | 2                                              |
| 011                                            | 3                                              |
| 100                                            | 4                                              |
| 101                                            | 5                                              |
| 110                                            | 6                                              |
| 111                                            | 7                                              |
**Các bước chuyển đổi**
- Bước 1: **Chia nhóm 3 bit**
	- Bạn chia dãy số thành từng cụm 3 bit, từ **trái sang phải**
		- Dãy gốc: `1101011`
		- Chia nhóm: `1|101|011`
- Bước 2: **Thêm số 0 cho đủ nhóm**
	- Nhóm ngoài cùng bên trái nếu thiếu bit thì bạn thêm **0** vào phía trước để đủ 3 bit
	- Nhóm `1` trở thành `001`
	- Bây giờ ta có: `001|101|011`
- Bước 3: **Đổi từng nhóm sang chữ số tương ứng
	- Dựa vào bảng quy đổi hoặc tính giá trị $2^2$ $2^1$ $2^0$
	- `001`= 1
	- `101`= $4 + 0 + 1$ = **5**
	- `011` = $0 + 2 + 1$ = **3** 
	**Kết quả**: $1101011_2 = 153_8$ 
# Từ nhị phân sang thập lục phân
Cơ số 16 bằng $2^4$, điều này có nghĩa cứ **4 bit nhị phân** sẽ tương ứng với chính xác **1 ký tự Hex**

**Bảng quy đổi nhanh (0-F)

| <div style="text-align: center">Nhị phân</div> | <div style="text-align: center">Hex</div> | <div style="text-align: center">Thập phân</div> |
| ---------------------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| 0000                                           | 0                                         | 0                                               |
| 0001                                           | 1                                         | 1                                               |
| 0010                                           | 2                                         | 2                                               |
| 0011                                           | 3                                         | 3                                               |
| 0100                                           | 4                                         | 4                                               |
| 0101                                           | 5                                         | 5                                               |
| 0110                                           | 6                                         | 6                                               |
| 0111                                           | 7                                         | 7                                               |
| 1000                                           | 8                                         | 8                                               |
| 1001                                           | 9                                         | 9                                               |
| 1010                                           | A                                         | 10                                              |
| 1011                                           | B                                         | 11                                              |
| 1100                                           | C                                         | 12                                              |
| 1101                                           | D                                         | 13                                              |
| 1110                                           | E                                         | 14                                              |
| 1111                                           | F                                         | 15                                              |
**Các bước chuyển đổi**
Gỉa sử chuyển `1011 0110` sang Hex
- Bước 1: **Chia nhóm 4 bit**
	- Tính từ **phải sang trái**, chia dãy số thành từng nhóm 4
		- Ví dụ: `1011 | 0110`
- Bước 2: **Thêm số 0 (Nếu cần)**
	- Nếu nhóm cuối cùng bên trái không đủ 4 bit, hãy thêm các số 0 vào phía trước để đủ nhóm 4
- Bước 3: **Tra bảng hoặc tính toán từng nhóm
	- Chuyển đổi từng nhóm 4 bit đó thành ký tự Hex tương ứng
		- Nhóm `1011`: $8 + 0 + 2 + 1 = 11$ $\rightarrow$ Trong hệ Hex là **B**
		- Nhóm `0110`: $0 + 4 + 2 + 0 = 6$ $\rightarrow$ Trong hệ Hex là **6**.
- Bước 4: Viết kết quả
	- Ghép các ký tự lại theo đúng thứ tự
	- Kết quả: `B6`
# Phần bù
Để đổi một số âm sang nhị phân cần thực hiện qua 3 bước:
- Bước 1: **Chuyển giá trị tuyệt đối sang nhị phân
	- Hãy chuyển số dương tương ứng sang hệ nhị phân (thường là 8 bit)
		- Ví dụ: Với số -13, ta lấy **số dương** là 13
		- Số 13 ở **hệ nhị phân** là `1101`
		- Viết dưới dạng 8 bit: `0000 1101`
- Bước 2:  **Đảo bit (Số bù 1)
	- Thực hiện đảo ngược tất cả các bit: **Số 0 thành 1 và 1 thành 0
		- `0000 1101 => 1111 0010`
- Bước 3: **Cộng thêm 1 vào kết quả (Số bù 2)
	- Lấy kết quả vừa đảo bit cộng thêm **1**. Đây chính là **mã số nhị phân của số âm
		-  `11110010` + 1 = `11110011`
		- Kết quả: Số **-13** trong hệ nhị phân 8 bit là **`1111 0011`**
- Cách kiểm tra nhanh
	- Trong hệ thống số bù 2, **bit đầu tiên bên trái (MSB) là bit dấu:
		- Nếu là **0**: Số dương
		- Nếu là **1**: Số âm
# Đổi số thực sang hệ nhị phân
Gỉa sử cần chuyển số $13,625$ sang nhị phân
- Bước 1: **Chuyển phần nguyên**
	Sử dụng phương pháp chia cho 2 liên tiếp và lấy số dư
	- $13 \div 2 = 6$ dư **1**
	- $6 \div 2 = 3$ dư **0**
	- $3 \div 2 = 1$ dư **1**
	- $1 \div 2 = 0$ dư **1**
	**Kết quả phần nguyên: `1011`**
- Bước 2: **Chuyển phần thập phân (Phương pháp nhân 2)**
	**Nhân phần thập phân với 2** liên tiếp. Sau mỗi phép nhân, phần số nguyên thu được (0 hoặc 1) chính là bit nhị phân tương ứng
	- $0,625 \times 2 = \mathbf{1},25$ $\rightarrow$ Lấy số **1**, còn lại $0,25$.
	- $0,25 \times 2 = \mathbf{0},5$ $\rightarrow$ Lấy số **0**, còn lại $0,5$.
	- $0,5 \times 2 = \mathbf{1},0$ $\rightarrow$ Lấy số **1**, còn lại $0$ (Kết thúc).
	>**Lưu ý**: Đọc các kết quả thu được **từ trên xuống dưới**
	- **Kết quả phần thập phân: `.101`
- Bước 3: **Kết hợp lại**
	Ghép phần nguyên và phần thập phân lại với nhau bằng dấu phẩy nhị phân
	- **Kết quả cuối cùng:** $13,625_{10} = 1101,101_2$
Trường hợp phần thập phân **vô hạn**
Ví dụ với $0,1$:
- $0,1 \times 2 = 0,2$ (lấy 0)
- $0,2 \times 2 = 0,4$ (lấy 0)
-  $0,4 \times 2 = 0,8$ (lấy **0**)
- $0,8 \times 2 = 1,6$ (lấy **1**)
- $0,6 \times 2 = 1,2$ (lấy **1**)
- $0,2 \times 2 = 0,4$ (bắt đầu lặp lại...)
=> $0,1_{10} \approx 0,00011(0011)..._2$
# Các hệ số khác
Bảng tổng hợp các hệ cơ số thường dùng:

| <div style="text-align: center">Tên hệ cơ số</div> | <div style="text-align: center">Cơ số</div> | <div style="text-align: center">Ký hiệu các chữ số</div> | <div style="text-align: center">Ứng dụng</div> |
| :------------------------------------------------- | :------------------------------------------ | :------------------------------------------------------- | :--------------------------------------------- |
| Nhị phân (Binary)                                  | 2                                           | 0, 1                                                     | Lưu trữ dữ liệu thấp nhất trong máy tính       |
| Bát phân (Octal)                                   | 8                                           | 0, 1, 2, 3, 4, 5, 6, 7                                   | Phân quyền trong hệ thống Linux/Unix           |
| Thập phân (Decimal)                                | 10                                          | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9                             | Hệ thống đếm thông dụng của con người          |
| Thập lục phân (Hex)                                | 16                                          | 0-9 và A, B, C, D, E, F                                  | Mã màu (HTML), địa chỉ MAC, địa chỉ bộ nhớ     |

# Tiền tố ký hiệu trong lập trình
Để tránh nhầm lẫn giữa các hệ số khi viết tài liệu hoặc lập trình, cần sử dụng các ký hiệu chuẩn
- **Nhị phân:** Thêm `0b` phía trước 
	- Ví dụ: `0b1101`
- **Bát phân:** Thêm `0o` phía trước
	- Ví dụ: `0o15`
- **Thập lục phân**: Thêm `0x` hoặc `#` phía trước 
	- Ví dụ: `0xA7` hoặc `#FFFFFF`
# Bitwise Shift
- **Left Shift (Dịch trái)**
	Khi dịch trái $n$ bit, bạn đẩy toàn bộ dãy nhị phân sang trái $n$ vị trí và thêm $n$ số 0 vào bên phải.
	- **Ý nghĩa**: Tương đương với phép nhân
		$Giá\ trị \times 2^n$.
	- **Ví dụ:** Dịch trái số 5 ($00000101_2$) đi 2 bit.
		1. Dãy bit gốc: `0000 0101`
		2. Đẩy sang trái 2 vị trí: `0001 01--`
		3. Thêm số **0** vào chỗ trống: `0001 0100`
		**Kết quả:** $00010100_2$ là $20$ (Tương đương $5 \times 2^2 = 20$)
- **Right Shift (Dịch phải)**
	Khi dịch phải $n$ bit, bạn đẩy toàn bộ dãy nhị phân sang phải $n$ vị trí. Các bit ở cuối bên phải sẽ bị loại bỏ.
	- Ý nghĩa: Tương đương với phép chia nguyên
		$Giá\ trị \div 2^n$
	- **Ví dụ:** Dịch phải số $20$ ($00010100_2$) đi 2 bit.
		1. Dãy bit gốc: `0001 0100`
		2. Đẩy sang phải 2 vị trí: `--00 0101`
		3. Xử lý bit trống bên trái:
			- **Unsigned**: Luôn thêm `0`$\rightarrow$ `00000101`
			- **Signed:** Thêm bit giống với **bit dấu (MSB)** để bảo toàn dấu của số đó.
		**Kết quả:** $00000101_2$ là $5$ (Tương đương $20 \div 2^2 = 5$).
>**Lưu ý:**
>**Overflow**: Khi dịch trái quá nhiều, các bit quan trọng có thể bị đẩy ra ngoài phạm vi lưu trữ, dẫn đến sai lệch làm thay đổi bit dấu
> **Dịch phải số âm:** Với số bù 2, khi dịch phải, máy tính thường giữ nguyên bit dấu ở bên trái để đảm bảo số âm vẫn là số âm sau khi chia.