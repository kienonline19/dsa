# Sắp xếp trong Java: 20 bài luyện tập

Bốn nhóm, mỗi nhóm năm bài, từ dễ đến khá khó. Trong một nhóm, mỗi bài chỉ thay đổi một điểm so với bài trước, nên lời giải đúng của bài này là điểm xuất phát cho bài kế tiếp. Lời giải nằm trong tệp `sorting-solutions-vi.md`.

| Nhóm | Bài 1 | Bài 2 | Bài 3 | Bài 4 | Bài 5 | Độ khó |
|---|---|---|---|---|---|---|
| 1. Robot thư viện | 1.1 Kệ sách ngăn nắp | 1.2 Đếm số lần đổi chỗ | 1.3 Đếm số lượt | 1.4 Pin chỉ đủ K lượt | 1.5 Robot đi zíc zắc | Dễ |
| 2. Bảng xếp hạng Code Sprint | 2.1 Điểm cao xếp trước | 2.2 Bằng điểm thì ai nhanh hơn xếp trước | 2.3 Vẫn bằng nhau thì xét tên | 2.4 Đồng hạng | 2.5 Vòng chung kết | Dễ đến trung bình |
| 3. Xưởng ngọc trai | 3.1 Đôi hoa tai hợp nhất | 3.2 Vòng cổ K viên ngọc | 3.3 Vòng cổ dài nhất | 3.4 Có bao nhiêu đôi hoa tai? | 3.5 Hộp quà | Trung bình |
| 4. Ngôi sao mờ dần | 4.1 Sắp xếp nhật ký sao | 4.2 Cặp mờ dần | 4.3 Mờ mạnh | 4.4 Báo cáo từng đêm | 4.5 Mờ kép | Khá khó |

## Quy định chung cho mọi bài

- Đọc dữ liệu từ đầu vào chuẩn và ghi kết quả ra đầu ra chuẩn.
- Các số trên cùng một dòng cách nhau đúng một dấu cách. Dấu cách ở cuối dòng và một dấu xuống dòng thừa ở cuối kết quả được bỏ qua.
- Mọi giá trị đầu vào đều là số nguyên, trừ khi đề bài nói khác, và dữ liệu vào luôn thỏa mãn các ràng buộc.
- Giới hạn thời gian: 2 giây mỗi test. Giới hạn bộ nhớ: 256 MB.

## Cách đọc các bảng test

Các test `S1`, `S2`, … là test nhỏ và trường hợp biên. Mỗi ô mã trong cột Dữ liệu vào là một dòng của dữ liệu vào.

Các test `L1`, `L2`, … là test lớn nên được mô tả bằng công thức:

- `i` chạy từ 1 đến `N`. Các phép tính là phép tính số nguyên thông thường: `/` bỏ phần dư và `%` là phần dư. Hãy dùng `long` khi tính các công thức, vì một số tích vượt quá phạm vi của `int`.
- `c ? x : y` nghĩa là `x` nếu `c` đúng và `y` nếu `c` sai, giống như trong Java.
- `out[i]` là số thứ `i` trong kết quả mong đợi.
- `code(x)` là một tên gồm bốn chữ cái: viết `x` trong hệ cơ số 26 với `a` = 0, `b` = 1, …, `z` = 25, rồi thêm `a` vào bên trái cho đủ bốn chữ. Ví dụ, `code(0)` = `aaaa`, `code(1)` = `aaab` và `code(27)` = `aabb`.

Chương trình trong phần phụ lục in ra dữ liệu vào của mọi test lớn, nên không ai phải gõ tay.

---

# Nhóm 1: Robot thư viện

Bubbles là một robot nhỏ chuyên dọn kệ sách. Mỗi lần nó chỉ nhìn được hai cuốn sách đứng cạnh nhau.

## Bài 1.1: Kệ sách ngăn nắp

**Độ khó:** Dễ

Trên kệ có N cuốn sách xếp thành một hàng. Trong một **lượt**, Bubbles đi từ đầu trái đến đầu phải của kệ. Ở mỗi bước, nó so sánh hai cuốn sách cạnh nhau; nếu cuốn bên trái **cao hơn** cuốn bên phải thì nó đổi chỗ hai cuốn. Hai cuốn cao bằng nhau thì không đổi chỗ.

Bubbles lặp lại các lượt cho đến khi kệ được sắp xếp từ thấp đến cao. Hãy in ra chiều cao của các cuốn sách trên kệ sau khi sắp xếp.

Hãy tự viết các lượt này, không gọi hàm sắp xếp có sẵn trong thư viện. Bốn bài tiếp theo sẽ phát triển từ đây.

**Dữ liệu vào**

- Dòng 1: `N`, số cuốn sách.
- Dòng 2: `N` số nguyên `h[1] … h[N]`, chiều cao các cuốn sách từ trái sang phải.

**Kết quả**

Một dòng gồm `N` chiều cao theo thứ tự từ thấp đến cao.

**Ràng buộc**

- `1 ≤ N ≤ 2000`
- `1 ≤ h[i] ≤ 1000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
4 2 5 1 3
```

Kết quả:

```text
1 2 3 4 5
```

Giải thích: sau lượt 1, kệ sách là `2 4 1 3 5`; sau lượt 2 là `2 1 3 4 5`; sau lượt 3 là `1 2 3 4 5`.

**Ví dụ 2**

Dữ liệu vào:

```text
4
7 7 3 7
```

Kết quả:

```text
3 7 7 7
```

Giải thích: ở mỗi lượt trong hai lượt đầu, cuốn cao 3 dịch sang trái một vị trí. Các cuốn cao bằng nhau không đổi chỗ cho nhau.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`42` | `42` | Chỉ có một cuốn sách |
| S2 | `2`<br>`2 1` | `1 2` | Kệ nhỏ nhất cần đổi chỗ |
| S3 | `2`<br>`5 5` | `5 5` | Chiều cao bằng nhau |
| S4 | `6`<br>`1 2 3 4 5 6` | `1 2 3 4 5 6` | Đã sắp xếp sẵn |
| S5 | `6`<br>`6 5 4 3 2 1` | `1 2 3 4 5 6` | Thứ tự ngược |
| S6 | `7`<br>`3 1 3 2 1 2 3` | `1 1 2 2 3 3 3` | Nhiều chiều cao lặp lại |
| S7 | `5`<br>`2 3 4 5 1` | `1 2 3 4 5` | Cuốn thấp nhất ban đầu nằm ở đầu phải |
| S8 | `4`<br>`1000000 1 999999 2` | `1 2 999999 1000000` | Giới hạn của chiều cao |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 2000`<br>`h[i] = 2001 - i` | `out[i] = i` | Thứ tự ngược, phải làm nhiều việc nhất |
| L2 | `N = 1998`<br>`h[i] = (7919 * i) % 1999` | `out[i] = i` | Thứ tự lộn xộn, mọi chiều cao đều khác nhau |
| L3 | `N = 2000`<br>`h[i] = i % 2 + 1` | `out[i] = i <= 1000 ? 1 : 2` | Chỉ có hai chiều cao khác nhau |

## Bài 1.2: Đếm số lần đổi chỗ

**Độ khó:** Dễ

**Điểm mới của bài này:** in ra số lần đổi chỗ thay vì in kệ sách.

Mỗi lần đổi chỗ làm cánh tay robot mòn đi một chút, nên thư viện muốn biết Bubbles phải làm việc vất vả đến mức nào. Robot hoạt động đúng như trong Bài 1.1: ở mỗi lượt, nó đi từ trái sang phải và đổi chỗ hai cuốn sách cạnh nhau khi cuốn bên trái cao hơn. Nó lặp lại các lượt cho đến khi kệ được sắp xếp.

Hãy in ra tổng số lần đổi chỗ.

**Dữ liệu vào**

- Dòng 1: `N`, số cuốn sách.
- Dòng 2: `N` số nguyên `h[1] … h[N]`, chiều cao các cuốn sách từ trái sang phải.

**Kết quả**

Một số nguyên: tổng số lần đổi chỗ.

**Ràng buộc**

- `1 ≤ N ≤ 2000`
- `1 ≤ h[i] ≤ 1000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
4 2 5 1 3
```

Kết quả:

```text
6
```

Giải thích: lượt 1 đổi chỗ 3 lần, lượt 2 đổi chỗ 2 lần và lượt 3 đổi chỗ 1 lần. Tổng là 3 + 2 + 1 = 6.

**Ví dụ 2**

Dữ liệu vào:

```text
4
7 7 3 7
```

Kết quả:

```text
2
```

Giải thích: cuốn cao 3 lần lượt đổi chỗ với hai cuốn cao 7 ở bên trái nó. Các cuốn cao bằng nhau không bao giờ đổi chỗ.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`42` | `0` | Chỉ có một cuốn sách |
| S2 | `2`<br>`2 1` | `1` | Một lần đổi chỗ |
| S3 | `4`<br>`5 5 5 5` | `0` | Không được đổi chỗ các cuốn cao bằng nhau |
| S4 | `6`<br>`1 2 3 4 5 6` | `0` | Đã sắp xếp sẵn |
| S5 | `6`<br>`6 5 4 3 2 1` | `15` | Thứ tự ngược: 6 · 5 / 2 lần đổi chỗ |
| S6 | `7`<br>`3 1 3 2 1 2 3` | `8` | Nhiều chiều cao lặp lại |
| S7 | `5`<br>`2 3 4 5 1` | `4` | Cuốn thấp nhất đi hết chiều dài kệ |
| S8 | `5`<br>`5 1 2 3 4` | `4` | Cuốn cao nhất đi hết chiều dài kệ |
| S9 | `4`<br>`1000000 1 999999 2` | `4` | Giới hạn của chiều cao |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 2000`<br>`h[i] = 2001 - i` | `1999000` | Đáp án lớn nhất có thể |
| L2 | `N = 1998`<br>`h[i] = (7919 * i) % 1999` | `1020678` | Thứ tự lộn xộn |
| L3 | `N = 2000`<br>`h[i] = i % 2 + 1` | `500500` | Chỉ có hai chiều cao khác nhau |
| L4 | `N = 2000`<br>`h[i] = 7` | `0` | Mọi cuốn sách cao bằng nhau |

