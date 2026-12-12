# 30 bài tập lập trình: Thuật toán tham lam (Python + Java)

Bộ 30 bài tập tham lam có bối cảnh thực tế, độ khó từ **trung bình** đến **khó vừa phải**. Mỗi bài có đề, định dạng input/output, ràng buộc, test mẫu được giải thích từng bước và bộ test đầy đủ (gồm các trường hợp biên và các test "bẫy" làm hỏng những cách tham lam sai). Lời giải nằm ở file `Loi_giai_thuat_toan_tham_lam.md`.

Cách kiểm tra đáp án: (1) mỗi lời giải được so với một chương trình **vét cạn** trên hàng trăm input ngẫu nhiên nhỏ; (2) cả lời giải Python và Java chạy trên toàn bộ test bên dưới và cho output giống hệt nhau.

## Quy ước chung

1. Đọc dữ liệu từ đầu vào chuẩn (stdin), ghi kết quả ra đầu ra chuẩn (stdout). Các số trong input cách nhau bởi dấu cách hoặc xuống dòng.
2. Chữ trong output viết **IN HOA, không dấu** đúng như đề yêu cầu (ví dụ `KHONG THE`).
3. Khi bài toán có nhiều phương án tối ưu, đề chỉ yêu cầu in những giá trị **duy nhất** (giá trị tối ưu, số lượng…) hoặc nêu rõ quy tắc chọn phương án, để mọi lời giải đúng cho cùng một output.
4. Chú ý kiểu dữ liệu: nhiều bài có kết quả vượt 2³¹ — dùng `long` trong Java.
5. Test có input lớn được cho dưới dạng đoạn code Python sinh input. Output quá dài chỉ hiển thị phần đầu kèm mã MD5 của toàn bộ output.

Thang độ khó: ★★ Trung bình · ★★★ Khá · ★★★★ Khó vừa.

## Mục lục

