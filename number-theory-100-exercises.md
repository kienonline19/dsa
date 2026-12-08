# 100 bài luyện số học với Python

Ôn thi Tin học trẻ · 7 chuyên đề · Từ dễ đến vừa

## Cách dùng

Mỗi bài là một chương trình độc lập. Đọc từ input chuẩn, in ra output chuẩn. Trên cùng một dòng, các kết quả cách nhau một dấu cách. Hai đầu của đoạn [L, R] đều được tính. Mốc luyện tập tham khảo là 1 giây cho một test, tùy máy.

Có **712 test**. Mỗi hàng là một test độc lập. Trong bảng, xuống dòng trong ô tương ứng với xuống dòng thật trong dữ liệu. **Cơ bản** minh họa cách đếm hoặc cách tính. **Biên** chạm ranh giới của miền dữ liệu. **Bẫy** nhắm vào một lỗi cụ thể.

File [loi_giai_100_bai.py](loi_giai_100_bai.py) chứa lời giải và các test của cả 100 bài. Ví dụ, chạy `python loi_giai_100_bai.py 68` để nhập bài 68, hoặc `python loi_giai_100_bai.py --test 68` để kiểm thử riêng bài đó. Với bảng có input rất dài, dùng lệnh dưới bảng để xuất dữ liệu đầy đủ.

## Mục lục theo dạng