## Bài 1.3: Đếm số lượt

**Độ khó:** Dễ

**Điểm mới của bài này:** robot tự quyết định khi nào dừng, và bạn đếm số lượt thay vì số lần đổi chỗ.

Bubbles không nhìn được cả kệ sách, nên nó chỉ biết kệ đã được sắp xếp khi đi hết một lượt **mà không đổi chỗ lần nào**. Sau lượt như vậy, nó dừng lại.

Hãy in ra tổng số lượt. Lượt cuối cùng, tức là lượt không có lần đổi chỗ nào, cũng được tính.

**Dữ liệu vào**

- Dòng 1: `N`, số cuốn sách.
- Dòng 2: `N` số nguyên `h[1] … h[N]`, chiều cao các cuốn sách từ trái sang phải.

**Kết quả**

Một số nguyên: tổng số lượt.

**Ràng buộc**

- `1 ≤ N ≤ 2000`
- `1 ≤ h[i] ≤ 1000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
4 2 5 1 3
```

Kết quả:

```text
4
```

Giải thích: các lượt 1, 2 và 3 lần lượt đổi chỗ 3, 2 và 1 lần. Lượt 4 không đổi chỗ lần nào, nên Bubbles dừng sau 4 lượt.

**Ví dụ 2**

Dữ liệu vào:

```text
3
10 20 30
```

Kết quả:

```text
1
```

Giải thích: kệ đã được sắp xếp sẵn, nhưng Bubbles cần một lượt để biết điều đó.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`42` | `1` | Chỉ có một cuốn sách vẫn cần một lượt |
| S2 | `2`<br>`2 1` | `2` | Một lượt có đổi chỗ, một lượt kiểm tra |
| S3 | `4`<br>`5 5 5 5` | `1` | Không được đổi chỗ các cuốn cao bằng nhau |
| S4 | `6`<br>`1 2 3 4 5 6` | `1` | Đã sắp xếp sẵn |
| S5 | `6`<br>`6 5 4 3 2 1` | `6` | Thứ tự ngược cần N lượt, không phải N - 1 |
| S6 | `5`<br>`5 1 2 3 4` | `2` | Cuốn cao nằm bên trái di chuyển nhanh |
| S7 | `5`<br>`2 3 4 5 1` | `5` | Cuốn thấp nằm bên phải di chuyển chậm |
| S8 | `7`<br>`3 1 3 2 1 2 3` | `4` | Nhiều chiều cao lặp lại |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 2000`<br>`h[i] = 2001 - i` | `2000` | Thứ tự ngược |
| L2 | `N = 1998`<br>`h[i] = (7919 * i) % 1999` | `1971` | Thứ tự lộn xộn |
| L3 | `N = 2000`<br>`h[i] = i` | `1` | Đã sắp xếp sẵn |
| L4 | `N = 2000`<br>`h[i] = i == 2000 ? 1 : i + 1` | `2000` | Một cuốn thấp nằm ở đầu phải |

## Bài 1.4: Pin chỉ đủ K lượt

**Độ khó:** Dễ

**Điểm mới của bài này:** pin chỉ đủ cho nhiều nhất K lượt, và bạn lại in ra kệ sách.

Bubbles hoạt động như trong Bài 1.3, nhưng pin của nó chỉ đủ cho **nhiều nhất K lượt**. Nó dừng khi hết pin hoặc khi có một lượt không đổi chỗ lần nào, tùy điều kiện nào xảy ra trước.

Hãy in ra chiều cao các cuốn sách trên kệ tại thời điểm Bubbles dừng.

**Dữ liệu vào**

- Dòng 1: `N` và `K`, số cuốn sách và số lượt tối đa mà pin cho phép.
- Dòng 2: `N` số nguyên `h[1] … h[N]`, chiều cao các cuốn sách từ trái sang phải.

**Kết quả**

Một dòng gồm `N` chiều cao từ trái sang phải khi Bubbles dừng.

**Ràng buộc**

- `1 ≤ N ≤ 2000`
- `0 ≤ K ≤ 1000000000`
- `1 ≤ h[i] ≤ 1000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5 1
4 2 5 1 3
```

Kết quả:

```text
2 4 1 3 5
```

Giải thích: trong lượt duy nhất, Bubbles so sánh 4 và 2 (đổi chỗ), 4 và 5 (không đổi), 5 và 1 (đổi chỗ), rồi 5 và 3 (đổi chỗ).

**Ví dụ 2**

Dữ liệu vào:

```text
5 2
4 2 5 1 3
```

Kết quả:

```text
2 1 3 4 5
```

Giải thích: lượt 2 bắt đầu từ `2 4 1 3 5`. Cuốn 4 đổi chỗ với cuốn 1, rồi với cuốn 3.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 0`<br>`42` | `42` | Chỉ có một cuốn sách và hết pin ngay từ đầu |
| S2 | `4 0`<br>`4 3 2 1` | `4 3 2 1` | K = 0 thì kệ giữ nguyên |
| S3 | `4 1`<br>`4 3 2 1` | `3 2 1 4` | Đúng một lượt |
| S4 | `4 3`<br>`4 3 2 1` | `1 2 3 4` | Pin vừa đủ dùng |
| S5 | `4 1000000000`<br>`4 3 2 1` | `1 2 3 4` | K lớn hơn nhiều so với mức cần thiết |
| S6 | `6 2`<br>`1 2 3 4 5 6` | `1 2 3 4 5 6` | Đã sắp xếp sẵn |
| S7 | `5 3`<br>`2 3 4 5 1` | `2 1 3 4 5` | Mỗi lượt, cuốn thấp nhất dịch một vị trí |
| S8 | `5 1`<br>`5 5 1 5 5` | `5 1 5 5 5` | Chiều cao bằng nhau |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 2000`, `K = 500`<br>`h[i] = 2001 - i` | `out[i] = i <= 1500 ? 1501 - i : i` | Kết quả mới sắp xếp được một phần |
| L2 | `N = 1998`, `K = 500`<br>`h[i] = (7919 * i) % 1999` | 1998 số<br>đầu: `20 23 26 29 32`<br>cuối: `1994 1995 1996 1997 1998` | Thứ tự lộn xộn |
| L3 | `N = 2000`, `K = 1000000000`<br>`h[i] = 2001 - i` | `out[i] = i` | Mô phỏng đủ K lượt là quá chậm |

## Bài 1.5: Robot đi zíc zắc

**Độ khó:** Dễ, nhưng khó nhất trong nhóm này

**Điểm mới của bài này:** robot làm việc cả trên đường quay về.

Đi về đầu trái mà không làm gì thì phí pin. Sau khi được nâng cấp, Bubbles đổi chiều sau mỗi lượt:

- Các lượt 1, 3, 5, … đi từ đầu trái sang đầu phải.
- Các lượt 2, 4, 6, … đi từ đầu phải sang đầu trái.

Ở cả hai chiều, Bubbles so sánh hai cuốn sách cạnh nhau và đổi chỗ nếu cuốn **bên trái** cao hơn cuốn bên phải. Giống như Bài 1.4, nó dừng sau K lượt hoặc sau một lượt không đổi chỗ lần nào, tùy điều kiện nào xảy ra trước.

Hãy in ra chiều cao các cuốn sách trên kệ tại thời điểm Bubbles dừng.

**Dữ liệu vào**

- Dòng 1: `N` và `K`, số cuốn sách và số lượt tối đa mà pin cho phép.
- Dòng 2: `N` số nguyên `h[1] … h[N]`, chiều cao các cuốn sách từ trái sang phải.

**Kết quả**

Một dòng gồm `N` chiều cao từ trái sang phải khi Bubbles dừng.

**Ràng buộc**

- `1 ≤ N ≤ 2000`
- `0 ≤ K ≤ 1000000000`
- `1 ≤ h[i] ≤ 1000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5 2
4 2 5 1 3
```

Kết quả:

```text
1 2 4 3 5
```

Giải thích: lượt 1 đi sang phải và cho `2 4 1 3 5`. Lượt 2 đi sang trái: 3 và 5 giữ nguyên, 1 và 3 giữ nguyên, 4 và 1 đổi chỗ, rồi 2 và 1 đổi chỗ. Cuốn thấp nhất về đến đầu trái chỉ trong một lượt.

**Ví dụ 2**

Dữ liệu vào:

```text
5 3
4 2 5 1 3
```

Kết quả:

```text
1 2 3 4 5
```

Giải thích: lượt 3 lại đi sang phải, bắt đầu từ `1 2 4 3 5`, và đổi chỗ 4 với 3.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 5`<br>`42` | `42` | Chỉ có một cuốn sách |
| S2 | `2 1`<br>`2 1` | `1 2` | Kệ nhỏ nhất cần đổi chỗ |
| S3 | `4 0`<br>`4 3 2 1` | `4 3 2 1` | K = 0 thì kệ giữ nguyên |
| S4 | `4 1`<br>`4 3 2 1` | `3 2 1 4` | Lượt đầu tiên đi từ trái sang phải |
| S5 | `4 2`<br>`4 3 2 1` | `1 3 2 4` | Lượt thứ hai đi từ phải sang trái |
| S6 | `4 1000000000`<br>`4 3 2 1` | `1 2 3 4` | K lớn hơn nhiều so với mức cần thiết |
| S7 | `5 2`<br>`2 3 4 5 1` | `1 2 3 4 5` | Ở đây hai lượt là đủ; Bài 1.4 cần bốn lượt |
| S8 | `5 2`<br>`5 5 1 5 5` | `1 5 5 5 5` | Chiều cao bằng nhau |
| S9 | `6 3`<br>`6 5 4 3 2 1` | `1 4 3 2 5 6` | Ba lượt, dừng trước khi kệ được sắp xếp xong |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 2000`, `K = 500`<br>`h[i] = 2001 - i` | `out[i] = i <= 250 ? i : (i <= 1750 ? 2001 - i : i)` | Hai đầu đã sắp xếp, phần giữa vẫn ngược |
| L2 | `N = 1998`, `K = 5`<br>`h[i] = (7919 * i) % 1999` | 1998 số<br>đầu: `1 2 1691 1614 1537`<br>cuối: `308 231 1996 1997 1998` | Thứ tự lộn xộn, số lượt lẻ |
| L3 | `N = 2000`, `K = 1000000000`<br>`h[i] = 2001 - i` | `out[i] = i` | Mô phỏng đủ K lượt là quá chậm |

---

# Nhóm 2: Bảng xếp hạng Code Sprint

Code Sprint là một cuộc thi lập trình trực tuyến. Bạn đang xây dựng bảng xếp hạng cho cuộc thi, và ban tổ chức cứ liên tục yêu cầu thêm tính năng mới.

## Bài 2.1: Điểm cao xếp trước

**Độ khó:** Dễ

Có N người tham gia. Danh sách được cho theo thứ tự đăng ký. Điểm có thể âm vì nộp bài sai sẽ bị trừ điểm.

Hãy in ra tên các thí sinh theo điểm từ cao xuống thấp. Nếu nhiều người bằng điểm nhau, người **đăng ký sớm hơn** đứng trước.

**Dữ liệu vào**

- Dòng 1: `N`, số thí sinh.
- `N` dòng tiếp theo: `name score` (tên và điểm), mỗi dòng một thí sinh, theo thứ tự đăng ký.

**Kết quả**

`N` dòng: tên các thí sinh theo thứ tự trên bảng xếp hạng, mỗi dòng một tên.

**Ràng buộc**

- `1 ≤ N ≤ 100000`
- Mỗi tên gồm 1 đến 10 chữ cái thường `a`–`z`, và mọi tên đều khác nhau.
- `-2000000000 ≤ score ≤ 2000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
zoe 50
leo 80
ana 50
kim 90
mai 80
```

Kết quả:

```text
kim
leo
mai
zoe
ana
```

Giải thích: kim có điểm cao nhất. leo và mai cùng được 80 điểm, và leo đăng ký trước. zoe và ana cùng được 50 điểm, và zoe đăng ký trước.

**Ví dụ 2**

Dữ liệu vào:

```text
3
amy -20
bob 0
cat -5
```

Kết quả:

```text
bob
cat
amy
```

Giải thích: 0 lớn hơn -5, và -5 lớn hơn -20.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`solo 0` | `solo` | Chỉ có một thí sinh |
| S2 | `3`<br>`c 10`<br>`a 10`<br>`b 10` | `c`<br>`a`<br>`b` | Tất cả bằng điểm: giữ nguyên thứ tự đăng ký |
| S3 | `3`<br>`a 1`<br>`b 2`<br>`c 3` | `c`<br>`b`<br>`a` | Dữ liệu vào theo thứ tự ngược |
| S4 | `3`<br>`a 3`<br>`b 2`<br>`c 1` | `a`<br>`b`<br>`c` | Dữ liệu vào đã đúng thứ tự |
| S5 | `3`<br>`low -2000000000`<br>`high 2000000000`<br>`mid 0` | `high`<br>`mid`<br>`low` | Trừ hai điểm số cho nhau làm tràn số `int` |
| S6 | `5`<br>`a 5`<br>`b 7`<br>`c 5`<br>`d 7`<br>`e 5` | `b`<br>`d`<br>`a`<br>`c`<br>`e` | Hai nhóm thí sinh bằng điểm |
| S7 | `3`<br>`x -1`<br>`y -3`<br>`z -2` | `x`<br>`z`<br>`y` | Chỉ có điểm âm |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 100000`<br>`name[i] = code(100001 - i)`<br>`score[i] = 500` | 100000 dòng<br>đầu: `frye`, `fryd`, `fryc`<br>cuối: `aaad`, `aaac`, `aaab` | Tất cả bằng điểm: kết quả có cùng thứ tự với dữ liệu vào |
| L2 | `N = 100000`<br>`name[i] = code(i)`<br>`score[i] = i` | 100000 dòng<br>đầu: `frye`, `fryd`, `fryc`<br>cuối: `aaad`, `aaac`, `aaab` | Mọi điểm đều khác nhau, theo thứ tự ngược |
| L3 | `N = 100000`<br>`name[i] = code((7919 * i) % 100003)`<br>`score[i] = i % 10` | 100000 dòng<br>đầu: `eblf`, `cwqs`, `brwf`<br>cuối: `balh`, `fnpb`, `eiuo` | Mười nhóm lớn gồm các thí sinh bằng điểm |

