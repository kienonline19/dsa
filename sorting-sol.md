# Sắp xếp trong Java: Lời giải

Tệp này đi kèm với `sorting-problems-vi.md`. Mỗi bài có ý tưởng, phần thay đổi so với lời giải trước, chương trình hoàn chỉnh, độ phức tạp và những lỗi mà bộ test được thiết kế để phát hiện.

**Cách chạy một lời giải:** lưu mã nguồn vào tệp `Main.java`, rồi chạy `javac Main.java` và `java Main < input.txt`. Mọi chương trình đều chạy được với Java 8 trở lên.

**Cách đọc các khối thay đổi:** các dòng bắt đầu bằng `-` bị bỏ khỏi lời giải trước, còn các dòng bắt đầu bằng `+` được thêm vào. Chú thích, dấu ngoặc nhọn đóng và phần mã in đáp án được lược bỏ, trừ khi chúng quan trọng đối với ý tưởng.

| Nhóm | Kỹ thuật | Bài 1 | Bài 2 | Bài 3 | Bài 4 | Bài 5 |
|---|---|---|---|---|---|---|
| 1. Robot thư viện | Sắp xếp nổi bọt | sắp xếp | đếm số lần đổi chỗ | đếm số lượt | dừng sau K lượt | đổi chiều luân phiên |
| 2. Bảng xếp hạng Code Sprint | Bộ so sánh (comparator) | một khóa, ổn định | hai khóa | ba khóa | đồng hạng | cắt tại hạng K |
| 3. Xưởng ngọc trai | Sắp xếp rồi duyệt | cặp gần nhau nhất | K viên gần nhau nhất | cửa sổ dài nhất | đếm số cặp | ít nhóm nhất |
| 4. Ngôi sao mờ dần | Sắp xếp trộn | sắp xếp | đếm số cặp | cặp có độ chênh lớn | đếm cho từng vị trí | đếm bộ ba |

---

# Nhóm 1: Robot thư viện

## Lời giải 1.1: Kệ sách ngăn nắp

**Ý tưởng.** Một lượt so sánh mọi cặp sách cạnh nhau từ trái sang phải và đổi chỗ nếu cuốn bên trái cao hơn. Sau lượt 1, cuốn cao nhất nằm ở đầu phải; sau lượt 2, hai cuốn cao nhất đã đúng chỗ, và cứ thế tiếp tục. Vì vậy `N - 1` lượt luôn đủ để sắp xếp kệ.

