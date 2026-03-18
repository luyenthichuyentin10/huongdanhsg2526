## 🚦 Bài 2: Hệ thống đèn LED (Đề tham khảo HCM 25-26)
<br>
<div class="step-card border-blue">
<div class="step-badge bg-blue">Phân tích đề bài</div>

**Yêu cầu:** Cho $N$ đèn LED với công suất $A_i$. Tìm một tập hợp con sao cho tổng công suất chia hết cho $K$, đạt giá trị lớn nhất và $\ge K$.
<div class="important-note">

**📌 Dạng bài:** Quy hoạch động
</div>
</div>

<div class="step-card border-orange">
<div class="step-badge bg-orange">Cách 1: Sinh tập con / Backtracking (Subtask 1: N ≤ 20)</div>

### 💡 Ý tưởng Subtask 1 (30% Điểm)
Với $N \le 20$, số lượng tập con có thể tạo ra là $2^{20} \approx 10^6$. Ta hoàn toàn có thể dùng Đệ quy quay lui (Backtracking) hoặc Duyệt bit (Bitmask) để sinh ra mọi tập hợp con có thể. Tính tổng của từng tập, kiểm tra điều kiện chia hết cho $K$ và cập nhật giá trị Max.

<pre class="pseudocode">
<span class="var">Max_Sum</span> = <span class="val">0</span>
<span class="kw">HÀM</span> <span class="fn">Backtrack</span>(<span class="var">i</span>, <span class="var">Current_Sum</span>):
    <span class="kw">NẾU</span> (<span class="var">i</span> > <span class="var">N</span>) <span class="kw">THÌ</span>:
        <span class="kw">NẾU</span> (<span class="var">Current_Sum</span> % <span class="var">K</span> == <span class="val">0</span> <span class="kw">VÀ</span> <span class="var">Current_Sum</span> >= <span class="var">K</span>) <span class="kw">THÌ</span>:
            <span class="var">Max_Sum</span> = <span class="fn">MAX</span>(<span class="var">Max_Sum</span>, <span class="var">Current_Sum</span>)
        <span class="kw">TRẢ VỀ</span>
    
    <span class="com">// Nhánh 1: Không chọn đèn thứ i</span>
    <span class="fn">Backtrack</span>(<span class="var">i</span> + <span class="val">1</span>, <span class="var">Current_Sum</span>)
    <span class="com">// Nhánh 2: Chọn đèn thứ i</span>
    <span class="fn">Backtrack</span>(<span class="var">i</span> + <span class="val">1</span>, <span class="var">Current_Sum</span> + <span class="var">A</span>[<span class="var">i</span>])
</pre>
**Đánh giá:** Thuật toán chạy $O(2^N)$, qua dễ dàng Subtask 1 nhưng sẽ TLE ngay lập tức nếu $N=1000$.
</div>

<div class="step-card border-green">
<div class="step-badge bg-green">Cách 2: Tính chất chẵn lẻ (Subtask 2: K = 2)</div>

### 💡 Ý tưởng Subtask 2 (20% Điểm)
Khi $K = 2$, yêu cầu "chia hết cho 2" đồng nghĩa với việc tìm **Tổng chẵn lớn nhất**. 
Ta làm cực kỳ đơn giản trong $O(N)$:
1. Cộng tổng tất cả các phần tử $A_i$ lại thành $S$.
2. Nếu $S$ chẵn $\rightarrow$ Đó chính là đáp án.
3. Nếu $S$ lẻ $\rightarrow$ Ta chỉ việc loại bỏ ra **1 phần tử lẻ nhỏ nhất** trong mảng để $S$ biến thành chẵn.

<pre class="pseudocode">
<span class="var">S</span> = <span class="val">0</span>, <span class="var">Min_Odd</span> = <span class="val">VÔ CỰC</span>
<span class="kw">LẶP</span> <span class="var">i</span> từ <span class="val">1</span> <span class="kw">ĐẾN</span> <span class="var">N</span>:
    <span class="var">S</span> = <span class="var">S</span> + <span class="var">A</span>[<span class="var">i</span>]
    <span class="kw">NẾU</span> (<span class="var">A</span>[<span class="var">i</span>] % <span class="val">2</span> != <span class="val">0</span>) <span class="kw">THÌ</span>:
        <span class="var">Min_Odd</span> = <span class="fn">MIN</span>(<span class="var">Min_Odd</span>, <span class="var">A</span>[<span class="var">i</span>])

<span class="kw">NẾU</span> (<span class="var">S</span> % <span class="val">2</span> == <span class="val">1</span>) <span class="kw">THÌ</span> <span class="var">S</span> = <span class="var">S</span> - <span class="var">Min_Odd</span>
<span class="kw">XUẤT</span> <span class="var">S</span>
</pre>
</div>