## Bài 2.2: Bằng điểm thì ai nhanh hơn xếp trước

**Độ khó:** Dễ

**Điểm mới của bài này:** thêm khóa sắp xếp thứ hai, theo chiều ngược lại.

Có nhiều người bằng điểm nhau, nên ban tổ chức ghi thêm thời gian làm bài của mỗi người, tính bằng giây.

Hãy in ra tên các thí sinh theo điểm từ cao xuống thấp. Nếu bằng điểm, người có **thời gian nhỏ hơn** đứng trước. Nếu thời gian cũng bằng nhau, người **đăng ký sớm hơn** đứng trước.

**Dữ liệu vào**

- Dòng 1: `N`, số thí sinh.
- `N` dòng tiếp theo: `name score time` (tên, điểm và thời gian), mỗi dòng một thí sinh, theo thứ tự đăng ký.

**Kết quả**

`N` dòng: tên các thí sinh theo thứ tự trên bảng xếp hạng, mỗi dòng một tên.

**Ràng buộc**

- `1 ≤ N ≤ 100000`
- Mỗi tên gồm 1 đến 10 chữ cái thường `a`–`z`, và mọi tên đều khác nhau.
- `-2000000000 ≤ score ≤ 2000000000`
- `0 ≤ time ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
zoe 50 30
leo 80 45
ana 50 30
kim 90 60
mai 80 40
```

Kết quả:

```text
kim
mai
leo
zoe
ana
```

Giải thích: mai và leo cùng được 80 điểm, nhưng mai nhanh hơn (40 < 45). zoe và ana bằng nhau cả về điểm lẫn thời gian, nên thứ tự đăng ký quyết định.

**Ví dụ 2**

Dữ liệu vào:

```text
3
amy 100 50
bob 90 10
cat 100 20
```

Kết quả:

```text
cat
amy
bob
```