| # | Bài | Kỹ thuật chính | Độ khó |
|---|---|---|---|
| 1 | [Thuyền cứu hộ](#bài-1-thuyền-cứu-hộ) | Sắp xếp + hai con trỏ | ★★ |
| 2 | [Thối tiền vé xe buýt](#bài-2-thối-tiền-vé-xe-buýt) | Giữ trạng thái linh hoạt nhất | ★★ |
| 3 | [Giao việc cho thợ](#bài-3-giao-việc-cho-thợ) | Duyệt theo khả năng tăng dần + max-heap | ★★★ |
| 4 | [Ghép số seri lớn nhất](#bài-4-ghép-số-seri-lớn-nhất) | Sắp xếp với phép so sánh tự định nghĩa | ★★★ |
| 5 | [Xóa k chữ số trên bảng giá](#bài-5-xóa-k-chữ-số-trên-bảng-giá) | Ngăn xếp đơn điệu | ★★★ |
| 6 | [Mã lô rút gọn](#bài-6-mã-lô-rút-gọn) | Ngăn xếp đơn điệu + vị trí xuất hiện cuối | ★★★★ |
| 7 | [Phát quà theo điểm](#bài-7-phát-quà-theo-điểm) | Hai lượt quét | ★★★ |
| 8 | [Xếp lại hàng chụp ảnh](#bài-8-xếp-lại-hàng-chụp-ảnh) | Xếp người cao trước, chèn theo vị trí | ★★★ |
| 9 | [Khi nào tham lam trả tiền sai?](#bài-9-khi-nào-tham-lam-trả-tiền-sai) | Kiểm chứng tham lam bằng quy hoạch động | ★★★★ |
| 10 | [Đặt lịch hội trường](#bài-10-đặt-lịch-hội-trường) | Chọn hoạt động theo giờ kết thúc | ★★ |
| 11 | [Số phòng họp tối thiểu](#bài-11-số-phòng-họp-tối-thiểu) | Quét sự kiện (sweep line) | ★★★ |
| 12 | [Lắp camera giám sát cao tốc](#bài-12-lắp-camera-giám-sát-cao-tốc) | Phủ điểm cho đoạn: đặt tại điểm cuối | ★★★ |
| 13 | [Phủ sóng đoạn đường](#bài-13-phủ-sóng-đoạn-đường) | Phủ đoạn: chọn trạm vươn xa nhất | ★★★ |
| 14 | [Chia đợt giao hàng](#bài-14-chia-đợt-giao-hàng) | Cắt đoạn tại vị trí xuất hiện cuối | ★★★ |
| 15 | [Xếp khách ở ngân hàng nhiều quầy](#bài-15-xếp-khách-ở-ngân-hàng-nhiều-quầy) | Việc ngắn làm trước (SPT) | ★★★ |
| 16 | [Thứ tự sửa máy](#bài-16-thứ-tự-sửa-máy) | Quy tắc Smith, so sánh bằng nhân chéo | ★★★ |
| 17 | [Nộp bài tập lớn](#bài-17-nộp-bài-tập-lớn) | Hạn sớm làm trước (EDD) | ★★ |
| 18 | [Nhận đơn thiết kế](#bài-18-nhận-đơn-thiết-kế) | Hạn chót + min-heap (matroid) | ★★★ |
| 19 | [Học khóa online đúng hạn](#bài-19-học-khóa-online-đúng-hạn) | Moore–Hodgson: tham lam có hối hận | ★★★★ |
| 20 | [In và đóng bìa sách](#bài-20-in-và-đóng-bìa-sách) | Quy tắc Johnson cho 2 máy | ★★★★ |
| 21 | [Máy pha chế đồ uống](#bài-21-máy-pha-chế-đồ-uống) | Đếm khung + công thức đóng | ★★★ |
| 22 | [Lịch trực không ai trực liền hai ca](#bài-22-lịch-trực-không-ai-trực-liền-hai-ca) | Max-heap với ràng buộc kề | ★★★ |
| 23 | [Xe điện chạy quanh hồ](#bài-23-xe-điện-chạy-quanh-hồ) | Quét một lượt, loại cả đoạn xuất phát | ★★★ |
| 24 | [Tiếp tế ít lần nhất](#bài-24-tiếp-tế-ít-lần-nhất) | Max-heap các trạm đã đi qua | ★★★★ |
| 25 | [Đổ xăng rẻ nhất trên hành trình](#bài-25-đổ-xăng-rẻ-nhất-trên-hành-trình) | Nhìn trước trong tầm một bình xăng | ★★★★ |
| 26 | [Hàn nối cáp quang](#bài-26-hàn-nối-cáp-quang) | Huffman: luôn gộp hai phần nhỏ nhất | ★★★ |
| 27 | [Xe chở nông sản](#bài-27-xe-chở-nông-sản) | Cái túi phân số: tỷ lệ giá trị/khối lượng | ★★★ |
| 28 | [Quỹ đầu tư khởi nghiệp](#bài-28-quỹ-đầu-tư-khởi-nghiệp) | Hai hàng đợi: mở khóa theo vốn, chọn theo lãi | ★★★★ |
| 29 | [Kéo cáp quang liên xã](#bài-29-kéo-cáp-quang-liên-xã) | Kruskal + DSU | ★★★ |
| 30 | [Xe cứu thương](#bài-30-xe-cứu-thương) | Dijkstra + đếm số đường ngắn nhất | ★★★ |

---

## Bài 1. Thuyền cứu hộ

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Sắp xếp + hai con trỏ*

Đội cứu hộ trên sông cần đưa n người vào bờ bằng các thuyền cứu sinh. Mỗi thuyền chở **tối đa 2 người** và tổng cân nặng không vượt quá L kg. Số thuyền là không giới hạn nhưng mỗi chuyến tốn nhiên liệu, nên đội muốn dùng **ít thuyền nhất**.

Nếu có người nặng hơn L thì không thể cứu bằng loại thuyền này: in `KHONG THE`.

**Input**

- Dòng 1: `n L`.
- Dòng 2: n số nguyên — cân nặng từng người.

**Output**

Số thuyền ít nhất, hoặc `KHONG THE`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ cân nặng, L ≤ 10⁹.

**Test mẫu**

Input:

```
5 100
60 40 75 25 90
```

Output:

```
3
```

**Giải thích test mẫu**

Sắp xếp cân nặng: 25, 40, 60, 75, 90. Dùng hai con trỏ: `i` ở người nhẹ nhất, `j` ở người nặng nhất.

| Bước | Nhẹ nhất (i) | Nặng nhất (j) | Tổng | Quyết định | Số thuyền |
|---|---|---|---|---|---|
| 1 | 25 | 90 | 115 > 100 | 90 đi một mình | 1 |
| 2 | 25 | 75 | 100 ≤ 100 | 25 và 75 đi chung | 2 |
| 3 | 40 | 60 | 100 ≤ 100 | 40 và 60 đi chung | 3 |

Kết quả **3** thuyền.

Vì sao tham lam đúng? Người nặng nhất kiểu gì cũng phải lên một thuyền. Nếu người nhẹ nhất không đi cùng được với anh ta thì **không ai** đi cùng được, nên anh ta đi một mình. Nếu đi cùng được, ghép với người nhẹ nhất không bao giờ thiệt: người nhẹ nhất là người "dễ ghép" nhất nhưng cũng là người ít "chiếm chỗ" nhất — đổi chỗ anh ta với bạn đồng hành trong bất kỳ phương án tối ưu nào cũng vẫn hợp lệ.

### Bộ test Bài 1

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 người**

Input:

```
1 50
50
```

Output:

```
1
```

**Test 3 — Có người nặng hơn sức chở**

Input:

```
3 100
30 101 20
```

Output:

```
KHONG THE
```

**Test 4 — Mọi cặp vừa khít đúng L**

Input:

```
6 100
50 50 30 70 10 90
```

Output:

```
3
```

**Test 5 — Ai cũng nặng hơn L/2: mỗi người một thuyền**

Input:

```
4 100
51 60 99 70
```

Output:

```
4
```

**Test 6 — Số người lẻ, người nhẹ nhất ghép được với nhiều người**

Input:

```
5 10
1 9 9 9 2
```

Output:

```
4
```

**Test 7 — Mọi người bằng nhau**

Input:

```
7 20
10 10 10 10 10 10 10
```

Output:

```
4
```

**Test 8 — Không nên ghép "người nặng với người nặng" kiểu tham lam sai**

Input:

```
4 10
3 5 5 7
```

Output:

```
2
```

**Test 9 — Test lớn: 100000 người, cân nặng ngẫu nhiên**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(1)
n, L = 100000, 1000000000
print(n, L)
print(" ".join(str(random.randint(1, L)) for _ in range(n)))
```

Output:

```
50115
```

---

## Bài 2. Thối tiền vé xe buýt

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Giữ trạng thái linh hoạt nhất*

Xe buýt bán vé giá **10 nghìn đồng**. Khách trả bằng tờ 10, 20 hoặc 50 nghìn. Phụ xe phải thối tiền thừa ngay bằng số tờ 10 và 20 nghìn đang có trong túi (tờ 50 nghìn thu được thì không dùng để thối vì ai cũng trả bằng tờ nhỏ hơn hoặc bằng nó).

- Khách đưa 10: không cần thối.
- Khách đưa 20: thối 10 (một tờ 10).
- Khách đưa 50: thối 40 — có thể là 20 + 20, 20 + 10 + 10, hoặc 10 + 10 + 10 + 10.

Ban đầu phụ xe có a tờ 10 nghìn và b tờ 20 nghìn. Khách lên xe theo đúng thứ tự cho trước. Phụ xe được **tự chọn cách thối** mỗi lần, và muốn phục vụ được càng nhiều khách liên tiếp càng tốt.

**Output**:

- Nếu có cách phục vụ hết mọi khách: dòng 1 `DUOC`, dòng 2 là số tờ 10, 20, 50 nghìn còn lại khi phụ xe thối sao cho **giữ lại nhiều tờ 10 nghìn nhất**.
- Nếu không: `KHONG DUOC k` — k là thứ tự (từ 1) của khách đầu tiên **chắc chắn** không thể thối tiền, dù trước đó phụ xe đã chọn cách thối khôn ngoan nhất.

**Input**

- Dòng 1: `a b n`.
- Dòng 2: n số (10, 20 hoặc 50) — tờ tiền từng khách đưa.

**Ràng buộc**

- 0 ≤ a, b ≤ 10⁹; 0 ≤ n ≤ 10⁵.

**Test mẫu**

Input:

```
0 0 6
10 10 20 10 50 20
```

Output:

```
KHONG DUOC 6
```

**Giải thích test mẫu** (túi rỗng, 6 khách: 10 10 20 10 50 20)

| Khách | Đưa | Thối | Tờ 10 | Tờ 20 | Tờ 50 |
|---|---|---|---|---|---|
| 1 | 10 | — | 1 | 0 | 0 |
| 2 | 10 | — | 2 | 0 | 0 |
| 3 | 20 | 10 | 1 | 1 | 0 |
| 4 | 10 | — | 2 | 1 | 0 |
| 5 | 50 | 40 = **20 + 10 + 10** (chỉ có 1 tờ 20) | 0 | 0 | 1 |
| 6 | 20 | cần 1 tờ 10 nhưng hết → **không thối được** | | | |

Kết quả: `KHONG DUOC 6`. Kiểm tra: ở khách 5 không còn cách thối nào khác (chỉ có 2 tờ 10 + 1 tờ 20), nên không có chiến lược nào cứu được khách 6.

Chiến lược tham lam: **khi thối 40, dùng tờ 20 trước**. Tờ 10 dùng được cho cả hai kiểu thối (10 và 40), còn tờ 20 chỉ dùng được khi thối 40 — vì vậy giữ tờ 10 lại luôn có lợi hơn.

### Bộ test Bài 2

Test 1 là test mẫu ở trên.

**Test 2 — Khách đầu tiên đưa 50 nghìn khi ngăn kéo rỗng**

Input:

```
0 0 2
50 10
```

Output:

```
KHONG DUOC 1
```

**Test 3 — Phải thối 40k bằng 20k + 10k + 10k**

Input:

```
2 1 1
50
```

Output:

```
DUOC
0 0 1
```

**Test 4 — Chỉ có tờ 10k: thối 40k bằng 4 tờ 10k**

Input:

```
4 0 2
50 20
```

Output:

```
KHONG DUOC 2
```

**Test 5 — Chọn sai (dùng 10k thay vì 20k) sẽ làm hỏng khách sau**

Input:

```
4 2 3
50 20 20
```

Output:

```
DUOC
2 2 1
```

**Test 6 — Khách đưa 20k khi chỉ có tờ 20k**

Input:

```
0 5 1
20
```

Output:

```
KHONG DUOC 1
```

**Test 7 — Không có khách nào**

Input:

```
3 1 0
```

Output:

```
DUOC
3 1 0
```

**Test 8 — Tất cả khách đưa đúng tiền**

Input:

```
0 0 5
10 10 10 10 10
```

Output:

```
DUOC
5 0 0
```

**Test 9 — Test lớn: 100000 khách ngẫu nhiên, vốn ban đầu dồi dào**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(2)
n = 100000
print(30000, 30000, n)
print(" ".join(random.choice(["10", "10", "20", "50"]) for _ in range(n)))
```

Output:

```
DUOC
54454 5148 25050
```

---

## Bài 3. Giao việc cho thợ

*Độ khó: ★★★ (Khá) · Kỹ thuật: Duyệt theo khả năng tăng dần + max-heap*

Sàn việc làm tự do có n đơn việc, đơn i có **độ khó** dᵢ và **tiền công** pᵢ. Có m thợ, thợ j có **tay nghề** aⱼ và làm được đơn i khi dᵢ ≤ aⱼ. Mỗi thợ nhận **tối đa một** đơn, mỗi đơn chỉ giao cho **tối đa một** thợ. Hãy giao việc sao cho **tổng tiền công lớn nhất**.

**Input**

- Dòng 1: `n m`.
- n dòng: `d p`.
- Dòng cuối: m số — tay nghề các thợ.

**Output**

Một dòng: `tổng_tiền số_đơn_được_giao`. (Có thể chứng minh mọi phương án tối ưu giao cùng một số đơn.)

**Ràng buộc**

- 1 ≤ n, m ≤ 10⁵; 1 ≤ d, a ≤ 10⁹; 1 ≤ p ≤ 10⁹.

**Test mẫu**

Input:

```
4 3
2 100
5 300
5 250
9 500
4 6 1
```

Output:

```
400 2
```

**Giải thích test mẫu**

Đơn (độ khó, tiền): (2; 100), (5; 300), (5; 250), (9; 500). Thợ: 4, 6, 1 → sắp xếp tăng dần: 1, 4, 6.

| Thợ | Đơn mới làm được (đưa vào "rổ") | Rổ đơn đang chờ | Nhận đơn |
|---|---|---|---|
| 1 | — (không đơn nào có độ khó ≤ 1) | trống | không nhận |
| 4 | (2; 100) | {100} | 100 |
| 6 | (5; 300), (5; 250) | {300, 250} | 300 |

Đơn (9; 500) không ai làm được. Tổng = 100 + 300 = **400**, giao **2** đơn.

Vì sao xét thợ **từ yếu đến mạnh** và mỗi thợ lấy đơn đắt nhất trong khả năng? Mọi đơn thợ yếu làm được thì thợ mạnh hơn cũng làm được. Nếu thợ yếu nhất lấy đơn đắt nhất mà mình làm được thì không làm hỏng phương án nào: trong một phương án tối ưu, nếu đơn đó do thợ khác làm, ta đổi hai đơn cho nhau mà tổng không giảm.

Còn nếu xét thợ **mạnh nhất trước** sẽ sai: thợ mạnh "cướp" mất đơn mà thợ yếu cũng làm được (test số 2).

### Bộ test Bài 3

Test 1 là test mẫu ở trên.

**Test 2 — Thợ giỏi nhất không nên lấy việc "ngon" mà thợ yếu cũng làm được**

Input:

```
2 2
1 10
10 5
10 1
```

Output:

```
15 2
```

**Test 3 — Không thợ nào làm được việc nào**

Input:

```
2 2
50 100
60 200
10 20
```

Output:

```
0 0
```

**Test 4 — Nhiều thợ hơn việc**

Input:

```
2 5
3 7
1 4
5 5 5 5 5
```

Output:

```
11 2
```

**Test 5 — Nhiều việc cùng độ khó, chỉ một thợ**

Input:

```
4 1
3 10
3 40
3 20
3 30
3
```

Output:

```
40 1
```

**Test 6 — Tiền công lớn (tổng vượt 2^31)**

Input:

```
3 3
1 1000000000
1 1000000000
1 1000000000
1 1 1
```

Output:

```
3000000000 3
```

**Test 7 — Thợ có tay nghề đúng bằng độ khó**

Input:

```
3 3
10 5
20 6
30 7
10 20 30
```

Output:

```
18 3
```

**Test 8 — Test lớn: 100000 việc, 100000 thợ**

Input lớn (100 002 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(3)
n = m = 100000
print(n, m)
for _ in range(n):
    print(random.randint(1, 10**9), random.randint(1, 10**9))
print(" ".join(str(random.randint(1, 10**9)) for _ in range(m)))
```

Output:

```
49898267533011 99849
```

---

## Bài 4. Ghép số seri lớn nhất

*Độ khó: ★★★ (Khá) · Kỹ thuật: Sắp xếp với phép so sánh tự định nghĩa*

Một hãng in vé số muốn in số seri đặc biệt bằng cách **ghép nối** n mảnh số (mỗi mảnh là một số nguyên không âm, giữ nguyên các chữ số) theo một thứ tự nào đó, sao cho số thu được **lớn nhất**.

Ví dụ với 3 mảnh 3, 30, 34: các cách ghép cho 33034, 33430, 30334, 30343, 34330, 34303 — lớn nhất là **34330**.

Nếu kết quả bắt đầu bằng chữ số 0 (tức mọi mảnh đều bằng 0) thì in đúng một chữ số `0`.

**Input**

- Dòng 1: số nguyên n.
- Dòng 2: n số nguyên không âm (không có số 0 thừa ở đầu, tối đa 18 chữ số mỗi số).

**Output**

Số lớn nhất ghép được.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵.

**Test mẫu**

Input:

```
5
3 30 34 5 9
```

Output:

```
9534330
```

**Giải thích test mẫu** (3 30 34 5 9)

Quy tắc so sánh: mảnh x đứng trước mảnh y nếu **xy > yx** (ghép thử hai cách rồi so sánh).

- 9 và 5: 95 > 59 → 9 trước 5.
- 5 và 34: 534 > 345 → 5 trước 34.
- 34 và 3: 343 > 334 → 34 trước 3.
- 3 và 30: 330 > 303 → 3 trước 30.

Thứ tự: 9, 5, 34, 3, 30 → **9534330**.

Hai cách sắp xếp "tự nhiên" đều sai:
- Theo giá trị số giảm dần: 34, 30, 9, 5, 3 → 34309**53** — nhỏ hơn hẳn.
- Theo chuỗi giảm dần (từ điển): 9, 5, 34, 30, 3 → 9534**303** < 9534330, vì so sánh chuỗi đặt "30" trước "3".

### Bộ test Bài 4

Test 1 là test mẫu ở trên.

**Test 2 — Toàn số 0**

Input:

```
3
0 0 0
```

Output:

```
0
```

**Test 3 — Có số 0 nhưng không phải toàn bộ**

Input:

```
3
0 10 0
```

Output:

```
1000
```

**Test 4 — Một số là tiền tố của số kia: 121 và 12**

Input:

```
2
121 12
```

Output:

```
12121
```

**Test 5 — 8, 89, 898**

Input:

```
3
8 89 898
```

Output:

```
898988
```

**Test 6 — Chỉ 1 số**

Input:

```
1
2026
```

Output:

```
2026
```

**Test 7 — Số rất dài (18 chữ số)**

Input:

```
3
999999999999999999 9 99
```

Output:

```
999999999999999999999
```

**Test 8 — Các số giống nhau**

Input:

```
4
7 7 7 7
```

Output:

```
7777
```

**Test 9 — So sánh theo độ dài là sai: 9 phải đứng trước 91**

Input:

```
3
91 9 911
```

Output:

```
991911
```

**Test 10 — Ngẫu nhiên: 100 số từ 0 đến 10^6**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(4)
n = 100
print(n)
print(" ".join(str(random.randint(0, 10**6)) for _ in range(n)))
```

Output:

```
990461988764987975979986972528962545953019944769368692517692280090945290930907525896163889747889238885825881288869185867037857612852064850138458368393358393308361248176228023788023317674477562507561739148704330697466718106574316567766352816280056170560017057608957424056274956059154561554407653306753053050214049659248572485144473298453384519814443144340534210984152974067763904823777443537923269063249013199323180313148303061233037103034323022032940552935982901222849482744322728962722682688526096225933624751424455423270822481520779204603202831186426181051172824169156162500111341108177
```

---

## Bài 5. Xóa k chữ số trên bảng giá

*Độ khó: ★★★ (Khá) · Kỹ thuật: Ngăn xếp đơn điệu*

Một cửa hàng niêm yết giá là một dãy chữ số. Trong ngày khuyến mãi, mỗi khách được **xóa đúng k chữ số** bất kỳ trên bảng giá (các chữ số còn lại giữ nguyên thứ tự) và trả số tiền là số thu được. Hãy tìm số tiền **nhỏ nhất** có thể.

Kết quả bỏ các chữ số 0 ở đầu; nếu không còn chữ số nào thì kết quả là `0`.

**Input**

Một dòng: chuỗi chữ số s và số nguyên k.

**Output**

Số nhỏ nhất sau khi xóa đúng k chữ số.

**Ràng buộc**

- 1 ≤ |s| ≤ 2·10⁵; 0 ≤ k ≤ |s|.

**Test mẫu**

Input:

```
1432219 3
```

Output:

```
1219
```

**Giải thích test mẫu** (s = 1432219, k = 3)

Nguyên tắc tham lam: chữ số **bên trái có trọng số lớn hơn** mọi chữ số bên phải cộng lại. Vì vậy, đi từ trái sang phải, hễ gặp một chữ số **nhỏ hơn** chữ số ngay trước nó (trong kết quả đang xây) thì xóa chữ số trước đó — miễn là còn lượt xóa. Dùng ngăn xếp:

| Đọc | Ngăn xếp trước | Thao tác | Ngăn xếp sau | k còn |
|---|---|---|---|---|
| 1 | — | đẩy | 1 | 3 |
| 4 | 1 | đẩy | 1 4 | 3 |
| 3 | 1 4 | 3 < 4 → xóa 4, đẩy 3 | 1 3 | 2 |
| 2 | 1 3 | 2 < 3 → xóa 3, đẩy 2 | 1 2 | 1 |
| 2 | 1 2 | đẩy | 1 2 2 | 1 |
| 1 | 1 2 2 | 1 < 2 → xóa 2, đẩy 1 | 1 2 1 | 0 |
| 9 | 1 2 1 | hết lượt xóa, đẩy | 1 2 1 9 | 0 |

Kết quả **1219**. Nếu đọc hết mà vẫn còn lượt xóa (dãy không giảm, ví dụ 123456) thì xóa các chữ số ở **cuối**.

### Bộ test Bài 5

Test 1 là test mẫu ở trên.

**Test 2 — Sau khi xóa còn số 0 ở đầu**

Input:

```
10200 1
```

Output:

```
200
```

**Test 3 — Xóa hết các chữ số**

Input:

```
12345 5
```

Output:

```
0
```

**Test 4 — Dãy tăng dần: phải xóa ở cuối**

Input:

```
123456 2
```

Output:

```
1234
```

**Test 5 — Dãy giảm dần: xóa ở đầu**

Input:

```
987654 2
```

Output:

```
7654
```

**Test 6 — Không xóa chữ số nào (k = 0)**

Input:

```
5021 0
```

Output:

```
5021
```

**Test 7 — Toàn chữ số giống nhau**

Input:

```
77777 3
```

Output:

```
77
```

**Test 8 — Kết quả toàn số 0**

Input:

```
100000 1
```

Output:

```
0
```

**Test 9 — Test lớn: 200000 chữ số**

Input lớn (1 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(5)
n = 200000
print("".join(random.choice("0123456789") for _ in range(n)), 100000)
```

Output dài (1 dòng, 88 962 ký tự) — chỉ hiển thị phần đầu. Kiểm tra toàn bộ bằng `md5sum output.txt` → `2e88b1b859f81d0aae9f86e3b462a1ed`.

```
222213690387641070301708549767631264228678728870869805692305488140245575605976591866792477204892807420303274867003227486181210941160040126758055166717170664825229748854033463949522262216661142895857985596760177780256672741989853918043880564090589140680353243259866804176465621712953630340406370599556 …
```

---

## Bài 6. Mã lô rút gọn

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Ngăn xếp đơn điệu + vị trí xuất hiện cuối*

Băng chuyền trong kho đọc được một chuỗi mã nhóm hàng (mỗi mã là một chữ cái thường). Hệ thống cần tạo **mã lô rút gọn**: một dãy con (giữ nguyên thứ tự xuất hiện) chứa **mỗi mã đúng một lần**, và trong mọi cách chọn như vậy thì chọn chuỗi **nhỏ nhất theo thứ tự từ điển**.

Ví dụ với `bcabc`: các dãy con chứa đủ a, b, c đúng một lần gồm `bca`, `bac`, `cab`, `abc`… — nhỏ nhất là `abc`.

**Input**

Một dòng: chuỗi s gồm chữ cái thường.

**Output**

Mã lô rút gọn.

**Ràng buộc**

- 1 ≤ |s| ≤ 2·10⁵.

**Test mẫu**

Input:

```
cbacdcbc
```

Output:

```
acdb
```

**Giải thích test mẫu** (s = cbacdcbc)

Vị trí xuất hiện **cuối cùng** (đếm từ 0): a → 2, b → 6, c → 7, d → 4.

Đi từ trái sang phải với một ngăn xếp. Ký tự đã có trong ngăn xếp thì bỏ qua. Trước khi đẩy ký tự c, nếu đỉnh ngăn xếp **lớn hơn** c và đỉnh đó **còn xuất hiện lại phía sau** thì bỏ đỉnh đi (lát nữa lấy lại nó ở vị trí muộn hơn).

| i | Ký tự | Thao tác | Ngăn xếp |
|---|---|---|---|
| 0 | c | đẩy | c |
| 1 | b | b < c và c còn ở vị trí 7 → bỏ c; đẩy b | b |
| 2 | a | a < b và b còn ở vị trí 6 → bỏ b; đẩy a | a |
| 3 | c | đẩy | a c |
| 4 | d | đẩy | a c d |
| 5 | c | đã có, bỏ qua | a c d |
| 6 | b | b < d nhưng d **không** còn xuất hiện sau vị trí 6 → giữ d; đẩy b | a c d b |
| 7 | c | đã có, bỏ qua | a c d b |

Kết quả **acdb**. Lưu ý ở bước 6 ta không thể bỏ d — nếu bỏ thì mã lô thiếu d.

### Bộ test Bài 6

Test 1 là test mẫu ở trên.

**Test 2 — Giữ nguyên thứ tự tương đối bắt buộc**

Input:

```
bcabc
```

Output:

```
abc
```

**Test 3 — Chỉ một ký tự**

Input:

```
z
```

Output:

```
z
```

**Test 4 — Toàn một loại ký tự**

Input:

```
aaaaa
```

Output:

```
a
```

**Test 5 — Mọi ký tự đã khác nhau (giảm dần)**

Input:

```
dcba
```

Output:

```
dcba
```

**Test 6 — Ký tự nhỏ xuất hiện ở cuối, không được bỏ ký tự lớn chỉ xuất hiện một lần**

Input:

```
cdadabcc
```

Output:

```
adbc
```

**Test 7 — Bỏ được rồi lại phải giữ**

Input:

```
abacb
```

Output:

```
abc
```

**Test 8 — Đủ 26 chữ cái xáo trộn, lặp 2 lần**

Input:

```
qwertyuiopasdfghjklzxcvbnmmnbvcxzlkjhgfdsapoiuytrewq
```

Output:

```
abmnvcxzlkjhgfdspoiuytrewq
```

**Test 9 — Test lớn: 200000 ký tự ngẫu nhiên**

Input lớn (1 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(6)
print("".join(random.choice("abcdefghijklmnopqrstuvwxyz") for _ in range(200000)))
```

Output:

```
abcdefghijklmnopqrstuvwxyz
```

---

## Bài 7. Phát quà theo điểm

*Độ khó: ★★★ (Khá) · Kỹ thuật: Hai lượt quét*

Cô giáo phát quà cuối năm cho n học sinh **đứng thành một hàng**, mỗi em có điểm tổng kết dᵢ. Quy tắc:

1. Mỗi em nhận **ít nhất 1** phần quà.
2. Em nào có điểm **cao hơn** bạn **đứng ngay cạnh** thì phải nhận **nhiều quà hơn** bạn đó.

Hai bạn cạnh nhau cùng điểm thì không có ràng buộc gì giữa hai bạn. Tính **tổng số quà ít nhất** và số quà của từng em. (Phương án ít quà nhất là duy nhất.)

**Input**

- Dòng 1: số nguyên n.
- Dòng 2: n số nguyên — điểm theo thứ tự đứng.

**Output**

- Dòng 1: tổng số quà ít nhất.
- Dòng 2: số quà của từng em theo thứ tự đứng.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ dᵢ ≤ 10⁹.

**Test mẫu**

Input:

```
6
5 3 8 8 2 9
```

Output:

```
10
2 1 2 2 1 2
```

**Giải thích test mẫu** (điểm 5 3 8 8 2 9)

Ràng buộc "hơn bạn bên trái" và "hơn bạn bên phải" độc lập nhau, nên xử lý bằng **hai lượt quét**:

| Vị trí | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Điểm | 5 | 3 | 8 | 8 | 2 | 9 |
| Lượt trái → phải (hơn bạn trái thì +1) | 1 | 1 | 2 | 1 | 1 | 2 |
| Lượt phải → trái (hơn bạn phải thì ≥ bạn phải + 1) | **2** | 1 | 2 | **2** | 1 | 2 |

- Em 1 (5 điểm) hơn em 2 (3 điểm) → phải nhận hơn em 2 → 2.
- Em 3 và em 4 cùng 8 điểm: **không** cần nhiều hơn nhau. Em 3 nhận 2 vì hơn em 2; em 4 nhận 2 vì hơn em 5 (2 điểm).
- Em 6 (9 điểm) hơn em 5 → 2.

Tổng = 2 + 1 + 2 + 2 + 1 + 2 = **10**.

### Bộ test Bài 7

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 học sinh**

Input:

```
1
7
```

Output:

```
1
1
```

**Test 3 — Điểm tăng dần**

Input:

```
5
1 2 3 4 5
```

Output:

```
15
1 2 3 4 5
```

**Test 4 — Điểm giảm dần**

Input:

```
5
9 7 5 3 1
```

Output:

```
15
5 4 3 2 1
```

**Test 5 — Mọi điểm bằng nhau**

Input:

```
4
6 6 6 6
```

Output:

```
4
1 1 1 1
```

**Test 6 — Đỉnh núi: hai sườn dài ngắn khác nhau**

Input:

```
7
1 2 3 9 4 3 2
```

Output:

```
16
1 2 3 4 3 2 1
```

**Test 7 — Thung lũng và điểm bằng nhau xen kẽ**

Input:

```
8
5 5 4 3 3 4 5 5
```

Output:

```
14
1 3 2 1 1 2 3 1
```

**Test 8 — Test lớn: 100000 học sinh**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(7)
n = 100000
print(n)
print(" ".join(str(random.randint(0, 10)) for _ in range(n)))
```

Output dài (2 dòng, 200 007 ký tự) — chỉ hiển thị phần đầu. Kiểm tra toàn bộ bằng `md5sum output.txt` → `d94fe8643ff31405141de206e0758c8e`.

```
188863
2 1 2 3 1 2 3 1 2 3 1 3 2 1 2 3 2 1 2 1 3 2 1 2 1 2 3 3 2 1 2 3 2 1 2 1 2 1 2 3 1 2 1 2 1 2 3 2 1 2 1 2 1 2 1 2 1 2 1 2 1 2 4 3 2 1 2 6 5 4 3 2 1 2 1 2 1 3 2 1 2 1 2 1 1 3 2 1 2 1 3 2 1 2 1 2 3 1 1 1 2 1 3 2 1 1 2 3 4 2 1 2 3 1 3 2 1 2 3 2 1 3 2 1 2 1 2 1 2 3 1 2 3 1 2 1 2 3 1 3 2 1 2 3 1 2 …
```

---

## Bài 8. Xếp lại hàng chụp ảnh

*Độ khó: ★★★ (Khá) · Kỹ thuật: Xếp người cao trước, chèn theo vị trí*

Lớp tốt nghiệp đứng chụp ảnh thành một hàng dọc, nhưng thợ ảnh làm rơi danh sách thứ tự. Mỗi bạn chỉ còn nhớ hai số: chiều cao của mình h và **số bạn đứng trước mình có chiều cao ≥ h** (gọi là k). Hãy khôi phục lại hàng.

Dữ liệu đảm bảo hợp lệ (tồn tại đúng một cách xếp).

**Input**

- Dòng 1: số nguyên n.
- n dòng: `h k` (theo thứ tự bất kỳ).

**Output**

n dòng `h k` theo đúng thứ tự trong hàng, từ người đứng đầu.

**Ràng buộc**

- 1 ≤ n ≤ 2000; 1 ≤ h ≤ 10⁹; 0 ≤ k < n.

**Test mẫu**

Input:

```
6
7 0
4 4
7 1
5 0
6 1
5 2
```

Output:

```
5 0
7 0
5 2
6 1
4 4
7 1
```

**Giải thích test mẫu**

Ý tưởng tham lam: xếp **người cao trước**. Khi chèn một người có chiều cao h, mọi người đã trong hàng đều cao ≥ h, còn những người thấp hơn chèn sau sẽ **không làm thay đổi** giá trị k của anh ta (vì k chỉ đếm người cao ≥ h). Vậy chỉ cần chèn anh ta vào **đúng vị trí k**.

Sắp xếp: chiều cao giảm dần, cùng chiều cao thì k tăng dần → (7,0), (7,1), (6,1), (5,0), (5,2), (4,4).

| Chèn | Vị trí | Hàng sau khi chèn |
|---|---|---|
| (7,0) | 0 | (7,0) |
| (7,1) | 1 | (7,0) (7,1) |
| (6,1) | 1 | (7,0) **(6,1)** (7,1) |
| (5,0) | 0 | **(5,0)** (7,0) (6,1) (7,1) |
| (5,2) | 2 | (5,0) (7,0) **(5,2)** (6,1) (7,1) |
| (4,4) | 4 | (5,0) (7,0) (5,2) (6,1) **(4,4)** (7,1) |

Kiểm tra (5,2): trước bạn này có (5,0) và (7,0) — cả hai cao ≥ 5 → đúng 2. Vì sao cùng chiều cao phải chèn k nhỏ trước? Bạn (5,2) phải đếm cả bạn (5,0) đứng trước mình, nên (5,0) phải có mặt trong hàng trước khi chèn (5,2).

### Bộ test Bài 8

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 người**

Input:

```
1
165 0
```

Output:

```
165 0
```

**Test 3 — Mọi người cao bằng nhau**

Input:

```
4
160 3
160 0
160 2
160 1
```

Output:

```
160 0
160 1
160 2
160 3
```

**Test 4 — Hàng đã đúng thứ tự từ cao xuống thấp**

Input:

```
4
180 0
170 1
160 2
150 3
```

Output:

```
180 0
170 1
160 2
150 3
```

**Test 5 — Thấp đứng đầu, cao đứng cuối (mọi k bằng 0)**

Input:

```
4
175 0
150 0
160 0
170 0
```

Output:

```
150 0
160 0
170 0
175 0
```

**Test 6 — Nhiều người trùng chiều cao xen kẽ**

Input:

```
7
5 0
5 2
3 0
3 4
5 1
6 0
2 6
```

Output:

```
3 0
5 0
5 1
5 2
3 4
6 0
2 6
```

**Test 7 — Ngẫu nhiên: 2000 người**

Input lớn (2 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(8)
n = 2000
h = [random.randint(140, 190) for _ in range(n)]
out = [f"{h[i]} {sum(1 for j in range(i) if h[j] >= h[i])}" for i in range(n)]
random.shuffle(out)
print(n)
print("\n".join(out))
```

Output dài (2000 dòng, 15 874 ký tự) — chỉ hiển thị phần đầu. Kiểm tra toàn bộ bằng `md5sum output.txt` → `c7afc0896eb310e55157bfb4d60849c7`.

```
154 0
163 0
164 0
148 3
152 3
185 0
142 6
145 6
148 6
155 3
172 1
153 6
165 2
181 1
141 14
169 3
171 3
169 5
164 8
171 4
176 2
152 16
165 9
145 21
171 6
154 16
188 0
141 27
184 2
157 16
173 5
166 12
170 10
164 18
186 1
147 30
182 4
156 23
146 33
144 36
164 21
179 6
164 23
146 37
182 5
143 42
161 …
```

---

## Bài 9. Khi nào tham lam trả tiền sai?

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Kiểm chứng tham lam bằng quy hoạch động*

Một nước muốn thiết kế hệ mệnh giá tiền xu mới gồm m mệnh giá c₁ = 1 < c₂ < … < cₘ. Máy bán hàng tự động sẽ trả tiền thừa bằng **thuật toán tham lam**: luôn lấy đồng mệnh giá **lớn nhất** không vượt quá số tiền còn thiếu.

Với hệ tiền Việt Nam (1, 2, 5, 10, 20, 50, … nghìn) cách này luôn cho **ít đồng nhất**. Nhưng không phải hệ nào cũng vậy: với hệ {1, 3, 4} và số tiền 6, tham lam trả 4 + 1 + 1 (3 đồng) trong khi tối ưu là 3 + 3 (2 đồng).

Hệ mệnh giá gọi là **chuẩn** nếu tham lam luôn tối ưu với mọi số tiền. Hãy:

1. Kiểm tra hệ có chuẩn không; nếu không, tìm **số tiền nhỏ nhất** x làm tham lam thất bại, cùng số đồng của tham lam và số đồng tối ưu tại x.
2. Với q số tiền cho trước, in số đồng tham lam dùng và số đồng tối ưu.

Kết quả đã biết (Kozen & Zaks, 1994): nếu hệ không chuẩn thì phản ví dụ nhỏ nhất luôn **nhỏ hơn cₘ + cₘ₋₁**, nên chỉ cần kiểm tra các số tiền dưới ngưỡng này. Số đồng tối ưu tính bằng quy hoạch động — bài này dạy cách **kiểm chứng** một thuật toán tham lam.

**Input**

- Dòng 1: m. Dòng 2: m mệnh giá tăng dần (mệnh giá đầu tiên luôn là 1).
- Dòng 3: q. Dòng 4: q số tiền.

**Output**

- Dòng 1: `CHUAN`, hoặc `KHONG CHUAN x g o` (x là phản ví dụ nhỏ nhất, g là số đồng tham lam, o là số đồng tối ưu).
- q dòng tiếp: `g o` cho từng số tiền.

**Ràng buộc**

- 1 ≤ m ≤ 20; cₘ ≤ 5·10⁴; 1 ≤ q ≤ 10⁴; 0 ≤ số tiền ≤ 10⁵.

**Test mẫu**

Input:

```
3
1 3 4
3
6 7 12
```

Output:

```
KHONG CHUAN 6 3 2
3 2
2 2
3 3
```

**Giải thích test mẫu** (hệ {1, 3, 4})

Ngưỡng Kozen–Zaks: c₃ + c₂ = 4 + 3 = 7, chỉ cần kiểm tra x = 1 … 6.

| x | Tham lam | Số đồng | Tối ưu | Số đồng |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 |
| 2 | 1+1 | 2 | 1+1 | 2 |
| 3 | 3 | 1 | 3 | 1 |
| 4 | 4 | 1 | 4 | 1 |
| 5 | 4+1 | 2 | 4+1 | 2 |
| 6 | 4+1+1 | **3** | 3+3 | **2** |

→ `KHONG CHUAN 6 3 2`.

Các truy vấn: 6 → `3 2`; 7 → tham lam 4 + 3 = 2 đồng, tối ưu cũng 2 → `2 2`; 12 → tham lam 4 + 4 + 4 = 3 đồng, tối ưu 3 → `3 3` (tham lam vẫn có thể đúng ở một số số tiền dù hệ không chuẩn).

### Bộ test Bài 9

Test 1 là test mẫu ở trên.

**Test 2 — Hệ tiền Việt Nam (đơn vị nghìn đồng) là hệ chuẩn**

Input:

```
9
1 2 5 10 20 50 100 200 500
4
388 999 1 0
```

Output:

```
CHUAN
8 8
9 9
1 1
0 0
```

**Test 3 — Hệ xu Mỹ 1, 5, 10, 25 là hệ chuẩn**

Input:

```
4
1 5 10 25
3
30 99 41
```

Output:

```
CHUAN
2 2
9 9
4 4
```

**Test 4 — Hệ 1, 7, 10: phản ví dụ 14**

Input:

```
3
1 7 10
3
14 15 21
```

Output:

```
KHONG CHUAN 14 5 2
5 2
6 3
3 3
```

**Test 5 — Hệ xu Anh trước 1971 (1, 3, 6, 12, 24, 30)**

Input:

```
6
1 3 6 12 24 30
3
48 49 60
```

Output:

```
KHONG CHUAN 48 3 2
3 2
4 3
2 2
```

**Test 6 — Chỉ có mệnh giá 1**

Input:

```
1
1
2
0 100
```

Output:

```
CHUAN
0 0
100 100
```

**Test 7 — Hai mệnh giá luôn là hệ chuẩn**

Input:

```
2
1 9
2
17 80
```

Output:

```
CHUAN
9 9
16 16
```

**Test 8 — Hệ 1, 5, 8: phản ví dụ 10 = 5 + 5**

Input:

```
3
1 5 8
3
10 13 100
```

Output:

```
KHONG CHUAN 10 3 2
3 2
2 2
16 14
```

**Test 9 — Mệnh giá lớn: 198 = 99 + 99 nhưng tham lam cần 99 tờ**

Input:

```
5
1 99 100 2500 50000
3
99999 5000 198
```

Output:

```
KHONG CHUAN 198 99 2
45 45
2 2
99 2
```

---

## Bài 10. Đặt lịch hội trường

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Chọn hoạt động theo giờ kết thúc*

Hội trường của trường nhận đăng ký n sự kiện, sự kiện i diễn ra trong khoảng [sᵢ, eᵢ) (phút trong ngày; kết thúc lúc eᵢ). Giữa hai sự kiện liên tiếp cần **g phút dọn dẹp**: nếu một sự kiện kết thúc lúc e thì sự kiện sau chỉ được bắt đầu từ phút e + g trở đi. Hãy chọn **nhiều sự kiện nhất** có thể tổ chức.

**Input**

- Dòng 1: `n g`.
- n dòng: `s e` (s < e).

**Output**

Số sự kiện nhiều nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ g ≤ 10⁹; 0 ≤ s < e ≤ 2·10⁹.

**Test mẫu**

Input:

```
6 15
480 600
540 570
600 660
585 720
690 780
795 840
```

Output:

```
4
```

**Giải thích test mẫu** (g = 15 phút)

Quy tắc tham lam: xét sự kiện theo **giờ kết thúc sớm nhất**; chọn nếu bắt đầu không sớm hơn lúc hội trường sẵn sàng.

| Sự kiện (theo giờ kết thúc) | Hội trường sẵn sàng từ | Chọn? | Sẵn sàng tiếp từ |
|---|---|---|---|
| [540, 570) | — | ✔ | 570 + 15 = 585 |
| [480, 600) | 585 | ✘ (480 < 585) | 585 |
| [600, 660) | 585 | ✔ | 675 |
| [585, 720) | 675 | ✘ | 675 |
| [690, 780) | 675 | ✔ | 795 |
| [795, 840) | 795 | ✔ (795 ≥ 795) | 855 |

Kết quả **4** sự kiện.

Vì sao chọn kết thúc sớm nhất? Sự kiện kết thúc sớm nhất "trả lại" hội trường sớm nhất, để lại nhiều thời gian nhất cho phần còn lại. Hai cách tham lam khác đều sai: chọn sự kiện **bắt đầu sớm nhất** (test 5) hoặc **ngắn nhất** (test 6).

### Bộ test Bài 10

Test 1 là test mẫu ở trên.

**Test 2 — Không cần dọn dẹp (g = 0): sự kiện nối tiếp sát nhau được phép**

Input:

```
3 0
0 60
60 120
120 180
```

Output:

```
3
```

**Test 3 — Có dọn dẹp: sự kiện nối tiếp sát nhau KHÔNG được phép**

Input:

```
3 10
0 60
60 120
120 180
```

Output:

```
2
```

**Test 4 — Mọi sự kiện đều trùng nhau**

Input:

```
4 5
100 500
200 300
250 260
150 400
```

Output:

```
1
```

**Test 5 — Chọn sự kiện bắt đầu sớm nhất là sai**

Input:

```
3 0
0 100
10 20
30 40
```

Output:

```
2
```

**Test 6 — Chọn sự kiện ngắn nhất là sai**

Input:

```
3 0
0 50
45 60
55 110
```

Output:

```
2
```

**Test 7 — Các sự kiện giống hệt nhau**

Input:

```
4 0
10 20
10 20
10 20
10 20
```

Output:

```
1
```

**Test 8 — Chỉ 1 sự kiện**

Input:

```
1 30
0 1440
```

Output:

```
1
```

**Test 9 — Test lớn: 100000 sự kiện**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(10)
n = 100000
print(n, 7)
for _ in range(n):
    s = random.randint(0, 10**9)
    print(s, s + random.randint(1, 50000))
```

Output:

```
35616
```

---

## Bài 11. Số phòng họp tối thiểu

*Độ khó: ★★★ (Khá) · Kỹ thuật: Quét sự kiện (sweep line)*

Công ty có n cuộc họp trong ngày, cuộc họp i chiếm khoảng [sᵢ, eᵢ) (phút). Một phòng chỉ chứa một cuộc họp tại một thời điểm; cuộc họp kết thúc lúc e thì phòng dùng lại được **ngay từ phút e**. Hỏi:

1. Cần **ít nhất bao nhiêu phòng** để tổ chức mọi cuộc họp?
2. **Thời điểm sớm nhất** mà số cuộc họp diễn ra đồng thời đạt đúng con số đó (giờ cao điểm)?

**Input**

- Dòng 1: n.
- n dòng: `s e` (s < e).

**Output**

Một dòng: `so_phong thoi_diem`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ s < e ≤ 10⁹.

**Test mẫu**

Input:

```
5
540 600
555 660
600 630
615 720
660 690
```

Output:

```
3 615
```

**Giải thích test mẫu**

Biến mỗi cuộc họp thành hai sự kiện: "+1 phòng" lúc bắt đầu, "−1 phòng" lúc kết thúc. Sắp xếp theo thời gian; **cùng thời điểm thì xử lý kết thúc trước** (vì phòng trả lúc e dùng lại được ngay lúc e).

| Thời điểm | Sự kiện | Đang họp | Lớn nhất | Ghi nhận |
|---|---|---|---|---|
| 540 | bắt đầu [540, 600) | 1 | 1 | 540 |
| 555 | bắt đầu [555, 660) | 2 | 2 | 555 |
| 600 | kết thúc [540, 600) | 1 | 2 | |
| 600 | bắt đầu [600, 630) | 2 | 2 | |
| 615 | bắt đầu [615, 720) | **3** | 3 | **615** |
| 630 | kết thúc [600, 630) | 2 | 3 | |
| 660 | kết thúc [555, 660), rồi bắt đầu [660, 690) | 1 → 2 | 3 | |
| 690, 720 | kết thúc | 1 → 0 | 3 | |

Kết quả `3 615`: lúc 615 có ba cuộc họp [555, 660), [600, 630), [615, 720) cùng diễn ra.

Vì sao số phòng ít nhất bằng số cuộc họp đồng thời lớn nhất? Hiển nhiên không thể ít hơn. Và luôn đủ: xếp cuộc họp theo giờ bắt đầu, mỗi cuộc họp lấy bất kỳ phòng nào đang trống — chỉ phải mở phòng mới khi mọi phòng đều bận, tức là lúc đó số cuộc họp đồng thời bằng số phòng.

### Bộ test Bài 11

Test 1 là test mẫu ở trên.

**Test 2 — Cuộc họp kết thúc đúng lúc cuộc khác bắt đầu: dùng lại được phòng**

Input:

```
3
480 540
540 600
600 660
```

Output:

```
1 480
```

**Test 3 — Mọi cuộc họp trùng nhau**

Input:

```
4
100 200
100 200
150 160
120 180
```

Output:

```
4 150
```

**Test 4 — Chỉ 1 cuộc họp**

Input:

```
1
0 1440
```

Output:

```
1 0
```

**Test 5 — Đỉnh tải xuất hiện hai lần, in thời điểm sớm nhất**

Input:

```
4
0 10
5 15
20 30
25 35
```

Output:

```
2 5
```

**Test 6 — Lồng nhau nhiều tầng**

Input:

```
5
0 100
10 90
20 80
30 70
40 60
```

Output:

```
5 40
```

**Test 7 — Test lớn: 100000 cuộc họp**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(11)
n = 100000
print(n)
for _ in range(n):
    s = random.randint(0, 10**6)
    print(s, s + random.randint(1, 1000))
```

Output:

```
79 14624
```

---

## Bài 12. Lắp camera giám sát cao tốc

*Độ khó: ★★★ (Khá) · Kỹ thuật: Phủ điểm cho đoạn: đặt tại điểm cuối*

Sở giao thông cần giám sát n đoạn đường cao tốc hay xảy ra tai nạn; đoạn i là [aᵢ, bᵢ] (km, tính cả hai đầu). Một camera đặt tại km x giám sát được **mọi đoạn chứa x**. Tìm **số camera ít nhất** để đoạn nào cũng có ít nhất một camera.

**Input**

- Dòng 1: n.
- n dòng: `a b` (a ≤ b).

**Output**

Số camera ít nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; −10⁹ ≤ a ≤ b ≤ 10⁹.

**Test mẫu**

Input:

```
5
1 4
2 6
5 8
7 9
10 12
```

Output:

```
3
```

**Giải thích test mẫu**

Quy tắc tham lam: xét các đoạn theo **điểm cuối tăng dần**. Nếu đoạn đang xét chưa có camera, đặt camera ở **điểm cuối** của nó — đặt càng xa về bên phải càng "phủ" được nhiều đoạn phía sau.

| Đoạn (theo điểm cuối) | Camera gần nhất | Đã được giám sát? | Hành động |
|---|---|---|---|
| [1, 4] | — | chưa | đặt camera tại **4** |
| [2, 6] | 4 | 2 ≤ 4 ≤ 6 ✔ | — |
| [5, 8] | 4 | 4 < 5 ✘ | đặt camera tại **8** |
| [7, 9] | 8 | ✔ | — |
| [10, 12] | 8 | ✘ | đặt camera tại **12** |

Kết quả **3** camera.

Chứng minh ngắn: đoạn có điểm cuối nhỏ nhất bắt buộc phải có một camera trong nó. Dời camera đó về đúng điểm cuối của đoạn không làm mất đoạn nào (mọi đoạn khác có điểm cuối ≥ điểm này), nên đặt ở điểm cuối là an toàn.

### Bộ test Bài 12

Test 1 là test mẫu ở trên.

**Test 2 — Hai đoạn chạm nhau tại một điểm: 1 camera là đủ**

Input:

```
2
1 3
3 5
```

Output:

```
1
```

**Test 3 — Đoạn chỉ là một điểm**

Input:

```
3
5 5
5 5
4 6
```

Output:

```
1
```

**Test 4 — Các đoạn rời nhau hoàn toàn**

Input:

```
4
0 1
2 3
4 5
6 7
```

Output:

```
4
```

**Test 5 — Một đoạn dài bao trùm các đoạn ngắn**

Input:

```
4
0 100
10 20
30 40
50 60
```

Output:

```
3
```

**Test 6 — Tọa độ âm và lớn**

Input:

```
3
-1000000000 -5
-10 1000000000
-7 -6
```

Output:

```
1
```

**Test 7 — Sắp xếp theo điểm đầu là sai**

Input:

```
3
1 10
2 3
4 5
```

Output:

```
2
```

**Test 8 — Test lớn: 100000 đoạn**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(12)
n = 100000
print(n)
for _ in range(n):
    a = random.randint(-10**9, 10**9 - 10**5)
    print(a, a + random.randint(0, 10**5))
```

Output:

```
35536
```

---

## Bài 13. Phủ sóng đoạn đường

*Độ khó: ★★★ (Khá) · Kỹ thuật: Phủ đoạn: chọn trạm vươn xa nhất*

Nhà mạng cần phủ sóng toàn bộ đoạn đường [0, L] (km). Có n trạm có thể bật, trạm i phủ đoạn [aᵢ, bᵢ] (có thể vượt ra ngoài [0, L]). Chọn **ít trạm nhất** sao cho mọi điểm của [0, L] đều được phủ. Hai trạm phủ [0, 5] và [5, 10] được coi là liền mạch (cùng chứa điểm 5). Nếu không thể, in `-1`.

**Input**

- Dòng 1: `n L`.
- n dòng: `a b` (a < b).

**Output**

Số trạm ít nhất hoặc `-1`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ L ≤ 10⁹; −10⁹ ≤ a < b ≤ 2·10⁹.

**Test mẫu**

Input:

```
6 20
0 5
2 9
4 7
8 14
12 18
15 20
```

Output:

```
5
```

**Giải thích test mẫu** (L = 20)

Gọi P là điểm xa nhất đã được phủ liên tục từ 0 (ban đầu P = 0). Mỗi bước, trong các trạm **bắt đầu không muộn hơn P**, chọn trạm **phủ xa nhất**.

| Bước | P hiện tại | Các trạm có a ≤ P (chưa xét) | Chọn | P mới |
|---|---|---|---|---|
| 1 | 0 | [0, 5] | [0, 5] | 5 |
| 2 | 5 | [2, 9], [4, 7] | [2, 9] | 9 |
| 3 | 9 | [8, 14] | [8, 14] | 14 |
| 4 | 14 | [12, 18] | [12, 18] | 18 |
| 5 | 18 | [15, 20] | [15, 20] | 20 ≥ L |

Kết quả **5** trạm. Nếu ở bước nào đó không trạm nào vượt được P thì có một khoảng trống → `-1`.

Chọn trạm **dài nhất** trước là sai (test 7): với L = 10 và các trạm [0, 5], [5, 10], [1, 9], trạm dài nhất [1, 9] không chứa điểm 0 và vẫn cần thêm hai trạm nữa (3 trạm), trong khi chỉ cần [0, 5] + [5, 10].

### Bộ test Bài 13

Test 1 là test mẫu ở trên.

**Test 2 — Có khoảng trống không phủ được**

Input:

```
3 10
0 4
5 8
8 10
```

Output:

```
-1
```

**Test 3 — Hai trạm chạm nhau tại một điểm là liền mạch**

Input:

```
2 10
0 5
5 10
```

Output:

```
2
```

**Test 4 — Một trạm phủ cả đoạn đường**

Input:

```
4 10
-5 20
0 3
3 6
6 10
```

Output:

```
1
```

**Test 5 — Không có trạm nào phủ điểm 0**

Input:

```
2 10
1 5
4 10
```

Output:

```
-1
```

**Test 6 — Trạm phủ vượt ra ngoài hai đầu đường**

Input:

```
3 100
-50 30
20 70
60 150
```

Output:

```
3
```

**Test 7 — Chọn trạm dài nhất trước là sai**

Input:

```
3 10
0 5
5 10
1 9
```

Output:

```
2
```

**Test 8 — Test lớn: 100000 trạm**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(13)
n, L = 100000, 10**8
step = L // n
seg = []
for i in range(n):
    a = i * step - random.randint(0, 500)
    seg.append((a, a + step + random.randint(500, 3000)))
random.shuffle(seg)
print(n, L)
print("\n".join(f"{a} {b}" for a, b in seg))
```

Output:

```
43339
```

---

## Bài 14. Chia đợt giao hàng

*Độ khó: ★★★ (Khá) · Kỹ thuật: Cắt đoạn tại vị trí xuất hiện cuối*

Kho hàng xếp các kiện hàng thành một dãy trên băng chuyền, mỗi kiện có mã nhóm là một chữ cái thường. Kho muốn chia dãy thành **nhiều đợt giao nhất** (mỗi đợt là một đoạn liên tiếp) sao cho **mỗi mã nhóm chỉ xuất hiện trong một đợt** (để một khách hàng nhận đủ hàng trong một lần).

**Input**

Một dòng: chuỗi s.

**Output**

- Dòng 1: số đợt.
- Dòng 2: độ dài từng đợt theo thứ tự.

(Cách chia thành nhiều đợt nhất là duy nhất.)

**Ràng buộc**

- 1 ≤ |s| ≤ 2·10⁵.

**Test mẫu**

Input:

```
ababcbacadefegdehijhklij
```

Output:

```
3
9 7 8
```

**Giải thích test mẫu** (s = ababcbacadefegdehijhklij, 24 ký tự, chỉ số từ 0)

Vị trí cuối cùng của mỗi mã: a → 8, b → 5, c → 7, d → 14, e → 15, f → 11, g → 13, h → 19, i → 22, j → 23, k → 20, l → 21.

Đi từ trái sang phải, giữ `ket_thuc` = vị trí cuối cùng xa nhất của mọi mã đã gặp trong đợt hiện tại. Khi vị trí đang xét **bằng** `ket_thuc` thì mọi mã trong đợt đã "đóng" → cắt.

- Đợt 1: bắt đầu với `a` (cuối ở 8) → các mã b (5), c (7) không đẩy xa hơn → cắt tại 8 → độ dài **9** (`ababcbaca`).
- Đợt 2: từ 9, `d` (14), `e` (15), `f` (11), `g` (13) → cắt tại 15 → độ dài **7** (`defegde`).
- Đợt 3: từ 16, `h` (19), `i` (22), `j` (23), `k` (20), `l` (21) → cắt tại 23 → độ dài **8** (`hijhklij`).

Kết quả: `3` và `9 7 8`.

### Bộ test Bài 14

Test 1 là test mẫu ở trên.

**Test 2 — Mỗi mã chỉ xuất hiện 1 lần: mỗi ký tự một đợt**

Input:

```
abcde
```

Output:

```
5
1 1 1 1 1
```

**Test 3 — Mã đầu và mã cuối giống nhau: chỉ 1 đợt**

Input:

```
abcda
```

Output:

```
1
5
```

**Test 4 — Toàn một mã**

Input:

```
zzzz
```

Output:

```
1
4
```

**Test 5 — Chỉ 1 ký tự**

Input:

```
q
```

Output:

```
1
1
```

**Test 6 — Các nhóm lồng nhau**

Input:

```
abcbaxyzyx
```

Output:

```
2
5 5
```

**Test 7 — Test lớn: khoảng 200000 ký tự, 13 khối, mỗi khối dùng 2 chữ cái riêng**

Input lớn (1 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(14)
alpha = "abcdefghijklmnopqrstuvwxyz"
parts = []
for k in range(13):
    a, b = alpha[2 * k], alpha[2 * k + 1]
    m = 15000 + random.randint(0, 400)
    parts.append(a + "".join(random.choice(a + b) for _ in range(m)) + b)
print("".join(parts))
```

Output:

```
13
15056 15256 15242 15330 15304 15170 15086 15394 15287 15204 15264 15132 15111
```

---

## Bài 15. Xếp khách ở ngân hàng nhiều quầy

*Độ khó: ★★★ (Khá) · Kỹ thuật: Việc ngắn làm trước (SPT)*

Chi nhánh ngân hàng mở k quầy giao dịch. Sáng nay có n khách **cùng có mặt lúc mở cửa**; khách i cần tᵢ phút để được phục vụ. Thời gian chờ của một khách = thời điểm khách bắt đầu được phục vụ. Hãy xếp khách vào các quầy (và thứ tự ở mỗi quầy) sao cho **tổng thời gian chờ của mọi khách nhỏ nhất**.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n số t₁ … tₙ.

**Output**

Tổng thời gian chờ nhỏ nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ k ≤ 10⁵; 1 ≤ tᵢ ≤ 10⁴.

**Test mẫu**

Input:

```
7 2
8 3 12 5 3 20 6
```

Output:

```
39
```

**Giải thích test mẫu** (2 quầy, thời gian 8 3 12 5 3 20 6)

Tham lam: **khách làm nhanh được phục vụ trước** (Shortest Processing Time). Sắp xếp: 3, 3, 5, 6, 8, 12, 20, rồi chia **vòng tròn** cho hai quầy:

| Quầy 1 | Bắt đầu lúc (= chờ) | Quầy 2 | Bắt đầu lúc (= chờ) |
|---|---|---|---|
| 3 | 0 | 3 | 0 |
| 5 | 3 | 6 | 3 |
| 8 | 3 + 5 = 8 | 12 | 3 + 6 = 9 |
| 20 | 8 + 8 = 16 | | |
| **Tổng** | **27** | | **12** |

Tổng thời gian chờ = 27 + 12 = **39** phút.

Vì sao? Thời gian phục vụ của một khách bị "cộng vào" thời gian chờ của **mọi khách đứng sau** trong cùng quầy. Khách đứng ở vị trí thứ j từ cuối một quầy bị tính (j − 1) lần. Muốn tổng nhỏ nhất thì các hệ số lớn phải gán cho thời gian nhỏ: người nhanh nhất đứng đầu các quầy, chia đều số người giữa các quầy.

### Bộ test Bài 15

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 quầy**

Input:

```
4 1
4 1 3 2
```

Output:

```
10
```

**Test 3 — Số quầy nhiều hơn số khách: không ai phải chờ**

Input:

```
3 5
10 20 30
```

Output:

```
0
```

**Test 4 — Số quầy bằng số khách**

Input:

```
3 3
7 7 7
```

Output:

```
0
```

**Test 5 — Mọi khách cần thời gian như nhau**

Input:

```
6 4
5 5 5 5 5 5
```

Output:

```
10
```

**Test 6 — Chỉ 1 khách**

Input:

```
1 3
42
```

Output:

```
0
```

**Test 7 — Test lớn: 100000 khách, 37 quầy**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(15)
n, k = 100000, 37
print(n, k)
print(" ".join(str(random.randint(1, 10000)) for _ in range(n)))
```

Output:

```
451081811302
```

---

## Bài 16. Thứ tự sửa máy

*Độ khó: ★★★ (Khá) · Kỹ thuật: Quy tắc Smith, so sánh bằng nhân chéo*

Xưởng sửa chữa có một kỹ thuật viên và n máy hỏng. Máy i cần tᵢ giờ để sửa và gây thiệt hại wᵢ nghìn đồng **cho mỗi giờ** nằm chờ cho đến khi sửa xong (tính cả thời gian đang sửa). Nếu máy i sửa xong ở giờ Cᵢ thì thiệt hại là wᵢ·Cᵢ. Tìm thứ tự sửa để **tổng thiệt hại nhỏ nhất**.

**Input**

- Dòng 1: n.
- n dòng: `t w`.

**Output**

Tổng thiệt hại nhỏ nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ t ≤ 10⁴; 0 ≤ w ≤ 10⁴. Kết quả vừa kiểu số nguyên 64 bit.

**Test mẫu**

Input:

```
4
3 10
1 1
2 8
4 12
```

Output:

```
184
```

**Giải thích test mẫu**

Quy tắc Smith: sửa theo tỷ lệ **t/w tăng dần** (máy "rẻ để sửa nhưng đắt khi chờ" làm trước).

| Máy (t, w) | t/w | Thứ tự |
|---|---|---|
| (3, 10) | 0.30 | 2 |
| (1, 1) | 1.00 | 4 |
| (2, 8) | 0.25 | 1 |
| (4, 12) | 0.33 | 3 |

| Thứ tự | Máy | Sửa xong lúc C | Thiệt hại w·C |
|---|---|---|---|
| 1 | (2, 8) | 2 | 16 |
| 2 | (3, 10) | 5 | 50 |
| 3 | (4, 12) | 9 | 108 |
| 4 | (1, 1) | 10 | 10 |
| | | **Tổng** | **184** |

Lập luận đổi chỗ: xét hai máy liền nhau A rồi B. Đổi chỗ chỉ ảnh hưởng hai máy này: A trước B tốn thêm t_A·w_B, B trước A tốn thêm t_B·w_A. Vậy A nên trước B khi t_A·w_B < t_B·w_A ⇔ t_A/w_A < t_B/w_B.

Khi cài đặt, so sánh bằng **nhân chéo** t_A·w_B với t_B·w_A (số nguyên, không chia) — vừa chính xác vừa xử lý được w = 0.

### Bộ test Bài 16

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 máy**

Input:

```
1
5 7
```

Output:

```
35
```

**Test 3 — Máy không gây thiệt hại (w = 0) phải để cuối**

Input:

```
3
1 0
5 3
2 2
```

Output:

```
25
```

**Test 4 — Mọi máy cùng tỷ lệ t/w: thứ tự nào cũng như nhau**

Input:

```
3
2 4
1 2
3 6
```

Output:

```
50
```

**Test 5 — Sửa máy nhanh nhất trước là sai**

Input:

```
2
1 1
3 10
```

Output:

```
34
```

**Test 6 — Sửa máy thiệt hại lớn nhất trước là sai**

Input:

```
2
10 11
1 2
```

Output:

```
123
```

**Test 7 — Test lớn: 100000 máy, kết quả cần kiểu long**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(16)
n = 100000
print(n)
for _ in range(n):
    print(random.randint(1, 10000), random.randint(0, 10000))
```

Output:

```
64882930963237048
```

---

## Bài 17. Nộp bài tập lớn

*Độ khó: ★★ (Trung bình) · Kỹ thuật: Hạn sớm làm trước (EDD)*

Sinh viên có n bài tập lớn, bài i cần pᵢ ngày làm và có hạn nộp dᵢ (ngày thứ dᵢ). Sinh viên bắt đầu từ ngày 0, làm **lần lượt từng bài một** (không làm song song, không bỏ dở). Nếu bài i hoàn thành vào ngày Cᵢ thì độ trễ là max(0, Cᵢ − dᵢ). Giáo viên chấm theo bài **trễ nhiều nhất**, nên sinh viên muốn **độ trễ lớn nhất là nhỏ nhất**.

**Input**

- Dòng 1: n.
- n dòng: `p d`.

**Output**

Độ trễ lớn nhất nhỏ nhất có thể.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ p ≤ 10⁴; 0 ≤ d ≤ 10⁹.

**Test mẫu**

Input:

```
4
3 6
2 8
1 9
4 9
```

Output:

```
1
```

**Giải thích test mẫu**

Quy tắc **hạn sớm nhất làm trước** (Earliest Due Date):

| Thứ tự | Bài (p, d) | Xong ngày C | C − d | Trễ |
|---|---|---|---|---|
| 1 | (3, 6) | 3 | −3 | 0 |
| 2 | (2, 8) | 5 | −3 | 0 |
| 3 | (1, 9) | 6 | −3 | 0 |
| 4 | (4, 9) | 10 | **1** | 1 |

Độ trễ lớn nhất = **1**. Không thể bằng 0: tổng thời gian là 10 ngày mà hạn muộn nhất là ngày 9, nên bài làm cuối cùng chắc chắn trễ ít nhất 1 ngày.

Lập luận: nếu trong lịch tối ưu có hai bài liền nhau mà bài hạn muộn đứng trước bài hạn sớm, đổi chỗ chúng không làm độ trễ lớn nhất tăng (bài hạn muộn giờ xong đúng lúc bài hạn sớm từng xong, mà hạn của nó muộn hơn). Lặp lại việc đổi chỗ sẽ thu được đúng thứ tự EDD.

### Bộ test Bài 17

Test 1 là test mẫu ở trên.

**Test 2 — Làm kịp tất cả: độ trễ 0**

Input:

```
3
1 10
2 10
3 10
```

Output:

```
0
```

**Test 3 — Chỉ 1 việc, trễ chắc chắn**

Input:

```
1
10 3
```

Output:

```
7
```

**Test 4 — Hạn chót bằng 0: việc nào cũng trễ**

Input:

```
3
2 0
1 0
3 0
```

Output:

```
6
```

**Test 5 — Làm việc ngắn nhất trước là sai**

Input:

```
2
1 100
10 10
```

Output:

```
0
```

**Test 6 — Nhiều việc cùng hạn chót**

Input:

```
4
5 12
1 12
3 12
2 12
```

Output:

```
0
```

**Test 7 — Test lớn: 100000 việc**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(17)
n = 100000
print(n)
for _ in range(n):
    print(random.randint(1, 10**4), random.randint(0, 10**8))
```

Output:

```
400339962
```

---

## Bài 18. Nhận đơn thiết kế

*Độ khó: ★★★ (Khá) · Kỹ thuật: Hạn chót + min-heap (matroid)*

Một nhà thiết kế tự do nhận được n đơn, mỗi đơn làm **đúng 1 ngày**, đơn i có hạn chót dᵢ (phải làm xong vào ngày ≤ dᵢ) và tiền công pᵢ. Mỗi ngày (bắt đầu từ ngày 1) chỉ làm được một đơn. Chọn các đơn để **tổng tiền công lớn nhất**.

**Input**

- Dòng 1: n.
- n dòng: `d p`.

**Output**

`tong_tien so_don` (mọi phương án tối ưu đều nhận cùng số đơn).

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ d ≤ 10⁹; 1 ≤ p ≤ 10⁹.

**Test mẫu**

Input:

```
6
2 100
1 19
2 27
1 25
3 15
3 50
```

Output:

```
177 3
```

**Giải thích test mẫu**

Xét đơn theo **hạn chót tăng dần**, giữ một min-heap các đơn đang nhận. Khi số đơn đang nhận vượt quá hạn chót hiện tại (tức không đủ ngày), **bỏ đơn rẻ nhất**.

| Đơn (d, p) | Thêm vào | Số đơn > d? | Bỏ | Đang nhận |
|---|---|---|---|---|
| (1, 19) | 19 | 1 > 1? không | | {19} |
| (1, 25) | 25 | 2 > 1 → có | 19 | {25} |
| (2, 27) | 27 | 2 > 2? không | | {25, 27} |
| (2, 100) | 100 | 3 > 2 → có | 25 | {27, 100} |
| (3, 15) | 15 | 3 > 3? không | | {15, 27, 100} |
| (3, 50) | 50 | 4 > 3 → có | 15 | {27, 50, 100} |

Tổng = 27 + 50 + 100 = **177**, nhận **3** đơn. Lịch cụ thể: ngày 1 làm đơn 27 (hạn 2), ngày 2 làm đơn 100 (hạn 2), ngày 3 làm đơn 50 (hạn 3).

Vì sao luôn sắp xếp được? Một tập đơn làm được khi và chỉ khi với mọi d, số đơn có hạn ≤ d không vượt quá d. Heap giữ đúng điều kiện này sau mỗi bước, và việc bỏ đơn **rẻ nhất** khi vi phạm là lựa chọn ít thiệt hại nhất.

### Bộ test Bài 18

Test 1 là test mẫu ở trên.

**Test 2 — Nhận đơn hạn chót sớm trước (không xét tiền công) là sai**

Input:

```
3
1 10
2 50
2 60
```

Output:

```
110 2
```

**Test 3 — Hạn chót rất xa: nhận tất cả**

Input:

```
3
1000000000 5
1000000000 7
1000000000 9
```

Output:

```
21 3
```

**Test 4 — Mọi đơn cùng hạn chót 1**

Input:

```
4
1 8
1 3
1 9
1 2
```

Output:

```
9 1
```

**Test 5 — Chỉ 1 đơn**

Input:

```
1
5 42
```

Output:

```
42 1
```

**Test 6 — Tiền công lớn**

Input:

```
3
2 1000000000
2 1000000000
2 999999999
```

Output:

```
2000000000 2
```

**Test 7 — Test lớn: 100000 đơn**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(18)
n = 100000
print(n)
for _ in range(n):
    print(random.randint(1, 50000), random.randint(1, 10**9))
```

Output:

```
37462777694902 50000
```

---

## Bài 19. Học khóa online đúng hạn

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Moore–Hodgson: tham lam có hối hận*

Một nền tảng học trực tuyến có n khóa học. Khóa i cần tᵢ ngày học liên tục và phải **học xong trước hoặc đúng ngày dᵢ**. Học viên bắt đầu từ ngày 1 (nên nếu học khóa có t = 100 đầu tiên thì xong vào ngày 100), học **từng khóa một**. Hỏi học được **nhiều khóa nhất** là bao nhiêu?

**Input**

- Dòng 1: n.
- n dòng: `t d`.

**Output**

Số khóa nhiều nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ t, d ≤ 10⁹.

**Test mẫu**

Input:

```
5
100 200
200 1300
1000 1250
2000 3200
300 1260
```

Output:

```
4
```

**Giải thích test mẫu**

Thuật toán Moore–Hodgson: xét khóa theo **hạn tăng dần**, tạm nhận mọi khóa; nếu tổng thời gian vượt hạn của khóa vừa nhận thì **bỏ khóa dài nhất** đã nhận (dùng max-heap).

| Khóa (t, d) | Tổng thời gian sau khi nhận | > d? | Bỏ | Các khóa giữ lại | Tổng |
|---|---|---|---|---|---|
| (100, 200) | 100 | không | | {100} | 100 |
| (1000, 1250) | 1100 | không | | {100, 1000} | 1100 |
| (300, 1260) | 1400 | **có** | 1000 (dài nhất) | {100, 300} | 400 |
| (200, 1300) | 600 | không | | {100, 300, 200} | 600 |
| (2000, 3200) | 2600 | không | | {100, 300, 200, 2000} | 2600 |

Kết quả **4** khóa.

Ở bước thứ 3, thay vì bỏ khóa vừa đến (300 ngày), ta bỏ khóa 1000 ngày: số khóa không đổi nhưng tổng thời gian giảm từ 1100 xuống 400, để dành chỗ cho các khóa sau. Đây là tham lam theo kiểu "**được phép hối hận**" (regret).

### Bộ test Bài 19

Test 1 là test mẫu ở trên.

**Test 2 — Khóa dài hơn cả hạn chót của nó**

Input:

```
2
5 3
1 2
```

Output:

```
1
```

**Test 3 — Học được tất cả**

Input:

```
3
1 1
2 3
3 6
```

Output:

```
3
```

**Test 4 — Thay khóa dài bằng khóa ngắn hạn muộn hơn**

Input:

```
3
5 5
4 6
2 6
```

Output:

```
2
```

**Test 5 — Chỉ 1 khóa vừa kịp**

Input:

```
1
7 7
```

Output:

```
1
```

**Test 6 — Xếp theo hạn chót mà không đổi khóa dài lấy khóa ngắn là sai**

Input:

```
3
3 3
2 4
2 4
```

Output:

```
2
```

**Test 7 — Test lớn: 100000 khóa học**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(19)
n = 100000
print(n)
for _ in range(n):
    print(random.randint(1, 10**4), random.randint(1, 10**8))
```

Output:

```
44797
```

---

## Bài 20. In và đóng bìa sách

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Quy tắc Johnson cho 2 máy*

Xưởng in nhận n đơn in sách. Mỗi đơn phải qua **máy in** (aᵢ giờ) rồi mới qua **máy đóng bìa** (bᵢ giờ). Mỗi máy làm một đơn một lúc; hai máy xử lý các đơn **theo cùng một thứ tự**. Máy đóng bìa chỉ bắt đầu một đơn khi đơn đó đã in xong. Tìm thứ tự để **thời điểm hoàn thành đơn cuối cùng** (makespan) sớm nhất.

**Input**

- Dòng 1: n.
- n dòng: `a b`.

**Output**

Makespan nhỏ nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ a, b ≤ 10⁴.

**Test mẫu**

Input:

```
5
3 6
7 2
4 4
5 3
2 8
```

Output:

```
25
```

**Giải thích test mẫu**

Quy tắc Johnson (1954):

- Nhóm 1 — các đơn có a ≤ b (in nhanh): xếp **a tăng dần**, làm trước.
- Nhóm 2 — các đơn có a > b (đóng bìa nhanh): xếp **b giảm dần**, làm sau.

Nhóm 1: (2, 8), (3, 6), (4, 4). Nhóm 2: (5, 3), (7, 2). Thứ tự: (2,8), (3,6), (4,4), (5,3), (7,2).

| Đơn (a, b) | Máy in xong lúc | Máy bìa bắt đầu = max(bìa rảnh, in xong) | Máy bìa xong lúc |
|---|---|---|---|
| (2, 8) | 2 | max(0, 2) = 2 | 10 |
| (3, 6) | 5 | max(10, 5) = 10 | 16 |
| (4, 4) | 9 | max(16, 9) = 16 | 20 |
| (5, 3) | 14 | max(20, 14) = 20 | 23 |
| (7, 2) | 21 | max(23, 21) = 23 | **25** |

Makespan = **25**.

Trực giác: đầu lịch, muốn máy đóng bìa **có việc sớm** → đưa đơn in nhanh lên đầu. Cuối lịch, sau khi máy in đã xong việc thì chỉ còn máy bìa chạy → đơn đóng bìa **ngắn** nên để cuối.

### Bộ test Bài 20

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 việc**

Input:

```
1
4 9
```

Output:

```
13
```

**Test 3 — Mọi việc in nhanh hơn đóng bìa**

Input:

```
3
3 5
1 4
2 7
```

Output:

```
17
```

**Test 4 — Mọi việc đóng bìa nhanh hơn in**

Input:

```
3
5 3
4 1
7 6
```

Output:

```
17
```

**Test 5 — Thời gian bằng nhau**

Input:

```
3
2 2
2 2
2 2
```

Output:

```
8
```

**Test 6 — Có việc không cần đóng bìa (b = 0)**

Input:

```
3
4 0
1 5
2 3
```

Output:

```
9
```

**Test 7 — Test lớn: 100000 việc**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(20)
n = 100000
print(n)
for _ in range(n):
    print(random.randint(0, 10**4), random.randint(0, 10**4))
```

Output:

```
500352163
```

---

## Bài 21. Máy pha chế đồ uống

*Độ khó: ★★★ (Khá) · Kỹ thuật: Đếm khung + công thức đóng*

Máy pha chế tự động nhận n đơn đồ uống, mỗi đơn thuộc một loại (một chữ cái in hoa A–Z). Mỗi lượt (1 đơn vị thời gian) máy pha **một ly** hoặc **nghỉ**. Sau khi pha một loại, máy phải chờ **ít nhất k lượt** (để rửa vòi) mới được pha lại **cùng loại** đó; các loại khác thì pha được ngay. Thứ tự pha tùy ý. Hỏi cần **ít nhất bao nhiêu lượt** để pha xong mọi đơn?

**Input**

- Dòng 1: `n k`.
- Dòng 2: chuỗi n chữ cái — loại của từng đơn.

**Output**

Số lượt ít nhất.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ k ≤ 10⁹.

**Test mẫu**

Input:

```
6 2
AAABBB
```

Output:

```
8
```

**Giải thích test mẫu** (AAABBB, k = 2)

Loại xuất hiện nhiều nhất (A và B, mỗi loại 3 lần) quyết định "khung" lịch. Giữa hai ly A phải cách ít nhất 2 lượt:

```
A B _ A B _ A B
```

Có (3 − 1) = 2 "khối" đầy đủ dài k + 1 = 3 lượt (`A B _`), cộng khối cuối gồm các loại có số lần lớn nhất (`A B`, 2 lượt): (3 − 1)·3 + 2 = **8** lượt, trong đó có 2 lượt nghỉ.

Công thức tổng quát: gọi M là số lần của loại nhiều nhất, c là số loại có đúng M lần:

```
đáp án = max(n, (M − 1)·(k + 1) + c)
```

Nếu có đủ các loại khác để lấp mọi ô trống (test 2: AAABBBCC → ô trống được lấp bằng C) thì không cần lượt nghỉ nào và đáp án là n. Có thể chứng minh luôn lấp được bằng cách điền các loại vào khung theo từng cột.

### Bộ test Bài 21

Test 1 là test mẫu ở trên.

**Test 2 — Có đủ loại khác để lấp hết chỗ nghỉ**

Input:

```
8 2
AAABBBCC
```

Output:

```
8
```

**Test 3 — Không cần nghỉ (k = 0)**

Input:

```
6 0
AAABBB
```

Output:

```
6
```

**Test 4 — Chỉ một loại đơn**

Input:

```
4 3
AAAA
```

Output:

```
13
```

**Test 5 — Nhiều loại, không có lượt nghỉ nào**

Input:

```
9 2
ABCABCDEF
```

Output:

```
9
```

**Test 6 — Có nhiều loại cùng số lần lớn nhất**

Input:

```
6 2
ABCABC
```

Output:

```
6
```

**Test 7 — Chỉ 1 đơn**

Input:

```
1 100
Z
```

Output:

```
1
```

**Test 8 — k rất lớn**

Input:

```
5 1000000000
AAABC
```

Output:

```
2000000003
```

**Test 9 — Test lớn: 100000 đơn, k = 25**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(21)
n = 100000
print(n, 25)
print("".join(random.choice("ABCDEFGHIJKLMNOPQRSTUVWXYZ") for _ in range(n)))
```

Output:

```
102727
```

---

## Bài 22. Lịch trực không ai trực liền hai ca

*Độ khó: ★★★ (Khá) · Kỹ thuật: Max-heap với ràng buộc kề*

Tổ bảo vệ có m nhân viên, nhân viên i phải trực đúng cᵢ ca. Các ca được xếp liên tiếp thành một dãy, **không ai trực hai ca liền nhau**. Xếp lịch theo quy tắc tham lam sau (để lịch là duy nhất):

> Ở mỗi ca, trong những người **khác người vừa trực ca trước**, chọn người **còn nhiều ca nhất**; nếu bằng nhau thì chọn người có **tên nhỏ hơn** theo thứ tự từ điển.

Nếu không tồn tại cách xếp nào, in `KHONG THE`.

**Input**

- Dòng 1: m.
- m dòng: `ten c` (tên không dấu cách, các tên khác nhau).

**Output**

Dãy tên theo thứ tự ca, cách nhau dấu cách; hoặc `KHONG THE`.

**Ràng buộc**

- 1 ≤ m ≤ 1000; 0 ≤ c ≤ 10⁵; tổng số ca ≤ 10⁵.

**Test mẫu**

Input:

```
3
Lan 3
Minh 2
Hoa 2
```

Output:

```
Lan Hoa Lan Minh Hoa Lan Minh
```

**Giải thích test mẫu** (Lan 3, Minh 2, Hoa 2 — tổng 7 ca)

Điều kiện có lời giải: người nhiều ca nhất không vượt quá ⌈tổng/2⌉ = ⌈7/2⌉ = 4. Lan có 3 ≤ 4 → xếp được.

| Ca | Người vừa trực | Còn lại (Lan, Minh, Hoa) | Ứng viên (≠ người vừa trực) | Chọn |
|---|---|---|---|---|
| 1 | — | 3, 2, 2 | Lan 3, Minh 2, Hoa 2 | **Lan** |
| 2 | Lan | 2, 2, 2 | Minh 2, Hoa 2 → hòa, tên nhỏ hơn | **Hoa** |
| 3 | Hoa | 2, 2, 1 | Lan 2, Minh 2 | **Lan** |
| 4 | Lan | 1, 2, 1 | Minh 2, Hoa 1 | **Minh** |
| 5 | Minh | 1, 1, 1 | Lan 1, Hoa 1 | **Hoa** |
| 6 | Hoa | 1, 1, 0 | Lan 1, Minh 1 | **Lan** |
| 7 | Lan | 0, 1, 0 | Minh 1 | **Minh** |

Kết quả: `Lan Hoa Lan Minh Hoa Lan Minh`.

Vì sao chọn người còn nhiều ca nhất? Người đó là "mối nguy" lớn nhất: nếu để dồn ca của họ về cuối thì sẽ buộc phải xếp hai ca liền nhau. Có thể chứng minh nếu ban đầu thỏa điều kiện ⌈tổng/2⌉ thì quy tắc này không bao giờ bị kẹt.

### Bộ test Bài 22

Test 1 là test mẫu ở trên.

**Test 2 — Một người chiếm quá nửa số ca**

Input:

```
2
Tuan 4
Ha 2
```

Output:

```
KHONG THE
```

**Test 3 — Vừa đúng nửa (làm tròn lên) vẫn xếp được**

Input:

```
2
Tuan 3
Ha 2
```

Output:

```
Tuan Ha Tuan Ha Tuan
```

**Test 4 — Chỉ 1 người, 1 ca**

Input:

```
1
Nam 1
```

Output:

```
Nam
```

**Test 5 — Chỉ 1 người, 2 ca: không thể**

Input:

```
1
Nam 2
```

Output:

```
KHONG THE
```

**Test 6 — Hòa số ca: xếp theo tên**

Input:

```
4
Dung 2
Binh 2
Cuong 2
An 2
```

Output:

```
An Binh Cuong Dung An Binh Cuong Dung
```

**Test 7 — Có người 0 ca**

Input:

```
3
Khoa 0
Linh 2
Mai 1
```

Output:

```
Linh Mai Linh
```

**Test 8 — Hai người nhiều ca bằng nhau, người ít ca được xếp cuối**

Input:

```
3
A 3
B 3
C 1
```

Output:

```
A B A B A B C
```

**Test 9 — Ngẫu nhiên: 10 người, mỗi người 1–10 ca**

Input lớn (11 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(22)
names = ["An", "Binh", "Chi", "Dung", "Giang", "Hieu", "Khanh", "Lam", "Nga", "Phuc"]
cnt = [random.randint(1, 10) for _ in names]
print(len(names))
for a, c in zip(names, cnt):
    print(a, c)
```

Output:

```
Dung Giang Dung Giang Dung Giang Dung Lam Dung Giang Dung Lam Binh Dung Giang Lam Phuc An Binh Dung Giang Hieu Lam Phuc An Binh Dung Giang Hieu Khanh Lam Nga Phuc An Binh Chi Dung Giang Hieu Khanh Lam Nga Phuc
```

---

## Bài 23. Xe điện chạy quanh hồ

*Độ khó: ★★★ (Khá) · Kỹ thuật: Quét một lượt, loại cả đoạn xuất phát*

Một xe điện chạy vòng quanh hồ qua n trạm sạc đánh số 1…n theo chiều di chuyển (sau trạm n là quay về trạm 1). Tại trạm i xe sạc được gᵢ kWh; chặng từ trạm i đến trạm kế tiếp tốn cᵢ kWh. Xe xuất phát **với pin rỗng** tại một trạm nào đó, pin không giới hạn dung lượng. Tìm trạm xuất phát có **số thứ tự nhỏ nhất** để xe đi **hết một vòng** quay về trạm xuất phát; nếu không có, in `-1`.

**Input**

- Dòng 1: n.
- Dòng 2: g₁ … gₙ.
- Dòng 3: c₁ … cₙ.

**Output**

Số thứ tự trạm xuất phát, hoặc `-1`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ gᵢ, cᵢ ≤ 10⁹.

**Test mẫu**

Input:

```
5
1 2 3 4 5
3 4 5 1 2
```

Output:

```
4
```

**Giải thích test mẫu**

g = 1 2 3 4 5, c = 3 4 5 1 2. Tổng g = 15 ≥ tổng c = 15 → chắc chắn có trạm xuất phát hợp lệ.

Quét một lượt, giữ `pin` tính từ trạm đang thử làm điểm xuất phát:

| Trạm i | gᵢ − cᵢ | pin | Ghi chú |
|---|---|---|---|
| 1 | −2 | −2 < 0 | không đi tiếp được → thử xuất phát từ trạm 2 |
| 2 | −2 | −2 < 0 | → thử trạm 3 |
| 3 | −2 | −2 < 0 | → thử trạm 4 |
| 4 | +3 | 3 | |
| 5 | +3 | 6 | hết dãy |

Kết quả **4**. Kiểm tra: từ trạm 4: pin 4 − 1 = 3 → trạm 5: 3 + 5 − 2 = 6 → trạm 1: 6 + 1 − 3 = 4 → trạm 2: 4 + 2 − 4 = 2 → trạm 3: 2 + 3 − 5 = 0 ≥ 0 → về trạm 4 ✔.

Hai nhận xét làm nên thuật toán O(n):
1. Nếu từ trạm s mà kẹt khi rời trạm i thì **mọi** trạm giữa s và i cũng không xuất phát được (lúc đi qua chúng ta còn dư pin ≥ 0, xuất phát tại chúng với pin rỗng chỉ tệ hơn).
2. Nếu tổng g ≥ tổng c thì trạm cuối cùng còn lại sau khi quét chắc chắn hợp lệ.

### Bộ test Bài 23

Test 1 là test mẫu ở trên.

**Test 2 — Tổng điện không đủ**

Input:

```
3
2 3 4
3 4 3
```

Output:

```
-1
```

**Test 3 — Mọi trạm đều xuất phát được: in trạm nhỏ nhất**

Input:

```
3
5 5 5
5 5 5
```

Output:

```
1
```

**Test 4 — Chỉ 1 trạm**

Input:

```
1
4
4
```

Output:

```
1
```

**Test 5 — Chỉ 1 trạm, không đủ điện**

Input:

```
1
3
4
```

Output:

```
-1
```

**Test 6 — Xuất phát ở trạm cuối**

Input:

```
4
0 0 0 10
2 2 2 4
```

Output:

```
4
```

**Test 7 — Trạm có điện nhiều nhất không phải là điểm xuất phát đúng**

Input:

```
4
10 1 1 4
8 5 1 1
```

Output:

```
3
```

**Test 8 — Test lớn: 100000 trạm**

Input lớn (3 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(23)
n = 100000
g = [random.randint(0, 10**4) for _ in range(n)]
c = [random.randint(0, 10**4) for _ in range(n)]
diff = sum(c) - sum(g)
if diff > 0:
    g[random.randrange(n)] += diff
print(n)
print(" ".join(map(str, g)))
print(" ".join(map(str, c)))
```

Output:

```
79114
```

---

## Bài 24. Tiếp tế ít lần nhất

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Max-heap các trạm đã đi qua*

Xe tải chở hàng cứu trợ đi từ km 0 đến điểm đích ở km T trên một con đường thẳng. Xe xuất phát với nhiên liệu đi được F km; **thùng nhiên liệu không giới hạn**, mỗi km tiêu tốn đúng 1 đơn vị. Dọc đường có n trạm tiếp tế, trạm i ở km pᵢ và có thể tiếp cho xe fᵢ đơn vị (lấy hết một lần). Tìm **số lần dừng tiếp tế ít nhất** để tới đích; nếu không thể, in `-1`. Tới đích hay tới trạm với nhiên liệu vừa hết (bằng 0) vẫn được tính là tới.

**Input**

- Dòng 1: `T F n`.
- n dòng: `p f` (0 < p < T).

**Output**

Số lần dừng ít nhất, hoặc `-1`.

**Ràng buộc**

- 1 ≤ T, F ≤ 10⁹; 0 ≤ n ≤ 10⁵; 1 ≤ f ≤ 10⁹.

**Test mẫu**

Input:

```
100 10 4
10 60
20 30
30 30
60 40
```

Output:

```
2
```

**Giải thích test mẫu** (T = 100, F = 10; trạm (10; 60), (20; 30), (30; 30), (60; 40))

Mẹo tham lam: cứ chạy tiếp và **ghi nhớ** các trạm đã đi qua. Khi sắp hết nhiên liệu, "quay ngược thời gian" và coi như đã dừng ở trạm **nhiều nhiên liệu nhất** trong số đã đi qua (dùng max-heap).

| Bước | Đi được tới km | Trạm vừa đi qua (vào heap) | Heap | Lấy | Đi được tới |
|---|---|---|---|---|---|
| 1 | 10 | (10; 60) | {60} | 60 | 70 |
| 2 | 70 | (20; 30), (30; 30), (60; 40) | {30, 30, 40} | 40 | 110 ≥ 100 |

Dừng **2** lần (tại km 10 và km 60).

Ghé trạm **gần nhất** mỗi khi có thể là sai (test 6): trạm gần có ít nhiên liệu, tốn thêm lần dừng.

### Bộ test Bài 24

Test 1 là test mẫu ở trên.

**Test 2 — Đủ nhiên liệu ngay từ đầu**

Input:

```
100 100 2
10 5
50 5
```

Output:

```
0
```

**Test 3 — Không có trạm nào và không đủ nhiên liệu**

Input:

```
100 50 0
```

Output:

```
-1
```

**Test 4 — Trạm đầu tiên nằm ngoài tầm với**

Input:

```
100 10 2
11 100
50 100
```

Output:

```
-1
```

**Test 5 — Tới được đích đúng khít**

Input:

```
50 20 2
20 10
30 20
```

Output:

```
2
```

**Test 6 — Ghé trạm gần nhất là sai, phải chọn trạm nhiều nhiên liệu**

Input:

```
100 25 3
10 10
20 80
25 15
```

Output:

```
1
```

**Test 7 — Đi qua mọi trạm vẫn không tới**

Input:

```
1000 100 3
50 200
200 300
500 100
```

Output:

```
-1
```

**Test 8 — Test lớn: 100000 trạm**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(24)
n = 100000
T = 10**9
pos = sorted(random.sample(range(1, T), n))
print(T, 20000, n)
for p in pos:
    print(p, random.randint(5000, 40000))
```

Output:

```
28576
```

---

## Bài 25. Đổ xăng rẻ nhất trên hành trình

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Nhìn trước trong tầm một bình xăng*

Một chuyến xe đường dài đi quãng đường D km. Bình xăng chứa tối đa C lít, mỗi lít đi được K km; xe xuất phát tại km 0 với **bình rỗng**. Dọc đường có n cây xăng, cây i ở km pᵢ và bán giá gᵢ đồng/lít; mua bao nhiêu cũng được (có thể mua số lẻ lít) miễn không vượt quá dung tích bình. Tính **chi phí nhỏ nhất** để tới đích. Nếu không thể tới đích, in `KHONG TOI x` với x là quãng đường **xa nhất** xe đi được.

**Input**

- Dòng 1: `C D K n`.
- n dòng: `g p` (giá, vị trí).

**Output**

Chi phí nhỏ nhất (2 chữ số thập phân, làm tròn half-up), hoặc `KHONG TOI x` (x có 2 chữ số thập phân).

**Ràng buộc**

- 1 ≤ C ≤ 100; 1 ≤ K ≤ 30; 0 ≤ D ≤ 10⁶; 1 ≤ n ≤ 2000; 0 ≤ g ≤ 10⁵; 0 ≤ p ≤ 10⁶. Mọi số là số nguyên.

**Test mẫu**

Input:

```
50 1300 12 8
6200 0
7000 600
7000 50
7500 400
7100 150
7200 1000
7300 300
6000 350
```

Output:

```
686666.67
```

**Giải thích test mẫu** (C = 50 lít, D = 1300 km, K = 12 km/lít → một bình đầy đi được R = 600 km)

Chiến lược tham lam tại cây xăng hiện tại (giá g), xét trong tầm một bình đầy phía trước:

1. Nếu có cây **rẻ hơn** g: chỉ mua **vừa đủ** để tới cây rẻ hơn **gần nhất** (đích coi như cây giá 0).
2. Nếu không có: **đổ đầy bình** ở đây rồi đi tới cây **rẻ nhất** trong tầm.
3. Nếu trong tầm không có cây nào: kẹt — đi được xa nhất là vị trí hiện tại + C·K.

Mẹo tính chính xác: đo xăng bằng **km đi được** thay cho lít. Mua x km xăng ở giá g tốn g·x/K đồng → cộng dồn g·x (số nguyên), cuối cùng chia cho K.

Các cây xăng theo vị trí: km 0 (6200), 50 (7000), 150 (7100), 300 (7300), 350 (6000), 400 (7500), 600 (7000), 1000 (7200); đích km 1300.

| Đang ở | Giá | Trong tầm (≤ +600 km) | Quyết định | Mua (km xăng) | Cộng dồn g·x |
|---|---|---|---|---|---|
| km 0 | 6200 | 50, 150, 300, **350 (6000)** | có cây rẻ hơn ở km 350 → mua vừa đủ 350 km | 350 | 2 170 000 |
| km 350 | 6000 | 400 (7500), 600 (7000) | không có cây rẻ hơn → đổ đầy, đi tới cây rẻ nhất: km 600 | 600 | 3 600 000 |
| km 600 | 7000 | 1000 (7200) — đích ở 1300 ngoài tầm | không rẻ hơn → đổ đầy (đang còn 350, mua thêm 250), đi tới km 1000 | 250 | 1 750 000 |
| km 1000 | 7200 | đích km 1300 (coi như giá 0) | cần 300 km, đang còn 200 → mua 100 | 100 | 720 000 |

Tổng g·x = 8 240 000 → chi phí = 8 240 000 / 12 = 686 666.666… → **686666.67** đồng.

### Bộ test Bài 25

Test 1 là test mẫu ở trên.

**Test 2 — Không có trạm ở km 0**

Input:

```
50 1300 12 2
7000 600
7100 150
```

Output:

```
KHONG TOI 0.00
```

**Test 3 — Hai trạm cách nhau quá xa**

Input:

```
50 1300 12 3
6200 0
7000 600
7100 150
```

Output:

```
KHONG TOI 1200.00
```

**Test 4 — Quãng đường bằng 0**

Input:

```
40 0 10 1
5000 0
```

Output:

```
0.00
```

**Test 5 — Đi một mạch từ trạm đầu là tới đích**

Input:

```
40 300 10 2
7000 0
6000 200
```

Output:

```
200000.00
```

**Test 6 — Giá tăng dần theo hành trình: đổ đầy ngay từ đầu**

Input:

```
10 250 10 3
100 0
200 100
300 200
```

Output:

```
4500.00
```

**Test 7 — Có trạm rẻ hơn phía trước: chỉ mua vừa đủ để tới đó**

Input:

```
10 200 10 3
300 0
200 50
100 120
```

Output:

```
3700.00
```

**Test 8 — Nhiều trạm cùng vị trí, trạm sau vị trí đích bị bỏ qua**

Input:

```
10 150 10 4
500 0
400 0
100 100
50 200
```

Output:

```
4500.00
```

**Test 9 — Test lớn: 2000 trạm**

Input lớn (2 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(25)
n = 2000
D = 10**5
print(60, D, 15, n)
print(7000, 0)
for _ in range(n - 1):
    print(random.randint(6000, 8000), random.randint(1, D - 1))
```

Output:

```
40781755.40
```

---

## Bài 26. Hàn nối cáp quang

*Độ khó: ★★★ (Khá) · Kỹ thuật: Huffman: luôn gộp hai phần nhỏ nhất*

Công ty viễn thông có n đoạn cáp quang dài ℓ₁, …, ℓₙ mét cần hàn nối thành **một sợi duy nhất**. Mỗi lần hàn nối hai đoạn dài a và b thành một đoạn dài a + b, chi phí là **a + b** (tỷ lệ với chiều dài phải đưa qua máy). Thứ tự hàn tùy ý. Tìm **tổng chi phí nhỏ nhất**.

**Input**

- Dòng 1: n.
- Dòng 2: n độ dài.

**Output**

Tổng chi phí nhỏ nhất (n = 1 thì bằng 0).

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ ℓᵢ ≤ 10⁹.

**Test mẫu**

Input:

```
5
8 4 6 12 3
```

Output:

```
73
```

**Giải thích test mẫu** (8 4 6 12 3)

Tham lam: luôn hàn **hai đoạn ngắn nhất** hiện có (dùng min-heap) — giống hệt thuật toán mã hóa Huffman.

| Lần | Hai đoạn ngắn nhất | Đoạn mới | Chi phí lần này | Tổng | Còn lại |
|---|---|---|---|---|---|
| 1 | 3, 4 | 7 | 7 | 7 | 6, 7, 8, 12 |
| 2 | 6, 7 | 13 | 13 | 20 | 8, 12, 13 |
| 3 | 8, 12 | 20 | 20 | 40 | 13, 20 |
| 4 | 13, 20 | 33 | 33 | **73** | 33 |

Kết quả **73**.

Trực giác: mỗi đoạn ban đầu bị tính chi phí **bằng số lần nó được đưa qua máy** (số lần hàn chứa nó). Đoạn ngắn nên được hàn sớm (bị tính nhiều lần), đoạn dài nên hàn muộn (bị tính ít lần). Hàn lần lượt từ trái sang phải là sai (test 5).

### Bộ test Bài 26

Test 1 là test mẫu ở trên.

**Test 2 — Chỉ 1 đoạn: không cần nối**

Input:

```
1
100
```

Output:

```
0
```

**Test 3 — Hai đoạn**

Input:

```
2
5 7
```

Output:

```
12
```

**Test 4 — Mọi đoạn bằng nhau**

Input:

```
4
10 10 10 10
```

Output:

```
80
```

**Test 5 — Nối lần lượt từ trái sang phải là sai**

Input:

```
4
100 1 2 3
```

Output:

```
115
```

**Test 6 — Độ dài lớn (tổng vượt 2^31)**

Input:

```
3
1000000000 1000000000 1000000000
```

Output:

```
5000000000
```

**Test 7 — Test lớn: 100000 đoạn**

Input lớn (2 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(26)
n = 100000
print(n)
print(" ".join(str(random.randint(1, 10**9)) for _ in range(n)))
```

Output:

```
819027061120450
```

---

## Bài 27. Xe chở nông sản

*Độ khó: ★★★ (Khá) · Kỹ thuật: Cái túi phân số: tỷ lệ giá trị/khối lượng*

Xe tải chở nông sản có tải trọng W kg. Có n mặt hàng, mặt hàng i có wᵢ kg và tổng giá trị vᵢ nghìn đồng. Nông sản như gạo, cà phê có thể **lấy một phần** (lấy x kg của mặt hàng i thì được vᵢ·x/wᵢ). Tìm **tổng giá trị lớn nhất** xe chở được.

**Input**

- Dòng 1: `n W`.
- n dòng: `w v`.

**Output**

Giá trị lớn nhất, 2 chữ số thập phân (làm tròn half-up).

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 1 ≤ W ≤ 10⁹; 1 ≤ w ≤ 10⁵; 0 ≤ v ≤ 10⁵.

**Test mẫu**

Input:

```
4 50
10 600
20 1000
30 1200
15 525
```

Output:

```
2400.00
```

**Giải thích test mẫu** (W = 50 kg)

Tham lam: ưu tiên mặt hàng **giá trị trên mỗi kg** cao nhất.

| Mặt hàng (w, v) | v/w (nghìn/kg) | Thứ tự |
|---|---|---|
| (10, 600) | 60 | 1 |
| (20, 1000) | 50 | 2 |
| (30, 1200) | 40 | 3 |
| (15, 525) | 35 | 4 |

- Lấy trọn (10, 600): còn 40 kg, giá trị 600.
- Lấy trọn (20, 1000): còn 20 kg, giá trị 1600.
- (30, 1200) nặng 30 kg > 20 kg còn lại → lấy 20/30 của nó: 1200 × 20/30 = 800. Giá trị 2400, xe đầy.

Kết quả **2400.00**.

So sánh tỷ lệ v/w bằng **nhân chéo** (vₐ·w_b so với v_b·wₐ) để tránh sai số số thực; phần lấy dở là phân số vᵢ·r/wᵢ, in ra bằng phép chia số nguyên. Lưu ý: nếu **không** được lấy một phần (bài toán cái túi 0/1) thì tham lam này **sai** — phải dùng quy hoạch động.

### Bộ test Bài 27

Test 1 là test mẫu ở trên.

**Test 2 — Xe đủ chở tất cả**

Input:

```
3 100
10 50
20 60
30 70
```

Output:

```
180.00
```

**Test 3 — Chỉ lấy một phần của mặt hàng đầu tiên**

Input:

```
2 3
10 1000
5 100
```

Output:

```
300.00
```

**Test 4 — Phần lấy dở cho kết quả tuần hoàn (làm tròn 2 chữ số)**

Input:

```
2 10
3 10
9 20
```

Output:

```
25.56
```

**Test 5 — Mặt hàng giá trị 0**

Input:

```
3 10
5 0
5 40
5 30
```

Output:

```
70.00
```

**Test 6 — Lấy theo giá trị lớn nhất là sai**

Input:

```
3 50
50 600
25 400
25 350
```

Output:

```
750.00
```

**Test 7 — Lấy theo khối lượng nhẹ nhất là sai**

Input:

```
3 10
1 1
2 3
10 100
```

Output:

```
100.00
```

**Test 8 — Test lớn: 100000 mặt hàng**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(27)
n = 100000
print(n, 10**9)
for _ in range(n):
    print(random.randint(1, 10**5), random.randint(0, 10**5))
```

Output:

```
2587789343.63
```

---

## Bài 28. Quỹ đầu tư khởi nghiệp

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Hai hàng đợi: mở khóa theo vốn, chọn theo lãi*

Một quỹ đầu tư khởi nghiệp có vốn ban đầu W tỷ đồng và được tham gia **tối đa k dự án**. Dự án i yêu cầu quỹ phải có vốn **ít nhất cᵢ** tại thời điểm tham gia (vốn không bị trừ đi) và mang về lợi nhuận pᵢ (cộng vào vốn ngay sau khi xong). Các dự án làm lần lượt, mỗi dự án tối đa một lần. Tìm **vốn lớn nhất** sau khi kết thúc.

**Input**

- Dòng 1: `n k W`.
- n dòng: `c p`.

**Output**

Vốn lớn nhất có thể đạt được.

**Ràng buộc**

- 1 ≤ n, k ≤ 10⁵; 0 ≤ W, cᵢ ≤ 10¹⁰; 0 ≤ pᵢ ≤ 10⁹.

**Test mẫu**

Input:

```
5 3 2
0 1
1 3
2 2
5 10
9 7
```

Output:

```
22
```

**Giải thích test mẫu** (k = 3, W = 2; dự án (c, p): (0, 1), (1, 3), (2, 2), (5, 10), (9, 7))

Mỗi lượt: đưa mọi dự án **đủ điều kiện vốn** vào một max-heap theo lợi nhuận, chọn dự án **lãi nhiều nhất**.

| Lượt | Vốn | Dự án đủ điều kiện (mới thêm) | Heap lợi nhuận | Chọn | Vốn mới |
|---|---|---|---|---|---|
| 1 | 2 | (0,1), (1,3), (2,2) | {1, 3, 2} | 3 | 5 |
| 2 | 5 | (5,10) | {1, 2, 10} | 10 | 15 |
| 3 | 15 | (9,7) | {1, 2, 7} | 7 | **22** |

Kết quả **22**.

Vì sao không lo "chọn dự án lãi nhỏ để mở khóa dự án lớn"? Vì vốn chỉ **tăng**: dự án nào đủ điều kiện bây giờ thì mãi đủ điều kiện. Chọn dự án lãi lớn nhất cho vốn lớn nhất có thể ở mỗi bước, nên tập dự án mở khóa được về sau cũng lớn nhất.

### Bộ test Bài 28

Test 1 là test mẫu ở trên.

**Test 2 — Không đủ vốn cho dự án nào**

Input:

```
2 2 0
1 5
3 10
```

Output:

```
0
```

**Test 3 — Được làm nhiều dự án hơn số dự án có**

Input:

```
3 10 1
0 1
1 1
2 1
```

Output:

```
4
```

**Test 4 — k = 1: chỉ chọn một dự án**

Input:

```
3 1 5
5 7
3 9
6 100
```

Output:

```
14
```

**Test 5 — Làm dự án lãi nhỏ trước để mở khóa dự án lớn**

Input:

```
3 2 0
0 1
1 1000
0 50
```

Output:

```
1050
```

**Test 6 — Lãi lớn, vốn lớn (vượt 2^31)**

Input:

```
3 3 1000000000
1000000000 1000000000
2000000000 1000000000
3000000000 1000000000
```

Output:

```
4000000000
```

**Test 7 — Test lớn: 100000 dự án, k = 50000**

Input lớn (100 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(28)
n, k = 100000, 50000
print(n, k, 1000)
for _ in range(n):
    print(random.randint(0, 10**7), random.randint(0, 10**5))
```

Output:

```
3756840492
```

---

## Bài 29. Kéo cáp quang liên xã

*Độ khó: ★★★ (Khá) · Kỹ thuật: Kruskal + DSU*

Huyện cần kéo cáp quang để n xã (đánh số 1…n) **liên thông với nhau** (trực tiếp hoặc qua xã khác). Đã có sẵn e tuyến cáp (miễn phí). Có m tuyến có thể kéo thêm, tuyến j nối xã uⱼ với vⱼ, chi phí wⱼ. Tìm **chi phí nhỏ nhất** và **số tuyến kéo mới** để mọi xã liên thông; nếu không thể, in `-1`.

**Input**

- Dòng 1: `n e m`.
- e dòng: `u v` — tuyến đã có.
- m dòng: `u v w` — tuyến có thể kéo.

**Output**

`chi_phi so_tuyen_moi`, hoặc `-1`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ e, m ≤ 2·10⁵; 1 ≤ w ≤ 10⁹.

**Test mẫu**

Input:

```
6 1 8
2 3
1 2 4
1 3 7
2 4 6
3 4 5
4 5 3
5 6 8
4 6 9
3 6 12
```

Output:

```
20 4
```

**Giải thích test mẫu** (6 xã, tuyến có sẵn 2–3)

Thuật toán Kruskal: gộp sẵn các xã nối bằng tuyến có sẵn, rồi xét tuyến mới theo **chi phí tăng dần**, chỉ kéo nếu nối hai **cụm khác nhau** (dùng cấu trúc Disjoint Set Union).

| Tuyến (theo chi phí) | Hai đầu thuộc cụm | Kéo? | Các cụm sau đó | Tổng chi phí |
|---|---|---|---|---|
| (có sẵn) 2–3 | | ✔ miễn phí | {2,3} {1} {4} {5} {6} | 0 |
| 4–5 (3) | khác | ✔ | {2,3} {1} {4,5} {6} | 3 |
| 1–2 (4) | khác | ✔ | {1,2,3} {4,5} {6} | 7 |
| 3–4 (5) | khác | ✔ | {1,2,3,4,5} {6} | 12 |
| 2–4 (6) | cùng cụm | ✘ (tạo chu trình) | | 12 |
| 1–3 (7) | cùng cụm | ✘ | | 12 |
| 5–6 (8) | khác | ✔ | {1,…,6} — xong | **20** |

Kết quả `20 4`.

Chọn cho mỗi xã tuyến rẻ nhất của nó (tham lam "theo đỉnh") là sai (test 6): có thể tạo ra các cụm rời nhau rồi phải nối bằng tuyến đắt.

### Bộ test Bài 29

Test 1 là test mẫu ở trên.

**Test 2 — Đã nối đủ, không cần kéo thêm**

Input:

```
4 3 2
1 2
2 3
3 4
1 4 10
2 4 5
```

Output:

```
0 0
```

**Test 3 — Không thể nối hết (một xã bị cô lập)**

Input:

```
4 0 2
1 2 3
2 3 4
```

Output:

```
-1
```

**Test 4 — Chỉ 1 xã**

Input:

```
1 0 0
```

Output:

```
0 0
```

**Test 5 — Tuyến có sẵn tạo chu trình, tuyến mới trùng cặp xã**

Input:

```
4 3 4
1 2
2 3
3 1
1 4 9
1 4 2
3 4 5
2 4 2
```

Output:

```
2 1
```

**Test 6 — Chọn tuyến rẻ nhất của từng xã (tham lam theo đỉnh) là sai**

Input:

```
4 0 5
1 2 1
3 4 1
1 3 100
2 4 2
2 3 50
```

Output:

```
4 3
```

**Test 7 — Chi phí lớn (vượt 2^31)**

Input:

```
3 0 3
1 2 2000000000
2 3 2000000000
1 3 2100000000
```

Output:

```
4000000000 2
```

**Test 8 — Test lớn: 100000 xã, 200000 tuyến**

Input lớn (201 001 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(29)
n, m = 100000, 200000
print(n, 1000, m)
for _ in range(1000):
    print(random.randint(1, n), random.randint(1, n))
for i in range(2, n + 1):
    print(random.randint(1, i - 1), i, random.randint(1, 10**9))
for _ in range(m - (n - 1)):
    print(random.randint(1, n), random.randint(1, n), random.randint(1, 10**9))
```

Output:

```
28153557000935 98999
```

---

## Bài 30. Xe cứu thương

*Độ khó: ★★★ (Khá) · Kỹ thuật: Dijkstra + đếm số đường ngắn nhất*

Trung tâm cấp cứu đặt ở nút s của bản đồ thành phố gồm n nút giao và m con đường. Đường i nối uᵢ với vᵢ, đi mất wᵢ phút, loại tᵢ = 1 là **một chiều** (chỉ từ uᵢ đến vᵢ), tᵢ = 2 là **hai chiều**. Với mỗi địa chỉ được hỏi, hãy cho biết **thời gian ngắn nhất** để xe cứu thương tới đó, và **số con đường khác nhau** đạt thời gian ngắn nhất (theo modulo 10⁹ + 7) — để điều phối viên biết có bao nhiêu phương án dự phòng. Không tới được thì in `-1`.

Hai lộ trình khác nhau nếu dãy con đường đi qua khác nhau (hai con đường song song giữa cùng hai nút được tính là khác nhau).

**Input**

- Dòng 1: `n m s`.
- m dòng: `u v w t`.
- Dòng tiếp: q. Dòng cuối: q nút cần hỏi.

**Output**

q dòng: `thoi_gian so_cach` hoặc `-1`.

**Ràng buộc**

- 1 ≤ n ≤ 10⁵; 0 ≤ m ≤ 3·10⁵; 1 ≤ w ≤ 10⁹; 1 ≤ q ≤ n.

**Test mẫu**

Input:

```
6 8 1
1 2 4 2
1 3 2 2
3 2 2 2
2 4 5 2
3 4 7 1
4 5 3 2
2 5 9 2
5 6 1 1
4
4 5 6 1
```

Output:

```
9 3
12 3
13 3
0 1
```

**Giải thích test mẫu**

Thuật toán Dijkstra là thuật toán **tham lam**: mỗi lần lấy ra nút có khoảng cách tạm thời nhỏ nhất và "chốt" nó — vì mọi cạnh có trọng số dương, không đường vòng nào làm nó ngắn hơn được nữa. Đếm số cách: khi tìm được đường **ngắn hơn** tới v thì đặt `cach[v] = cach[u]`; khi tìm được đường **bằng** thì `cach[v] += cach[u]`.

| Chốt nút | Khoảng cách | Số cách | Cập nhật các nút kề |
|---|---|---|---|
| 1 | 0 | 1 | 2: 4 (1 cách); 3: 2 (1 cách) |
| 3 | 2 | 1 | 2: 2 + 2 = 4 = bằng → 2 cách; 4: 2 + 7 = 9 (1 cách, đường một chiều 3→4) |
| 2 | 4 | 2 | 4: 4 + 5 = 9 = bằng → 1 + 2 = 3 cách; 5: 4 + 9 = 13 (2 cách) |
| 4 | 9 | 3 | 5: 9 + 3 = 12 < 13 → 12, 3 cách |
| 5 | 12 | 3 | 6: 12 + 1 = 13 (3 cách) |
| 6 | 13 | 3 | — |

Truy vấn 4 → `9 3` (1→2→4, 1→3→2→4, 1→3→4); 5 → `12 3`; 6 → `13 3`; 1 → `0 1` (đứng yên tại chỗ là một cách).

### Bộ test Bài 30

Test 1 là test mẫu ở trên.

**Test 2 — Điểm không tới được (đường một chiều ngược hướng)**

Input:

```
3 2 1
2 1 5 1
2 3 5 2
3
2 3 1
```

Output:

```
-1
-1
0 1
```

**Test 3 — Hai con đường song song cùng độ dài giữa hai điểm**

Input:

```
3 3 1
1 2 4 2
1 2 4 2
2 3 1 2
2
2 3
```

Output:

```
4 2
5 2
```

**Test 4 — Lưới vuông: rất nhiều đường ngắn nhất**

Input:

```
9 12 1
1 2 1 2
2 3 1 2
4 5 1 2
5 6 1 2
7 8 1 2
8 9 1 2
1 4 1 2
4 7 1 2
2 5 1 2
5 8 1 2
3 6 1 2
6 9 1 2
2
9 5
```

Output:

```
4 6
2 2
```

**Test 5 — Đường tắt nhiều chặng ngắn hơn đường thẳng**

Input:

```
4 4 1
1 4 100 2
1 2 30 2
2 3 30 2
3 4 30 2
1
4
```

Output:

```
90 1
```

**Test 6 — Chỉ 1 nút**

Input:

```
1 0 1
1
1
```

Output:

```
0 1
```

**Test 7 — Test lớn: 100000 nút, 300000 đường, số đường đi cần lấy mod**

Input lớn (300 003 dòng) — sinh bằng đoạn Python sau, chạy `python3 gen.py > input.txt`:

```python
import random
random.seed(30)
n, m = 100000, 300000
print(n, m, 1)
edges = []
for i in range(2, n + 1):
    edges.append((random.randint(max(1, i - 5), i - 1), i, random.randint(1, 3), 2))
while len(edges) < m:
    u = random.randint(1, n)
    v = min(n, u + random.randint(1, 5))
    edges.append((u, v, random.randint(1, 3), random.choice([1, 2])))
for e in edges:
    print(*e)
print(5)
print(n, n // 2, 12345, 2, 99999)
```

Output:

```
35038 863643093
17488 271259521
4341 440860897
3 1
35039 727286179
```