<div class="step-card border-blue">
<div class="step-badge bg-blue">Cách 3: Quy hoạch động cái túi (Subtask 3: Tổng ≤ 10^4)</div>

### 💡 Ý tưởng Subtask 3 (20% Điểm)
Tổng công suất rất nhỏ ($\le 10^4$). Ta có thể dùng mảng đánh dấu `dp[s]` (Đúng/Sai) để lưu xem có thể tạo ra tổng bằng $s$ hay không.
Đây chính là bài toán **Cái túi (Knapsack) 1 chiều**.
Cuối cùng, duyệt ngược từ $s = 10^4$ về $0$, tìm tổng $s$ đầu tiên thỏa mãn `dp[s] == True` và `s % K == 0`.

<pre class="pseudocode">
<span class="var">DP</span> = <span class="fn">Mang</span>(10005, <span class="kw">SAI</span>)
<span class="var">DP</span>[<span class="val">0</span>] = <span class="kw">ĐÚNG</span>

<span class="kw">LẶP</span> <span class="var">i</span> từ <span class="val">1</span> <span class="kw">ĐẾN</span> <span class="var">N</span>:
    <span class="kw">LẶP</span> <span class="var">s</span> từ <span class="val">10000</span> <span class="kw">GIẢM VỀ</span> <span class="var">A</span>[<span class="var">i</span>]:
        <span class="kw">NẾU</span> (<span class="var">DP</span>[<span class="var">s</span> - <span class="var">A</span>[<span class="var">i</span>]] == <span class="kw">ĐÚNG</span>) <span class="kw">THÌ</span> <span class="var">DP</span>[<span class="var">s</span>] = <span class="kw">ĐÚNG</span>
</pre>
**Đánh giá:** Chạy với $O(N \times \text{Tổng MAX}) \approx 10^7$ phép tính. Nhưng qua Subtask 4 tổng có thể lên tới $10^{12}$, mảng DP sẽ tràn bộ nhớ.
</div>

<div class="step-card border-purple">
<div class="step-badge bg-purple">Cách 4: DP theo Số dư Modulo (Subtask 4 - 100% Điểm)</div>

### 💡 Ý tưởng Tối ưu Tuyệt đối (O(N * K))
Thay vì lưu `DP[Tổng]`, ta nhận thấy mục tiêu cốt lõi là chia hết cho $K$. Vậy ta chỉ cần quan tâm đến **SỐ DƯ**.
Gọi `DP[r]` là **Tổng công suất lớn nhất** có số dư bằng $r$ khi chia cho $K$.
Mảng DP lúc này chỉ có đúng $K$ phần tử (từ `DP[0]` đến `DP[K-1]`).

**Công thức chuyển trạng thái:** Khi duyệt đến đèn có công suất $x$, nếu ta cộng $x$ vào một tập hợp đang có số dư $r$, thì tổng mới sẽ có số dư là $(r + x) \pmod K$. 
Do đó, tổng mới đạt được sẽ là: `DP_mới[(r + x) % K] = MAX(..., DP_cũ[r] + x)`.

<pre class="pseudocode">
<span class="var">DP</span> = <span class="fn">Mang</span>(K, -<span class="val">VÔ CỰC</span>)
<span class="var">DP</span>[<span class="val">0</span>] = <span class="val">0</span> <span class="com">// Ban đầu chưa chọn gì, tổng = 0, số dư = 0</span>

<span class="kw">LẶP</span> <span class="var">i</span> từ <span class="val">1</span> <span class="kw">ĐẾN</span> <span class="var">N</span>:
    <span class="var">Next_DP</span> = <span class="fn">Copy</span>(<span class="var">DP</span>) <span class="com">// Dùng mảng tạm để không cộng dồn phần tử i nhiều lần</span>
    <span class="kw">LẶP</span> số dư <span class="var">r</span> từ <span class="val">0</span> <span class="kw">ĐẾN</span> <span class="var">K</span> - <span class="val">1</span>:
        <span class="kw">NẾU</span> (<span class="var">DP</span>[<span class="var">r</span>] ≠ -<span class="val">VÔ CỰC</span>) <span class="kw">THÌ</span>:
            <span class="var">new_r</span> = (<span class="var">r</span> + <span class="var">A</span>[<span class="var">i</span>]) % <span class="var">K</span>
            <span class="var">Next_DP</span>[<span class="var">new_r</span>] = <span class="fn">MAX</span>(<span class="var">Next_DP</span>[<span class="var">new_r</span>], <span class="var">DP</span>[<span class="var">r</span>] + <span class="var">A</span>[<span class="var">i</span>])
    <span class="var">DP</span> = <span class="var">Next_DP</span>