Giải thích: bob nhanh nhất nhưng điểm thấp hơn. Thời gian chỉ được xét khi bằng điểm.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`solo 0 0` | `solo` | Chỉ có một thí sinh |
| S2 | `3`<br>`c 10 5`<br>`a 10 5`<br>`b 10 5` | `c`<br>`a`<br>`b` | Bằng nhau mọi mặt: giữ nguyên thứ tự đăng ký |
| S3 | `3`<br>`a 10 30`<br>`b 10 10`<br>`c 10 20` | `b`<br>`c`<br>`a` | Cùng điểm, khác thời gian |
| S4 | `2`<br>`fast 1 0`<br>`slow 2 1000000000` | `slow`<br>`fast` | Thời gian không bao giờ được ưu tiên hơn điểm |
| S5 | `3`<br>`a -2000000000 0`<br>`b 2000000000 1000000000`<br>`c 2000000000 0` | `c`<br>`b`<br>`a` | Giới hạn của cả hai giá trị |
| S6 | `5`<br>`a 5 3`<br>`b 7 9`<br>`c 5 1`<br>`d 7 9`<br>`e 5 3` | `b`<br>`d`<br>`c`<br>`a`<br>`e` | Kết hợp cả ba quy tắc |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 100000`<br>`name[i] = code(100001 - i)`<br>`score[i] = 500`<br>`time[i] = 60` | 100000 dòng<br>đầu: `frye`, `fryd`, `fryc`<br>cuối: `aaad`, `aaac`, `aaab` | Bằng nhau mọi mặt: kết quả có cùng thứ tự với dữ liệu vào |
| L2 | `N = 100000`<br>`name[i] = code(i)`<br>`score[i] = 0`<br>`time[i] = 100001 - i` | 100000 dòng<br>đầu: `frye`, `fryd`, `fryc`<br>cuối: `aaad`, `aaac`, `aaab` | Chỉ thời gian quyết định |
| L3 | `N = 100000`<br>`name[i] = code((7919 * i) % 100003)`<br>`score[i] = i % 10`<br>`time[i] = i % 7` | 100000 dòng<br>đầu: `fafm`, `ckqg`, `fmzh`<br>cuối: `anrm`, `dqan`, `balh` | Nhiều trường hợp bằng nhau ở cả hai khóa |

## Bài 2.3: Vẫn bằng nhau thì xét tên

**Độ khó:** Dễ đến trung bình

**Điểm mới của bài này:** tên thay cho thứ tự đăng ký ở khóa cuối cùng.

Một số thí sinh phàn nàn rằng xét theo thứ tự đăng ký là không công bằng, nên thứ tự này không còn được dùng nữa.

Hãy in ra tên các thí sinh theo điểm từ cao xuống thấp. Nếu bằng điểm, người có **thời gian nhỏ hơn** đứng trước. Nếu thời gian cũng bằng nhau thì xét tên theo **thứ tự từ điển**. Theo thứ tự từ điển, `ann` đứng trước `anna`, và `anna` đứng trước `bo`.

**Dữ liệu vào**

- Dòng 1: `N`, số thí sinh.
- `N` dòng tiếp theo: `name score time` (tên, điểm và thời gian), mỗi dòng một thí sinh.

**Kết quả**

`N` dòng: tên các thí sinh theo thứ tự trên bảng xếp hạng, mỗi dòng một tên.

**Ràng buộc**

- `1 ≤ N ≤ 100000`
- Mỗi tên gồm 1 đến 10 chữ cái thường `a`–`z`, và mọi tên đều khác nhau.
- `-2000000000 ≤ score ≤ 2000000000`
- `0 ≤ time ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
zoe 50 30
leo 80 45
ana 50 30
kim 90 60
mai 80 40
```

Kết quả:

```text
kim
mai
leo
ana
zoe
```

Giải thích: đây là dữ liệu vào của Bài 2.2, Ví dụ 1. Chỉ hai tên cuối đổi chỗ cho nhau: zoe và ana bằng nhau cả về điểm lẫn thời gian, và ana đứng trước theo thứ tự từ điển.

**Ví dụ 2**

Dữ liệu vào:

```text
3
bo 70 15
anna 70 15
ann 70 15
```

Kết quả:

```text
ann
anna
bo
```

Giải thích: cả ba bằng nhau về điểm và thời gian, nên chỉ còn xét tên. Tên ngắn hơn không phải lúc nào cũng đứng trước: anna đứng trước bo.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`solo 0 0` | `solo` | Chỉ có một thí sinh |
| S2 | `3`<br>`c 10 5`<br>`a 10 5`<br>`b 10 5` | `a`<br>`b`<br>`c` | Bằng nhau mọi mặt: xét thứ tự từ điển |
| S3 | `3`<br>`abcd 1 1`<br>`abc 1 1`<br>`ab 1 1` | `ab`<br>`abc`<br>`abcd` | Mỗi tên là phần đầu của tên dài hơn kế tiếp |
| S4 | `3`<br>`zed 9 1`<br>`amy 9 2`<br>`bob 8 0` | `zed`<br>`amy`<br>`bob` | Tên chỉ là khóa cuối cùng |
| S5 | `3`<br>`b 2000000000 1000000000`<br>`a 2000000000 1000000000`<br>`z -2000000000 0` | `a`<br>`b`<br>`z` | Giới hạn của cả hai giá trị |
| S6 | `5`<br>`a 5 3`<br>`d 7 9`<br>`c 5 1`<br>`b 7 9`<br>`e 5 3` | `b`<br>`d`<br>`c`<br>`a`<br>`e` | Kết hợp cả ba quy tắc |
| S7 | `2`<br>`zzzzzzzzzz 0 0`<br>`zzzzzzzzza 0 0` | `zzzzzzzzza`<br>`zzzzzzzzzz` | Các tên dài nhất, chỉ khác nhau ở chữ cái cuối |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 100000`<br>`name[i] = code(100001 - i)`<br>`score[i] = 500`<br>`time[i] = 60` | 100000 dòng<br>đầu: `aaab`, `aaac`, `aaad`<br>cuối: `fryc`, `fryd`, `frye` | Chỉ tên quyết định |
| L2 | `N = 100000`<br>`name[i] = code(i)`<br>`score[i] = 0`<br>`time[i] = 100001 - i` | 100000 dòng<br>đầu: `frye`, `fryd`, `fryc`<br>cuối: `aaad`, `aaac`, `aaab` | Chỉ thời gian quyết định |
| L3 | `N = 100000`<br>`name[i] = code((7919 * i) % 100003)`<br>`score[i] = i % 10`<br>`time[i] = i % 7` | 100000 dòng<br>đầu: `aact`, `aaga`, `aagl`<br>cuối: `frrr`, `fruy`, `frvj` | Nhiều trường hợp bằng nhau ở cả hai khóa |

## Bài 2.4: Đồng hạng

**Độ khó:** Trung bình

**Điểm mới của bài này:** thứ tự vẫn như cũ, nhưng mỗi dòng bắt đầu bằng thứ hạng.

Các tên được sắp xếp như trong Bài 2.3: điểm cao hơn đứng trước, rồi đến thời gian nhỏ hơn, rồi đến thứ tự từ điển. Bây giờ mỗi thí sinh còn có một **hạng**, bằng 1 cộng với số thí sinh thực sự giỏi hơn người đó. Một thí sinh được coi là thực sự giỏi hơn nếu có điểm cao hơn, hoặc cùng điểm nhưng thời gian nhỏ hơn. Tên không ảnh hưởng đến hạng.

Như vậy, các thí sinh có cùng điểm và cùng thời gian sẽ đồng hạng, và các số ngay sau nhóm đồng hạng bị bỏ qua. Ví dụ, các hạng có thể là 1, 2, 2, 4.

**Dữ liệu vào**

- Dòng 1: `N`, số thí sinh.
- `N` dòng tiếp theo: `name score time` (tên, điểm và thời gian), mỗi dòng một thí sinh.

**Kết quả**

`N` dòng theo thứ tự trên bảng xếp hạng, mỗi dòng có dạng `rank name` (hạng và tên).

**Ràng buộc**

- `1 ≤ N ≤ 100000`
- Mỗi tên gồm 1 đến 10 chữ cái thường `a`–`z`, và mọi tên đều khác nhau.
- `-2000000000 ≤ score ≤ 2000000000`
- `0 ≤ time ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
zoe 50 30
leo 80 45
ana 50 30
kim 90 60
mai 80 40
```

Kết quả:

```text
1 kim
2 mai
3 leo
4 ana
4 zoe
```

Giải thích: mai và leo cùng điểm nhưng khác thời gian, nên không đồng hạng. ana và zoe bằng nhau ở cả hai giá trị, nên cùng xếp hạng 4.

**Ví dụ 2**

Dữ liệu vào:

```text
4
amy 50 10
bob 80 20
cat 80 20
dan 90 30
```

Kết quả:

```text
1 dan
2 bob
2 cat
4 amy
```

