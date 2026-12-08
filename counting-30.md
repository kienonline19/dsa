# 30 bài tập lập trình: Counting — đếm (Python + Java)

Bộ 30 bài theo chủ đề **Counting** (giống tag Counting trên LeetCode), sắp xếp từ **Dễ** đến **Khó vừa**: đếm tần suất bằng mảng/bảng băm, đếm cặp, tách biến, tổng tiền tố kết hợp bảng băm, cửa sổ trượt và bitmask. Mỗi bài có đề, input/output, ràng buộc, test mẫu được giải thích từng bước và **bảng test** bao phủ các trường hợp biên. Lời giải ở file `Loi_giai_Counting.md`.

Cách kiểm tra đáp án: (1) mỗi lời giải được so với chương trình **vét cạn** (duyệt mọi cặp / mọi mảng con) trên 300–1000 input ngẫu nhiên nhỏ; (2) cả lời giải Python và Java chạy trên toàn bộ bảng test và cho output giống hệt nhau.

## Quy ước chung

1. Đọc dữ liệu từ đầu vào chuẩn (stdin), ghi kết quả ra đầu ra chuẩn (stdout). Các số/từ trong input cách nhau bởi dấu cách hoặc xuống dòng.
2. Vị trí trong output **tính từ 1** (LeetCode tính từ 0).
3. Chữ trong output viết IN HOA, không dấu (`CO`, `KHONG`, `KHONG CO`).
4. Nhiều bài có kết quả vượt 2³¹ — dùng `long` trong Java.
5. Trong bảng test, mỗi dòng của input/output được ngăn bởi một lần xuống dòng trong ô. Test lớn được cho bằng đoạn code Python sinh input (đặt ngay dưới bảng); output quá dài được rút gọn kèm mã MD5 để đối chiếu.

Thang độ khó: ★ Dễ · ★★ Trung bình · ★★★ Khá · ★★★★ Khó vừa.

## Mục lục