| Dạng | Chuyên đề | Bài | Số bài |
|---:|---|---:|---:|
| 1 | [Tính chia hết và số dư](#dang-1) | 1–15 | 15 |
| 2 | [Chữ số và biểu diễn số](#dang-2) | 16–30 | 15 |
| 3 | [Ước số và số chính phương](#dang-3) | 31–44 | 14 |
| 4 | [Số nguyên tố và sàng Eratosthenes](#dang-4) | 45–58 | 14 |
| 5 | [Ước chung lớn nhất và bội chung nhỏ nhất](#dang-5) | 59–72 | 14 |
| 6 | [Phân tích thừa số nguyên tố](#dang-6) | 73–86 | 14 |
| 7 | [Đồng dư và chu kỳ](#dang-7) | 87–100 | 14 |

---

<a id="dang-1"></a>

## Dạng 1. Tính chia hết và số dư

**Lý thuyết.** Với k > 0, divmod(x, k) trả về q, r sao cho x = q × k + r và 0 ≤ r < k. Khi x âm, // làm tròn xuống. Muốn giữ cả đầu trái L của một đoạn, hãy trừ phần kết thúc ở L − 1.

**Ví dụ nhanh.** 23 // 5 = 4 và 23 % 5 = 3. Với số âm, −7 = (−2) × 5 + 3 nên −7 // 5 = −2.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 01 | [Những khay trứng](#bai-01) | Thương và số dư | Dễ |
| 02 | [Xe đưa đoàn tham quan](#bai-02) | Chia làm tròn lên | Dễ |
| 03 | [Nạp thêm cho tròn lô](#bai-03) | Bù số dư | Dễ |
| 04 | [Đồng hồ đếm giây](#bai-04) | Phân rã theo đơn vị | Dễ |
| 05 | [Ngăn tủ có số](#bai-05) | Chỉ số bắt đầu từ 1 | Dễ |
| 06 | [Chia quà theo lượt](#bai-06) | Thương, số dư và thứ tự | Dễ đến vừa |
| 07 | [Vạch gần nhất](#bai-07) | Hai bội kề nhau | Dễ đến vừa |
| 08 | [Đổi vỏ lấy nước](#bai-08) | Chia nguyên sau mỗi lần đổi | Dễ đến vừa |
| 09 | [Hai cột mốc trong đoạn](#bai-09) | Bội đầu và bội cuối | Dễ đến vừa |
| 10 | [Vé may mắn có số âm](#bai-10) | Đếm bội trên đoạn đóng | Vừa |
| 11 | [Tổng điểm trên các vạch](#bai-11) | Tổng bội trong đoạn | Vừa |
| 12 | [Tổng số dư trên bảng](#bai-12) | Chu kỳ của phép chia dư | Vừa |
| 13 | [Tiền công theo bậc](#bai-13) | Tổng các thương nguyên | Vừa |
| 14 | [Bạn cùng số dư](#bai-14) | Ghép cặp theo phần dư | Vừa |
| 15 | [Đoạn điểm thưởng](#bai-15) | Tổng tiền tố và phần dư | Vừa |

<a id="bai-01"></a>

### Bài 01. Những khay trứng

**Chủ đề:** Thương và số dư · **Mức độ:** Dễ

Có n quả trứng, mỗi khay chứa đúng k quả. Đếm số khay đầy và số quả còn rời.

**Input:** Một dòng `n k`.

**Output:** In số khay đầy rồi đến số quả còn rời.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
23 5
Output:
4 3
```

*Giải thích:* 23 quả xếp đầy 4 khay 5 quả, còn 3 quả.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `23 5` | `4 3` | Cơ bản | Có dư |
| 2 | `0 7` | `0 0` | Biên | Không có trứng |
| 3 | `1 1` | `1 0` | Biên | Khay nhỏ nhất |
| 4 | `3 7` | `0 3` | Biên | Chưa đầy một khay |
| 5 | `12 4` | `3 0` | Cơ bản | Chia hết |
| 6 | `999999999999999999 1000000000000000000` | `0 999999999999999999` | Bẫy | Sát một khay |
| 7 | `1000000000000000000 3` | `333333333333333333 1` | Bẫy | Tránh số thực |

<a id="bai-02"></a>

### Bài 02. Xe đưa đoàn tham quan

**Chủ đề:** Chia làm tròn lên · **Mức độ:** Dễ

Có n người, mỗi xe chở tối đa k người. Tìm số xe ít nhất cần điều.

**Input:** Một dòng `n k`.

**Output:** Một số nguyên là số xe.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
18 8
Output:
3
```

*Giải thích:* 18 người lấp đầy hai xe 8 chỗ, hai người còn lại cần xe thứ ba.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `18 8` | `3` | Cơ bản | Xe cuối chưa đầy |
| 2 | `0 1` | `0` | Biên | Đoàn trống |
| 3 | `1 1000000000000000000` | `1` | Biên | Một người |
| 4 | `16 8` | `2` | Bẫy | Đủ chỗ chính xác |
| 5 | `17 8` | `3` | Bẫy | Thừa một người |
| 6 | `1000000000000000000 1` | `1000000000000000000` | Biên | Một chỗ mỗi xe |
| 7 | `999999999999999999 2` | `500000000000000000` | Bẫy | Số lẻ lớn |

<a id="bai-03"></a>

### Bài 03. Nạp thêm cho tròn lô

**Chủ đề:** Bù số dư · **Mức độ:** Dễ

Một tài khoản có số dư nguyên x, có thể âm. Tìm số nguyên t ≥ 0 nhỏ nhất cần cộng để x + t chia hết cho k.

**Input:** Một dòng `x k`.

**Output:** Giá trị t.

**Giới hạn:** −10¹⁸ ≤ x ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
17 5
Output:
3
```

*Giải thích:* 17 cộng 3 bằng 20, là bội tiếp theo của 5.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `17 5` | `3` | Cơ bản | Bù đến bội kế |
| 2 | `20 5` | `0` | Bẫy | Đã chia hết |
| 3 | `-17 5` | `2` | Bẫy | Số đầu âm |
| 4 | `-1 1000000000000000000` | `1` | Bẫy | Đến 0 |
| 5 | `0 9` | `0` | Biên | Bắt đầu tại 0 |
| 6 | `-1000000000000000000 1` | `0` | Biên | Biên âm |
| 7 | `1000000000000000000 3` | `2` | Biên | Biên dương |

<a id="bai-04"></a>

### Bài 04. Đồng hồ đếm giây

**Chủ đề:** Phân rã theo đơn vị · **Mức độ:** Dễ

Bộ đếm ghi s giây kể từ lúc khởi động. Tách s thành ngày, giờ trong ngày, phút trong giờ và giây còn lại. Một ngày có 24 giờ.

**Input:** Một số nguyên `s`.

**Output:** In bốn số ngày, giờ, phút, giây, không thêm số 0 ở đầu.

**Giới hạn:** 0 ≤ s ≤ 10¹².

**Ví dụ:**

```text
Input:
90061
Output:
1 1 1 1
```

*Giải thích:* 90061 giây bằng 1 ngày, 1 giờ, 1 phút và 1 giây.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `90061` | `1 1 1 1` | Cơ bản | Có đủ bốn đơn vị |
| 2 | `0` | `0 0 0 0` | Biên | Bộ đếm mới |
| 3 | `59` | `0 0 0 59` | Bẫy | Trước một phút |
| 4 | `60` | `0 0 1 0` | Biên | Tròn phút |
| 5 | `3600` | `0 1 0 0` | Biên | Tròn giờ |
| 6 | `86399` | `0 23 59 59` | Bẫy | Trước một ngày |
| 7 | `86400` | `1 0 0 0` | Biên | Tròn ngày |
| 8 | `1000000000000` | `11574074 1 46 40` | Biên | Số giây lớn nhất |

<a id="bai-05"></a>

### Bài 05. Ngăn tủ có số

**Chủ đề:** Chỉ số bắt đầu từ 1 · **Mức độ:** Dễ

Các ô tủ được đánh số 1, 2, … từ trái sang phải, hết k ô thì chuyển sang hàng mới. Ô x nằm ở hàng và cột nào? Hàng, cột đều bắt đầu từ 1.

**Input:** Một dòng `x k`.

**Output:** Hai số hàng và cột.

**Giới hạn:** 1 ≤ x, k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
12 5
Output:
3 2
```

*Giải thích:* Mỗi hàng có 5 ô, ô 12 nằm ở hàng 3 cột 2.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12 5` | `3 2` | Cơ bản | Ô ở giữa hàng |
| 2 | `1 1` | `1 1` | Biên | Ô đầu |
| 3 | `5 5` | `1 5` | Bẫy | Ô cuối hàng |
| 4 | `6 5` | `2 1` | Bẫy | Ô đầu hàng mới |
| 5 | `1 1000000000000000000` | `1 1` | Biên | Hàng rất rộng |
| 6 | `1000000000000000000 1` | `1000000000000000000 1` | Biên | Một cột |

<a id="bai-06"></a>

### Bài 06. Chia quà theo lượt

**Chủ đề:** Thương, số dư và thứ tự · **Mức độ:** Dễ đến vừa

Có n món quà và k bạn đánh số 1 đến k. Phát lần lượt mỗi bạn một món rồi quay lại bạn 1 cho đến khi hết. Bạn i nhận bao nhiêu món?

**Input:** Một dòng `n k i`.

**Output:** Số quà bạn i nhận.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸ và 1 ≤ i ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
10 4 2
Output:
3
```

*Giải thích:* 10 món chia cho 4 bạn theo lượt, hai bạn đầu nhận 3 món mỗi người.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10 4 2` | `3` | Cơ bản | Bạn cuối còn được thêm |
| 2 | `10 4 3` | `2` | Bẫy | Ngay sau phần dư |
| 3 | `0 3 1` | `0` | Biên | Hết quà trước khi phát |
| 4 | `2 5 5` | `0` | Biên | Chưa đến lượt |
| 5 | `12 4 1` | `3` | Bẫy | Chia tròn vòng |
| 6 | `1000000000000000000 1 1` | `1000000000000000000` | Biên | Một bạn |
| 7 | `1000000000000000000 1000000000000000000 1000000000000000000` | `1` | Biên | Bạn cuối được đúng một |

<a id="bai-07"></a>

### Bài 07. Vạch gần nhất

**Chủ đề:** Hai bội kề nhau · **Mức độ:** Dễ đến vừa

Trên trục số, các vạch nằm tại mọi bội nguyên của k. Chọn vạch gần x nhất. Nếu khoảng cách bằng nhau, chọn vạch có giá trị nhỏ hơn.

**Input:** Một dòng `x k`.

**Output:** Tọa độ vạch được chọn.

**Giới hạn:** −10¹⁸ ≤ x ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
14 6
Output:
12
```

*Giải thích:* 14 cách 12 hai đơn vị, cách 18 bốn đơn vị, nên chọn 12.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `14 6` | `12` | Cơ bản | Vạch bên trái gần hơn |
| 2 | `16 6` | `18` | Cơ bản | Vạch bên phải gần hơn |
| 3 | `15 6` | `12` | Bẫy | Hai vạch cách đều |
| 4 | `-3 6` | `-6` | Bẫy | Hòa bên âm |
| 5 | `-1 5` | `0` | Bẫy | Băng qua 0 |
| 6 | `0 1` | `0` | Biên | Đúng trên vạch |
| 7 | `-1000000000000000000 1000000000000000000` | `-1000000000000000000` | Biên | Biên âm |
| 8 | `1000000000000000000 7` | `999999999999999999` | Biên | Số lớn |

<a id="bai-08"></a>

### Bài 08. Đổi vỏ lấy nước

**Chủ đề:** Chia nguyên sau mỗi lần đổi · **Mức độ:** Dễ đến vừa

Có n vỏ chai. Cứ k vỏ đổi được một chai nước, uống xong lại có một vỏ. Không mượn vỏ. Hỏi uống thêm được tối đa bao nhiêu chai?

**Input:** Một dòng `n k`.

**Output:** Số chai đổi được.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸ và 2 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
10 3
Output:
4
```

*Giải thích:* Từ 10 vỏ, mỗi lần đổi 3 vỏ rồi lấy lại 1 vỏ. Số vỏ giảm lần lượt còn 8, 6, 4, 2.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10 3` | `4` | Cơ bản | Đổi nhiều lượt |
| 2 | `0 2` | `0` | Biên | Không có vỏ |
| 3 | `1 2` | `0` | Biên | Chưa đủ để đổi |
| 4 | `3 3` | `1` | Biên | Vừa đủ lần đầu |
| 5 | `4 3` | `1` | Bẫy | Còn hai vỏ, không mượn |
| 6 | `5 3` | `2` | Bẫy | Đủ đổi lần thứ hai |
| 7 | `1000000000000000000 2` | `999999999999999999` | Biên | Tối đa số lượt |
| 8 | `1000000000000000000 1000000000000000000` | `1` | Biên | Tỉ lệ đổi lớn nhất |

<a id="bai-09"></a>

### Bài 09. Hai cột mốc trong đoạn

**Chủ đề:** Bội đầu và bội cuối · **Mức độ:** Dễ đến vừa

Các cột mốc nằm tại những bội nguyên của k trên trục số. Trong đoạn đóng [L, R], tìm cột mốc đầu và cuối theo thứ tự tăng.

**Input:** Một dòng `L R k`.

**Output:** In hai tọa độ, hoặc `KHONG` nếu không có cột mốc.

**Giới hạn:** −10¹⁸ ≤ L ≤ R ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-7 8 3
Output:
-6 6
```

*Giải thích:* Từ −7 đến 8, các bội của 3 chạy từ −6 đến 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-7 8 3` | `-6 6` | Cơ bản | Đoạn qua 0 |
| 2 | `1 2 3` | `KHONG` | Biên | Không có mốc |
| 3 | `-6 -3 3` | `-6 -3` | Bẫy | Hai đầu âm đều là bội |
| 4 | `0 0 9` | `0 0` | Biên | Đoạn chỉ có 0 |
| 5 | `5 5 4` | `KHONG` | Biên | Đoạn một điểm lệch mốc |
| 6 | `-2 2 1000000000000000000` | `0 0` | Bẫy | Có đúng một mốc |
| 7 | `-1000000000000000000 1000000000000000000 1` | `-1000000000000000000 1000000000000000000` | Biên | Hai biên xa nhất |

<a id="bai-10"></a>

### Bài 10. Vé may mắn có số âm

**Chủ đề:** Đếm bội trên đoạn đóng · **Mức độ:** Vừa

Mỗi số nguyên từ L đến R ứng với một vé. Vé trúng nếu chia hết cho k. Có bao nhiêu vé trúng, tính cả vé số 0 nếu có?

**Input:** Một dòng `L R k`.

**Output:** Số vé trúng.

**Giới hạn:** −10¹⁸ ≤ L ≤ R ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-4 6 3
Output:
4
```

*Giải thích:* Các vé trúng trong [−4, 6] với k = 3 là −3, 0, 3, 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-4 6 3` | `4` | Cơ bản | Liệt kê được bốn vé |
| 2 | `10 20 5` | `3` | Bẫy | Giữ cả hai đầu |
| 3 | `-9 -3 3` | `3` | Bẫy | Đoạn âm hoàn toàn |
| 4 | `0 0 1` | `1` | Biên | Điểm 0 |
| 5 | `1 2 5` | `0` | Biên | Không có bội |
| 6 | `-1 -1 2` | `0` | Bẫy | Chia âm cần làm tròn xuống |
| 7 | `-1000000000000000000 1000000000000000000 1` | `2000000000000000001` | Biên | Đoạn rộng nhất |

<a id="bai-11"></a>

### Bài 11. Tổng điểm trên các vạch

**Chủ đề:** Tổng bội trong đoạn · **Mức độ:** Vừa

Mỗi vạch ở vị trí là bội của k trong [L, R] mang số điểm bằng chính tọa độ đó. Tính tổng điểm. Tổng rỗng bằng 0.

**Input:** Một dòng `L R k`.

**Output:** Tổng có dấu của các tọa độ hợp lệ.

**Giới hạn:** −10¹⁸ ≤ L ≤ R ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
2 10 3
Output:
18
```

*Giải thích:* Ba vạch 3, 6, 9 có tổng 18.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2 10 3` | `18` | Cơ bản | Đoạn dương |
| 2 | `-10 -2 3` | `-18` | Bẫy | Đoạn âm |
| 3 | `-6 6 3` | `0` | Bẫy | Có bội nhưng triệt tiêu |
| 4 | `1 2 9` | `0` | Biên | Tập rỗng |
| 5 | `5 5 5` | `5` | Biên | Một vạch |
| 6 | `0 0 9` | `0` | Biên | Vạch 0 |
| 7 | `1 1000000000000000000 1` | `500000000000000000500000000000000000` | Biên | Tổng vượt 64 bit |

<a id="bai-12"></a>

### Bài 12. Tổng số dư trên bảng

**Chủ đề:** Chu kỳ của phép chia dư · **Mức độ:** Vừa

Viết tất cả các số từ 0 đến N. Thay từng số bằng số dư khi chia cho k rồi cộng cả bảng.

**Input:** Một dòng `N k`.

**Output:** Tổng các số dư.

**Giới hạn:** 0 ≤ N ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
7 3
Output:
7
```

*Giải thích:* Với N = 7, k = 3, dãy dư là 0, 1, 2, 0, 1, 2, 0, 1, tổng bằng 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `7 3` | `7` | Cơ bản | Hai vòng và phần lẻ |
| 2 | `0 8` | `0` | Biên | Bảng chỉ có số 0 |
| 3 | `5 3` | `6` | Bẫy | Kết thúc đúng cuối vòng |
| 4 | `6 3` | `6` | Bẫy | Đầu vòng mới có dư 0 |
| 5 | `3 10` | `6` | Biên | Chưa đủ một vòng |
| 6 | `1000000000000000000 1` | `0` | Biên | Chia cho 1 |
| 7 | `1000000000000000000 1000000000000000000` | `499999999999999999500000000000000000` | Biên | Tổng rất lớn |

<a id="bai-13"></a>

### Bài 13. Tiền công theo bậc

**Chủ đề:** Tổng các thương nguyên · **Mức độ:** Vừa

Tại phút i, với i từ 0 đến N, máy cộng i // k điểm. Tính tổng điểm.

**Input:** Một dòng `N k`.

**Output:** Tổng điểm sau phút N.

**Giới hạn:** 0 ≤ N ≤ 10¹⁸ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
7 3
Output:
7
```

*Giải thích:* Đến phút 7 với k = 3, điểm từng phút là 0, 0, 0, 1, 1, 1, 2, 2.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `7 3` | `7` | Cơ bản | Có bậc cuối ngắn |
| 2 | `0 1` | `0` | Biên | Chỉ có phút 0 |
| 3 | `2 5` | `0` | Biên | Chưa lên bậc |
| 4 | `3 3` | `1` | Bẫy | Mới bắt đầu bậc thứ nhất |
| 5 | `5 3` | `3` | Bẫy | Trọn bậc thứ nhất |
| 6 | `1000000000000000000 1000000000000000000` | `1` | Biên | Vừa chạm bậc |
| 7 | `1000000000000000000 1` | `500000000000000000500000000000000000` | Biên | Rất nhiều bậc |

<a id="bai-14"></a>

### Bài 14. Bạn cùng số dư

**Chủ đề:** Ghép cặp theo phần dư · **Mức độ:** Vừa

Có n thẻ số. Đếm các cặp vị trí i < j sao cho hai thẻ có cùng số dư khi chia cho k.

**Input:** Dòng 1 ghi `n k`. Dòng 2 ghi n số nguyên.

**Output:** Số cặp vị trí.

**Giới hạn:** 1 ≤ n ≤ 10⁵, 1 ≤ k ≤ 10¹⁸, −10¹⁸ ≤ giá trị thẻ ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
4 3
1 4 2 7
Output:
3
```

*Giải thích:* Trong 1, 4, 2, 7 có ba thẻ cùng dư 1 modulo 3. Chọn hai trong ba được 3 cặp.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `4 3`<br>`1 4 2 7` | `3` | Cơ bản | Một lớp có ba thẻ |
| 2 | `1 1`<br>`0` | `0` | Biên | Một thẻ |
| 3 | `3 10`<br>`1 2 3` | `0` | Biên | Mọi dư khác nhau |
| 4 | `4 1`<br>`0 -1 2 2` | `6` | Bẫy | Tất cả cùng dư |
| 5 | `4 4`<br>`-1 3 -5 0` | `3` | Bẫy | Số âm cùng lớp với số dương |
| 6 | `3 1000000000000000000`<br>`-1000000000000000000 0 1000000000000000000` | `3` | Biên | Modulo lớn nhất |
| 7 | *n = 10⁵, k = 1, mọi thẻ bằng 0* | `4999950000` | Biên | Số cặp vượt 32 bit |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 14 7`. Xem output bằng `python loi_giai_100_bai.py --output 14 7`.

<a id="bai-15"></a>

### Bài 15. Đoạn điểm thưởng

**Chủ đề:** Tổng tiền tố và phần dư · **Mức độ:** Vừa

Một bảng có n số, có thể âm. Đếm các đoạn liên tiếp không rỗng có tổng chia hết cho k. Hai đoạn khác nhau nếu khác ít nhất một đầu mút.

**Input:** Dòng 1 ghi `n k`. Dòng 2 ghi n số.

**Output:** Số đoạn thỏa mãn.

**Giới hạn:** 1 ≤ n ≤ 10⁵, 1 ≤ k ≤ 10¹⁸, −10¹⁸ ≤ mỗi số ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
3 3
1 2 3
Output:
3
```

*Giải thích:* Với 1, 2, 3 và k = 3, ba đoạn đạt là [1, 2], [3] và cả dãy.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3 3`<br>`1 2 3` | `3` | Cơ bản | Ba đoạn hợp lệ |
| 2 | `1 5`<br>`0` | `1` | Biên | Một phần tử 0 |
| 3 | `1 5`<br>`3` | `0` | Biên | Không đoạn nào |
| 4 | `4 1`<br>`1 2 3 4` | `10` | Bẫy | Mọi đoạn đều đạt |
| 5 | `3 5`<br>`-2 2 5` | `3` | Bẫy | Tổng tiền tố âm |
| 6 | `3 1000000000000000000`<br>`1000000000000000000 0 -1000000000000000000` | `6` | Biên | Tổng và modulo lớn |
| 7 | *n = 10⁵, k = 10¹⁸, dãy toàn 0* | `5000050000` | Biên | Mọi đoạn đều đạt, kể cả đoạn bắt đầu ở vị trí đầu |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 15 7`. Xem output bằng `python loi_giai_100_bai.py --output 15 7`.

---

<a id="dang-2"></a>

## Dạng 2. Chữ số và biểu diễn số

**Lý thuyết.** Chia lấy dư cho cơ số để tách chữ số cuối. Trong hệ b, nối chữ số d vào bên phải giá trị v sẽ được v × b + d. Mã có độ dài cố định có thể bắt đầu bằng 0, còn cách viết chuẩn của số nguyên thì không.

**Ví dụ nhanh.** Trong mã 007, ký tự đầu là 0. Nếu chuyển cả mã thành số nguyên 7, thông tin về hai số 0 đầu sẽ mất.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 16 | [Lời nhắn trong tổng chữ số](#bai-16) | Tổng chữ số của trị tuyệt đối | Dễ |
| 17 | [Biển số đọc ngược](#bai-17) | Đảo chữ số và giữ dấu | Dễ |
| 18 | [Chữ số ở ngăn thứ k](#bai-18) | Truy cập chữ số từ phải | Dễ |
| 19 | [Vị trí sáng nhất](#bai-19) | Chữ số lớn nhất và hòa | Dễ |
| 20 | [Kho chữ số](#bai-20) | Bảng tần số | Dễ |
| 21 | [Mã gương còn thiếu](#bai-21) | Đối xứng và độ rộng cố định | Dễ đến vừa |
| 22 | [Đuôi bình phương](#bai-22) | Chữ số cuối và lũy thừa của 10 | Dễ đến vừa |
| 23 | [Ô trống trên vé chia chín](#bai-23) | Dấu hiệu chia hết cho 9 | Dễ đến vừa |
| 24 | [Đèn báo cơ số b](#bai-24) | Đổi từ hệ thập phân | Dễ đến vừa |
| 25 | [Giải mã biển chỉ đường](#bai-25) | Đọc số trong hệ cơ số b | Vừa |
| 26 | [Xếp thẻ thành hai số](#bai-26) | Hoán vị chữ số | Vừa |
| 27 | [Máy ép tổng chữ số](#bai-27) | Lặp đến khi còn một chữ số | Vừa |
| 28 | [Đếm lần nhớ](#bai-28) | Phép cộng theo cột | Vừa |
| 29 | [Chữ số thứ k trên băng](#bai-29) | Khối các số cùng độ dài | Vừa |
| 30 | [Mực in cho một chữ số](#bai-30) | Đếm chữ số theo hàng | Vừa |

<a id="bai-16"></a>

### Bài 16. Lời nhắn trong tổng chữ số

**Chủ đề:** Tổng chữ số của trị tuyệt đối · **Mức độ:** Dễ

Máy in ghi một số nguyên x. Cộng tất cả chữ số thập phân của x. Dấu âm chỉ biểu thị dấu của số.

**Input:** Một số nguyên `x` viết chuẩn.

**Output:** Tổng chữ số.

**Giới hạn:** −10¹⁸ ≤ x ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-407
Output:
11
```

*Giải thích:* Các chữ số của −407 là 4, 0, 7, có tổng 11.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-407` | `11` | Cơ bản | Có số 0 ở giữa |
| 2 | `0` | `0` | Biên | Một chữ số 0 |
| 3 | `9` | `9` | Biên | Một chữ số lớn nhất |
| 4 | `100` | `1` | Bẫy | Nhiều số 0 cuối |
| 5 | `999999999999999999` | `162` | Bẫy | Toàn chữ số 9 |
| 6 | `-1000000000000000000` | `1` | Biên | Biên âm |
| 7 | `1000000000000000000` | `1` | Biên | Biên dương |

<a id="bai-17"></a>

### Bài 17. Biển số đọc ngược

**Chủ đề:** Đảo chữ số và giữ dấu · **Mức độ:** Dễ

Đảo thứ tự các chữ số của trị tuyệt đối của x, bỏ các số 0 thừa ở đầu kết quả rồi đặt lại dấu ban đầu.

**Input:** Một số nguyên `x` viết chuẩn.

**Output:** Số nguyên thu được.

**Giới hạn:** −10¹⁸ ≤ x ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-120
Output:
-21
```

*Giải thích:* −120 đảo phần chữ số thành 021, giá trị 21, rồi đặt lại dấu âm.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-120` | `-21` | Cơ bản | Âm và kết thúc bằng 0 |
| 2 | `0` | `0` | Biên | Giá trị 0 |
| 3 | `7` | `7` | Biên | Một chữ số |
| 4 | `1002` | `2001` | Bẫy | Giữ số 0 ở giữa |
| 5 | `1000` | `1` | Bẫy | Bỏ ba số 0 đầu kết quả |
| 6 | `-1000000000000000000` | `-1` | Biên | Biên âm |
| 7 | `1000000000000000000` | `1` | Biên | Biên dương |

<a id="bai-18"></a>

### Bài 18. Chữ số ở ngăn thứ k

**Chủ đề:** Truy cập chữ số từ phải · **Mức độ:** Dễ

Một mã S có thể bắt đầu bằng số 0. Đếm từ phải sang trái, vị trí ngoài cùng là 1. Tìm ký tự thứ k.

**Input:** Một dòng `S k`.

**Output:** Ký tự tìm được hoặc `KHONG` nếu k vượt độ dài.

**Giới hạn:** S gồm 1 đến 10⁵ chữ số, 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
00527 4
Output:
0
```

*Giải thích:* Mã 00527 có các chữ số từ phải là 7, 2, 5, 0, 0. Vị trí 4 là 0.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `00527 4` | `0` | Cơ bản | Số 0 trong mã |
| 2 | `00527 1` | `7` | Biên | Ký tự cuối |
| 3 | `00527 5` | `0` | Bẫy | Ký tự đầu |
| 4 | `00527 6` | `KHONG` | Bẫy | Vượt đúng một vị trí |
| 5 | `0 1` | `0` | Biên | Mã ngắn nhất |
| 6 | `9 1000000000000000000` | `KHONG` | Biên | k cực lớn |
| 7 | *S là 1 theo sau bởi 99.999 số 0, k = 10⁵* | `1` | Biên | Truy cập đầu mã có độ dài cực đại |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 18 7`. Xem output bằng `python loi_giai_100_bai.py --output 18 7`.

<a id="bai-19"></a>

### Bài 19. Vị trí sáng nhất

**Chủ đề:** Chữ số lớn nhất và hòa · **Mức độ:** Dễ

Mỗi chữ số của mã S biểu thị độ sáng của một bóng đèn. Tìm độ sáng lớn nhất và vị trí đầu tiên đạt mức đó, đếm từ trái và bắt đầu từ 1.

**Input:** Một dòng là mã `S`.

**Output:** Chữ số lớn nhất và vị trí của nó.

**Giới hạn:** S gồm 1 đến 10⁵ chữ số, có thể bắt đầu bằng 0.

**Ví dụ:**

```text
Input:
02919
Output:
9 3
```

*Giải thích:* Hai bóng số 3 và 5 của 02919 đều sáng mức 9. Chọn bóng số 3.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `02919` | `9 3` | Cơ bản | Có hai vị trí cùng sáng nhất |
| 2 | `0` | `0 1` | Biên | Một bóng |
| 3 | `0000` | `0 1` | Bẫy | Hòa toàn bộ |
| 4 | `987` | `9 1` | Biên | Lớn nhất ở đầu |
| 5 | `0001` | `1 4` | Biên | Lớn nhất ở cuối |
| 6 | `1112112` | `2 4` | Bẫy | Số lớn nhất không phải 9 |
| 7 | *99.999 số 0 rồi đến 9* | `9 100000` | Biên | Vị trí cực đại ở cuối |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 19 7`. Xem output bằng `python loi_giai_100_bai.py --output 19 7`.

<a id="bai-20"></a>

### Bài 20. Kho chữ số

**Chủ đề:** Bảng tần số · **Mức độ:** Dễ

Cho dải ký tự số trên một vé. Thống kê số lần xuất hiện của từng chữ số từ 0 đến 9, bao gồm cả các số 0 đầu vé.

**Input:** Một dòng là chuỗi `S`.

**Output:** Mười số theo thứ tự chữ số 0, 1, …, 9.

**Giới hạn:** 1 ≤ độ dài S ≤ 10⁵. Mỗi ký tự là chữ số thập phân.

**Ví dụ:**

```text
Input:
00120
Output:
3 1 1 0 0 0 0 0 0 0
```

*Giải thích:* 00120 có ba số 0, một số 1 và một số 2.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `00120` | `3 1 1 0 0 0 0 0 0 0` | Cơ bản | Giữ số 0 ở đầu |
| 2 | `0` | `1 0 0 0 0 0 0 0 0 0` | Biên | Vé ngắn nhất |
| 3 | `9` | `0 0 0 0 0 0 0 0 0 1` | Biên | Chỉ chữ số cuối bảng |
| 4 | `9876543210` | `1 1 1 1 1 1 1 1 1 1` | Bẫy | Thứ tự output cố định |
| 5 | `3333` | `0 0 0 4 0 0 0 0 0 0` | Bẫy | Một ký tự lặp |
| 6 | *Lặp chuỗi 0123456789 đúng 10.000 lần* | `10000 10000 10000 10000 10000 10000 10000 10000 10000 10000` | Biên | Tất cả tần số lớn bằng nhau |

Xuất nguyên văn input của test 6 bằng `python loi_giai_100_bai.py --input 20 6`. Xem output bằng `python loi_giai_100_bai.py --output 20 6`.

<a id="bai-21"></a>

### Bài 21. Mã gương còn thiếu

**Chủ đề:** Đối xứng và độ rộng cố định · **Mức độ:** Dễ đến vừa

Một mã S chứa đúng một dấu hỏi. Thay nó bằng một chữ số để toàn bộ chuỗi đọc xuôi và ngược giống nhau. Chọn chữ số nhỏ nhất nếu có nhiều cách. Số 0 đầu mã được phép.

**Input:** Một dòng là mã `S`.

**Output:** Mã hoàn chỉnh, hoặc `KHONG`.

**Giới hạn:** 1 ≤ độ dài S ≤ 10⁵. Ngoài dấu hỏi, mọi ký tự là chữ số.

**Ví dụ:**

```text
Input:
1?31
Output:
1331
```

*Giải thích:* Trong 1?31, ký tự đối diện dấu hỏi là 3 nên được 1331.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `1?31` | `1331` | Cơ bản | Gương ở giữa hai ký tự |
| 2 | `?` | `0` | Biên | Chỉ có dấu hỏi |
| 3 | `1?1` | `101` | Bẫy | Chọn nhỏ nhất tại tâm |
| 4 | `?00` | `000` | Bẫy | Giữ đủ số 0 |
| 5 | `12?4` | `KHONG` | Bẫy | Một cặp khác bị lệch |
| 6 | `45?` | `454` | Biên | Dấu hỏi ở cuối |
| 7 | `?1` | `11` | Biên | Mã chẵn ngắn nhất có cặp |
| 8 | *Chữ số 1, 99.998 số 0 rồi dấu hỏi* | *1, tiếp theo 99.998 số 0, cuối cùng là 1* | Biên | Đối xứng qua hết 100.000 vị trí |

Xuất nguyên văn input của test 8 bằng `python loi_giai_100_bai.py --input 21 8`. Xem output bằng `python loi_giai_100_bai.py --output 21 8`.

<a id="bai-22"></a>

### Bài 22. Đuôi bình phương

**Chủ đề:** Chữ số cuối và lũy thừa của 10 · **Mức độ:** Dễ đến vừa

Gọi n là số tự nhiên viết chuẩn. Hỏi cách viết thập phân của n² có kết thúc bằng toàn bộ cách viết của n hay không?

**Input:** Một số nguyên `n`.

**Output:** `YES` hoặc `NO`.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
76
Output:
YES
```

*Giải thích:* 76² = 5776 kết thúc bằng 76.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `76` | `YES` | Cơ bản | Đuôi hai chữ số |
| 2 | `0` | `YES` | Biên | Bình phương của 0 |
| 3 | `1` | `YES` | Biên | Một chữ số |
| 4 | `7` | `NO` | Cơ bản | Đuôi khác |
| 5 | `25` | `YES` | Bẫy | Phải xét đủ hai chữ số |
| 6 | `16` | `NO` | Bẫy | Chỉ chữ số cuối khớp |
| 7 | `1000000000000000000` | `NO` | Biên | Biên lớn nhất |

<a id="bai-23"></a>

### Bài 23. Ô trống trên vé chia chín

**Chủ đề:** Dấu hiệu chia hết cho 9 · **Mức độ:** Dễ đến vừa

Điền một chữ số vào dấu hỏi duy nhất của S để được số chia hết cho 9. Mã nhiều chữ số sau khi điền phải bắt đầu bằng chữ số khác 0. Các chữ số đã cho giữ nguyên.

**Input:** Một dòng `S`.

**Output:** Các chữ số điền được theo thứ tự tăng, hoặc `KHONG`.

**Giới hạn:** 1 ≤ độ dài S ≤ 10⁵. Ngoài dấu hỏi S chỉ có chữ số, kể cả số 0 đầu vào.

**Ví dụ:**

```text
Input:
1?7
Output:
1
```

*Giải thích:* Trong 1?7, tổng đã có là 8, nên phải điền 1.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `1?7` | `1` | Cơ bản | Một đáp án |
| 2 | `?` | `0 9` | Biên | Số một chữ số |
| 3 | `9?` | `0 9` | Bẫy | Hai đáp án |
| 4 | `?9` | `9` | Bẫy | Cấm 0 ở đầu |
| 5 | `?1` | `8` | Cơ bản | Điền đầu mã |
| 6 | `0?` | `KHONG` | Bẫy | Chữ số 0 cố định ở đầu |
| 7 | *99.999 chữ số 9 rồi một dấu hỏi* | `0 9` | Biên | Tổng rất lớn, có hai cách điền |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 23 7`. Xem output bằng `python loi_giai_100_bai.py --output 23 7`.

<a id="bai-24"></a>

### Bài 24. Đèn báo cơ số b

**Chủ đề:** Đổi từ hệ thập phân · **Mức độ:** Dễ đến vừa

Viết giá trị n trong hệ cơ số b. Dùng các ký tự 0–9, A–F và bỏ số 0 thừa ở đầu.

**Input:** Một dòng `n b`.

**Output:** Biểu diễn của n trong cơ số b.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸ và 2 ≤ b ≤ 16.

**Ví dụ:**

```text
Input:
254 16
Output:
FE
```

*Giải thích:* 254 = 15 × 16 + 14 nên biểu diễn thập lục phân là FE.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `254 16` | `FE` | Cơ bản | Hai chữ cái |
| 2 | `0 2` | `0` | Biên | Biểu diễn số 0 |
| 3 | `1 16` | `1` | Biên | Cơ số lớn hơn số |
| 4 | `1000000000000000000 16` | `DE0B6B3A7640000` | Bẫy | Cơ số khác 10 ở biên lớn |
| 5 | `16 16` | `10` | Bẫy | Đúng một lũy thừa |
| 6 | `31 2` | `11111` | Cơ bản | Các bit đều 1 |
| 7 | `1000000000000000000 10` | `1000000000000000000` | Biên | n lớn nhất |

<a id="bai-25"></a>

### Bài 25. Giải mã biển chỉ đường

**Chủ đề:** Đọc số trong hệ cơ số b · **Mức độ:** Vừa

Một biển ghi chuỗi S trong hệ b. Trả giá trị thập phân nếu tất cả ký tự là chữ số hợp lệ của hệ đó. 0–9, A–F lần lượt mang giá trị 0–15.

**Input:** Một dòng `b S`.

**Output:** Giá trị thập phân hoặc `KHONG`.

**Giới hạn:** 2 ≤ b ≤ 16. S dài 1 đến 32 ký tự thuộc 0–9, A–F. Cho phép số 0 đầu chuỗi.

**Ví dụ:**

```text
Input:
16 1A
Output:
26
```

*Giải thích:* 1A trong hệ 16 bằng 1 × 16 + 10 = 26.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `16 1A` | `26` | Cơ bản | Chữ số hợp lệ |
| 2 | `2 0` | `0` | Biên | Giá trị 0 |
| 3 | `2 00101` | `5` | Bẫy | Nhiều số 0 đầu |
| 4 | `10 A` | `KHONG` | Bẫy | Giá trị chữ số bằng cơ số |
| 5 | `15 E` | `14` | Bẫy | Chữ số hợp lệ lớn nhất của cơ số 15 |
| 6 | `2 210` | `KHONG` | Bẫy | Sai ngay ký tự đầu |
| 7 | `8 1708` | `KHONG` | Bẫy | Sai ở ký tự cuối |
| 8 | `16 FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF` | `340282366920938463463374607431768211455` | Biên | Giá trị lớn nhất |

<a id="bai-26"></a>

### Bài 26. Xếp thẻ thành hai số

**Chủ đề:** Hoán vị chữ số · **Mức độ:** Vừa

Dùng hết các thẻ chữ số đúng một lần để tạo số nhỏ nhất và số lớn nhất. Cấm bắt đầu bằng 0 nếu có thẻ khác 0. Nếu mọi thẻ đều là 0, in giá trị 0 cho cả hai.

**Input:** Một dòng ghi dãy thẻ dưới dạng chuỗi `S`.

**Output:** Hai số thập phân nhỏ nhất và lớn nhất.

**Giới hạn:** 1 ≤ độ dài S ≤ 200. Các thẻ mang chữ số 0–9.

**Ví dụ:**

```text
Input:
3102
Output:
1023 3210
```

*Giải thích:* Với 3102, đưa chữ số dương nhỏ nhất lên đầu được 1023. Đảo thứ tự tăng được 3210.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3102` | `1023 3210` | Cơ bản | Có bốn thẻ |
| 2 | `0` | `0 0` | Biên | Một thẻ |
| 3 | `000` | `0 0` | Bẫy | Toàn 0 |
| 4 | `0050` | `5000 5000` | Bẫy | Chỉ một chữ số khác 0 |
| 5 | `221` | `122 221` | Bẫy | Có thẻ trùng |
| 6 | `9` | `9 9` | Biên | Một thẻ khác 0 |
| 7 | *199 thẻ 0 và một thẻ 9* | *Hai số giống nhau, mỗi số là 9 theo sau bởi 199 số 0* | Biên | Chỉ có một cách xếp cho số có đúng 200 chữ số |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 26 7`. Xem output bằng `python loi_giai_100_bai.py --output 26 7`.

<a id="bai-27"></a>

### Bài 27. Máy ép tổng chữ số

**Chủ đề:** Lặp đến khi còn một chữ số · **Mức độ:** Vừa

Máy thay một số có ít nhất hai chữ số bằng tổng chữ số của nó. Đếm số lần thay cho đến khi chỉ còn một chữ số và in chữ số cuối cùng.

**Input:** Một dòng là cách viết chuẩn của số tự nhiên `S`.

**Output:** Số lần thay và chữ số cuối.

**Giới hạn:** 1 ≤ độ dài S ≤ 10⁵.

**Ví dụ:**

```text
Input:
999
Output:
2 9
```

*Giải thích:* 999 thành 27 rồi thành 9, tổng cộng hai lần thay.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `999` | `2 9` | Cơ bản | Hai lần |
| 2 | `0` | `0 0` | Biên | Số 0 |
| 3 | `8` | `0 8` | Biên | Đã có một chữ số |
| 4 | `10` | `1 1` | Bẫy | Một lần |
| 5 | `99` | `2 9` | Bẫy | Tổng đầu tiên vẫn có hai chữ số |
| 6 | `199` | `3 1` | Bẫy | Ba lần thay |
| 7 | *100.000 chữ số 9* | `2 9` | Biên | Tổng đầu tiên bằng 900.000 |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 27 7`. Xem output bằng `python loi_giai_100_bai.py --output 27 7`.

<a id="bai-28"></a>

### Bài 28. Đếm lần nhớ

**Chủ đề:** Phép cộng theo cột · **Mức độ:** Vừa

Cộng hai chuỗi chữ số A và B từ phải sang trái. Đếm số cột phát sinh một lần nhớ sang cột bên trái, kể cả lần nhớ phát sinh ở cột cao nhất.

**Input:** Một dòng `A B`.

**Output:** Số lần phát sinh nhớ.

**Giới hạn:** Mỗi chuỗi dài 1 đến 10⁵ chữ số. Cho phép các số 0 ở đầu.

**Ví dụ:**

```text
Input:
95 7
Output:
2
```

*Giải thích:* 95 + 7 có nhớ ở hàng đơn vị và hàng chục, nên có 2 lần nhớ.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `95 7` | `2` | Cơ bản | Nhớ lan sang cột cao nhất |
| 2 | `0 0` | `0` | Biên | Hai số 0 |
| 3 | `123 456` | `0` | Cơ bản | Không nhớ |
| 4 | `5 5` | `1` | Biên | Đúng ngưỡng 10 |
| 5 | `9999 1` | `4` | Bẫy | Chuỗi nhớ liên tiếp |
| 6 | `0909 0101` | `2` | Bẫy | Nhớ ngắt quãng và có 0 đầu |
| 7 | `1 99` | `2` | Bẫy | Số thứ hai dài hơn |
| 8 | *A gồm 100.000 số 9, B gồm 99.999 số 0 rồi đến 1* | `100000` | Biên | Nhớ lan hết hai chuỗi dài nhất |

Xuất nguyên văn input của test 8 bằng `python loi_giai_100_bai.py --input 28 8`. Xem output bằng `python loi_giai_100_bai.py --output 28 8`.

<a id="bai-29"></a>

### Bài 29. Chữ số thứ k trên băng

**Chủ đề:** Khối các số cùng độ dài · **Mức độ:** Vừa

Ghép các số 1, 2, 3, … liên tiếp thành băng 123456789101112… Tìm chữ số thứ k, vị trí đầu là 1.

**Input:** Một số nguyên `k`.

**Output:** Một chữ số.

**Giới hạn:** 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
11
Output:
0
```

*Giải thích:* Chín vị trí đầu là 1 đến 9. Vị trí 11 là chữ số 0 trong số 10.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `11` | `0` | Cơ bản | Trong số 10 |
| 2 | `1` | `1` | Biên | Vị trí đầu |
| 3 | `9` | `9` | Bẫy | Cuối khối một chữ số |
| 4 | `10` | `1` | Bẫy | Đầu khối hai chữ số |
| 5 | `189` | `9` | Bẫy | Cuối số 99 |
| 6 | `190` | `1` | Bẫy | Đầu số 100 |
| 7 | `192` | `0` | Bẫy | Cuối số 100 |
| 8 | `1000000000000000000` | `3` | Biên | Vị trí lớn nhất |

<a id="bai-30"></a>

### Bài 30. Mực in cho một chữ số

**Chủ đề:** Đếm chữ số theo hàng · **Mức độ:** Vừa

In số trang từ 1 đến N theo dạng thập phân chuẩn. Riêng chữ số d xuất hiện tổng cộng bao nhiêu lần?

**Input:** Một dòng `N d`.

**Output:** Tổng số lần xuất hiện của d.

**Giới hạn:** 0 ≤ N ≤ 10¹⁸ và 0 ≤ d ≤ 9. N = 0 nghĩa là chưa in trang nào.

**Ví dụ:**

```text
Input:
13 1
Output:
6
```

*Giải thích:* Từ 1 đến 13, các trang có chữ số 1 là 1, 10, 11, 12 và 13. Trang 11 dùng hai chữ số 1.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `13 1` | `6` | Cơ bản | Một trang có hai chữ số 1 |
| 2 | `0 0` | `0` | Biên | Không in trang |
| 3 | `9 0` | `0` | Bẫy | Không có số 0 đứng đầu |
| 4 | `10 0` | `1` | Bẫy | Số 0 đầu tiên |
| 5 | `100 0` | `11` | Bẫy | Hai số 0 trong 100 |
| 6 | `99 9` | `20` | Bẫy | Chữ số cực đại |
| 7 | `1000000000000000000 1` | `1800000000000000001` | Biên | Đếm tới lũy thừa 10 lớn nhất |
| 8 | `1000000000000000000 0` | `1688888888888888907` | Biên | Chữ số 0 ở biên lớn |

---

<a id="dang-3"></a>

## Dạng 3. Ước số và số chính phương

**Lý thuyết.** Nếu n chia hết cho d, hai ước d và n // d tạo thành một cặp. Chỉ cần xét d đến căn bậc hai của n. Khi d × d = n, cặp này chỉ có một giá trị. Dùng isqrt để lấy phần nguyên của căn bậc hai một cách chính xác.

**Ví dụ nhanh.** 36 có năm cặp ước (1, 36), (2, 18), (3, 12), (4, 9), (6, 6). Cặp cuối chỉ thêm một ước nên tổng cộng có 9 ước.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 31 | [Tem chính phương](#bai-31) | Kiểm tra căn nguyên | Dễ |
| 32 | [Thêm gạch để mở rộng](#bai-32) | Bình phương kế tiếp | Dễ |
| 33 | [Khóa có bao nhiêu chìa](#bai-33) | Đếm ước dương | Dễ |
| 34 | [Quà từ các ước nhỏ](#bai-34) | Tổng ước thực sự | Dễ |
| 35 | [Khung vườn ít rào nhất](#bai-35) | Cặp ước gần nhau | Dễ |
| 36 | [Chiếc chìa thứ k](#bai-36) | Xếp ước từ nhỏ tới lớn | Dễ đến vừa |
| 37 | [Ô vuông trên trục số](#bai-37) | Đếm chính phương trên đoạn có dấu | Dễ đến vừa |
| 38 | [Đôi bạn ước số](#bai-38) | Tổng ước thực sự của hai số | Dễ đến vừa |
| 39 | [Gian hàng gần vuông](#bai-39) | Đếm cặp ước có điều kiện | Dễ đến vừa |
| 40 | [Tổng tiền thưởng ô vuông](#bai-40) | Tổng chính phương trong đoạn | Vừa |
| 41 | [Gạch vuông theo lô](#bai-41) | Căn là bội của k | Vừa |
| 42 | [Hiệu hai hình vuông](#bai-42) | Ghép ước cùng tính chẵn lẻ | Vừa |
| 43 | [Sổ thống kê ước](#bai-43) | Gom các thương bằng nhau | Vừa |
| 44 | [Hai ô vuông ghép điểm](#bai-44) | Tổng của hai bình phương | Vừa |

<a id="bai-31"></a>

### Bài 31. Tem chính phương

**Chủ đề:** Kiểm tra căn nguyên · **Mức độ:** Dễ

Tem mang số nguyên x. Tem đạt nếu x là bình phương của một số nguyên, kể cả 0.

**Input:** Một số nguyên `x`.

**Output:** `YES` nếu đạt, ngược lại in `NO`.

**Giới hạn:** −10¹⁸ ≤ x ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
49
Output:
YES
```

*Giải thích:* 49 = 7² nên tem đạt.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `49` | `YES` | Cơ bản | Bình phương dương |
| 2 | `0` | `YES` | Biên | Bình phương của 0 |
| 3 | `1` | `YES` | Biên | Bình phương của 1 |
| 4 | `-1` | `NO` | Bẫy | Số âm |
| 5 | `50` | `NO` | Cơ bản | Ngay sau bình phương |
| 6 | `999999999999999999` | `NO` | Bẫy | Ngay dưới 10¹⁸ |
| 7 | `1000000000000000000` | `YES` | Biên | Biên dương |
| 8 | `-1000000000000000000` | `NO` | Biên | Biên âm |

<a id="bai-32"></a>

### Bài 32. Thêm gạch để mở rộng

**Chủ đề:** Bình phương kế tiếp · **Mức độ:** Dễ

Kho có n viên gạch. Phải mua thêm ít nhất một viên, sau đó dùng hết để xếp thành hình vuông. Tính số viên mua ít nhất.

**Input:** Một số nguyên `n`.

**Output:** Số viên cần mua.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
16
Output:
9
```

*Giải thích:* 16 đã là 4² nhưng vẫn phải mua thêm, nên lên 5² và mua 9 viên.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `16` | `9` | Cơ bản | Đã là chính phương |
| 2 | `0` | `1` | Biên | Kho trống |
| 3 | `1` | `3` | Biên | Từ hình 1 × 1 |
| 4 | `15` | `1` | Bẫy | Sát dưới chính phương |
| 5 | `17` | `8` | Bẫy | Sát trên chính phương |
| 6 | `999999999999999999` | `1` | Bẫy | Căn lớn sát số nguyên |
| 7 | `1000000000000000000` | `2000000001` | Biên | Biên trên |

<a id="bai-33"></a>

### Bài 33. Khóa có bao nhiêu chìa

**Chủ đề:** Đếm ước dương · **Mức độ:** Dễ

Chìa số d mở được khóa số n khi d là ước dương của n. Đếm số chìa mở được khóa.

**Input:** Một số nguyên `n`.

**Output:** Số ước dương của n.

**Giới hạn:** 1 ≤ n ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
18
Output:
6
```

*Giải thích:* 18 có các ước 1, 2, 3, 6, 9 và 18.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `18` | `6` | Cơ bản | Các cặp ước phân biệt |
| 2 | `1` | `1` | Biên | Một ước |
| 3 | `2` | `2` | Biên | Nguyên tố nhỏ nhất |
| 4 | `36` | `9` | Bẫy | Cặp căn trùng |
| 5 | `97` | `2` | Cơ bản | Số nguyên tố |
| 6 | `10000000000` | `121` | Biên | 2¹⁰ × 5¹⁰ |

<a id="bai-34"></a>

### Bài 34. Quà từ các ước nhỏ

**Chủ đề:** Tổng ước thực sự · **Mức độ:** Dễ

Mỗi ước dương d nhỏ hơn n tặng d điểm. Hỏi nhận được bao nhiêu điểm?

**Input:** Một số nguyên `n`.

**Output:** Tổng các ước dương nhỏ hơn n, tổng rỗng bằng 0.

**Giới hạn:** 1 ≤ n ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
12
Output:
16
```

*Giải thích:* Các ước nhỏ hơn 12 là 1, 2, 3, 4, 6, cho 16 điểm.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12` | `16` | Cơ bản | Có nhiều ước |
| 2 | `1` | `0` | Biên | Tập rỗng |
| 3 | `13` | `1` | Cơ bản | Số nguyên tố |
| 4 | `6` | `6` | Bẫy | Tổng bằng n |
| 5 | `16` | `15` | Bẫy | Giữ đúng một lần ước 4 |
| 6 | `10000000000` | `14987792457` | Biên | Nhiều ước ở biên |

<a id="bai-35"></a>

### Bài 35. Khung vườn ít rào nhất

**Chủ đề:** Cặp ước gần nhau · **Mức độ:** Dễ

Một vườn chữ nhật có diện tích n, hai cạnh đều là số nguyên dương. Tìm hai cạnh để chu vi nhỏ nhất.

**Input:** Một số nguyên `n`.

**Output:** Cạnh ngắn, cạnh dài và chu vi.

**Giới hạn:** 1 ≤ n ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
30
Output:
5 6 22
```

*Giải thích:* Diện tích 30 có cặp cạnh 5 và 6 gần nhau nhất, chu vi 22.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `30` | `5 6 22` | Cơ bản | Cặp cạnh gần nhau |
| 2 | `1` | `1 1 4` | Biên | Vườn nhỏ nhất |
| 3 | `13` | `1 13 28` | Bẫy | Diện tích nguyên tố |
| 4 | `36` | `6 6 24` | Bẫy | Vườn vuông |
| 5 | `32` | `4 8 24` | Cơ bản | Phải lùi khỏi căn |
| 6 | `10000000000` | `100000 100000 400000` | Biên | Diện tích lớn nhất |

<a id="bai-36"></a>

### Bài 36. Chiếc chìa thứ k

**Chủ đề:** Xếp ước từ nhỏ tới lớn · **Mức độ:** Dễ đến vừa

Sắp các ước dương của n theo thứ tự tăng. Hãy tìm ước thứ k, vị trí đầu là 1.

**Input:** Một dòng `n k`.

**Output:** Ước thứ k hoặc `-1` nếu thiếu.

**Giới hạn:** 1 ≤ n ≤ 10¹⁰ và 1 ≤ k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
18 4
Output:
6
```

*Giải thích:* Các ước của 18 là 1, 2, 3, 6, 9, 18. Ước thứ tư là 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `18 4` | `6` | Cơ bản | Chọn từ nửa lớn |
| 2 | `1 1` | `1` | Biên | Ước duy nhất |
| 3 | `1 2` | `-1` | Biên | Vượt một vị trí |
| 4 | `36 5` | `6` | Bẫy | Căn ở chính giữa |
| 5 | `36 6` | `9` | Bẫy | Không lặp căn |
| 6 | `97 2` | `97` | Biên | Ước cuối |
| 7 | `10000000000 121` | `10000000000` | Biên | Ước cuối của n lớn nhất |
| 8 | `17 1000000000000000000` | `-1` | Biên | k cực lớn |

<a id="bai-37"></a>

### Bài 37. Ô vuông trên trục số

**Chủ đề:** Đếm chính phương trên đoạn có dấu · **Mức độ:** Dễ đến vừa

Đếm các giá trị chính phương khác nhau trong [L, R]. Tính cả 0² nếu đoạn chứa 0.

**Input:** Một dòng `L R`.

**Output:** Số giá trị tìm được.

**Giới hạn:** −10¹⁸ ≤ L ≤ R ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-3 10
Output:
4
```

*Giải thích:* Trong [−3, 10] có 0, 1, 4, 9.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-3 10` | `4` | Cơ bản | Qua 0 |
| 2 | `-9 -1` | `0` | Biên | Toàn âm |
| 3 | `0 0` | `1` | Biên | Chỉ có 0 |
| 4 | `2 3` | `0` | Bẫy | Hai chính phương kề ngoài đoạn |
| 5 | `4 9` | `2` | Bẫy | Hai biên đều vuông |
| 6 | `999999999999999999 1000000000000000000` | `1` | Bẫy | Sát biên lớn |
| 7 | `-1000000000000000000 1000000000000000000` | `1000000001` | Biên | Đoạn rộng nhất |

<a id="bai-38"></a>

### Bài 38. Đôi bạn ước số

**Chủ đề:** Tổng ước thực sự của hai số · **Mức độ:** Dễ đến vừa

Hai số nguyên dương khác nhau a và b là bạn nếu tổng các ước dương nhỏ hơn a bằng b, đồng thời tổng các ước dương nhỏ hơn b bằng a. Kiểm tra hai số đã cho.

**Input:** Một dòng `a b`.

**Output:** `YES` hoặc `NO`.

**Giới hạn:** 1 ≤ a, b ≤ 10⁸.

**Ví dụ:**

```text
Input:
220 284
Output:
YES
```

*Giải thích:* Các ước thực sự của 220 có tổng 284 và các ước thực sự của 284 có tổng 220.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `220 284` | `YES` | Cơ bản | Đôi bạn nhỏ |
| 2 | `284 220` | `YES` | Bẫy | Đổi thứ tự |
| 3 | `6 6` | `NO` | Bẫy | Một số hoàn hảo lặp lại |
| 4 | `12 16` | `NO` | Bẫy | Chỉ đúng một chiều |
| 5 | `1 2` | `NO` | Biên | Tổng rỗng |
| 6 | `100000000 100000000` | `NO` | Biên | Hai biên trên bằng nhau |
| 7 | `1184 1210` | `YES` | Cơ bản | Đôi bạn khác |

<a id="bai-39"></a>

### Bài 39. Gian hàng gần vuông

**Chủ đề:** Đếm cặp ước có điều kiện · **Mức độ:** Dễ đến vừa

Gian hàng diện tích n có kích thước nguyên dương a ≤ b. Đếm số thiết kế có b − a ≤ k. Đổi hướng gian hàng vẫn tính cùng một thiết kế.

**Input:** Một dòng `n k`.

**Output:** Số thiết kế.

**Giới hạn:** 1 ≤ n ≤ 10¹⁰ và 0 ≤ k ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
36 5
Output:
2
```

*Giải thích:* Diện tích 36 và k = 5 nhận hai thiết kế (4, 9), (6, 6).

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `36 5` | `2` | Cơ bản | Hai thiết kế |
| 2 | `36 0` | `1` | Bẫy | Chỉ hình vuông |
| 3 | `35 0` | `0` | Biên | Không có hình vuông |
| 4 | `1 0` | `1` | Biên | Hai cạnh đều 1 |
| 5 | `13 12` | `1` | Bẫy | Bằng đúng ngưỡng |
| 6 | `13 11` | `0` | Bẫy | Thiếu một đơn vị |
| 7 | `10000000000 10000000000` | `61` | Biên | Mọi cặp của chính phương lớn |

<a id="bai-40"></a>

### Bài 40. Tổng tiền thưởng ô vuông

**Chủ đề:** Tổng chính phương trong đoạn · **Mức độ:** Vừa

Mỗi số chính phương trong [L, R] mang số điểm bằng giá trị của nó. Tính tổng điểm.

**Input:** Một dòng `L R`.

**Output:** Tổng các giá trị chính phương trong đoạn.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
3 17
Output:
29
```

*Giải thích:* Trong [3, 17] có 4, 9, 16, tổng là 29.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3 17` | `29` | Cơ bản | Ba số chính phương |
| 2 | `0 0` | `0` | Biên | Chỉ có 0 |
| 3 | `2 3` | `0` | Biên | Tập rỗng |
| 4 | `9 9` | `9` | Bẫy | Một chính phương |
| 5 | `10 15` | `0` | Bẫy | Hai đầu sát chính phương |
| 6 | `1 1000000000000000000` | `333333333833333333500000000` | Biên | Tổng rất lớn |

<a id="bai-41"></a>

### Bài 41. Gạch vuông theo lô

**Chủ đề:** Căn là bội của k · **Mức độ:** Vừa

Xưởng chỉ làm gạch vuông có cạnh nguyên dương chia hết cho k. Đếm số diện tích khác nhau nằm trong [L, R].

**Input:** Một dòng `L R k`.

**Output:** Số diện tích hợp lệ.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10¹⁸ và 1 ≤ k ≤ 10⁹.

**Ví dụ:**

```text
Input:
4 64 2
Output:
4
```

*Giải thích:* Trong [4, 64], các cạnh chẵn là 2, 4, 6, 8 nên có bốn diện tích.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `4 64 2` | `4` | Cơ bản | Cả hai biên đều nhận |
| 2 | `0 0 1` | `0` | Biên | Cấm cạnh 0 |
| 3 | `1 1 1` | `1` | Biên | Viên nhỏ nhất |
| 4 | `5 15 2` | `0` | Bẫy | Không có cạnh phù hợp |
| 5 | `9 36 3` | `2` | Bẫy | Hai diện tích kề trong họ |
| 6 | `1 1000000000000000000 1000000000` | `1` | Biên | Cạnh đúng bằng k lớn nhất |
| 7 | `0 1000000000000000000 1` | `1000000000` | Biên | Nhiều diện tích |

<a id="bai-42"></a>

### Bài 42. Hiệu hai hình vuông

**Chủ đề:** Ghép ước cùng tính chẵn lẻ · **Mức độ:** Vừa

Đếm các cặp số nguyên x > y ≥ 0 sao cho x² − y² = n. Cặp có y = 0 được chấp nhận.

**Input:** Một số nguyên `n`.

**Output:** Số cặp (x, y).

**Giới hạn:** 1 ≤ n ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
15
Output:
2
```

*Giải thích:* 15 = 4² − 1² = 8² − 7² nên có hai cách.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `15` | `2` | Cơ bản | Hai nghiệm |
| 2 | `1` | `1` | Biên | Nghiệm (1, 0) |
| 3 | `2` | `0` | Bẫy | Khác tính chẵn lẻ |
| 4 | `4` | `1` | Bẫy | Chỉ cặp (2, 0) |
| 5 | `9` | `2` | Bẫy | Có cả nghiệm y bằng 0 |
| 6 | `24` | `2` | Cơ bản | Hai ước đều chẵn |
| 7 | `10000000000` | `50` | Biên | Nhiều cặp ước |

<a id="bai-43"></a>

### Bài 43. Sổ thống kê ước

**Chủ đề:** Gom các thương bằng nhau · **Mức độ:** Vừa

Với từng số từ 1 đến N, ghi số lượng ước dương của nó. Tính tổng của cả cuốn sổ.

**Input:** Một số nguyên `N`.

**Output:** Tổng số lượt ghi ước.

**Giới hạn:** 1 ≤ N ≤ 10⁸.

**Ví dụ:**

```text
Input:
5
Output:
10
```

*Giải thích:* Từ 1 đến 5, các số lượng ước là 1, 2, 2, 3, 2, tổng bằng 10.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `5` | `10` | Cơ bản | Tổng từ 1 đến 5 |
| 2 | `1` | `1` | Biên | Sổ chỉ có một số |
| 3 | `2` | `3` | Biên | Hai số đầu |
| 4 | `9` | `23` | Bẫy | Mốc chính phương |
| 5 | `10` | `27` | Cơ bản | Vượt chính phương |
| 6 | `100` | `482` | Bẫy | Nhiều nhóm thương |
| 7 | `100000000` | `1857511568` | Biên | N lớn nhất |

<a id="bai-44"></a>

### Bài 44. Hai ô vuông ghép điểm

**Chủ đề:** Tổng của hai bình phương · **Mức độ:** Vừa

Đếm các cặp số nguyên 0 ≤ a ≤ b sao cho a² + b² = n. Đổi thứ tự hai số vẫn tính cùng một cặp.

**Input:** Một số nguyên `n`.

**Output:** Số cách.

**Giới hạn:** 0 ≤ n ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
25
Output:
2
```

*Giải thích:* 25 có hai biểu diễn (0, 5) và (3, 4).

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `25` | `2` | Cơ bản | Có nghiệm dùng 0 |
| 2 | `0` | `1` | Biên | Cặp (0, 0) |
| 3 | `2` | `1` | Bẫy | Hai số bằng nhau |
| 4 | `3` | `0` | Biên | Không có nghiệm |
| 5 | `5` | `1` | Bẫy | Không đếm cặp đảo |
| 6 | `65` | `2` | Cơ bản | Hai nghiệm đều dương |
| 7 | `10000000000` | `6` | Biên | N lớn nhất |

---

<a id="dang-4"></a>

## Dạng 4. Số nguyên tố và sàng Eratosthenes

**Lý thuyết.** Số nguyên tố có đúng hai ước dương. Muốn kiểm tra một số, chỉ cần thử ước tới căn bậc hai. Khi cần xét nhiều số đến cùng giới hạn, dùng một bảng sàng và gạch bội của mỗi số nguyên tố p bắt đầu từ p².

**Ví dụ nhanh.** Khi sàng tới 30, các bội 10, 15, 20 của 5 đã bị gạch bởi 2 hoặc 3. Bắt đầu gạch từ 5² vẫn loại được tất cả hợp số.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 45 | [Khóa nguyên tố](#bai-45) | Thử ước đến căn bậc hai | Dễ |
| 46 | [Chuyến tàu nguyên tố kế tiếp](#bai-46) | Tìm nguyên tố lớn hơn mốc | Dễ |
| 47 | [Bản đồ đèn nguyên tố](#bai-47) | Sàng và đếm | Dễ |
| 48 | [Quỹ học bổng nguyên tố](#bai-48) | Tổng số nguyên tố trong đoạn | Dễ |
| 49 | [Huy hiệu nguyên tố thứ k](#bai-49) | Thứ hạng trong sàng | Dễ |
| 50 | [Thẻ có dấu nguyên tố](#bai-50) | Sàng cho một dãy có lặp | Dễ đến vừa |
| 51 | [Cặp đèn song sinh](#bai-51) | Hai nguyên tố cách nhau 2 | Dễ đến vừa |
| 52 | [Hai số hạng nguyên tố](#bai-52) | Phân tách một tổng | Dễ đến vừa |
| 53 | [Gương trong đoạn nguyên tố](#bai-53) | Giao của hai tính chất | Dễ đến vừa |
| 54 | [Khoảng lặng giữa hai đèn](#bai-54) | Khoảng cách giữa nguyên tố liên tiếp | Vừa |
| 55 | [Nhiều cửa sổ quan sát](#bai-55) | Sàng và tổng tiền tố | Vừa |
| 56 | [Số nguyên tố rụng đuôi](#bai-56) | Kiểm tra các tiền tố thập phân | Vừa |
| 57 | [Tổng nguyên tố liên tiếp](#bai-57) | Cửa sổ trên danh sách nguyên tố | Vừa |
| 58 | [Trạm gác trên đoạn xa](#bai-58) | Sàng phân đoạn | Vừa |

<a id="bai-45"></a>

### Bài 45. Khóa nguyên tố

**Chủ đề:** Thử ước đến căn bậc hai · **Mức độ:** Dễ

Khóa mở khi số x có đúng hai ước dương và x > 1. Hãy xác định khóa có mở hay không.

**Input:** Một số nguyên `x`.

**Output:** `YES` nếu x là số nguyên tố, ngược lại in `NO`.

**Giới hạn:** −10¹⁰ ≤ x ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
29
Output:
YES
```

*Giải thích:* 29 không có ước nào trong các số từ 2 đến 5 nên là số nguyên tố.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `29` | `YES` | Cơ bản | Số nguyên tố lẻ |
| 2 | `-10000000000` | `NO` | Biên | Biên âm |
| 3 | `0` | `NO` | Biên | Số 0 |
| 4 | `1` | `NO` | Biên | Một ước dương |
| 5 | `2` | `YES` | Bẫy | Số nguyên tố chẵn |
| 6 | `4` | `NO` | Cơ bản | Hợp số chẵn |
| 7 | `49` | `NO` | Bẫy | Ước đúng tại căn |
| 8 | `9999999967` | `YES` | Bẫy | Nguyên tố sát biên trên |
| 9 | `9998200081` | `NO` | Bẫy | Bình phương của 99991 |
| 10 | `10000000000` | `NO` | Biên | Biên trên |

<a id="bai-46"></a>

### Bài 46. Chuyến tàu nguyên tố kế tiếp

**Chủ đề:** Tìm nguyên tố lớn hơn mốc · **Mức độ:** Dễ

Các chuyến tàu mang số hiệu nguyên tố. Sau mốc n, số hiệu nguyên tố nhỏ nhất có thể gặp là bao nhiêu?

**Input:** Một số nguyên `n`.

**Output:** Số hiệu cần tìm.

**Giới hạn:** 0 ≤ n ≤ 10⁶. Đáp án có thể lớn hơn 10⁶.

**Ví dụ:**

```text
Input:
7
Output:
11
```

*Giải thích:* Sau mốc 7, ba số 8, 9, 10 đều là hợp số, nên chọn 11.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `7` | `11` | Cơ bản | Phải bỏ ba hợp số |
| 2 | `0` | `2` | Biên | Mốc thấp nhất |
| 3 | `1` | `2` | Biên | Ngay trước 2 |
| 4 | `2` | `3` | Bẫy | Phải lớn hơn hẳn |
| 5 | `10` | `11` | Cơ bản | Kế tiếp là nguyên tố |
| 6 | `1000000` | `1000003` | Biên | Vượt giới hạn input |

<a id="bai-47"></a>

### Bài 47. Bản đồ đèn nguyên tố

**Chủ đề:** Sàng và đếm · **Mức độ:** Dễ

Đèn được đánh số từ 0 đến N. Chỉ đèn mang số nguyên tố sáng. Hãy đếm số đèn sáng bằng sàng Eratosthenes.

**Input:** Một số nguyên `N`.

**Output:** Số đèn sáng.

**Giới hạn:** 0 ≤ N ≤ 10⁶.

**Ví dụ:**

```text
Input:
10
Output:
4
```

*Giải thích:* Đến 10 có bốn đèn sáng mang số 2, 3, 5, 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10` | `4` | Cơ bản | Có bốn đèn |
| 2 | `0` | `0` | Biên | Bảng chỉ có số 0 |
| 3 | `1` | `0` | Biên | Hai số đầu không sáng |
| 4 | `2` | `1` | Biên | Số nguyên tố đầu tiên |
| 5 | `49` | `15` | Bẫy | Số cuối là bình phương nguyên tố |
| 6 | `1000000` | `78498` | Biên | Sàng tới biên |

<a id="bai-48"></a>

### Bài 48. Quỹ học bổng nguyên tố

**Chủ đề:** Tổng số nguyên tố trong đoạn · **Mức độ:** Dễ

Mỗi số nguyên tố p trong [L, R] đóng góp p đồng vào quỹ. Tính số tiền quỹ nhận được.

**Input:** Một dòng `L R`.

**Output:** Tổng tiền, bằng 0 nếu đoạn rỗng nguyên tố.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10⁶.

**Ví dụ:**

```text
Input:
4 11
Output:
23
```

*Giải thích:* Trong [4, 11] có 5, 7, 11, tổng 23.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `4 11` | `23` | Cơ bản | Nhiều nguyên tố |
| 2 | `0 1` | `0` | Biên | Dưới 2 |
| 3 | `2 2` | `2` | Biên | Một điểm nguyên tố |
| 4 | `8 10` | `0` | Bẫy | Khoảng trống nguyên tố |
| 5 | `11 13` | `24` | Bẫy | Hai biên nguyên tố |
| 6 | `0 1000000` | `37550402023` | Biên | Tổng vượt 32 bit |

<a id="bai-49"></a>

### Bài 49. Huy hiệu nguyên tố thứ k

**Chủ đề:** Thứ hạng trong sàng · **Mức độ:** Dễ

Xếp các số nguyên tố không vượt N theo thứ tự tăng. Bạn đứng hạng k, bắt đầu từ 1. Bạn nhận huy hiệu mang số nào?

**Input:** Một dòng `N k`.

**Output:** Giá trị thứ k, hoặc `-1` nếu danh sách quá ngắn.

**Giới hạn:** 0 ≤ N ≤ 10⁶ và 1 ≤ k ≤ 10⁹.

**Ví dụ:**

```text
Input:
12 4
Output:
7
```

*Giải thích:* Dãy đến 12 là 2, 3, 5, 7, 11. Hạng 4 mang số 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12 4` | `7` | Cơ bản | Hạng giữa |
| 2 | `0 1` | `-1` | Biên | Danh sách rỗng |
| 3 | `2 1` | `2` | Biên | Hạng đầu |
| 4 | `11 5` | `11` | Bẫy | Hạng cuối đúng tại N |
| 5 | `11 6` | `-1` | Bẫy | Thiếu đúng một hạng |
| 6 | `1000000 78498` | `999983` | Biên | Hạng cuối của sàng lớn |
| 7 | `1000000 1000000000` | `-1` | Biên | k cực lớn |

<a id="bai-50"></a>

### Bài 50. Thẻ có dấu nguyên tố

**Chủ đề:** Sàng cho một dãy có lặp · **Mức độ:** Dễ đến vừa

Trên bàn có n thẻ số. Tính số thẻ mang số nguyên tố và số giá trị nguyên tố khác nhau trên các thẻ đó.

**Input:** Dòng 1 ghi `n`. Dòng 2 ghi n số nguyên.

**Output:** Số thẻ nguyên tố rồi đến số giá trị nguyên tố phân biệt.

**Giới hạn:** 1 ≤ n ≤ 10⁵. Giá trị thẻ từ 0 đến 10⁶.

**Ví dụ:**

```text
Input:
5
2 4 2 5 1
Output:
3 2
```

*Giải thích:* Trong 2, 4, 2, 5, 1 có ba thẻ nguyên tố nhưng chỉ có hai giá trị là 2 và 5.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `5`<br>`2 4 2 5 1` | `3 2` | Cơ bản | Có số trùng |
| 2 | `1`<br>`0` | `0 0` | Biên | Bảng sàng nhỏ nhất |
| 3 | `1`<br>`2` | `1 1` | Biên | Một thẻ hợp lệ |
| 4 | `4`<br>`7 7 7 7` | `4 1` | Bẫy | Tất cả cùng giá trị nguyên tố |
| 5 | `4`<br>`0 1 4 1000000` | `0 0` | Biên | Không có thẻ đạt |
| 6 | `3`<br>`999983 2 999983` | `3 2` | Bẫy | Giá trị lớn xuất hiện hai lần |
| 7 | *50.000 lần lặp cặp 999983 và 1000000* | `50000 1` | Biên | Sàng một lần và phân biệt số thẻ với số giá trị |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 50 7`. Xem output bằng `python loi_giai_100_bai.py --output 50 7`.

<a id="bai-51"></a>

### Bài 51. Cặp đèn song sinh

**Chủ đề:** Hai nguyên tố cách nhau 2 · **Mức độ:** Dễ đến vừa

Đếm số cặp (p, p + 2) mà cả hai là số nguyên tố và đều thuộc [L, R]. Một số có thể tham gia nhiều cặp.

**Input:** Một dòng `L R`.

**Output:** Số cặp song sinh.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10⁶.

**Ví dụ:**

```text
Input:
3 7
Output:
2
```

*Giải thích:* [3, 7] chứa (3, 5) và (5, 7), dù hai cặp cùng dùng số 5.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3 7` | `2` | Cơ bản | Hai cặp có thể giao nhau |
| 2 | `0 2` | `0` | Biên | Chưa có cặp đầu tiên |
| 3 | `5 5` | `0` | Biên | Một điểm |
| 4 | `4 6` | `0` | Bẫy | Không lấy thành viên ngoài đoạn |
| 5 | `11 13` | `1` | Bẫy | Đúng hai đầu mút |
| 6 | `0 1000000` | `8169` | Biên | Toàn bộ sàng lớn |

<a id="bai-52"></a>

### Bài 52. Hai số hạng nguyên tố

**Chủ đề:** Phân tách một tổng · **Mức độ:** Dễ đến vừa

Viết N = p + q với p, q nguyên tố và p ≤ q. Chọn cặp có q − p nhỏ nhất. Cho phép p = q.

**Input:** Một số nguyên `N`.

**Output:** In `p q`, hoặc `KHONG` nếu không có cách.

**Giới hạn:** 0 ≤ N ≤ 10⁶.

**Ví dụ:**

```text
Input:
26
Output:
13 13
```

*Giải thích:* 26 = 13 + 13 nên chênh lệch nhỏ nhất bằng 0.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `26` | `13 13` | Cơ bản | Chọn hai số bằng nhau |
| 2 | `0` | `KHONG` | Biên | Tổng nhỏ nhất |
| 3 | `3` | `KHONG` | Biên | Nhỏ hơn tổng nhỏ nhất |
| 4 | `4` | `2 2` | Biên | Hai số 2 |
| 5 | `11` | `KHONG` | Bẫy | Tổng lẻ không có cặp |
| 6 | `9` | `2 7` | Bẫy | Tổng lẻ có cặp |
| 7 | `24` | `11 13` | Bẫy | Có nhiều cặp, chọn gần nhất |
| 8 | `1000000` | `499943 500057` | Biên | Tổng lớn nhất |

<a id="bai-53"></a>

### Bài 53. Gương trong đoạn nguyên tố

**Chủ đề:** Giao của hai tính chất · **Mức độ:** Dễ đến vừa

Một biển số đặc biệt vừa là số nguyên tố vừa đối xứng khi viết thập phân chuẩn. Tìm số biển và biển lớn nhất trong [L, R].

**Input:** Một dòng `L R`.

**Output:** Số lượng và giá trị lớn nhất, in `0 -1` nếu không có.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10⁶.

**Ví dụ:**

```text
Input:
10 150
Output:
3 131
```

*Giải thích:* Trong [10, 150] có 11, 101 và 131.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10 150` | `3 131` | Cơ bản | Hai độ dài số |
| 2 | `0 1` | `0 -1` | Biên | Dưới 2 |
| 3 | `2 2` | `1 2` | Biên | Một số vừa đủ |
| 4 | `12 100` | `0 -1` | Bẫy | Có số nguyên tố nhưng không có gương |
| 5 | `101 101` | `1 101` | Bẫy | Hai biên trùng |
| 6 | `0 1000000` | `113 98689` | Biên | Toàn miền |

<a id="bai-54"></a>

### Bài 54. Khoảng lặng giữa hai đèn

**Chủ đề:** Khoảng cách giữa nguyên tố liên tiếp · **Mức độ:** Vừa

Xét danh sách nguyên tố nằm trong [L, R]. Tìm hai phần tử liên tiếp có hiệu lớn nhất. Nếu hòa, chọn cặp có phần tử đầu nhỏ hơn.

**Input:** Một dòng `L R`.

**Output:** Hai số nguyên tố đã chọn, hoặc `KHONG` nếu có dưới hai số.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10⁶.

**Ví dụ:**

```text
Input:
2 13
Output:
7 11
```

*Giải thích:* Từ 2 đến 13, khoảng cách lớn nhất là 4 giữa 7 và 11.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2 13` | `7 11` | Cơ bản | Khoảng lớn nhất ở giữa |
| 2 | `0 1` | `KHONG` | Biên | Không có nguyên tố |
| 3 | `4 6` | `KHONG` | Biên | Chỉ một nguyên tố |
| 4 | `3 7` | `3 5` | Bẫy | Hai khoảng bằng nhau |
| 5 | `11 13` | `11 13` | Biên | Chỉ có một cặp |
| 6 | `999983 1000000` | `KHONG` | Biên | Chỉ một số ở đầu miền cao |
| 7 | `0 1000000` | `492113 492227` | Biên | Khoảng lớn nhất trong cả sàng |

<a id="bai-55"></a>

### Bài 55. Nhiều cửa sổ quan sát

**Chủ đề:** Sàng và tổng tiền tố · **Mức độ:** Vừa

Với mỗi truy vấn [L, R], hãy đếm số nguyên tố trong đoạn. Các truy vấn độc lập, có thể trùng nhau.

**Input:** Dòng 1 ghi số truy vấn `q`. Mỗi dòng trong q dòng sau ghi `L R`.

**Output:** Mỗi dòng in đáp án cho một truy vấn theo thứ tự nhập.

**Giới hạn:** 1 ≤ q ≤ 10⁵ và 0 ≤ L ≤ R ≤ 10⁶.

**Ví dụ:**

```text
Input:
2
0 5
6 10
Output:
3
1
```

*Giải thích:* [0, 5] có 2, 3, 5. [6, 10] chỉ có 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2`<br>`0 5`<br>`6 10` | `3`<br>`1` | Cơ bản | Hai dòng kết quả |
| 2 | `1`<br>`0 0` | `0` | Biên | N bằng 0 |
| 3 | `2`<br>`2 2`<br>`4 4` | `1`<br>`0` | Bẫy | Hai đoạn một điểm |
| 4 | `3`<br>`0 10`<br>`0 10`<br>`2 3` | `4`<br>`4`<br>`2` | Bẫy | Lặp và lồng nhau |
| 5 | `1`<br>`0 1000000` | `78498` | Biên | Phủ miền lớn nhất |
| 6 | `2`<br>`14 16`<br>`15 17` | `0`<br>`1` | Bẫy | Đoạn kế nhau có kết quả khác |
| 7 | *q = 10⁵, xen kẽ [0, 0] và [2, 2]* | *100.000 dòng, xen kẽ 0 rồi 1* | Biên | Đủ số dòng trả lời, giữ đúng thứ tự |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 55 7`. Xem output bằng `python loi_giai_100_bai.py --output 55 7`.

<a id="bai-56"></a>

### Bài 56. Số nguyên tố rụng đuôi

**Chủ đề:** Kiểm tra các tiền tố thập phân · **Mức độ:** Vừa

Một số đạt nếu nó và mọi số thu được khi bỏ lần lượt một chữ số bên phải đều nguyên tố, dừng ở một chữ số. Đếm số đạt trong [L, R].

**Input:** Một dòng `L R`.

**Output:** Số lượng.

**Giới hạn:** 1 ≤ L ≤ R ≤ 10⁶.

**Ví dụ:**

```text
Input:
20 39
Output:
4
```

*Giải thích:* Trong [20, 39], các số đạt là 23, 29, 31 và 37.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `20 39` | `4` | Cơ bản | Tiền tố 2 hoặc 3 |
| 2 | `1 1` | `0` | Biên | 1 không nguyên tố |
| 3 | `2 7` | `4` | Biên | Dừng ở một chữ số |
| 4 | `11 19` | `0` | Bẫy | Tiền tố 1 không đạt |
| 5 | `233 233` | `1` | Bẫy | Cả 233, 23 và 2 đều đạt |
| 6 | `239 241` | `1` | Bẫy | 241 có tiền tố 24 |
| 7 | `1000000 1000000` | `0` | Biên | Biên trên |

<a id="bai-57"></a>

### Bài 57. Tổng nguyên tố liên tiếp

**Chủ đề:** Cửa sổ trên danh sách nguyên tố · **Mức độ:** Vừa

Đếm cách viết N thành tổng một hoặc nhiều nguyên tố liên tiếp trong danh sách 2, 3, 5, 7, … Mỗi đoạn chỉ dùng một lần.

**Input:** Một số nguyên `N`.

**Output:** Số cách biểu diễn.

**Giới hạn:** 1 ≤ N ≤ 10⁶.

**Ví dụ:**

```text
Input:
41
Output:
3
```

*Giải thích:* 41 có ba cách là 41, 11 + 13 + 17 và 2 + 3 + 5 + 7 + 11 + 13.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `41` | `3` | Cơ bản | Ba độ dài đoạn |
| 2 | `1` | `0` | Biên | Không có nguyên tố |
| 3 | `2` | `1` | Biên | Chính số 2 |
| 4 | `5` | `2` | Bẫy | 5 hoặc 2 + 3 |
| 5 | `4` | `0` | Bẫy | Cấm dùng lại 2 |
| 6 | `17` | `2` | Cơ bản | Một số hoặc nhiều số |
| 7 | `1000000` | `1` | Biên | Giá trị lớn nhất |

<a id="bai-58"></a>

### Bài 58. Trạm gác trên đoạn xa

**Chủ đề:** Sàng phân đoạn · **Mức độ:** Vừa

Đường đánh số đến 10¹⁰ nhưng đội tuần tra chỉ đi một đoạn ngắn [L, R]. Đếm số trạm mang số nguyên tố trong đoạn này.

**Input:** Một dòng `L R`.

**Output:** Số trạm nguyên tố.

**Giới hạn:** 0 ≤ L ≤ R ≤ 10¹⁰ và R − L ≤ 10⁵.

**Ví dụ:**

```text
Input:
20 32
Output:
3
```

*Giải thích:* Trong [20, 32] có đúng 23, 29, 31.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `20 32` | `3` | Cơ bản | Đoạn ngắn |
| 2 | `0 1` | `0` | Biên | Xóa 0 và 1 |
| 3 | `2 2` | `1` | Biên | Giữ chính nguyên tố cơ sở |
| 4 | `5 25` | `7` | Bẫy | Giữ 5 và gạch 25 |
| 5 | `49 49` | `0` | Bẫy | Đúng bình phương |
| 6 | `0 100000` | `9592` | Biên | Độ rộng tối đa |
| 7 | `9999999999 10000000000` | `0` | Biên | Đoạn hẹp ở biên trên |
| 8 | `9999900000 10000000000` | `4306` | Biên | Đồng thời đạt hai giới hạn |

---

<a id="dang-5"></a>

## Dạng 5. Ước chung lớn nhất và bội chung nhỏ nhất

**Lý thuyết.** Thuật toán Euclid dựa trên ƯCLN(a, b) = ƯCLN(b, a % b) với b > 0. Với a, b dương, BCNN(a, b) = (a // ƯCLN(a, b)) × b. Mọi ước chung đều là ước của ƯCLN, mọi bội chung đều là bội của BCNN.

**Ví dụ nhanh.** Với 12 và 18, ƯCLN là 6 còn BCNN là 36. Dùng 6 khi chọn kích thước chia đều cả hai, dùng 36 khi cần mốc là bội của cả hai.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 59 | [Bộ chia chung](#bai-59) | Thuật toán Euclid | Dễ |
| 60 | [Cỡ thùng chung](#bai-60) | Bội chung nhỏ nhất | Dễ |
| 61 | [Nhãn phân số](#bai-61) | Rút gọn và chuẩn hóa dấu | Dễ |
| 62 | [Hai cuộn ruy băng](#bai-62) | Cắt thành các đoạn dài bằng nhau | Dễ |
| 63 | [Cọc rào trên đường chéo](#bai-63) | ƯCLN và điểm lưới | Dễ |
| 64 | [Cân hai bình nước](#bai-64) | Trừ phân số với mẫu có dấu | Dễ đến vừa |
| 65 | [Ca trực trùng nhau](#bai-65) | BCNN của một dãy có giới hạn thời gian | Dễ đến vừa |
| 66 | [Chung một số dư](#bai-66) | ƯCLN các hiệu | Dễ đến vừa |
| 67 | [Tìm số đã xóa](#bai-67) | Khôi phục số từ ƯCLN và BCNN | Dễ đến vừa |
| 68 | [Fizz Buzz qua mốc 0](#bai-68) | Bao hàm – loại trừ | Vừa |
| 69 | [Khuôn bánh bị giới hạn](#bai-69) | Ước chung có chặn trên | Vừa |
| 70 | [Cặp số không phân thứ tự](#bai-70) | Đếm cặp có ƯCLN và BCNN cho trước | Vừa |
| 71 | [Gạch bỏ một số](#bai-71) | ƯCLN tiền tố và hậu tố | Vừa |
| 72 | [Vé thưởng thứ k](#bai-72) | Tìm kiếm nhị phân trên số bội | Vừa |

<a id="bai-59"></a>

### Bài 59. Bộ chia chung

**Chủ đề:** Thuật toán Euclid · **Mức độ:** Dễ

Hai cảm biến gửi hai số nguyên a, b, có thể âm. Tính ƯCLN không âm của hai giá trị. Quy ước ƯCLN(0, 0) = 0.

**Input:** Một dòng `a b`.

**Output:** ƯCLN của a và b.

**Giới hạn:** −10¹⁸ ≤ a, b ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-18 24
Output:
6
```

*Giải thích:* Các ước chung dương của −18 và 24 là 1, 2, 3, 6, lớn nhất là 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-18 24` | `6` | Cơ bản | Một số âm |
| 2 | `0 0` | `0` | Biên | Cả hai bằng 0 |
| 3 | `0 -9` | `9` | Biên | Số đầu bằng 0 |
| 4 | `-9 0` | `9` | Biên | Số sau bằng 0 |
| 5 | `-7 -7` | `7` | Bẫy | Cả hai cùng âm |
| 6 | `999999999999999999 1000000000000000000` | `1` | Bẫy | Hai số liên tiếp |
| 7 | `-1000000000000000000 1000000000000000000` | `1000000000000000000` | Biên | Hai biên đối dấu |

<a id="bai-60"></a>

### Bài 60. Cỡ thùng chung

**Chủ đề:** Bội chung nhỏ nhất · **Mức độ:** Dễ

Hai loại gói có cỡ a và b. Tìm cỡ thùng dương nhỏ nhất chia hết cho cả hai cỡ gói. Nếu một cỡ bằng 0, quy ước in 0.

**Input:** Một dòng `a b`.

**Output:** BCNN theo quy ước trên.

**Giới hạn:** 0 ≤ a, b ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
6 8
Output:
24
```

*Giải thích:* Các bội dương chung của 6 và 8 là 24, 48, … nên cỡ đầu tiên là 24.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `6 8` | `24` | Cơ bản | Có ước chung |
| 2 | `0 0` | `0` | Biên | Tránh chia cho 0 |
| 3 | `0 12` | `0` | Biên | Cỡ đầu 0 |
| 4 | `13 0` | `0` | Biên | Cỡ sau 0 |
| 5 | `9 9` | `9` | Bẫy | Hai cỡ bằng nhau |
| 6 | `1 12` | `12` | Biên | Một cỡ bằng 1 |
| 7 | `1000000000000000000 999999999999999999` | `999999999999999999000000000000000000` | Biên | Kết quả vượt 64 bit |

<a id="bai-61"></a>

### Bài 61. Nhãn phân số

**Chủ đề:** Rút gọn và chuẩn hóa dấu · **Mức độ:** Dễ

Nhãn ghi hai số nguyên tử và mẫu. Viết lại giá trị dưới dạng phân số tối giản với mẫu dương. Nếu mẫu sau rút gọn bằng 1, chỉ in số nguyên.

**Input:** Một dòng `tu mau`.

**Output:** Giá trị chuẩn, dạng `p/q` hoặc `p`.

**Giới hạn:** −10¹⁸ ≤ tu, mau ≤ 10¹⁸ và mau ≠ 0.

**Ví dụ:**

```text
Input:
6 -8
Output:
-3/4
```

*Giải thích:* 6 chia cho −8 có giá trị −3/4.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `6 -8` | `-3/4` | Cơ bản | Mẫu âm |
| 2 | `0 -7` | `0` | Biên | Tử 0 |
| 3 | `-6 -3` | `2` | Bẫy | Hai dấu âm và kết quả nguyên |
| 4 | `-4 6` | `-2/3` | Cơ bản | Tử âm |
| 5 | `7 1` | `7` | Biên | Mẫu 1 |
| 6 | `1 -1` | `-1` | Bẫy | Mẫu âm đơn vị |
| 7 | `1000000000000000000 -999999999999999999` | `-1000000000000000000/999999999999999999` | Biên | Hai số lớn nguyên tố cùng nhau |

<a id="bai-62"></a>

### Bài 62. Hai cuộn ruy băng

**Chủ đề:** Cắt thành các đoạn dài bằng nhau · **Mức độ:** Dễ

Hai cuộn dài a và b cm. Cắt riêng từng cuộn thành những đoạn nguyên dài bằng nhau, thật dài và không bỏ thừa. Mỗi nhát cắt tách một đoạn thành hai. Tìm độ dài đoạn và tổng số nhát cắt.

**Input:** Một dòng `a b`.

**Output:** Độ dài rồi đến số nhát cắt.

**Giới hạn:** 1 ≤ a, b ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
12 18
Output:
6 3
```

*Giải thích:* 12 và 18 cm cùng cắt theo đoạn 6 cm. Cuộn đầu cần 1 nhát, cuộn sau cần 2 nhát.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12 18` | `6 3` | Cơ bản | Hai cuộn đều phải cắt |
| 2 | `1 1` | `1 0` | Biên | Cuộn nhỏ nhất |
| 3 | `7 7` | `7 0` | Bẫy | Hai cuộn bằng nhau |
| 4 | `5 20` | `5 3` | Cơ bản | Một cuộn giữ nguyên |
| 5 | `7 13` | `1 18` | Bẫy | Hai độ dài nguyên tố cùng nhau |
| 6 | `1 1000000000000000000` | `1 999999999999999999` | Biên | Rất nhiều nhát |

<a id="bai-63"></a>

### Bài 63. Cọc rào trên đường chéo

**Chủ đề:** ƯCLN và điểm lưới · **Mức độ:** Dễ

Một sợi dây thẳng nối hai điểm (x₁, y₁), (x₂, y₂) trên giấy ô vuông. Đếm điểm có hai tọa độ nguyên nằm trên đoạn dây, tính cả hai đầu. Nếu hai đầu trùng nhau, chỉ có một điểm.

**Input:** Một dòng `x1 y1 x2 y2`.

**Output:** Số điểm lưới.

**Giới hạn:** Mỗi tọa độ là số nguyên từ −10¹⁸ đến 10¹⁸.

**Ví dụ:**

```text
Input:
0 0 6 4
Output:
3
```

*Giải thích:* Từ (0, 0) đến (6, 4) đi qua (3, 2), tổng cộng 3 điểm.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `0 0 6 4` | `3` | Cơ bản | Có điểm bên trong |
| 2 | `2 2 2 2` | `1` | Biên | Hai đầu trùng |
| 3 | `-3 1 2 1` | `6` | Bẫy | Đoạn ngang |
| 4 | `3 4 3 -2` | `7` | Bẫy | Đoạn dọc ngược chiều |
| 5 | `1 1 3 4` | `2` | Cơ bản | Chỉ hai đầu |
| 6 | `-1000000000000000000 0 1000000000000000000 0` | `2000000000000000001` | Biên | Chênh lệch lớn |

<a id="bai-64"></a>

### Bài 64. Cân hai bình nước

**Chủ đề:** Trừ phân số với mẫu có dấu · **Mức độ:** Dễ đến vừa

Hai bình ghi mức a/b và c/d. In mức chênh theo thứ tự bình thứ nhất trừ bình thứ hai dưới dạng tối giản.

**Input:** Một dòng `a b c d`.

**Output:** In phân số có mẫu dương, hoặc số nguyên nếu mẫu rút gọn bằng 1.

**Giới hạn:** Các đầu vào là số nguyên trong [−10⁹, 10⁹], b ≠ 0 và d ≠ 0.

**Ví dụ:**

```text
Input:
5 6 1 4
Output:
7/12
```

*Giải thích:* 5/6 trừ 1/4 bằng 10/12 − 3/12 = 7/12.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `5 6 1 4` | `7/12` | Cơ bản | Cần quy đồng |
| 2 | `1 3 2 6` | `0` | Bẫy | Hai giá trị bằng nhau |
| 3 | `0 -5 1 -2` | `1/2` | Bẫy | Tử 0 và mẫu âm |
| 4 | `1 2 3 2` | `-1` | Bẫy | Số nguyên âm |
| 5 | `-1 -3 -1 6` | `1/2` | Bẫy | Hai phân số trái dấu |
| 6 | `0 1 0 -1` | `0` | Biên | Hai bình đều 0 |
| 7 | `1000000000 1 -1000000000 1` | `2000000000` | Biên | Chênh lệch lớn |

<a id="bai-65"></a>

### Bài 65. Ca trực trùng nhau

**Chủ đề:** BCNN của một dãy có giới hạn thời gian · **Mức độ:** Dễ đến vừa

Tại phút 0, n nhân viên cùng bắt đầu ca. Sau đó người thứ i quay lại mỗi aᵢ phút. In phút dương đầu tiên mọi người cùng quay lại nếu không muộn hơn T.

**Input:** Dòng 1 ghi `n T`. Dòng 2 ghi n chu kỳ.

**Output:** Một số phút hoặc `KHONG`.

**Giới hạn:** 1 ≤ n ≤ 10⁵, 0 ≤ T ≤ 10¹⁸, 1 ≤ aᵢ ≤ 10⁹.

**Ví dụ:**

```text
Input:
3 24
4 6 8
Output:
24
```

*Giải thích:* Chu kỳ 4, 6, 8 giao nhau lần đầu ở phút 24, vừa kịp hạn 24.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3 24`<br>`4 6 8` | `24` | Cơ bản | Bằng đúng hạn |
| 2 | `3 23`<br>`4 6 8` | `KHONG` | Bẫy | Chậm một phút |
| 3 | `1 0`<br>`1` | `KHONG` | Biên | Không lấy phút 0 |
| 4 | `1 7`<br>`7` | `7` | Biên | Một người |
| 5 | `4 9`<br>`1 3 9 9` | `9` | Bẫy | Chu kỳ lặp và lồng nhau |
| 6 | `2 1000000000000000000`<br>`1000000000 999999999` | `999999999000000000` | Biên | Hai chu kỳ lớn |
| 7 | *10⁵ nhân viên có cùng chu kỳ 10⁹, T = 10¹⁸* | `1000000000` | Biên | Nhiều chu kỳ bằng nhau |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 65 7`. Xem output bằng `python loi_giai_100_bai.py --output 65 7`.

<a id="bai-66"></a>

### Bài 66. Chung một số dư

**Chủ đề:** ƯCLN các hiệu · **Mức độ:** Dễ đến vừa

Tìm số nguyên dương k lớn nhất để tất cả các số trong dãy có cùng số dư khi chia cho k. Nếu k có thể lớn tùy ý, in VO HAN.

**Input:** Dòng 1 ghi `n`. Dòng 2 ghi n số nguyên.

**Output:** Giá trị lớn nhất hoặc `VO HAN`.

**Giới hạn:** 1 ≤ n ≤ 10⁵ và −10¹⁸ ≤ aᵢ ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
3
5 11 23
Output:
6
```

*Giải thích:* 5, 11, 23 đều dư 5 khi chia 6. Các hiệu so với 5 là 6 và 18, có ƯCLN bằng 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3`<br>`5 11 23` | `6` | Cơ bản | Nhiều hiệu |
| 2 | `1`<br>`-7` | `VO HAN` | Biên | Một số |
| 3 | `3`<br>`2 2 2` | `VO HAN` | Bẫy | Mọi hiệu bằng 0 |
| 4 | `3`<br>`-9 -3 3` | `6` | Bẫy | Có số âm |
| 5 | `3`<br>`7 7 8` | `1` | Bẫy | Hiệu 0 xen hiệu 1 |
| 6 | `2`<br>`-1000000000000000000 1000000000000000000` | `2000000000000000000` | Biên | k vượt giới hạn từng phần tử |
| 7 | *99.999 số 7, số cuối bằng −3* | `10` | Biên | Dữ kiện cuối mới xác định ƯCLN dương |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 66 7`. Xem output bằng `python loi_giai_100_bai.py --output 66 7`.

<a id="bai-67"></a>

### Bài 67. Tìm số đã xóa

**Chủ đề:** Khôi phục số từ ƯCLN và BCNN · **Mức độ:** Dễ đến vừa

Đã biết một số dương a cùng ƯCLN G và BCNN B của a với một số dương b. Tìm b nếu dữ kiện nhất quán.

**Input:** Một dòng `a G B`.

**Output:** Số b hoặc `KHONG`.

**Giới hạn:** 1 ≤ a, G, B ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
12 6 36
Output:
18
```

*Giải thích:* Với a = 12, G = 6, B = 36, số còn lại là 18.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12 6 36` | `18` | Cơ bản | Nghiệm duy nhất |
| 2 | `1 1 1` | `1` | Biên | Mọi số bằng 1 |
| 3 | `4 1 8` | `KHONG` | Bẫy | Có thương nguyên nhưng sai ƯCLN |
| 4 | `7 2 9` | `KHONG` | Bẫy | Không chia hết |
| 5 | `6 6 6` | `6` | Bẫy | Hai số bằng nhau |
| 6 | `2 6 2` | `KHONG` | Bẫy | G lớn hơn B |
| 7 | `1 1 1000000000000000000` | `1000000000000000000` | Biên | b lớn nhất |

<a id="bai-68"></a>

### Bài 68. Fizz Buzz qua mốc 0

**Chủ đề:** Bao hàm – loại trừ · **Mức độ:** Vừa

Đếm từ L đến R. Số chỉ chia hết cho a là Fizz, chỉ chia hết cho b là Buzz, chia hết cả hai là FizzBuzz, còn lại đọc số. Số 0 chia hết cho mọi số nguyên dương.

**Input:** Một dòng `L R a b`.

**Output:** Bốn số theo thứ tự Fizz, Buzz, FizzBuzz, đọc số.

**Giới hạn:** −10¹⁸ ≤ L ≤ R ≤ 10¹⁸ và 1 ≤ a, b ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-3 5 3 5
Output:
2 1 1 5
```

*Giải thích:* Trong [−3, 5] có hai số chỉ chia hết cho 3 là −3, 3, một số chỉ chia hết cho 5 là 5, và số 0 thuộc nhóm chung.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-3 5 3 5` | `2 1 1 5` | Cơ bản | Đoạn qua 0 |
| 2 | `1 15 3 5` | `4 2 1 8` | Cơ bản | Trò chơi chuẩn |
| 3 | `0 0 7 9` | `0 0 1 0` | Biên | 0 luôn thuộc nhóm chung |
| 4 | `-8 -1 2 4` | `2 0 2 4` | Bẫy | Đoạn âm và b là bội a |
| 5 | `2 8 3 3` | `0 0 2 5` | Bẫy | Hai số chia bằng nhau |
| 6 | `1 3 5 7` | `0 0 0 3` | Biên | Cả hai đều lớn hơn đoạn |
| 7 | `-1000000000000000000 1000000000000000000 1 1` | `0 0 2000000000000000001 0` | Biên | Độ dài lớn nhất |
| 8 | `1 1000000000000000000 1000000000000000000 999999999999999999` | `1 1 0 999999999999999998` | Bẫy | BCNN rất lớn |

<a id="bai-69"></a>

### Bài 69. Khuôn bánh bị giới hạn

**Chủ đề:** Ước chung có chặn trên · **Mức độ:** Vừa

Có hai mẻ bột nặng a và b gam. Dùng cùng một khuôn chứa nguyên k gam với k ≤ C, sao cho cả hai mẻ chia hết theo khuôn. Tìm k lớn nhất.

**Input:** Một dòng `a b C`.

**Output:** Khối lượng k.

**Giới hạn:** 1 ≤ a, b, C ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
24 36 5
Output:
4
```

*Giải thích:* Ước chung của 24 và 36 là 1, 2, 3, 4, 6, 12. Với giới hạn 5, chọn 4.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `24 36 5` | `4` | Cơ bản | Chặn nằm giữa hai ước |
| 2 | `24 36 6` | `6` | Bẫy | Ước đúng bằng giới hạn |
| 3 | `24 36 100` | `12` | Cơ bản | Chặn lớn hơn ƯCLN |
| 4 | `13 17 9` | `1` | Bẫy | Hai số nguyên tố cùng nhau |
| 5 | `36 36 1` | `1` | Biên | Khuôn nhỏ nhất |
| 6 | `1 10000000000 10000000000` | `1` | Biên | Chỉ có ước chung 1 |
| 7 | `10000000000 10000000000 10000000000` | `10000000000` | Biên | Khuôn lớn nhất |

<a id="bai-70"></a>

### Bài 70. Cặp số không phân thứ tự

**Chủ đề:** Đếm cặp có ƯCLN và BCNN cho trước · **Mức độ:** Vừa

Cho G và B, đếm cặp số nguyên dương (x, y) với x ≤ y, ƯCLN(x, y) = G và BCNN(x, y) = B.

**Input:** Một dòng `G B`.

**Output:** Số cặp.

**Giới hạn:** 1 ≤ G, B ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
2 12
Output:
2
```

*Giải thích:* Với G = 2 và B = 12 chỉ có (2, 12) và (4, 6).

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2 12` | `2` | Cơ bản | Không nhân đôi theo thứ tự |
| 2 | `5 5` | `1` | Biên | Một cặp bằng nhau |
| 3 | `1 1` | `1` | Biên | Nhỏ nhất |
| 4 | `3 10` | `0` | Bẫy | B không chia hết cho G |
| 5 | `12 6` | `0` | Bẫy | G lớn hơn B |
| 6 | `4 32` | `1` | Bẫy | Tỉ số là lũy thừa nguyên tố |
| 7 | `1 30` | `4` | Cơ bản | Ba nguyên tố khác nhau |
| 8 | `1 10000000000` | `2` | Biên | Biên trên có hai loại thừa số |

<a id="bai-71"></a>

### Bài 71. Gạch bỏ một số

**Chủ đề:** ƯCLN tiền tố và hậu tố · **Mức độ:** Vừa

Gạch bỏ đúng một vị trí trong dãy số nguyên. Chọn cách gạch để ƯCLN không âm của các số còn lại lớn nhất. ƯCLN của một dãy toàn 0 bằng 0.

**Input:** Dòng 1 ghi `n`. Dòng 2 ghi n số.

**Output:** Giá trị ƯCLN lớn nhất.

**Giới hạn:** 2 ≤ n ≤ 10⁵ và −10¹⁸ ≤ aᵢ ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
3
6 10 15
Output:
5
```

*Giải thích:* Bỏ 10 khỏi 6, 10, 15 thì còn 6 và 15 có ƯCLN 3. Bỏ 6 thì được 5, là giá trị tốt nhất.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3`<br>`6 10 15` | `5` | Cơ bản | Tốt nhất ở đầu |
| 2 | `3`<br>`6 5 12` | `6` | Bẫy | Tốt nhất ở giữa |
| 3 | `3`<br>`6 12 5` | `6` | Bẫy | Tốt nhất ở cuối |
| 4 | `2`<br>`0 0` | `0` | Biên | Còn một số 0 |
| 5 | `2`<br>`-1000000000000000000 0` | `1000000000000000000` | Biên | Giữ trị tuyệt đối của số âm |
| 6 | `4`<br>`7 7 7 7` | `7` | Bẫy | Nhiều cách tối ưu |
| 7 | *n = 10⁵, vị trí 50.001 bằng 1, còn lại bằng 6* | `6` | Biên | Phải bỏ đúng phần tử giữa |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 71 7`. Xem output bằng `python loi_giai_100_bai.py --output 71 7`.

<a id="bai-72"></a>

### Bài 72. Vé thưởng thứ k

**Chủ đề:** Tìm kiếm nhị phân trên số bội · **Mức độ:** Vừa

Các vé nguyên dương chia hết cho a hoặc b được xếp tăng dần, mỗi số vé xuất hiện một lần. Tìm vé thứ k.

**Input:** Một dòng `a b k`.

**Output:** Giá trị vé thứ k.

**Giới hạn:** 1 ≤ a, b, k ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
4 6 4
Output:
12
```

*Giải thích:* Dãy vé bắt đầu bằng 4, 6, 8, 12, 16, … Hạng 4 là 12.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `4 6 4` | `12` | Cơ bản | Hai dòng vé giao nhau |
| 2 | `7 9 1` | `7` | Biên | Hạng đầu |
| 3 | `5 5 3` | `15` | Bẫy | Không đếm trùng |
| 4 | `2 4 4` | `8` | Bẫy | Một loại chứa loại kia |
| 5 | `1 999 100` | `100` | Biên | Mọi số đều có vé |
| 6 | `1000000000000000000 1000000000000000000 1000000000000000000` | `1000000000000000000000000000000000000` | Biên | Đáp án vượt 64 bit |

---

<a id="dang-6"></a>

## Dạng 6. Phân tích thừa số nguyên tố

**Lý thuyết.** Mỗi số nguyên lớn hơn 1 có một cách viết duy nhất thành tích các lũy thừa nguyên tố, nếu sắp các cơ số theo thứ tự tăng dần. Khi nhân các số, số mũ cùng cơ số được cộng lại. Số 1 có phân tích rỗng.

**Ví dụ nhanh.** 72 = 2³ × 3². Một ước của 72 chọn số mũ của 2 từ 0 đến 3 và của 3 từ 0 đến 2. Có 4 × 3 = 12 ước.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 73 | [Con dấu đầu tiên](#bai-73) | Ước nguyên tố nhỏ nhất | Dễ |
| 74 | [Hồ sơ thừa số](#bai-74) | Phân tích một số nguyên dương | Dễ |
| 75 | [Hai bộ đếm thừa số](#bai-75) | Đếm có lặp và phân biệt | Dễ |
| 76 | [Bộ sưu tập con dấu](#bai-76) | Tích các nguyên tố phân biệt | Dễ |
| 77 | [Khóa bán nguyên tố](#bai-77) | Tích đúng hai số nguyên tố | Dễ |
| 78 | [Lũy thừa sâu nhất](#bai-78) | ƯCLN các số mũ | Dễ đến vừa |
| 79 | [Nhân thêm để thành vuông](#bai-79) | Chẵn lẻ của số mũ | Dễ đến vừa |
| 80 | [Khối lập phương trong tích](#bai-80) | Số mũ chia 3 | Dễ đến vừa |
| 81 | [Số mũ trong giai thừa](#bai-81) | Đếm bội của các lũy thừa nguyên tố | Dễ đến vừa |
| 82 | [Dấu 0 cuối đoạn tích](#bai-82) | Số mũ của 2 và 5 trong tích liên tiếp | Vừa |
| 83 | [Những người bạn nguyên tố cùng nhau](#bai-83) | Hàm phi Euler | Vừa |
| 84 | [Dấu 0 trong hệ cơ số b](#bai-84) | Giai thừa và cơ số hợp | Vừa |
| 85 | [Ước của cả kho hàng](#bai-85) | Sàng ước nguyên tố nhỏ nhất | Vừa |
| 86 | [Giai thừa đầu tiên đủ chia](#bai-86) | Tìm ngược số mũ trong giai thừa | Vừa |

<a id="bai-73"></a>

### Bài 73. Con dấu đầu tiên

**Chủ đề:** Ước nguyên tố nhỏ nhất · **Mức độ:** Dễ

Trên mỗi kiện hàng n, đóng dấu bằng ước nguyên tố nhỏ nhất của n. Kiện số 1 được đóng dấu 0.

**Input:** Một số nguyên `n`.

**Output:** Số ghi trên dấu.

**Giới hạn:** 1 ≤ n ≤ 10¹⁰.

**Ví dụ:**

```text
Input:
91
Output:
7
```

*Giải thích:* 91 = 7 × 13 nên nhận dấu 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `91` | `7` | Cơ bản | Hai nguyên tố lẻ |
| 2 | `1` | `0` | Biên | Không có ước nguyên tố |
| 3 | `2` | `2` | Biên | Nguyên tố nhỏ nhất |
| 4 | `97` | `97` | Bẫy | Không gặp ước khi duyệt |
| 5 | `49` | `7` | Bẫy | Ước đúng tại căn |
| 6 | `9998200081` | `99991` | Bẫy | Căn nguyên tố lớn |
| 7 | `10000000000` | `2` | Biên | Kiện lớn nhất |

<a id="bai-74"></a>

### Bài 74. Hồ sơ thừa số

**Chủ đề:** Phân tích một số nguyên dương · **Mức độ:** Dễ

Viết n thành tích các lũy thừa nguyên tố theo cơ số tăng dần. Mỗi nguyên tố chỉ ghi một lần, kể cả số mũ 1.

**Input:** Một số nguyên `n`.

**Output:** In các cụm `p^e` cách nhau một dấu cách. Riêng n = 1 in `1`.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
360
Output:
2^3 3^2 5^1
```

*Giải thích:* 360 = 8 × 9 × 5 nên ghi ba cụm 2^3, 3^2 và 5^1 theo thứ tự đó.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `360` | `2^3 3^2 5^1` | Cơ bản | Phân tích hỗn hợp |
| 2 | `1` | `1` | Biên | Tích rỗng |
| 3 | `2` | `2^1` | Biên | Số nguyên tố |
| 4 | `64` | `2^6` | Bẫy | Một thừa số lặp |
| 5 | `77` | `7^1 11^1` | Bẫy | Còn thừa số cuối |
| 6 | `999966000289` | `999983^2` | Bẫy | Chính phương của nguyên tố lớn |
| 7 | `1000000000000` | `2^12 5^12` | Biên | Biên trên |

<a id="bai-75"></a>

### Bài 75. Hai bộ đếm thừa số

**Chủ đề:** Đếm có lặp và phân biệt · **Mức độ:** Dễ

Có hai máy đọc phân tích thừa số của n. Máy A đếm số nguyên tố khác nhau. Máy B đếm tất cả lần xuất hiện, kể cả lặp.

**Input:** Một số nguyên `n`.

**Output:** Kết quả của A rồi đến kết quả của B.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
72
Output:
2 5
```

*Giải thích:* 72 = 2³ × 3². Có 2 loại thừa số, tổng cộng 5 lần xuất hiện.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `72` | `2 5` | Cơ bản | Hai thừa số có lặp |
| 2 | `1` | `0 0` | Biên | Tích rỗng |
| 3 | `17` | `1 1` | Cơ bản | Nguyên tố |
| 4 | `1024` | `1 10` | Bẫy | Nhiều lần cùng một thừa số |
| 5 | `30` | `3 3` | Bẫy | Không có thừa số lặp |
| 6 | `1000000000000` | `2 24` | Biên | Giá trị lớn nhất |

<a id="bai-76"></a>

### Bài 76. Bộ sưu tập con dấu

**Chủ đề:** Tích các nguyên tố phân biệt · **Mức độ:** Dễ

Mỗi ước nguyên tố của n có một con dấu mang giá trị của nó. Lấy mỗi con dấu đúng một lần. Nhân tất cả giá trị đã lấy. Tích rỗng bằng 1.

**Input:** Một số nguyên `n`.

**Output:** Tích các thừa số nguyên tố khác nhau của n.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
180
Output:
30
```

*Giải thích:* 180 = 2² × 3² × 5. Ba dấu có tích 2 × 3 × 5 = 30.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `180` | `30` | Cơ bản | Có lặp và không lặp |
| 2 | `1` | `1` | Biên | Không có dấu |
| 3 | `2` | `2` | Biên | Một dấu |
| 4 | `81` | `3` | Bẫy | Bốn thừa số giống nhau |
| 5 | `210` | `210` | Bẫy | Tất cả số mũ bằng 1 |
| 6 | `1000000000000` | `10` | Biên | Biên lớn |

<a id="bai-77"></a>

### Bài 77. Khóa bán nguyên tố

**Chủ đề:** Tích đúng hai số nguyên tố · **Mức độ:** Dễ

Khóa mở khi n viết được thành tích đúng hai nguyên tố. Hai nguyên tố được phép bằng nhau.

**Input:** Một số nguyên `n`.

**Output:** `YES` nếu mở được, ngược lại in `NO`.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
49
Output:
YES
```

*Giải thích:* 49 = 7 × 7 nên khóa mở.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `49` | `YES` | Cơ bản | Bình phương nguyên tố lẻ |
| 2 | `1` | `NO` | Biên | Không có thừa số |
| 3 | `2` | `NO` | Biên | Chỉ có một thừa số |
| 4 | `4` | `YES` | Biên | Bán nguyên tố nhỏ nhất |
| 5 | `6` | `YES` | Cơ bản | Hai nguyên tố khác nhau |
| 6 | `12` | `NO` | Bẫy | Hai loại nhưng ba lần xuất hiện |
| 7 | `27` | `NO` | Bẫy | Lập phương nguyên tố |
| 8 | `1000000000000` | `NO` | Biên | Biên trên |

<a id="bai-78"></a>

### Bài 78. Lũy thừa sâu nhất

**Chủ đề:** ƯCLN các số mũ · **Mức độ:** Dễ đến vừa

Viết n = xᵉ với x ≥ 2, e ≥ 1 nguyên. Chọn e lớn nhất và tìm x tương ứng.

**Input:** Một số nguyên `n`.

**Output:** Hai số x và e.

**Giới hạn:** 2 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
64
Output:
2 6
```

*Giải thích:* 64 = 8² = 4³ = 2⁶. Chọn biểu diễn có số mũ 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `64` | `2 6` | Cơ bản | Có nhiều cách viết |
| 2 | `2` | `2 1` | Biên | Giá trị nhỏ nhất |
| 3 | `36` | `6 2` | Cơ bản | Nhiều loại nguyên tố |
| 4 | `72` | `72 1` | Bẫy | Các số mũ nguyên tố cùng nhau |
| 5 | `216` | `6 3` | Bẫy | Lập phương hợp số |
| 6 | `1000000000000` | `10 12` | Biên | Số mũ chung lớn |

<a id="bai-79"></a>

### Bài 79. Nhân thêm để thành vuông

**Chủ đề:** Chẵn lẻ của số mũ · **Mức độ:** Dễ đến vừa

Chọn số nguyên dương t nhỏ nhất sao cho n × t là số chính phương.

**Input:** Một số nguyên `n`.

**Output:** Giá trị t.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
72
Output:
2
```

*Giải thích:* 72 = 2³ × 3², chỉ thiếu một thừa số 2 để mọi số mũ đều chẵn.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `72` | `2` | Cơ bản | Một số mũ lẻ |
| 2 | `1` | `1` | Biên | Tích rỗng |
| 3 | `36` | `1` | Bẫy | Đã chính phương |
| 4 | `30` | `30` | Bẫy | Mọi số mũ đều lẻ |
| 5 | `13` | `13` | Cơ bản | Một nguyên tố |
| 6 | `1000000000000` | `1` | Biên | Biên là chính phương |
| 7 | `999999999999` | `111111111111` | Bẫy | Nhiều loại thừa số |

<a id="bai-80"></a>

### Bài 80. Khối lập phương trong tích

**Chủ đề:** Số mũ chia 3 · **Mức độ:** Dễ đến vừa

Tìm số nguyên dương t lớn nhất sao cho t³ là ước của n. Kết quả cần in là cạnh t.

**Input:** Một số nguyên `n`.

**Output:** Số t.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
432
Output:
6
```

*Giải thích:* 432 = 2⁴ × 3³, lấy được một nhóm ba của mỗi nguyên tố nên t = 6.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `432` | `6` | Cơ bản | Có số mũ dư |
| 2 | `1` | `1` | Biên | Nhỏ nhất |
| 3 | `7` | `1` | Bẫy | Nguyên tố |
| 4 | `4` | `1` | Bẫy | Có bình phương nhưng thiếu lập phương |
| 5 | `8` | `2` | Biên | Vừa đủ lập phương đầu tiên khác 1 |
| 6 | `64` | `4` | Bẫy | Hai nhóm ba của 2 |
| 7 | `1000000000000` | `10000` | Biên | Lập phương lớn nhất ở biên |

<a id="bai-81"></a>

### Bài 81. Số mũ trong giai thừa

**Chủ đề:** Đếm bội của các lũy thừa nguyên tố · **Mức độ:** Dễ đến vừa

Cho n và nguyên tố p. Tìm số mũ lớn nhất e sao cho pᵉ là ước của n!. Quy ước 0! = 1.

**Input:** Một dòng `n p`.

**Output:** Số mũ e.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸ và 2 ≤ p ≤ 10⁶. Dữ liệu đảm bảo p nguyên tố.

**Ví dụ:**

```text
Input:
10 2
Output:
8
```

*Giải thích:* 10! có 5 thừa số 2 từ các số chẵn, thêm 2 từ bội của 4 và 1 từ bội của 8, tổng là 8.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10 2` | `8` | Cơ bản | Nhiều lớp bội |
| 2 | `0 2` | `0` | Biên | 0! bằng 1 |
| 3 | `1 999983` | `0` | Biên | p lớn hơn n |
| 4 | `5 5` | `1` | Biên | n bằng p |
| 5 | `24 5` | `4` | Bẫy | Ngay trước p² |
| 6 | `25 5` | `6` | Bẫy | p² đóng góp hai lần |
| 7 | `1000000000000000000 2` | `999999999999999976` | Biên | Giai thừa khổng lồ |

<a id="bai-82"></a>

### Bài 82. Dấu 0 cuối đoạn tích

**Chủ đề:** Số mũ của 2 và 5 trong tích liên tiếp · **Mức độ:** Vừa

Nhân tất cả các số nguyên từ L đến R. Hỏi kết quả viết trong hệ thập phân kết thúc bằng bao nhiêu chữ số 0?

**Input:** Một dòng `L R`.

**Output:** Số chữ số 0 tận cùng.

**Giới hạn:** 1 ≤ L ≤ R ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
4 6
Output:
1
```

*Giải thích:* Tích 4 × 5 × 6 bằng 120, có một chữ số 0 tận cùng.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `4 6` | `1` | Cơ bản | Tích có 10 làm ước |
| 2 | `1 1` | `0` | Biên | Chỉ có 1 |
| 3 | `25 25` | `0` | Bẫy | Có nhiều 5 nhưng thiếu 2 |
| 4 | `100 100` | `2` | Bẫy | Một số đã tận cùng bằng 00 |
| 5 | `7 9` | `0` | Cơ bản | Không có 5 |
| 6 | `24 25` | `2` | Bẫy | Hai thừa số 5 từ cùng một số |
| 7 | `1000000000000000000 1000000000000000000` | `18` | Biên | Đoạn một điểm lớn nhất |
| 8 | `1 1000000000000000000` | `249999999999999995` | Biên | Cả giai thừa lớn |

<a id="bai-83"></a>

### Bài 83. Những người bạn nguyên tố cùng nhau

**Chủ đề:** Hàm phi Euler · **Mức độ:** Vừa

Đếm các số nguyên k từ 1 đến n sao cho ƯCLN(k, n) = 1. Tính cả k = 1.

**Input:** Một số nguyên `n`.

**Output:** Số lượng.

**Giới hạn:** 1 ≤ n ≤ 10¹².

**Ví dụ:**

```text
Input:
12
Output:
4
```

*Giải thích:* Với n = 12 chỉ các số 1, 5, 7, 11 nguyên tố cùng nhau với 12.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12` | `4` | Cơ bản | Hai loại ước nguyên tố |
| 2 | `1` | `1` | Biên | ƯCLN(1, 1) bằng 1 |
| 3 | `2` | `1` | Biên | Nguyên tố nhỏ nhất |
| 4 | `13` | `12` | Cơ bản | Nguyên tố |
| 5 | `64` | `32` | Bẫy | Lũy thừa của 2 |
| 6 | `30` | `8` | Bẫy | Ba loại nguyên tố |
| 7 | `1000000000000` | `400000000000` | Biên | Biên trên |

<a id="bai-84"></a>

### Bài 84. Dấu 0 trong hệ cơ số b

**Chủ đề:** Giai thừa và cơ số hợp · **Mức độ:** Vừa

Nếu viết n! trong hệ cơ số b, cuối biểu diễn có bao nhiêu chữ số 0? Quy ước 0! = 1.

**Input:** Một dòng `n b`.

**Output:** Số chữ số 0 ở cuối.

**Giới hạn:** 0 ≤ n ≤ 10¹⁸, 2 ≤ b ≤ 10⁹.

**Ví dụ:**

```text
Input:
10 12
Output:
4
```

*Giải thích:* 10! chứa 2⁸ và 3⁴. Một thừa số 12 cần 2² và 3, nên lấy được 4 nhóm.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10 12` | `4` | Cơ bản | Cơ số hợp |
| 2 | `0 10` | `0` | Biên | 0! bằng 1 |
| 3 | `1 2` | `0` | Biên | Chưa có thừa số |
| 4 | `5 25` | `0` | Bẫy | Thiếu thừa số 5 thứ hai |
| 5 | `25 25` | `3` | Bẫy | Chia số mũ cho 2 |
| 6 | `8 2` | `7` | Cơ bản | Cơ số nguyên tố |
| 7 | `10 1000000000` | `0` | Biên | Cơ số lớn nhất |
| 8 | `1000000000000000000 10` | `249999999999999995` | Biên | n lớn nhất |

<a id="bai-85"></a>

### Bài 85. Ước của cả kho hàng

**Chủ đề:** Sàng ước nguyên tố nhỏ nhất · **Mức độ:** Vừa

Mỗi thùng ghi một số aᵢ. Nhân tất cả các số để được P. Tìm số ước dương của P và in phần dư khi chia số lượng đó cho 1 000 000 007.

**Input:** Dòng 1 ghi `n`. Dòng 2 ghi n số nguyên.

**Output:** Số ước của P modulo 1 000 000 007.

**Giới hạn:** 1 ≤ n ≤ 10⁵ và 1 ≤ aᵢ ≤ 10⁵.

**Ví dụ:**

```text
Input:
2
12 18
Output:
16
```

*Giải thích:* 12 × 18 = 2³ × 3³. Mỗi số mũ của ước chọn từ 0 đến 3 nên có 16 ước.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2`<br>`12 18` | `16` | Cơ bản | Hai số có chung thừa số |
| 2 | `1`<br>`1` | `1` | Biên | Tích rỗng thừa số |
| 3 | `3`<br>`1 1 1` | `1` | Bẫy | Cả kho đều ghi 1 |
| 4 | `3`<br>`2 4 8` | `7` | Bẫy | Cộng số mũ trước khi đếm |
| 5 | `3`<br>`5 7 11` | `8` | Cơ bản | Ba nguyên tố phân biệt |
| 6 | `1`<br>`100000` | `36` | Biên | Giá trị phần tử lớn nhất |
| 7 | `2`<br>`99991 99991` | `3` | Bẫy | Nguyên tố lớn có số mũ 2 |
| 8 | *10⁵ thùng, mỗi thùng ghi 10⁵* | `998251` | Biên | Hai số mũ cùng bằng 500.000 và số ước vượt modulo |

Xuất nguyên văn input của test 8 bằng `python loi_giai_100_bai.py --input 85 8`. Xem output bằng `python loi_giai_100_bai.py --output 85 8`.

<a id="bai-86"></a>

### Bài 86. Giai thừa đầu tiên đủ chia

**Chủ đề:** Tìm ngược số mũ trong giai thừa · **Mức độ:** Vừa

Tìm n ≥ 0 nhỏ nhất sao cho n! chia hết cho B. Quy ước 0! = 1.

**Input:** Một số nguyên `B`.

**Output:** Giá trị n nhỏ nhất.

**Giới hạn:** 1 ≤ B ≤ 10¹².

**Ví dụ:**

```text
Input:
72
Output:
6
```

*Giải thích:* 72 = 2³ × 3². Giai thừa 5! thiếu một thừa số 3, còn 6! thì đủ.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `72` | `6` | Cơ bản | Yêu cầu hai nguyên tố |
| 2 | `1` | `0` | Biên | Nhận 0! |
| 3 | `2` | `2` | Biên | Nguyên tố nhỏ nhất |
| 4 | `13` | `13` | Cơ bản | B nguyên tố |
| 5 | `16` | `6` | Bẫy | 4! mới có ba thừa số 2 |
| 6 | `625` | `20` | Bẫy | Cần bốn thừa số 5 |
| 7 | `1000000000000` | `50` | Biên | Số mũ của 5 quyết định |

---

<a id="dang-7"></a>

## Dạng 7. Đồng dư và chu kỳ

**Lý thuyết.** Hai số đồng dư modulo m khi hiệu của chúng chia hết cho m. Phép cộng và phép nhân có thể lấy dư ở từng bước. Với một quy tắc chuyển trạng thái cố định, hai lần gặp cùng trạng thái sẽ cho cùng diễn biến về sau.

**Ví dụ nhanh.** Trên vòng 7 vị trí, bước −2 và bước +5 đưa về cùng một vị trí vì chúng chênh nhau 7. Với chu kỳ có đoạn đầu riêng, chỉ lấy dư sau khi đã đi qua đoạn đầu ấy.

| Bài | Tên bài | Kỹ thuật chính | Mức độ |
|---:|---|---|---|
| 87 | [Cửa kiểm tra đồng dư](#bai-87) | Lớp dư của số có dấu | Dễ |
| 88 | [Đồng hồ đi ngược](#bai-88) | Chu kỳ 24 giờ | Dễ |
| 89 | [Núm chỉnh âm lượng](#bai-89) | Khoảng cách có hướng trên vòng | Dễ |
| 90 | [Số dư của băng dài](#bai-90) | Tính dư từ trái sang phải | Dễ |
| 91 | [Vé thuộc một lớp dư](#bai-91) | Đếm lớp dư bất kỳ trong đoạn | Dễ |
| 92 | [Dây cờ lặp màu](#bai-92) | Chu kỳ của một mẫu | Dễ đến vừa |
| 93 | [Thuyền về bến cũ](#bai-93) | Chu kỳ bước nhảy trên vòng | Dễ đến vừa |
| 94 | [Dãy đèn ở đuôi lũy thừa](#bai-94) | Lũy thừa modulo và định dạng | Dễ đến vừa |
| 95 | [Chiếc vé toàn số 1](#bai-95) | Duyệt phần dư của số ghép | Dễ đến vừa |
| 96 | [Bước nhảy tới đích](#bai-96) | Phương trình đồng dư tuyến tính | Vừa |
| 97 | [Khi tích quay về một](#bai-97) | Chu kỳ nhân modulo | Vừa |
| 98 | [Đuôi thập phân tuần hoàn](#bai-98) | Chu kỳ các số dư trong phép chia | Vừa |
| 99 | [Máy sinh mã sau t lượt](#bai-99) | Tiền chu kỳ và chu kỳ | Vừa |
| 100 | [Hai bảng giờ lệch pha](#bai-100) | Hai đồng dư với môđun không nhất thiết nguyên tố cùng nhau | Vừa |

<a id="bai-87"></a>

### Bài 87. Cửa kiểm tra đồng dư

**Chủ đề:** Lớp dư của số có dấu · **Mức độ:** Dễ

Hai vé ghi x và y. Cổng m mở nếu hai số đồng dư modulo m. Hãy in phần dư không âm của từng vé và trạng thái cổng.

**Input:** Một dòng `x y m`.

**Output:** Hai số dư, sau đó là `YES` nếu bằng nhau hoặc `NO` nếu khác.

**Giới hạn:** −10¹⁸ ≤ x, y ≤ 10¹⁸ và 1 ≤ m ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-2 8 5
Output:
3 3 YES
```

*Giải thích:* −2 và 8 đều dư 3 khi chia 5, nên cổng mở.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-2 8 5` | `3 3 YES` | Cơ bản | Hai số trái dấu cùng lớp |
| 2 | `0 0 1` | `0 0 YES` | Biên | Modulo 1 |
| 3 | `2 3 5` | `2 3 NO` | Cơ bản | Khác lớp |
| 4 | `-1 1 2` | `1 1 YES` | Bẫy | Hai số lẻ trái dấu |
| 5 | `-10 0 5` | `0 0 YES` | Bẫy | Bội âm và 0 |
| 6 | `-1000000000000000000 999999999999999999 1000000000000000000` | `0 999999999999999999 NO` | Biên | Giá trị biên |

<a id="bai-88"></a>

### Bài 88. Đồng hồ đi ngược

**Chủ đề:** Chu kỳ 24 giờ · **Mức độ:** Dễ

Đồng hồ đang chỉ h giờ và m phút. Dịch thời gian thêm t phút, với t âm nghĩa là lùi. Tìm giờ hiển thị sau khi dịch, chỉ xét giờ trong ngày.

**Input:** Một dòng `h m t`.

**Output:** Thời điểm dạng `HH:MM`, mỗi phần đủ hai chữ số.

**Giới hạn:** 0 ≤ h ≤ 23, 0 ≤ m ≤ 59 và −10¹⁸ ≤ t ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
0 5 -10
Output:
23:55
```

*Giải thích:* Từ 00:05 lùi 10 phút về 23:55 của ngày trước.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `0 5 -10` | `23:55` | Cơ bản | Lùi sang ngày trước |
| 2 | `23 59 1` | `00:00` | Bẫy | Sang ngày sau |
| 3 | `0 0 0` | `00:00` | Biên | Không dịch |
| 4 | `6 1 1440` | `06:01` | Bẫy | Đúng một chu kỳ |
| 5 | `12 0 -1441` | `11:59` | Bẫy | Lùi nhiều hơn một ngày |
| 6 | `0 0 1000000000000000000` | `10:40` | Biên | Độ dịch dương lớn nhất |
| 7 | `0 0 -1000000000000000000` | `13:20` | Biên | Độ dịch âm lớn nhất |

<a id="bai-89"></a>

### Bài 89. Núm chỉnh âm lượng

**Chủ đề:** Khoảng cách có hướng trên vòng · **Mức độ:** Dễ

Núm có m vị trí 0 đến m − 1, nối thành vòng. Từ s hãy quay ít nấc nhất để tới t. Quay theo chiều tăng ghi nấc dương, chiều giảm ghi nấc âm. Nếu hòa thì chọn chiều tăng.

**Input:** Một dòng `m s t`.

**Output:** Số nấc có dấu.

**Giới hạn:** 1 ≤ m ≤ 10¹⁸ và 0 ≤ s, t < m.

**Ví dụ:**

```text
Input:
10 1 8
Output:
-3
```

*Giải thích:* Với 10 nấc, từ 1 tới 8 quay lùi 3 nấc ngắn hơn quay tiến 7 nấc.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `10 1 8` | `-3` | Cơ bản | Đi lùi ngắn hơn |
| 2 | `10 8 1` | `3` | Bẫy | Tiến qua vị trí 0 |
| 3 | `10 7 2` | `5` | Bẫy | Hai chiều bằng nhau |
| 4 | `7 3 3` | `0` | Biên | Đang ở đích |
| 5 | `1 0 0` | `0` | Biên | Chỉ một vị trí |
| 6 | `1000000000000000000 0 999999999999999999` | `-1` | Biên | Vòng lớn nhất |

<a id="bai-90"></a>

### Bài 90. Số dư của băng dài

**Chủ đề:** Tính dư từ trái sang phải · **Mức độ:** Dễ

Máy quét một chuỗi thập phân S rất dài. Tìm phần dư của giá trị ghi trên băng khi chia cho m.

**Input:** Một dòng `S m`.

**Output:** Phần dư không âm.

**Giới hạn:** S gồm 1 đến 10⁵ chữ số, có thể bắt đầu bằng 0. 1 ≤ m ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
001234 7
Output:
2
```

*Giải thích:* 001234 có giá trị 1234, chia 7 dư 2.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `001234 7` | `2` | Cơ bản | Mã có số 0 đầu |
| 2 | `0 13` | `0` | Biên | Giá trị 0 |
| 3 | `00000 1` | `0` | Biên | Modulo 1 |
| 4 | `123 1000` | `123` | Cơ bản | Số chia lớn hơn giá trị |
| 5 | `99999999999999999999 9` | `0` | Bẫy | Chia hết |
| 6 | `1000000000000000001 1000000000000000000` | `1` | Biên | Modulo lớn nhất |
| 7 | *S gồm 10⁵ chữ số 9, m = 10¹⁸* | `999999999999999999` | Biên | 18 số 9 cuối xác định phần dư |

Xuất nguyên văn input của test 7 bằng `python loi_giai_100_bai.py --input 90 7`. Xem output bằng `python loi_giai_100_bai.py --output 90 7`.

<a id="bai-91"></a>

### Bài 91. Vé thuộc một lớp dư

**Chủ đề:** Đếm lớp dư bất kỳ trong đoạn · **Mức độ:** Dễ

Đếm số nguyên x trong [L, R] sao cho x đồng dư với r modulo m. Giá trị r trong dữ liệu có thể âm hoặc lớn hơn m.

**Input:** Một dòng `L R r m`.

**Output:** Số vé thỏa mãn.

**Giới hạn:** −10¹⁸ ≤ L ≤ R ≤ 10¹⁸, −10¹⁸ ≤ r ≤ 10¹⁸ và 1 ≤ m ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
-5 7 -1 4
Output:
4
```

*Giải thích:* Trong [−5, 7], các số đồng dư −1 modulo 4 là −5, −1, 3 và 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `-5 7 -1 4` | `4` | Cơ bản | Hai đầu cùng đạt |
| 2 | `1 5 8 3` | `2` | Bẫy | Chuẩn hóa đại diện lớn |
| 3 | `0 0 0 6` | `1` | Biên | Đoạn một điểm đạt |
| 4 | `0 0 1 6` | `0` | Biên | Đoạn một điểm trượt |
| 5 | `-9 -1 2 4` | `2` | Bẫy | Toàn số âm |
| 6 | `-1000000000000000000 1000000000000000000 1000000000000000000 1` | `2000000000000000001` | Biên | Modulo 1 |
| 7 | `1 3 -1 1000000000000000000` | `0` | Biên | Chu kỳ vượt độ dài đoạn |

<a id="bai-92"></a>

### Bài 92. Dây cờ lặp màu

**Chủ đề:** Chu kỳ của một mẫu · **Mức độ:** Dễ đến vừa

Một dải cờ lặp vô hạn chuỗi S từ trái sang phải. Trong N lá cờ đầu tiên có bao nhiêu lá màu c?

**Input:** Một dòng `S c N`, các ký tự dùng chữ cái A–Z.

**Output:** Số lá màu c.

**Giới hạn:** 1 ≤ độ dài S ≤ 10⁵, c gồm đúng một ký tự và 0 ≤ N ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
AAB A 8
Output:
6
```

*Giải thích:* Với mẫu AAB và N = 8, ta thấy AAB AAB AA nên có 6 lá A.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `AAB A 8` | `6` | Cơ bản | Hai vòng và phần lẻ |
| 2 | `A A 0` | `0` | Biên | Chưa lấy cờ |
| 3 | `ABC C 2` | `0` | Bẫy | Chưa đến vị trí cần |
| 4 | `ABC C 3` | `1` | Bẫy | Cuối chu kỳ |
| 5 | `ABC D 100` | `0` | Biên | Màu không tồn tại |
| 6 | `A A 1000000000000000000` | `1000000000000000000` | Biên | Mẫu chỉ một màu |
| 7 | `AB A 999999999999999999` | `500000000000000000` | Bẫy | N lẻ rất lớn |
| 8 | *Mẫu AB lặp 50.000 lần, c = B, N = 10¹⁸* | `500000000000000000` | Biên | Chạm đồng thời hai giới hạn |

Xuất nguyên văn input của test 8 bằng `python loi_giai_100_bai.py --input 92 8`. Xem output bằng `python loi_giai_100_bai.py --output 92 8`.

<a id="bai-93"></a>

### Bài 93. Thuyền về bến cũ

**Chủ đề:** Chu kỳ bước nhảy trên vòng · **Mức độ:** Dễ đến vừa

Có m bến đánh số 0 đến m − 1. Mỗi lượt thuyền đi thêm s bến theo modulo m. Từ bến 0, sau ít nhất bao nhiêu lượt dương thuyền quay lại bến 0?

**Input:** Một dòng `m s`.

**Output:** Số lượt dương nhỏ nhất.

**Giới hạn:** 1 ≤ m ≤ 10¹⁸, −10¹⁸ ≤ s ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
12 8
Output:
3
```

*Giải thích:* Trên vòng 12 bến, nhảy 8 sẽ đi 0, 8, 4, 0, mất 3 lượt.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12 8` | `3` | Cơ bản | Không đi qua đủ 12 bến |
| 2 | `1 0` | `1` | Biên | Một bến |
| 3 | `9 0` | `1` | Bẫy | Đứng yên nhưng số lượt phải dương |
| 4 | `9 18` | `1` | Bẫy | Bước là bội số bến |
| 5 | `7 -2` | `7` | Bẫy | Nhảy lùi |
| 6 | `1000000000000000000 1` | `1000000000000000000` | Biên | Chu kỳ dài nhất |
| 7 | `1000000000000000000 -1000000000000000000` | `1` | Biên | Biên âm |

<a id="bai-94"></a>

### Bài 94. Dãy đèn ở đuôi lũy thừa

**Chủ đề:** Lũy thừa modulo và định dạng · **Mức độ:** Dễ đến vừa

In đúng k chữ số cuối của aᵉ. Nếu kết quả thiếu chữ số ở bên trái thì đệm 0. Quy ước a⁰ = 1 kể cả a = 0.

**Input:** Một dòng `a e k`.

**Output:** Đúng k ký tự thập phân.

**Giới hạn:** 0 ≤ a, e ≤ 10¹⁸ và 1 ≤ k ≤ 18.

**Ví dụ:**

```text
Input:
2 10 3
Output:
024
```

*Giải thích:* 2¹⁰ = 1024. Ba đèn cuối hiển thị 024.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2 10 3` | `024` | Cơ bản | Có số 0 đầu phần đuôi |
| 2 | `0 0 4` | `0001` | Bẫy | Theo quy ước của đề |
| 3 | `0 9 2` | `00` | Biên | Cơ số 0, số mũ dương |
| 4 | `7 0 1` | `1` | Biên | Số mũ 0 |
| 5 | `10 18 18` | `000000000000000000` | Bẫy | Đúng 18 chữ số 0 |
| 6 | `1 1000000000000000000 18` | `000000000000000001` | Biên | Số mũ lớn nhất |
| 7 | `1000000000000000000 1 1` | `0` | Biên | Cơ số lớn nhất |

<a id="bai-95"></a>

### Bài 95. Chiếc vé toàn số 1

**Chủ đề:** Duyệt phần dư của số ghép · **Mức độ:** Dễ đến vừa

Tìm số chữ số của số nguyên dương ngắn nhất chỉ gồm chữ số 1 và chia hết cho k. Nếu không có, in −1.

**Input:** Một số nguyên `k`.

**Output:** Độ dài nhỏ nhất hoặc `-1`.

**Giới hạn:** 1 ≤ k ≤ 10⁵.

**Ví dụ:**

```text
Input:
3
Output:
3
```

*Giải thích:* 111 chia hết cho 3, còn 1 và 11 thì không. Đáp án là 3.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `3` | `3` | Cơ bản | Phải ghép ba chữ số |
| 2 | `1` | `1` | Biên | 1 chia hết cho 1 |
| 3 | `2` | `-1` | Biên | Cản bởi thừa số 2 |
| 4 | `5` | `-1` | Bẫy | Cản bởi thừa số 5 |
| 5 | `7` | `6` | Cơ bản | Độ dài khác k |
| 6 | `11` | `2` | Bẫy | Bội ngắn |
| 7 | `9` | `9` | Bẫy | Cần xét cả lần thứ k |
| 8 | `100000` | `-1` | Biên | Biên trên |
| 9 | `99991` | `49995` | Bẫy | Nhiều bước trước lần dư 0 đầu tiên |

<a id="bai-96"></a>

### Bài 96. Bước nhảy tới đích

**Chủ đề:** Phương trình đồng dư tuyến tính · **Mức độ:** Vừa

Trên vòng m vị trí, bắt đầu ở s. Mỗi bước di chuyển thêm d vị trí theo modulo m. Tìm số bước không âm nhỏ nhất để đến t.

**Input:** Một dòng `m s d t`.

**Output:** Số bước hoặc `KHONG` nếu không tới được.

**Giới hạn:** 1 ≤ m ≤ 10¹⁸, 0 ≤ s, t < m, −10¹⁸ ≤ d ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
12 1 4 9
Output:
2
```

*Giải thích:* Trên vòng 12 vị trí, từ 1 nhảy 4 hai lần sẽ tới 9.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `12 1 4 9` | `2` | Cơ bản | Rút gọn đồng dư |
| 2 | `12 1 4 2` | `KHONG` | Bẫy | Đích ở lớp khác |
| 3 | `7 3 0 3` | `0` | Biên | Đứng yên tại đích |
| 4 | `7 3 0 4` | `KHONG` | Biên | Đứng yên khác đích |
| 5 | `1 0 9 0` | `0` | Biên | Modulo 1 |
| 6 | `7 1 -2 4` | `2` | Bẫy | Bước âm |
| 7 | `1000000000000000000 0 1 999999999999999999` | `999999999999999999` | Biên | Không mô phỏng từng bước |

<a id="bai-97"></a>

### Bài 97. Khi tích quay về một

**Chủ đề:** Chu kỳ nhân modulo · **Mức độ:** Vừa

Tìm t nguyên dương nhỏ nhất sao cho aᵗ đồng dư với 1 modulo m. Nếu không có, in −1.

**Input:** Một dòng `a m`.

**Output:** Số mũ đầu tiên hoặc `-1`.

**Giới hạn:** 0 ≤ a ≤ 10¹⁸ và 2 ≤ m ≤ 10⁵.

**Ví dụ:**

```text
Input:
2 7
Output:
3
```

*Giải thích:* Lũy thừa của 2 modulo 7 lần lượt dư 2, 4, 1 nên t = 3.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `2 7` | `3` | Cơ bản | Ba bước |
| 2 | `1 2` | `1` | Biên | Trở về ngay |
| 3 | `0 5` | `-1` | Biên | Cơ số 0 |
| 4 | `6 9` | `-1` | Bẫy | Có ước chung |
| 5 | `14 5` | `2` | Bẫy | a lớn hơn m |
| 6 | `2 9` | `6` | Bẫy | Modulo hợp nhưng khả nghịch |
| 7 | `1000000000000000000 100000` | `-1` | Biên | Chạm cả hai biên trên |
| 8 | `2 99991` | `16665` | Bẫy | Quỹ đạo dài ở modulo gần giới hạn |

<a id="bai-98"></a>

### Bài 98. Đuôi thập phân tuần hoàn

**Chủ đề:** Chu kỳ các số dư trong phép chia · **Mức độ:** Vừa

Khai triển a/b bằng phép chia dài. Tìm số chữ số sau dấu phẩy trước khi chu kỳ bắt đầu và độ dài chu kỳ. Với số thập phân hữu hạn, dùng cách viết ngắn nhất và quy ước chu kỳ dài 0.

**Input:** Một dòng `a b`.

**Output:** Hai số độ dài phần đầu và độ dài chu kỳ. Số nguyên in `0 0`.

**Giới hạn:** 0 ≤ a ≤ 10¹⁸ và 1 ≤ b ≤ 10⁵.

**Ví dụ:**

```text
Input:
1 6
Output:
1 1
```

*Giải thích:* 1/6 = 0,1666… có một chữ số trước chu kỳ và chu kỳ dài 1.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `1 6` | `1 1` | Cơ bản | Có đoạn đầu và đoạn lặp |
| 2 | `0 7` | `0 0` | Biên | Tử 0 |
| 3 | `7 1` | `0 0` | Biên | Số nguyên |
| 4 | `1 8` | `3 0` | Bẫy | Thập phân hữu hạn |
| 5 | `1 7` | `0 6` | Bẫy | Chu kỳ bắt đầu ngay |
| 6 | `2 12` | `1 1` | Bẫy | Phân số chưa rút gọn |
| 7 | `22 7` | `0 6` | Bẫy | Tử lớn hơn mẫu |
| 8 | `1 100000` | `5 0` | Biên | Mẫu lớn nhất |
| 9 | `1 99991` | `0 49995` | Bẫy | Số nguyên tố lớn có chu kỳ dài |
| 10 | `1000000000000000000 100000` | `0 0` | Biên | Hai giá trị rất lớn |

<a id="bai-99"></a>

### Bài 99. Máy sinh mã sau t lượt

**Chủ đề:** Tiền chu kỳ và chu kỳ · **Mức độ:** Vừa

Máy bắt đầu ở x₀ = s. Mỗi lượt cập nhật xᵢ₊₁ = (a × xᵢ + b) mod m. Tìm xₜ khi t có thể rất lớn.

**Input:** Một dòng `s a b m t`.

**Output:** Giá trị xₜ.

**Giới hạn:** 1 ≤ m ≤ 10⁵, 0 ≤ s < m, 0 ≤ a, b, t ≤ 10¹⁸.

**Ví dụ:**

```text
Input:
0 2 1 8 10
Output:
7
```

*Giải thích:* Từ 0 với a = 2, b = 1, m = 8, dãy là 0, 1, 3, 7, 7, … nên x₁₀ = 7.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `0 2 1 8 10` | `7` | Cơ bản | Có đoạn đầu rồi dừng tại một điểm |
| 2 | `3 8 4 9 0` | `3` | Biên | Chưa cập nhật |
| 3 | `2 0 4 7 1` | `4` | Bẫy | Hằng từ lượt đầu |
| 4 | `0 1 1 5 5` | `0` | Bẫy | Tròn chu kỳ |
| 5 | `1 2 0 6 100` | `4` | Bẫy | Có đoạn đầu rồi chu kỳ dài 2 |
| 6 | `0 1000000000000000000 1000000000000000000 1 1000000000000000000` | `0` | Biên | Một trạng thái |
| 7 | `0 1 1 100000 1000000000000000000` | `0` | Biên | Chu kỳ dài nhất |

<a id="bai-100"></a>

### Bài 100. Hai bảng giờ lệch pha

**Chủ đề:** Hai đồng dư với môđun không nhất thiết nguyên tố cùng nhau · **Mức độ:** Vừa

Bảng A sáng tại các thời điểm t nguyên không âm có t mod m = r. Bảng B sáng khi t mod n = s. Tìm thời điểm đầu tiên cùng sáng và khoảng cách giữa hai lần cùng sáng liên tiếp.

**Input:** Một dòng `m r n s`.

**Output:** In thời điểm đầu và chu kỳ chung, hoặc `KHONG`.

**Giới hạn:** 1 ≤ m, n ≤ 10¹⁸, 0 ≤ r < m và 0 ≤ s < n.

**Ví dụ:**

```text
Input:
4 1 6 3
Output:
9 12
```

*Giải thích:* Thời điểm 9 dư 1 khi chia 4 và dư 3 khi chia 6. Hai bảng lại trùng sau mỗi 12 đơn vị.

**Test cases:**

| # | Input | Output | Loại | Kiểm tra |
|---:|---|---|---|---|
| 1 | `4 1 6 3` | `9 12` | Cơ bản | Chung ước nhưng khớp pha |
| 2 | `4 0 6 1` | `KHONG` | Bẫy | Lệch pha lẻ |
| 3 | `3 2 5 1` | `11 15` | Bẫy | Hai chu kỳ nguyên tố cùng nhau |
| 4 | `6 5 3 2` | `5 6` | Bẫy | Chu kỳ này là bội của chu kỳ kia |
| 5 | `5 2 5 2` | `2 5` | Biên | Trùng cả chu kỳ và pha |
| 6 | `5 2 5 3` | `KHONG` | Bẫy | Cùng chu kỳ, khác pha |
| 7 | `4 3 6 1` | `7 12` | Bẫy | Hiệu pha âm |
| 8 | `1 0 7 6` | `6 7` | Bẫy | Một bảng sáng mọi lúc |
| 9 | `1 0 1 0` | `0 1` | Biên | Cùng sáng tại 0 |
| 10 | `1000000000000000000 0 999999999999999999 0` | `0 999999999999999999000000000000000000` | Biên | Chu kỳ vượt 64 bit |