Giải thích: bob và cat cùng xếp hạng 2. Có ba thí sinh giỏi hơn amy, nên amy xếp hạng 4 và không ai có hạng 3.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`solo 0 0` | `1 solo` | Chỉ có một thí sinh |
| S2 | `3`<br>`c 10 5`<br>`a 10 5`<br>`b 10 5` | `1 a`<br>`1 b`<br>`1 c` | Tất cả cùng xếp hạng 1 |
| S3 | `2`<br>`a 10 1`<br>`b 10 2` | `1 a`<br>`2 b` | Cùng điểm, khác thời gian: không đồng hạng |
| S4 | `2`<br>`a 10 5`<br>`b 9 5` | `1 a`<br>`2 b` | Cùng thời gian, khác điểm: không đồng hạng |
| S5 | `5`<br>`a 9 1`<br>`b 9 1`<br>`c 8 1`<br>`d 8 1`<br>`e 7 1` | `1 a`<br>`1 b`<br>`3 c`<br>`3 d`<br>`5 e` | Có số bị bỏ qua sau mỗi nhóm đồng hạng |
| S6 | `3`<br>`a 1 1`<br>`b 2 1`<br>`c 3 1` | `1 c`<br>`2 b`<br>`3 a` | Không có đồng hạng |
| S7 | `3`<br>`b 2000000000 1000000000`<br>`a 2000000000 1000000000`<br>`z -2000000000 0` | `1 a`<br>`1 b`<br>`3 z` | Giới hạn của cả hai giá trị |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 100000`<br>`name[i] = code(100001 - i)`<br>`score[i] = 500`<br>`time[i] = 60` | 100000 dòng<br>đầu: `1 aaab`, `1 aaac`, `1 aaad`<br>cuối: `1 fryc`, `1 fryd`, `1 frye` | Một nhóm đồng hạng khổng lồ |
| L2 | `N = 100000`<br>`name[i] = code(i)`<br>`score[i] = 0`<br>`time[i] = 100001 - i` | 100000 dòng<br>đầu: `1 frye`, `2 fryd`, `3 fryc`<br>cuối: `99998 aaad`, `99999 aaac`, `100000 aaab` | Hoàn toàn không có đồng hạng |
| L3 | `N = 100000`<br>`name[i] = code((7919 * i) % 100003)`<br>`score[i] = i % 10`<br>`time[i] = i % 7` | 100000 dòng<br>đầu: `1 aact`, `1 aaga`, `1 aagl`<br>cuối: `98572 frrr`, `98572 fruy`, `98572 frvj` | 70 nhóm thí sinh đồng hạng |

## Bài 2.5: Vòng chung kết

**Độ khó:** Trung bình

**Điểm mới của bài này:** chỉ in ra các thí sinh có hạng không vượt quá K.

Những thí sinh giỏi nhất được mời vào vòng chung kết. Một thí sinh được đi tiếp nếu hạng của họ, tính như trong Bài 2.4, **không vượt quá K**. Khi có đồng hạng ngay tại vị trí cuối cùng được chọn, số người đi tiếp có thể nhiều hơn K, và điều đó hợp lệ: những người có thành tích như nhau được đối xử như nhau.

Hãy in ra các thí sinh được đi tiếp theo thứ tự trên bảng xếp hạng, kèm theo hạng.

**Dữ liệu vào**

- Dòng 1: `N` và `K`, số thí sinh và hạng cuối cùng được đi tiếp.
- `N` dòng tiếp theo: `name score time` (tên, điểm và thời gian), mỗi dòng một thí sinh.

**Kết quả**

Mỗi thí sinh được đi tiếp ghi trên một dòng dạng `rank name` (hạng và tên), theo thứ tự trên bảng xếp hạng.

**Ràng buộc**

- `1 ≤ K ≤ N ≤ 100000`
- Mỗi tên gồm 1 đến 10 chữ cái thường `a`–`z`, và mọi tên đều khác nhau.
- `-2000000000 ≤ score ≤ 2000000000`
- `0 ≤ time ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
4 2
amy 50 10
bob 80 20
cat 80 20
dan 90 30
```

Kết quả:

```text
1 dan
2 bob
2 cat
```

Giải thích: bob và cat cùng xếp hạng 2, nên có ba thí sinh đi tiếp dù K bằng 2.

**Ví dụ 2**

Dữ liệu vào:

```text
5 3
zoe 50 30
leo 80 45
ana 50 30
kim 90 60
mai 80 40
```

Kết quả:

```text
1 kim
2 mai
3 leo
```

Giải thích: ana và zoe xếp hạng 4, nên không được đi tiếp.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 1`<br>`solo 0 0` | `1 solo` | Chỉ có một thí sinh |
| S2 | `3 1`<br>`c 10 5`<br>`a 10 5`<br>`b 10 5` | `1 a`<br>`1 b`<br>`1 c` | K = 1 nhưng tất cả đều đi tiếp |
| S3 | `4 3`<br>`amy 50 10`<br>`bob 80 20`<br>`cat 80 20`<br>`dan 90 30` | `1 dan`<br>`2 bob`<br>`2 cat` | Không ai có hạng 3 |
| S4 | `4 4`<br>`amy 50 10`<br>`bob 80 20`<br>`cat 80 20`<br>`dan 90 30` | `1 dan`<br>`2 bob`<br>`2 cat`<br>`4 amy` | K = N: tất cả đều đi tiếp |
| S5 | `3 1`<br>`a 1 1`<br>`b 2 1`<br>`c 3 1` | `1 c` | Một người thắng rõ ràng |
| S6 | `5 3`<br>`a 9 1`<br>`b 9 1`<br>`c 8 1`<br>`d 8 1`<br>`e 7 1` | `1 a`<br>`1 b`<br>`3 c`<br>`3 d` | Đồng hạng ngay tại hạng K |
| S7 | `5 2`<br>`a 9 1`<br>`b 9 1`<br>`c 8 1`<br>`d 8 1`<br>`e 7 1` | `1 a`<br>`1 b` | Không ai có hạng 2 |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 100000`, `K = 1`<br>`name[i] = code(100001 - i)`<br>`score[i] = 500`<br>`time[i] = 60` | 100000 dòng<br>đầu: `1 aaab`, `1 aaac`, `1 aaad`<br>cuối: `1 fryc`, `1 fryd`, `1 frye` | K = 1 nhưng tất cả đều đi tiếp |
| L2 | `N = 100000`, `K = 3`<br>`name[i] = code(i)`<br>`score[i] = 0`<br>`time[i] = 100001 - i` | `1 frye`<br>`2 fryd`<br>`3 fryc` | Không có đồng hạng: đúng K dòng |
| L3 | `N = 100000`, `K = 5000`<br>`name[i] = code((7919 * i) % 100003)`<br>`score[i] = i % 10`<br>`time[i] = i % 7` | 5714 dòng<br>đầu: `1 aact`, `1 aaga`, `1 aagl`<br>cuối: `4287 frsp`, `4287 frta`, `4287 frwh` | Nhóm đồng hạng lớn ngay tại vị trí cuối cùng được chọn |

---

# Nhóm 3: Xưởng ngọc trai

Một thợ kim hoàn có một khay ngọc trai. Trang sức đẹp nhất khi các viên ngọc nặng gần bằng nhau.

## Bài 3.1: Đôi hoa tai hợp nhất

**Độ khó:** Dễ đến trung bình

Một đôi hoa tai cần hai viên ngọc. Hãy chọn hai **viên ngọc khác nhau** trong khay sao cho chênh lệch khối lượng giữa chúng nhỏ nhất. Hai viên khác nhau vẫn có thể nặng bằng nhau.

Hãy in ra độ chênh lệch nhỏ nhất có thể.

**Dữ liệu vào**

- Dòng 1: `N`, số viên ngọc.
- Dòng 2: `N` số nguyên `w[1] … w[N]`, khối lượng các viên ngọc, tính bằng microgam.

**Kết quả**

Một số nguyên: độ chênh lệch khối lượng nhỏ nhất giữa hai viên ngọc.

**Ràng buộc**

- `2 ≤ N ≤ 500000`
- `1 ≤ w[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
6
30 12 45 14 60 33
```

Kết quả:

```text
2
```

Giải thích: hai viên nặng 12 và 14 chênh nhau 2. Không có cặp nào gần nhau hơn.

**Ví dụ 2**

Dữ liệu vào:

```text
4
8 3 8 20
```

Kết quả:

```text
0
```

Giải thích: có hai viên cùng nặng 8, nên chúng hợp nhau hoàn hảo.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `2`<br>`1 1000000000` | `999999999` | N nhỏ nhất và đáp án lớn nhất có thể |
| S2 | `2`<br>`7 7` | `0` | Hai viên nặng bằng nhau |
| S3 | `5`<br>`1 2 3 4 5` | `1` | Đã sắp xếp sẵn |
| S4 | `5`<br>`50 40 30 20 10` | `10` | Thứ tự ngược |
| S5 | `4`<br>`100 1 50 99` | `1` | Hai viên gần nhau nhất về khối lượng lại nằm xa nhau trong dữ liệu vào |
| S6 | `6`<br>`1 5 10 16 23 31` | `4` | Cặp gần nhau nhất là cặp nhẹ nhất |
| S7 | `5`<br>`1 11 20 28 35` | `7` | Cặp gần nhau nhất là cặp nặng nhất |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`<br>`w[i] = 1 + (123456789 * i) % 1000000000` | `91` | Khối lượng lộn xộn trải trên toàn bộ phạm vi |
| L2 | `N = 500000`<br>`w[i] = 2000 * i` | `2000` | Khoảng cách đều nhau |
| L3 | `N = 500000`<br>`w[i] = 5` | `0` | Mọi viên nặng bằng nhau |

## Bài 3.2: Vòng cổ K viên ngọc

**Độ khó:** Trung bình

**Điểm mới của bài này:** chọn K viên ngọc thay vì hai viên.

**Độ chênh** của một nhóm ngọc là khối lượng của viên nặng nhất trừ đi khối lượng của viên nhẹ nhất. Nhóm chỉ gồm một viên thì có độ chênh bằng 0.

Một khách hàng đặt một chiếc vòng cổ có đúng K viên ngọc. Hãy chọn K viên sao cho độ chênh nhỏ nhất, và in ra độ chênh đó.

**Dữ liệu vào**

- Dòng 1: `N` và `K`, số viên ngọc trong khay và số viên ngọc trên vòng cổ.
- Dòng 2: `N` số nguyên `w[1] … w[N]`, khối lượng các viên ngọc, tính bằng microgam.

**Kết quả**

Một số nguyên: độ chênh nhỏ nhất có thể.

**Ràng buộc**

- `1 ≤ K ≤ N ≤ 500000`
- `1 ≤ w[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
6 3
30 12 45 14 60 33
```

Kết quả:

```text
15
```

Giải thích: các viên 30, 33 và 45 có độ chênh 45 - 30 = 15. Ba viên nhẹ nhất 12, 14 và 30 có độ chênh 18, tức là kém hơn.

**Ví dụ 2**

Dữ liệu vào:

```text
5 4
10 10 10 1 100
```

Kết quả:

```text
9
```

Giải thích: cách chọn tốt nhất là 1, 10, 10 và 10. Mọi cách chọn có viên nặng 100 đều có độ chênh ít nhất là 90.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 1`<br>`5` | `0` | Chỉ có một viên ngọc |
| S2 | `5 1`<br>`9 4 7 1 3` | `0` | K = 1 |
| S3 | `4 4`<br>`1000000000 1 500 700` | `999999999` | K = N và đáp án lớn nhất có thể |
| S4 | `5 2`<br>`8 1 20 13 4` | `3` | K = 2 giống hệt Bài 3.1 |
| S5 | `6 3`<br>`1 2 50 51 52 100` | `2` | Nhóm tốt nhất nằm ở giữa |
| S6 | `6 4`<br>`5 5 5 5 1 9` | `0` | Có đúng K viên nặng bằng nhau |
| S7 | `7 3`<br>`1 4 9 15 20 22 23` | `3` | Nhóm tốt nhất là nhóm nặng nhất |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `K = 1000`<br>`w[i] = 1 + (123456789 * i) % 1000000000` | `90909` | Khối lượng lộn xộn trải trên toàn bộ phạm vi |
| L2 | `N = 500000`, `K = 500000`<br>`w[i] = 2000 * i` | `999998000` | K = N |
| L3 | `N = 500000`, `K = 250000`<br>`w[i] = 5` | `0` | Mọi viên nặng bằng nhau, K lớn |

## Bài 3.3: Vòng cổ dài nhất

**Độ khó:** Trung bình

**Điểm mới của bài này:** độ chênh bị giới hạn, còn số viên ngọc là đáp án. Trong Bài 3.2 thì ngược lại.

Một khách hàng khác muốn chiếc vòng cổ dài nhất có thể, nhưng độ chênh (viên nặng nhất trừ viên nhẹ nhất) phải **không vượt quá D**.

Hãy in ra số viên ngọc nhiều nhất mà vòng cổ có thể có.

**Dữ liệu vào**

- Dòng 1: `N` và `D`, số viên ngọc và độ chênh lớn nhất được phép.
- Dòng 2: `N` số nguyên `w[1] … w[N]`, khối lượng các viên ngọc, tính bằng microgam.

**Kết quả**

Một số nguyên: số viên ngọc nhiều nhất có thể có trên vòng cổ.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `0 ≤ D ≤ 1000000000`
- `1 ≤ w[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
6 20
30 12 45 14 60 33
```

Kết quả:

```text
3
```

Giải thích: các viên 12, 14 và 30 có độ chênh 18, hợp lệ. Bốn viên bất kỳ luôn có độ chênh ít nhất là 21, ví dụ 33 - 12 = 21.

**Ví dụ 2**

Dữ liệu vào:

```text
5 0
4 9 4 9 4
```

Kết quả:

```text
3
```

Giải thích: với D = 0, mọi viên trên vòng cổ phải nặng bằng nhau. Có ba viên nặng 4.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 0`<br>`5` | `1` | Chỉ có một viên ngọc |
| S2 | `4 0`<br>`1 2 3 4` | `1` | D = 0 và mọi khối lượng đều khác nhau |
| S3 | `4 3`<br>`1 2 3 4` | `4` | Độ chênh đúng bằng D là hợp lệ |
| S4 | `4 2`<br>`1 2 3 4` | `3` | Thiếu một đơn vị để lấy được mọi viên |
| S5 | `3 1000000000`<br>`1 500000000 1000000000` | `3` | D lớn nhất |
| S6 | `6 10`<br>`100 1 55 45 2 50` | `3` | Nhóm tốt nhất nằm ở giữa |
| S7 | `5 5`<br>`10 20 30 40 50` | `1` | Không có hai viên nào ghép được với nhau |
| S8 | `5 0`<br>`7 7 7 7 7` | `5` | Mọi viên nặng bằng nhau |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `D = 1000000`<br>`w[i] = 1 + (123456789 * i) % 1000000000` | `6173` | Khối lượng lộn xộn trải trên toàn bộ phạm vi |
| L2 | `N = 500000`, `D = 1000000`<br>`w[i] = 2000 * i` | `501` | Độ chênh đúng bằng D là hợp lệ |
| L3 | `N = 500000`, `D = 0`<br>`w[i] = 5` | `500000` | Lấy được mọi viên |

## Bài 3.4: Có bao nhiêu đôi hoa tai?

**Độ khó:** Trung bình

**Điểm mới của bài này:** đếm mọi cặp hợp lệ thay vì tìm nhóm lớn nhất.

Người thợ kim hoàn muốn biết mình có bao nhiêu lựa chọn. Hai viên ngọc có thể ghép thành một đôi hoa tai nếu khối lượng của chúng chênh nhau **không quá D**.

Hãy in ra số cách chọn hai viên ngọc khác nhau có thể ghép thành đôi. Thứ tự của hai viên không quan trọng. Các viên nặng bằng nhau vẫn được coi là những viên khác nhau.

**Dữ liệu vào**

- Dòng 1: `N` và `D`, số viên ngọc và độ chênh lệch lớn nhất được phép.
- Dòng 2: `N` số nguyên `w[1] … w[N]`, khối lượng các viên ngọc, tính bằng microgam.

**Kết quả**

Một số nguyên: số cặp hợp lệ.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `0 ≤ D ≤ 1000000000`
- `1 ≤ w[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
6 20
30 12 45 14 60 33
```

Kết quả:

```text
8
```

Giải thích: các cặp hợp lệ là (12, 14), (12, 30), (14, 30), (14, 33), (30, 33), (30, 45), (33, 45) và (45, 60).

**Ví dụ 2**

Dữ liệu vào:

```text
4 0
5 5 5 8
```

Kết quả:

```text
3
```

Giải thích: ba viên nặng 5 tạo thành ba cặp khác nhau. Viên nặng 8 không ghép được với viên nào.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 10`<br>`5` | `0` | Một viên ngọc thì không có viên nào để ghép |
| S2 | `2 0`<br>`5 5` | `1` | Hai viên nặng bằng nhau |
| S3 | `2 3`<br>`1 5` | `0` | Chênh lệch D + 1 là quá lớn |
| S4 | `2 4`<br>`1 5` | `1` | Chênh lệch đúng bằng D là hợp lệ |
| S5 | `5 0`<br>`7 7 7 7 7` | `10` | Mọi viên nặng bằng nhau: 5 · 4 / 2 cặp |
| S6 | `4 1000000000`<br>`1 1000000000 3 4` | `6` | D lớn nhất: mọi cặp đều hợp lệ |
| S7 | `6 10`<br>`100 1 55 45 2 50` | `4` | Các nhóm ngọc tách rời nhau |
| S8 | `5 5`<br>`10 20 30 40 50` | `0` | Không có cặp hợp lệ |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `D = 1000000`<br>`w[i] = 1 + (123456789 * i) % 1000000000` | `1542959882` | Khối lượng lộn xộn trải trên toàn bộ phạm vi |
| L2 | `N = 500000`, `D = 2000`<br>`w[i] = 2000 * i` | `499999` | Chỉ các viên liền kề sau khi sắp xếp mới ghép được |
| L3 | `N = 500000`, `D = 0`<br>`w[i] = 5` | `124999750000` | Đáp án vượt quá phạm vi của `int` |

## Bài 3.5: Hộp quà

**Độ khó:** Trung bình

**Điểm mới của bài này:** phải dùng hết mọi viên ngọc, và bạn đếm số nhóm thay vì số cặp.

Cuối mùa, người thợ kim hoàn xếp **tất cả** các viên ngọc vào các hộp quà. Mỗi hộp chứa được bao nhiêu viên cũng được, nhưng độ chênh trong mỗi hộp (viên nặng nhất trừ viên nhẹ nhất) phải **không vượt quá D**.

Hãy in ra số hộp ít nhất cần dùng.

**Dữ liệu vào**

- Dòng 1: `N` và `D`, số viên ngọc và độ chênh lớn nhất được phép trong một hộp.
- Dòng 2: `N` số nguyên `w[1] … w[N]`, khối lượng các viên ngọc, tính bằng microgam.

**Kết quả**

Một số nguyên: số hộp ít nhất có thể.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `0 ≤ D ≤ 1000000000`
- `1 ≤ w[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
6 20
30 12 45 14 60 33
```

Kết quả:

```text
3
```

Giải thích: một cách xếp là dùng các hộp {12, 14, 30}, {33, 45} và {60}. Hai hộp là không đủ, vì trong ba viên 12, 33 và 60, không có hai viên nào nằm chung hộp được.

**Ví dụ 2**

Dữ liệu vào:

```text
4 2
7 1 5 3
```

Kết quả:

```text
2
```

Giải thích: các hộp là {1, 3} và {5, 7}. Các khối lượng liền kề chỉ chênh nhau 2, nhưng nếu xếp mọi viên vào một hộp thì độ chênh là 6.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 0`<br>`5` | `1` | Chỉ có một viên ngọc |
| S2 | `5 0`<br>`7 7 7 7 7` | `1` | Mọi viên nặng bằng nhau |
| S3 | `4 0`<br>`1 2 3 4` | `4` | D = 0: mỗi khối lượng một hộp |
| S4 | `4 3`<br>`4 3 2 1` | `1` | Độ chênh đúng bằng D là hợp lệ |
| S5 | `4 2`<br>`4 3 2 1` | `2` | Thiếu một đơn vị để chỉ dùng một hộp |
| S6 | `5 5`<br>`10 20 30 40 50` | `5` | Không có hai viên nào ghép được với nhau |
| S7 | `3 1000000000`<br>`1 500000000 1000000000` | `1` | D lớn nhất |
| S8 | `6 10`<br>`100 1 55 45 2 50` | `3` | Các nhóm ngọc tách rời nhau |
| S9 | `6 4`<br>`1 2 3 4 5 6` | `2` | Hộp cuối gần như trống |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `D = 1000000`<br>`w[i] = 1 + (123456789 * i) % 1000000000` | `81` | Khối lượng lộn xộn trải trên toàn bộ phạm vi |
| L2 | `N = 500000`, `D = 5000`<br>`w[i] = 2000 * i` | `166667` | Mỗi hộp ba viên, hộp cuối hai viên |
| L3 | `N = 500000`, `D = 0`<br>`w[i] = 2000 * i` | `500000` | Mỗi viên cần một hộp riêng |

---

# Nhóm 4: Ngôi sao mờ dần

Một đài thiên văn đo độ sáng của một ngôi sao xa mỗi đêm một lần. Các số đo được ghi theo thứ tự thời gian, và các nhà thiên văn muốn biết ngôi sao đang mờ đi như thế nào.

## Bài 4.1: Sắp xếp nhật ký sao

**Độ khó:** Trung bình

Trước khi bắt đầu phân tích, các nhà thiên văn muốn xem mọi số đo theo thứ tự độ sáng. Hãy in ra các số đo từ thấp đến cao.

Hãy tự viết thuật toán **sắp xếp trộn (merge sort)**, không gọi hàm sắp xếp có sẵn trong thư viện. Bốn bài tiếp theo sẽ phát triển từ đây.

**Dữ liệu vào**

- Dòng 1: `N`, số đêm.
- Dòng 2: `N` số nguyên `b[1] … b[N]`, độ sáng của từng đêm.

**Kết quả**

Một dòng gồm `N` số đo từ thấp đến cao.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `-1000000000 ≤ b[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
8 3 6 1 4
```

Kết quả:

```text
1 3 4 6 8
```

Giải thích: một cách chia dãy là `8 3` và `6 1 4`. Sắp xếp từng phần được `3 8` và `1 4 6`. Trộn hai phần lại được `1 3 4 6 8`.

**Ví dụ 2**

Dữ liệu vào:

```text
4
-2 5 -7 5
```

Kết quả:

```text
-7 -2 5 5
```

Giải thích: các số đo có thể âm và có thể lặp lại.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`0` | `0` | Chỉ có một đêm |
| S2 | `2`<br>`3 -3` | `-3 3` | Dãy nhỏ nhất cần thay đổi |
| S3 | `3`<br>`2 2 2` | `2 2 2` | Mọi số đo bằng nhau |
| S4 | `7`<br>`7 6 5 4 3 2 1` | `1 2 3 4 5 6 7` | Thứ tự ngược, N không phải lũy thừa của hai |
| S5 | `6`<br>`1 2 3 4 5 6` | `1 2 3 4 5 6` | Đã sắp xếp sẵn |
| S6 | `4`<br>`1000000000 -1000000000 0 -1` | `-1000000000 -1 0 1000000000` | Giới hạn của độ sáng |
| S7 | `5`<br>`0 -1 0 -1 0` | `-1 -1 0 0 0` | Các số đo lặp lại |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`<br>`b[i] = 500001 - i` | `out[i] = i` | Thứ tự ngược: O(N²) là quá chậm |
| L2 | `N = 500000`<br>`b[i] = 250000 - i` | `out[i] = i - 250001` | Có cả số đo âm và dương |
| L3 | `N = 500000`<br>`b[i] = (7919 * i) % 500009` | 500000 số<br>đầu: `1 2 3 4 5`<br>cuối: `500004 500005 500006 500007 500008` | Thứ tự lộn xộn |

## Bài 4.2: Cặp mờ dần

**Độ khó:** Trung bình

**Điểm mới của bài này:** đếm số cặp ngay trong lúc sắp xếp.

Hai đêm `i` và `j` tạo thành một **cặp mờ dần** nếu đêm `i` đến trước đêm `j` và ngôi sao sáng hơn vào đêm `i`. Nói cách khác, `i < j` và `b[i] > b[j]`.

Hãy in ra số cặp mờ dần.

**Dữ liệu vào**

- Dòng 1: `N`, số đêm.
- Dòng 2: `N` số nguyên `b[1] … b[N]`, độ sáng của từng đêm.

**Kết quả**

Một số nguyên: số cặp mờ dần.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `-1000000000 ≤ b[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5
8 3 6 1 4
```

Kết quả:

```text
7
```

Giải thích: viết theo giá trị độ sáng, các cặp mờ dần là (8, 3), (8, 6), (8, 1), (8, 4), (3, 1), (6, 1) và (6, 4).

**Ví dụ 2**

Dữ liệu vào:

```text
4
5 5 5 2
```

Kết quả:

```text
3
```

Giải thích: mỗi đêm trong ba đêm đầu tạo thành một cặp với đêm cuối. Các đêm có độ sáng bằng nhau không tạo thành cặp mờ dần.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1`<br>`7` | `0` | Chỉ có một đêm |
| S2 | `2`<br>`3 -3` | `1` | Một cặp |
| S3 | `3`<br>`2 2 2` | `0` | Các số đo bằng nhau không được tính |
| S4 | `7`<br>`7 6 5 4 3 2 1` | `21` | Mọi cặp đều được tính: 7 · 6 / 2 |
| S5 | `6`<br>`1 2 3 4 5 6` | `0` | Ngôi sao chỉ sáng dần lên |
| S6 | `5`<br>`0 -1 0 -1 0` | `3` | Các số đo lặp lại |
| S7 | `4`<br>`1000000000 -1000000000 0 -1` | `4` | Giới hạn của độ sáng |
| S8 | `6`<br>`4 5 6 1 2 3` | `9` | Mọi cặp đều được tìm thấy ở lần trộn cuối |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`<br>`b[i] = 500001 - i` | `124999750000` | Đáp án lớn nhất có thể, vượt quá phạm vi của `int` |
| L2 | `N = 500000`<br>`b[i] = (7919 * i) % 500009` | `62493998034` | Thứ tự lộn xộn |
| L3 | `N = 500000`<br>`b[i] = i <= 250000 ? 1000000000 : -1000000000` | `62500000000` | Chỉ có hai giá trị đo khác nhau |

## Bài 4.3: Mờ mạnh

**Độ khó:** Trung bình đến khá khó

**Điểm mới của bài này:** ngôi sao phải mờ đi nhiều hơn D.

Những thay đổi nhỏ có thể chỉ là sai số đo, nên các nhà thiên văn chỉ quan tâm đến những thay đổi lớn. Hai đêm `i` và `j` tạo thành một **cặp mờ mạnh** nếu `i < j` và `b[i] - b[j] > D`.

Hãy in ra số cặp mờ mạnh.

**Dữ liệu vào**

- Dòng 1: `N` và `D`, số đêm và ngưỡng.
- Dòng 2: `N` số nguyên `b[1] … b[N]`, độ sáng của từng đêm.

**Kết quả**

Một số nguyên: số cặp mờ mạnh.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `0 ≤ D ≤ 2000000000`
- `-1000000000 ≤ b[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5 3
8 3 6 1 4
```

Kết quả:

```text
4
```

Giải thích: các cặp mờ mạnh là (8, 3), (8, 1), (8, 4) và (6, 1), với độ chênh lần lượt là 5, 7, 4 và 5. Cặp (8, 6) chỉ chênh nhau 2.

**Ví dụ 2**

Dữ liệu vào:

```text
4 4
9 5 4 0
```

Kết quả:

```text
3
```

Giải thích: các cặp mờ mạnh là (9, 4), (9, 0) và (5, 0). Các cặp (9, 5) và (4, 0) chênh nhau đúng 4, tức là không lớn hơn D.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 0`<br>`7` | `0` | Chỉ có một đêm |
| S2 | `2 5`<br>`10 5` | `0` | Chênh lệch đúng bằng D không được tính |
| S3 | `2 4`<br>`10 5` | `1` | Chênh lệch D + 1 được tính |
| S4 | `5 0`<br>`8 3 6 1 4` | `7` | D = 0 giống hệt Bài 4.2 |
| S5 | `4 0`<br>`2 2 2 2` | `0` | Các số đo bằng nhau không được tính |
| S6 | `2 1999999999`<br>`1000000000 -1000000000` | `1` | Chênh lệch lớn nhất có thể |
| S7 | `2 2000000000`<br>`1000000000 -1000000000` | `0` | D lớn nhất |
| S8 | `3 2000000000`<br>`-1000000000 1000000000 0` | `0` | Cộng D vào một số đo làm tràn số `int` |
| S9 | `6 2`<br>`4 5 6 1 2 3` | `6` | Mọi cặp đều được tìm thấy ở lần trộn cuối |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `D = 1000`<br>`b[i] = 500001 - i` | `124500250500` | Ngôi sao mờ đi mỗi đêm |
| L2 | `N = 500000`, `D = 1000`<br>`b[i] = (7919 * i) % 500009` | `62244355612` | Thứ tự lộn xộn |
| L3 | `N = 500000`, `D = 1999999999`<br>`b[i] = i <= 250000 ? 1000000000 : -1000000000` | `62500000000` | Chênh lệch lớn nhất, vừa lớn hơn D |
| L4 | `N = 500000`, `D = 2000000000`<br>`b[i] = i <= 250000 ? 1000000000 : -1000000000` | `0` | Chênh lệch lớn nhất, đúng bằng D |

## Bài 4.4: Báo cáo từng đêm

**Độ khó:** Khá khó

**Điểm mới của bài này:** mỗi đêm có một đáp án riêng thay vì một tổng chung.

Với mỗi đêm `i`, hãy in ra số đêm **sau đó** mờ hơn đêm `i` một lượng lớn hơn D. Đó là số đêm `j` thỏa mãn `i < j` và `b[i] - b[j] > D`.

**Dữ liệu vào**

- Dòng 1: `N` và `D`, số đêm và ngưỡng.
- Dòng 2: `N` số nguyên `b[1] … b[N]`, độ sáng của từng đêm.

**Kết quả**

Một dòng gồm `N` số nguyên: đáp án của các đêm 1, 2, …, N, theo đúng thứ tự này.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `0 ≤ D ≤ 2000000000`
- `-1000000000 ≤ b[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5 3
8 3 6 1 4
```

Kết quả:

```text
3 0 1 0 0
```

Giải thích: sau đêm 1 (độ sáng 8), các số đo 3, 1 và 4 thấp hơn nó quá 3 đơn vị. Sau đêm 3 (độ sáng 6), chỉ có số đo 1 thỏa mãn. Tổng các đáp án là 4, đúng bằng đáp án của Ví dụ 1 trong Bài 4.3.

**Ví dụ 2**

Dữ liệu vào:

```text
4 0
5 2 5 2
```

Kết quả:

```text
2 0 1 0
```

Giải thích: đêm 1 và đêm 3 có độ sáng bằng nhau nhưng đáp án khác nhau, vì sau đêm 1 có hai đêm mờ hơn, còn sau đêm 3 chỉ có một.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 0`<br>`7` | `0` | Chỉ có một đêm |
| S2 | `4 0`<br>`1 2 3 4` | `0 0 0 0` | Ngôi sao chỉ sáng dần lên |
| S3 | `4 0`<br>`4 3 2 1` | `3 2 1 0` | Ngôi sao mờ đi mỗi đêm |
| S4 | `4 1`<br>`4 3 2 1` | `2 1 0 0` | Chênh lệch đúng bằng D không được tính |
| S5 | `4 0`<br>`2 2 2 2` | `0 0 0 0` | Các số đo bằng nhau không được tính |
| S6 | `3 1999999999`<br>`1000000000 0 -1000000000` | `1 0 0` | Chênh lệch lớn nhất có thể |
| S7 | `3 2000000000`<br>`-1000000000 1000000000 0` | `0 0 0` | Cộng D vào một số đo làm tràn số `int` |
| S8 | `6 2`<br>`4 5 6 1 2 3` | `1 2 3 0 0 0` | Các đáp án khác nhau trong nửa đầu |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `D = 0`<br>`b[i] = 500001 - i` | `out[i] = 500000 - i` | Ngôi sao mờ đi mỗi đêm |
| L2 | `N = 500000`, `D = 1000`<br>`b[i] = (7919 * i) % 500009` | 500000 số<br>đầu: `6918 14836 22754 30672 38590`<br>cuối: `0 0 0 0 0` | Thứ tự lộn xộn |
| L3 | `N = 500000`, `D = 1999999999`<br>`b[i] = i <= 250000 ? 1000000000 : -1000000000` | `out[i] = i <= 250000 ? 250000 : 0` | Chênh lệch lớn nhất, nhiều số đo bằng nhau |

## Bài 4.5: Mờ kép

**Độ khó:** Khá khó, khó nhất trong cả bộ bài

**Điểm mới của bài này:** hai lần mờ mạnh liên tiếp.

Một **bộ ba mờ kép** gồm ba đêm `i < j < k` sao cho `b[i] - b[j] > D` và `b[j] - b[k] > D`. Ngôi sao mờ đi nhiều hơn D từ đêm `i` đến đêm `j`, rồi lại mờ đi nhiều hơn D từ đêm `j` đến đêm `k`. Ba đêm này không nhất thiết phải liền kề nhau.

Hãy in ra số bộ ba mờ kép.

**Dữ liệu vào**

- Dòng 1: `N` và `D`, số đêm và ngưỡng.
- Dòng 2: `N` số nguyên `b[1] … b[N]`, độ sáng của từng đêm.

**Kết quả**

Một số nguyên: số bộ ba mờ kép.

**Ràng buộc**

- `1 ≤ N ≤ 500000`
- `0 ≤ D ≤ 2000000000`
- `-1000000000 ≤ b[i] ≤ 1000000000`

**Ví dụ 1**

Dữ liệu vào:

```text
5 1
8 3 6 1 4
```

Kết quả:

```text
3
```

Giải thích: viết theo giá trị độ sáng, các bộ ba mờ kép là (8, 3, 1), (8, 6, 1) và (8, 6, 4).

**Ví dụ 2**

Dữ liệu vào:

```text
4 2
9 6 5 1
```

Kết quả:

```text
2
```

Giải thích: các bộ ba mờ kép là (9, 6, 1) và (9, 5, 1). Các bộ ba (9, 6, 5) và (6, 5, 1) không được tính, vì bước từ 6 xuống 5 quá nhỏ.

**Test nhỏ và trường hợp biên**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| S1 | `1 0`<br>`7` | `0` | Chỉ có một đêm |
| S2 | `2 0`<br>`9 1` | `0` | Hai đêm không thể tạo thành bộ ba |
| S3 | `3 0`<br>`3 2 1` | `1` | Bộ ba mờ kép nhỏ nhất |
| S4 | `3 1`<br>`3 2 1` | `0` | Các chênh lệch đúng bằng D không được tính |
| S5 | `5 0`<br>`5 4 3 2 1` | `10` | Mọi bộ ba đều được tính |
| S6 | `5 0`<br>`1 2 3 4 5` | `0` | Ngôi sao chỉ sáng dần lên |
| S7 | `4 0`<br>`3 3 2 1` | `2` | Các số đo bằng nhau ở những đêm khác nhau |
| S8 | `3 5`<br>`10 7 1` | `0` | Tổng mức mờ lớn vẫn chưa đủ |
| S9 | `3 999999999`<br>`1000000000 0 -1000000000` | `1` | Giới hạn của độ sáng |
| S10 | `3 1000000000`<br>`1000000000 0 -1000000000` | `0` | Chênh lệch đúng bằng D ở các giá trị giới hạn |
| S11 | `6 0`<br>`5 1 4 2 3 1` | `7` | Nhiều đêm có thể đứng giữa |

**Test lớn**

| Test | Dữ liệu vào | Kết quả mong đợi | Nội dung kiểm tra |
|---|---|---|---|
| L1 | `N = 500000`, `D = 0`<br>`b[i] = 500001 - i` | `20833208333500000` | Đáp án lớn nhất có thể |
| L2 | `N = 500000`, `D = 1000`<br>`b[i] = (7919 * i) % 500009` | `3429627366102220` | Thứ tự lộn xộn |
| L3 | `N = 499998`, `D = 999999999`<br>`b[i] = 1000000000 - 1000000000 * ((i - 1) / 166666)` | `4629574074296296` | Ba mức độ sáng, vừa lớn hơn D |

---

# Phụ lục: Chương trình sinh test lớn

Lưu chương trình này với tên `LargeTests.java` và biên dịch bằng lệnh `javac LargeTests.java`. Chương trình in ra dữ liệu vào của bất kỳ test lớn nào. Hãy truyền cho nó số bài và tên test:

```text
java LargeTests 3.4 L1 > input.txt
java Main < input.txt
```

```java
import java.util.function.LongUnaryOperator;

public class LargeTests {

    static final StringBuilder out = new StringBuilder();

    // First line n (plus K or D if given), second line value(1) ... value(n).
    static void numbers(int n, String extra, LongUnaryOperator value) {
        out.append(n).append(extra).append('\n');
        for (int i = 1; i <= n; i++) {
            if (i > 1) out.append(' ');
            out.append(value.applyAsLong(i));
        }
        out.append('\n');
    }

    // One player per line: name, score and, unless time is null, time.
    static void players(String extra, LongUnaryOperator name, LongUnaryOperator score,
                        LongUnaryOperator time) {
        int n = 100000;
        out.append(n).append(extra).append('\n');
        for (int i = 1; i <= n; i++) {
            out.append(code(name.applyAsLong(i))).append(' ').append(score.applyAsLong(i));
            if (time != null) out.append(' ').append(time.applyAsLong(i));
            out.append('\n');
        }
    }

    static String code(long x) {
        char[] c = new char[4];
        for (int p = 3; p >= 0; p--) {
            c[p] = (char) ('a' + x % 26);
            x /= 26;
        }
        return new String(c);
    }

    public static void main(String[] args) {
        LongUnaryOperator shelfDown = i -> 2001 - i;
        LongUnaryOperator shelfMixed = i -> (7919 * i) % 1999;
        LongUnaryOperator pearlMixed = i -> 1 + (123456789 * i) % 1000000000;
        LongUnaryOperator pearlSteps = i -> 2000 * i;
        LongUnaryOperator starDown = i -> 500001 - i;
        LongUnaryOperator starMixed = i -> (7919 * i) % 500009;
        LongUnaryOperator starDrop = i -> i <= 250000 ? 1000000000 : -1000000000;
        LongUnaryOperator nameDown = i -> 100001 - i;
        LongUnaryOperator nameUp = i -> i;
        LongUnaryOperator nameMixed = i -> (7919 * i) % 100003;

        String test = args[0] + " " + args[1];
        switch (test) {
            case "1.1 L1": case "1.2 L1": case "1.3 L1": numbers(2000, "", shelfDown); break;
            case "1.1 L2": case "1.2 L2": case "1.3 L2": numbers(1998, "", shelfMixed); break;
            case "1.1 L3": case "1.2 L3": numbers(2000, "", i -> i % 2 + 1); break;
            case "1.2 L4": numbers(2000, "", i -> 7); break;
            case "1.3 L3": numbers(2000, "", i -> i); break;
            case "1.3 L4": numbers(2000, "", i -> i == 2000 ? 1 : i + 1); break;
            case "1.4 L1": case "1.5 L1": numbers(2000, " 500", shelfDown); break;
            case "1.4 L2": numbers(1998, " 500", shelfMixed); break;
            case "1.5 L2": numbers(1998, " 5", shelfMixed); break;
            case "1.4 L3": case "1.5 L3": numbers(2000, " 1000000000", shelfDown); break;

            case "2.1 L1": players("", nameDown, i -> 500, null); break;
            case "2.1 L2": players("", nameUp, i -> i, null); break;
            case "2.1 L3": players("", nameMixed, i -> i % 10, null); break;
            case "2.2 L1": case "2.3 L1": case "2.4 L1": players("", nameDown, i -> 500, i -> 60); break;
            case "2.2 L2": case "2.3 L2": case "2.4 L2": players("", nameUp, i -> 0, i -> 100001 - i); break;
            case "2.2 L3": case "2.3 L3": case "2.4 L3": players("", nameMixed, i -> i % 10, i -> i % 7); break;
            case "2.5 L1": players(" 1", nameDown, i -> 500, i -> 60); break;
            case "2.5 L2": players(" 3", nameUp, i -> 0, i -> 100001 - i); break;
            case "2.5 L3": players(" 5000", nameMixed, i -> i % 10, i -> i % 7); break;

            case "3.1 L1": numbers(500000, "", pearlMixed); break;
            case "3.1 L2": numbers(500000, "", pearlSteps); break;
            case "3.1 L3": numbers(500000, "", i -> 5); break;
            case "3.2 L1": numbers(500000, " 1000", pearlMixed); break;
            case "3.2 L2": numbers(500000, " 500000", pearlSteps); break;
            case "3.2 L3": numbers(500000, " 250000", i -> 5); break;
            case "3.3 L1": case "3.4 L1": case "3.5 L1": numbers(500000, " 1000000", pearlMixed); break;
            case "3.3 L2": numbers(500000, " 1000000", pearlSteps); break;
            case "3.3 L3": case "3.4 L3": numbers(500000, " 0", i -> 5); break;
            case "3.4 L2": numbers(500000, " 2000", pearlSteps); break;
            case "3.5 L2": numbers(500000, " 5000", pearlSteps); break;
            case "3.5 L3": numbers(500000, " 0", pearlSteps); break;

            case "4.1 L1": case "4.2 L1": numbers(500000, "", starDown); break;
            case "4.1 L2": numbers(500000, "", i -> 250000 - i); break;
            case "4.1 L3": case "4.2 L2": numbers(500000, "", starMixed); break;
            case "4.2 L3": numbers(500000, "", starDrop); break;
            case "4.3 L1": numbers(500000, " 1000", starDown); break;
            case "4.3 L2": case "4.4 L2": case "4.5 L2": numbers(500000, " 1000", starMixed); break;
            case "4.3 L3": case "4.4 L3": numbers(500000, " 1999999999", starDrop); break;
            case "4.3 L4": numbers(500000, " 2000000000", starDrop); break;
            case "4.4 L1": case "4.5 L1": numbers(500000, " 0", starDown); break;
            case "4.5 L3":
                numbers(499998, " 999999999", i -> 1000000000 - 1000000000 * ((i - 1) / 166666));
                break;
            default:
                System.err.println("Unknown test: " + test);
                return;
        }
        System.out.print(out);
    }
}
```
