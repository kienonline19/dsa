# 30 bài tập lập trình: Counting — đếm (Python + Java)

Bộ 30 bài theo chủ đề **Counting** (giống tag Counting trên LeetCode), sắp xếp từ **Dễ** đến **Khó vừa**: đếm tần suất bằng mảng/bảng băm, đếm cặp, tách biến, tổng tiền tố kết hợp bảng băm, cửa sổ trượt và bitmask. Mỗi bài có đề, input/output, ràng buộc, test mẫu được giải thích từng bước và **bảng test** bao phủ các trường hợp biên, ngoại lệ và các bẫy cài đặt hay gặp. Mỗi bài có mã Java và Python đầy đủ ngay dưới bảng test và phần sinh input. Mở mục **Java** hoặc **Python** của từng bài để xem hàm trả về cùng toàn bộ test.

## Tự chấm với assert và MD5

| Số bài | Test trực tiếp | Test dùng input tạo sẵn | Tổng mỗi ngôn ngữ |
|---:|---:|---:|---:|
| 30 | 365 | 84 | 449 |

Giải nén **Counting_30.zip**. Tại thư mục **Counting**, chạy `python run.py` để kiểm tra cả hai ngôn ngữ hoặc `python run.py 13` để thử Bài 13. Trong Eclipse, mở project **Counting30** và chạy `RunAll.java`. Phần [hướng dẫn chạy](#huong-dan) có thêm lệnh cho Java, Python và Colab.

Mỗi hàm `solve` nhận một chuỗi input và trả về đáp án chưa thêm LF cuối. Hàm `output` thêm đúng một `\n` rồi chuyển sang UTF-8. Mỗi dòng `check` dùng `assert` để đối chiếu kết quả. Có 440 test kiểm tra cả văn bản và MD5 tính sẵn từ đáp án, 9 test kiểm tra theo MD5 do đề cung cấp. Sai ở đâu, chương trình báo số bài và số test đó.

Nếu chỉ sao chép một khối mã dưới đây, dùng `--small` để chạy các test có dữ liệu trực tiếp. Để chạy tất cả, giữ thư mục `tests` trong gói ZIP.

## Quy ước chung

1. Đọc dữ liệu từ đầu vào chuẩn (stdin), ghi kết quả ra đầu ra chuẩn (stdout). Các số/từ trong input cách nhau bởi dấu cách hoặc xuống dòng.
2. Vị trí trong output **tính từ 1** (LeetCode tính từ 0).
3. Chữ trong output viết IN HOA, không dấu (`CO`, `KHONG`, `KHONG CO`).
4. Nhiều bài có kết quả vượt 2³¹ — dùng `long` trong Java.
5. Trong bảng test, mỗi dòng của input/output hiển thị thành một dòng riêng trong ô (dòng trống trong input cũng được giữ). Input quá lớn hoặc quá dài được cho bằng đoạn code Python sinh input (đặt ngay dưới bảng); output quá dài được rút gọn kèm mã MD5 để đối chiếu.
6. Mỗi bảng test gồm: test mẫu → trường hợp biên (1 phần tử, toàn giống nhau, toàn khác nhau, giá trị ±10⁹, không có đáp án…) → test **Bẫy** nhắm vào một lỗi cài đặt hay gặp (so sánh số như chuỗi, tràn `int`, số dư âm, quên xóa bảng đếm, khóa băm bị trùng…) → test input xuống dòng/dấu cách tùy ý → test lớn kiểm tra tốc độ và tràn số.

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

[Hàm trả về và 16 test](#code-01) · [Mục lục](#mục-lục)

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

### Bảng test Bài 1 (16 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>7<br>3 1 3 2 1 3 2</pre> | <pre>3 3</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>6<br>5 2 5 2 9 9</pre> | <pre>2 2</pre> | Hòa số phiếu: chọn mã nhỏ nhất |
| 3 | <pre>1<br>42</pre> | <pre>42 1</pre> | Chỉ 1 phiếu |
| 4 | <pre>5<br>7 7 7 7 7</pre> | <pre>7 5</pre> | Mọi phiếu cho cùng một người |
| 5 | <pre>4<br>40 10 30 20</pre> | <pre>10 1</pre> | Mọi người 1 phiếu: chọn mã nhỏ nhất |
| 6 | <pre>3<br>1000000000 999999999 1000000000</pre> | <pre>1000000000 2</pre> | Mã ứng viên rất lớn (10^9) |
| 7 | <pre>7<br>1 2 1 2 3 3 3</pre> | <pre>3 3</pre> | Người thắng xuất hiện cuối danh sách |
| 8 | <pre>4<br>10 9 10 9</pre> | <pre>9 2</pre> | **Bẫy** so sánh mã như chuỗi: hòa giữa 9 và 10 → chọn 9 (chuỗi "10" &lt; "9") |
| 9 | <pre>4<br>1000000000 1 1000000000 1</pre> | <pre>1 2</pre> | Hòa giữa mã nhỏ nhất 1 và mã lớn nhất 10^9 |
| 10 | <pre>6<br>5 5 5 3 3 3</pre> | <pre>3 3</pre> | **Bẫy** cập nhật người dẫn đầu khi đang duyệt: mã 5 đạt 3 phiếu trước, mã 3 đạt sau nhưng nhỏ hơn |
| 11 | <pre>7<br>4 4 4 2 2 2 2</pre> | <pre>2 4</pre> | Người dẫn đầu ở nửa đầu bị vượt ở nửa sau |
| 12 | <pre>5<br>2<br>2<br>1<br>1<br>2</pre> | <pre>2 3</pre> | Input xuống dòng tùy ý: mỗi mã một dòng |
| 13 | <pre>3   5  5 6</pre> | <pre>5 2</pre> | Toàn bộ input trên một dòng, có dấu cách thừa |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>259 244</pre> | Test lớn: 200000 phiếu |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>1626 1</pre> | Test lớn: 200000 phiếu, mỗi mã đúng 1 phiếu (mã ngẫu nhiên tới 10^9) |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>7 100000</pre> | Test lớn: hai ứng viên hòa 100000 – 100000, mã lớn hơn được bầu trước |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(1)
n = 200000
print(n)
print(" ".join(str(random.randint(1, 1000)) for _ in range(n)))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(11)
n = 200000
a = random.sample(range(1, 10**9 + 1), n)
print(n)
print(*a)
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*([1000000000] * 100000 + [7] * 100000))
```

<a id="code-01"></a>

### Tự kiểm tra Bài 1

**16 test** gồm 13 test trực tiếp và 3 test đọc từ `tests/01/`. Chạy cả hai ngôn ngữ bằng `python run.py 1`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai01.solve("7\n3 1 3 2 1 3 2\n").equals("3 3");
```

```python
assert solve("7\n3 1 3 2 1 3 2\n") == "3 3"
```

<details>
<summary><b>Java</b> · src/Bai01.java · hàm solve và 16 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 1. Bầu lớp trưởng
public class Bai01 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<Integer, Integer> freq = new HashMap<>();
        int winner = 0, best = 0;
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            int f = freq.getOrDefault(x, 0) + 1;
            freq.put(x, f);
            if (f > best || (f == best && x < winner)) {
                winner = x;
                best = f;
            }
        }
        return winner + " " + best;
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "01", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 01 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "7\n3 1 3 2 1 3 2\n", "3 3", "7805a58bc9b1c7cec1c724a8869ccf57");
        passed += check(2, "6\n5 2 5 2 9 9\n", "2 2", "ee36598f880a0f2e2c37808c23b9a67b");
        passed += check(3, "1\n42\n", "42 1", "ac9e0dd82478448a8c28459244b371fc");
        passed += check(4, "5\n7 7 7 7 7\n", "7 5", "32ab56a94e966a18a9073b10a030ba8e");
        passed += check(5, "4\n40 10 30 20\n", "10 1", "1c1041f7228b105eaaa93d8b3a9bf8d1");
        passed += check(6, "3\n1000000000 999999999 1000000000\n", "1000000000 2", "48a47bb9e616aadfc104e6c7f29ecc62");
        passed += check(7, "7\n1 2 1 2 3 3 3\n", "3 3", "7805a58bc9b1c7cec1c724a8869ccf57");
        passed += check(8, "4\n10 9 10 9\n", "9 2", "5dd74cb75c372339aefda2d8db2b0ae2");
        passed += check(9, "4\n1000000000 1 1000000000 1\n", "1 2", "f303b7d2f2b87f9e16df05e2bca7c409");
        passed += check(10, "6\n5 5 5 3 3 3\n", "3 3", "7805a58bc9b1c7cec1c724a8869ccf57");
        passed += check(11, "7\n4 4 4 2 2 2 2\n", "2 4", "48f5df9177ba700f3f0d8e00876c8f41");
        passed += check(12, "5\n2\n2\n1\n1\n2\n", "2 3", "847cf70929d6844315b21cf24cf1c45b");
        passed += check(13, "3   5  5 6\n", "5 2", "4c236c1ce90b9849c77161344f174756");
        if (!small) {
            passed += check(14, large(14), "259 244", "ac3e6940fd7f8de021fc8105a42830f1");
            passed += check(15, large(15), "1626 1", "ebd5b3e889ee59e4f0184bfbb042f1a1");
            passed += check(16, large(16), "7 100000", "60b5662ba058d36516223b4e0b772d25");
        }
        int total = small ? 13 : 16;
        if (passed != total) throw new AssertionError("Missing test in Bai01");
        System.out.println("Bai 01 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai01 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai01.py · hàm solve và 16 test</summary>

```python
"""Bài 1. Bầu lớp trưởng"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    votes = Counter(map(int, data.split()[1:]))
    best = max(votes.values())
    winner = min(x for x in votes if votes[x] == best)
    return f"{winner} {best}"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "01" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 01 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "7\n3 1 3 2 1 3 2\n", "3 3", "7805a58bc9b1c7cec1c724a8869ccf57")
    passed += check(2, "6\n5 2 5 2 9 9\n", "2 2", "ee36598f880a0f2e2c37808c23b9a67b")
    passed += check(3, "1\n42\n", "42 1", "ac9e0dd82478448a8c28459244b371fc")
    passed += check(4, "5\n7 7 7 7 7\n", "7 5", "32ab56a94e966a18a9073b10a030ba8e")
    passed += check(5, "4\n40 10 30 20\n", "10 1", "1c1041f7228b105eaaa93d8b3a9bf8d1")
    passed += check(6, "3\n1000000000 999999999 1000000000\n", "1000000000 2", "48a47bb9e616aadfc104e6c7f29ecc62")
    passed += check(7, "7\n1 2 1 2 3 3 3\n", "3 3", "7805a58bc9b1c7cec1c724a8869ccf57")
    passed += check(8, "4\n10 9 10 9\n", "9 2", "5dd74cb75c372339aefda2d8db2b0ae2")
    passed += check(9, "4\n1000000000 1 1000000000 1\n", "1 2", "f303b7d2f2b87f9e16df05e2bca7c409")
    passed += check(10, "6\n5 5 5 3 3 3\n", "3 3", "7805a58bc9b1c7cec1c724a8869ccf57")
    passed += check(11, "7\n4 4 4 2 2 2 2\n", "2 4", "48f5df9177ba700f3f0d8e00876c8f41")
    passed += check(12, "5\n2\n2\n1\n1\n2\n", "2 3", "847cf70929d6844315b21cf24cf1c45b")
    passed += check(13, "3   5  5 6\n", "5 2", "4c236c1ce90b9849c77161344f174756")
    if not small:
        passed += check(14, large(14), "259 244", "ac3e6940fd7f8de021fc8105a42830f1")
        passed += check(15, large(15), "1626 1", "ebd5b3e889ee59e4f0184bfbb042f1a1")
        passed += check(16, large(16), "7 100000", "60b5662ba058d36516223b4e0b772d25")
    total = 13 if small else 16
    if passed != total:
        raise AssertionError("Missing test in Bai01")
    print(f"Bai 01 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai01.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 2. Ký tự không lặp đầu tiên

[Hàm trả về và 17 test](#code-02) · [Mục lục](#mục-lục)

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

### Bảng test Bài 2 (17 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>nganhangso</pre> | <pre>5</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>abacabad</pre> | <pre>4</pre> | Ký tự đầu tiên đã là duy nhất |
| 3 | <pre>aabbcc</pre> | <pre>-1</pre> | Mọi ký tự đều lặp lại |
| 4 | <pre>z</pre> | <pre>1</pre> | Chỉ 1 ký tự |
| 5 | <pre>aabbccd</pre> | <pre>7</pre> | Ký tự duy nhất nằm cuối chuỗi |
| 6 | <pre>kkkkk</pre> | <pre>-1</pre> | Toàn một loại ký tự |
| 7 | <pre>xyzzyxwv</pre> | <pre>7</pre> | Có nhiều ký tự duy nhất, lấy cái xuất hiện sớm nhất |
| 8 | <pre>aaacbb</pre> | <pre>4</pre> | **Bẫy** dùng chẵn/lẻ (XOR): ký tự xuất hiện 3 lần không phải duy nhất |
| 9 | <pre>zyxwvutsrqponmlkjihgfedcba</pre> | <pre>1</pre> | Đủ 26 chữ cái, mỗi chữ một lần → vị trí 1 |
| 10 | <pre>abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz</pre> | <pre>-1</pre> | Đủ 26 chữ cái, mỗi chữ hai lần → −1 |
| 11 | <pre>abcdea</pre> | <pre>2</pre> | Ký tự lặp lại ở hai đầu chuỗi |
| 12 | <pre>zz</pre> | <pre>-1</pre> | Hai ký tự giống nhau |
| 13 | <pre>aazbb</pre> | <pre>3</pre> | Ký tự duy nhất là 'z' (ô cuối của mảng đếm 26) |
| 14 | <pre>zzzza</pre> | <pre>5</pre> | Ký tự duy nhất là 'a' nằm cuối |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>99976</pre> | Test lớn: 100000 ký tự, ký tự duy nhất ở gần cuối |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>-1</pre> | Test lớn: 100000 ký tự, mọi ký tự đều lặp lại |
| 17 | *Sinh bằng code — xem dưới bảng* | <pre>1</pre> | Test lớn: ký tự duy nhất ở vị trí 1, theo sau 99999 ký tự lặp |

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
s = "abcdefghijklmnopqrstuvwxy" * 3999 + "z" + "abcdefghijklmnopqrstuvwx"
print(s)
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(21)
s = [chr(97 + random.randrange(26)) for _ in range(50000)]
s = s + s[::-1]
print(''.join(s))
```

**Code sinh input test 17** (chạy `python3 gen.py > input.txt`):

```python
print('q' + 'ab' * 49999 + 'a')
```

<a id="code-02"></a>

### Tự kiểm tra Bài 2

**17 test** gồm 14 test trực tiếp và 3 test đọc từ `tests/02/`. Chạy cả hai ngôn ngữ bằng `python run.py 2`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai02.solve("nganhangso\n").equals("5");
```

```python
assert solve("nganhangso\n") == "5"
```

<details>
<summary><b>Java</b> · src/Bai02.java · hàm solve và 17 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 2. Ký tự không lặp đầu tiên
public class Bai02 {
    public static String solve(String input) {
        String s = input.trim();
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) {
            freq[s.charAt(i) - 'a']++;
        }
        for (int i = 0; i < s.length(); i++) {
            if (freq[s.charAt(i) - 'a'] == 1) return String.valueOf(i + 1);
        }
        return "-1";
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "02", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 02 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "nganhangso\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(2, "abacabad\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(3, "aabbcc\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(4, "z\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(5, "aabbccd\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(6, "kkkkk\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(7, "xyzzyxwv\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(8, "aaacbb\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(9, "zyxwvutsrqponmlkjihgfedcba\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(10, "abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(11, "abcdea\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(12, "zz\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(13, "aazbb\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(14, "zzzza\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        if (!small) {
            passed += check(15, large(15), "99976", "c49e3c41c0413dd6c4f4ae7004e64c92");
            passed += check(16, large(16), "-1", "eb844645e8e61de0a4cf4b991e65e63e");
            passed += check(17, large(17), "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        }
        int total = small ? 14 : 17;
        if (passed != total) throw new AssertionError("Missing test in Bai02");
        System.out.println("Bai 02 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai02 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai02.py · hàm solve và 17 test</summary>

```python
"""Bài 2. Ký tự không lặp đầu tiên"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    s = data.strip()
    freq = Counter(s)
    for i, ch in enumerate(s, 1):
        if freq[ch] == 1:
            return str(i)
    return "-1"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "02" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 02 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "nganhangso\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(2, "abacabad\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(3, "aabbcc\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(4, "z\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(5, "aabbccd\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(6, "kkkkk\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(7, "xyzzyxwv\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(8, "aaacbb\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(9, "zyxwvutsrqponmlkjihgfedcba\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(10, "abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(11, "abcdea\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(12, "zz\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(13, "aazbb\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(14, "zzzza\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    if not small:
        passed += check(15, large(15), "99976", "c49e3c41c0413dd6c4f4ae7004e64c92")
        passed += check(16, large(16), "-1", "eb844645e8e61de0a4cf4b991e65e63e")
        passed += check(17, large(17), "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    total = 14 if small else 17
    if passed != total:
        raise AssertionError("Missing test in Bai02")
    print(f"Bai 02 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai02.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 3. Kiểm tra đảo chữ

[Hàm trả về và 15 test](#code-03) · [Mục lục](#mục-lục)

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

### Bảng test Bài 3 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>3<br>listen silent<br>rat car<br>hoclaptrinh trinhhoclap</pre> | <pre>CO<br>KHONG<br>CO</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>1<br>abc abcd</pre> | <pre>KHONG</pre> | Khác độ dài |
| 3 | <pre>1<br>aab abb</pre> | <pre>KHONG</pre> | Cùng tập chữ cái nhưng số lần khác nhau |
| 4 | <pre>1<br>xyz xyz</pre> | <pre>CO</pre> | Hai chuỗi giống hệt |
| 5 | <pre>2<br>a a<br>a b</pre> | <pre>CO<br>KHONG</pre> | Một ký tự giống / khác |
| 6 | <pre>1<br>ab abab</pre> | <pre>KHONG</pre> | Một chuỗi là tiền tố của chuỗi kia |
| 7 | <pre>1<br>ad bc</pre> | <pre>KHONG</pre> | **Bẫy** so tổng mã ASCII: "ad" và "bc" cùng tổng nhưng không đảo chữ |
| 8 | <pre>1<br>aa bb</pre> | <pre>KHONG</pre> | **Bẫy** so XOR các ký tự: "aa" và "bb" cùng XOR bằng 0 |
| 9 | <pre>2<br>ab ac<br>c b</pre> | <pre>KHONG<br>KHONG</pre> | **Bẫy** quên xóa bảng đếm giữa các cặp (cặp 2 bị "bù" bởi phần dư của cặp 1) |
| 10 | <pre>1<br>abcdef fedcba</pre> | <pre>CO</pre> | Hai chuỗi đảo ngược của nhau |
| 11 | <pre>1<br>aaaaaaaaab baaaaaaaaa</pre> | <pre>CO</pre> | Chỉ khác vị trí một chữ trong chuỗi lặp |
| 12 | <pre>1<br>zyxwvutsrqponmlkjihgfedcba abcdefghijklmnopqrstuvwxyz</pre> | <pre>CO</pre> | Dùng đủ cả 26 chữ cái |
| 13 | <pre>2<br>abc<br>cab<br>xy<br>yy</pre> | <pre>CO<br>KHONG</pre> | Input xuống dòng tùy ý: a và b nằm trên hai dòng |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>CO<br>KHONG</pre> | Test lớn: 2 cặp, mỗi chuỗi 100000 ký tự |
| 15 | *Sinh bằng code — xem dưới bảng* | <code>CO …</code><br>*(dài 3 996 ký tự — xem MD5 dưới bảng)* | Test lớn: 1000 cặp ngắn ngẫu nhiên (kiểm tra xóa bảng đếm) |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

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

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(31)
T = 1000
print(T)
for _ in range(T):
    a = ''.join(random.choice('abc') for _ in range(random.randint(1, 6)))
    b = list(a)
    random.shuffle(b)
    if random.random() < 0.5:
        b[random.randrange(len(b))] = random.choice('abc')
    print(a, ''.join(b))
```

**Output test 15**: 1000 dòng, 3 996 ký tự; `md5sum output.txt` phải cho `0fdc030b23e7e2f5ad071da80bbedbab`.

<a id="code-03"></a>

### Tự kiểm tra Bài 3

**15 test** gồm 13 test trực tiếp và 2 test đọc từ `tests/03/`. Dùng mã MD5 của đề cho test 15. Chạy cả hai ngôn ngữ bằng `python run.py 3`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai03.solve("3\nlisten silent\nrat car\nhoclaptrinh trinhhoclap\n").equals("CO\nKHONG\nCO");
```

```python
assert solve("3\nlisten silent\nrat car\nhoclaptrinh trinhhoclap\n") == "CO\nKHONG\nCO"
```

<details>
<summary><b>Java</b> · src/Bai03.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 3. Kiểm tra đảo chữ
public class Bai03 {
    static int[] countLetters(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return freq;
    }

    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int t = nextInt(st);
        StringJoiner lines = new StringJoiner("\n");
        for (int i = 0; i < t; i++) {
            int[] a = countLetters(st.nextToken());
            int[] b = countLetters(st.nextToken());
            lines.add(Arrays.equals(a, b) ? "CO" : "KHONG");
        }
        return lines.toString();
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "03", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 03 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "3\nlisten silent\nrat car\nhoclaptrinh trinhhoclap\n", "CO\nKHONG\nCO", "4fb034b3dca007f411dcc0c66149aa4b");
        passed += check(2, "1\nabc abcd\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(3, "1\naab abb\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(4, "1\nxyz xyz\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(5, "2\na a\na b\n", "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37");
        passed += check(6, "1\nab abab\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(7, "1\nad bc\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(8, "1\naa bb\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(9, "2\nab ac\nc b\n", "KHONG\nKHONG", "92ef1c0fdc30f6900ff772977ce7d492");
        passed += check(10, "1\nabcdef fedcba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(11, "1\naaaaaaaaab baaaaaaaaa\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(12, "1\nzyxwvutsrqponmlkjihgfedcba abcdefghijklmnopqrstuvwxyz\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(13, "2\nabc\ncab\nxy\nyy\n", "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37");
        if (!small) {
            passed += check(14, large(14), "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37");
            passed += check(15, large(15), null, "0fdc030b23e7e2f5ad071da80bbedbab");
        }
        int total = small ? 13 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai03");
        System.out.println("Bai 03 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai03 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai03.py · hàm solve và 15 test</summary>

```python
"""Bài 3. Kiểm tra đảo chữ"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    words = iter(data.split())
    t = int(next(words))
    lines = []
    for _ in range(t):
        a, b = next(words), next(words)
        lines.append("CO" if Counter(a) == Counter(b) else "KHONG")
    return "\n".join(lines)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "03" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 03 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "3\nlisten silent\nrat car\nhoclaptrinh trinhhoclap\n", "CO\nKHONG\nCO", "4fb034b3dca007f411dcc0c66149aa4b")
    passed += check(2, "1\nabc abcd\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(3, "1\naab abb\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(4, "1\nxyz xyz\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(5, "2\na a\na b\n", "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37")
    passed += check(6, "1\nab abab\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(7, "1\nad bc\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(8, "1\naa bb\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(9, "2\nab ac\nc b\n", "KHONG\nKHONG", "92ef1c0fdc30f6900ff772977ce7d492")
    passed += check(10, "1\nabcdef fedcba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(11, "1\naaaaaaaaab baaaaaaaaa\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(12, "1\nzyxwvutsrqponmlkjihgfedcba abcdefghijklmnopqrstuvwxyz\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(13, "2\nabc\ncab\nxy\nyy\n", "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37")
    if not small:
        passed += check(14, large(14), "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37")
        passed += check(15, large(15), None, "0fdc030b23e7e2f5ad071da80bbedbab")
    total = 13 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai03")
    print(f"Bai 03 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai03.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 4. Ghép chữ từ bảng hiệu cũ

[Hàm trả về và 15 test](#code-04) · [Mục lục](#mục-lục)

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

### Bảng test Bài 4 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>nloobalbolanoblxl balloon</pre> | <pre>2</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>abcdef xyz</pre> | <pre>0</pre> | Từ cần ghép có chữ cái không có trong bảng hiệu |
| 3 | <pre>hanoi hanoi</pre> | <pre>1</pre> | Bảng hiệu đúng bằng từ cần ghép |
| 4 | <pre>balon balloon</pre> | <pre>0</pre> | Thiếu đúng một chữ cái lặp |
| 5 | <pre>aaaaaaa a</pre> | <pre>7</pre> | Từ cần ghép chỉ 1 chữ cái |
| 6 | <pre>aaabbbbbb abbb</pre> | <pre>2</pre> | Chữ cái giới hạn không phải chữ cái hiếm nhất trong bảng hiệu |
| 7 | <pre>ab abab</pre> | <pre>0</pre> | Từ cần ghép dài hơn bảng hiệu |
| 8 | <pre>aaaaaaa aaa</pre> | <pre>2</pre> | w là một chữ lặp nhiều lần: chia lấy phần nguyên (7 // 3) |
| 9 | <pre>a b</pre> | <pre>0</pre> | Bảng hiệu 1 chữ, khác chữ cần ghép |
| 10 | <pre>aabbcc aab</pre> | <pre>1</pre> | **Bẫy** chỉ xét tập chữ của w, bỏ qua số lần lặp trong w |
| 11 | <pre>zyxwvutsrqponmlkjihgfedcbaabcdefghijklmnopqrstuvwxyz<br>abcdefghijklmnopqrstuvwxyz</pre> | <pre>2</pre> | w gồm đủ 26 chữ cái (s và w viết trên hai dòng) |
| 12 | <pre>balloonballoon<br>balloon</pre> | <pre>2</pre> | Input xuống dòng tùy ý: s và w trên hai dòng |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>3693</pre> | Test lớn: bảng hiệu 100000 chữ cái |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>0</pre> | w dài 100 chữ 'z', bảng hiệu chỉ có 99 chữ 'z' |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>100000</pre> | Test lớn: bảng hiệu 100000 chữ 'a', w = 'a' |

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(4)
print("".join(random.choice("abcdefghijklmnopqrstuvwxyz") for _ in range(100000)), "vietnam")
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
print('z' * 99, 'z' * 100)
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
print('a' * 100000, 'a')
```

<a id="code-04"></a>

### Tự kiểm tra Bài 4

**15 test** gồm 12 test trực tiếp và 3 test đọc từ `tests/04/`. Chạy cả hai ngôn ngữ bằng `python run.py 4`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai04.solve("nloobalbolanoblxl balloon\n").equals("2");
```

```python
assert solve("nloobalbolanoblxl balloon\n") == "2"
```

<details>
<summary><b>Java</b> · src/Bai04.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 4. Ghép chữ từ bảng hiệu cũ
public class Bai04 {
    static int[] countLetters(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return freq;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int[] have = countLetters(st.nextToken());
        int[] need = countLetters(st.nextToken());
        int best = Integer.MAX_VALUE;
        for (int i = 0; i < 26; i++) {
            if (need[i] > 0) best = Math.min(best, have[i] / need[i]);
        }
        return String.valueOf(best);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "04", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 04 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "nloobalbolanoblxl balloon\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(2, "abcdef xyz\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "hanoi hanoi\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(4, "balon balloon\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "aaaaaaa a\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(6, "aaabbbbbb abbb\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(7, "ab abab\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(8, "aaaaaaa aaa\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(9, "a b\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(10, "aabbcc aab\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(11, "zyxwvutsrqponmlkjihgfedcbaabcdefghijklmnopqrstuvwxyz\nabcdefghijklmnopqrstuvwxyz\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(12, "balloonballoon\nballoon\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        if (!small) {
            passed += check(13, large(13), "3693", "7a2cecba3299c2266014c19807ae9eff");
            passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284");
            passed += check(15, large(15), "100000", "63a98316f78c5127e702db8fbea612a6");
        }
        int total = small ? 12 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai04");
        System.out.println("Bai 04 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai04 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai04.py · hàm solve và 15 test</summary>

```python
"""Bài 4. Ghép chữ từ bảng hiệu cũ"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    s, w = data.split()
    have, need = Counter(s), Counter(w)
    return str(min(have[ch] // need[ch] for ch in need))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "04" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 04 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "nloobalbolanoblxl balloon\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(2, "abcdef xyz\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "hanoi hanoi\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(4, "balon balloon\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "aaaaaaa a\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(6, "aaabbbbbb abbb\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(7, "ab abab\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(8, "aaaaaaa aaa\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(9, "a b\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(10, "aabbcc aab\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(11, "zyxwvutsrqponmlkjihgfedcbaabcdefghijklmnopqrstuvwxyz\nabcdefghijklmnopqrstuvwxyz\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(12, "balloonballoon\nballoon\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    if not small:
        passed += check(13, large(13), "3693", "7a2cecba3299c2266014c19807ae9eff")
        passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284")
        passed += check(15, large(15), "100000", "63a98316f78c5127e702db8fbea612a6")
    total = 12 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai04")
    print(f"Bai 04 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai04.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 5. Đếm cặp mã vạch trùng

[Hàm trả về và 14 test](#code-05) · [Mục lục](#mục-lục)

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

### Bảng test Bài 5 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>6<br>1 2 3 1 1 3</pre> | <pre>4</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4<br>1 2 3 4</pre> | <pre>0</pre> | Mọi phần tử khác nhau |
| 3 | <pre>4<br>5 5 5 5</pre> | <pre>6</pre> | Mọi phần tử bằng nhau |
| 4 | <pre>1<br>9</pre> | <pre>0</pre> | Chỉ 1 phần tử |
| 5 | <pre>6<br>-1 0 -1 0 0 -1</pre> | <pre>6</pre> | Số âm và số 0 |
| 6 | <pre>2<br>7 7</pre> | <pre>1</pre> | Hai phần tử bằng nhau |
| 7 | <pre>3<br>5 -5 5</pre> | <pre>1</pre> | **Bẫy** lấy trị tuyệt đối: 5 và −5 không trùng |
| 8 | <pre>4<br>-1000000000 1000000000 -1000000000 1000000000</pre> | <pre>2</pre> | Giá trị ±10^9 xen kẽ |
| 9 | <pre>10<br>4 3 2 4 3 4 1 2 4 3</pre> | <pre>10</pre> | Nhiều nhóm kích thước 1, 2, 3, 4 trộn lẫn |
| 10 | <pre>3<br><br>8   8<br><br>8</pre> | <pre>3</pre> | Input có dòng trống và dấu cách thừa |
| 11 | *Sinh bằng code — xem dưới bảng* | <pre>19999900000</pre> | Test lớn: 200000 số giống nhau (kết quả vượt 2^31) |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>99505579</pre> | Test lớn: 200000 số ngẫu nhiên |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>9999900000</pre> | Test lớn: 2 giá trị, mỗi giá trị 100000 lần (kết quả vượt 2^31) |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>0</pre> | Test lớn: 200000 số khác nhau → 0 |

**Code sinh input test 11** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(" ".join(["8"] * n))
```

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(5)
n = 200000
print(n)
print(" ".join(str(random.randint(-100, 100)) for _ in range(n)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(51)
a = [-7] * 100000 + [7] * 100000
random.shuffle(a)
print(len(a))
print(*a)
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(52)
a = random.sample(range(-10**9, 10**9 + 1), 200000)
print(len(a))
print(*a)
```

<a id="code-05"></a>

### Tự kiểm tra Bài 5

**14 test** gồm 10 test trực tiếp và 4 test đọc từ `tests/05/`. Chạy cả hai ngôn ngữ bằng `python run.py 5`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai05.solve("6\n1 2 3 1 1 3\n").equals("4");
```

```python
assert solve("6\n1 2 3 1 1 3\n") == "4"
```

<details>
<summary><b>Java</b> · src/Bai05.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 5. Đếm cặp mã vạch trùng
public class Bai05 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<Integer, Integer> freq = new HashMap<>();
        long pairs = 0;
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            int count = freq.getOrDefault(x, 0);
            pairs += count;
            freq.put(x, count + 1);
        }
        return String.valueOf(pairs);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "05", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 05 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "6\n1 2 3 1 1 3\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(2, "4\n1 2 3 4\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "4\n5 5 5 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(4, "1\n9\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "6\n-1 0 -1 0 0 -1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(6, "2\n7 7\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(7, "3\n5 -5 5\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(8, "4\n-1000000000 1000000000 -1000000000 1000000000\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(9, "10\n4 3 2 4 3 4 1 2 4 3\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(10, "3\n\n8   8\n\n8\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        if (!small) {
            passed += check(11, large(11), "19999900000", "707dca4f5d4efc48e2c6b08d1a41932b");
            passed += check(12, large(12), "99505579", "e45bde6e68e8ce0e5bf2e5947fb5d71a");
            passed += check(13, large(13), "9999900000", "1dbde9af89d50fa4e2b64b8ee02fb4ff");
            passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284");
        }
        int total = small ? 10 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai05");
        System.out.println("Bai 05 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai05 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai05.py · hàm solve và 14 test</summary>

```python
"""Bài 5. Đếm cặp mã vạch trùng"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    freq = Counter(map(int, data.split()[1:]))
    return str(sum(f * (f - 1) // 2 for f in freq.values()))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "05" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 05 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "6\n1 2 3 1 1 3\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(2, "4\n1 2 3 4\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "4\n5 5 5 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(4, "1\n9\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "6\n-1 0 -1 0 0 -1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(6, "2\n7 7\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(7, "3\n5 -5 5\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(8, "4\n-1000000000 1000000000 -1000000000 1000000000\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(9, "10\n4 3 2 4 3 4 1 2 4 3\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(10, "3\n\n8   8\n\n8\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    if not small:
        passed += check(11, large(11), "19999900000", "707dca4f5d4efc48e2c6b08d1a41932b")
        passed += check(12, large(12), "99505579", "e45bde6e68e8ce0e5bf2e5947fb5d71a")
        passed += check(13, large(13), "9999900000", "1dbde9af89d50fa4e2b64b8ee02fb4ff")
        passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284")
    total = 10 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai05")
    print(f"Bai 05 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai05.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 6. Số may mắn

[Hàm trả về và 16 test](#code-06) · [Mục lục](#mục-lục)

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

### Bảng test Bài 6 (16 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>8<br>2 2 3 3 3 4 4 1</pre> | <pre>3</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4<br>2 3 3 5</pre> | <pre>-1</pre> | Không có số may mắn |
| 3 | <pre>3<br>1 7 7</pre> | <pre>1</pre> | Số 1 xuất hiện đúng 1 lần |
| 4 | <pre>4<br>2 2 2 5</pre> | <pre>-1</pre> | Xuất hiện nhiều hơn giá trị của nó thì không may mắn |
| 5 | <pre>1<br>5</pre> | <pre>-1</pre> | Chỉ 1 phần tử khác 1 |
| 6 | <pre>5<br>0 -1 -1 0 -2</pre> | <pre>-1</pre> | Số 0 và số âm không bao giờ may mắn |
| 7 | <pre>6<br>6 6 6 6 6 6</pre> | <pre>6</pre> | Số may mắn lớn |
| 8 | <pre>6<br>1 2 2 3 3 3</pre> | <pre>3</pre> | Nhiều số may mắn (1, 2, 3): chọn số lớn nhất |
| 9 | <pre>2<br>-2 -2</pre> | <pre>-1</pre> | **Bẫy** trị tuyệt đối: −2 xuất hiện 2 lần vẫn không may mắn |
| 10 | <pre>3<br>1000000000 2 2</pre> | <pre>2</pre> | **Bẫy** mảng đếm theo giá trị: số 10^9 vượt kích thước mảng |
| 11 | <pre>2<br>5 5</pre> | <pre>-1</pre> | Giá trị lớn hơn n không thể may mắn |
| 12 | <pre>6<br>3 3 3 3 2 2</pre> | <pre>2</pre> | Số lớn xuất hiện thừa 1 lần, số nhỏ hơn mới may mắn |
| 13 | <pre>2<br>1 1</pre> | <pre>-1</pre> | Số 1 xuất hiện 2 lần: không may mắn |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>599</pre> | Test lớn: 200000 số |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>200000</pre> | Test lớn: 200000 số đều bằng 200000 |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>631</pre> | Test lớn: mỗi số x từ 1 đến 631 xuất hiện đúng x lần (n = 199396) |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
a = []
for x in range(1, 600):
    a += [x] * x
a = a[:200000]
print(len(a))
print(" ".join(map(str, a)))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*([n] * n))
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(61)
a = [x for x in range(1, 632) for _ in range(x)]
random.shuffle(a)
print(len(a))
print(*a)
```

<a id="code-06"></a>

### Tự kiểm tra Bài 6

**16 test** gồm 13 test trực tiếp và 3 test đọc từ `tests/06/`. Chạy cả hai ngôn ngữ bằng `python run.py 6`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai06.solve("8\n2 2 3 3 3 4 4 1\n").equals("3");
```

```python
assert solve("8\n2 2 3 3 3 4 4 1\n") == "3"
```

<details>
<summary><b>Java</b> · src/Bai06.java · hàm solve và 16 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 6. Số may mắn
public class Bai06 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        int[] freq = new int[n + 1];
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            if (x >= 1 && x <= n) freq[x]++;
        }
        for (int x = n; x >= 1; x--) {
            if (freq[x] == x) return String.valueOf(x);
        }
        return "-1";
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "06", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 06 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "8\n2 2 3 3 3 4 4 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(2, "4\n2 3 3 5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(3, "3\n1 7 7\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(4, "4\n2 2 2 5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(5, "1\n5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(6, "5\n0 -1 -1 0 -2\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(7, "6\n6 6 6 6 6 6\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(8, "6\n1 2 2 3 3 3\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(9, "2\n-2 -2\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(10, "3\n1000000000 2 2\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(11, "2\n5 5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(12, "6\n3 3 3 3 2 2\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(13, "2\n1 1\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        if (!small) {
            passed += check(14, large(14), "599", "948b26d55f36485a9f6c8928508c5891");
            passed += check(15, large(15), "200000", "a629ce12f63050c6656bce175258cf8f");
            passed += check(16, large(16), "631", "01b2f7c1a89cfe5fe8c89fa0771f0fde");
        }
        int total = small ? 13 : 16;
        if (passed != total) throw new AssertionError("Missing test in Bai06");
        System.out.println("Bai 06 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai06 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai06.py · hàm solve và 16 test</summary>

```python
"""Bài 6. Số may mắn"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    freq = Counter(map(int, data.split()[1:]))
    return str(max((x for x in freq if freq[x] == x), default=-1))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "06" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 06 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "8\n2 2 3 3 3 4 4 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(2, "4\n2 3 3 5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(3, "3\n1 7 7\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(4, "4\n2 2 2 5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(5, "1\n5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(6, "5\n0 -1 -1 0 -2\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(7, "6\n6 6 6 6 6 6\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(8, "6\n1 2 2 3 3 3\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(9, "2\n-2 -2\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(10, "3\n1000000000 2 2\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(11, "2\n5 5\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(12, "6\n3 3 3 3 2 2\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(13, "2\n1 1\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    if not small:
        passed += check(14, large(14), "599", "948b26d55f36485a9f6c8928508c5891")
        passed += check(15, large(15), "200000", "a629ce12f63050c6656bce175258cf8f")
        passed += check(16, large(16), "631", "01b2f7c1a89cfe5fe8c89fa0771f0fde")
    total = 13 if small else 16
    if passed != total:
        raise AssertionError("Missing test in Bai06")
    print(f"Bai 06 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai06.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 7. Số lặp và số thiếu

[Hàm trả về và 13 test](#code-07) · [Mục lục](#mục-lục)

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

### Bảng test Bài 7 (13 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>6<br>3 1 2 5 3 6</pre> | <pre>3 4</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>2<br>1 1</pre> | <pre>1 2</pre> | n nhỏ nhất (n = 2) |
| 3 | <pre>4<br>2 2 3 4</pre> | <pre>2 1</pre> | Thiếu số 1 |
| 4 | <pre>5<br>1 2 3 4 4</pre> | <pre>4 5</pre> | Thiếu số n |
| 5 | <pre>5<br>5 4 2 1 1</pre> | <pre>1 3</pre> | Số lặp đứng cạnh nhau ở cuối |
| 6 | <pre>6<br>1 2 3 6 5 6</pre> | <pre>6 4</pre> | Số lặp lớn hơn số thiếu |
| 7 | <pre>2<br>2 2</pre> | <pre>2 1</pre> | n = 2: lặp số 2, thiếu số 1 |
| 8 | <pre>5<br>3 1 2 4 3</pre> | <pre>3 5</pre> | Số lặp nằm ở hai đầu dãy |
| 9 | <pre>4<br>1 2 2 4</pre> | <pre>2 3</pre> | Số lặp và số thiếu liền kề nhau (2 và 3) |
| 10 | <pre>5<br>5 4 3 3 1</pre> | <pre>3 2</pre> | Dãy giảm dần |
| 11 | <pre>6<br>4 1 6 2 4 3</pre> | <pre>4 5</pre> | **Bẫy** giả định dãy đã sắp xếp: hai số lặp không đứng cạnh nhau |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>98765 123456</pre> | Test lớn: n = 200000 |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>200000 1</pre> | Test lớn: lặp số n, thiếu số 1 (bẫy tràn int nếu dùng tổng bình phương) |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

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

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(71)
n = 200000
a = list(range(2, n + 1)) + [n]
random.shuffle(a)
print(n)
print(*a)
```

<a id="code-07"></a>

### Tự kiểm tra Bài 7

**13 test** gồm 11 test trực tiếp và 2 test đọc từ `tests/07/`. Chạy cả hai ngôn ngữ bằng `python run.py 7`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai07.solve("6\n3 1 2 5 3 6\n").equals("3 4");
```

```python
assert solve("6\n3 1 2 5 3 6\n") == "3 4"
```

<details>
<summary><b>Java</b> · src/Bai07.java · hàm solve và 13 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 7. Số lặp và số thiếu
public class Bai07 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        int[] freq = new int[n + 1];
        for (int i = 0; i < n; i++) freq[nextInt(st)]++;
        int duplicate = 0, missing = 0;
        for (int x = 1; x <= n; x++) {
            if (freq[x] == 2) duplicate = x;
            if (freq[x] == 0) missing = x;
        }
        return duplicate + " " + missing;
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "07", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 07 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "6\n3 1 2 5 3 6\n", "3 4", "a4f216a69a8e5afb6b1d0402ed500342");
        passed += check(2, "2\n1 1\n", "1 2", "f303b7d2f2b87f9e16df05e2bca7c409");
        passed += check(3, "4\n2 2 3 4\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347");
        passed += check(4, "5\n1 2 3 4 4\n", "4 5", "c8e345e195b1845d99550b52414215b6");
        passed += check(5, "5\n5 4 2 1 1\n", "1 3", "fdb1192d5447c2095c028daa3ea73382");
        passed += check(6, "6\n1 2 3 6 5 6\n", "6 4", "f957d1cff44ca109d79b770679c39547");
        passed += check(7, "2\n2 2\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347");
        passed += check(8, "5\n3 1 2 4 3\n", "3 5", "54d3363c78b5001b1a6f382f47e08b60");
        passed += check(9, "4\n1 2 2 4\n", "2 3", "847cf70929d6844315b21cf24cf1c45b");
        passed += check(10, "5\n5 4 3 3 1\n", "3 2", "19bd110323cc081ce07f704fca310891");
        passed += check(11, "6\n4 1 6 2 4 3\n", "4 5", "c8e345e195b1845d99550b52414215b6");
        if (!small) {
            passed += check(12, large(12), "98765 123456", "d49ce97c3e237e9c33d33f5eabd96e4b");
            passed += check(13, large(13), "200000 1", "b27a9bdf5b580c930d2a097988c14b51");
        }
        int total = small ? 11 : 13;
        if (passed != total) throw new AssertionError("Missing test in Bai07");
        System.out.println("Bai 07 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai07 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai07.py · hàm solve và 13 test</summary>

```python
"""Bài 7. Số lặp và số thiếu"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n = next(it)
    freq = [0] * (n + 1)
    for x in it:
        freq[x] += 1
    return f"{freq.index(2)} {freq.index(0, 1)}"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "07" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 07 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "6\n3 1 2 5 3 6\n", "3 4", "a4f216a69a8e5afb6b1d0402ed500342")
    passed += check(2, "2\n1 1\n", "1 2", "f303b7d2f2b87f9e16df05e2bca7c409")
    passed += check(3, "4\n2 2 3 4\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347")
    passed += check(4, "5\n1 2 3 4 4\n", "4 5", "c8e345e195b1845d99550b52414215b6")
    passed += check(5, "5\n5 4 2 1 1\n", "1 3", "fdb1192d5447c2095c028daa3ea73382")
    passed += check(6, "6\n1 2 3 6 5 6\n", "6 4", "f957d1cff44ca109d79b770679c39547")
    passed += check(7, "2\n2 2\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347")
    passed += check(8, "5\n3 1 2 4 3\n", "3 5", "54d3363c78b5001b1a6f382f47e08b60")
    passed += check(9, "4\n1 2 2 4\n", "2 3", "847cf70929d6844315b21cf24cf1c45b")
    passed += check(10, "5\n5 4 3 3 1\n", "3 2", "19bd110323cc081ce07f704fca310891")
    passed += check(11, "6\n4 1 6 2 4 3\n", "4 5", "c8e345e195b1845d99550b52414215b6")
    if not small:
        passed += check(12, large(12), "98765 123456", "d49ce97c3e237e9c33d33f5eabd96e4b")
        passed += check(13, large(13), "200000 1", "b27a9bdf5b580c930d2a097988c14b51")
    total = 11 if small else 13
    if passed != total:
        raise AssertionError("Missing test in Bai07")
    print(f"Bai 07 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai07.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 8. Chữ cái chung

[Hàm trả về và 14 test](#code-08) · [Mục lục](#mục-lục)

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

### Bảng test Bài 8 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>3<br>bella<br>label<br>roller</pre> | <pre>ell</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>3<br>abc<br>def<br>abd</pre> | <pre>KHONG CO</pre> | Không có chữ cái chung |
| 3 | <pre>1<br>hanoi</pre> | <pre>ahino</pre> | Chỉ 1 từ: in mọi chữ cái của nó đã sắp xếp |
| 4 | <pre>3<br>aab<br>aba<br>baa</pre> | <pre>aab</pre> | Mọi từ giống nhau |
| 5 | <pre>2<br>aaaa<br>aa</pre> | <pre>aa</pre> | Chữ cái lặp, lấy số lần nhỏ nhất |
| 6 | <pre>3<br>z<br>zz<br>zzz</pre> | <pre>z</pre> | Từ một chữ cái |
| 7 | <pre>2<br>cba<br>abc</pre> | <pre>abc</pre> | In theo thứ tự a–z, không theo thứ tự trong từ |
| 8 | <pre>2<br>zzzzz<br>az</pre> | <pre>z</pre> | Chữ lặp nhiều lần ở một từ, chỉ 1 lần ở từ khác |
| 9 | <pre>3<br>abc<br>abc<br>xyz</pre> | <pre>KHONG CO</pre> | Chữ chung bị mất ở từ cuối cùng |
| 10 | <pre>3<br>aaaa<br>aaa<br>aa</pre> | <pre>aa</pre> | Số lần chung giảm dần qua từng từ |
| 11 | <pre>2<br>abcdefghijklmnopqrstuvwxyz<br>zyxwvutsrqponmlkjihgfedcba</pre> | <pre>abcdefghijklmnopqrstuvwxyz</pre> | Mọi từ đủ 26 chữ cái |
| 12 | <pre>3 abc bca cab</pre> | <pre>abc</pre> | Input xuống dòng tùy ý: mọi từ trên cùng một dòng |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>aabbccddeefghhiijj</pre> | Test lớn: 1000 từ, mỗi từ 100 chữ cái |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>abcdeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeefh</pre> | Test lớn: 1000 từ dài 100, mỗi từ chứa ít nhất 40 chữ 'e' |

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(8)
print(1000)
for _ in range(1000):
    print("abc" + "".join(random.choice("abcdefghij") for _ in range(97)))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(81)
m = 1000
print(m)
for _ in range(m):
    w = ['e'] * 40 + [random.choice('abcdefgh') for _ in range(60)]
    random.shuffle(w)
    print(''.join(w))
```

<a id="code-08"></a>

### Tự kiểm tra Bài 8

**14 test** gồm 12 test trực tiếp và 2 test đọc từ `tests/08/`. Chạy cả hai ngôn ngữ bằng `python run.py 8`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai08.solve("3\nbella\nlabel\nroller\n").equals("ell");
```

```python
assert solve("3\nbella\nlabel\nroller\n") == "ell"
```

<details>
<summary><b>Java</b> · src/Bai08.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 8. Chữ cái chung
public class Bai08 {
    static int[] countLetters(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return freq;
    }

    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int m = nextInt(st);
        int[] common = countLetters(st.nextToken());
        for (int i = 1; i < m; i++) {
            int[] freq = countLetters(st.nextToken());
            for (int j = 0; j < 26; j++) {
                common[j] = Math.min(common[j], freq[j]);
            }
        }
        StringBuilder result = new StringBuilder();
        for (int j = 0; j < 26; j++) {
            for (int i = 0; i < common[j]; i++) result.append((char) ('a' + j));
        }
        return result.length() == 0 ? "KHONG CO" : result.toString();
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "08", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 08 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "3\nbella\nlabel\nroller\n", "ell", "72b02b4f02b781a4e81ef0efa50f7985");
        passed += check(2, "3\nabc\ndef\nabd\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(3, "1\nhanoi\n", "ahino", "4f1b550385b0f7fc77a9a81869fde1be");
        passed += check(4, "3\naab\naba\nbaa\n", "aab", "2720737f2d56c6f50528fc3307d5fa91");
        passed += check(5, "2\naaaa\naa\n", "aa", "d404401c8c6495b206fc35c95e55a6d5");
        passed += check(6, "3\nz\nzz\nzzz\n", "z", "a8a78d0ff555c931f045b6f448129846");
        passed += check(7, "2\ncba\nabc\n", "abc", "0bee89b07a248e27c83fc3d5951213c1");
        passed += check(8, "2\nzzzzz\naz\n", "z", "a8a78d0ff555c931f045b6f448129846");
        passed += check(9, "3\nabc\nabc\nxyz\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(10, "3\naaaa\naaa\naa\n", "aa", "d404401c8c6495b206fc35c95e55a6d5");
        passed += check(11, "2\nabcdefghijklmnopqrstuvwxyz\nzyxwvutsrqponmlkjihgfedcba\n", "abcdefghijklmnopqrstuvwxyz", "e302f9ecd2d189fa80aac1c3392e9b9c");
        passed += check(12, "3 abc bca cab\n", "abc", "0bee89b07a248e27c83fc3d5951213c1");
        if (!small) {
            passed += check(13, large(13), "aabbccddeefghhiijj", "c60e1ba494061c996ace0c047b983466");
            passed += check(14, large(14), "abcdeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeefh", "54f7bdb5bf372b54d174383868bc4abf");
        }
        int total = small ? 12 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai08");
        System.out.println("Bai 08 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai08 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai08.py · hàm solve và 14 test</summary>

```python
"""Bài 8. Chữ cái chung"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    words = data.split()[1:]
    common = Counter(words[0])
    for w in words[1:]:
        common &= Counter(w)
    return "".join(sorted(common.elements())) or "KHONG CO"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "08" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 08 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "3\nbella\nlabel\nroller\n", "ell", "72b02b4f02b781a4e81ef0efa50f7985")
    passed += check(2, "3\nabc\ndef\nabd\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(3, "1\nhanoi\n", "ahino", "4f1b550385b0f7fc77a9a81869fde1be")
    passed += check(4, "3\naab\naba\nbaa\n", "aab", "2720737f2d56c6f50528fc3307d5fa91")
    passed += check(5, "2\naaaa\naa\n", "aa", "d404401c8c6495b206fc35c95e55a6d5")
    passed += check(6, "3\nz\nzz\nzzz\n", "z", "a8a78d0ff555c931f045b6f448129846")
    passed += check(7, "2\ncba\nabc\n", "abc", "0bee89b07a248e27c83fc3d5951213c1")
    passed += check(8, "2\nzzzzz\naz\n", "z", "a8a78d0ff555c931f045b6f448129846")
    passed += check(9, "3\nabc\nabc\nxyz\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(10, "3\naaaa\naaa\naa\n", "aa", "d404401c8c6495b206fc35c95e55a6d5")
    passed += check(11, "2\nabcdefghijklmnopqrstuvwxyz\nzyxwvutsrqponmlkjihgfedcba\n", "abcdefghijklmnopqrstuvwxyz", "e302f9ecd2d189fa80aac1c3392e9b9c")
    passed += check(12, "3 abc bca cab\n", "abc", "0bee89b07a248e27c83fc3d5951213c1")
    if not small:
        passed += check(13, large(13), "aabbccddeefghhiijj", "c60e1ba494061c996ace0c047b983466")
        passed += check(14, large(14), "abcdeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeefh", "54f7bdb5bf372b54d174383868bc4abf")
    total = 12 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai08")
    print(f"Bai 08 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai08.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 9. Chuỗi đối xứng dài nhất từ các con chữ

[Hàm trả về và 16 test](#code-09) · [Mục lục](#mục-lục)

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

### Bảng test Bài 9 (16 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>abccccdd</pre> | <pre>7</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>abcdef</pre> | <pre>1</pre> | Mọi chữ khác nhau: chỉ dùng được 1 chữ |
| 3 | <pre>aabbccdd</pre> | <pre>8</pre> | Mọi chữ xuất hiện số chẵn lần: dùng hết |
| 4 | <pre>Aa</pre> | <pre>1</pre> | Phân biệt chữ hoa, chữ thường |
| 5 | <pre>x</pre> | <pre>1</pre> | Chỉ 1 ký tự |
| 6 | <pre>aaabbbccc</pre> | <pre>7</pre> | Nhiều chữ lẻ lần: chỉ 1 chữ được để lẻ |
| 7 | <pre>zzzzzzz</pre> | <pre>7</pre> | Toàn một loại chữ, số lẻ |
| 8 | <pre>AaA</pre> | <pre>3</pre> | Hoa/thường là hai loại chữ khác nhau: "AaA" |
| 9 | <pre>aabbbbbcc</pre> | <pre>9</pre> | Chỉ một chữ lẻ lần: dùng hết mọi con chữ |
| 10 | <pre>ZZzzZ</pre> | <pre>5</pre> | **Bẫy** chỉ số mảng đếm cho chữ hoa 'Z' và chữ thường 'z' |
| 11 | <pre>aaabbb</pre> | <pre>5</pre> | Hai chữ cùng lẻ lần: bỏ đúng 1 con |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>99975</pre> | Test lớn: 100000 ký tự |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>1</pre> | Đủ 52 loại chữ, mỗi loại 1 con → chỉ dùng được 1 |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>104</pre> | Đủ 52 loại chữ, mỗi loại 2 con → dùng hết 104 |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>99999</pre> | Test lớn: 99999 chữ 'z' |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>99949</pre> | Test lớn: 100000 ký tự, cả 52 loại chữ đều xuất hiện số lẻ lần |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(9)
print("".join(random.choice("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ") for _ in range(100000)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
print('abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ')
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
s = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
print(s + s[::-1])
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
print('z' * 99999)
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(91)
L = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
s = list(L) + [random.choice(L) for _ in range(99948)]
# chỉnh để mỗi chữ lẻ lần: thêm/bớt theo cặp
from collections import Counter
c = Counter(s)
fix = [ch for ch in L if c[ch] % 2 == 0]
for i in range(0, len(fix) - 1, 2):
    s.remove(fix[i]); s.append(fix[i + 1])
random.shuffle(s)
print(''.join(s))
```

<a id="code-09"></a>

### Tự kiểm tra Bài 9

**16 test** gồm 11 test trực tiếp và 5 test đọc từ `tests/09/`. Chạy cả hai ngôn ngữ bằng `python run.py 9`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai09.solve("abccccdd\n").equals("7");
```

```python
assert solve("abccccdd\n") == "7"
```

<details>
<summary><b>Java</b> · src/Bai09.java · hàm solve và 16 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 9. Chuỗi đối xứng dài nhất từ các con chữ
public class Bai09 {
    public static String solve(String input) {
        String s = input.trim();
        int[] freq = new int[128];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i)]++;
        int odd = 0;
        for (int f : freq) odd += f % 2;
        return String.valueOf(s.length() - Math.max(0, odd - 1));
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "09", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 09 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "abccccdd\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(2, "abcdef\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(3, "aabbccdd\n", "8", "c30f7472766d25af1dc80b3ffc9a58c7");
        passed += check(4, "Aa\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(5, "x\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(6, "aaabbbccc\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(7, "zzzzzzz\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(8, "AaA\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(9, "aabbbbbcc\n", "9", "7c5aba41f53293b712fd86d08ed5b36e");
        passed += check(10, "ZZzzZ\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(11, "aaabbb\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        if (!small) {
            passed += check(12, large(12), "99975", "3bafae3c8de0c61cc94dbb3f792cda15");
            passed += check(13, large(13), "1", "b026324c6904b2a9cb4b88d6d61c81d1");
            passed += check(14, large(14), "104", "929ad9494d911e47cd54ce0d30472ccc");
            passed += check(15, large(15), "99999", "0f60a11b9802921adc60b9a4fa6e67de");
            passed += check(16, large(16), "99949", "3a263a3a7e9155ef4db75cf420614474");
        }
        int total = small ? 11 : 16;
        if (passed != total) throw new AssertionError("Missing test in Bai09");
        System.out.println("Bai 09 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai09 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai09.py · hàm solve và 16 test</summary>

```python
"""Bài 9. Chuỗi đối xứng dài nhất từ các con chữ"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    s = data.strip()
    odd = sum(f % 2 for f in Counter(s).values())
    return str(len(s) - max(0, odd - 1))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "09" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 09 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "abccccdd\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(2, "abcdef\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(3, "aabbccdd\n", "8", "c30f7472766d25af1dc80b3ffc9a58c7")
    passed += check(4, "Aa\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(5, "x\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(6, "aaabbbccc\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(7, "zzzzzzz\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(8, "AaA\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(9, "aabbbbbcc\n", "9", "7c5aba41f53293b712fd86d08ed5b36e")
    passed += check(10, "ZZzzZ\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(11, "aaabbb\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    if not small:
        passed += check(12, large(12), "99975", "3bafae3c8de0c61cc94dbb3f792cda15")
        passed += check(13, large(13), "1", "b026324c6904b2a9cb4b88d6d61c81d1")
        passed += check(14, large(14), "104", "929ad9494d911e47cd54ce0d30472ccc")
        passed += check(15, large(15), "99999", "0f60a11b9802921adc60b9a4fa6e67de")
        passed += check(16, large(16), "99949", "3a263a3a7e9155ef4db75cf420614474")
    total = 11 if small else 16
    if passed != total:
        raise AssertionError("Missing test in Bai09")
    print(f"Bai 09 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai09.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 10. Sắp xếp theo độ phổ biến

[Hàm trả về và 13 test](#code-10) · [Mục lục](#mục-lục)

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

### Bảng test Bài 10 (13 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>8<br>1 1 2 2 2 3 5 5</pre> | <pre>3 5 5 1 1 2 2 2</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>5<br>4 9 1 7 3</pre> | <pre>9 7 4 3 1</pre> | Mọi phần tử khác nhau: thành giảm dần |
| 3 | <pre>4<br>6 6 6 6</pre> | <pre>6 6 6 6</pre> | Mọi phần tử bằng nhau |
| 4 | <pre>6<br>-1 -1 2 2 -5 -5</pre> | <pre>2 2 -1 -1 -5 -5</pre> | Cùng tần suất, số âm |
| 5 | <pre>1<br>42</pre> | <pre>42</pre> | Chỉ 1 phần tử |
| 6 | <pre>6<br>3 1 2 3 2 3</pre> | <pre>1 2 2 3 3 3</pre> | Tần suất 1, 2, 3 xen kẽ |
| 7 | <pre>2<br>-1000000000 1000000000</pre> | <pre>1000000000 -1000000000</pre> | Hai biên ±10⁹ cho hiệu 2·10⁹, vẫn vừa int. Có thể dùng Integer.compare để so sánh. |
| 8 | <pre>4<br>-1 1 -1 1</pre> | <pre>1 1 -1 -1</pre> | Cùng tần suất, số âm và số dương |
| 9 | <pre>6<br>7 7 7 8 8 9</pre> | <pre>9 8 8 7 7 7</pre> | Input có tần suất giảm dần: phải đảo ngược hoàn toàn |
| 10 | <pre>10<br>1 2 2 3 3 3 4 4 4 4</pre> | <pre>1 2 2 3 3 3 4 4 4 4</pre> | Input đã đúng thứ tự từ trước |
| 11 | <pre>5<br>0 -1000000000 0 -1000000000 5</pre> | <pre>5 0 0 -1000000000 -1000000000</pre> | Số 0 và −10^9 cùng tần suất 2, số 5 tần suất 1 |
| 12 | *Sinh bằng code — xem dưới bảng* | <code>-24 -24 -24 -24 -24 -24 -24 -24 -24 -24  …</code><br>*(dài 330 804 ký tự — xem MD5 dưới bảng)* | Test lớn: 100000 phần tử |
| 13 | *Sinh bằng code — xem dưới bảng* | <code>999996857 999988959 999978878 999969590  …</code><br>*(dài 1 038 588 ký tự — xem MD5 dưới bảng)* | Test lớn: 100000 giá trị khác nhau trong ±10^9 (kết quả là dãy giảm dần) |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(10)
n = 100000
print(n)
print(" ".join(str(random.randint(-50, 50)) for _ in range(n)))
```

**Output test 12**: 1 dòng, 330 804 ký tự; `md5sum output.txt` phải cho `98f85c5579e4dcd4d8e6e29970624ab4`.

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(101)
a = random.sample(range(-10**9, 10**9 + 1), 100000)
print(len(a))
print(*a)
```

**Output test 13**: 1 dòng, 1 038 588 ký tự; `md5sum output.txt` phải cho `38ca68076826ef7974e9b41ea23c5ac8`.

<a id="code-10"></a>

### Tự kiểm tra Bài 10

**13 test** gồm 11 test trực tiếp và 2 test đọc từ `tests/10/`. Dùng mã MD5 của đề cho test 12, test 13. Chạy cả hai ngôn ngữ bằng `python run.py 10`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai10.solve("8\n1 1 2 2 2 3 5 5\n").equals("3 5 5 1 1 2 2 2");
```

```python
assert solve("8\n1 1 2 2 2 3 5 5\n") == "3 5 5 1 1 2 2 2"
```

<details>
<summary><b>Java</b> · src/Bai10.java · hàm solve và 13 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 10. Sắp xếp theo độ phổ biến
public class Bai10 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<Integer, Integer> freq = new HashMap<>();
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            freq.put(x, freq.getOrDefault(x, 0) + 1);
        }
        List<Integer> codes = new ArrayList<>(freq.keySet());
        codes.sort((a, b) -> {
            int cmp = Integer.compare(freq.get(a), freq.get(b));
            if (cmp != 0) return cmp;
            return Integer.compare(b, a);
        });
        StringBuilder out = new StringBuilder();
        for (int x : codes) {
            int count = freq.get(x);
            for (int j = 0; j < count; j++) {
                if (out.length() > 0) out.append(' ');
                out.append(x);
            }
        }
        return out.toString();
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "10", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 10 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "8\n1 1 2 2 2 3 5 5\n", "3 5 5 1 1 2 2 2", "e9b0479495412c7bc41a5b137be84c28");
        passed += check(2, "5\n4 9 1 7 3\n", "9 7 4 3 1", "19cbfe820151590ecfa274f4a9804c1c");
        passed += check(3, "4\n6 6 6 6\n", "6 6 6 6", "9bf6ab3e50b7d93e516157d439c93460");
        passed += check(4, "6\n-1 -1 2 2 -5 -5\n", "2 2 -1 -1 -5 -5", "75da9a737b67dd4e90a68f91099d59b7");
        passed += check(5, "1\n42\n", "42", "50a2fabfdd276f573ff97ace8b11c5f4");
        passed += check(6, "6\n3 1 2 3 2 3\n", "1 2 2 3 3 3", "07a2dd1fcc264b14f8edb20b996120b7");
        passed += check(7, "2\n-1000000000 1000000000\n", "1000000000 -1000000000", "3c249f9fbe34f612e218d323797c3b75");
        passed += check(8, "4\n-1 1 -1 1\n", "1 1 -1 -1", "73554c2a406df5dbcc526dc96fdd13a6");
        passed += check(9, "6\n7 7 7 8 8 9\n", "9 8 8 7 7 7", "595fae131061e4c293135b66215fa142");
        passed += check(10, "10\n1 2 2 3 3 3 4 4 4 4\n", "1 2 2 3 3 3 4 4 4 4", "5aef12e3e7454067c45e22ebd91c58f5");
        passed += check(11, "5\n0 -1000000000 0 -1000000000 5\n", "5 0 0 -1000000000 -1000000000", "ebd060daa7d710c9a1d765bd1178d080");
        if (!small) {
            passed += check(12, large(12), null, "98f85c5579e4dcd4d8e6e29970624ab4");
            passed += check(13, large(13), null, "38ca68076826ef7974e9b41ea23c5ac8");
        }
        int total = small ? 11 : 13;
        if (passed != total) throw new AssertionError("Missing test in Bai10");
        System.out.println("Bai 10 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai10 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai10.py · hàm solve và 13 test</summary>

```python
"""Bài 10. Sắp xếp theo độ phổ biến"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    freq = Counter(map(int, data.split()[1:]))
    codes = sorted(freq, key=lambda x: (freq[x], -x))
    return " ".join(str(x) for x in codes for _ in range(freq[x]))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "10" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 10 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "8\n1 1 2 2 2 3 5 5\n", "3 5 5 1 1 2 2 2", "e9b0479495412c7bc41a5b137be84c28")
    passed += check(2, "5\n4 9 1 7 3\n", "9 7 4 3 1", "19cbfe820151590ecfa274f4a9804c1c")
    passed += check(3, "4\n6 6 6 6\n", "6 6 6 6", "9bf6ab3e50b7d93e516157d439c93460")
    passed += check(4, "6\n-1 -1 2 2 -5 -5\n", "2 2 -1 -1 -5 -5", "75da9a737b67dd4e90a68f91099d59b7")
    passed += check(5, "1\n42\n", "42", "50a2fabfdd276f573ff97ace8b11c5f4")
    passed += check(6, "6\n3 1 2 3 2 3\n", "1 2 2 3 3 3", "07a2dd1fcc264b14f8edb20b996120b7")
    passed += check(7, "2\n-1000000000 1000000000\n", "1000000000 -1000000000", "3c249f9fbe34f612e218d323797c3b75")
    passed += check(8, "4\n-1 1 -1 1\n", "1 1 -1 -1", "73554c2a406df5dbcc526dc96fdd13a6")
    passed += check(9, "6\n7 7 7 8 8 9\n", "9 8 8 7 7 7", "595fae131061e4c293135b66215fa142")
    passed += check(10, "10\n1 2 2 3 3 3 4 4 4 4\n", "1 2 2 3 3 3 4 4 4 4", "5aef12e3e7454067c45e22ebd91c58f5")
    passed += check(11, "5\n0 -1000000000 0 -1000000000 5\n", "5 0 0 -1000000000 -1000000000", "ebd060daa7d710c9a1d765bd1178d080")
    if not small:
        passed += check(12, large(12), None, "98f85c5579e4dcd4d8e6e29970624ab4")
        passed += check(13, large(13), None, "38ca68076826ef7974e9b41ea23c5ac8")
    total = 11 if small else 13
    if passed != total:
        raise AssertionError("Missing test in Bai10")
    print(f"Bai 10 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai10.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 11. Top K món ăn được tìm nhiều nhất

[Hàm trả về và 14 test](#code-11) · [Mục lục](#mục-lục)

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

### Bảng test Bài 11 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>10 3<br>phohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi</pre> | <pre>buncha 3<br>phohanoi 3<br>banhmi 2</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 2<br>xoai cam tao le</pre> | <pre>cam 1<br>le 1</pre> | Hòa số lượt: xếp theo thứ tự từ điển |
| 3 | <pre>5 3<br>a b c a b</pre> | <pre>a 2<br>b 2<br>c 1</pre> | k bằng số từ khác nhau |
| 4 | <pre>1 1<br>covid</pre> | <pre>covid 1</pre> | Chỉ 1 từ, k = 1 |
| 5 | <pre>4 2<br>an anh an anh</pre> | <pre>an 2<br>anh 2</pre> | Từ là tiền tố của từ khác |
| 6 | <pre>6 1<br>mua ban mua ban ban thue</pre> | <pre>ban 3</pre> | Lấy đúng 1 từ phổ biến nhất |
| 7 | <pre>4 2<br>2 10 2 10</pre> | <pre>10 2<br>2 2</pre> | **Bẫy** so sánh như số: theo từ điển "10" đứng trước "2" |
| 8 | <pre>4 2<br>pho 9pho pho 9pho</pre> | <pre>9pho 2<br>pho 2</pre> | Chữ số đứng trước chữ cái theo thứ tự từ điển |
| 9 | <pre>4 1<br>b a b a</pre> | <pre>a 2</pre> | k = 1 khi hạng nhất bị hòa |
| 10 | <pre>6 2<br>c b a c b a</pre> | <pre>a 2<br>b 2</pre> | Hạng k hòa với hạng k + 1: cắt theo từ điển |
| 11 | <pre>5 2<br>113 114 113 115 114</pre> | <pre>113 2<br>114 2</pre> | Từ khóa chỉ gồm chữ số |
| 12 | <pre>3 1<br>bun<br>bun<br>pho</pre> | <pre>bun 2</pre> | Input xuống dòng tùy ý: mỗi từ khóa một dòng |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>tu0 1316<br>tu1 1184<br>tu2 1068<br>tu3 980<br>tu4 951</pre> | Test lớn: 100000 lượt tìm kiếm |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>00001f2a 1<br>0001ahf2 1<br>000230e0 1<br>0002c2i0 1<br>0002cbcj 1</pre> | Test lớn: 100000 từ khác nhau, k = 5 |

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(11)
words = ["tu" + str(i) for i in range(500)]
n = 100000
print(n, 5)
print(" ".join(random.choice(words[:random.randint(1, 500)]) for _ in range(n)))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(111)
w = set()
while len(w) < 100000:
    w.add(''.join(random.choice('abcdefghij0123') for _ in range(8)))
w = sorted(w)
random.shuffle(w)
print(len(w), 5)
print(*w)
```

<a id="code-11"></a>

### Tự kiểm tra Bài 11

**14 test** gồm 12 test trực tiếp và 2 test đọc từ `tests/11/`. Chạy cả hai ngôn ngữ bằng `python run.py 11`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai11.solve("10 3\nphohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi\n").equals("buncha 3\nphohanoi 3\nbanhmi 2");
```

```python
assert solve("10 3\nphohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi\n") == "buncha 3\nphohanoi 3\nbanhmi 2"
```

<details>
<summary><b>Java</b> · src/Bai11.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 11. Top K món ăn được tìm nhiều nhất
public class Bai11 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        Map<String, Integer> freq = new HashMap<>();
        for (int i = 0; i < n; i++) {
            String x = st.nextToken();
            freq.put(x, freq.getOrDefault(x, 0) + 1);
        }
        List<String> names = new ArrayList<>(freq.keySet());
        names.sort((a, b) -> {
            int cmp = Integer.compare(freq.get(b), freq.get(a));
            if (cmp != 0) return cmp;
            return a.compareTo(b);
        });
        StringJoiner out = new StringJoiner("\n");
        for (int i = 0; i < k; i++) {
            String x = names.get(i);
            out.add(x + " " + freq.get(x));
        }
        return out.toString();
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "11", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 11 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "10 3\nphohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi\n", "buncha 3\nphohanoi 3\nbanhmi 2", "1e87e4baa20417532074c849db94ba18");
        passed += check(2, "4 2\nxoai cam tao le\n", "cam 1\nle 1", "45bfcf6397fd7c710d7406a6ba104503");
        passed += check(3, "5 3\na b c a b\n", "a 2\nb 2\nc 1", "9045fa25e4320264c9fa0bd4a73fbf1b");
        passed += check(4, "1 1\ncovid\n", "covid 1", "93de8a165e98c6a4b00db8d6da7e68b2");
        passed += check(5, "4 2\nan anh an anh\n", "an 2\nanh 2", "d02effa69285ee992afa56aac331c0f6");
        passed += check(6, "6 1\nmua ban mua ban ban thue\n", "ban 3", "4af25ea3d9bf742fdd75fa8a1f4bf6f5");
        passed += check(7, "4 2\n2 10 2 10\n", "10 2\n2 2", "78c793c9366d853c2dfcbaebfa4a22a9");
        passed += check(8, "4 2\npho 9pho pho 9pho\n", "9pho 2\npho 2", "5fdc017cce6fbb1b3423f96ab7cb7a5c");
        passed += check(9, "4 1\nb a b a\n", "a 2", "42810f2acd19bc36ec785d125d99e3e0");
        passed += check(10, "6 2\nc b a c b a\n", "a 2\nb 2", "86c050ada1c51caafeb352474f523040");
        passed += check(11, "5 2\n113 114 113 115 114\n", "113 2\n114 2", "06a6a5fa70ee4fd484b53a9b52aba787");
        passed += check(12, "3 1\nbun\nbun\npho\n", "bun 2", "54b3784f29ea29c0e8c06d59f0cce884");
        if (!small) {
            passed += check(13, large(13), "tu0 1316\ntu1 1184\ntu2 1068\ntu3 980\ntu4 951", "4b411ef2c25efadc92d9a4d9e5b4aa0c");
            passed += check(14, large(14), "00001f2a 1\n0001ahf2 1\n000230e0 1\n0002c2i0 1\n0002cbcj 1", "5b32530716ab9fe4588394cbf29ec775");
        }
        int total = small ? 12 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai11");
        System.out.println("Bai 11 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai11 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai11.py · hàm solve và 14 test</summary>

```python
"""Bài 11. Top K món ăn được tìm nhiều nhất"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    words = data.split()
    k = int(words[1])
    freq = Counter(words[2:])
    names = sorted(freq, key=lambda x: (-freq[x], x))
    return "\n".join(f"{x} {freq[x]}" for x in names[:k])


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "11" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 11 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "10 3\nphohanoi buncha phohanoi comtam buncha phohanoi banhmi comtam buncha banhmi\n", "buncha 3\nphohanoi 3\nbanhmi 2", "1e87e4baa20417532074c849db94ba18")
    passed += check(2, "4 2\nxoai cam tao le\n", "cam 1\nle 1", "45bfcf6397fd7c710d7406a6ba104503")
    passed += check(3, "5 3\na b c a b\n", "a 2\nb 2\nc 1", "9045fa25e4320264c9fa0bd4a73fbf1b")
    passed += check(4, "1 1\ncovid\n", "covid 1", "93de8a165e98c6a4b00db8d6da7e68b2")
    passed += check(5, "4 2\nan anh an anh\n", "an 2\nanh 2", "d02effa69285ee992afa56aac331c0f6")
    passed += check(6, "6 1\nmua ban mua ban ban thue\n", "ban 3", "4af25ea3d9bf742fdd75fa8a1f4bf6f5")
    passed += check(7, "4 2\n2 10 2 10\n", "10 2\n2 2", "78c793c9366d853c2dfcbaebfa4a22a9")
    passed += check(8, "4 2\npho 9pho pho 9pho\n", "9pho 2\npho 2", "5fdc017cce6fbb1b3423f96ab7cb7a5c")
    passed += check(9, "4 1\nb a b a\n", "a 2", "42810f2acd19bc36ec785d125d99e3e0")
    passed += check(10, "6 2\nc b a c b a\n", "a 2\nb 2", "86c050ada1c51caafeb352474f523040")
    passed += check(11, "5 2\n113 114 113 115 114\n", "113 2\n114 2", "06a6a5fa70ee4fd484b53a9b52aba787")
    passed += check(12, "3 1\nbun\nbun\npho\n", "bun 2", "54b3784f29ea29c0e8c06d59f0cce884")
    if not small:
        passed += check(13, large(13), "tu0 1316\ntu1 1184\ntu2 1068\ntu3 980\ntu4 951", "4b411ef2c25efadc92d9a4d9e5b4aa0c")
        passed += check(14, large(14), "00001f2a 1\n0001ahf2 1\n000230e0 1\n0002c2i0 1\n0002cbcj 1", "5b32530716ab9fe4588394cbf29ec775")
    total = 12 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai11")
    print(f"Bai 11 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai11.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 12. Nhóm các từ đảo chữ

[Hàm trả về và 15 test](#code-12) · [Mục lục](#mục-lục)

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

### Bảng test Bài 12 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>6<br>eat tea tan ate nat bat</pre> | <pre>3<br>ate eat tea<br>nat tan<br>bat</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4<br>abc bca cab acb</pre> | <pre>1<br>abc acb bca cab</pre> | Mọi từ cùng một nhóm |
| 3 | <pre>3<br>ab cd ef</pre> | <pre>3<br>ab<br>cd<br>ef</pre> | Không có hai từ nào là đảo chữ của nhau |
| 4 | <pre>4<br>ab ba ab xy</pre> | <pre>2<br>ab ab ba<br>xy</pre> | Từ trùng lặp vẫn giữ nguyên |
| 5 | <pre>3<br>aab abb aba</pre> | <pre>2<br>aab aba<br>abb</pre> | Cùng tập chữ cái nhưng khác số lần: khác nhóm |
| 6 | <pre>5<br>a b a c a</pre> | <pre>3<br>a a a<br>b<br>c</pre> | Từ một chữ cái |
| 7 | <pre>4<br>zy yz ab ba</pre> | <pre>2<br>ab ba<br>yz zy</pre> | Hai nhóm cùng kích thước: xếp theo từ đầu tiên |
| 8 | <pre>2<br>abbbbbbbbbbb aaaaaaaaaaab</pre> | <pre>2<br>aaaaaaaaaaab<br>abbbbbbbbbbb</pre> | **Bẫy** khóa nối số đếm không có dấu phân cách ("1"+"11" = "11"+"1") |
| 9 | <pre>2<br>ad bc</pre> | <pre>2<br>ad<br>bc</pre> | **Bẫy** khóa là tổng mã ASCII: "ad" và "bc" |
| 10 | <pre>3<br>abc abc abc</pre> | <pre>1<br>abc abc abc</pre> | Một nhóm gồm toàn từ trùng nhau |
| 11 | <pre>5<br>x y zz zz zz</pre> | <pre>3<br>zz zz zz<br>x<br>y</pre> | Nhóm lớn nhất xuất hiện cuối input |
| 12 | <pre>3<br>ab aabb ba</pre> | <pre>2<br>ab ba<br>aabb</pre> | Cùng tập chữ cái nhưng khác độ dài: khác nhóm |
| 13 | <pre>3<br>tsop pots stop</pre> | <pre>1<br>pots stop tsop</pre> | Trong nhóm sắp theo từ điển, không theo thứ tự xuất hiện |
| 14 | *Sinh bằng code — xem dưới bảng* | <code>35 …</code><br>*(dài 250 003 ký tự — xem MD5 dưới bảng)* | Test lớn: 50000 từ |
| 15 | *Sinh bằng code — xem dưới bảng* | <code>2 …</code><br>*(dài 5 050 002 ký tự — xem MD5 dưới bảng)* | Test lớn: 50000 từ dài 100, chỉ có 2 nhóm |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(12)
n = 50000
print(n)
print(" ".join("".join(random.choice("abcd") for _ in range(4)) for _ in range(n)))
```

**Output test 14**: 36 dòng, 250 003 ký tự; `md5sum output.txt` phải cho `3be48f2c4acfc488b4e9deface550d69`.

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(121)

A = list('a' * 50 + 'b' * 50)
B = list('a' * 51 + 'b' * 49)

out = []
for i in range(50000):
    w = (A if i % 3 else B)[:]
    random.shuffle(w)
    out.append(''.join(w))

print(50000)
print(" ".join(out))
```

**Output test 15**: 3 dòng, 5 050 002 ký tự; `md5sum output.txt` phải cho `78d272a8b4c756de582e8bae01dd5932`.

<a id="code-12"></a>

### Tự kiểm tra Bài 12

**15 test** gồm 13 test trực tiếp và 2 test đọc từ `tests/12/`. Dùng mã MD5 của đề cho test 14, test 15. Chạy cả hai ngôn ngữ bằng `python run.py 12`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai12.solve("6\neat tea tan ate nat bat\n").equals("3\nate eat tea\nnat tan\nbat");
```

```python
assert solve("6\neat tea tan ate nat bat\n") == "3\nate eat tea\nnat tan\nbat"
```

<details>
<summary><b>Java</b> · src/Bai12.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 12. Nhóm các từ đảo chữ
public class Bai12 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    static String keyOf(String s) {
        // Mỗi ô chứa một tần suất từ 0 đến 100.
        char[] freq = new char[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return new String(freq);
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<String, List<String>> map = new HashMap<>();
        for (int i = 0; i < n; i++) {
            String word = st.nextToken();
            String key = keyOf(word);
            List<String> group = map.get(key);
            if (group == null) {
                group = new ArrayList<>();
                map.put(key, group);
            }
            group.add(word);
        }
        List<List<String>> groups = new ArrayList<>(map.values());
        for (List<String> group : groups) Collections.sort(group);
        groups.sort((a, b) -> {
            if (a.size() != b.size()) return Integer.compare(b.size(), a.size());
            return a.get(0).compareTo(b.get(0));
        });
        StringBuilder out = new StringBuilder();
        out.append(groups.size());
        for (List<String> group : groups) {
            out.append('\n').append(String.join(" ", group));
        }
        return out.toString();
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "12", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 12 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "6\neat tea tan ate nat bat\n", "3\nate eat tea\nnat tan\nbat", "ceca6ca8d4c425808f360bb2bb07ad24");
        passed += check(2, "4\nabc bca cab acb\n", "1\nabc acb bca cab", "3be3872415a983538736f718ad42b74d");
        passed += check(3, "3\nab cd ef\n", "3\nab\ncd\nef", "9adefda5b4b1c2dcc4a180f00cb13f86");
        passed += check(4, "4\nab ba ab xy\n", "2\nab ab ba\nxy", "6e3ceac38451fa1491a30a7dff45965e");
        passed += check(5, "3\naab abb aba\n", "2\naab aba\nabb", "7834657d4ba8f5f991faa73489d122dd");
        passed += check(6, "5\na b a c a\n", "3\na a a\nb\nc", "210ae42a1b351dd76682fe28e781490f");
        passed += check(7, "4\nzy yz ab ba\n", "2\nab ba\nyz zy", "bbda8d4204b9e293bb4ce9f54cac58e8");
        passed += check(8, "2\nabbbbbbbbbbb aaaaaaaaaaab\n", "2\naaaaaaaaaaab\nabbbbbbbbbbb", "1e3005af82c512c53692b35c6371698e");
        passed += check(9, "2\nad bc\n", "2\nad\nbc", "612b58ba538956e879bb13dd878b97e5");
        passed += check(10, "3\nabc abc abc\n", "1\nabc abc abc", "9118bc6fd4f32fa241dfd2ee08b205c4");
        passed += check(11, "5\nx y zz zz zz\n", "3\nzz zz zz\nx\ny", "1c7a56791f696d69c73acd0f2c9d5c0b");
        passed += check(12, "3\nab aabb ba\n", "2\nab ba\naabb", "d5c7710a2452fd349c06807ae6cbbaa2");
        passed += check(13, "3\ntsop pots stop\n", "1\npots stop tsop", "8fca074bd7ed8b4377449a50d59c3b1f");
        if (!small) {
            passed += check(14, large(14), null, "3be48f2c4acfc488b4e9deface550d69");
            passed += check(15, large(15), null, "78d272a8b4c756de582e8bae01dd5932");
        }
        int total = small ? 13 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai12");
        System.out.println("Bai 12 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai12 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai12.py · hàm solve và 15 test</summary>

```python
"""Bài 12. Nhóm các từ đảo chữ"""
import sys
from hashlib import md5
from pathlib import Path
from collections import defaultdict


def solve(data):
    groups = defaultdict(list)
    for word in data.split()[1:]:
        key = "".join(sorted(word))
        groups[key].append(word)

    rows = list(groups.values())
    for group in rows:
        group.sort()
    rows.sort(key=lambda g: (-len(g), g[0]))
    lines = [str(len(rows))]
    for group in rows:
        lines.append(" ".join(group))
    return "\n".join(lines)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "12" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 12 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "6\neat tea tan ate nat bat\n", "3\nate eat tea\nnat tan\nbat", "ceca6ca8d4c425808f360bb2bb07ad24")
    passed += check(2, "4\nabc bca cab acb\n", "1\nabc acb bca cab", "3be3872415a983538736f718ad42b74d")
    passed += check(3, "3\nab cd ef\n", "3\nab\ncd\nef", "9adefda5b4b1c2dcc4a180f00cb13f86")
    passed += check(4, "4\nab ba ab xy\n", "2\nab ab ba\nxy", "6e3ceac38451fa1491a30a7dff45965e")
    passed += check(5, "3\naab abb aba\n", "2\naab aba\nabb", "7834657d4ba8f5f991faa73489d122dd")
    passed += check(6, "5\na b a c a\n", "3\na a a\nb\nc", "210ae42a1b351dd76682fe28e781490f")
    passed += check(7, "4\nzy yz ab ba\n", "2\nab ba\nyz zy", "bbda8d4204b9e293bb4ce9f54cac58e8")
    passed += check(8, "2\nabbbbbbbbbbb aaaaaaaaaaab\n", "2\naaaaaaaaaaab\nabbbbbbbbbbb", "1e3005af82c512c53692b35c6371698e")
    passed += check(9, "2\nad bc\n", "2\nad\nbc", "612b58ba538956e879bb13dd878b97e5")
    passed += check(10, "3\nabc abc abc\n", "1\nabc abc abc", "9118bc6fd4f32fa241dfd2ee08b205c4")
    passed += check(11, "5\nx y zz zz zz\n", "3\nzz zz zz\nx\ny", "1c7a56791f696d69c73acd0f2c9d5c0b")
    passed += check(12, "3\nab aabb ba\n", "2\nab ba\naabb", "d5c7710a2452fd349c06807ae6cbbaa2")
    passed += check(13, "3\ntsop pots stop\n", "1\npots stop tsop", "8fca074bd7ed8b4377449a50d59c3b1f")
    if not small:
        passed += check(14, large(14), None, "3be48f2c4acfc488b4e9deface550d69")
        passed += check(15, large(15), None, "78d272a8b4c756de582e8bae01dd5932")
    total = 13 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai12")
    print(f"Bai 12 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai12.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 13. Combo hai món tổng đúng T

[Hàm trả về và 16 test](#code-13) · [Mục lục](#mục-lục)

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

### Bảng test Bài 13 (16 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>7 10<br>3 7 5 5 7 2 5</pre> | <pre>5 2</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 100<br>1 2 3 4</pre> | <pre>0 0</pre> | Không có cặp nào |
| 3 | <pre>5 8<br>4 4 4 4 4</pre> | <pre>10 2</pre> | T = 2x: cặp trong cùng một giá trị |
| 4 | <pre>6 0<br>-3 3 0 0 -3 5</pre> | <pre>3 2</pre> | Có số âm và số 0 |
| 5 | <pre>1 2<br>1</pre> | <pre>0 0</pre> | Chỉ 1 phần tử |
| 6 | <pre>6 9<br>1 1 1 1 8 2</pre> | <pre>4 1</pre> | Một giá trị nhiều, giá trị kia ít |
| 7 | <pre>4 -5<br>-2 -3 -3 -10</pre> | <pre>2 1</pre> | T âm |
| 8 | <pre>5 6<br>3 3 3 1 5</pre> | <pre>4 2</pre> | T = 2x với số lần lẻ: 3 món giá 3 chỉ ghép được 1 combo |
| 9 | <pre>2 1000000000<br>-1000000000 -294967296</pre> | <pre>0 0</pre> | T − a có thể đạt 2·10⁹, vẫn vừa int. Biến đếm số cặp cần long. |
| 10 | <pre>4 0<br>1000000000 -1000000000 1000000000 -1000000000</pre> | <pre>4 2</pre> | Giá trị ±10^9, T = 0 |
| 11 | <pre>4 4<br>1 3 3 3</pre> | <pre>3 1</pre> | Một món ghép được với nhiều món: số combo khác số cặp |
| 12 | <pre>4 0<br>0 0 0 0</pre> | <pre>6 2</pre> | Toàn số 0, T = 0 |
| 13 | <pre>4 5<br>2 2 3 3</pre> | <pre>4 2</pre> | T lẻ: chỉ ghép được hai giá khác nhau (2 với 3) |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>19999900000 100000</pre> | Test lớn: 200000 phần tử giống nhau, T = 2x (kết quả vượt 2^31) |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>19987847 96282</pre> | Test lớn: 200000 phần tử ngẫu nhiên |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>10000000000 100000</pre> | Test lớn: 100000 số 1 và 100000 số −1, T = 0 (kết quả vượt 2^31) |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 6)
print(" ".join(["3"] * n))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(13)
n = 200000
print(n, 1000)
print(" ".join(str(random.randint(0, 1000)) for _ in range(n)))
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(131)
a = [1] * 100000 + [-1] * 100000
random.shuffle(a)
print(len(a), 0)
print(*a)
```

<a id="code-13"></a>

### Tự kiểm tra Bài 13

**16 test** gồm 13 test trực tiếp và 3 test đọc từ `tests/13/`. Chạy cả hai ngôn ngữ bằng `python run.py 13`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai13.solve("7 10\n3 7 5 5 7 2 5\n").equals("5 2");
```

```python
assert solve("7 10\n3 7 5 5 7 2 5\n") == "5 2"
```

<details>
<summary><b>Java</b> · src/Bai13.java · hàm solve và 16 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 13. Combo hai món tổng đúng T
public class Bai13 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), t = nextInt(st);
        Map<Integer, Integer> dem = new HashMap<>();
        long soCap = 0;
        int soCombo = 0;
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            soCap += dem.getOrDefault(t - x, 0);
            dem.put(x, dem.getOrDefault(x, 0) + 1);
        }

        // Chỉ xét x <= y để tránh đếm một combo hai lần.
        for (int x : dem.keySet()) {
            int y = t - x;
            if (x > y) continue;
            int fx = dem.get(x);
            if (x == y) soCombo += fx / 2;
            else soCombo += Math.min(fx, dem.getOrDefault(y, 0));
        }
        return soCap + " " + soCombo;
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "13", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 13 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "7 10\n3 7 5 5 7 2 5\n", "5 2", "4c236c1ce90b9849c77161344f174756");
        passed += check(2, "4 100\n1 2 3 4\n", "0 0", "5928dd99059f0c73963285d86f359fdb");
        passed += check(3, "5 8\n4 4 4 4 4\n", "10 2", "8f5e1a1c14a2ccb09522da3f88af86b8");
        passed += check(4, "6 0\n-3 3 0 0 -3 5\n", "3 2", "19bd110323cc081ce07f704fca310891");
        passed += check(5, "1 2\n1\n", "0 0", "5928dd99059f0c73963285d86f359fdb");
        passed += check(6, "6 9\n1 1 1 1 8 2\n", "4 1", "3e49d46d6c574dc91c9736436eb06d0a");
        passed += check(7, "4 -5\n-2 -3 -3 -10\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347");
        passed += check(8, "5 6\n3 3 3 1 5\n", "4 2", "94453ce5f0961757339d0d0433c32c73");
        passed += check(9, "2 1000000000\n-1000000000 -294967296\n", "0 0", "5928dd99059f0c73963285d86f359fdb");
        passed += check(10, "4 0\n1000000000 -1000000000 1000000000 -1000000000\n", "4 2", "94453ce5f0961757339d0d0433c32c73");
        passed += check(11, "4 4\n1 3 3 3\n", "3 1", "b046aa8a6b3f9ae77a03a3eac73a3e4d");
        passed += check(12, "4 0\n0 0 0 0\n", "6 2", "5956db7f790ac3245d1015b777cc719f");
        passed += check(13, "4 5\n2 2 3 3\n", "4 2", "94453ce5f0961757339d0d0433c32c73");
        if (!small) {
            passed += check(14, large(14), "19999900000 100000", "9c8109d73e76ea9094407c87f10c0a3a");
            passed += check(15, large(15), "19987847 96282", "544945c8634f8561375952e9d8d99124");
            passed += check(16, large(16), "10000000000 100000", "86eba2fc33c476356ead01dba8eab0d2");
        }
        int total = small ? 13 : 16;
        if (passed != total) throw new AssertionError("Missing test in Bai13");
        System.out.println("Bai 13 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai13 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai13.py · hàm solve và 16 test</summary>

```python
"""Bài 13. Combo hai món tổng đúng T"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, t = next(it), next(it)
    freq = {}
    pairs = combos = 0
    for x in it:
        pairs += freq.get(t - x, 0)
        freq[x] = freq.get(x, 0) + 1

    # Mỗi cặp giá trị chỉ tính một lần.
    for x, f in freq.items():
        y = t - x
        if x == y:
            combos += f // 2
        elif x < y:
            combos += min(f, freq.get(y, 0))
    return f"{pairs} {combos}"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "13" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 13 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "7 10\n3 7 5 5 7 2 5\n", "5 2", "4c236c1ce90b9849c77161344f174756")
    passed += check(2, "4 100\n1 2 3 4\n", "0 0", "5928dd99059f0c73963285d86f359fdb")
    passed += check(3, "5 8\n4 4 4 4 4\n", "10 2", "8f5e1a1c14a2ccb09522da3f88af86b8")
    passed += check(4, "6 0\n-3 3 0 0 -3 5\n", "3 2", "19bd110323cc081ce07f704fca310891")
    passed += check(5, "1 2\n1\n", "0 0", "5928dd99059f0c73963285d86f359fdb")
    passed += check(6, "6 9\n1 1 1 1 8 2\n", "4 1", "3e49d46d6c574dc91c9736436eb06d0a")
    passed += check(7, "4 -5\n-2 -3 -3 -10\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347")
    passed += check(8, "5 6\n3 3 3 1 5\n", "4 2", "94453ce5f0961757339d0d0433c32c73")
    passed += check(9, "2 1000000000\n-1000000000 -294967296\n", "0 0", "5928dd99059f0c73963285d86f359fdb")
    passed += check(10, "4 0\n1000000000 -1000000000 1000000000 -1000000000\n", "4 2", "94453ce5f0961757339d0d0433c32c73")
    passed += check(11, "4 4\n1 3 3 3\n", "3 1", "b046aa8a6b3f9ae77a03a3eac73a3e4d")
    passed += check(12, "4 0\n0 0 0 0\n", "6 2", "5956db7f790ac3245d1015b777cc719f")
    passed += check(13, "4 5\n2 2 3 3\n", "4 2", "94453ce5f0961757339d0d0433c32c73")
    if not small:
        passed += check(14, large(14), "19999900000 100000", "9c8109d73e76ea9094407c87f10c0a3a")
        passed += check(15, large(15), "19987847 96282", "544945c8634f8561375952e9d8d99124")
        passed += check(16, large(16), "10000000000 100000", "86eba2fc33c476356ead01dba8eab0d2")
    total = 13 if small else 16
    if passed != total:
        raise AssertionError("Missing test in Bai13")
    print(f"Bai 13 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai13.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 14. Cặp bài hát tổng chia hết cho k

[Hàm trả về và 15 test](#code-14) · [Mục lục](#mục-lục)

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

### Bảng test Bài 14 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>5 60<br>30 20 150 100 40</pre> | <pre>3</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 1<br>5 7 9 11</pre> | <pre>6</pre> | k = 1: mọi cặp đều thỏa |
| 3 | <pre>4 5<br>10 5 0 15</pre> | <pre>6</pre> | Số dư bằng 0 |
| 4 | <pre>5 10<br>5 15 25 3 7</pre> | <pre>4</pre> | k chẵn: số dư k/2 ghép với chính nó |
| 5 | <pre>4 7<br>-3 3 -10 10</pre> | <pre>4</pre> | Số âm (số dư phải không âm) |
| 6 | <pre>3 100<br>1 2 3</pre> | <pre>0</pre> | Không có cặp nào |
| 7 | <pre>1 3<br>3</pre> | <pre>0</pre> | Chỉ 1 phần tử |
| 8 | <pre>4 4<br>-2 2 6 -6</pre> | <pre>6</pre> | Số âm có số dư k/2 = 2 (mod 4) |
| 9 | <pre>3 100000<br>99999 1 50000</pre> | <pre>1</pre> | k lớn nhất 10^5 |
| 10 | <pre>3 3<br>3 6 9</pre> | <pre>3</pre> | Mọi số đều chia hết cho k |
| 11 | <pre>5 2<br>1 2 3 4 5</pre> | <pre>4</pre> | k = 2: chẵn ghép chẵn, lẻ ghép lẻ |
| 12 | <pre>4 7<br>1000000000 -1000000000 999999999 -999999999</pre> | <pre>2</pre> | Giá trị ±10^9 |
| 13 | <pre>2 3<br>1000000000 1000000000</pre> | <pre>0</pre> | Tổng lớn nhất là 2·10⁹, vẫn vừa int. Biến đếm số cặp cần long. |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>333331813</pre> | Test lớn: 200000 phần tử, k = 60 |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>19999900000</pre> | Test lớn: 200000 số đều chia hết cho k (kết quả vượt 2^31) |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(14)
n = 200000
print(n, 60)
print(" ".join(str(random.randint(-10**9, 10**9)) for _ in range(n)))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(141)
k = 99991
n = 200000
print(n, k)
print(*(k * random.randint(-10000, 10000) for _ in range(n)))
```

<a id="code-14"></a>

### Tự kiểm tra Bài 14

**15 test** gồm 13 test trực tiếp và 2 test đọc từ `tests/14/`. Chạy cả hai ngôn ngữ bằng `python run.py 14`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai14.solve("5 60\n30 20 150 100 40\n").equals("3");
```

```python
assert solve("5 60\n30 20 150 100 40\n") == "3"
```

<details>
<summary><b>Java</b> · src/Bai14.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 14. Cặp bài hát tổng chia hết cho k
public class Bai14 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        int[] freq = new int[k];
        long pairs = 0;
        for (int i = 0; i < n; i++) {
            int r = Math.floorMod(nextInt(st), k);
            pairs += freq[(k - r) % k];
            freq[r]++;
        }
        return String.valueOf(pairs);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "14", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 14 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "5 60\n30 20 150 100 40\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(2, "4 1\n5 7 9 11\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(3, "4 5\n10 5 0 15\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(4, "5 10\n5 15 25 3 7\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(5, "4 7\n-3 3 -10 10\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(6, "3 100\n1 2 3\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(7, "1 3\n3\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(8, "4 4\n-2 2 6 -6\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(9, "3 100000\n99999 1 50000\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(10, "3 3\n3 6 9\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(11, "5 2\n1 2 3 4 5\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(12, "4 7\n1000000000 -1000000000 999999999 -999999999\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(13, "2 3\n1000000000 1000000000\n", "0", "897316929176464ebc9ad085f31e7284");
        if (!small) {
            passed += check(14, large(14), "333331813", "2a0ef5eb6d5957b8b28e92a338a9ec86");
            passed += check(15, large(15), "19999900000", "707dca4f5d4efc48e2c6b08d1a41932b");
        }
        int total = small ? 13 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai14");
        System.out.println("Bai 14 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai14 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai14.py · hàm solve và 15 test</summary>

```python
"""Bài 14. Cặp bài hát tổng chia hết cho k"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    freq = [0] * k
    pairs = 0
    for x in it:
        r = x % k
        pairs += freq[(-r) % k]
        freq[r] += 1
    return str(pairs)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "14" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 14 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "5 60\n30 20 150 100 40\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(2, "4 1\n5 7 9 11\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(3, "4 5\n10 5 0 15\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(4, "5 10\n5 15 25 3 7\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(5, "4 7\n-3 3 -10 10\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(6, "3 100\n1 2 3\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(7, "1 3\n3\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(8, "4 4\n-2 2 6 -6\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(9, "3 100000\n99999 1 50000\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(10, "3 3\n3 6 9\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(11, "5 2\n1 2 3 4 5\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(12, "4 7\n1000000000 -1000000000 999999999 -999999999\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(13, "2 3\n1000000000 1000000000\n", "0", "897316929176464ebc9ad085f31e7284")
    if not small:
        passed += check(14, large(14), "333331813", "2a0ef5eb6d5957b8b28e92a338a9ec86")
        passed += check(15, large(15), "19999900000", "707dca4f5d4efc48e2c6b08d1a41932b")
    total = 13 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai14")
    print(f"Bai 14 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai14.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 15. Ảnh cùng tỉ lệ

[Hàm trả về và 15 test](#code-15) · [Mục lục](#mục-lục)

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

### Bảng test Bài 15 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>5<br>4 8<br>3 6<br>10 20<br>15 30<br>2 3</pre> | <pre>6</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>3<br>1 2<br>2 3<br>3 4</pre> | <pre>0</pre> | Không có cặp nào |
| 3 | <pre>4<br>5 5<br>1 1<br>7 7<br>100 100</pre> | <pre>6</pre> | Hình vuông đều cùng tỉ lệ 1:1 |
| 4 | <pre>2<br>2 1<br>1 2</pre> | <pre>0</pre> | Tỉ lệ w:h khác h:w |
| 5 | <pre>2<br>999999999 1000000000<br>999999998 999999999</pre> | <pre>0</pre> | **Bẫy** số thực: 999999999/1000000000 và 999999998/999999999 rất gần nhau |
| 6 | <pre>2<br>1000000000 999999999<br>2000000000 1999999998</pre> | <pre>1</pre> | Cùng tỉ lệ với số lớn |
| 7 | <pre>1<br>3 7</pre> | <pre>0</pre> | Chỉ 1 hình |
| 8 | <pre>2<br>1 21<br>12 1</pre> | <pre>0</pre> | **Bẫy** khóa nối chuỗi không phân cách: 1:21 và 12:1 đều thành "121" |
| 9 | <pre>2<br>641 1<br>1 6700417</pre> | <pre>0</pre> | **Bẫy** nhân chéo bằng int: 641·6700417 = 2^32 + 1 tràn thành 1 |
| 10 | <pre>3<br>2000000000 2000000000<br>1 1<br>1999999999 1999999999</pre> | <pre>3</pre> | Cạnh lớn nhất 2·10^9, cùng tỉ lệ 1:1 |
| 11 | <pre>4<br>6 4<br>3 2<br>9 6<br>300 200</pre> | <pre>6</pre> | Bốn cách viết của tỉ lệ 3:2 |
| 12 | <pre>4<br>3 5<br>3 5<br>3 5<br>3 5</pre> | <pre>6</pre> | Nhiều tấm ảnh giống hệt nhau |
| 13 | <pre>3<br>1 2000000000<br>1 1<br>1 2000000000</pre> | <pre>1</pre> | Ảnh rất dẹt 1 × 2·10^9 |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>333093690</pre> | Test lớn: 100000 hình |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>4999950000</pre> | Test lớn: 100000 ảnh cùng tỉ lệ 3:7 (kết quả vượt 2^31) |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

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

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(151)
n = 100000
print(n)
for _ in range(n):
    t = random.randint(1, 285714285)
    print(3 * t, 7 * t)
```

<a id="code-15"></a>

### Tự kiểm tra Bài 15

**15 test** gồm 13 test trực tiếp và 2 test đọc từ `tests/15/`. Chạy cả hai ngôn ngữ bằng `python run.py 15`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai15.solve("5\n4 8\n3 6\n10 20\n15 30\n2 3\n").equals("6");
```

```python
assert solve("5\n4 8\n3 6\n10 20\n15 30\n2 3\n") == "6"
```

<details>
<summary><b>Java</b> · src/Bai15.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 15. Ảnh cùng tỉ lệ
public class Bai15 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    static int gcd(int a, int b) {
        while (b != 0) {
            int r = a % b;
            a = b;
            b = r;
        }
        return a;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<String, Integer> freq = new HashMap<>();
        long pairs = 0;
        for (int i = 0; i < n; i++) {
            int w = nextInt(st), h = nextInt(st);
            int d = gcd(w, h);
            String key = (w / d) + "/" + (h / d);
            int count = freq.getOrDefault(key, 0);
            pairs += count;
            freq.put(key, count + 1);
        }
        return String.valueOf(pairs);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "15", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 15 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "5\n4 8\n3 6\n10 20\n15 30\n2 3\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(2, "3\n1 2\n2 3\n3 4\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "4\n5 5\n1 1\n7 7\n100 100\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(4, "2\n2 1\n1 2\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "2\n999999999 1000000000\n999999998 999999999\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(6, "2\n1000000000 999999999\n2000000000 1999999998\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(7, "1\n3 7\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(8, "2\n1 21\n12 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(9, "2\n641 1\n1 6700417\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(10, "3\n2000000000 2000000000\n1 1\n1999999999 1999999999\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(11, "4\n6 4\n3 2\n9 6\n300 200\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(12, "4\n3 5\n3 5\n3 5\n3 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(13, "3\n1 2000000000\n1 1\n1 2000000000\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        if (!small) {
            passed += check(14, large(14), "333093690", "f89f7d61c670f34a779b2ffb7c56a10d");
            passed += check(15, large(15), "4999950000", "0f90e80386ce3c76b294cd8f9e538728");
        }
        int total = small ? 13 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai15");
        System.out.println("Bai 15 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai15 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai15.py · hàm solve và 15 test</summary>

```python
"""Bài 15. Ảnh cùng tỉ lệ"""
import sys
from hashlib import md5
from pathlib import Path
from math import gcd


def solve(data):
    it = map(int, data.split())
    n = next(it)
    freq = {}
    pairs = 0
    for _ in range(n):
        w, h = next(it), next(it)
        d = gcd(w, h)
        key = (w // d, h // d)
        count = freq.get(key, 0)
        pairs += count
        freq[key] = count + 1
    return str(pairs)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "15" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 15 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "5\n4 8\n3 6\n10 20\n15 30\n2 3\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(2, "3\n1 2\n2 3\n3 4\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "4\n5 5\n1 1\n7 7\n100 100\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(4, "2\n2 1\n1 2\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "2\n999999999 1000000000\n999999998 999999999\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(6, "2\n1000000000 999999999\n2000000000 1999999998\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(7, "1\n3 7\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(8, "2\n1 21\n12 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(9, "2\n641 1\n1 6700417\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(10, "3\n2000000000 2000000000\n1 1\n1999999999 1999999999\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(11, "4\n6 4\n3 2\n9 6\n300 200\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(12, "4\n3 5\n3 5\n3 5\n3 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(13, "3\n1 2000000000\n1 1\n1 2000000000\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    if not small:
        passed += check(14, large(14), "333093690", "f89f7d61c670f34a779b2ffb7c56a10d")
        passed += check(15, large(15), "4999950000", "0f90e80386ce3c76b294cd8f9e538728")
    total = 13 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai15")
    print(f"Bai 15 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai15.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 16. Hai chuỗi gần nhau

[Hàm trả về và 15 test](#code-16) · [Mục lục](#mục-lục)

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

### Bảng test Bài 16 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>3<br>abc bca<br>cabbba abbccc<br>aab bbc</pre> | <pre>CO<br>CO<br>KHONG</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>1<br>ab abc</pre> | <pre>KHONG</pre> | Khác độ dài |
| 3 | <pre>1<br>aab ccd</pre> | <pre>KHONG</pre> | Cùng phổ tần suất nhưng khác tập ký tự |
| 4 | <pre>1<br>aaab abbb</pre> | <pre>CO</pre> | Cùng tập ký tự nhưng khác phổ tần suất |
| 5 | <pre>1<br>abcd dcba</pre> | <pre>CO</pre> | Chỉ khác thứ tự (một phép đổi chỗ là đủ) |
| 6 | <pre>2<br>a a<br>a b</pre> | <pre>CO<br>KHONG</pre> | Hai chuỗi 1 ký tự |
| 7 | <pre>1<br>aaabbcd dddccba</pre> | <pre>CO</pre> | Cần đổi tên ký tự nhiều lần |
| 8 | <pre>1<br>abccdddeee abbccddeee</pre> | <pre>KHONG</pre> | **Bẫy** so tập tần suất (set) thay vì đa tập: {1,1,2,3,3} và {1,2,2,2,3} |
| 9 | <pre>1<br>aaaa bbbb</pre> | <pre>KHONG</pre> | Không đổi được sang chữ chưa có trong chuỗi |
| 10 | <pre>1<br>abcdefghijklmnopqrstuvwxyz zyxwvutsrqponmlkjihgfedcba</pre> | <pre>CO</pre> | Đủ 26 chữ cái, chỉ khác thứ tự |
| 11 | <pre>1<br>aabbbcccc bbcccaaaa</pre> | <pre>CO</pre> | Đổi tên vòng tròn a → b → c → a |
| 12 | <pre>2<br>abc abd<br>ab ba</pre> | <pre>KHONG<br>CO</pre> | Hai cặp liên tiếp: cặp đầu KHONG, cặp sau CO |
| 13 | <pre>1<br>aabbcc<br>ccbbaa</pre> | <pre>CO</pre> | Input xuống dòng tùy ý: a và b trên hai dòng |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>CO</pre> | Test lớn: chuỗi 100000 ký tự |
| 15 | *Sinh bằng code — xem dưới bảng* | <code>KHONG …</code><br>*(dài 504 ký tự — xem MD5 dưới bảng)* | Test lớn: 100 cặp ngẫu nhiên |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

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

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(161)
print(100)
for _ in range(100):
    n = random.randint(1, 8)
    a = ''.join(random.choice('abcd') for _ in range(n))
    m = {c: d for c, d in zip('abcd', random.sample('abcd', 4))}
    b = [m[c] for c in a]
    random.shuffle(b)
    if random.random() < 0.4:
        b[random.randrange(n)] = random.choice('abcde')
    print(a, ''.join(b))
```

**Output test 15**: 100 dòng, 504 ký tự; `md5sum output.txt` phải cho `1d237d8ce3879f65904c0d2b6c6e2d3a`.

<a id="code-16"></a>

### Tự kiểm tra Bài 16

**15 test** gồm 13 test trực tiếp và 2 test đọc từ `tests/16/`. Dùng mã MD5 của đề cho test 15. Chạy cả hai ngôn ngữ bằng `python run.py 16`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai16.solve("3\nabc bca\ncabbba abbccc\naab bbc\n").equals("CO\nCO\nKHONG");
```

```python
assert solve("3\nabc bca\ncabbba abbccc\naab bbc\n") == "CO\nCO\nKHONG"
```

<details>
<summary><b>Java</b> · src/Bai16.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 16. Hai chuỗi gần nhau
public class Bai16 {
    static int[] countLetters(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return freq;
    }

    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int t = nextInt(st);
        StringJoiner out = new StringJoiner("\n");
        for (int i = 0; i < t; i++) {
            int[] a = countLetters(st.nextToken());
            int[] b = countLetters(st.nextToken());
            boolean same = true;
            for (int j = 0; j < 26; j++) {
                if ((a[j] == 0) != (b[j] == 0)) same = false;
            }
            Arrays.sort(a);
            Arrays.sort(b);
            out.add(same && Arrays.equals(a, b) ? "CO" : "KHONG");
        }
        return out.toString();
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "16", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 16 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "3\nabc bca\ncabbba abbccc\naab bbc\n", "CO\nCO\nKHONG", "2e9e37846907445441deba8061576f1c");
        passed += check(2, "1\nab abc\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(3, "1\naab ccd\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(4, "1\naaab abbb\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(5, "1\nabcd dcba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(6, "2\na a\na b\n", "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37");
        passed += check(7, "1\naaabbcd dddccba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(8, "1\nabccdddeee abbccddeee\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(9, "1\naaaa bbbb\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc");
        passed += check(10, "1\nabcdefghijklmnopqrstuvwxyz zyxwvutsrqponmlkjihgfedcba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(11, "1\naabbbcccc bbcccaaaa\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        passed += check(12, "2\nabc abd\nab ba\n", "KHONG\nCO", "61a5c5dd90c0f27960bd128f4f8ae7ad");
        passed += check(13, "1\naabbcc\nccbbaa\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
        if (!small) {
            passed += check(14, large(14), "CO", "7942a7ec45f66ea9f1bea5abca22ea17");
            passed += check(15, large(15), null, "1d237d8ce3879f65904c0d2b6c6e2d3a");
        }
        int total = small ? 13 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai16");
        System.out.println("Bai 16 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai16 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai16.py · hàm solve và 15 test</summary>

```python
"""Bài 16. Hai chuỗi gần nhau"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    it = iter(data.split())
    t = int(next(it))
    lines = []
    for _ in range(t):
        a, b = Counter(next(it)), Counter(next(it))
        same = a.keys() == b.keys() and sorted(a.values()) == sorted(b.values())
        lines.append("CO" if same else "KHONG")
    return "\n".join(lines)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "16" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 16 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "3\nabc bca\ncabbba abbccc\naab bbc\n", "CO\nCO\nKHONG", "2e9e37846907445441deba8061576f1c")
    passed += check(2, "1\nab abc\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(3, "1\naab ccd\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(4, "1\naaab abbb\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(5, "1\nabcd dcba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(6, "2\na a\na b\n", "CO\nKHONG", "4c7eb5e819454bb8afd5308025a87c37")
    passed += check(7, "1\naaabbcd dddccba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(8, "1\nabccdddeee abbccddeee\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(9, "1\naaaa bbbb\n", "KHONG", "87e7186e58675b3c3e31264b5f9274fc")
    passed += check(10, "1\nabcdefghijklmnopqrstuvwxyz zyxwvutsrqponmlkjihgfedcba\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(11, "1\naabbbcccc bbcccaaaa\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    passed += check(12, "2\nabc abd\nab ba\n", "KHONG\nCO", "61a5c5dd90c0f27960bd128f4f8ae7ad")
    passed += check(13, "1\naabbcc\nccbbaa\n", "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
    if not small:
        passed += check(14, large(14), "CO", "7942a7ec45f66ea9f1bea5abca22ea17")
        passed += check(15, large(15), None, "1d237d8ce3879f65904c0d2b6c6e2d3a")
    total = 13 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai16")
    print(f"Bai 16 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai16.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 17. Số bước để thành đảo chữ

[Hàm trả về và 14 test](#code-17) · [Mục lục](#mục-lục)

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

### Bảng test Bài 17 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>leetcode practice</pre> | <pre>5</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>listen silent</pre> | <pre>0</pre> | Đã là đảo chữ: 0 bước |
| 3 | <pre>aaaa bbbb</pre> | <pre>4</pre> | Không có chữ nào chung: sửa toàn bộ |
| 4 | <pre>x x</pre> | <pre>0</pre> | 1 ký tự giống nhau |
| 5 | <pre>x y</pre> | <pre>1</pre> | 1 ký tự khác nhau |
| 6 | <pre>aabbb aaabb</pre> | <pre>1</pre> | Cùng tập chữ, khác số lần |
| 7 | <pre>ab cd</pre> | <pre>2</pre> | **Bẫy** cộng cả phần thừa lẫn phần thiếu (ra gấp đôi đáp án) |
| 8 | <pre>abcdefghij abcdefghiz</pre> | <pre>1</pre> | Chỉ khác một chữ |
| 9 | <pre>aaab bbba</pre> | <pre>2</pre> | s nhiều 'a', t nhiều 'b' |
| 10 | <pre>abcdefghijklmnopqrstuvwxyz zyxwvutsrqponmlkjihgfedcba</pre> | <pre>0</pre> | Đủ 26 chữ cái, t là hoán vị của s |
| 11 | <pre>anagram<br>mangaar</pre> | <pre>0</pre> | Input xuống dòng tùy ý: s và t trên hai dòng |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>40251</pre> | Test lớn: 100000 ký tự |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>100000</pre> | Test lớn: s toàn 'a', t toàn 'b' (100000 ký tự) |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>0</pre> | Test lớn: t là hoán vị của s |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(17)
n = 100000
print("".join(random.choice("abcde") for _ in range(n)), "".join(random.choice("cdefg") for _ in range(n)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
print('a' * 100000, 'b' * 100000)
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(171)
s = [random.choice('abcxyz') for _ in range(100000)]
t = s[:]
random.shuffle(t)
print(''.join(s), ''.join(t))
```

<a id="code-17"></a>

### Tự kiểm tra Bài 17

**14 test** gồm 11 test trực tiếp và 3 test đọc từ `tests/17/`. Chạy cả hai ngôn ngữ bằng `python run.py 17`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai17.solve("leetcode practice\n").equals("5");
```

```python
assert solve("leetcode practice\n") == "5"
```

<details>
<summary><b>Java</b> · src/Bai17.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 17. Số bước để thành đảo chữ
public class Bai17 {
    static int[] countLetters(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return freq;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int[] a = countLetters(st.nextToken());
        int[] b = countLetters(st.nextToken());
        int missing = 0;
        for (int i = 0; i < 26; i++) {
            if (a[i] > b[i]) missing += a[i] - b[i];
        }
        return String.valueOf(missing);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "17", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 17 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "leetcode practice\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(2, "listen silent\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "aaaa bbbb\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(4, "x x\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "x y\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(6, "aabbb aaabb\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(7, "ab cd\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(8, "abcdefghij abcdefghiz\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(9, "aaab bbba\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(10, "abcdefghijklmnopqrstuvwxyz zyxwvutsrqponmlkjihgfedcba\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(11, "anagram\nmangaar\n", "0", "897316929176464ebc9ad085f31e7284");
        if (!small) {
            passed += check(12, large(12), "40251", "c9abe626c4147c1a4f6c855b5159a5c4");
            passed += check(13, large(13), "100000", "63a98316f78c5127e702db8fbea612a6");
            passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284");
        }
        int total = small ? 11 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai17");
        System.out.println("Bai 17 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai17 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai17.py · hàm solve và 14 test</summary>

```python
"""Bài 17. Số bước để thành đảo chữ"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    s, t = data.split()
    missing = Counter(s) - Counter(t)
    return str(sum(missing.values()))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "17" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 17 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "leetcode practice\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(2, "listen silent\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "aaaa bbbb\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(4, "x x\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "x y\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(6, "aabbb aaabb\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(7, "ab cd\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(8, "abcdefghij abcdefghiz\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(9, "aaab bbba\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(10, "abcdefghijklmnopqrstuvwxyz zyxwvutsrqponmlkjihgfedcba\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(11, "anagram\nmangaar\n", "0", "897316929176464ebc9ad085f31e7284")
    if not small:
        passed += check(12, large(12), "40251", "c9abe626c4147c1a4f6c855b5159a5c4")
        passed += check(13, large(13), "100000", "63a98316f78c5127e702db8fbea612a6")
        passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284")
    total = 11 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai17")
    print(f"Bai 17 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai17.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 18. Đếm cặp xấu

[Hàm trả về và 13 test](#code-18) · [Mục lục](#mục-lục)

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

### Bảng test Bài 18 (13 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>4<br>4 1 3 3</pre> | <pre>5</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>5<br>3 4 5 6 7</pre> | <pre>0</pre> | Cấp số cộng công sai 1: không có cặp xấu |
| 3 | <pre>4<br>5 5 5 5</pre> | <pre>6</pre> | Mọi phần tử bằng nhau: mọi cặp đều xấu |
| 4 | <pre>1<br>10</pre> | <pre>0</pre> | Chỉ 1 phần tử |
| 5 | <pre>4<br>-2 -1 5 1</pre> | <pre>3</pre> | Số âm |
| 6 | <pre>2<br>1 2</pre> | <pre>0</pre> | Hai phần tử |
| 7 | <pre>4<br>4 3 2 1</pre> | <pre>6</pre> | **Bẫy** tách biến sai dấu (aᵢ + i): dãy giảm dần, mọi cặp đều xấu |
| 8 | <pre>3<br>-1 0 1</pre> | <pre>0</pre> | Cấp số cộng công sai 1 bắt đầu từ số âm |
| 9 | <pre>5<br>1 2 3 10 11</pre> | <pre>6</pre> | Hai nhóm khóa aᵢ − i khác nhau |
| 10 | <pre>3<br>-1000000000 1000000000 -999999998</pre> | <pre>2</pre> | Giá trị ±10^9 |
| 11 | *Sinh bằng code — xem dưới bảng* | <pre>14999851580</pre> | Test lớn: 200000 phần tử (kết quả vượt 2^31) |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>0</pre> | Test lớn: cấp số cộng công sai 1 (200000 phần tử) → 0 |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>19999900000</pre> | Test lớn: 200000 số đều bằng −10^9 (kết quả vượt 2^31) |

**Code sinh input test 11** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(18)
n = 200000
print(n)
print(" ".join(str(i + random.randint(0, 3)) for i in range(n)))
```

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*range(-100000, -100000 + n))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*([-10**9] * n))
```

<a id="code-18"></a>

### Tự kiểm tra Bài 18

**13 test** gồm 10 test trực tiếp và 3 test đọc từ `tests/18/`. Chạy cả hai ngôn ngữ bằng `python run.py 18`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai18.solve("4\n4 1 3 3\n").equals("5");
```

```python
assert solve("4\n4 1 3 3\n") == "5"
```

<details>
<summary><b>Java</b> · src/Bai18.java · hàm solve và 13 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 18. Đếm cặp xấu
public class Bai18 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<Integer, Integer> freq = new HashMap<>();
        long bad = 0;
        for (int i = 0; i < n; i++) {
            int key = nextInt(st) - i;
            int good = freq.getOrDefault(key, 0);
            bad += i - good;
            freq.put(key, good + 1);
        }
        return String.valueOf(bad);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "18", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 18 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "4\n4 1 3 3\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(2, "5\n3 4 5 6 7\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "4\n5 5 5 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(4, "1\n10\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "4\n-2 -1 5 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(6, "2\n1 2\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(7, "4\n4 3 2 1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(8, "3\n-1 0 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(9, "5\n1 2 3 10 11\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(10, "3\n-1000000000 1000000000 -999999998\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        if (!small) {
            passed += check(11, large(11), "14999851580", "35ef8f8699cd031816cd2a52cd6f33ff");
            passed += check(12, large(12), "0", "897316929176464ebc9ad085f31e7284");
            passed += check(13, large(13), "19999900000", "707dca4f5d4efc48e2c6b08d1a41932b");
        }
        int total = small ? 10 : 13;
        if (passed != total) throw new AssertionError("Missing test in Bai18");
        System.out.println("Bai 18 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai18 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai18.py · hàm solve và 13 test</summary>

```python
"""Bài 18. Đếm cặp xấu"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    freq = {}
    bad = 0
    for i, x in enumerate(map(int, data.split()[1:])):
        key = x - i
        good = freq.get(key, 0)
        bad += i - good
        freq[key] = good + 1
    return str(bad)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "18" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 18 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "4\n4 1 3 3\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(2, "5\n3 4 5 6 7\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "4\n5 5 5 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(4, "1\n10\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "4\n-2 -1 5 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(6, "2\n1 2\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(7, "4\n4 3 2 1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(8, "3\n-1 0 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(9, "5\n1 2 3 10 11\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(10, "3\n-1000000000 1000000000 -999999998\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    if not small:
        passed += check(11, large(11), "14999851580", "35ef8f8699cd031816cd2a52cd6f33ff")
        passed += check(12, large(12), "0", "897316929176464ebc9ad085f31e7284")
        passed += check(13, large(13), "19999900000", "707dca4f5d4efc48e2c6b08d1a41932b")
    total = 10 if small else 13
    if passed != total:
        raise AssertionError("Missing test in Bai18")
    print(f"Bai 18 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai18.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 19. Cặp đẹp với số đảo ngược

[Hàm trả về và 13 test](#code-19) · [Mục lục](#mục-lục)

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

### Bảng test Bài 19 (13 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>4<br>42 11 1 97</pre> | <pre>2</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4<br>121 7 1331 0</pre> | <pre>6</pre> | Số đối xứng (palindrome) luôn ghép được với nhau |
| 3 | <pre>3<br>120 21 10</pre> | <pre>1</pre> | Số có chữ số 0 ở cuối: đảo ngược mất số 0 |
| 4 | <pre>3<br>12 34 56</pre> | <pre>3</pre> | Không có cặp nào |
| 5 | <pre>1<br>5</pre> | <pre>0</pre> | Chỉ 1 số |
| 6 | <pre>2<br>1000000000 1</pre> | <pre>0</pre> | Số lớn nhất (10^9) |
| 7 | <pre>2<br>0 0</pre> | <pre>1</pre> | rev(0) = 0: hai số 0 |
| 8 | <pre>2<br>10 21</pre> | <pre>1</pre> | Số có 0 ở cuối ghép với số không có: 10 − 1 = 21 − 12 = 9 |
| 9 | <pre>3<br>13 24 35</pre> | <pre>3</pre> | Ba số khác nhau cùng khóa −18 |
| 10 | <pre>2<br>12 21</pre> | <pre>0</pre> | Khóa đối nhau (−9 và 9) không ghép được |
| 11 | <pre>2<br>1000000000 1000000000</pre> | <pre>1</pre> | Hai số 10^9 |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>999899867</pre> | Test lớn: 200000 số đối xứng 1 chữ số (cần lấy modulo) |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>999899867</pre> | Test lớn: 200000 số giống hệt nhau (C(n, 2) phải lấy modulo) |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(" ".join(str(i % 10) for i in range(n)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*([123456789] * n))
```

<a id="code-19"></a>

### Tự kiểm tra Bài 19

**13 test** gồm 11 test trực tiếp và 2 test đọc từ `tests/19/`. Chạy cả hai ngôn ngữ bằng `python run.py 19`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai19.solve("4\n42 11 1 97\n").equals("2");
```

```python
assert solve("4\n42 11 1 97\n") == "2"
```

<details>
<summary><b>Java</b> · src/Bai19.java · hàm solve và 13 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 19. Cặp đẹp với số đảo ngược
public class Bai19 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    static int reverse(int x) {
        int rev = 0;
        while (x > 0) {
            rev = rev * 10 + x % 10;
            x /= 10;
        }
        return rev;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<Integer, Integer> freq = new HashMap<>();
        long pairs = 0;
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            int key = x - reverse(x);
            int count = freq.getOrDefault(key, 0);
            pairs += count;
            freq.put(key, count + 1);
        }
        return String.valueOf(pairs % 1_000_000_007);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "19", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 19 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "4\n42 11 1 97\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(2, "4\n121 7 1331 0\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(3, "3\n120 21 10\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(4, "3\n12 34 56\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(5, "1\n5\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(6, "2\n1000000000 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(7, "2\n0 0\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(8, "2\n10 21\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(9, "3\n13 24 35\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(10, "2\n12 21\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(11, "2\n1000000000 1000000000\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        if (!small) {
            passed += check(12, large(12), "999899867", "73633141d68f454d118ae596921da8ce");
            passed += check(13, large(13), "999899867", "73633141d68f454d118ae596921da8ce");
        }
        int total = small ? 11 : 13;
        if (passed != total) throw new AssertionError("Missing test in Bai19");
        System.out.println("Bai 19 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai19 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai19.py · hàm solve và 13 test</summary>

```python
"""Bài 19. Cặp đẹp với số đảo ngược"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    freq = {}
    pairs = 0
    for x in map(int, data.split()[1:]):
        key = x - int(str(x)[::-1])
        count = freq.get(key, 0)
        pairs += count
        freq[key] = count + 1
    return str(pairs % 1_000_000_007)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "19" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 19 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "4\n42 11 1 97\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(2, "4\n121 7 1331 0\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(3, "3\n120 21 10\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(4, "3\n12 34 56\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(5, "1\n5\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(6, "2\n1000000000 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(7, "2\n0 0\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(8, "2\n10 21\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(9, "3\n13 24 35\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(10, "2\n12 21\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(11, "2\n1000000000 1000000000\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    if not small:
        passed += check(12, large(12), "999899867", "73633141d68f454d118ae596921da8ce")
        passed += check(13, large(13), "999899867", "73633141d68f454d118ae596921da8ce")
    total = 11 if small else 13
    if passed != total:
        raise AssertionError("Missing test in Bai19")
    print(f"Bai 19 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai19.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 20. Thưởng cặp giao dịch cùng tổng chữ số

[Hàm trả về và 15 test](#code-20) · [Mục lục](#mục-lục)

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

### Bảng test Bài 20 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>5<br>18 43 36 13 7</pre> | <pre>54</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>3<br>10 12 19</pre> | <pre>-1</pre> | Không có hai số nào cùng tổng chữ số |
| 3 | <pre>2<br>55 55</pre> | <pre>110</pre> | Hai số bằng nhau |
| 4 | <pre>5<br>9 18 27 36 90</pre> | <pre>126</pre> | Nhóm có nhiều số: chọn hai số lớn nhất |
| 5 | <pre>1<br>100</pre> | <pre>-1</pre> | Chỉ 1 số |
| 6 | <pre>3<br>0 0 5</pre> | <pre>0</pre> | Số 0 ghép với số có tổng chữ số 0 khác |
| 7 | <pre>2<br>1000000000 100000000</pre> | <pre>1100000000</pre> | Tổng 1,1·10⁹ vẫn vừa int |
| 8 | <pre>2<br>1000000000 1000000000</pre> | <pre>2000000000</pre> | Tổng lớn nhất 2·10⁹ vẫn vừa int |
| 9 | <pre>4<br>99 1 10 100</pre> | <pre>110</pre> | Đáp án nằm ở nhóm không chứa số lớn nhất |
| 10 | <pre>3<br>5 5 5</pre> | <pre>10</pre> | Ba số bằng nhau |
| 11 | <pre>3<br>999999999 999999999 1</pre> | <pre>1999999998</pre> | Tổng chữ số lớn nhất là 81 |
| 12 | <pre>2<br>0 1</pre> | <pre>-1</pre> | Số 0 không có cặp → −1 |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>1999900566</pre> | Test lớn: 200000 số |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>-1</pre> | 82 số có tổng chữ số đôi một khác nhau (0, 1, …, 81) → −1 |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>1999960848</pre> | Test lớn: 200000 số ngẫu nhiên tới 10^9 |

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(20)
n = 200000
print(n)
print(" ".join(str(random.randint(0, 10**9)) for _ in range(n)))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
a = []
for s in range(82):
    q, r = divmod(s, 9)
    a.append(int(str(r) + '9' * q) if s else 0)
print(len(a))
print(*a)
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(201)
n = 200000
print(n)
print(*(random.randint(0, 10**9) for _ in range(n)))
```

<a id="code-20"></a>

### Tự kiểm tra Bài 20

**15 test** gồm 12 test trực tiếp và 3 test đọc từ `tests/20/`. Chạy cả hai ngôn ngữ bằng `python run.py 20`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai20.solve("5\n18 43 36 13 7\n").equals("54");
```

```python
assert solve("5\n18 43 36 13 7\n") == "54"
```

<details>
<summary><b>Java</b> · src/Bai20.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 20. Thưởng cặp giao dịch cùng tổng chữ số
public class Bai20 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    static int digitSum(int x) {
        int sum = 0;
        while (x > 0) {
            sum += x % 10;
            x /= 10;
        }
        return sum;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        int[] best = new int[82];
        Arrays.fill(best, -1);
        int ans = -1;
        for (int i = 0; i < n; i++) {
            int x = nextInt(st);
            int key = digitSum(x);
            if (best[key] >= 0) ans = Math.max(ans, x + best[key]);
            best[key] = Math.max(best[key], x);
        }
        return String.valueOf(ans);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "20", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 20 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "5\n18 43 36 13 7\n", "54", "2d999528ef1dd9ae433698abf3fe7f43");
        passed += check(2, "3\n10 12 19\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(3, "2\n55 55\n", "110", "2fe51daae840593fb0f4076b307ccefb");
        passed += check(4, "5\n9 18 27 36 90\n", "126", "f83be6652c0a89ed523a1bf518cdc2ad");
        passed += check(5, "1\n100\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        passed += check(6, "3\n0 0 5\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(7, "2\n1000000000 100000000\n", "1100000000", "74b85b006b317f2895dae3cb5bab0358");
        passed += check(8, "2\n1000000000 1000000000\n", "2000000000", "bc38f2dacf9069b423e36578862ff7e1");
        passed += check(9, "4\n99 1 10 100\n", "110", "2fe51daae840593fb0f4076b307ccefb");
        passed += check(10, "3\n5 5 5\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(11, "3\n999999999 999999999 1\n", "1999999998", "96256c80caeddbce6bffe5c97ed26240");
        passed += check(12, "2\n0 1\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e");
        if (!small) {
            passed += check(13, large(13), "1999900566", "361f3e90b7b1230521135ebd22361e22");
            passed += check(14, large(14), "-1", "eb844645e8e61de0a4cf4b991e65e63e");
            passed += check(15, large(15), "1999960848", "1b81e80e2a1f7ea5bd4c18ab36efc644");
        }
        int total = small ? 12 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai20");
        System.out.println("Bai 20 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai20 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai20.py · hàm solve và 15 test</summary>

```python
"""Bài 20. Thưởng cặp giao dịch cùng tổng chữ số"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    best = {}
    ans = -1
    for x in map(int, data.split()[1:]):
        key = sum(map(int, str(x)))
        if key in best:
            ans = max(ans, x + best[key])
        best[key] = max(x, best.get(key, -1))
    return str(ans)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "20" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 20 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "5\n18 43 36 13 7\n", "54", "2d999528ef1dd9ae433698abf3fe7f43")
    passed += check(2, "3\n10 12 19\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(3, "2\n55 55\n", "110", "2fe51daae840593fb0f4076b307ccefb")
    passed += check(4, "5\n9 18 27 36 90\n", "126", "f83be6652c0a89ed523a1bf518cdc2ad")
    passed += check(5, "1\n100\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    passed += check(6, "3\n0 0 5\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(7, "2\n1000000000 100000000\n", "1100000000", "74b85b006b317f2895dae3cb5bab0358")
    passed += check(8, "2\n1000000000 1000000000\n", "2000000000", "bc38f2dacf9069b423e36578862ff7e1")
    passed += check(9, "4\n99 1 10 100\n", "110", "2fe51daae840593fb0f4076b307ccefb")
    passed += check(10, "3\n5 5 5\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(11, "3\n999999999 999999999 1\n", "1999999998", "96256c80caeddbce6bffe5c97ed26240")
    passed += check(12, "2\n0 1\n", "-1", "eb844645e8e61de0a4cf4b991e65e63e")
    if not small:
        passed += check(13, large(13), "1999900566", "361f3e90b7b1230521135ebd22361e22")
        passed += check(14, large(14), "-1", "eb844645e8e61de0a4cf4b991e65e63e")
        passed += check(15, large(15), "1999960848", "1b81e80e2a1f7ea5bd4c18ab36efc644")
    total = 12 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai20")
    print(f"Bai 20 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai20.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 21. Chuỗi ngày có tổng thu chi bằng K

[Hàm trả về và 17 test](#code-21) · [Mục lục](#mục-lục)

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

### Bảng test Bài 21 (17 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>6 7<br>3 4 7 2 -3 1</pre> | <pre>3</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 0<br>0 0 0 0</pre> | <pre>10</pre> | K = 0 với các số 0 (rất nhiều mảng con) |
| 3 | <pre>5 0<br>1 -1 1 -1 1</pre> | <pre>6</pre> | Có số âm: hai pointer không dùng được |
| 4 | <pre>3 100<br>1 2 3</pre> | <pre>0</pre> | Không có mảng con nào |
| 5 | <pre>1 5<br>5</pre> | <pre>1</pre> | Chỉ 1 phần tử bằng K |
| 6 | <pre>4 10<br>1 2 3 4</pre> | <pre>1</pre> | Toàn bộ mảng có tổng bằng K |
| 7 | <pre>4 -3<br>-1 -2 1 -3</pre> | <pre>2</pre> | K âm |
| 8 | <pre>3 1000000000<br>10000 10000 10000</pre> | <pre>0</pre> | K lớn hơn tổng của mọi mảng con |
| 9 | <pre>6 0<br>2 -2 2 -2 2 -2</pre> | <pre>9</pre> | Tiền tố lặp nhiều lần do số âm, K = 0 |
| 10 | <pre>4 5<br>5 5 5 5</pre> | <pre>4</pre> | Mọi phần tử bằng K |
| 11 | <pre>4 0<br>3 -1 -2 3</pre> | <pre>2</pre> | K = 0 nhưng không có số 0 nào |
| 12 | <pre>4 -5<br>-2 -3 -5 -1</pre> | <pre>2</pre> | Toàn số âm, K âm |
| 13 | <pre>3 3<br><br>1 2<br><br>3</pre> | <pre>2</pre> | Input có dòng trống thừa |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>20000100000</pre> | Test lớn: 200000 số 0, K = 0 (kết quả vượt 2^31) |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>9168942</pre> | Test lớn: 200000 số ngẫu nhiên |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>100001</pre> | Test lớn: tổng tiền tố đạt 2·10⁹ (200000 số 10000, K = 10⁹) |
| 17 | *Sinh bằng code — xem dưới bảng* | <pre>10000000000</pre> | Test lớn: 1 và −1 xen kẽ, K = 0 (kết quả 10^10) |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 0)
print(" ".join(["0"] * n))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(21)
n = 200000
print(n, 7)
print(" ".join(str(random.randint(-10, 10)) for _ in range(n)))
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 10**9)
print(*([10000] * n))
```

**Code sinh input test 17** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 0)
print(*([1, -1] * (n // 2)))
```

<a id="code-21"></a>

### Tự kiểm tra Bài 21

**17 test** gồm 13 test trực tiếp và 4 test đọc từ `tests/21/`. Chạy cả hai ngôn ngữ bằng `python run.py 21`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai21.solve("6 7\n3 4 7 2 -3 1\n").equals("3");
```

```python
assert solve("6 7\n3 4 7 2 -3 1\n") == "3"
```

<details>
<summary><b>Java</b> · src/Bai21.java · hàm solve và 17 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 21. Chuỗi ngày có tổng thu chi bằng K
public class Bai21 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        Map<Long, Integer> freq = new HashMap<>();
        freq.put(0L, 1);
        long prefix = 0, ans = 0;
        for (int i = 0; i < n; i++) {
            prefix += nextInt(st);
            ans += freq.getOrDefault(prefix - k, 0);
            freq.put(prefix, freq.getOrDefault(prefix, 0) + 1);
        }
        return String.valueOf(ans);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "21", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 21 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "6 7\n3 4 7 2 -3 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(2, "4 0\n0 0 0 0\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(3, "5 0\n1 -1 1 -1 1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(4, "3 100\n1 2 3\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "1 5\n5\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(6, "4 10\n1 2 3 4\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(7, "4 -3\n-1 -2 1 -3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(8, "3 1000000000\n10000 10000 10000\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(9, "6 0\n2 -2 2 -2 2 -2\n", "9", "7c5aba41f53293b712fd86d08ed5b36e");
        passed += check(10, "4 5\n5 5 5 5\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(11, "4 0\n3 -1 -2 3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(12, "4 -5\n-2 -3 -5 -1\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(13, "3 3\n\n1 2\n\n3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        if (!small) {
            passed += check(14, large(14), "20000100000", "b36b8df4c655aa73e5d56b5d3f2191c7");
            passed += check(15, large(15), "9168942", "1db511189f6e46a7d69707d2b652c391");
            passed += check(16, large(16), "100001", "f327a8dd69decacbd47a7e388731f788");
            passed += check(17, large(17), "10000000000", "82f5ffd5cf1ce8c451301852c78781be");
        }
        int total = small ? 13 : 17;
        if (passed != total) throw new AssertionError("Missing test in Bai21");
        System.out.println("Bai 21 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai21 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai21.py · hàm solve và 17 test</summary>

```python
"""Bài 21. Chuỗi ngày có tổng thu chi bằng K"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    freq = {0: 1}  # Tổng tiền tố rỗng.
    prefix = ans = 0
    for x in it:
        prefix += x
        ans += freq.get(prefix - k, 0)
        freq[prefix] = freq.get(prefix, 0) + 1
    return str(ans)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "21" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 21 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "6 7\n3 4 7 2 -3 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(2, "4 0\n0 0 0 0\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(3, "5 0\n1 -1 1 -1 1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(4, "3 100\n1 2 3\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "1 5\n5\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(6, "4 10\n1 2 3 4\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(7, "4 -3\n-1 -2 1 -3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(8, "3 1000000000\n10000 10000 10000\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(9, "6 0\n2 -2 2 -2 2 -2\n", "9", "7c5aba41f53293b712fd86d08ed5b36e")
    passed += check(10, "4 5\n5 5 5 5\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(11, "4 0\n3 -1 -2 3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(12, "4 -5\n-2 -3 -5 -1\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(13, "3 3\n\n1 2\n\n3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    if not small:
        passed += check(14, large(14), "20000100000", "b36b8df4c655aa73e5d56b5d3f2191c7")
        passed += check(15, large(15), "9168942", "1db511189f6e46a7d69707d2b652c391")
        passed += check(16, large(16), "100001", "f327a8dd69decacbd47a7e388731f788")
        passed += check(17, large(17), "10000000000", "82f5ffd5cf1ce8c451301852c78781be")
    total = 13 if small else 17
    if passed != total:
        raise AssertionError("Missing test in Bai21")
    print(f"Bai 21 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai21.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 22. Mảng con có tổng chia hết cho K

[Hàm trả về và 14 test](#code-22) · [Mục lục](#mục-lục)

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

### Bảng test Bài 22 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>6 5<br>4 5 0 -2 -3 1</pre> | <pre>7</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 1<br>3 -1 4 1</pre> | <pre>10</pre> | K = 1: mọi mảng con đều thỏa |
| 3 | <pre>3 4<br>-1 -3 2</pre> | <pre>1</pre> | Số âm: số dư âm phải đưa về [0, K) |
| 4 | <pre>3 10<br>1 2 3</pre> | <pre>0</pre> | Không có mảng con nào |
| 5 | <pre>3 7<br>0 0 0</pre> | <pre>6</pre> | Toàn số 0 |
| 6 | <pre>1 9<br>-18</pre> | <pre>1</pre> | Chỉ 1 phần tử chia hết |
| 7 | <pre>4 10000<br>1 -1 1 -1</pre> | <pre>4</pre> | K rất lớn: chỉ đoạn tổng 0 mới chia hết |
| 8 | <pre>3 3<br>-3 -6 -9</pre> | <pre>6</pre> | Toàn số âm chia hết cho K |
| 9 | <pre>3 10000<br>10000 -10000 9999</pre> | <pre>3</pre> | K = 10^4, giá trị ±10^4 |
| 10 | <pre>2 2<br>-1 2</pre> | <pre>1</pre> | **Bẫy** % âm trong Java: tiền tố −1 và 1 cùng số dư mod 2 |
| 11 | <pre>1 3<br>2</pre> | <pre>0</pre> | Một phần tử không chia hết |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>206195535</pre> | Test lớn: 200000 phần tử |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>20000100000</pre> | Test lớn: 200000 số 0 (kết quả vượt 2^31) |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>2001595</pre> | Test lớn: K = 10000, giá trị ngẫu nhiên ±10^4 |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(22)
n = 200000
print(n, 97)
print(" ".join(str(random.randint(-10**4, 10**4)) for _ in range(n)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 7)
print(*([0] * n))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(221)
n = 200000
print(n, 10000)
print(*(random.randint(-10000, 10000) for _ in range(n)))
```

<a id="code-22"></a>

### Tự kiểm tra Bài 22

**14 test** gồm 11 test trực tiếp và 3 test đọc từ `tests/22/`. Chạy cả hai ngôn ngữ bằng `python run.py 22`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai22.solve("6 5\n4 5 0 -2 -3 1\n").equals("7");
```

```python
assert solve("6 5\n4 5 0 -2 -3 1\n") == "7"
```

<details>
<summary><b>Java</b> · src/Bai22.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 22. Mảng con có tổng chia hết cho K
public class Bai22 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        int[] freq = new int[k];
        freq[0] = 1;
        int r = 0;
        long ans = 0;
        for (int i = 0; i < n; i++) {
            r = Math.floorMod(r + nextInt(st), k);
            ans += freq[r];
            freq[r]++;
        }
        return String.valueOf(ans);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "22", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 22 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "6 5\n4 5 0 -2 -3 1\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(2, "4 1\n3 -1 4 1\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(3, "3 4\n-1 -3 2\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(4, "3 10\n1 2 3\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "3 7\n0 0 0\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(6, "1 9\n-18\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(7, "4 10000\n1 -1 1 -1\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(8, "3 3\n-3 -6 -9\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(9, "3 10000\n10000 -10000 9999\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(10, "2 2\n-1 2\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(11, "1 3\n2\n", "0", "897316929176464ebc9ad085f31e7284");
        if (!small) {
            passed += check(12, large(12), "206195535", "222743493ce26aba3b9192428a315aaf");
            passed += check(13, large(13), "20000100000", "b36b8df4c655aa73e5d56b5d3f2191c7");
            passed += check(14, large(14), "2001595", "2015477b9a3b6b8a3b5120f4c7c3be07");
        }
        int total = small ? 11 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai22");
        System.out.println("Bai 22 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai22 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai22.py · hàm solve và 14 test</summary>

```python
"""Bài 22. Mảng con có tổng chia hết cho K"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    freq = [0] * k
    freq[0] = 1
    r = ans = 0
    for x in it:
        r = (r + x) % k
        ans += freq[r]
        freq[r] += 1
    return str(ans)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "22" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 22 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "6 5\n4 5 0 -2 -3 1\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(2, "4 1\n3 -1 4 1\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(3, "3 4\n-1 -3 2\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(4, "3 10\n1 2 3\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "3 7\n0 0 0\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(6, "1 9\n-18\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(7, "4 10000\n1 -1 1 -1\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(8, "3 3\n-3 -6 -9\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(9, "3 10000\n10000 -10000 9999\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(10, "2 2\n-1 2\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(11, "1 3\n2\n", "0", "897316929176464ebc9ad085f31e7284")
    if not small:
        passed += check(12, large(12), "206195535", "222743493ce26aba3b9192428a315aaf")
        passed += check(13, large(13), "20000100000", "b36b8df4c655aa73e5d56b5d3f2191c7")
        passed += check(14, large(14), "2001595", "2015477b9a3b6b8a3b5120f4c7c3be07")
    total = 11 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai22")
    print(f"Bai 22 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai22.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 23. Đoạn tín hiệu 0/1 cân bằng dài nhất

[Hàm trả về và 16 test](#code-23) · [Mục lục](#mục-lục)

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

### Bảng test Bài 23 (16 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>8<br>0 0 1 0 1 1 0 0</pre> | <pre>6 1</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4<br>1 1 1 1</pre> | <pre>0</pre> | Toàn số 1: không có đoạn cân bằng |
| 3 | <pre>6<br>1 0 0 1 1 0</pre> | <pre>6 1</pre> | Cả mảng cân bằng |
| 4 | <pre>4<br>0 1 1 1</pre> | <pre>2 1</pre> | Nhiều đoạn cùng độ dài lớn nhất: lấy đoạn trái nhất |
| 5 | <pre>1<br>0</pre> | <pre>0</pre> | Chỉ 1 phần tử |
| 6 | <pre>2<br>1 0</pre> | <pre>2 1</pre> | Hai phần tử khác nhau |
| 7 | <pre>7<br>1 1 1 1 0 1 0</pre> | <pre>4 4</pre> | Đoạn cân bằng nằm ở cuối |
| 8 | <pre>3<br>0 0 0</pre> | <pre>0</pre> | Toàn số 0 |
| 9 | <pre>5<br>0 1 1 1 1</pre> | <pre>2 1</pre> | **Bẫy** quên tiền tố rỗng: đoạn duy nhất bắt đầu ở vị trí 1 |
| 10 | <pre>5<br>1 1 0 1 1</pre> | <pre>2 2</pre> | Nhiều đoạn dài 2 rời nhau: lấy đoạn trái nhất |
| 11 | <pre>5<br>0 1 0 1 0</pre> | <pre>4 1</pre> | Xen kẽ, độ dài lẻ |
| 12 | <pre>6<br>1 1 0 0 1 1</pre> | <pre>4 1</pre> | **Bẫy** lấy vị trí xuất hiện cuối của tiền tố: ba đoạn dài 4 |
| 13 | <pre>8<br>1 1 1 0 1 0 1 1</pre> | <pre>4 3</pre> | Đoạn dài nhất nằm giữa mảng |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>68 172684</pre> | Test lớn: 200000 phần tử |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>2 199999</pre> | Test lớn: 199999 số 1 và một số 0 ở cuối |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>200000 1</pre> | Test lớn: 0 và 1 xen kẽ, cả mảng cân bằng |

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(23)
n = 200000
print(n)
print(" ".join(random.choice("0001") for _ in range(n)))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*([1] * (n - 1) + [0]))
```

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n)
print(*([0, 1] * (n // 2)))
```

<a id="code-23"></a>

### Tự kiểm tra Bài 23

**16 test** gồm 13 test trực tiếp và 3 test đọc từ `tests/23/`. Chạy cả hai ngôn ngữ bằng `python run.py 23`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai23.solve("8\n0 0 1 0 1 1 0 0\n").equals("6 1");
```

```python
assert solve("8\n0 0 1 0 1 1 0 0\n") == "6 1"
```

<details>
<summary><b>Java</b> · src/Bai23.java · hàm solve và 16 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 23. Đoạn tín hiệu 0/1 cân bằng dài nhất
public class Bai23 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st);
        Map<Integer, Integer> first = new HashMap<>();
        first.put(0, 0);
        int balance = 0, best = 0, start = 0;
        for (int i = 1; i <= n; i++) {
            balance += nextInt(st) == 1 ? 1 : -1;
            Integer pos = first.get(balance);
            if (pos == null) {
                first.put(balance, i);
            } else if (i - pos > best) {
                best = i - pos;
                start = pos + 1;
            }
        }
        return best == 0 ? "0" : best + " " + start;
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "23", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 23 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "8\n0 0 1 0 1 1 0 0\n", "6 1", "bc3a6e37fad320f4adb1fd9f1208c3f8");
        passed += check(2, "4\n1 1 1 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "6\n1 0 0 1 1 0\n", "6 1", "bc3a6e37fad320f4adb1fd9f1208c3f8");
        passed += check(4, "4\n0 1 1 1\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347");
        passed += check(5, "1\n0\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(6, "2\n1 0\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347");
        passed += check(7, "7\n1 1 1 1 0 1 0\n", "4 4", "b1454e9eb1d2567365d78729e19e9f1f");
        passed += check(8, "3\n0 0 0\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(9, "5\n0 1 1 1 1\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347");
        passed += check(10, "5\n1 1 0 1 1\n", "2 2", "ee36598f880a0f2e2c37808c23b9a67b");
        passed += check(11, "5\n0 1 0 1 0\n", "4 1", "3e49d46d6c574dc91c9736436eb06d0a");
        passed += check(12, "6\n1 1 0 0 1 1\n", "4 1", "3e49d46d6c574dc91c9736436eb06d0a");
        passed += check(13, "8\n1 1 1 0 1 0 1 1\n", "4 3", "b039e19268765dcb1fc69dec1fd399f1");
        if (!small) {
            passed += check(14, large(14), "68 172684", "881e5ec376cc96c891d6128cc8f39fa2");
            passed += check(15, large(15), "2 199999", "6fbea384fcbd0fa1eaf0684468724104");
            passed += check(16, large(16), "200000 1", "b27a9bdf5b580c930d2a097988c14b51");
        }
        int total = small ? 13 : 16;
        if (passed != total) throw new AssertionError("Missing test in Bai23");
        System.out.println("Bai 23 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai23 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai23.py · hàm solve và 16 test</summary>

```python
"""Bài 23. Đoạn tín hiệu 0/1 cân bằng dài nhất"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    first = {0: 0}
    balance = best = start = 0
    for i, bit in enumerate(data.split()[1:], 1):
        balance += 1 if bit == "1" else -1
        if balance not in first:
            first[balance] = i
        elif i - first[balance] > best:
            best = i - first[balance]
            start = first[balance] + 1
    return f"{best} {start}" if best else "0"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "23" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 23 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "8\n0 0 1 0 1 1 0 0\n", "6 1", "bc3a6e37fad320f4adb1fd9f1208c3f8")
    passed += check(2, "4\n1 1 1 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "6\n1 0 0 1 1 0\n", "6 1", "bc3a6e37fad320f4adb1fd9f1208c3f8")
    passed += check(4, "4\n0 1 1 1\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347")
    passed += check(5, "1\n0\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(6, "2\n1 0\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347")
    passed += check(7, "7\n1 1 1 1 0 1 0\n", "4 4", "b1454e9eb1d2567365d78729e19e9f1f")
    passed += check(8, "3\n0 0 0\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(9, "5\n0 1 1 1 1\n", "2 1", "dde3a3e914b55cf3f3c3c80fb6f97347")
    passed += check(10, "5\n1 1 0 1 1\n", "2 2", "ee36598f880a0f2e2c37808c23b9a67b")
    passed += check(11, "5\n0 1 0 1 0\n", "4 1", "3e49d46d6c574dc91c9736436eb06d0a")
    passed += check(12, "6\n1 1 0 0 1 1\n", "4 1", "3e49d46d6c574dc91c9736436eb06d0a")
    passed += check(13, "8\n1 1 1 0 1 0 1 1\n", "4 3", "b039e19268765dcb1fc69dec1fd399f1")
    if not small:
        passed += check(14, large(14), "68 172684", "881e5ec376cc96c891d6128cc8f39fa2")
        passed += check(15, large(15), "2 199999", "6fbea384fcbd0fa1eaf0684468724104")
        passed += check(16, large(16), "200000 1", "b27a9bdf5b580c930d2a097988c14b51")
    total = 13 if small else 16
    if passed != total:
        raise AssertionError("Missing test in Bai23")
    print(f"Bai 23 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai23.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 24. Mảng con có đúng k số lẻ

[Hàm trả về và 15 test](#code-24) · [Mục lục](#mục-lục)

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

### Bảng test Bài 24 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>6 2<br>2 1 2 1 1 2</pre> | <pre>6</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 3<br>1 2 4 1</pre> | <pre>0</pre> | k lớn hơn số số lẻ có trong mảng |
| 3 | <pre>4 2<br>1 3 5 7</pre> | <pre>3</pre> | Toàn số lẻ |
| 4 | <pre>3 1<br>2 4 6</pre> | <pre>0</pre> | Toàn số chẵn |
| 5 | <pre>4 1<br>-3 2 -5 4</pre> | <pre>6</pre> | Số lẻ âm (bẫy x % 2 == 1) |
| 6 | <pre>1 1<br>9</pre> | <pre>1</pre> | Chỉ 1 phần tử lẻ, k = 1 |
| 7 | <pre>3 3<br>1 1 1</pre> | <pre>1</pre> | k = n, toàn số lẻ |
| 8 | <pre>3 1<br>0 1 0</pre> | <pre>4</pre> | Số 0 là số chẵn |
| 9 | <pre>4 1<br>-999999999 1000000000 -1000000000 999999999</pre> | <pre>6</pre> | Giá trị ±10^9: −999999999 lẻ, 10^9 chẵn |
| 10 | <pre>3 3<br>1 2 1</pre> | <pre>0</pre> | k = n nhưng có số chẵn → 0 |
| 11 | <pre>5 1<br>2 1 2 1 2</pre> | <pre>8</pre> | k = 1, chẵn lẻ xen kẽ |
| 12 | <pre>5 2<br>3 2 2 2 5</pre> | <pre>1</pre> | Hai số lẻ ở hai đầu, k = 2 |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>401878</pre> | Test lớn: 200000 phần tử |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>10000100000</pre> | Test lớn: một số lẻ duy nhất ở giữa, k = 1 (kết quả vượt 2^31) |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>100001</pre> | Test lớn: toàn số lẻ, k = 100000 |

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(24)
n = 200000
print(n, 50)
print(" ".join(str(random.randint(-100, 100)) for _ in range(n)))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
a = [2] * n
a[n // 2] = -7
print(n, 1)
print(*a)
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 100000)
print(*([1, -1] * (n // 2)))
```

<a id="code-24"></a>

### Tự kiểm tra Bài 24

**15 test** gồm 12 test trực tiếp và 3 test đọc từ `tests/24/`. Chạy cả hai ngôn ngữ bằng `python run.py 24`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai24.solve("6 2\n2 1 2 1 1 2\n").equals("6");
```

```python
assert solve("6 2\n2 1 2 1 1 2\n") == "6"
```

<details>
<summary><b>Java</b> · src/Bai24.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 24. Mảng con có đúng k số lẻ
public class Bai24 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        int[] freq = new int[n + 1];
        freq[0] = 1;
        int odd = 0;
        long ans = 0;
        for (int i = 0; i < n; i++) {
            if (nextInt(st) % 2 != 0) odd++;
            if (odd >= k) ans += freq[odd - k];
            freq[odd]++;
        }
        return String.valueOf(ans);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "24", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 24 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "6 2\n2 1 2 1 1 2\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(2, "4 3\n1 2 4 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "4 2\n1 3 5 7\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(4, "3 1\n2 4 6\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "4 1\n-3 2 -5 4\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(6, "1 1\n9\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(7, "3 3\n1 1 1\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(8, "3 1\n0 1 0\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(9, "4 1\n-999999999 1000000000 -1000000000 999999999\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(10, "3 3\n1 2 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(11, "5 1\n2 1 2 1 2\n", "8", "c30f7472766d25af1dc80b3ffc9a58c7");
        passed += check(12, "5 2\n3 2 2 2 5\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        if (!small) {
            passed += check(13, large(13), "401878", "824033f7fb2732fc355d0be8978d5ca2");
            passed += check(14, large(14), "10000100000", "62a0ff9933758db35d344b2264fc3e29");
            passed += check(15, large(15), "100001", "f327a8dd69decacbd47a7e388731f788");
        }
        int total = small ? 12 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai24");
        System.out.println("Bai 24 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai24 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai24.py · hàm solve và 15 test</summary>

```python
"""Bài 24. Mảng con có đúng k số lẻ"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    freq = [0] * (n + 1)
    freq[0] = 1
    odd = ans = 0
    for x in it:
        odd += x % 2
        if odd >= k:
            ans += freq[odd - k]
        freq[odd] += 1
    return str(ans)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "24" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 24 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "6 2\n2 1 2 1 1 2\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(2, "4 3\n1 2 4 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "4 2\n1 3 5 7\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(4, "3 1\n2 4 6\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "4 1\n-3 2 -5 4\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(6, "1 1\n9\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(7, "3 3\n1 1 1\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(8, "3 1\n0 1 0\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(9, "4 1\n-999999999 1000000000 -1000000000 999999999\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(10, "3 3\n1 2 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(11, "5 1\n2 1 2 1 2\n", "8", "c30f7472766d25af1dc80b3ffc9a58c7")
    passed += check(12, "5 2\n3 2 2 2 5\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    if not small:
        passed += check(13, large(13), "401878", "824033f7fb2732fc355d0be8978d5ca2")
        passed += check(14, large(14), "10000100000", "62a0ff9933758db35d344b2264fc3e29")
        passed += check(15, large(15), "100001", "f327a8dd69decacbd47a7e388731f788")
    total = 12 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai24")
    print(f"Bai 24 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai24.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 25. Tìm mọi vị trí đảo chữ

[Hàm trả về và 18 test](#code-25) · [Mục lục](#mục-lục)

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

### Bảng test Bài 25 (18 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>cbaebabacd abc</pre> | <pre>2<br>1 7</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>abab ab</pre> | <pre>3<br>1 2 3</pre> | Các vị trí chồng lên nhau |
| 3 | <pre>ab abc</pre> | <pre>0</pre> | Mẫu dài hơn chuỗi |
| 4 | <pre>abcdef xyz</pre> | <pre>0</pre> | Không có vị trí nào |
| 5 | <pre>silent listen</pre> | <pre>1<br>1</pre> | Mẫu bằng cả chuỗi |
| 6 | <pre>aaaaa aa</pre> | <pre>4<br>1 2 3 4</pre> | Toàn một loại chữ |
| 7 | <pre>banana a</pre> | <pre>3<br>2 4 6</pre> | Mẫu 1 ký tự |
| 8 | <pre>aabbab aab</pre> | <pre>1<br>1</pre> | Cùng tập chữ cái nhưng khác số lần thì không tính |
| 9 | <pre>aaaa ab</pre> | <pre>0</pre> | p có chữ không xuất hiện trong s |
| 10 | <pre>abc abd</pre> | <pre>0</pre> | &#124;p&#124; = &#124;s&#124; nhưng không phải đảo chữ |
| 11 | <pre>aaab ba</pre> | <pre>1<br>3</pre> | Chỉ cửa sổ cuối cùng thỏa |
| 12 | <pre>baaa ab</pre> | <pre>1<br>1</pre> | Chỉ cửa sổ đầu tiên thỏa |
| 13 | <pre>aaaa a</pre> | <pre>4<br>1 2 3 4</pre> | Mọi vị trí đều thỏa |
| 14 | <pre>aabaab aab</pre> | <pre>4<br>1 2 3 4</pre> | p có chữ lặp, các cửa sổ chồng lên nhau |
| 15 | <pre>abab<br>ba</pre> | <pre>3<br>1 2 3</pre> | Input xuống dòng tùy ý: s và p trên hai dòng |
| 16 | *Sinh bằng code — xem dưới bảng* | <code>17068 …</code><br>*(dài 109 966 ký tự — xem MD5 dưới bảng)* | Test lớn: chuỗi 200000 ký tự |
| 17 | *Sinh bằng code — xem dưới bảng* | <code>199999 …</code><br>*(dài 1 288 895 ký tự — xem MD5 dưới bảng)* | Test lớn: s = "ab" lặp 100000 lần, p = "ba" |
| 18 | *Sinh bằng code — xem dưới bảng* | <pre>1<br>1</pre> | Test lớn: &#124;p&#124; = &#124;s&#124; = 200000 |

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(25)
print("".join(random.choice("abc") for _ in range(200000)), "aabcbcab")
```

**Output test 16**: 2 dòng, 109 966 ký tự; `md5sum output.txt` phải cho `226f8324eb63b5f459169da368a05116`.

**Code sinh input test 17** (chạy `python3 gen.py > input.txt`):

```python
print('ab' * 100000, 'ba')
```

**Output test 17**: 2 dòng, 1 288 895 ký tự; `md5sum output.txt` phải cho `7917ac5c6805e110f7ae9ed0cfbc11fe`.

**Code sinh input test 18** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(251)
s = [random.choice('ab') for _ in range(200000)]
p = s[:]
random.shuffle(p)
print(''.join(s), ''.join(p))
```

<a id="code-25"></a>

### Tự kiểm tra Bài 25

**18 test** gồm 15 test trực tiếp và 3 test đọc từ `tests/25/`. Dùng mã MD5 của đề cho test 16, test 17. Chạy cả hai ngôn ngữ bằng `python run.py 25`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai25.solve("cbaebabacd abc\n").equals("2\n1 7");
```

```python
assert solve("cbaebabacd abc\n") == "2\n1 7"
```

<details>
<summary><b>Java</b> · src/Bai25.java · hàm solve và 18 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 25. Tìm mọi vị trí đảo chữ
public class Bai25 {
    static int[] countLetters(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) freq[s.charAt(i) - 'a']++;
        return freq;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        String s = st.nextToken(), p = st.nextToken();
        int[] need = countLetters(p);
        int m = p.length(), missing = m, count = 0;
        StringBuilder positions = new StringBuilder();
        for (int r = 0; r < s.length(); r++) {
            int ch = s.charAt(r) - 'a';
            if (need[ch] > 0) missing--;
            need[ch]--;
            if (r >= m) {
                int old = s.charAt(r - m) - 'a';
                need[old]++;
                if (need[old] > 0) missing++;
            }
            if (missing == 0) {
                if (count > 0) positions.append(' ');
                positions.append(r - m + 2);
                count++;
            }
        }
        return count == 0 ? "0" : count + "\n" + positions;
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "25", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 25 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "cbaebabacd abc\n", "2\n1 7", "61bff66daa2d59a21908c0db9597b258");
        passed += check(2, "abab ab\n", "3\n1 2 3", "e06f49bab0dc706353c3eac8515a0c6d");
        passed += check(3, "ab abc\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(4, "abcdef xyz\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "silent listen\n", "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7");
        passed += check(6, "aaaaa aa\n", "4\n1 2 3 4", "2b2b937edadae73670061288fbfff811");
        passed += check(7, "banana a\n", "3\n2 4 6", "32576ba6fbb604bf29f77ef672686ff9");
        passed += check(8, "aabbab aab\n", "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7");
        passed += check(9, "aaaa ab\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(10, "abc abd\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(11, "aaab ba\n", "1\n3", "0a88863510308751293f4b91afc07dd6");
        passed += check(12, "baaa ab\n", "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7");
        passed += check(13, "aaaa a\n", "4\n1 2 3 4", "2b2b937edadae73670061288fbfff811");
        passed += check(14, "aabaab aab\n", "4\n1 2 3 4", "2b2b937edadae73670061288fbfff811");
        passed += check(15, "abab\nba\n", "3\n1 2 3", "e06f49bab0dc706353c3eac8515a0c6d");
        if (!small) {
            passed += check(16, large(16), null, "226f8324eb63b5f459169da368a05116");
            passed += check(17, large(17), null, "7917ac5c6805e110f7ae9ed0cfbc11fe");
            passed += check(18, large(18), "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7");
        }
        int total = small ? 15 : 18;
        if (passed != total) throw new AssertionError("Missing test in Bai25");
        System.out.println("Bai 25 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai25 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai25.py · hàm solve và 18 test</summary>

```python
"""Bài 25. Tìm mọi vị trí đảo chữ"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    s, p = data.split()
    m = len(p)
    need = Counter(p)
    missing = m
    positions = []
    for r, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1
        if r >= m:
            old = s[r - m]
            need[old] += 1
            if need[old] > 0:
                missing += 1
        if missing == 0:
            positions.append(str(r - m + 2))
    if not positions:
        return "0"
    return str(len(positions)) + "\n" + " ".join(positions)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "25" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 25 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "cbaebabacd abc\n", "2\n1 7", "61bff66daa2d59a21908c0db9597b258")
    passed += check(2, "abab ab\n", "3\n1 2 3", "e06f49bab0dc706353c3eac8515a0c6d")
    passed += check(3, "ab abc\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(4, "abcdef xyz\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "silent listen\n", "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7")
    passed += check(6, "aaaaa aa\n", "4\n1 2 3 4", "2b2b937edadae73670061288fbfff811")
    passed += check(7, "banana a\n", "3\n2 4 6", "32576ba6fbb604bf29f77ef672686ff9")
    passed += check(8, "aabbab aab\n", "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7")
    passed += check(9, "aaaa ab\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(10, "abc abd\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(11, "aaab ba\n", "1\n3", "0a88863510308751293f4b91afc07dd6")
    passed += check(12, "baaa ab\n", "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7")
    passed += check(13, "aaaa a\n", "4\n1 2 3 4", "2b2b937edadae73670061288fbfff811")
    passed += check(14, "aabaab aab\n", "4\n1 2 3 4", "2b2b937edadae73670061288fbfff811")
    passed += check(15, "abab\nba\n", "3\n1 2 3", "e06f49bab0dc706353c3eac8515a0c6d")
    if not small:
        passed += check(16, large(16), None, "226f8324eb63b5f459169da368a05116")
        passed += check(17, large(17), None, "7917ac5c6805e110f7ae9ed0cfbc11fe")
        passed += check(18, large(18), "1\n1", "f2160c8ffedf48068f2e1137e0a3a7e7")
    total = 15 if small else 18
    if passed != total:
        raise AssertionError("Missing test in Bai25")
    print(f"Bai 25 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai25.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 26. Đoạn kiện hàng dài nhất

[Hàm trả về và 15 test](#code-26) · [Mục lục](#mục-lục)

*Độ khó: ★★★★ (Khó vừa) · Kỹ thuật: Cửa sổ trượt độ dài thay đổi*

Kho hàng có dãy n kiện trên băng chuyền, kiện i có mã aᵢ. Xe tải chỉ nhận một **đoạn liên tiếp** kiện, với điều kiện **mỗi mã xuất hiện không quá k lần** trong đoạn. Tìm độ dài đoạn **dài nhất**.

**Input**

- Dòng 1: `n k`.
- Dòng 2: n số nguyên.

**Output**

Độ dài đoạn dài nhất.

**Ràng buộc**

- 1 ≤ n ≤ 2·10⁵; 1 ≤ k ≤ 10⁹ (k có thể lớn hơn n); |aᵢ| ≤ 10⁹.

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

### Bảng test Bài 26 (15 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>8 2<br>1 2 3 1 2 3 1 2</pre> | <pre>6</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 10<br>5 5 5 5</pre> | <pre>4</pre> | k lớn hơn n: lấy cả mảng |
| 3 | <pre>7 1<br>1 2 1 3 4 3 5</pre> | <pre>4</pre> | k = 1: đoạn dài nhất không có giá trị lặp |
| 4 | <pre>5 2<br>7 7 7 7 7</pre> | <pre>2</pre> | Mọi phần tử bằng nhau |
| 5 | <pre>1 1<br>9</pre> | <pre>1</pre> | Chỉ 1 phần tử |
| 6 | <pre>7 1<br>1 1 1 1 2 3 4</pre> | <pre>4</pre> | Đoạn tốt nhất nằm ở cuối |
| 7 | <pre>6 1<br>-1000000000 1000000000 -1000000000 5 6 1000000000</pre> | <pre>4</pre> | Giá trị âm và lớn |
| 8 | <pre>6 2<br>1 1 2 2 1 1</pre> | <pre>4</pre> | k = 2 với mẫu 1 1 2 2 1 1 |
| 9 | <pre>5 5<br>3 3 3 3 3</pre> | <pre>5</pre> | k = n: lấy cả mảng |
| 10 | <pre>6 1<br>1 2 3 4 4 4</pre> | <pre>4</pre> | Đoạn tốt nhất nằm ở đầu |
| 11 | <pre>6 1<br>5 1 2 3 4 4</pre> | <pre>5</pre> | Cửa sổ phải thu hẹp nhiều bước một lúc |
| 12 | <pre>5 2<br>7 7 8 7 8</pre> | <pre>4</pre> | **Bẫy** dùng tập (set) khi k &gt; 1 |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>1329</pre> | Test lớn: 200000 phần tử |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>1000</pre> | Test lớn: 200000 phần tử bằng nhau, k = 1000 |
| 15 | *Sinh bằng code — xem dưới bảng* | <pre>200000</pre> | Test lớn: 200000 phần tử khác nhau, k = 1 |

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(26)
n = 200000
print(n, 3)
print(" ".join(str(random.randint(1, 2000)) for _ in range(n)))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 1000)
print(*([42] * n))
```

**Code sinh input test 15** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(261)
a = random.sample(range(-10**9, 10**9 + 1), 200000)
print(len(a), 1)
print(*a)
```

<a id="code-26"></a>

### Tự kiểm tra Bài 26

**15 test** gồm 12 test trực tiếp và 3 test đọc từ `tests/26/`. Chạy cả hai ngôn ngữ bằng `python run.py 26`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai26.solve("8 2\n1 2 3 1 2 3 1 2\n").equals("6");
```

```python
assert solve("8 2\n1 2 3 1 2 3 1 2\n") == "6"
```

<details>
<summary><b>Java</b> · src/Bai26.java · hàm solve và 15 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 26. Đoạn kiện hàng dài nhất
public class Bai26 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        int[] a = new int[n];
        Map<Integer, Integer> freq = new HashMap<>();
        int left = 0, best = 0;
        for (int right = 0; right < n; right++) {
            int x = nextInt(st);
            a[right] = x;
            freq.put(x, freq.getOrDefault(x, 0) + 1);
            while (freq.get(x) > k) {
                int y = a[left++];
                freq.put(y, freq.get(y) - 1);
            }
            best = Math.max(best, right - left + 1);
        }
        return String.valueOf(best);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "26", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 26 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "8 2\n1 2 3 1 2 3 1 2\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(2, "4 10\n5 5 5 5\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(3, "7 1\n1 2 1 3 4 3 5\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(4, "5 2\n7 7 7 7 7\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(5, "1 1\n9\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(6, "7 1\n1 1 1 1 2 3 4\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(7, "6 1\n-1000000000 1000000000 -1000000000 5 6 1000000000\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(8, "6 2\n1 1 2 2 1 1\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(9, "5 5\n3 3 3 3 3\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(10, "6 1\n1 2 3 4 4 4\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(11, "6 1\n5 1 2 3 4 4\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(12, "5 2\n7 7 8 7 8\n", "4", "48a24b70a0b376535542b996af517398");
        if (!small) {
            passed += check(13, large(13), "1329", "fd0a654db4e964218733033be010e076");
            passed += check(14, large(14), "1000", "ad865d2f63b9feb2552c220385fbb7e3");
            passed += check(15, large(15), "200000", "a629ce12f63050c6656bce175258cf8f");
        }
        int total = small ? 12 : 15;
        if (passed != total) throw new AssertionError("Missing test in Bai26");
        System.out.println("Bai 26 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai26 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai26.py · hàm solve và 15 test</summary>

```python
"""Bài 26. Đoạn kiện hàng dài nhất"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    a = list(it)
    freq = {}
    left = best = 0
    for right, x in enumerate(a):
        freq[x] = freq.get(x, 0) + 1
        while freq[x] > k:
            freq[a[left]] -= 1
            left += 1
        best = max(best, right - left + 1)
    return str(best)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "26" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 26 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "8 2\n1 2 3 1 2 3 1 2\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(2, "4 10\n5 5 5 5\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(3, "7 1\n1 2 1 3 4 3 5\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(4, "5 2\n7 7 7 7 7\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(5, "1 1\n9\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(6, "7 1\n1 1 1 1 2 3 4\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(7, "6 1\n-1000000000 1000000000 -1000000000 5 6 1000000000\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(8, "6 2\n1 1 2 2 1 1\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(9, "5 5\n3 3 3 3 3\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(10, "6 1\n1 2 3 4 4 4\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(11, "6 1\n5 1 2 3 4 4\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(12, "5 2\n7 7 8 7 8\n", "4", "48a24b70a0b376535542b996af517398")
    if not small:
        passed += check(13, large(13), "1329", "fd0a654db4e964218733033be010e076")
        passed += check(14, large(14), "1000", "ad865d2f63b9feb2552c220385fbb7e3")
        passed += check(15, large(15), "200000", "a629ce12f63050c6656bce175258cf8f")
    total = 12 if small else 15
    if passed != total:
        raise AssertionError("Missing test in Bai26")
    print(f"Bai 26 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai26.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 27. Đếm đoạn có ít nhất k cặp bằng nhau

[Hàm trả về và 14 test](#code-27) · [Mục lục](#mục-lục)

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

### Bảng test Bài 27 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>7 2<br>3 1 4 3 2 2 4</pre> | <pre>4</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 1<br>1 2 3 4</pre> | <pre>0</pre> | Mọi phần tử khác nhau: không có cặp nào |
| 3 | <pre>4 1<br>5 5 5 5</pre> | <pre>6</pre> | Mọi phần tử bằng nhau, k = 1 |
| 4 | <pre>5 1000000000<br>1 1 1 1 1</pre> | <pre>0</pre> | k rất lớn: không đoạn nào đạt |
| 5 | <pre>1 1<br>7</pre> | <pre>0</pre> | Chỉ 1 phần tử |
| 6 | <pre>6 3<br>1 2 1 2 1 3</pre> | <pre>2</pre> | Chỉ các đoạn đủ dài mới có đủ 3 cặp |
| 7 | <pre>5 1<br>1 2 3 4 1</pre> | <pre>1</pre> | Cặp duy nhất nằm ở hai đầu: chỉ cả mảng là tốt |
| 8 | <pre>3 1<br>2 2 2</pre> | <pre>3</pre> | Ba số bằng nhau, k = 1 |
| 9 | <pre>5 6<br>1 1 2 1 1</pre> | <pre>1</pre> | Một giá trị lặp 4 lần cho đúng 6 cặp, k = 6 |
| 10 | <pre>6 2<br>1 1 2 2 3 3</pre> | <pre>5</pre> | Cặp đến từ nhiều giá trị khác nhau |
| 11 | <pre>4 3<br>5 5 5 1</pre> | <pre>2</pre> | k bằng đúng số cặp lớn nhất có thể |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>19910717846</pre> | Test lớn: 200000 phần tử (kết quả vượt 2^31) |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>12055861560</pre> | Test lớn: 200000 số bằng nhau, k = 10^9 (số cặp trong đoạn vượt int) |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>0</pre> | Test lớn: 200000 số khác nhau → 0 |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(27)
n = 200000
print(n, 1000)
print(" ".join(str(random.randint(1, 100)) for _ in range(n)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 10**9)
print(*([3] * n))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(271)
a = random.sample(range(1, 10**9), 200000)
print(len(a), 1)
print(*a)
```

<a id="code-27"></a>

### Tự kiểm tra Bài 27

**14 test** gồm 11 test trực tiếp và 3 test đọc từ `tests/27/`. Chạy cả hai ngôn ngữ bằng `python run.py 27`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai27.solve("7 2\n3 1 4 3 2 2 4\n").equals("4");
```

```python
assert solve("7 2\n3 1 4 3 2 2 4\n") == "4"
```

<details>
<summary><b>Java</b> · src/Bai27.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 27. Đếm đoạn có ít nhất k cặp bằng nhau
public class Bai27 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        int[] a = new int[n];
        Map<Integer, Integer> freq = new HashMap<>();
        int left = 0;
        long pairs = 0, ans = 0;
        for (int right = 0; right < n; right++) {
            int x = nextInt(st);
            a[right] = x;
            int count = freq.getOrDefault(x, 0);
            pairs += count;
            freq.put(x, count + 1);
            while (pairs >= k) {
                ans += n - right;
                int y = a[left++];
                int remaining = freq.get(y) - 1;
                freq.put(y, remaining);
                pairs -= remaining;
            }
        }
        return String.valueOf(ans);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "27", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 27 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "7 2\n3 1 4 3 2 2 4\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(2, "4 1\n1 2 3 4\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "4 1\n5 5 5 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(4, "5 1000000000\n1 1 1 1 1\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(5, "1 1\n7\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(6, "6 3\n1 2 1 2 1 3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(7, "5 1\n1 2 3 4 1\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(8, "3 1\n2 2 2\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(9, "5 6\n1 1 2 1 1\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(10, "6 2\n1 1 2 2 3 3\n", "5", "1dcca23355272056f04fe8bf20edfce0");
        passed += check(11, "4 3\n5 5 5 1\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        if (!small) {
            passed += check(12, large(12), "19910717846", "82f1916a8900af880495e70165491602");
            passed += check(13, large(13), "12055861560", "c0c078f9de38c5755fc8cfb1e949136a");
            passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284");
        }
        int total = small ? 11 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai27");
        System.out.println("Bai 27 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai27 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai27.py · hàm solve và 14 test</summary>

```python
"""Bài 27. Đếm đoạn có ít nhất k cặp bằng nhau"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    a = list(it)
    freq = {}
    left = pairs = ans = 0
    for right, x in enumerate(a):
        pairs += freq.get(x, 0)
        freq[x] = freq.get(x, 0) + 1
        while pairs >= k:
            # Mọi điểm kết thúc từ right đến n - 1 đều hợp lệ.
            ans += n - right
            y = a[left]
            freq[y] -= 1
            pairs -= freq[y]
            left += 1
    return str(ans)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "27" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 27 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "7 2\n3 1 4 3 2 2 4\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(2, "4 1\n1 2 3 4\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "4 1\n5 5 5 5\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(4, "5 1000000000\n1 1 1 1 1\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(5, "1 1\n7\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(6, "6 3\n1 2 1 2 1 3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(7, "5 1\n1 2 3 4 1\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(8, "3 1\n2 2 2\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(9, "5 6\n1 1 2 1 1\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(10, "6 2\n1 1 2 2 3 3\n", "5", "1dcca23355272056f04fe8bf20edfce0")
    passed += check(11, "4 3\n5 5 5 1\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    if not small:
        passed += check(12, large(12), "19910717846", "82f1916a8900af880495e70165491602")
        passed += check(13, large(13), "12055861560", "c0c078f9de38c5755fc8cfb1e949136a")
        passed += check(14, large(14), "0", "897316929176464ebc9ad085f31e7284")
    total = 11 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai27")
    print(f"Bai 27 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai27.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 28. Mảng con có đúng K giá trị khác nhau

[Hàm trả về và 14 test](#code-28) · [Mục lục](#mục-lục)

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

### Bảng test Bài 28 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>5 2<br>1 2 1 2 3</pre> | <pre>7</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>4 3<br>1 1 2 2</pre> | <pre>0</pre> | K lớn hơn số giá trị khác nhau |
| 3 | <pre>5 1<br>1 1 2 2 2</pre> | <pre>9</pre> | K = 1: các đoạn chỉ gồm một giá trị |
| 4 | <pre>4 2<br>4 3 2 1</pre> | <pre>3</pre> | Mọi phần tử khác nhau |
| 5 | <pre>1 1<br>6</pre> | <pre>1</pre> | Chỉ 1 phần tử |
| 6 | <pre>4 3<br>1 2 1 3</pre> | <pre>2</pre> | K bằng số giá trị khác nhau của cả mảng |
| 7 | <pre>4 4<br>1 2 3 4</pre> | <pre>1</pre> | K = n, mọi phần tử khác nhau |
| 8 | <pre>4 1<br>5 5 5 5</pre> | <pre>10</pre> | K = 1, mọi phần tử bằng nhau |
| 9 | <pre>4 2<br>-1000000000 1000000000 -1000000000 1000000000</pre> | <pre>6</pre> | Giá trị ±10^9 xen kẽ, K = 2 |
| 10 | <pre>6 3<br>1 2 3 1 2 3</pre> | <pre>10</pre> | Mẫu 1 2 3 lặp lại, K = 3 |
| 11 | <pre>5 2<br>1 2 1 3 1</pre> | <pre>6</pre> | Giá trị quay lại sau khi đã rời cửa sổ |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>801454</pre> | Test lớn gồm 200000 phần tử |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>200000</pre> | Test lớn: 200000 phần tử khác nhau, K = 1 |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>1</pre> | Test lớn: 200000 phần tử khác nhau, K = n |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(28)
n = 200000
print(n, 3)
print(" ".join(str(random.randint(1, 4)) for _ in range(n)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, 1)
print(*range(n, 0, -1))
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
n = 200000
print(n, n)
print(*range(1, n + 1))
```

<a id="code-28"></a>

### Tự kiểm tra Bài 28

**14 test** gồm 11 test trực tiếp và 3 test đọc từ `tests/28/`. Chạy cả hai ngôn ngữ bằng `python run.py 28`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai28.solve("5 2\n1 2 1 2 3\n").equals("7");
```

```python
assert solve("5 2\n1 2 1 2 3\n") == "7"
```

<details>
<summary><b>Java</b> · src/Bai28.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 28. Mảng con có đúng K giá trị khác nhau
public class Bai28 {
    static int nextInt(StringTokenizer st) {
        return Integer.parseInt(st.nextToken());
    }

    static long atMost(int[] a, int limit) {
        Map<Integer, Integer> freq = new HashMap<>();
        int left = 0;
        long ans = 0;
        for (int right = 0; right < a.length; right++) {
            int x = a[right];
            freq.put(x, freq.getOrDefault(x, 0) + 1);
            while (freq.size() > limit) {
                int y = a[left++];
                int count = freq.get(y) - 1;
                if (count == 0) freq.remove(y);
                else freq.put(y, count);
            }
            ans += right - left + 1;
        }
        return ans;
    }

    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        int n = nextInt(st), k = nextInt(st);
        int[] a = new int[n];
        for (int i = 0; i < n; i++) a[i] = nextInt(st);
        return String.valueOf(atMost(a, k) - atMost(a, k - 1));
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "28", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 28 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "5 2\n1 2 1 2 3\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(2, "4 3\n1 1 2 2\n", "0", "897316929176464ebc9ad085f31e7284");
        passed += check(3, "5 1\n1 1 2 2 2\n", "9", "7c5aba41f53293b712fd86d08ed5b36e");
        passed += check(4, "4 2\n4 3 2 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(5, "1 1\n6\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(6, "4 3\n1 2 1 3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(7, "4 4\n1 2 3 4\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(8, "4 1\n5 5 5 5\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(9, "4 2\n-1000000000 1000000000 -1000000000 1000000000\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        passed += check(10, "6 3\n1 2 3 1 2 3\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(11, "5 2\n1 2 1 3 1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1");
        if (!small) {
            passed += check(12, large(12), "801454", "32c21356e8f1a8c56305e5fa64d24bd8");
            passed += check(13, large(13), "200000", "a629ce12f63050c6656bce175258cf8f");
            passed += check(14, large(14), "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        }
        int total = small ? 11 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai28");
        System.out.println("Bai 28 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai28 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai28.py · hàm solve và 14 test</summary>

```python
"""Bài 28. Mảng con có đúng K giá trị khác nhau"""
import sys
from hashlib import md5
from pathlib import Path


def at_most(a, limit):
    left = ans = 0
    freq = {}
    for right, x in enumerate(a):
        freq[x] = freq.get(x, 0) + 1
        while len(freq) > limit:
            y = a[left]
            freq[y] -= 1
            if freq[y] == 0:
                del freq[y]
            left += 1
        ans += right - left + 1
    return ans


def solve(data):
    it = map(int, data.split())
    n, k = next(it), next(it)
    a = list(it)
    return str(at_most(a, k) - at_most(a, k - 1))


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "28" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 28 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "5 2\n1 2 1 2 3\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(2, "4 3\n1 1 2 2\n", "0", "897316929176464ebc9ad085f31e7284")
    passed += check(3, "5 1\n1 1 2 2 2\n", "9", "7c5aba41f53293b712fd86d08ed5b36e")
    passed += check(4, "4 2\n4 3 2 1\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(5, "1 1\n6\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(6, "4 3\n1 2 1 3\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(7, "4 4\n1 2 3 4\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(8, "4 1\n5 5 5 5\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(9, "4 2\n-1000000000 1000000000 -1000000000 1000000000\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    passed += check(10, "6 3\n1 2 3 1 2 3\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(11, "5 2\n1 2 1 3 1\n", "6", "9ae0ea9e3c9c6e1b9b6252c8395efdc1")
    if not small:
        passed += check(12, large(12), "801454", "32c21356e8f1a8c56305e5fa64d24bd8")
        passed += check(13, large(13), "200000", "a629ce12f63050c6656bce175258cf8f")
        passed += check(14, large(14), "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    total = 11 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai28")
    print(f"Bai 28 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai28.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 29. Cửa sổ ngắn nhất chứa đủ ký tự

[Hàm trả về và 18 test](#code-29) · [Mục lục](#mục-lục)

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

### Bảng test Bài 29 (18 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>ADOBECODEBANC ABC</pre> | <pre>BANC</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>a aa</pre> | <pre>KHONG CO</pre> | t dài hơn s |
| 3 | <pre>aab aaa</pre> | <pre>KHONG CO</pre> | t có ký tự lặp, s không đủ |
| 4 | <pre>aaflslflsldkalskaaa aaa</pre> | <pre>aaa</pre> | t có ký tự lặp, s đủ |
| 5 | <pre>abc abc</pre> | <pre>abc</pre> | s bằng t |
| 6 | <pre>aAbBcC AC</pre> | <pre>AbBcC</pre> | Phân biệt chữ hoa, chữ thường |
| 7 | <pre>abcab ab</pre> | <pre>ab</pre> | Nhiều cửa sổ cùng độ dài nhỏ nhất: lấy cửa sổ trái nhất |
| 8 | <pre>xyz a</pre> | <pre>KHONG CO</pre> | Không có ký tự nào của t trong s |
| 9 | <pre>abcde ae</pre> | <pre>abcde</pre> | Cửa sổ là cả chuỗi s |
| 10 | <pre>xaxbx x</pre> | <pre>x</pre> | t là 1 ký tự xuất hiện nhiều lần trong s |
| 11 | <pre>ABAcA AA</pre> | <pre>ABA</pre> | t có chữ hoa lặp: cần hai chữ 'A' |
| 12 | <pre>Z z</pre> | <pre>KHONG CO</pre> | Một ký tự, khác hoa/thường |
| 13 | <pre>aaab aab</pre> | <pre>aab</pre> | **Bẫy** co cửa sổ quá tay khi t có ký tự lặp |
| 14 | <pre>abcdef afz</pre> | <pre>KHONG CO</pre> | t có một ký tự không có trong s, các ký tự khác đủ |
| 15 | <pre>ADOBECODEBANC<br>CBA</pre> | <pre>BANC</pre> | Input xuống dòng tùy ý: s và t trên hai dòng |
| 16 | *Sinh bằng code — xem dưới bảng* | <pre>cadjgbcfahiaegjehfdbia</pre> | Test lớn: s dài 200000 |
| 17 | *Sinh bằng code — xem dưới bảng* | <code>BaBBabAbbbBaAAbabaBaAAAbaAaBbaBAaAABaBAa …</code><br>*(dài 200 001 ký tự — xem MD5 dưới bảng)* | Test lớn: t là hoán vị của s (cửa sổ là cả s, 200000 ký tự) |
| 18 | *Sinh bằng code — xem dưới bảng* | <pre>ab</pre> | Test lớn: s = 199999 chữ 'a' rồi 'b', t = "ab" |

**Code sinh input test 16** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(29)
s = "".join(random.choice("abcdefghij") for _ in range(200000))
print(s, "abcdefghijabcdefghijaa")
```

**Code sinh input test 17** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(291)
s = [random.choice('aAbB') for _ in range(200000)]
t = s[:]
random.shuffle(t)
print(''.join(s), ''.join(t))
```

**Output test 17**: 1 dòng, 200 001 ký tự; `md5sum output.txt` phải cho `22d3c3bc9abe7d1f1544f6ba458e0839`.

**Code sinh input test 18** (chạy `python3 gen.py > input.txt`):

```python
print('a' * 199999 + 'b', 'ab')
```

<a id="code-29"></a>

### Tự kiểm tra Bài 29

**18 test** gồm 15 test trực tiếp và 3 test đọc từ `tests/29/`. Dùng mã MD5 của đề cho test 17. Chạy cả hai ngôn ngữ bằng `python run.py 29`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai29.solve("ADOBECODEBANC ABC\n").equals("BANC");
```

```python
assert solve("ADOBECODEBANC ABC\n") == "BANC"
```

<details>
<summary><b>Java</b> · src/Bai29.java · hàm solve và 18 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 29. Cửa sổ ngắn nhất chứa đủ ký tự
public class Bai29 {
    public static String solve(String input) {
        StringTokenizer st = new StringTokenizer(input);
        String s = st.nextToken(), t = st.nextToken();
        int[] need = new int[128];
        for (int i = 0; i < t.length(); i++) need[t.charAt(i)]++;
        int missing = t.length(), left = 0, start = 0, best = s.length() + 1;
        for (int right = 0; right < s.length(); right++) {
            char ch = s.charAt(right);
            if (need[ch] > 0) missing--;
            need[ch]--;
            while (missing == 0) {
                if (right - left + 1 < best) {
                    start = left;
                    best = right - left + 1;
                }
                char old = s.charAt(left++);
                need[old]++;
                if (need[old] > 0) missing++;
            }
        }
        return best <= s.length() ? s.substring(start, start + best) : "KHONG CO";
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "29", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 29 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "ADOBECODEBANC ABC\n", "BANC", "a8ad16a7f6f9dd8f6393cba878013c7f");
        passed += check(2, "a aa\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(3, "aab aaa\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(4, "aaflslflsldkalskaaa aaa\n", "aaa", "5c9597f3c8245907ea71a89d9d39d08e");
        passed += check(5, "abc abc\n", "abc", "0bee89b07a248e27c83fc3d5951213c1");
        passed += check(6, "aAbBcC AC\n", "AbBcC", "f944b39f4a19de64889faa462381c5bb");
        passed += check(7, "abcab ab\n", "ab", "daa8075d6ac5ff8d0c6d4650adb4ef29");
        passed += check(8, "xyz a\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(9, "abcde ae\n", "abcde", "9b9af6945c95f1aa302a61acf75c9bd6");
        passed += check(10, "xaxbx x\n", "x", "401b30e3b8b5d629635a5c613cdb7919");
        passed += check(11, "ABAcA AA\n", "ABA", "38c06e6e0ab32800b7833b00a4760e8b");
        passed += check(12, "Z z\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(13, "aaab aab\n", "aab", "2720737f2d56c6f50528fc3307d5fa91");
        passed += check(14, "abcdef afz\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c");
        passed += check(15, "ADOBECODEBANC\nCBA\n", "BANC", "a8ad16a7f6f9dd8f6393cba878013c7f");
        if (!small) {
            passed += check(16, large(16), "cadjgbcfahiaegjehfdbia", "230c0c2ab27b7fab4456c3fbf2ec21a7");
            passed += check(17, large(17), null, "22d3c3bc9abe7d1f1544f6ba458e0839");
            passed += check(18, large(18), "ab", "daa8075d6ac5ff8d0c6d4650adb4ef29");
        }
        int total = small ? 15 : 18;
        if (passed != total) throw new AssertionError("Missing test in Bai29");
        System.out.println("Bai 29 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai29 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai29.py · hàm solve và 18 test</summary>

```python
"""Bài 29. Cửa sổ ngắn nhất chứa đủ ký tự"""
import sys
from hashlib import md5
from pathlib import Path
from collections import Counter


def solve(data):
    s, t = data.split()
    need = Counter(t)
    missing = len(t)
    left = start = 0
    best = len(s) + 1
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1
        while missing == 0:
            if right - left + 1 < best:
                start, best = left, right - left + 1
            old = s[left]
            need[old] += 1
            if need[old] > 0:
                missing += 1
            left += 1
    return s[start:start + best] if best <= len(s) else "KHONG CO"


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "29" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 29 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "ADOBECODEBANC ABC\n", "BANC", "a8ad16a7f6f9dd8f6393cba878013c7f")
    passed += check(2, "a aa\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(3, "aab aaa\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(4, "aaflslflsldkalskaaa aaa\n", "aaa", "5c9597f3c8245907ea71a89d9d39d08e")
    passed += check(5, "abc abc\n", "abc", "0bee89b07a248e27c83fc3d5951213c1")
    passed += check(6, "aAbBcC AC\n", "AbBcC", "f944b39f4a19de64889faa462381c5bb")
    passed += check(7, "abcab ab\n", "ab", "daa8075d6ac5ff8d0c6d4650adb4ef29")
    passed += check(8, "xyz a\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(9, "abcde ae\n", "abcde", "9b9af6945c95f1aa302a61acf75c9bd6")
    passed += check(10, "xaxbx x\n", "x", "401b30e3b8b5d629635a5c613cdb7919")
    passed += check(11, "ABAcA AA\n", "ABA", "38c06e6e0ab32800b7833b00a4760e8b")
    passed += check(12, "Z z\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(13, "aaab aab\n", "aab", "2720737f2d56c6f50528fc3307d5fa91")
    passed += check(14, "abcdef afz\n", "KHONG CO", "769ef845d4ab9c723812f4cc7570f29c")
    passed += check(15, "ADOBECODEBANC\nCBA\n", "BANC", "a8ad16a7f6f9dd8f6393cba878013c7f")
    if not small:
        passed += check(16, large(16), "cadjgbcfahiaegjehfdbia", "230c0c2ab27b7fab4456c3fbf2ec21a7")
        passed += check(17, large(17), None, "22d3c3bc9abe7d1f1544f6ba458e0839")
        passed += check(18, large(18), "ab", "daa8075d6ac5ff8d0c6d4650adb4ef29")
    total = 15 if small else 18
    if passed != total:
        raise AssertionError("Missing test in Bai29")
    print(f"Bai 29 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai29.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

## Bài 30. Đếm chuỗi con tuyệt vời

[Hàm trả về và 14 test](#code-30) · [Mục lục](#mục-lục)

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

### Bảng test Bài 30 (14 test)

| # | Input | Output | Trường&nbsp;hợp&nbsp;kiểm&nbsp;tra |
|---|---|---|---|
| 1 | <pre>aba</pre> | <pre>4</pre> | Test mẫu (giải thích ở trên) |
| 2 | <pre>ab</pre> | <pre>2</pre> | Hai chữ khác nhau |
| 3 | <pre>aaaa</pre> | <pre>10</pre> | Toàn một loại chữ: mọi chuỗi con đều tuyệt vời |
| 4 | <pre>j</pre> | <pre>1</pre> | Chỉ 1 ký tự |
| 5 | <pre>abcdefghij</pre> | <pre>10</pre> | Đủ 10 chữ cái khác nhau |
| 6 | <pre>abccba</pre> | <pre>13</pre> | Chuỗi đối xứng |
| 7 | <pre>jj</pre> | <pre>3</pre> | Hai chữ 'j' (bit cao nhất) |
| 8 | <pre>ajja</pre> | <pre>8</pre> | Chữ 'a' và 'j': bit thấp nhất và cao nhất |
| 9 | <pre>abab</pre> | <pre>7</pre> | Hai chữ xen kẽ |
| 10 | <pre>abcdefghijabcdefghij</pre> | <pre>23</pre> | Đủ 10 chữ cái, lặp hai lần |
| 11 | <pre>aabbccddeeffgghhiijj</pre> | <pre>165</pre> | Mỗi chữ a–j xuất hiện đúng 2 lần, đứng liền nhau |
| 12 | *Sinh bằng code — xem dưới bảng* | <pre>53864928</pre> | Test lớn gồm 100000 ký tự |
| 13 | *Sinh bằng code — xem dưới bảng* | <pre>5000050000</pre> | Test lớn: 100000 chữ 'a' (kết quả vượt 2^31) |
| 14 | *Sinh bằng code — xem dưới bảng* | <pre>749965000</pre> | Test lớn: "abcdefghij" lặp 10000 lần |

**Code sinh input test 12** (chạy `python3 gen.py > input.txt`):

```python
import random
random.seed(30)
print("".join(random.choice("abcdefghij") for _ in range(100000)))
```

**Code sinh input test 13** (chạy `python3 gen.py > input.txt`):

```python
print('a' * 100000)
```

**Code sinh input test 14** (chạy `python3 gen.py > input.txt`):

```python
print('abcdefghij' * 10000)
```

<a id="code-30"></a>

### Tự kiểm tra Bài 30

**14 test** gồm 11 test trực tiếp và 3 test đọc từ `tests/30/`. Chạy cả hai ngôn ngữ bằng `python run.py 30`.

Kiểm tra nhanh với test mẫu sau khi đã khai báo hàm trong file tương ứng.

```java
assert Bai30.solve("aba\n").equals("4");
```

```python
assert solve("aba\n") == "4"
```

<details>
<summary><b>Java</b> · src/Bai30.java · hàm solve và 14 test</summary>

```java
import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.util.*;
import static java.nio.charset.StandardCharsets.UTF_8;

// Bài 30. Đếm chuỗi con tuyệt vời
public class Bai30 {
    public static String solve(String input) {
        String s = input.trim();
        int[] freq = new int[1024];
        freq[0] = 1;
        int mask = 0;
        long ans = 0;
        for (int i = 0; i < s.length(); i++) {
            mask ^= 1 << (s.charAt(i) - 'a');
            ans += freq[mask];
            for (int bit = 0; bit < 10; bit++) {
                ans += freq[mask ^ (1 << bit)];
            }
            freq[mask]++;
        }
        return String.valueOf(ans);
    }

    // Tạo đúng các byte được xuất ra, gồm một LF ở cuối.
    static byte[] output(String input) {
        return (solve(input) + "\n").getBytes(UTF_8);
    }

    static String md5(byte[] bytes) throws Exception {
        byte[] hash = MessageDigest.getInstance("MD5").digest(bytes);
        return HexFormat.of().formatHex(hash);
    }

    static String large(int id) throws IOException {
        Path file = Path.of("tests", "30", id + ".in");
        if (!Files.exists(file)) file = Path.of("..").resolve(file);
        return Files.readString(file, UTF_8);
    }

    // expected == null khi bảng chỉ cho MD5. Không cắt khoảng trắng từ kết quả.
    static int check(int id, String data, String expected, String hash) throws Exception {
        byte[] actual = output(data);
        String digest = md5(actual);
        String label = "Bai 30 / test " + id;
        boolean textOK = expected == null || Arrays.equals(actual, (expected + "\n").getBytes(UTF_8));
        boolean hashOK = digest.equals(hash);
        String error = label + " | MD5 expected " + hash + " | got " + digest;
        if (!textOK) {
            String preview = new String(actual, 0, Math.min(actual.length, 120), UTF_8);
            error += "\nExpected: " + expected + "\nGot: " + preview;
        }
        assert textOK && hashOK : error;
        // Vẫn kiểm tra nếu Eclipse chưa bật -ea.
        if (!textOK || !hashOK) throw new AssertionError(error);
        if (expected == null) System.out.println(label + " | MD5 OK " + digest);
        return 1;
    }

    public static int test(boolean small) throws Exception {
        int passed = 0;
        passed += check(1, "aba\n", "4", "48a24b70a0b376535542b996af517398");
        passed += check(2, "ab\n", "2", "26ab0db90d72e28ad0ba1e22ee510510");
        passed += check(3, "aaaa\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(4, "j\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1");
        passed += check(5, "abcdefghij\n", "10", "31d30eea8d0968d6458e0ad0027c9f80");
        passed += check(6, "abccba\n", "13", "aa6ed9e0f26a6eba784aae8267df1951");
        passed += check(7, "jj\n", "3", "6d7fce9fee471194aa8b5b6e47267f03");
        passed += check(8, "ajja\n", "8", "c30f7472766d25af1dc80b3ffc9a58c7");
        passed += check(9, "abab\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a");
        passed += check(10, "abcdefghijabcdefghij\n", "23", "2a53da1a6fbfc0bafdd96b0a2ea29515");
        passed += check(11, "aabbccddeeffgghhiijj\n", "165", "12fd838288a9836dcb33694479b34c4f");
        if (!small) {
            passed += check(12, large(12), "53864928", "ceeb4edeeefdafce6bdfcc0b26e900bb");
            passed += check(13, large(13), "5000050000", "9bbd7f64de4a003e8040b67e342aea25");
            passed += check(14, large(14), "749965000", "637c4531429551947eb034d0b0b30ee2");
        }
        int total = small ? 11 : 14;
        if (passed != total) throw new AssertionError("Missing test in Bai30");
        System.out.println("Bai 30 | " + passed + "/" + total + " OK | MD5 OK");
        return passed;
    }

    public static void main(String[] args) throws Exception {
        if (args.length == 0) {
            test(false);
        } else if (args.length == 1 && args[0].equals("--small")) {
            test(true);
        } else if (args.length == 1 && args[0].equals("--stdin")) {
            String input = new String(System.in.readAllBytes(), UTF_8);
            System.out.write(output(input));
            System.out.flush();
        } else {
            throw new IllegalArgumentException("Bai30 [--small | --stdin]");
        }
    }
}
```

</details>

<details>
<summary><b>Python</b> · python/bai30.py · hàm solve và 14 test</summary>

```python
"""Bài 30. Đếm chuỗi con tuyệt vời"""
import sys
from hashlib import md5
from pathlib import Path


def solve(data):
    freq = [0] * 1024
    freq[0] = 1
    mask = ans = 0
    for ch in data.strip():
        mask ^= 1 << (ord(ch) - ord("a"))
        ans += freq[mask]
        for bit in range(10):
            ans += freq[mask ^ (1 << bit)]
        freq[mask] += 1
    return str(ans)


def output(data):
    return (solve(data) + "\n").encode("utf-8")


def large(test_id):
    path = Path("tests") / "30" / f"{test_id}.in"
    if not path.exists():
        path = Path(__file__).resolve().parent.parent / path
    return path.read_text(encoding="utf-8")


def check(test_id, data, expected, digest):
    actual = output(data)
    got = md5(actual).hexdigest()
    label = f"Bai 30 / test {test_id}"
    text_ok = expected is None or actual == (expected + "\n").encode("utf-8")
    error = f"{label} | MD5 expected {digest} | got {got}"
    if not text_ok:
        error += f"\nExpected: {expected!r}\nGot: {actual[:120]!r}"
    assert text_ok and got == digest, error
    # Giữ kiểm tra cả khi chạy Python với -O.
    if not text_ok or got != digest:
        raise AssertionError(error)
    if expected is None:
        print(f"{label} | MD5 OK {got}")
    return 1


def test(small=False):
    passed = 0
    passed += check(1, "aba\n", "4", "48a24b70a0b376535542b996af517398")
    passed += check(2, "ab\n", "2", "26ab0db90d72e28ad0ba1e22ee510510")
    passed += check(3, "aaaa\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(4, "j\n", "1", "b026324c6904b2a9cb4b88d6d61c81d1")
    passed += check(5, "abcdefghij\n", "10", "31d30eea8d0968d6458e0ad0027c9f80")
    passed += check(6, "abccba\n", "13", "aa6ed9e0f26a6eba784aae8267df1951")
    passed += check(7, "jj\n", "3", "6d7fce9fee471194aa8b5b6e47267f03")
    passed += check(8, "ajja\n", "8", "c30f7472766d25af1dc80b3ffc9a58c7")
    passed += check(9, "abab\n", "7", "84bc3da1b3e33a18e8d5e1bdd7a18d7a")
    passed += check(10, "abcdefghijabcdefghij\n", "23", "2a53da1a6fbfc0bafdd96b0a2ea29515")
    passed += check(11, "aabbccddeeffgghhiijj\n", "165", "12fd838288a9836dcb33694479b34c4f")
    if not small:
        passed += check(12, large(12), "53864928", "ceeb4edeeefdafce6bdfcc0b26e900bb")
        passed += check(13, large(13), "5000050000", "9bbd7f64de4a003e8040b67e342aea25")
        passed += check(14, large(14), "749965000", "637c4531429551947eb034d0b0b30ee2")
    total = 11 if small else 14
    if passed != total:
        raise AssertionError("Missing test in Bai30")
    print(f"Bai 30 | {passed}/{total} OK | MD5 OK")
    return passed


if __name__ == "__main__":
    if len(sys.argv) == 1:
        test()
    elif sys.argv[1:] == ["--small"]:
        test(small=True)
    elif sys.argv[1:] == ["--stdin"]:
        sys.stdout.buffer.write(output(sys.stdin.read()))
    else:
        raise SystemExit("bai30.py [--small | --stdin]")
```

</details>

[Trở về mục lục](#mục-lục)

---

<a id="huong-dan"></a>

## Hướng dẫn chạy và thêm test

**449 test mỗi ngôn ngữ** gồm 365 test viết trực tiếp và 84 test có sẵn input trong `tests/`. Tất cả đều kiểm tra MD5. Bạn có thể sửa riêng hàm `solve` trong từng bài rồi chạy lại để kiểm tra.

## Chạy nhanh

Giải nén toàn bộ ZIP rồi mở terminal tại thư mục `Counting`. Các lệnh dùng Python 3.9+ và JDK 17+ cho phần Java. Trên Windows, nếu máy dùng lệnh `py` thay cho `python`, hãy thay tên lệnh tương ứng.

| Mục đích | Lệnh |
|---|---|
| Chạy cả 30 bài bằng hai ngôn ngữ | `python run.py` |
| Chạy riêng Bài 13 bằng hai ngôn ngữ | `python run.py 13` |
| Chỉ chạy Python | `python python/run_all.py` |
| Chỉ chạy Java bằng trình chạy chung | `python run.py --lang java` |
| Chỉ chạy 365 test nhỏ mỗi ngôn ngữ | `python run.py --small` |
| Chạy riêng Java, không cần Python | `java -ea src/Bai13.java` |
| Chạy riêng Python | `python python/bai13.py` |

Để chạy toàn bộ Java độc lập, dùng hai lệnh sau tại thư mục `Counting`.

```sh
javac -encoding UTF-8 -d bin src/*.java
java -ea -cp bin RunAll
```

### Eclipse

Chọn **File → Import → General → Existing Projects into Workspace**. Chọn thư mục `Counting`, mở project **Counting30**, chọn JDK 17 trở lên. Trong `src`, nhấn **Run As → Java Application** với `RunAll.java` hoặc từng lớp như `Bai13.java`. Giữ thư mục làm việc ở gốc project để đọc `tests/`. Nếu muốn bật chỉ thị `assert` của JVM, đặt `-ea` trong **Run Configurations → Arguments → VM arguments**. Phần kiểm tra dự phòng vẫn báo sai khi thiếu `-ea`.

### Colab

Tải `Counting_30.zip` lên thư mục làm việc rồi chạy trong một ô.

```python
!unzip -qo Counting_30.zip
!python Counting/run.py
```

Đổi dòng cuối thành `!python Counting/run.py 12` nếu chỉ cần hai phiên bản của Bài 12. Nếu môi trường chỉ có Python, dùng `!python Counting/run.py --lang python`.

## Hàm trả về và cách thêm test

Mỗi file có một hàm `solve` nhận toàn bộ input và trả về chuỗi kết quả, không có dấu xuống dòng ở cuối. Dùng `\n` giữa các dòng. Trong Java có thể gọi trực tiếp `Bai13.solve(...)`. Trong Python có thể import `solve` từ từng module. Các hàm không đọc bàn phím hay in kết quả trong khi tính.

Ví dụ kiểm tra nhanh trong một phương thức Java và trong Python, với thư mục `python` nằm trên đường dẫn import.

```java
assert Bai13.solve("7 10\n3 7 5 5 7 2 5\n").equals("5 2");
```

```python
from bai13 import solve
assert solve("7 10\n3 7 5 5 7 2 5\n") == "5 2"
```

Để tự chấm thêm một trường hợp, có thể viết `assert` riêng như trên. Nếu thêm dòng `passed += check(...)` vào bộ test đánh số, cần cập nhật tổng test trong hàm `test` và trình chạy tổng. Mỗi lệnh `check` nhận số test, input, đáp án và MD5 chuẩn. Với test chỉ có mã chuẩn, dùng `null` trong Java hoặc `None` trong Python cho đáp án.

## Xuất kết quả hoặc kiểm tra MD5

Chạy mặc định sẽ tự chấm. Với `--stdin`, chương trình chỉ đọc input và ghi đáp án. Ví dụ sau dùng Bash hoặc Command Prompt (cmd) để lưu nguyên byte.

```sh
java src/Bai12.java --stdin < tests/12/15.in > output.txt
python python/bai12.py --stdin < tests/12/15.in > output_py.txt
```

Hàm `output` thêm đúng một LF cuối chuỗi, mã hóa UTF-8 rồi dùng chính các byte đó để in hoặc tính MD5. Các dấu cách và xuống dòng thừa đều làm test sai. Không cần lưu file hay đổi CRLF thủ công khi tự chấm. Nếu test lỗi, xem tên bài, số test, mã chuẩn, mã thực tế và tối đa 120 byte đầu khi có đáp án văn bản.

## Dữ liệu kiểm tra

- 440 test đối chiếu trực tiếp đáp án trong bảng và mã MD5 tính sẵn từ đáp án đó.
- 9 test có output rút gọn dùng đúng mã MD5 của đề, thuộc các Bài 3, 10, 12, 16, 25 và 29.
- 84 input tạo bằng mã sinh của từng bài đã được lưu sẵn. Ở Bài 11 test 14, danh sách từ được sắp trước khi xáo trộn để thứ tự sinh ổn định. Bài 12 test 15 in ra stdout để có thể chuyển hướng trên máy cục bộ.
- Bản biên tập sửa các chú thích nhầm về giới hạn số nguyên ở Bài 10, 13, 14, 20, 21, 28 và 30. Giữ nguyên đáp án và mã MD5 của đề.