<span class="kw">NẾU</span> (<span class="var">DP</span>[<span class="val">0</span>] > <span class="val">0</span>) <span class="kw">XUẤT</span> <span class="var">DP</span>[<span class="val">0</span>] <span class="com">// Lấy tổng lớn nhất có số dư = 0</span>
</pre>
**Đánh giá:** Thuật toán nén không gian trạng thái từ $O(\text{Tổng})$ xuống chỉ còn $O(K)$. Thời gian $O(N \times K) \approx 10^5$ phép tính, chạy chớp mắt 0.01s lấy trọn vẹn 100% điểm.
</div>

<div class="step-card border-purple">
    <div class="step-badge bg-purple">Tổng kết: So sánh & Đánh giá 4 phương pháp</div>
    
<p>Bài toán <b>Hệ thống đèn LED</b> là một ví dụ hoàn hảo về hành trình tiến hóa của thuật toán. Việc nén không gian trạng thái từ "Tổng giá trị" xuống "Số dư" chính là chìa khóa để đạt điểm tuyệt đối. Dưới đây là bảng so sánh chi tiết:</p>

<div class="table-wrapper">
        <table class="algo-table" style="font-size: 0.85rem;">
            <thead>
                <tr>
                    <th style="width: 12%;">Tiêu chí</th>
                    <th style="width: 22%; background-color: #f97316; color: white;">1. Sinh tập con (Backtrack)</th>
                    <th style="width: 22%; background-color: #22c55e; color: white;">2. Tính chẵn lẻ (Toán học)</th>
                    <th style="width: 22%; background-color: #3b82f6; color: white;">3. DP Cái túi (Theo Tổng)</th>
                    <th style="width: 22%; background-color: #a855f7; color: white;">4. DP Modulo (Theo Số dư)</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td class="td-label">Ý tưởng cốt lõi</td>
                    <td>Thử chọn/không chọn cho từng bóng đèn. Tính tổng và kiểm tra điều kiện.</td>
                    <td>(Chỉ áp dụng K=2). Lấy tổng toàn bộ. Nếu lẻ thì hi sinh trừ đi 1 bóng đèn lẻ nhỏ nhất.</td>
                    <td>Dùng mảng <code>DP[s] = True/False</code> để lưu xem có thể tạo ra tổng công suất bằng <code>s</code> hay không.</td>
                    <td>Dùng mảng <code>DP[r] = Tổng Max</code> để lưu tổng lớn nhất có số dư <code>r</code> khi chia cho K.</td>
                </tr>
                <tr>
                    <td class="td-label">Độ phức tạp Thời gian</td>
                    <td><b>$O(2^N)$</b><br>(Tăng theo cấp số nhân)</td>
                    <td><b>$O(N)$</b><br>(Chỉ cần duyệt mảng 1 lần)</td>
                    <td><b>$O(N \times \text{Tổng MAX})$</b><br>(Phụ thuộc vào giá trị của đèn)</td>
                    <td><b>$O(N \times K)$</b><br>(Hoàn toàn không phụ thuộc vào công suất)</td>
                </tr>
                <tr>
                    <td class="td-label">Độ phức tạp Bộ nhớ</td>
                    <td>$O(N)$<br>(Stack đệ quy)</td>
                    <td>$O(1)$<br>(Chỉ cần vài biến int)</td>
                    <td>$O(\text{Tổng MAX})$<br>(Mảng DP lên tới hàng vạn phần tử)</td>
                    <td><b>$O(K)$</b><br>(Mảng DP chỉ có đúng K phần tử)</td>
                </tr>
                <tr>
                    <td class="td-label">Giới hạn qua test</td>
                    <td>Subtask 1 ($N \le 20$)</td>
                    <td>Subtask 2 ($K = 2$)</td>
                    <td>Subtask 3 (Tổng $\le 10^4$)</td>
                    <td><b>100% Điểm (Subtask 4)</b></td>
                </tr>
                <tr>
                    <td class="td-label">Bài học</td>
                    <td>Rèn luyện kỹ năng đệ quy quay lui / duyệt bit cơ bản. Dùng để "chống cháy" lấy điểm.</td>
                    <td>Kỹ năng nhận diện và bóc tách các trường hợp đặc biệt bằng Toán học.</td>
                    <td>Ôn tập quy hoạch động cơ bản: Dùng mảng 1 chiều đánh dấu trạng thái.</td>
                    <td>Cảnh giới cao của DP: <b>Nén trạng thái</b>. Chuyển từ việc quan tâm "Giá trị" sang quan tâm "Tính chất" (Số dư).</td>
                </tr>
            </tbody>
        </table>
    </div>
</div>