```java
import java.util.Scanner;

public class Main {

    // One walk along the shelf, from left to right.
    static void pass(int[] h) {
        for (int i = 0; i + 1 < h.length; i++) {
            if (h[i] > h[i + 1]) {
                int t = h[i];
                h[i] = h[i + 1];
                h[i + 1] = t;
            }
        }
    }

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int[] h = new int[n];
        for (int i = 0; i < n; i++) {
            h[i] = in.nextInt();
        }

        for (int p = 1; p < n; p++) {
            pass(h);
        }

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) out.append(' ');
            out.append(h[i]);
        }
        System.out.println(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N²), bộ nhớ thêm O(1). Với N = 2000, cần khoảng 4 triệu phép so sánh.

**Lỗi thường gặp**

- Lặp với điều kiện `i < h.length` rồi đọc `h[i + 1]` vượt ra ngoài mảng.
- Thực hiện quá ít lượt. Kệ có thứ tự ngược cần đủ `N - 1` lượt.

## Lời giải 1.2: Đếm số lần đổi chỗ

**Ý tưởng.** Robot hoạt động y như trước. Bây giờ mỗi lượt trả về số lần đổi chỗ của nó, và ta cộng các số đó lại.

**Thay đổi so với 1.1**

```diff
- static void pass(int[] h) {
+ static int pass(int[] h) {
+     int swaps = 0;
+     swaps++;
+     return swaps;
- pass(h);
+ int total = 0;
+ total += pass(h);
```

```java
import java.util.Scanner;

public class Main {

    // One walk along the shelf, from left to right. Returns the number of swaps.
    static int pass(int[] h) {
        int swaps = 0;
        for (int i = 0; i + 1 < h.length; i++) {
            if (h[i] > h[i + 1]) {
                int t = h[i];
                h[i] = h[i + 1];
                h[i + 1] = t;
                swaps++;
            }
        }
        return swaps;
    }

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int[] h = new int[n];
        for (int i = 0; i < n; i++) {
            h[i] = in.nextInt();
        }

        int total = 0;
        for (int p = 1; p < n; p++) {
            total += pass(h);
        }

        System.out.println(total);
    }
}
```

**Độ phức tạp.** Thời gian O(N²), bộ nhớ thêm O(1). Đáp án lớn nhất có thể là 2000 · 1999 / 2 = 1999000, vẫn nằm trong phạm vi của `int`.

**Lỗi thường gặp**

- Dùng `>=` trong phép so sánh. Khi đó các cuốn cao bằng nhau cũng bị đổi chỗ và số đếm sai (kệ sau khi sắp xếp trông vẫn đúng, nên Bài 1.1 không phát hiện được lỗi này).
- Đếm số phép so sánh thay vì số lần đổi chỗ.

**Nên biết.** Mỗi lần đổi chỗ sửa đúng một cặp đang sai thứ tự, nên đáp án bằng số cặp `i < j` có `h[i] > h[j]`. Bài 4.2 đếm chính đại lượng này với N = 500000.

## Lời giải 1.3: Đếm số lượt

**Ý tưởng.** Robot không còn biết trước mình cần bao nhiêu lượt. Nó dừng sau lượt đầu tiên không đổi chỗ lần nào, và lượt kiểm tra cuối cùng đó cũng được tính. Vòng lặp `do … while` rất phù hợp vì luôn có ít nhất một lượt.

**Thay đổi so với 1.2**

```diff
- int total = 0;
- for (int p = 1; p < n; p++) {
-     total += pass(h);
+ int passes = 0;
+ int swaps;
+ do {
+     swaps = pass(h);
+     passes++;
+ } while (swaps > 0);
```

```java
import java.util.Scanner;

public class Main {

    // One walk along the shelf, from left to right. Returns the number of swaps.
    static int pass(int[] h) {
        int swaps = 0;
        for (int i = 0; i + 1 < h.length; i++) {
            if (h[i] > h[i + 1]) {
                int t = h[i];
                h[i] = h[i + 1];
                h[i + 1] = t;
                swaps++;
            }
        }
        return swaps;
    }

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int[] h = new int[n];
        for (int i = 0; i < n; i++) {
            h[i] = in.nextInt();
        }

        int passes = 0;
        int swaps;
        do {
            swaps = pass(h);
            passes++;
        } while (swaps > 0);

        System.out.println(passes);
    }
}
```

**Độ phức tạp.** Thời gian O(N²) trong trường hợp xấu nhất, O(N) khi kệ đã được sắp xếp sẵn.

**Lỗi thường gặp**

- Giữ nguyên giới hạn `N - 1` của Bài 1.1. Kệ có thứ tự ngược cần `N - 1` lượt có đổi chỗ cộng thêm một lượt kiểm tra, nên đáp án là `N`.
- In ra 0 khi kệ đã sắp xếp sẵn hoặc chỉ có một cuốn sách. Robot phải đi một lượt mới biết được, nên đáp án là 1.

## Lời giải 1.4: Pin chỉ đủ K lượt

**Ý tưởng.** Bây giờ vòng lặp có hai lý do để dừng: hết pin (`done == k`) hoặc kệ đã được sắp xếp (một lượt không đổi chỗ lần nào). Lý do thứ hai rất quan trọng vì K có thể bằng 1000000000, quá nhiều lượt để mô phỏng.

**Thay đổi so với 1.3**

```diff
+ int k = in.nextInt();
- int passes = 0;
- int swaps;
- do {
-     swaps = pass(h);
-     passes++;
- } while (swaps > 0);
+ int done = 0;
+ while (done < k && pass(h) > 0) {
+     done++;
```

```java
import java.util.Scanner;

public class Main {

    // One walk along the shelf, from left to right. Returns the number of swaps.
    static int pass(int[] h) {
        int swaps = 0;
        for (int i = 0; i + 1 < h.length; i++) {
            if (h[i] > h[i + 1]) {
                int t = h[i];
                h[i] = h[i + 1];
                h[i + 1] = t;
                swaps++;
            }
        }
        return swaps;
    }

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int k = in.nextInt();
        int[] h = new int[n];
        for (int i = 0; i < n; i++) {
            h[i] = in.nextInt();
        }

        int done = 0;
        while (done < k && pass(h) > 0) {
            done++;
        }

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) out.append(' ');
            out.append(h[i]);
        }
        System.out.println(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N · min(K, N)), bộ nhớ thêm O(1).

**Lỗi thường gặp**

- Chạy đủ K lượt mà không dừng sớm. Với K = 1000000000, chương trình không thể chạy xong kịp giờ.
- Viết `while (pass(h) > 0 && done < k)`. Khi đó robot đi một lượt trước khi kiểm tra pin, nên K = 0 vẫn làm thay đổi kệ sách.

## Lời giải 1.5: Robot đi zíc zắc

**Ý tưởng.** Lượt quay về đi qua đúng các cặp sách cạnh nhau đó nhưng theo thứ tự ngược lại. Phép so sánh vẫn giữ nguyên: cuốn cao hơn trong mỗi cặp luôn được đưa sang phải. Chỉ thứ tự chỉ số thay đổi, nên hàm `pass` có thêm một cờ chỉ hướng. Lượt thứ `done + 1` đi từ trái sang phải khi `done` chẵn.

Một lượt không đổi chỗ lần nào chứng tỏ mọi cặp cạnh nhau đều đúng thứ tự, dù robot đi theo chiều nào, nên việc dừng sớm vẫn đúng.

**Thay đổi so với 1.4**

```diff
- static int pass(int[] h) {
-     for (int i = 0; i + 1 < h.length; i++) {
+ static int pass(int[] h, boolean leftToRight) {
+     int n = h.length;
+     for (int step = 0; step + 1 < n; step++) {
+         int i = leftToRight ? step : n - 2 - step;
- while (done < k && pass(h) > 0) {
+ while (done < k && pass(h, done % 2 == 0) > 0) {
```

```java
import java.util.Scanner;

public class Main {

    // One walk along the shelf in the given direction. Returns the number of swaps.
    static int pass(int[] h, boolean leftToRight) {
        int swaps = 0;
        int n = h.length;
        for (int step = 0; step + 1 < n; step++) {
            int i = leftToRight ? step : n - 2 - step;
            if (h[i] > h[i + 1]) {
                int t = h[i];
                h[i] = h[i + 1];
                h[i + 1] = t;
                swaps++;
            }
        }
        return swaps;
    }

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int k = in.nextInt();
        int[] h = new int[n];
        for (int i = 0; i < n; i++) {
            h[i] = in.nextInt();
        }

        int done = 0;
        while (done < k && pass(h, done % 2 == 0) > 0) {
            done++;
        }

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) out.append(' ');
            out.append(h[i]);
        }
        System.out.println(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N · min(K, N)), bộ nhớ thêm O(1). Thuật toán này có tên là cocktail shaker sort.

**Lỗi thường gặp**

- Đảo ngược phép so sánh ở lượt quay về. Làm vậy sẽ phá hỏng kết quả của lượt đầu.
- Bắt đầu lượt quay về từ `n - 1` thay vì `n - 2`, khiến chương trình đọc vượt ra ngoài mảng.

---

# Nhóm 2: Bảng xếp hạng Code Sprint

## Lời giải 2.1: Điểm cao xếp trước

**Ý tưởng.** Lưu dữ liệu của mỗi thí sinh trong một đối tượng rồi sắp xếp các đối tượng bằng một bộ so sánh (comparator). `Arrays.sort` trên mảng đối tượng được đảm bảo là **ổn định**: các thí sinh được coi là bằng nhau sẽ giữ nguyên thứ tự trong dữ liệu vào, chính là thứ tự đăng ký mà ta cần.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.StringTokenizer;

public class Main {

    static class Player {
        String name;
        int score;
    }

    static int compare(Player a, Player b) {
        return Integer.compare(b.score, a.score);
    }

    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(in.readLine().trim());
        Player[] players = new Player[n];
        for (int i = 0; i < n; i++) {
            StringTokenizer st = new StringTokenizer(in.readLine());
            Player p = new Player();
            p.name = st.nextToken();
            p.score = Integer.parseInt(st.nextToken());
            players[i] = p;
        }

        Arrays.sort(players, Main::compare);

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            out.append(players[i].name).append('\n');
        }
        System.out.print(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ O(N).

**Lỗi thường gặp**

- Viết bộ so sánh dưới dạng `b.score - a.score`. Với 2000000000 và -2000000000, hiệu vượt quá phạm vi của `int` nên thứ tự bị sai. `Integer.compare` luôn an toàn.
- Sắp xếp tăng dần rồi đảo ngược mảng. Cách này đảo ngược luôn cả các thí sinh bằng điểm.

## Lời giải 2.2: Bằng điểm thì ai nhanh hơn xếp trước

**Ý tưởng.** Thêm khóa thứ hai. Bộ so sánh chỉ xét thời gian khi hai điểm bằng nhau. Các thí sinh bằng nhau ở cả hai khóa vẫn giữ thứ tự đăng ký vì thuật toán sắp xếp là ổn định.

**Thay đổi so với 2.1**

```diff
+ int time;
- return Integer.compare(b.score, a.score);
+ if (a.score != b.score) return Integer.compare(b.score, a.score);
+ return Integer.compare(a.time, b.time);
+ p.time = Integer.parseInt(st.nextToken());
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.StringTokenizer;

public class Main {

    static class Player {
        String name;
        int score;
        int time;
    }

    static int compare(Player a, Player b) {
        if (a.score != b.score) return Integer.compare(b.score, a.score);
        return Integer.compare(a.time, b.time);
    }

    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(in.readLine().trim());
        Player[] players = new Player[n];
        for (int i = 0; i < n; i++) {
            StringTokenizer st = new StringTokenizer(in.readLine());
            Player p = new Player();
            p.name = st.nextToken();
            p.score = Integer.parseInt(st.nextToken());
            p.time = Integer.parseInt(st.nextToken());
            players[i] = p;
        }

        Arrays.sort(players, Main::compare);

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            out.append(players[i].name).append('\n');
        }
        System.out.print(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ O(N).

**Lỗi thường gặp**

- Dùng cùng một chiều cho cả hai khóa. Điểm sắp giảm dần, còn thời gian sắp tăng dần.
- So sánh thời gian trước. Người nhanh nhưng điểm thấp không được vượt lên trên người chậm nhưng điểm cao.

## Lời giải 2.3: Vẫn bằng nhau thì xét tên

**Ý tưởng.** Thêm khóa thứ ba. Mọi tên đều khác nhau, nên không còn hai thí sinh nào được coi là bằng nhau, và thứ tự cuối cùng không còn phụ thuộc vào thứ tự đăng ký.

**Thay đổi so với 2.2**

```diff
- return Integer.compare(a.time, b.time);
+ if (a.time != b.time) return Integer.compare(a.time, b.time);
+ return a.name.compareTo(b.name);
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.StringTokenizer;

public class Main {

    static class Player {
        String name;
        int score;
        int time;
    }

    static int compare(Player a, Player b) {
        if (a.score != b.score) return Integer.compare(b.score, a.score);
        if (a.time != b.time) return Integer.compare(a.time, b.time);
        return a.name.compareTo(b.name);
    }

    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(in.readLine().trim());
        Player[] players = new Player[n];
        for (int i = 0; i < n; i++) {
            StringTokenizer st = new StringTokenizer(in.readLine());
            Player p = new Player();
            p.name = st.nextToken();
            p.score = Integer.parseInt(st.nextToken());
            p.time = Integer.parseInt(st.nextToken());
            players[i] = p;
        }

        Arrays.sort(players, Main::compare);

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            out.append(players[i].name).append('\n');
        }
        System.out.print(out);
    }
}
```

**Độ phức tạp.** O(N log N) phép so sánh, bộ nhớ O(N). Mỗi tên có nhiều nhất 10 chữ cái, nên so sánh hai tên chỉ tốn thời gian hằng số.

**Lỗi thường gặp**

- So sánh độ dài của tên trước. Theo thứ tự từ điển, `anna` đứng trước `bo`, và `ann` đứng trước `anna`.
- So sánh tên bằng `==` hoặc `<`. Với chuỗi phải dùng `compareTo`.

**Cách viết ngắn hơn.** Nếu có các hàm getter `getScore`, `getTime` và `getName`, có thể viết cùng thứ tự đó là `Comparator.comparingInt(Player::getScore).reversed().thenComparingInt(Player::getTime).thenComparing(Player::getName)`.

## Lời giải 2.4: Đồng hạng

**Ý tưởng.** Thứ tự sắp xếp giống hệt Bài 2.3. Ta duyệt danh sách đã sắp xếp và gán hạng cho từng thí sinh. Nếu cả điểm và thời gian đều trùng với thí sinh ngay trước, ta dùng lại hạng cũ. Nếu không, hạng chính là vị trí trong danh sách (`i + 1`), nhờ đó các số sau nhóm đồng hạng tự động bị bỏ qua.

**Thay đổi so với 2.3**

```diff
+ int rank = 0;
- out.append(players[i].name).append('\n');
+ Player p = players[i];
+ if (i == 0 || p.score != players[i - 1].score || p.time != players[i - 1].time) {
+     rank = i + 1;
+ }
+ out.append(rank).append(' ').append(p.name).append('\n');
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.StringTokenizer;

public class Main {

    static class Player {
        String name;
        int score;
        int time;
    }

    static int compare(Player a, Player b) {
        if (a.score != b.score) return Integer.compare(b.score, a.score);
        if (a.time != b.time) return Integer.compare(a.time, b.time);
        return a.name.compareTo(b.name);
    }

    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(in.readLine().trim());
        Player[] players = new Player[n];
        for (int i = 0; i < n; i++) {
            StringTokenizer st = new StringTokenizer(in.readLine());
            Player p = new Player();
            p.name = st.nextToken();
            p.score = Integer.parseInt(st.nextToken());
            p.time = Integer.parseInt(st.nextToken());
            players[i] = p;
        }

        Arrays.sort(players, Main::compare);

        StringBuilder out = new StringBuilder();
        int rank = 0;
        for (int i = 0; i < n; i++) {
            Player p = players[i];
            if (i == 0 || p.score != players[i - 1].score || p.time != players[i - 1].time) {
                rank = i + 1;
            }
            out.append(rank).append(' ').append(p.name).append('\n');
        }
        System.out.print(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ O(N).

**Lỗi thường gặp**

- Dùng `rank++` cho mỗi nhóm mới. Sau các hạng 1, 2, 2, hạng tiếp theo là 4 chứ không phải 3.
- Chỉ kiểm tra điểm. Hai thí sinh chỉ đồng hạng khi cả điểm và thời gian đều bằng nhau.

## Lời giải 2.5: Vòng chung kết

**Ý tưởng.** Khi duyệt danh sách đã sắp xếp, hạng không bao giờ giảm, nên ta có thể dừng ở thí sinh đầu tiên có hạng lớn hơn K. Mọi người đồng hạng tại vị trí cuối cùng được chọn đều có hạng không vượt quá K và đã được in ra.

**Thay đổi so với 2.4**

```diff
- int n = Integer.parseInt(in.readLine().trim());
+ StringTokenizer first = new StringTokenizer(in.readLine());
+ int n = Integer.parseInt(first.nextToken());
+ int k = Integer.parseInt(first.nextToken());
+ if (rank > k) break;
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.StringTokenizer;

public class Main {

    static class Player {
        String name;
        int score;
        int time;
    }

    static int compare(Player a, Player b) {
        if (a.score != b.score) return Integer.compare(b.score, a.score);
        if (a.time != b.time) return Integer.compare(a.time, b.time);
        return a.name.compareTo(b.name);
    }

    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer first = new StringTokenizer(in.readLine());
        int n = Integer.parseInt(first.nextToken());
        int k = Integer.parseInt(first.nextToken());
        Player[] players = new Player[n];
        for (int i = 0; i < n; i++) {
            StringTokenizer st = new StringTokenizer(in.readLine());
            Player p = new Player();
            p.name = st.nextToken();
            p.score = Integer.parseInt(st.nextToken());
            p.time = Integer.parseInt(st.nextToken());
            players[i] = p;
        }

        Arrays.sort(players, Main::compare);

        StringBuilder out = new StringBuilder();
        int rank = 0;
        for (int i = 0; i < n; i++) {
            Player p = players[i];
            if (i == 0 || p.score != players[i - 1].score || p.time != players[i - 1].time) {
                rank = i + 1;
            }
            if (rank > k) break;
            out.append(rank).append(' ').append(p.name).append('\n');
        }
        System.out.print(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ O(N).

**Lỗi thường gặp**

- In ra đúng K dòng. Khi có đồng hạng tại vị trí cuối cùng được chọn, số người đi tiếp có thể nhiều hơn K.
- Kiểm tra `rank > k` trước khi cập nhật hạng. Khi đó thí sinh đầu tiên không được đi tiếp vẫn bị in nhầm.

---

# Nhóm 3: Xưởng ngọc trai

## Lời giải 3.1: Đôi hoa tai hợp nhất

**Ý tưởng.** Sau khi sắp xếp, luôn có một cặp gần nhau nhất nằm cạnh nhau: nếu có một viên nằm giữa hai viên khác, thì khoảng cách từ nó đến mỗi viên kia không lớn hơn khoảng cách giữa hai viên đó. Vậy ta sắp xếp rồi kiểm tra `N - 1` cặp cạnh nhau.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;
import java.util.Arrays;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        int[] w = new int[n];
        for (int i = 0; i < n; i++) {
            w[i] = nextInt();
        }

        Arrays.sort(w);

        int best = Integer.MAX_VALUE;
        for (int right = 1; right < n; right++) {
            best = Math.min(best, w[right] - w[right - 1]);
        }
        System.out.println(best);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N) để sắp xếp, O(N) để duyệt.

**Lỗi thường gặp**

- So sánh mọi cặp. Với N = 500000, có khoảng 125 tỉ cặp, quá chậm.
- Duyệt các cặp cạnh nhau mà chưa sắp xếp.

## Lời giải 3.2: Vòng cổ K viên ngọc

**Ý tưởng.** Luôn có một cách chọn tốt nhất gồm K viên liên tiếp trong thứ tự đã sắp xếp: nếu một cách chọn bỏ sót một viên ở giữa, thì thay một viên ở đầu mút bằng viên đó không bao giờ làm tăng độ chênh. Vậy ta trượt một cửa sổ gồm K viên dọc theo mảng đã sắp xếp. Bài 3.1 là trường hợp K = 2.

**Thay đổi so với 3.1**

```diff
+ int k = nextInt();
- for (int right = 1; right < n; right++) {
-     best = Math.min(best, w[right] - w[right - 1]);
+ for (int right = k - 1; right < n; right++) {
+     best = Math.min(best, w[right] - w[right - k + 1]);
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;
import java.util.Arrays;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        int k = nextInt();
        int[] w = new int[n];
        for (int i = 0; i < n; i++) {
            w[i] = nextInt();
        }

        Arrays.sort(w);

        int best = Integer.MAX_VALUE;
        for (int right = k - 1; right < n; right++) {
            best = Math.min(best, w[right] - w[right - k + 1]);
        }
        System.out.println(best);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N) để sắp xếp, O(N) để duyệt.

**Lỗi thường gặp**

- Dùng `right - k` làm đầu trái. Cửa sổ đó chứa K + 1 viên ngọc.
- Lấy K viên nhẹ nhất. Nhóm có độ chênh nhỏ nhất có thể nằm ở bất kỳ đâu trong thứ tự đã sắp xếp.

## Lời giải 3.3: Vòng cổ dài nhất

**Ý tưởng.** Bây giờ độ chênh cho phép D là cố định, còn kích thước cửa sổ thay đổi. Mỗi bước ta dịch `right` thêm một vị trí. Chừng nào độ chênh còn lớn hơn D, ta dịch `left` về phía trước. Khi đó cửa sổ là đoạn hợp lệ dài nhất kết thúc tại `right`.

**Thay đổi so với 3.2**

```diff
- int k = nextInt();
+ int d = nextInt();
- int best = Integer.MAX_VALUE;
- for (int right = k - 1; right < n; right++) {
-     best = Math.min(best, w[right] - w[right - k + 1]);
+ int best = 0;
+ int left = 0;
+ for (int right = 0; right < n; right++) {
+     while (w[right] - w[left] > d) left++;
+     best = Math.max(best, right - left + 1);
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;
import java.util.Arrays;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        int d = nextInt();
        int[] w = new int[n];
        for (int i = 0; i < n; i++) {
            w[i] = nextInt();
        }

        Arrays.sort(w);

        int best = 0;
        int left = 0;
        for (int right = 0; right < n; right++) {
            while (w[right] - w[left] > d) left++;
            best = Math.max(best, right - left + 1);
        }
        System.out.println(best);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N) để sắp xếp. Phần duyệt là O(N) vì `left` chỉ tiến về phía trước, tổng cộng nhiều nhất N bước.

**Lỗi thường gặp**

- Dùng `>= d` trong điều kiện `while`. Độ chênh đúng bằng D là hợp lệ.
- Đặt lại `left` về 0 với mỗi `right`, khiến phần duyệt thành O(N²).

## Lời giải 3.4: Có bao nhiêu đôi hoa tai?

**Ý tưởng.** Giữ nguyên cửa sổ đó. Khi cửa sổ kết thúc tại `right`, các viên ở vị trí từ `left` đến `right - 1` chính là tất cả những viên đứng trước viên cuối cửa sổ và chênh với nó không quá D. Ta cộng thêm `right - left` cặp, và mỗi cặp được đếm đúng một lần, tại đầu phải của nó.

**Thay đổi so với 3.3**

```diff
- int best = 0;
+ long pairs = 0;
- best = Math.max(best, right - left + 1);
+ pairs += right - left;
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;
import java.util.Arrays;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        int d = nextInt();
        int[] w = new int[n];
        for (int i = 0; i < n; i++) {
            w[i] = nextInt();
        }

        Arrays.sort(w);

        long pairs = 0;
        int left = 0;
        for (int right = 0; right < n; right++) {
            while (w[right] - w[left] > d) left++;
            pairs += right - left;
        }
        System.out.println(pairs);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N) để sắp xếp, O(N) để duyệt.

**Lỗi thường gặp**

- Lưu đáp án trong biến `int`. Với 500000 viên nặng bằng nhau, có 124999750000 cặp.
- Cộng `right - left + 1`, tức là ghép mỗi viên ngọc với chính nó.

## Lời giải 3.5: Hộp quà

**Ý tưởng.** Viên nhẹ nhất chưa xếp phải nằm trong một hộp nào đó. Cách tốt nhất là xếp vào hộp ấy mọi viên chênh với nó không quá D, vì bỏ lại viên nào cũng không có lợi. Vậy khi độ chênh vượt quá D, ta đóng hộp và mở hộp mới tại `right`. Thay vì nhích dần, `left` nhảy thẳng đến `right`.

**Thay đổi so với 3.4**

```diff
- long pairs = 0;
+ int boxes = 1;
- while (w[right] - w[left] > d) left++;
- pairs += right - left;
+ if (w[right] - w[left] > d) {
+     boxes++;
+     left = right;
+ }
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;
import java.util.Arrays;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        int d = nextInt();
        int[] w = new int[n];
        for (int i = 0; i < n; i++) {
            w[i] = nextInt();
        }

        Arrays.sort(w);

        int boxes = 1;
        int left = 0;
        for (int right = 0; right < n; right++) {
            if (w[right] - w[left] > d) {
                boxes++;
                left = right;
            }
        }
        System.out.println(boxes);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N) để sắp xếp, O(N) để duyệt.

**Lỗi thường gặp**

- So sánh mỗi viên với viên liền trước thay vì với viên đầu tiên trong hộp. Với các khối lượng 1, 3, 5, 7 và D = 2, mọi khoảng cách liền kề đều hợp lệ, nhưng vẫn cần hai hộp.
- Bắt đầu đếm từ 0 hộp, tức là quên mất hộp đầu tiên.

---

# Nhóm 4: Ngôi sao mờ dần

## Lời giải 4.1: Sắp xếp nhật ký sao

**Ý tưởng.** Sắp xếp trộn chia mảng làm đôi, sắp xếp từng nửa, rồi trộn hai nửa đã sắp xếp bằng cách liên tục lấy phần tử nhỏ hơn trong hai phần tử đứng đầu. Có khoảng log₂ N mức, và mỗi mức tốn O(N) công việc.

Trong mã nguồn, đoạn cần xử lý bao gồm `lo` nhưng không bao gồm `hi`, nên hai nửa là `[lo, mid)` và `[mid, hi)`.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    static int[] b;
    static int[] tmp;

    static void mergeSort(int lo, int hi) {
        if (hi - lo < 2) return;
        int mid = (lo + hi) / 2;
        mergeSort(lo, mid);
        mergeSort(mid, hi);

        int i = lo, j = mid;
        for (int k = lo; k < hi; k++) {
            if (j == hi || (i < mid && b[i] <= b[j])) {
                tmp[k] = b[i++];
            } else {
                tmp[k] = b[j++];
            }
        }
        System.arraycopy(tmp, lo, b, lo, hi - lo);
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        b = new int[n];
        tmp = new int[n];
        for (int i = 0; i < n; i++) {
            b[i] = nextInt();
        }

        mergeSort(0, n);

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) out.append(' ');
            out.append(b[i]);
        }
        System.out.println(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ thêm O(N).

**Lỗi thường gặp**

- Dùng sắp xếp nổi bọt của Nhóm 1. Với N = 500000, nó cần tới 125 tỉ phép so sánh, kể cả khi mỗi lượt được rút ngắn.
- Trong mỗi lần gọi hàm, tạo một mảng mới có kích thước N thay vì kích thước của đoạn đang xét. Khi đó riêng việc cấp phát bộ nhớ đã tốn O(N²).
- Quên sao chép các phần tử còn lại khi một nửa đã hết. Vòng lặp `for` duy nhất với điều kiện `j == hi` xử lý được cả hai trường hợp.

## Lời giải 4.2: Cặp mờ dần

**Ý tưởng.** Trong lúc trộn, mọi phần tử của nửa trái đều thuộc về đêm sớm hơn mọi phần tử của nửa phải. Khi một phần tử bên phải được lấy ra trước khi nửa trái hết, nó nhỏ hơn cả `mid - i` phần tử bên trái còn đang chờ. Mỗi phần tử đó tạo thành một cặp mờ dần với nó.

**Thay đổi so với 4.1**

```diff
+ static long pairs = 0;
+ pairs += mid - i;
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    static int[] b;
    static int[] tmp;
    static long pairs = 0;

    static void mergeSort(int lo, int hi) {
        if (hi - lo < 2) return;
        int mid = (lo + hi) / 2;
        mergeSort(lo, mid);
        mergeSort(mid, hi);

        int i = lo, j = mid;
        for (int k = lo; k < hi; k++) {
            if (j == hi || (i < mid && b[i] <= b[j])) {
                tmp[k] = b[i++];
            } else {
                pairs += mid - i;
                tmp[k] = b[j++];
            }
        }
        System.arraycopy(tmp, lo, b, lo, hi - lo);
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        b = new int[n];
        tmp = new int[n];
        for (int i = 0; i < n; i++) {
            b[i] = nextInt();
        }

        mergeSort(0, n);

        System.out.println(pairs);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ thêm O(N).

**Lỗi thường gặp**

- Đổi `b[i] <= b[j]` thành `b[i] < b[j]`. Khi đó các số đo bằng nhau cũng bị đếm là cặp mờ dần.
- Lưu đáp án trong biến `int`. Một ngôi sao mờ đi mỗi đêm cho 124999750000 cặp với N = 500000.

## Lời giải 4.3: Mờ mạnh

**Ý tưởng.** Bước trộn so sánh `b[i]` với `b[j]`, nhưng bây giờ ta cần `b[i] - b[j] > D`, là một điều kiện khác. Vì vậy ta đếm trước rồi mới trộn. Cả hai nửa đều đã sắp xếp, nên khi `b[i]` tăng, số phần tử bên phải nhỏ hơn `b[i] - D` chỉ có thể tăng hoặc giữ nguyên. Chỉ cần một con trỏ `p` không bao giờ lùi lại.

**Thay đổi so với 4.2**

```diff
+ static int d;
+ d = nextInt();
+ int p = mid;
+ for (int i = lo; i < mid; i++) {
+     while (p < hi && (long) b[i] - b[p] > d) p++;
+     pairs += p - mid;
+ }
- pairs += mid - i;
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    static int d;
    static int[] b;
    static int[] tmp;
    static long pairs = 0;

    static void mergeSort(int lo, int hi) {
        if (hi - lo < 2) return;
        int mid = (lo + hi) / 2;
        mergeSort(lo, mid);
        mergeSort(mid, hi);

        // Count: for each left element, how many right elements are lower by more than d?
        int p = mid;
        for (int i = lo; i < mid; i++) {
            while (p < hi && (long) b[i] - b[p] > d) p++;
            pairs += p - mid;
        }

        // Merge, exactly as in 4.1.
        int i = lo, j = mid;
        for (int k = lo; k < hi; k++) {
            if (j == hi || (i < mid && b[i] <= b[j])) {
                tmp[k] = b[i++];
            } else {
                tmp[k] = b[j++];
            }
        }
        System.arraycopy(tmp, lo, b, lo, hi - lo);
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        d = nextInt();
        b = new int[n];
        tmp = new int[n];
        for (int i = 0; i < n; i++) {
            b[i] = nextInt();
        }

        mergeSort(0, n);

        System.out.println(pairs);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N). Vòng lặp đếm tốn O(hi - lo) cho mỗi lần gọi vì `p` chỉ tiến về phía trước.

**Lỗi thường gặp**

- Viết điều kiện là `b[i] > b[p] + d` với các giá trị `int`. Tổng có thể lên đến 3000000000 và bị tràn số. Hãy dùng `long`.
- Đặt lại `p` về `mid` với mỗi `i`, khiến việc đếm thành O(N²).
- Dùng `>= d`. Mức mờ phải thực sự lớn hơn D.

## Lời giải 4.4: Báo cáo từng đêm

**Ý tưởng.** Vòng lặp đếm vốn đã xét từng phần tử bên trái một. Thay vì cộng `p - mid` vào một tổng chung, ta cộng vào bộ đếm của đêm đó. Việc sắp xếp làm các số đo đổi vị trí, nên ta phải nhớ mỗi số đo thuộc về đêm nào. Cách đơn giản nhất là giữ nguyên `b` và sắp xếp mảng `id` chứa số thứ tự các đêm theo độ sáng của chúng.

**Thay đổi so với 4.3**

```diff
- static long pairs = 0;
+ static int[] id;
+ static int[] later;
- while (p < hi && (long) b[i] - b[p] > d) p++;
- pairs += p - mid;
+ while (p < hi && (long) b[id[i]] - b[id[p]] > d) p++;
+ later[id[i]] += p - mid;
- if (j == hi || (i < mid && b[i] <= b[j])) {
-     tmp[k] = b[i++];
+ if (j == hi || (i < mid && b[id[i]] <= b[id[j]])) {
+     tmp[k] = id[i++];
- tmp[k] = b[j++];
+ tmp[k] = id[j++];
- System.arraycopy(tmp, lo, b, lo, hi - lo);
+ System.arraycopy(tmp, lo, id, lo, hi - lo);
+ id = new int[n];
+ later = new int[n];
+ id[i] = i;
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    static int d;
    static int[] b;
    static int[] id;      // night numbers, sorted by brightness
    static int[] tmp;
    static int[] later;   // later[x] = later nights dimmer than night x by more than d

    static void mergeSort(int lo, int hi) {
        if (hi - lo < 2) return;
        int mid = (lo + hi) / 2;
        mergeSort(lo, mid);
        mergeSort(mid, hi);

        // Count: for each left element, how many right elements are lower by more than d?
        int p = mid;
        for (int i = lo; i < mid; i++) {
            while (p < hi && (long) b[id[i]] - b[id[p]] > d) p++;
            later[id[i]] += p - mid;
        }

        // Merge the night numbers by brightness.
        int i = lo, j = mid;
        for (int k = lo; k < hi; k++) {
            if (j == hi || (i < mid && b[id[i]] <= b[id[j]])) {
                tmp[k] = id[i++];
            } else {
                tmp[k] = id[j++];
            }
        }
        System.arraycopy(tmp, lo, id, lo, hi - lo);
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        d = nextInt();
        b = new int[n];
        id = new int[n];
        tmp = new int[n];
        later = new int[n];
        for (int i = 0; i < n; i++) {
            b[i] = nextInt();
            id[i] = i;
        }

        mergeSort(0, n);

        StringBuilder out = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) out.append(' ');
            out.append(later[i]);
        }
        System.out.println(out);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ thêm O(N).

**Lỗi thường gặp**

- Viết `later[i]` thay vì `later[id[i]]`. Vị trí trong mảng đã sắp xếp không phải là số thứ tự của đêm.
- Dùng `HashMap` ánh xạ từ độ sáng sang số đếm. Hai đêm có cùng độ sáng vẫn có thể có đáp án khác nhau.

## Lời giải 4.5: Mờ kép

**Ý tưởng.** Xét đêm đứng giữa `j`. Nếu có `earlier[j]` đêm trước nó sáng hơn quá D, và `later[j]` đêm sau nó mờ hơn quá D, thì đêm `j` đứng giữa trong `earlier[j] · later[j]` bộ ba mờ kép. Cộng giá trị này trên mọi đêm.

`later` lấy từ Bài 4.4. `earlier` được tính đối xứng: với mỗi phần tử bên phải, đếm số phần tử bên trái lớn hơn nó quá D.

**Thay đổi so với 4.4**

```diff
+ static int[] earlier;
+ int q = lo;
+ for (int j = mid; j < hi; j++) {
+     while (q < mid && (long) b[id[q]] - b[id[j]] <= d) q++;
+     earlier[id[j]] += mid - q;
+ }
+ earlier = new int[n];
+ long triples = 0;
+ triples += (long) earlier[i] * later[i];
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StreamTokenizer;

public class Main {

    static StreamTokenizer in =
            new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));

    static int nextInt() throws IOException {
        in.nextToken();
        return (int) in.nval;
    }

    static int d;
    static int[] b;
    static int[] id;       // night numbers, sorted by brightness
    static int[] tmp;
    static int[] later;    // later[x] = later nights dimmer than night x by more than d
    static int[] earlier;  // earlier[x] = earlier nights brighter than night x by more than d

    static void mergeSort(int lo, int hi) {
        if (hi - lo < 2) return;
        int mid = (lo + hi) / 2;
        mergeSort(lo, mid);
        mergeSort(mid, hi);

        // Count: for each left element, how many right elements are lower by more than d?
        int p = mid;
        for (int i = lo; i < mid; i++) {
            while (p < hi && (long) b[id[i]] - b[id[p]] > d) p++;
            later[id[i]] += p - mid;
        }

        // Mirror count: for each right element, how many left elements are higher by more than d?
        int q = lo;
        for (int j = mid; j < hi; j++) {
            while (q < mid && (long) b[id[q]] - b[id[j]] <= d) q++;
            earlier[id[j]] += mid - q;
        }

        // Merge the night numbers by brightness.
        int i = lo, j = mid;
        for (int k = lo; k < hi; k++) {
            if (j == hi || (i < mid && b[id[i]] <= b[id[j]])) {
                tmp[k] = id[i++];
            } else {
                tmp[k] = id[j++];
            }
        }
        System.arraycopy(tmp, lo, id, lo, hi - lo);
    }

    public static void main(String[] args) throws IOException {
        int n = nextInt();
        d = nextInt();
        b = new int[n];
        id = new int[n];
        tmp = new int[n];
        later = new int[n];
        earlier = new int[n];
        for (int i = 0; i < n; i++) {
            b[i] = nextInt();
            id[i] = i;
        }

        mergeSort(0, n);

        long triples = 0;
        for (int i = 0; i < n; i++) {
            triples += (long) earlier[i] * later[i];
        }
        System.out.println(triples);
    }
}
```

**Độ phức tạp.** Thời gian O(N log N), bộ nhớ thêm O(N).

**Lỗi thường gặp**

- Viết `earlier[i] * later[i]` mà không ép kiểu sang `long`. Tích có thể lớn hơn 60 tỉ, và `int` bị tràn số ngay trước khi cộng.
- Chỉ kiểm tra đêm đầu và đêm cuối chênh nhau quá D. Cả hai bước mờ đều phải lớn hơn D.
- Thử mọi bộ ba. Ngay cả với N = 5000 cũng đã có khoảng 20 tỉ bộ ba.