| # | Bài | Kỹ thuật chính | Độ khó |
|---|---|---|---|
| 1 | [Bầu lớp trưởng](#bài-1-bầu-lớp-trưởng) | Bảng băm đếm tần suất | ★ |
| 2 | [Ký tự không lặp đầu tiên](#bài-2-ký-tự-không-lặp-đầu-tiên) | Đếm hai lượt | ★ |
| 3 | [Kiểm tra đảo chữ](#bài-3-kiểm-tra-đảo-chữ) | Mảng đếm 26 chữ cái | ★ |
| 4 | [Ghép chữ từ bảng hiệu cũ](#bài-4-ghép-chữ-từ-bảng-hiệu-cũ) | So sánh hai bảng đếm | ★ |
| 5 | [Đếm cặp mã vạch trùng](#bài-5-đếm-cặp-mã-vạch-trùng) | Công thức C(f, 2) | ★ |
| 6 | [Số may mắn](#bài-6-số-may-mắn) | Đếm rồi lọc | ★ |
| 7 | [Số lặp và số thiếu](#bài-7-số-lặp-và-số-thiếu) | Mảng đếm theo giá trị | ★ |
| 8 | [Chữ cái chung](#bài-8-chữ-cái-chung) | Giao các bảng đếm (min) | ★ |
| 9 | [Chuỗi đối xứng dài nhất từ các con chữ](#bài-9-chuỗi-đối-xứng-dài-nhất-từ-các-con-chữ) | Đếm chẵn/lẻ | ★★ |
| 10 | [Sắp xếp theo độ phổ biến](#bài-10-sắp-xếp-theo-độ-phổ-biến) | Đếm + sắp xếp với khóa ghép | ★★ |
| 11 | [Top K món ăn được tìm nhiều nhất](#bài-11-top-k-món-ăn-được-tìm-nhiều-nhất) | Đếm + sắp xếp / heap | ★★ |
| 12 | [Nhóm các từ đảo chữ](#bài-12-nhóm-các-từ-đảo-chữ) | Khóa chuẩn hóa | ★★ |
| 13 | [Combo hai món tổng đúng T](#bài-13-combo-hai-món-tổng-đúng-t) | Đếm khi duyệt (two-sum) | ★★ |
| 14 | [Cặp bài hát tổng chia hết cho k](#bài-14-cặp-bài-hát-tổng-chia-hết-cho-k) | Đếm theo số dư | ★★ |
| 15 | [Ảnh cùng tỉ lệ](#bài-15-ảnh-cùng-tỉ-lệ) | Khóa tối giản bằng ƯCLN | ★★ |
| 16 | [Hai chuỗi gần nhau](#bài-16-hai-chuỗi-gần-nhau) | So sánh tập ký tự và phổ tần suất | ★★ |
| 17 | [Số bước để thành đảo chữ](#bài-17-số-bước-để-thành-đảo-chữ) | Hiệu hai bảng đếm | ★★ |
| 18 | [Đếm cặp xấu](#bài-18-đếm-cặp-xấu) | Tách biến + đếm phần bù | ★★★ |
| 19 | [Cặp đẹp với số đảo ngược](#bài-19-cặp-đẹp-với-số-đảo-ngược) | Tách biến + modulo | ★★★ |
| 20 | [Thưởng cặp giao dịch cùng tổng chữ số](#bài-20-thưởng-cặp-giao-dịch-cùng-tổng-chữ-số) | Nhóm theo khóa, giữ phần tử lớn nhất | ★★★ |
| 21 | [Chuỗi ngày có tổng thu chi bằng K](#bài-21-chuỗi-ngày-có-tổng-thu-chi-bằng-k) | Tổng tiền tố + bảng băm | ★★★ |
| 22 | [Mảng con có tổng chia hết cho K](#bài-22-mảng-con-có-tổng-chia-hết-cho-k) | Tổng tiền tố theo số dư | ★★★ |
| 23 | [Đoạn tín hiệu 0/1 cân bằng dài nhất](#bài-23-đoạn-tín-hiệu-01-cân-bằng-dài-nhất) | Tiền tố + vị trí xuất hiện đầu tiên | ★★★ |
| 24 | [Mảng con có đúng k số lẻ](#bài-24-mảng-con-có-đúng-k-số-lẻ) | Quy về đếm tổng tiền tố | ★★★ |
| 25 | [Tìm mọi vị trí đảo chữ](#bài-25-tìm-mọi-vị-trí-đảo-chữ) | Cửa sổ trượt độ dài cố định | ★★★ |
| 26 | [Đoạn kiện hàng dài nhất](#bài-26-đoạn-kiện-hàng-dài-nhất) | Cửa sổ trượt độ dài thay đổi | ★★★★ |
| 27 | [Đếm đoạn có ít nhất k cặp bằng nhau](#bài-27-đếm-đoạn-có-ít-nhất-k-cặp-bằng-nhau) | Hai con trỏ, đếm phần đuôi | ★★★★ |
| 28 | [Mảng con có đúng K giá trị khác nhau](#bài-28-mảng-con-có-đúng-k-giá-trị-khác-nhau) | Đúng K = không quá K − không quá K−1 | ★★★★ |
| 29 | [Cửa sổ ngắn nhất chứa đủ ký tự](#bài-29-cửa-sổ-ngắn-nhất-chứa-đủ-ký-tự) | Cửa sổ trượt với biến "còn thiếu" | ★★★★ |
| 30 | [Đếm chuỗi con tuyệt vời](#bài-30-đếm-chuỗi-con-tuyệt-vời) | Bitmask chẵn lẻ + tiền tố | ★★★★ |

---

## Bài 1. Bầu lớp trưởng

*Độ khó: ★ (Dễ) · Kỹ thuật: Bảng băm đếm tần suất*

Lớp tổ chức bầu lớp trưởng: mỗi bạn ghi **mã số** của một ứng viên lên phiếu. Hãy tìm ứng viên được **nhiều phiếu nhất**. Nếu nhiều ứng viên cùng số phiếu cao nhất, chọn ứng viên có **mã số nhỏ nhất**.

**Input**

- Dòng 1: số nguyên n — số phiếu.
- Dòng 2: n số nguyên dương — mã ứng viên trên từng phiếu.

**Output**

Một dòng: `ma_so so_phieu`.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ mã số ≤ 10⁹.

**Test mẫu**

Input:

```
7
3 1 3 2 1 3 2
```

Output:

```
3 3
```

**Giải thích test mẫu** (phiếu: 3 1 3 2 1 3 2)

Đếm số phiếu của từng mã bằng một bảng băm (Python `dict`/`Counter`, Java `HashMap`):

| Mã ứng viên | 1 | 2 | 3 |
|---|---|---|---|
| Số phiếu | 2 | 2 | **3** |

Ứng viên 3 nhiều phiếu nhất → `3 3`. Vì mã số tới 10⁹ nên không dùng được mảng đếm cỡ 10⁹ phần tử — phải dùng bảng băm.

### Bảng test Bài 1

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>7<br>3 1 3 2 1 3 2</code> | <code>3 3</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>6<br>5 2 5 2 9 9</code> | <code>2 2</code> | Hòa số phiếu: chọn mã nhỏ nhất |
| 3 | <code>1<br>42</code> | <code>42 1</code> | Chỉ 1 phiếu |
| 4 | <code>5<br>7 7 7 7 7</code> | <code>7 5</code> | Mọi phiếu cho cùng một người |
| 5 | <code>4<br>40 10 30 20</code> | <code>10 1</code> | Mọi người 1 phiếu: chọn mã nhỏ nhất |
| 6 | <code>3<br>1000000000 999999999 1000000000</code> | <code>1000000000 2</code> | Mã ứng viên rất lớn (10^9) |
| 7 | <code>7<br>1 2 1 2 3 3 3</code> | <code>3 3</code> | Người thắng xuất hiện cuối danh sách |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>259 244</code> | Test lớn: 200000 phiếu |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(1)
n = 200000
print(n)
print(" ".join(str(random.randint(1, 1000)) for _ in range(n)))
```

---

## Bài 2. Ký tự không lặp đầu tiên

*Độ khó: ★ (Dễ) · Kỹ thuật: Đếm hai lượt*

Hệ thống ngân hàng sinh mã giao dịch là một chuỗi chữ cái thường. Để làm mã xác nhận, hệ thống lấy **ký tự đầu tiên chỉ xuất hiện đúng một lần** trong chuỗi. Hãy in **vị trí** của ký tự đó (tính từ 1), hoặc `-1` nếu mọi ký tự đều lặp lại.

**Input**

Một dòng: chuỗi s (chữ cái thường a–z).

**Output**

Vị trí (từ 1) hoặc `-1`.

**Ràng buộc**

- 1 ≤ |s| ≤ 10⁵.

**Test mẫu**

Input:

```
nganhangso
```

Output:

```
5
```

**Giải thích test mẫu** (s = `nganhangso`)

**Lượt 1 — đếm** số lần xuất hiện:

| Ký tự | n | g | a | h | s | o |
|---|---|---|---|---|---|---|
| Số lần | 3 | 2 | 2 | **1** | 1 | 1 |

**Lượt 2 — duyệt lại từ trái sang**, dừng ở ký tự đầu tiên có số lần bằng 1:

| Vị trí | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Ký tự | n | g | a | n | **h** |
| Số lần | 3 | 2 | 2 | 3 | **1** ✔ |

Kết quả **5**. Lưu ý không thể tìm trong một lượt duy nhất: khi đọc tới `n` ở vị trí 1, ta chưa biết phía sau còn `n` nữa hay không.

### Bảng test Bài 2

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>nganhangso</code> | <code>5</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>abacabad</code> | <code>4</code> | Ký tự đầu tiên đã là duy nhất |
| 3 | <code>aabbcc</code> | <code>-1</code> | Mọi ký tự đều lặp lại |
| 4 | <code>z</code> | <code>1</code> | Chỉ 1 ký tự |
| 5 | <code>aabbccd</code> | <code>7</code> | Ký tự duy nhất nằm cuối chuỗi |
| 6 | <code>kkkkk</code> | <code>-1</code> | Toàn một loại ký tự |
| 7 | <code>xyzzyxwv</code> | <code>7</code> | Có nhiều ký tự duy nhất, lấy cái xuất hiện sớm nhất |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>99976</code> | Test lớn: 100000 ký tự, ký tự duy nhất ở gần cuối |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
s = "abcdefghijklmnopqrstuvwxy" * 3999 + "z" + "abcdefghijklmnopqrstuvwxy"
print(s)
```

---

## Bài 3. Kiểm tra đảo chữ

*Độ khó: ★ (Dễ) · Kỹ thuật: Mảng đếm 26 chữ cái*

Ứng dụng trò chơi chữ cần kiểm tra hai từ có phải là **đảo chữ** (anagram) của nhau không: một từ thu được bằng cách sắp xếp lại các chữ cái của từ kia, dùng **đúng đủ** mọi chữ cái. Ví dụ `listen` và `silent`.

**Input**

- Dòng 1: số nguyên T — số cặp cần kiểm tra.
- T dòng: hai từ a, b (chữ cái thường).

**Output**

T dòng: `CO` hoặc `KHONG`.

**Ràng buộc**

- 1 ≤ T ≤ 1000; 1 ≤ |a|, |b| ≤ 10⁵; tổng độ dài ≤ 10⁶.

**Test mẫu**

Input:

```
3
listen silent
rat car
hoclaptrinh trinhhoclap
```

Output:

```
CO
KHONG
CO
```

**Giải thích test mẫu**

Hai từ là đảo chữ ⇔ **mọi chữ cái xuất hiện cùng số lần** ở hai từ. Dùng mảng đếm 26 phần tử: cộng cho từ a, trừ cho từ b, cuối cùng mọi ô phải bằng 0.

| Cặp | Đếm | Kết quả |
|---|---|---|
| listen / silent | e1 i1 l1 n1 s1 t1 ở cả hai | `CO` |
| rat / car | rat có `t`, car có `c` | `KHONG` |
| hoclaptrinh / trinhhoclap | a1 c1 h2 i1 l1 n1 o1 p1 r1 t1 ở cả hai | `CO` |

Cách khác là sắp xếp hai từ rồi so sánh (O(n log n)); đếm chỉ mất O(n).

### Bảng test Bài 3

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>3<br>listen silent<br>rat car<br>hoclaptrinh trinhhoclap</code> | <code>CO<br>KHONG<br>CO</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>1<br>abc abcd</code> | <code>KHONG</code> | Khác độ dài |
| 3 | <code>1<br>aab abb</code> | <code>KHONG</code> | Cùng tập chữ cái nhưng số lần khác nhau |
| 4 | <code>1<br>xyz xyz</code> | <code>CO</code> | Hai chuỗi giống hệt |
| 5 | <code>2<br>a a<br>a b</code> | <code>CO<br>KHONG</code> | Một ký tự giống / khác |
| 6 | <code>1<br>ab abab</code> | <code>KHONG</code> | Một chuỗi là tiền tố của chuỗi kia |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>CO<br>KHONG</code> | Test lớn: 2 cặp, mỗi chuỗi 100000 ký tự |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(3)
a = [random.choice("abcdefghijklmnopqrstuvwxyz") for _ in range(100000)]
b = a[:]
random.shuffle(b)
c = b[:]
c[0] = "a" if c[0] != "a" else "b"
print(2)
print("".join(a), "".join(b))
print("".join(a), "".join(c))
```

---

## Bài 4. Ghép chữ từ bảng hiệu cũ

*Độ khó: ★ (Dễ) · Kỹ thuật: So sánh hai bảng đếm*

Một cửa hàng thay bảng hiệu và muốn tận dụng các **chữ cái nhựa** của bảng hiệu cũ để ghép thành từ mới. Mỗi chữ cái chỉ dùng được một lần. Hỏi ghép được **tối đa bao nhiêu lần** từ w (mỗi lần ghép dùng đủ các chữ của w)?

**Input**

Một dòng: chuỗi s (các chữ cái có sẵn) và từ w, đều gồm chữ cái thường.

**Output**

Số lần ghép tối đa (có thể bằng 0).

**Ràng buộc**

- 1 ≤ |s| ≤ 10⁵; 1 ≤ |w| ≤ 100.

**Test mẫu**

Input:

```
nloobalbolanoblxl balloon
```

Output:

```
2
```

**Giải thích test mẫu** (s = `nloobalbolanoblxl`, w = `balloon`)

| Chữ cái | b | a | l | o | n |
|---|---|---|---|---|---|
| Có trong s | 3 | 2 | 5 | 4 | 2 |
| Cần cho 1 lần ghép | 1 | 1 | **2** | **2** | 1 |
| Ghép được tối đa | 3 | 2 | 2 | 2 | 2 |

Số lần ghép bị giới hạn bởi chữ "khan hiếm" nhất **so với nhu cầu**: min(3, 2, 5 div 2, 4 div 2, 2) = **2**. Chữ `x` thừa không ảnh hưởng.

Bẫy: chữ có ít nhất trong s chưa chắc là chữ giới hạn — phải chia cho số lần cần (test 6).

### Bảng test Bài 4

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>nloobalbolanoblxl balloon</code> | <code>2</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>abcdef xyz</code> | <code>0</code> | Từ cần ghép có chữ cái không có trong bảng hiệu |
| 3 | <code>hanoi hanoi</code> | <code>1</code> | Bảng hiệu đúng bằng từ cần ghép |
| 4 | <code>balon balloon</code> | <code>0</code> | Thiếu đúng một chữ cái lặp |
| 5 | <code>aaaaaaa a</code> | <code>7</code> | Từ cần ghép chỉ 1 chữ cái |
| 6 | <code>aaabbbbbb abbb</code> | <code>2</code> | Chữ cái giới hạn không phải chữ cái hiếm nhất trong bảng hiệu |
| 7 | <code>ab abab</code> | <code>0</code> | Từ cần ghép dài hơn bảng hiệu |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>3693</code> | Test lớn: bảng hiệu 100000 chữ cái |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(4)
print("".join(random.choice("abcdefghijklmnopqrstuvwxyz") for _ in range(100000)), "vietnam")
```

---

## Bài 5. Đếm cặp mã vạch trùng

*Độ khó: ★ (Dễ) · Kỹ thuật: Công thức C(f, 2)*

Kho lưu mã vạch của n sản phẩm. Một **cặp trùng** là hai vị trí i < j có cùng mã vạch. Hãy đếm số cặp trùng để ước lượng mức độ nhập liệu sai.

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên — các mã vạch.

**Output**

Số cặp (i, j) với i < j và aᵢ = aⱼ.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; |aᵢ| ≤ 10⁹. Kết quả có thể vượt 2³¹.

**Test mẫu**

Input:

```
6
1 2 3 1 1 3
```

Output:

```
4
```

**Giải thích test mẫu** (1 2 3 1 1 3)

| Giá trị | Số lần f | Số cặp C(f, 2) = f(f−1)/2 |
|---|---|---|
| 1 | 3 | 3 |
| 2 | 1 | 0 |
| 3 | 2 | 1 |
| | **Tổng** | **4** |

Bốn cặp là (1, 4), (1, 5), (4, 5) với giá trị 1 và (3, 6) với giá trị 3.

Cách duyệt hai vòng lặp O(n²) = 4·10¹⁰ phép với n = 2·10⁵ — quá chậm. Với n = 2·10⁵ số giống nhau, đáp án là 19 999 900 000 — vượt `int`.

### Bảng test Bài 5

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>6<br>1 2 3 1 1 3</code> | <code>4</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4<br>1 2 3 4</code> | <code>0</code> | Mọi phần tử khác nhau |
| 3 | <code>4<br>5 5 5 5</code> | <code>6</code> | Mọi phần tử bằng nhau |
| 4 | <code>1<br>9</code> | <code>0</code> | Chỉ 1 phần tử |
| 5 | <code>6<br>-1 0 -1 0 0 -1</code> | <code>6</code> | Số âm và số 0 |
| 6 | <code>2<br>7 7</code> | <code>1</code> | Hai phần tử bằng nhau |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>19999900000</code> | Test lớn: 200000 số giống nhau (kết quả vượt 2^31) |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>99505579</code> | Test lớn: 200000 số ngẫu nhiên |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(" ".join(["8"] * n))
```

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(5)
n = 200000
print(n)
print(" ".join(str(random.randint(-100, 100)) for _ in range(n)))
```

---

## Bài 6. Số may mắn

*Độ khó: ★ (Dễ) · Kỹ thuật: Đếm rồi lọc*

Một số nguyên x được gọi là **may mắn** nếu nó xuất hiện trong dãy **đúng x lần**. Hãy tìm số may mắn **lớn nhất**, hoặc in `-1` nếu không có.

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên.

**Output**

Số may mắn lớn nhất, hoặc `-1`.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; |aᵢ| ≤ 10⁹.

**Test mẫu**

Input:

```
8
2 2 3 3 3 4 4 1
```

Output:

```
3
```

**Giải thích test mẫu** (2 2 3 3 3 4 4 1)

| x | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Số lần | 1 | 2 | 3 | 2 |
| May mắn? | ✔ | ✔ | ✔ | ✘ (cần 4 lần) |

Ba số may mắn 1, 2, 3 → lớn nhất là **3**.

Lưu ý: số 0 và số âm không bao giờ may mắn (không thể xuất hiện 0 hay −1 lần mà vẫn có mặt trong dãy).

### Bảng test Bài 6

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>8<br>2 2 3 3 3 4 4 1</code> | <code>3</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4<br>2 3 3 5</code> | <code>-1</code> | Không có số may mắn |
| 3 | <code>3<br>1 7 7</code> | <code>1</code> | Số 1 xuất hiện đúng 1 lần |
| 4 | <code>4<br>2 2 2 5</code> | <code>-1</code> | Xuất hiện nhiều hơn giá trị của nó thì không may mắn |
| 5 | <code>1<br>5</code> | <code>-1</code> | Chỉ 1 phần tử khác 1 |
| 6 | <code>5<br>0 -1 -1 0 -2</code> | <code>-1</code> | Số 0 và số âm không bao giờ may mắn |
| 7 | <code>6<br>6 6 6 6 6 6</code> | <code>6</code> | Số may mắn lớn |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>599</code> | Test lớn: 200000 số |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
a = []
for x in range(1, 600):
    a += [x] * x
a = a[:200000]
print(len(a))
print(" ".join(map(str, a)))
```

---

## Bài 7. Số lặp và số thiếu

*Độ khó: ★ (Dễ) · Kỹ thuật: Mảng đếm theo giá trị*

Thủ kho đánh số n thùng hàng từ 1 đến n, nhưng do sơ suất, **một số bị ghi hai lần** và vì thế **một số bị thiếu**. Hãy tìm số bị lặp và số bị thiếu.

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên trong đoạn [1, n] — đúng một số xuất hiện 2 lần, đúng một số không xuất hiện.

**Output**

`so_lap so_thieu`.

**Ràng buộc**

- 2 ≤ n ≤ 2·10⁵.

**Test mẫu**

Input:

```
6
3 1 2 5 3 6
```

Output:

```
3 4
```

**Giải thích test mẫu** (n = 6: 3 1 2 5 3 6)

Vì mọi giá trị nằm trong [1, n], dùng **mảng đếm** kích thước n + 1 (nhanh hơn bảng băm):

| Giá trị | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Số lần | 1 | 1 | **2** | **0** | 1 | 1 |

Kết quả `3 4`.

Cách khác không cần mảng: dùng tổng và tổng bình phương (giải hệ hai phương trình), hoặc dùng XOR — nhưng đếm là cách dễ hiểu và ít sai nhất.

### Bảng test Bài 7

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>6<br>3 1 2 5 3 6</code> | <code>3 4</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>2<br>1 1</code> | <code>1 2</code> | n nhỏ nhất (n = 2) |
| 3 | <code>4<br>2 2 3 4</code> | <code>2 1</code> | Thiếu số 1 |
| 4 | <code>5<br>1 2 3 4 4</code> | <code>4 5</code> | Thiếu số n |
| 5 | <code>5<br>5 4 2 1 1</code> | <code>1 3</code> | Số lặp đứng cạnh nhau ở cuối |
| 6 | <code>6<br>1 2 3 6 5 6</code> | <code>6 4</code> | Số lặp lớn hơn số thiếu |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>98765 123456</code> | Test lớn: n = 200000 |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(7)
n = 200000
a = list(range(1, n + 1))
a[123455] = 98765
random.shuffle(a)
print(n)
print(" ".join(map(str, a)))
```

---

## Bài 8. Chữ cái chung

*Độ khó: ★ (Dễ) · Kỹ thuật: Giao các bảng đếm (min)*

Ban tổ chức cuộc thi đánh vần có m từ. Họ muốn biết những **chữ cái chung** của tất cả các từ, **tính cả số lần lặp**: chữ c được in k lần nếu mọi từ đều chứa c ít nhất k lần.

**Input**

- Dòng 1: m.
- m dòng: mỗi dòng một từ (chữ cái thường).

**Output**

Các chữ cái chung, sắp xếp theo thứ tự a–z, viết liền nhau; hoặc `KHONG CO` nếu không có chữ chung nào.

**Ràng buộc**

- 1 ≤ m ≤ 1000; 1 ≤ độ dài mỗi từ ≤ 100.

**Test mẫu**

Input:

```
3
bella
label
roller
```

Output:

```
ell
```

**Giải thích test mẫu** (bella, label, roller)

| Chữ cái | a | b | e | l | o | r |
|---|---|---|---|---|---|---|
| bella | 1 | 1 | 1 | 2 | 0 | 0 |
| label | 1 | 1 | 1 | 2 | 0 | 0 |
| roller | 0 | 0 | 1 | 2 | 1 | 2 |
| **min** | 0 | 0 | **1** | **2** | 0 | 0 |

Kết quả: e một lần, l hai lần → **`ell`**.

Python có sẵn phép giao `Counter & Counter` (lấy min từng phần tử); Java dùng mảng 26 phần tử và `Math.min`.

### Bảng test Bài 8

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>3<br>bella<br>label<br>roller</code> | <code>ell</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>3<br>abc<br>def<br>abd</code> | <code>KHONG CO</code> | Không có chữ cái chung |
| 3 | <code>1<br>hanoi</code> | <code>ahino</code> | Chỉ 1 từ: in mọi chữ cái của nó đã sắp xếp |
| 4 | <code>3<br>aab<br>aba<br>baa</code> | <code>aab</code> | Mọi từ giống nhau |
| 5 | <code>2<br>aaaa<br>aa</code> | <code>aa</code> | Chữ cái lặp, lấy số lần nhỏ nhất |
| 6 | <code>3<br>z<br>zz<br>zzz</code> | <code>z</code> | Từ một chữ cái |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>aabbccddeefghhiijj</code> | Test lớn: 1000 từ, mỗi từ 100 chữ cái |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(8)
print(1000)
for _ in range(1000):
    print("abc" + "".join(random.choice("abcdefghij") for _ in range(97)))
```

---

## Bài 9. Chuỗi đối xứng dài nhất từ các con chữ

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Đếm chẵn/lẻ*

Một nghệ nhân xếp chữ trang trí có các con chữ (phân biệt **hoa/thường**: `A` khác `a`). Anh muốn chọn một số con chữ xếp thành một **chuỗi đối xứng** (palindrome — đọc xuôi hay ngược đều giống nhau) **dài nhất**. Hãy tính độ dài đó.

**Input**

Một dòng: chuỗi s (chữ cái a–z, A–Z) — các con chữ đang có.

**Output**

Độ dài chuỗi đối xứng dài nhất.

**Ràng buộc**

- 1 ≤ |s| ≤ 10⁵.

**Test mẫu**

Input:

```
abccccdd
```

Output:

```
7
```

**Giải thích test mẫu** (s = `abccccdd`)

Chuỗi đối xứng = phần bên trái + (tối đa **một** chữ ở giữa) + bản sao lật ngược của phần bên trái. Nên mỗi chữ dùng được **số lần chẵn**, cộng thêm một chữ lẻ ở giữa nếu có.

| Chữ | a | b | c | d |
|---|---|---|---|---|
| Số lần | 1 | 1 | 4 | 2 |
| Dùng được (chẵn) | 0 | 0 | 4 | 2 |

Tổng phần chẵn = 6; có chữ lẻ lần (a hoặc b) → thêm 1 ở giữa → **7** (ví dụ `dccaccd`).

### Bảng test Bài 9

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>abccccdd</code> | <code>7</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>abcdef</code> | <code>1</code> | Mọi chữ khác nhau: chỉ dùng được 1 chữ |
| 3 | <code>aabbccdd</code> | <code>8</code> | Mọi chữ xuất hiện số chẵn lần: dùng hết |
| 4 | <code>Aa</code> | <code>1</code> | Phân biệt chữ hoa, chữ thường |
| 5 | <code>x</code> | <code>1</code> | Chỉ 1 ký tự |
| 6 | <code>aaabbbccc</code> | <code>7</code> | Nhiều chữ lẻ lần: chỉ 1 chữ được để lẻ |
| 7 | <code>zzzzzzz</code> | <code>7</code> | Toàn một loại chữ, số lẻ |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>99975</code> | Test lớn: 100000 ký tự |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(9)
print("".join(random.choice("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ") for _ in range(100000)))
```

---

## Bài 10. Sắp xếp theo độ phổ biến

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Đếm + sắp xếp với khóa ghép*

Phòng kinh doanh muốn in danh sách mã sản phẩm đã bán theo **độ phổ biến tăng dần**: sản phẩm bán **ít lần** đứng trước; cùng số lần thì mã **lớn hơn** đứng trước. Mỗi lần bán vẫn in ra đủ (một mã bán 3 lần thì in 3 lần).

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên — mã sản phẩm của từng lần bán.

**Output**

Dãy sau khi sắp xếp, cách nhau dấu cách.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; |aᵢ| ≤ 10⁹.

**Test mẫu**

Input:

```
8
1 1 2 2 2 3 5 5
```

Output:

```
3 5 5 1 1 2 2 2
```

**Giải thích test mẫu** (1 1 2 2 2 3 5 5)

| Mã | 1 | 2 | 3 | 5 |
|---|---|---|---|---|
| Số lần | 2 | 3 | 1 | 2 |

- Tần suất 1: mã 3 → `3`.
- Tần suất 2: mã 1 và 5, mã lớn trước → `5 5 1 1`.
- Tần suất 3: mã 2 → `2 2 2`.

Kết quả: `3 5 5 1 1 2 2 2`.

Kỹ thuật: đếm trước, rồi sắp xếp với **khóa ghép** (tần suất, −giá trị).

### Bảng test Bài 10

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>8<br>1 1 2 2 2 3 5 5</code> | <code>3 5 5 1 1 2 2 2</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>5<br>4 9 1 7 3</code> | <code>9 7 4 3 1</code> | Mọi phần tử khác nhau: thành giảm dần |
| 3 | <code>4<br>6 6 6 6</code> | <code>6 6 6 6</code> | Mọi phần tử bằng nhau |
| 4 | <code>6<br>-1 -1 2 2 -5 -5</code> | <code>2 2 -1 -1 -5 -5</code> | Cùng tần suất, số âm |
| 5 | <code>1<br>42</code> | <code>42</code> | Chỉ 1 phần tử |
| 6 | <code>6<br>3 1 2 3 2 3</code> | <code>1 2 2 3 3 3</code> | Tần suất 1, 2, 3 xen kẽ |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>-24 -24 -24 -24 -24 -24 -24 -24 -24 -24  …</code><br>*(dài 330 804 ký tự — xem MD5 dưới bảng)* | Test lớn: 100000 phần tử |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(10)
n = 100000
print(n)
print(" ".join(str(random.randint(-50, 50)) for _ in range(n)))
```

**Output test 7**: 1 dòng, 330 804 ký tự; `md5sum output.txt` phải cho `98f85c5579e4dcd4d8e6e29970624ab4`.

---

## Bài 11. Top K món ăn được tìm nhiều nhất

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Đếm + sắp xếp / heap*

Trang ẩm thực thống kê n lượt tìm kiếm món ăn và muốn hiển thị **k món được tìm nhiều nhất**. Sắp xếp theo số lượt **giảm dần**; cùng số lượt thì theo **thứ tự từ điển** tăng dần.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n từ khóa (chữ cái thường và chữ số, không dấu cách).

**Output**

k dòng: `tu_khoa so_luot`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ k ≤ số từ khóa khác nhau.

**Test mẫu**

Input:

```
10 3
phohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi
```

Output:

```
buncha 3
phohanoi 3
banhmi 2
```

**Giải thích test mẫu**

| Từ khóa | phohanoi | buncha | comtam | banhmi |
|---|---|---|---|---|
| Số lượt | 3 | 3 | 2 | 2 |

- Hạng 1–2: `buncha` và `phohanoi` cùng 3 lượt → theo từ điển, `buncha` < `phohanoi`.
- Hạng 3: `banhmi` và `comtam` cùng 2 lượt → `banhmi` < `comtam`, lấy `banhmi`.

Kết quả: `buncha 3`, `phohanoi 3`, `banhmi 2`.

Với n lớn và k nhỏ có thể dùng heap kích thước k (O(n log k)); ở đây sắp xếp toàn bộ các từ khác nhau cũng đủ nhanh.

### Bảng test Bài 11

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>10 3<br>phohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi</code> | <code>buncha 3<br>phohanoi 3<br>banhmi 2</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 2<br>xoai cam tao le</code> | <code>cam 1<br>le 1</code> | Hòa số lượt: xếp theo thứ tự từ điển |
| 3 | <code>5 3<br>a b c a b</code> | <code>a 2<br>b 2<br>c 1</code> | k bằng số từ khác nhau |
| 4 | <code>1 1<br>covid</code> | <code>covid 1</code> | Chỉ 1 từ, k = 1 |
| 5 | <code>4 2<br>an anh an anh</code> | <code>an 2<br>anh 2</code> | Từ là tiền tố của từ khác |
| 6 | <code>6 1<br>mua ban mua ban ban thue</code> | <code>ban 3</code> | Lấy đúng 1 từ phổ biến nhất |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>tu0 1316<br>tu1 1184<br>tu2 1068<br>tu3 980<br>tu4 951</code> | Test lớn: 100000 lượt tìm kiếm |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(11)
words = ["tu" + str(i) for i in range(500)]
n = 100000
print(n, 5)
print(" ".join(random.choice(words[:random.randint(1, 500)]) for _ in range(n)))
```

---

## Bài 12. Nhóm các từ đảo chữ

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Khóa chuẩn hóa*

Từ điển trò chơi chữ cần gom các từ thành **nhóm đảo chữ**: hai từ cùng nhóm khi và chỉ khi chúng là đảo chữ của nhau (cùng chữ cái, cùng số lần). Từ trùng lặp vẫn giữ nguyên.

**Output** được chuẩn hóa để chấm tự động:

- Trong mỗi nhóm, các từ sắp xếp tăng dần (từ điển).
- Các nhóm sắp xếp theo **số từ giảm dần**; cùng số từ thì theo **từ đầu tiên** của nhóm tăng dần.

**Input**

- Dòng 1: n.
- Dòng 2: n từ (chữ cái thường).

**Output**

- Dòng 1: số nhóm g.
- g dòng: các từ trong nhóm, cách nhau dấu cách.

**Ràng buộc**

- 1 ≤ n ≤ 5·10⁴; 1 ≤ độ dài mỗi từ ≤ 100.

**Test mẫu**

Input:

```
6
eat tea tan ate nat bat
```

Output:

```
3
ate eat tea
nat tan
bat
```

**Giải thích test mẫu** (eat tea tan ate nat bat)

**Khóa** của một từ = các chữ cái của nó đã sắp xếp; hai từ đảo chữ của nhau có cùng khóa.

| Từ | eat | tea | tan | ate | nat | bat |
|---|---|---|---|---|---|---|
| Khóa | aet | aet | ant | aet | ant | abt |

- Khóa `aet`: {eat, tea, ate} → sắp xếp `ate eat tea` (3 từ).
- Khóa `ant`: `nat tan` (2 từ).
- Khóa `abt`: `bat` (1 từ).

Kết quả: 3 nhóm, theo thứ tự trên.

Có thể dùng khóa khác: bộ đếm 26 chữ cái (nhanh hơn khi từ dài).

### Bảng test Bài 12

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>6<br>eat tea tan ate nat bat</code> | <code>3<br>ate eat tea<br>nat tan<br>bat</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4<br>abc bca cab acb</code> | <code>1<br>abc acb bca cab</code> | Mọi từ cùng một nhóm |
| 3 | <code>3<br>ab cd ef</code> | <code>3<br>ab<br>cd<br>ef</code> | Không có hai từ nào là đảo chữ của nhau |
| 4 | <code>4<br>ab ba ab xy</code> | <code>2<br>ab ab ba<br>xy</code> | Từ trùng lặp vẫn giữ nguyên |
| 5 | <code>3<br>aab abb aba</code> | <code>2<br>aab aba<br>abb</code> | Cùng tập chữ cái nhưng khác số lần: khác nhóm |
| 6 | <code>5<br>a b a c a</code> | <code>3<br>a a a<br>b<br>c</code> | Từ một chữ cái |
| 7 | <code>4<br>zy yz ab ba</code> | <code>2<br>ab ba<br>yz zy</code> | Hai nhóm cùng kích thước: xếp theo từ đầu tiên |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>35 …</code><br>*(dài 250 003 ký tự — xem MD5 dưới bảng)* | Test lớn: 50000 từ |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(12)
n = 50000
print(n)
print(" ".join("".join(random.choice("abcd") for _ in range(4)) for _ in range(n)))
```

**Output test 8**: 36 dòng, 250 003 ký tự; `md5sum output.txt` phải cho `3be48f2c4acfc488b4e9deface550d69`.

---

## Bài 13. Combo hai món tổng đúng T

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Đếm khi duyệt (two-sum)*

Siêu thị có n món hàng giá a₁, …, aₙ và chương trình "**mua 2 món tổng đúng T đồng**". Hãy trả lời hai câu hỏi:

1. Có bao nhiêu **cặp chỉ số** (i, j), i < j, mà aᵢ + aⱼ = T?
2. Nếu mỗi món chỉ được bán **một lần**, ghép được **tối đa bao nhiêu combo** (các cặp rời nhau) có tổng T?

**Input**

- Dòng 1: `n T`.
- Dòng 2: n số nguyên (có thể âm).

**Output**

Một dòng: `so_cap so_combo`.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; |aᵢ|, |T| ≤ 10⁹. Kết quả câu 1 có thể vượt 2³¹.

**Test mẫu**

Input:

```
7 10
3 7 5 5 7 2 5
```

Output:

```
5 2
```

**Giải thích test mẫu** (T = 10; giá: 3 7 5 5 7 2 5)

Số lần: 3 → 1, 7 → 2, 5 → 3, 2 → 1.

**Câu 1 — đếm khi duyệt**: đi từ trái sang, mỗi phần tử x ghép với mọi phần tử T − x **đã gặp trước** nó.

| Vị trí | x | Cần T − x | Đã gặp bao nhiêu | Cộng dồn |
|---|---|---|---|---|
| 1 | 3 | 7 | 0 | 0 |
| 2 | 7 | 3 | 1 | 1 |
| 3 | 5 | 5 | 0 | 1 |
| 4 | 5 | 5 | 1 | 2 |
| 5 | 7 | 3 | 1 | 3 |
| 6 | 2 | 8 | 0 | 3 |
| 7 | 5 | 5 | 2 | **5** |

**Câu 2 — ghép rời nhau**: cặp (3, 7): min(1, 2) = 1 combo; cặp (5, 5): ghép trong cùng giá trị, 3 món → ⌊3/2⌋ = 1 combo. Tổng **2**.

Kết quả `5 2`. Chú ý trường hợp x = T − x (ở đây 5 + 5): câu 1 đếm C(f, 2), câu 2 đếm ⌊f/2⌋.

### Bảng test Bài 13

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>7 10<br>3 7 5 5 7 2 5</code> | <code>5 2</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 100<br>1 2 3 4</code> | <code>0 0</code> | Không có cặp nào |
| 3 | <code>5 8<br>4 4 4 4 4</code> | <code>10 2</code> | T = 2x: cặp trong cùng một giá trị |
| 4 | <code>6 0<br>-3 3 0 0 -3 5</code> | <code>3 2</code> | Có số âm và số 0 |
| 5 | <code>1 2<br>1</code> | <code>0 0</code> | Chỉ 1 phần tử |
| 6 | <code>6 9<br>1 1 1 1 8 2</code> | <code>4 1</code> | Một giá trị nhiều, giá trị kia ít |
| 7 | <code>4 -5<br>-2 -3 -3 -10</code> | <code>2 1</code> | T âm |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>19999900000 100000</code> | Test lớn: 200000 phần tử giống nhau, T = 2x (kết quả vượt 2^31) |
| 9 | *Test lớn — code sinh ở dưới bảng* | <code>19987847 96282</code> | Test lớn: 200000 phần tử ngẫu nhiên |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 6)
print(" ".join(["3"] * n))
```

**Code sinh input test 9** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(13)
n = 200000
print(n, 1000)
print(" ".join(str(random.randint(0, 1000)) for _ in range(n)))
```

---

## Bài 14. Cặp bài hát tổng chia hết cho k

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Đếm theo số dư*

Ứng dụng nghe nhạc muốn ghép **hai bài hát** phát liền nhau sao cho tổng thời lượng **chia hết cho k** giây (để khớp với nhịp quảng cáo). Hãy đếm số cặp (i, j), i < j, mà (aᵢ + aⱼ) chia hết cho k.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n số nguyên (có thể âm — dùng cho dữ liệu đã chuẩn hóa).

**Output**

Số cặp.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ k ≤ 10⁵; |aᵢ| ≤ 10⁹.

**Test mẫu**

Input:

```
5 60
30 20 150 100 40
```

Output:

```
3
```

**Giải thích test mẫu** (k = 60; thời lượng 30 20 150 100 40)

Chỉ cần **số dư** khi chia cho k: (aᵢ + aⱼ) chia hết cho k ⇔ rᵢ + rⱼ ≡ 0 (mod k) ⇔ rⱼ = (k − rᵢ) mod k.

| Bài | 30 | 20 | 150 | 100 | 40 |
|---|---|---|---|---|---|
| Số dư r | 30 | 20 | 30 | 40 | 40 |
| Cần số dư | 30 | 40 | 30 | 20 | 20 |
| Đã gặp số dư cần | 0 | 0 | 1 | 1 | 1 |

Tổng **3** cặp: (30, 150), (20, 100), (20, 40).

Hai trường hợp đặc biệt: số dư **0** ghép với số dư 0; khi k chẵn, số dư **k/2** ghép với chính nó — công thức (k − r) mod k tự xử lý cả hai. Với số âm, Java phải dùng `Math.floorMod` (vì `-3 % 7 = -3`).

### Bảng test Bài 14

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>5 60<br>30 20 150 100 40</code> | <code>3</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 1<br>5 7 9 11</code> | <code>6</code> | k = 1: mọi cặp đều thỏa |
| 3 | <code>4 5<br>10 5 0 15</code> | <code>6</code> | Số dư bằng 0 |
| 4 | <code>5 10<br>5 15 25 3 7</code> | <code>4</code> | k chẵn: số dư k/2 ghép với chính nó |
| 5 | <code>4 7<br>-3 3 -10 10</code> | <code>4</code> | Số âm (số dư phải không âm) |
| 6 | <code>3 100<br>1 2 3</code> | <code>0</code> | Không có cặp nào |
| 7 | <code>1 3<br>3</code> | <code>0</code> | Chỉ 1 phần tử |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>333331813</code> | Test lớn: 200000 phần tử, k = 60 |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(14)
n = 200000
print(n, 60)
print(" ".join(str(random.randint(-10**9, 10**9)) for _ in range(n)))
```

---

## Bài 15. Ảnh cùng tỉ lệ

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Khóa tối giản bằng ƯCLN*

Xưởng in có n tấm ảnh hình chữ nhật kích thước wᵢ × hᵢ. Hai tấm ảnh **cùng tỉ lệ** nếu wᵢ / hᵢ = wⱼ / hⱼ (có thể phóng to/thu nhỏ thành nhau mà không méo; không được xoay). Hãy đếm số cặp tấm ảnh cùng tỉ lệ.

**Input**

- Dòng 1: n.
- n dòng: `w h`.

**Output**

Số cặp (i < j) cùng tỉ lệ.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ w, h ≤ 2·10⁹.

**Test mẫu**

Input:

```
5
4 8
3 6
10 20
15 30
2 3
```

Output:

```
6
```

**Giải thích test mẫu**

Rút gọn tỉ lệ bằng ƯCLN để được khóa (w/g, h/g):

| Ảnh | 4×8 | 3×6 | 10×20 | 15×30 | 2×3 |
|---|---|---|---|---|---|
| ƯCLN | 4 | 3 | 10 | 15 | 1 |
| Khóa | 1:2 | 1:2 | 1:2 | 1:2 | 2:3 |

Khóa 1:2 có 4 ảnh → C(4, 2) = **6** cặp; khóa 2:3 có 1 ảnh → 0. Kết quả **6**.

Không dùng w / h kiểu `double` làm khóa: với test 5, 999999999/1000000000 và 999999998/999999999 là **hai tỉ lệ khác nhau** nhưng phép chia `double` cho ra **cùng một số** — chương trình sẽ đếm nhầm 1 cặp.

### Bảng test Bài 15

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>5<br>4 8<br>3 6<br>10 20<br>15 30<br>2 3</code> | <code>6</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>3<br>1 2<br>2 3<br>3 4</code> | <code>0</code> | Không có cặp nào |
| 3 | <code>4<br>5 5<br>1 1<br>7 7<br>100 100</code> | <code>6</code> | Hình vuông đều cùng tỉ lệ 1:1 |
| 4 | <code>2<br>2 1<br>1 2</code> | <code>0</code> | Tỉ lệ w:h khác h:w |
| 5 | <code>2<br>999999999 1000000000<br>999999998 999999999</code> | <code>0</code> | Bẫy số thực: 999999999/1000000000 và 999999998/999999999 rất gần nhau |
| 6 | <code>2<br>1000000000 999999999<br>2000000000 1999999998</code> | <code>1</code> | Cùng tỉ lệ với số lớn |
| 7 | <code>1<br>3 7</code> | <code>0</code> | Chỉ 1 hình |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>333093690</code> | Test lớn: 100000 hình |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(15)
n = 100000
print(n)
for _ in range(n):
    a, b = random.randint(1, 6), random.randint(1, 6)
    k = random.randint(1, 10**6)
    print(a * k, b * k)
```

---

## Bài 16. Hai chuỗi gần nhau

*Độ khó: ★★ (Trung bình) · Kỹ thuật: So sánh tập ký tự và phổ tần suất*

Hai chuỗi a, b được gọi là **gần nhau** nếu biến a thành b được bằng cách áp dụng nhiều lần hai phép sau:

1. Đổi chỗ hai ký tự bất kỳ (ví dụ `abcde` → `aecdb`).
2. Chọn hai chữ cái **đang có** trong chuỗi và đổi **toàn bộ** chữ này thành chữ kia và ngược lại (ví dụ `aacabb` → `bbcbaa`: đổi a ↔ b).

Hãy kiểm tra T cặp chuỗi.

**Input**

- Dòng 1: T.
- T dòng: `a b` (chữ cái thường).

**Output**

T dòng: `CO` hoặc `KHONG`.

**Ràng buộc**

- 1 ≤ T ≤ 100; 1 ≤ |a|, |b| ≤ 10⁵.

**Test mẫu**

Input:

```
3
abc bca
cabbba abbccc
aab bbc
```

Output:

```
CO
CO
KHONG
```

**Giải thích test mẫu**

Phép 1 cho phép sắp xếp tùy ý → chỉ cần quan tâm **số lần** mỗi chữ. Phép 2 hoán đổi số lần giữa hai chữ **đã có** → không tạo chữ mới, không xóa chữ cũ. Vậy a, b gần nhau ⇔ (1) cùng **tập chữ cái** và (2) cùng **danh sách số lần** sau khi sắp xếp.

| Cặp | Tập chữ cái | Số lần (đã sắp xếp) | Kết quả |
|---|---|---|---|
| abc / bca | {a,b,c} = {a,b,c} | [1,1,1] = [1,1,1] | `CO` |
| cabbba / abbccc | {a,b,c} = {a,b,c} | a1 b3 c2 → [1,2,3]; a1 b2 c3 → [1,2,3] | `CO` |
| aab / bbc | {a,b} ≠ {b,c} | [1,2] = [1,2] | `KHONG` |

Cặp thứ 3 cho thấy điều kiện (2) thôi chưa đủ: không có phép nào tạo ra chữ `c` từ chuỗi chỉ có `a`, `b`.

### Bảng test Bài 16

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>3<br>abc bca<br>cabbba abbccc<br>aab bbc</code> | <code>CO<br>CO<br>KHONG</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>1<br>ab abc</code> | <code>KHONG</code> | Khác độ dài |
| 3 | <code>1<br>aab ccd</code> | <code>KHONG</code> | Cùng phổ tần suất nhưng khác tập ký tự |
| 4 | <code>1<br>aaab abbb</code> | <code>CO</code> | Cùng tập ký tự nhưng khác phổ tần suất |
| 5 | <code>1<br>abcd dcba</code> | <code>CO</code> | Chỉ khác thứ tự (một phép đổi chỗ là đủ) |
| 6 | <code>2<br>a a<br>a b</code> | <code>CO<br>KHONG</code> | Hai chuỗi 1 ký tự |
| 7 | <code>1<br>aaabbcd dddccba</code> | <code>CO</code> | Cần đổi tên ký tự nhiều lần |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>CO</code> | Test lớn: chuỗi 100000 ký tự |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(16)
a = [random.choice("abcdefghij") for _ in range(100000)]
mp = dict(zip("abcdefghij", "jihgfedcba"))
b = [mp[c] for c in a]
random.shuffle(b)
print(1)
print("".join(a), "".join(b))
```

---

## Bài 17. Số bước để thành đảo chữ

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Hiệu hai bảng đếm*

Biên tập viên có chuỗi s (mẫu chuẩn) và chuỗi t cùng độ dài. Mỗi bước được **thay một ký tự bất kỳ của t** bằng một ký tự khác. Tìm **số bước ít nhất** để t trở thành **đảo chữ** của s.

**Input**

Một dòng: `s t` (chữ cái thường, |s| = |t|).

**Output**

Số bước ít nhất.

**Ràng buộc**

- 1 ≤ |s| = |t| ≤ 10⁵.

**Test mẫu**

Input:

```
leetcode practice
```

Output:

```
5
```

**Giải thích test mẫu** (s = `leetcode`, t = `practice`)

| Chữ | a | c | d | e | i | l | o | p | r | t |
|---|---|---|---|---|---|---|---|---|---|---|
| Trong s | 0 | 1 | 1 | 3 | 0 | 1 | 1 | 0 | 0 | 1 |
| Trong t | 1 | 2 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 1 |
| s − t (nếu > 0) | | | **1** | **2** | | **1** | **1** | | | |

t thiếu 1 `d`, 2 `e`, 1 `l`, 1 `o` so với s → phải sửa **5** ký tự (đúng bằng số ký tự "thừa" của t: 1 `a`, 1 `c`, 1 `i`, 1 `p`, 1 `r`).

Vì hai chuỗi cùng độ dài nên tổng phần thiếu luôn bằng tổng phần thừa — chỉ cần cộng một phía.

### Bảng test Bài 17

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>leetcode practice</code> | <code>5</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>listen silent</code> | <code>0</code> | Đã là đảo chữ: 0 bước |
| 3 | <code>aaaa bbbb</code> | <code>4</code> | Không có chữ nào chung: sửa toàn bộ |
| 4 | <code>x x</code> | <code>0</code> | 1 ký tự giống nhau |
| 5 | <code>x y</code> | <code>1</code> | 1 ký tự khác nhau |
| 6 | <code>aabbb aaabb</code> | <code>1</code> | Cùng tập chữ, khác số lần |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>40251</code> | Test lớn: 100000 ký tự |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(17)
n = 100000
print("".join(random.choice("abcde") for _ in range(n)), "".join(random.choice("cdefg") for _ in range(n)))
```

---

## Bài 18. Đếm cặp xấu

*Độ khó: ★★★ (Khá) · Kỹ thuật: Tách biến + đếm phần bù*

Cho dãy a₀, a₁, …, aₙ₋₁ (chỉ số từ 0). Cặp (i, j) với i < j gọi là **xấu** nếu j − i ≠ aⱼ − aᵢ. Hãy đếm số cặp xấu.

(Bối cảnh: aᵢ là số hiệu vé được phát cho người thứ i trong hàng; cặp "tốt" là hai người mà số vé tăng đúng bằng khoảng cách trong hàng — dấu hiệu phát vé đúng quy trình.)

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên.

**Output**

Số cặp xấu.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; |aᵢ| ≤ 10⁹.

**Test mẫu**

Input:

```
4
4 1 3 3
```

Output:

```
5
```

**Giải thích test mẫu** (4 1 3 3)

Biến đổi: j − i = aⱼ − aᵢ ⇔ **aᵢ − i = aⱼ − j**. Đếm cặp **tốt** (cùng khóa aᵢ − i) rồi lấy tổng số cặp trừ đi.

| i | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| aᵢ | 4 | 1 | 3 | 3 |
| aᵢ − i | 4 | **0** | 1 | **0** |

Khóa 0 xuất hiện 2 lần → 1 cặp tốt (1, 3). Tổng số cặp = 4·3/2 = 6 → cặp xấu = 6 − 1 = **5**.

Kỹ thuật quan trọng: **đếm phần bù** — đếm cái dễ (cặp tốt) rồi lấy tổng trừ đi.

### Bảng test Bài 18

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>4<br>4 1 3 3</code> | <code>5</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>5<br>3 4 5 6 7</code> | <code>0</code> | Cấp số cộng công sai 1: không có cặp xấu |
| 3 | <code>4<br>5 5 5 5</code> | <code>6</code> | Mọi phần tử bằng nhau: mọi cặp đều xấu |
| 4 | <code>1<br>10</code> | <code>0</code> | Chỉ 1 phần tử |
| 5 | <code>4<br>-2 -1 5 1</code> | <code>3</code> | Số âm |
| 6 | <code>2<br>1 2</code> | <code>0</code> | Hai phần tử |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>14999851580</code> | Test lớn: 200000 phần tử (kết quả vượt 2^31) |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(18)
n = 200000
print(n)
print(" ".join(str(i + random.randint(0, 3)) for i in range(n)))
```

---

## Bài 19. Cặp đẹp với số đảo ngược

*Độ khó: ★★★ (Khá) · Kỹ thuật: Tách biến + modulo*

Cho dãy số nguyên không âm. Gọi rev(x) là số thu được khi đảo ngược chữ số của x (bỏ số 0 ở đầu): rev(123) = 321, rev(120) = 21. Cặp (i, j), i < j, gọi là **đẹp** nếu aᵢ + rev(aⱼ) = aⱼ + rev(aᵢ). Đếm số cặp đẹp, in **theo modulo 10⁹ + 7**.

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên không âm.

**Output**

Số cặp đẹp mod 10⁹ + 7.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 0 ≤ aᵢ ≤ 10⁹.

**Test mẫu**

Input:

```
4
42 11 1 97
```

Output:

```
2
```

**Giải thích test mẫu** (42 11 1 97)

Chuyển vế: aᵢ + rev(aⱼ) = aⱼ + rev(aᵢ) ⇔ **aᵢ − rev(aᵢ) = aⱼ − rev(aⱼ)**. Mỗi số chỉ cần một khóa riêng của nó!

| x | 42 | 11 | 1 | 97 |
|---|---|---|---|---|
| rev(x) | 24 | 11 | 1 | 79 |
| x − rev(x) | **18** | **0** | **0** | **18** |

Khóa 18: 2 số → 1 cặp (42, 97): 42 + 79 = 121 = 97 + 24 ✔. Khóa 0: 2 số → 1 cặp (11, 1). Tổng **2**.

Nhận xét: mọi số đối xứng (palindrome) đều có khóa 0 nên ghép đôi được với nhau (test 2).

### Bảng test Bài 19

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>4<br>42 11 1 97</code> | <code>2</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4<br>121 7 1331 0</code> | <code>6</code> | Số đối xứng (palindrome) luôn ghép được với nhau |
| 3 | <code>3<br>120 21 10</code> | <code>1</code> | Số có chữ số 0 ở cuối: đảo ngược mất số 0 |
| 4 | <code>3<br>12 34 56</code> | <code>3</code> | Không có cặp nào |
| 5 | <code>1<br>5</code> | <code>0</code> | Chỉ 1 số |
| 6 | <code>2<br>1000000000 1</code> | <code>0</code> | Số lớn nhất (10^9) |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>999899867</code> | Test lớn: 200000 số đối xứng 1 chữ số (cần lấy modulo) |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(" ".join(str(i % 10) for i in range(n)))
```

---

## Bài 20. Thưởng cặp giao dịch cùng tổng chữ số

*Độ khó: ★★★ (Khá) · Kỹ thuật: Nhóm theo khóa, giữ phần tử lớn nhất*

Ví điện tử chạy khuyến mãi: chọn **hai giao dịch khác nhau** có **tổng các chữ số của số tiền bằng nhau**, thưởng bằng tổng hai số tiền đó. Tìm tổng **lớn nhất** có thể, hoặc `-1` nếu không có cặp nào.

**Input**

- Dòng 1: n.
- Dòng 2: n số nguyên không âm — số tiền các giao dịch.

**Output**

Tổng lớn nhất, hoặc `-1`.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 0 ≤ aᵢ ≤ 10⁹.

**Test mẫu**

Input:

```
5
18 43 36 13 7
```

Output:

```
54
```

**Giải thích test mẫu** (18 43 36 13 7)

Nhóm các số theo tổng chữ số; trong mỗi nhóm cần **hai số lớn nhất**:

| Số | 18 | 43 | 36 | 13 | 7 |
|---|---|---|---|---|---|
| Tổng chữ số | 9 | 7 | 9 | 4 | 7 |

- Nhóm 9: {18, 36} → 54.
- Nhóm 7: {43, 7} → 50.
- Nhóm 4: chỉ có 13 → không có cặp.

Kết quả **54**.

Cài đặt gọn: duyệt một lượt, giữ "số lớn nhất đã gặp" của mỗi nhóm; số mới ghép thử với số đó. Tổng chữ số của số ≤ 10⁹ không vượt quá 81 → dùng mảng 100 phần tử thay cho bảng băm.

### Bảng test Bài 20

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>5<br>18 43 36 13 7</code> | <code>54</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>3<br>10 12 19</code> | <code>-1</code> | Không có hai số nào cùng tổng chữ số |
| 3 | <code>2<br>55 55</code> | <code>110</code> | Hai số bằng nhau |
| 4 | <code>5<br>9 18 27 36 90</code> | <code>126</code> | Nhóm có nhiều số: chọn hai số lớn nhất |
| 5 | <code>1<br>100</code> | <code>-1</code> | Chỉ 1 số |
| 6 | <code>3<br>0 0 5</code> | <code>0</code> | Số 0 ghép với số có tổng chữ số 0 khác |
| 7 | <code>2<br>1000000000 100000000</code> | <code>1100000000</code> | Tổng vượt 2^31 |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>1999900566</code> | Test lớn: 200000 số |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(20)
n = 200000
print(n)
print(" ".join(str(random.randint(0, 10**9)) for _ in range(n)))
```

---

## Bài 21. Chuỗi ngày có tổng thu chi bằng K

*Độ khó: ★★★ (Khá) · Kỹ thuật: Tổng tiền tố + bảng băm*

Sổ quỹ ghi n khoản thu/chi theo ngày (số dương là thu, số âm là chi). Kế toán muốn biết có bao nhiêu **chuỗi ngày liên tiếp** (mảng con) có **tổng đúng bằng K**.

**Input**

- Dòng 1: `n K`.
- Dòng 2: n số nguyên.

**Output**

Số mảng con liên tiếp có tổng K.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; |aᵢ| ≤ 10⁴; |K| ≤ 10⁹. Kết quả có thể vượt 2³¹.

**Test mẫu**

Input:

```
6 7
3 4 7 2 -3 1
```

Output:

```
3
```

**Giải thích test mẫu** (K = 7; dãy 3 4 7 2 −3 1)

Gọi P[j] là tổng j phần tử đầu (P[0] = 0). Mảng con từ vị trí i + 1 đến j có tổng P[j] − P[i]. Nó bằng K ⇔ **P[i] = P[j] − K**. Vậy với mỗi j, đếm xem đã có bao nhiêu tiền tố bằng P[j] − K.

| j | aⱼ | P[j] | Cần P[i] = P[j] − 7 | Số tiền tố đã có bằng giá trị đó | Mảng con tìm được |
|---|---|---|---|---|---|
| 0 | | 0 | | | |
| 1 | 3 | 3 | −4 | 0 | |
| 2 | 4 | 7 | 0 | 1 | [3, 4] |
| 3 | 7 | 14 | 7 | 1 | [7] |
| 4 | 2 | 16 | 9 | 0 | |
| 5 | −3 | 13 | 6 | 0 | |
| 6 | 1 | 14 | 7 | 1 | [7, 2, −3, 1] |

Tổng **3**.

Vì có số âm, kỹ thuật hai con trỏ (cửa sổ trượt) **không** dùng được — tổng không tăng đơn điệu khi mở rộng cửa sổ.

### Bảng test Bài 21

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>6 7<br>3 4 7 2 -3 1</code> | <code>3</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 0<br>0 0 0 0</code> | <code>10</code> | K = 0 với các số 0 (rất nhiều mảng con) |
| 3 | <code>5 0<br>1 -1 1 -1 1</code> | <code>6</code> | Có số âm: hai pointer không dùng được |
| 4 | <code>3 100<br>1 2 3</code> | <code>0</code> | Không có mảng con nào |
| 5 | <code>1 5<br>5</code> | <code>1</code> | Chỉ 1 phần tử bằng K |
| 6 | <code>4 10<br>1 2 3 4</code> | <code>1</code> | Toàn bộ mảng có tổng bằng K |
| 7 | <code>4 -3<br>-1 -2 1 -3</code> | <code>2</code> | K âm |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>20000100000</code> | Test lớn: 200000 số 0, K = 0 (kết quả vượt 2^31) |
| 9 | *Test lớn — code sinh ở dưới bảng* | <code>9168942</code> | Test lớn: 200000 số ngẫu nhiên |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 0)
print(" ".join(["0"] * n))
```

**Code sinh input test 9** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(21)
n = 200000
print(n, 7)
print(" ".join(str(random.randint(-10, 10)) for _ in range(n)))
```

---

## Bài 22. Mảng con có tổng chia hết cho K

*Độ khó: ★★★ (Khá) · Kỹ thuật: Tổng tiền tố theo số dư*

Tiếp nối Bài 21: đếm số mảng con liên tiếp có tổng **chia hết cho K**.

**Input**

- Dòng 1: `n K`.
- Dòng 2: n số nguyên (có thể âm).

**Output**

Số mảng con có tổng chia hết cho K.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ K ≤ 10⁴; |aᵢ| ≤ 10⁴.

**Test mẫu**

Input:

```
6 5
4 5 0 -2 -3 1
```

Output:

```
7
```

**Giải thích test mẫu** (K = 5; dãy 4 5 0 −2 −3 1)

(P[j] − P[i]) chia hết cho K ⇔ **P[i] và P[j] cùng số dư** khi chia cho K. Đếm số tiền tố theo từng số dư; mỗi nhóm có f tiền tố cho C(f, 2) mảng con.

| j | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| P[j] | 0 | 4 | 9 | 9 | 7 | 4 | 5 |
| P[j] mod 5 | 0 | 4 | 4 | 4 | 2 | 4 | 0 |

- Số dư 0: 2 tiền tố → 1 mảng con.
- Số dư 4: 4 tiền tố → C(4, 2) = 6 mảng con.
- Số dư 2: 1 tiền tố → 0.

Tổng **7**.

Bẫy ngôn ngữ: trong Java/C++, `-6 % 5 = -1` (âm!) — phải dùng `Math.floorMod` hoặc `((x % K) + K) % K`. Python `%` luôn cho kết quả không âm.

### Bảng test Bài 22

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>6 5<br>4 5 0 -2 -3 1</code> | <code>7</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 1<br>3 -1 4 1</code> | <code>10</code> | K = 1: mọi mảng con đều thỏa |
| 3 | <code>3 4<br>-1 -3 2</code> | <code>1</code> | Số âm: số dư âm phải đưa về [0, K) |
| 4 | <code>3 10<br>1 2 3</code> | <code>0</code> | Không có mảng con nào |
| 5 | <code>3 7<br>0 0 0</code> | <code>6</code> | Toàn số 0 |
| 6 | <code>1 9<br>-18</code> | <code>1</code> | Chỉ 1 phần tử chia hết |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>206195535</code> | Test lớn: 200000 phần tử |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(22)
n = 200000
print(n, 97)
print(" ".join(str(random.randint(-10**4, 10**4)) for _ in range(n)))
```

---

## Bài 23. Đoạn tín hiệu 0/1 cân bằng dài nhất

*Độ khó: ★★★ (Khá) · Kỹ thuật: Tiền tố + vị trí xuất hiện đầu tiên*

Một cảm biến ghi tín hiệu nhị phân 0/1 theo từng giây. Tìm **đoạn liên tiếp dài nhất** có **số bit 0 bằng số bit 1**. Nếu có nhiều đoạn dài nhất, chọn đoạn **bắt đầu sớm nhất**.

**Input**

- Dòng 1: n.
- Dòng 2: n số 0 hoặc 1.

**Output**

`do_dai vi_tri_bat_dau` (vị trí tính từ 1), hoặc `0` nếu không có đoạn nào.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵.

**Test mẫu**

Input:

```
8
0 0 1 0 1 1 0 0
```

Output:

```
6 1
```

**Giải thích test mẫu** (0 0 1 0 1 1 0 0)

Đổi 0 → −1, 1 → +1 và tính tổng tiền tố B ("độ cân bằng"). Đoạn (i, j] cân bằng ⇔ **B[i] = B[j]**. Muốn đoạn dài nhất với j cố định → lấy i **nhỏ nhất** có B[i] = B[j] → lưu **lần xuất hiện đầu tiên** của mỗi giá trị B.

| j | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| bit | | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| B[j] | 0 | −1 | −2 | −1 | −2 | −1 | 0 | −1 | −2 |
| Lần đầu của B[j] | 0 | 1 | 2 | 1 | 2 | 1 | 0 | 1 | 2 |
| Độ dài j − i | | | | 2 | 2 | 4 | **6** | 6 | 6 |

Độ dài lớn nhất 6 đạt lần đầu tại j = 6 với i = 0 → đoạn từ vị trí **1** đến 6 (`0 0 1 0 1 1`). Các đoạn dài 6 khác (bắt đầu ở 2 và 3) đến sau nên không thay thế. Kết quả `6 1`.

### Bảng test Bài 23

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>8<br>0 0 1 0 1 1 0 0</code> | <code>6 1</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4<br>1 1 1 1</code> | <code>0</code> | Toàn số 1: không có đoạn cân bằng |
| 3 | <code>6<br>1 0 0 1 1 0</code> | <code>6 1</code> | Cả mảng cân bằng |
| 4 | <code>4<br>0 1 1 1</code> | <code>2 1</code> | Nhiều đoạn cùng độ dài lớn nhất: lấy đoạn trái nhất |
| 5 | <code>1<br>0</code> | <code>0</code> | Chỉ 1 phần tử |
| 6 | <code>2<br>1 0</code> | <code>2 1</code> | Hai phần tử khác nhau |
| 7 | <code>7<br>1 1 1 1 0 1 0</code> | <code>4 4</code> | Đoạn cân bằng nằm ở cuối |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>68 172684</code> | Test lớn: 200000 phần tử |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(23)
n = 200000
print(n)
print(" ".join(random.choice("0001") for _ in range(n)))
```

---

## Bài 24. Mảng con có đúng k số lẻ

*Độ khó: ★★★ (Khá) · Kỹ thuật: Quy về đếm tổng tiền tố*

Một dãy số nguyên được gọi là **"đẹp"** nếu chứa **đúng k số lẻ**. Đếm số mảng con liên tiếp đẹp.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n số nguyên (có thể âm).

**Output**

Số mảng con có đúng k số lẻ.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ k ≤ n; |aᵢ| ≤ 10⁹.

**Test mẫu**

Input:

```
6 2
2 1 2 1 1 2
```

Output:

```
6
```

**Giải thích test mẫu** (k = 2; dãy 2 1 2 1 1 2)

Thay mỗi số bằng 1 nếu lẻ, 0 nếu chẵn — bài toán trở thành "đếm mảng con có tổng bằng k" (Bài 21). Gọi C[j] là số số lẻ trong j phần tử đầu:

| j | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| aⱼ | | 2 | 1 | 2 | 1 | 1 | 2 |
| C[j] | 0 | 0 | 1 | 1 | 2 | 3 | 3 |
| Cần C[i] = C[j] − 2 | | | | | 0 | 1 | 1 |
| Số tiền tố i < j thỏa | | | | | 2 (i = 0, 1) | 2 (i = 2, 3) | 2 (i = 2, 3) |

Tổng **6**: [2 1 2 1], [1 2 1], [2 1 1], [1 1], [2 1 1 2], [1 1 2].

Bẫy: kiểm tra số lẻ bằng `x % 2 == 1` **sai với số âm** trong Java/C++ (`-3 % 2 = -1`). Dùng `x % 2 != 0` hoặc `x & 1`.

### Bảng test Bài 24

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>6 2<br>2 1 2 1 1 2</code> | <code>6</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 3<br>1 2 4 1</code> | <code>0</code> | k lớn hơn số số lẻ có trong mảng |
| 3 | <code>4 2<br>1 3 5 7</code> | <code>3</code> | Toàn số lẻ |
| 4 | <code>3 1<br>2 4 6</code> | <code>0</code> | Toàn số chẵn |
| 5 | <code>4 1<br>-3 2 -5 4</code> | <code>6</code> | Số lẻ âm (bẫy x % 2 == 1) |
| 6 | <code>1 1<br>9</code> | <code>1</code> | Chỉ 1 phần tử lẻ, k = 1 |
| 7 | <code>3 3<br>1 1 1</code> | <code>1</code> | k = n, toàn số lẻ |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>401878</code> | Test lớn: 200000 phần tử |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(24)
n = 200000
print(n, 50)
print(" ".join(str(random.randint(-100, 100)) for _ in range(n)))
```

---

## Bài 25. Tìm mọi vị trí đảo chữ

*Độ khó: ★★★ (Khá) · Kỹ thuật: Cửa sổ trượt độ dài cố định*

Hệ thống chống gian lận tìm mọi vị trí trong nhật ký s mà một đoạn liên tiếp dài |p| là **đảo chữ** của mẫu p (cùng chữ cái, cùng số lần).

**Input**

Một dòng: `s p` (chữ cái thường).

**Output**

- Dòng 1: số vị trí tìm được.
- Dòng 2 (nếu số vị trí > 0): các vị trí bắt đầu (tính từ 1), tăng dần.

**Ràng buộc**

- 1 ≤ |s|, |p| ≤ 2·10⁵.

**Test mẫu**

Input:

```
cbaebabacd abc
```

Output:

```
2
1 7
```

**Giải thích test mẫu** (s = `cbaebabacd`, p = `abc`)

Cửa sổ trượt độ dài 3: mỗi bước thêm 1 ký tự bên phải, bỏ 1 ký tự bên trái, cập nhật bảng đếm — không đếm lại từ đầu.

| Bắt đầu | Cửa sổ | Đếm (a, b, c) | Khớp p = (1, 1, 1)? |
|---|---|---|---|
| 1 | cba | 1, 1, 1 | ✔ |
| 2 | bae | 1, 1, 0 | |
| 3 | aeb | 1, 1, 0 | |
| 4 | eba | 1, 1, 0 | |
| 5 | bab | 1, 2, 0 | |
| 6 | aba | 2, 1, 0 | |
| 7 | bac | 1, 1, 1 | ✔ |
| 8 | acd | 1, 0, 1 | |

Kết quả: `2` và `1 7`.

So sánh hai mảng 26 phần tử ở mỗi bước là O(26·n) — đủ nhanh. Lời giải Java dùng thêm biến `khac` (số chữ cái đang lệch) để mỗi bước chỉ còn O(1).

### Bảng test Bài 25

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>cbaebabacd abc</code> | <code>2<br>1 7</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>abab ab</code> | <code>3<br>1 2 3</code> | Các vị trí chồng lên nhau |
| 3 | <code>ab abc</code> | <code>0</code> | Mẫu dài hơn chuỗi |
| 4 | <code>abcdef xyz</code> | <code>0</code> | Không có vị trí nào |
| 5 | <code>silent listen</code> | <code>1<br>1</code> | Mẫu bằng cả chuỗi |
| 6 | <code>aaaaa aa</code> | <code>4<br>1 2 3 4</code> | Toàn một loại chữ |
| 7 | <code>banana a</code> | <code>3<br>2 4 6</code> | Mẫu 1 ký tự |
| 8 | <code>aabbab aab</code> | <code>1<br>1</code> | Cùng tập chữ cái nhưng khác số lần thì không tính |
| 9 | *Test lớn — code sinh ở dưới bảng* | <code>17068 …</code><br>*(dài 109 966 ký tự — xem MD5 dưới bảng)* | Test lớn: chuỗi 200000 ký tự |

**Code sinh input test 9** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(25)
print("".join(random.choice("abc") for _ in range(200000)), "aabcbcab")
```

**Output test 9**: 2 dòng, 109 966 ký tự; `md5sum output.txt` phải cho `226f8324eb63b5f459169da368a05116`.

---

## Bài 26. Đoạn kiện hàng dài nhất

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Cửa sổ trượt độ dài thay đổi*

Kho hàng có dãy n kiện trên băng chuyền, kiện i có mã aᵢ. Xe tải chỉ nhận một **đoạn liên tiếp** kiện, với điều kiện **mỗi mã xuất hiện không quá k lần** trong đoạn. Tìm độ dài đoạn **dài nhất**.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n số nguyên.

**Output**

Độ dài đoạn dài nhất.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ k ≤ n; |aᵢ| ≤ 10⁹.

**Test mẫu**

Input:

```
8 2
1 2 3 1 2 3 1 2
```

Output:

```
6
```

**Giải thích test mẫu** (k = 2; dãy 1 2 3 1 2 3 1 2)

Cửa sổ trượt [trái, phải]: thêm phần tử bên phải; nếu số lần của nó vượt k thì dịch trái cho tới khi hợp lệ. Chỉ **phần tử vừa thêm** mới có thể vượt k, nên chỉ cần kiểm tra nó.

| phải | thêm | Đếm sau khi thêm | Dịch trái? | Cửa sổ | Độ dài |
|---|---|---|---|---|---|
| 1–6 | 1 2 3 1 2 3 | mỗi mã 2 lần | không | [1, 6] | **6** |
| 7 | 1 | mã 1: 3 lần > 2 | bỏ vị trí 1 (mã 1) | [2, 7] | 6 |
| 8 | 2 | mã 2: 3 lần > 2 | bỏ vị trí 2 (mã 2) | [3, 8] | 6 |

Kết quả **6**. Mỗi phần tử vào và ra cửa sổ tối đa một lần → O(n).

### Bảng test Bài 26

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>8 2<br>1 2 3 1 2 3 1 2</code> | <code>6</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 10<br>5 5 5 5</code> | <code>4</code> | k lớn hơn n: lấy cả mảng |
| 3 | <code>7 1<br>1 2 1 3 4 3 5</code> | <code>4</code> | k = 1: đoạn dài nhất không có giá trị lặp |
| 4 | <code>5 2<br>7 7 7 7 7</code> | <code>2</code> | Mọi phần tử bằng nhau |
| 5 | <code>1 1<br>9</code> | <code>1</code> | Chỉ 1 phần tử |
| 6 | <code>7 1<br>1 1 1 1 2 3 4</code> | <code>4</code> | Đoạn tốt nhất nằm ở cuối |
| 7 | <code>6 1<br>-1000000000 1000000000 -1000000000 5 6 1000000000</code> | <code>4</code> | Giá trị âm và lớn |
| 8 | *Test lớn — code sinh ở dưới bảng* | <code>1329</code> | Test lớn: 200000 phần tử |

**Code sinh input test 8** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(26)
n = 200000
print(n, 3)
print(" ".join(str(random.randint(1, 2000)) for _ in range(n)))
```

---

## Bài 27. Đếm đoạn có ít nhất k cặp bằng nhau

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Hai con trỏ, đếm phần đuôi*

Một đoạn liên tiếp của dãy gọi là **"tốt"** nếu trong đoạn có **ít nhất k cặp** (i, j), i < j, mà aᵢ = aⱼ. Đếm số đoạn tốt.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n số nguyên.

**Output**

Số đoạn tốt.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ k ≤ 10⁹; |aᵢ| ≤ 10⁹. Kết quả có thể vượt 2³¹.

**Test mẫu**

Input:

```
7 2
3 1 4 3 2 2 4
```

Output:

```
4
```

**Giải thích test mẫu** (k = 2; dãy 3 1 4 3 2 2 4)

Hai nhận xét:
1. Thêm phần tử x vào đoạn đang có f phần tử bằng x → số cặp tăng đúng **f**. Bỏ x ra → giảm f − 1.
2. Nếu đoạn [L, R] đã tốt thì mọi đoạn [L, R'] với R' ≥ R cũng tốt → có **n − R + 1** đoạn tốt bắt đầu tại L (đếm vị trí từ 1).

Duyệt R tăng dần; khi đoạn [L, R] đủ k cặp: cộng n − R + 1, bỏ a_L, tăng L, lặp lại.

| R | Thêm | Số cặp | Đủ 2 cặp? | Cộng | L sau đó |
|---|---|---|---|---|---|
| 1–5 | 3 1 4 3 2 | 1 (hai số 3) | chưa | | 1 |
| 6 | 2 | 2 | ✔ [1, 6]: +2 (R' = 6, 7) → bỏ 3: còn 1 cặp | 2 | 2 |
| 7 | 4 | 2 | ✔ [2, 7]: +1 → bỏ 1: vẫn 2 cặp ✔ [3, 7]: +1 → bỏ 4: còn 1 | 2 | 4 |

Tổng **4**: [3 1 4 3 2 2], [3 1 4 3 2 2 4], [1 4 3 2 2 4], [4 3 2 2 4].

### Bảng test Bài 27

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>7 2<br>3 1 4 3 2 2 4</code> | <code>4</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 1<br>1 2 3 4</code> | <code>0</code> | Mọi phần tử khác nhau: không có cặp nào |
| 3 | <code>4 1<br>5 5 5 5</code> | <code>6</code> | Mọi phần tử bằng nhau, k = 1 |
| 4 | <code>5 1000000000<br>1 1 1 1 1</code> | <code>0</code> | k rất lớn: không đoạn nào đạt |
| 5 | <code>1 1<br>7</code> | <code>0</code> | Chỉ 1 phần tử |
| 6 | <code>6 3<br>1 2 1 2 1 3</code> | <code>2</code> | Chỉ các đoạn đủ dài mới có đủ 3 cặp |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>19910717846</code> | Test lớn: 200000 phần tử (kết quả vượt 2^31) |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(27)
n = 200000
print(n, 1000)
print(" ".join(str(random.randint(1, 100)) for _ in range(n)))
```

---

## Bài 28. Mảng con có đúng K giá trị khác nhau

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Đúng K = không quá K − không quá K−1*

Đếm số mảng con liên tiếp có **đúng K giá trị khác nhau**.

(Bối cảnh: phân tích giỏ hàng — đếm số "phiên mua sắm liên tiếp" chứa đúng K loại sản phẩm.)

**Input**

- Dòng 1: `n K`.
- Dòng 2: n số nguyên.

**Output**

Số mảng con có đúng K giá trị khác nhau.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ K ≤ n; |aᵢ| ≤ 10⁹. Kết quả có thể vượt 2³¹.

**Test mẫu**

Input:

```
5 2
1 2 1 2 3
```

Output:

```
7
```

**Giải thích test mẫu** (K = 2; dãy 1 2 1 2 3)

Cửa sổ trượt đếm trực tiếp "**đúng** K" rất khó (thu hẹp trái có thể làm số giá trị khác nhau giảm hoặc không). Mẹo: **đúng K = không quá K − không quá (K − 1)**, và "không quá K" đếm dễ bằng cửa sổ trượt: với mỗi đầu phải, mọi đầu trái từ L tới phải đều hợp lệ → cộng (phải − L + 1).

| Phải | Phần tử | ≤ 2 giá trị: cửa sổ | cộng | ≤ 1 giá trị: cửa sổ | cộng |
|---|---|---|---|---|---|
| 1 | 1 | [1] | 1 | [1] | 1 |
| 2 | 2 | [1 2] | 2 | [2] | 1 |
| 3 | 1 | [1 2 1] | 3 | [1] | 1 |
| 4 | 2 | [1 2 1 2] | 4 | [2] | 1 |
| 5 | 3 | [2 3] | 2 | [3] | 1 |
| | | **Tổng** | **12** | | **5** |

Đúng 2 = 12 − 5 = **7**: [1 2], [2 1], [1 2], [2 3], [1 2 1], [2 1 2], [1 2 1 2].

### Bảng test Bài 28

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>5 2<br>1 2 1 2 3</code> | <code>7</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>4 3<br>1 1 2 2</code> | <code>0</code> | K lớn hơn số giá trị khác nhau |
| 3 | <code>5 1<br>1 1 2 2 2</code> | <code>9</code> | K = 1: các đoạn chỉ gồm một giá trị |
| 4 | <code>4 2<br>4 3 2 1</code> | <code>3</code> | Mọi phần tử khác nhau |
| 5 | <code>1 1<br>6</code> | <code>1</code> | Chỉ 1 phần tử |
| 6 | <code>4 3<br>1 2 1 3</code> | <code>2</code> | K bằng số giá trị khác nhau của cả mảng |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>801454</code> | Test lớn: 200000 phần tử (kết quả vượt 2^31) |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(28)
n = 200000
print(n, 3)
print(" ".join(str(random.randint(1, 4)) for _ in range(n)))
```

---

## Bài 29. Cửa sổ ngắn nhất chứa đủ ký tự

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Cửa sổ trượt với biến "còn thiếu"*

Từ chuỗi nhật ký s, tìm **đoạn liên tiếp ngắn nhất** chứa **đủ mọi ký tự của t** (tính cả số lần lặp: t = `aab` cần ít nhất hai `a` và một `b`). Phân biệt chữ hoa/thường. Nếu nhiều đoạn cùng độ dài ngắn nhất, chọn đoạn **bắt đầu sớm nhất**. Không có thì in `KHONG CO`.

**Input**

Một dòng: `s t` (chữ cái a–z, A–Z).

**Output**

Đoạn ngắn nhất, hoặc `KHONG CO`.

**Ràng buộc**

- 1 ≤ |s|, |t| ≤ 2·10⁵.

**Test mẫu**

Input:

```
ADOBECODEBANC ABC
```

Output:

```
BANC
```

**Giải thích test mẫu** (s = `ADOBECODEBANC`, t = `ABC`)

Cửa sổ trượt với biến `con_thieu` = số ký tự của t chưa có trong cửa sổ (tính cả lặp):
- **Mở rộng phải** cho tới khi `con_thieu = 0` (cửa sổ đủ).
- **Thu hẹp trái** chừng nào còn đủ; mỗi lần đủ thì ghi nhận độ dài.

| Cửa sổ đủ (trước khi thu hẹp hết mức) | Thu hẹp được thành | Độ dài |
|---|---|---|
| `ADOBEC` (vị trí 1–6) | `ADOBEC` (bỏ A thì thiếu A) | 6 |
| `ADOBECODEBA` (1–11) | `CODEBA` (6–11) | 6 |
| `ODEBANC` (7–13) | `BANC` (10–13) | **4** |

Kết quả **`BANC`**.

Mỗi vị trí vào và ra cửa sổ tối đa một lần → O(|s| + |t|).

### Bảng test Bài 29

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>ADOBECODEBANC ABC</code> | <code>BANC</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>a aa</code> | <code>KHONG CO</code> | t dài hơn s |
| 3 | <code>aab aaa</code> | <code>KHONG CO</code> | t có ký tự lặp, s không đủ |
| 4 | <code>aaflslflsldkalskaaa aaa</code> | <code>aaa</code> | t có ký tự lặp, s đủ |
| 5 | <code>abc abc</code> | <code>abc</code> | s bằng t |
| 6 | <code>aAbBcC AC</code> | <code>AbBcC</code> | Phân biệt chữ hoa, chữ thường |
| 7 | <code>abcab ab</code> | <code>ab</code> | Nhiều cửa sổ cùng độ dài nhỏ nhất: lấy cửa sổ trái nhất |
| 8 | <code>xyz a</code> | <code>KHONG CO</code> | Không có ký tự nào của t trong s |
| 9 | *Test lớn — code sinh ở dưới bảng* | <code>cadjgbcfahiaegjehfdbia</code> | Test lớn: s dài 200000 |

**Code sinh input test 9** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(29)
s = "".join(random.choice("abcdefghij") for _ in range(200000))
print(s, "abcdefghijabcdefghijaa")
```

---

## Bài 30. Đếm chuỗi con tuyệt vời

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Bitmask chẵn lẻ + tiền tố*

Một chuỗi gọi là **"tuyệt vời"** nếu **nhiều nhất một** chữ cái xuất hiện **số lẻ lần** (những chuỗi này có thể sắp xếp lại thành chuỗi đối xứng). Cho chuỗi s chỉ gồm các chữ cái từ `a` đến `j`, đếm số **chuỗi con liên tiếp khác rỗng** tuyệt vời (hai chuỗi con ở vị trí khác nhau được tính riêng).

**Input**

Một dòng: chuỗi s.

**Output**

Số chuỗi con tuyệt vời.

**Ràng buộc**

- 1 ≤ |s| ≤ 10⁵ (kết quả có thể vượt 2³¹).

**Test mẫu**

Input:

```
aba
```

Output:

```
4
```

**Giải thích test mẫu** (s = `aba`)

Chỉ cần biết **tính chẵn lẻ** của số lần mỗi chữ → mã hóa bằng một **bitmask 10 bit** (bit c = 1 nếu chữ c xuất hiện lẻ lần trong tiền tố). Chuỗi con (i, j] có trạng thái chẵn lẻ = mask[i] XOR mask[j]. Nó tuyệt vời ⇔ XOR này bằng 0 hoặc chỉ có **một bit** 1:
- mask[i] = mask[j], hoặc
- mask[i] = mask[j] XOR (1 << b) với b = 0..9.

| j | ký tự | mask[j] (nhị phân: bit b, bit a) | mask[i] cần tìm (i < j) | Tìm được | Cộng |
|---|---|---|---|---|---|
| 0 | | 00 | | | |
| 1 | a | 01 | 01, 00 (lật a), 11 (lật b) | mask[0] = 00 | 1 (`a`) |
| 2 | b | 11 | 11, 10, 01 | mask[1] = 01 | 1 (`b`) |
| 3 | a | 10 | 10, 11, 00 | mask[2] = 11, mask[0] = 00 | 2 (`a`, `aba`) |

Tổng **4**. Mảng đếm có 2¹⁰ = 1024 ô, mỗi ký tự kiểm tra 11 khóa → O(11·n).

### Bảng test Bài 30

| # | Input | Output | Trường hợp kiểm tra |
|---|---|---|---|
| 1 | <code>aba</code> | <code>4</code> | Test mẫu (giải thích ở trên) |
| 2 | <code>ab</code> | <code>2</code> | Hai chữ khác nhau |
| 3 | <code>aaaa</code> | <code>10</code> | Toàn một loại chữ: mọi chuỗi con đều tuyệt vời |
| 4 | <code>j</code> | <code>1</code> | Chỉ 1 ký tự |
| 5 | <code>abcdefghij</code> | <code>10</code> | Đủ 10 chữ cái khác nhau |
| 6 | <code>abccba</code> | <code>13</code> | Chuỗi đối xứng |
| 7 | *Test lớn — code sinh ở dưới bảng* | <code>53864928</code> | Test lớn: 100000 ký tự (kết quả vượt 2^31) |

**Code sinh input test 7** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(30)
print("".join(random.choice("abcdefghij") for _ in range(100000)))
```
