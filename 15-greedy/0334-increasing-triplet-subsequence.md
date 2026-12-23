# 334. Increasing Triplet Subsequence

- **Link đề bài:** https://leetcode.com/problems/increasing-triplet-subsequence/
- **Độ khó:** Medium
- **Chủ đề:** Array, Greedy
- **Ngày làm:** 2026-12-23

---

## 1. Tóm tắt đề bài & Ràng buộc
- **Yêu cầu:** Cho mảng số nguyên `nums`. Trả về `True` nếu tồn tại bộ 3 chỉ số `(i, j, k)` thỏa mãn `i < j < k` và `nums[i] < nums[j] < nums[k]` (dãy con tăng ngặt độ dài 3). Ngược lại trả về `False`.
- **Constraints cần chú ý:**
  - `1 <= nums.length <= 5 * 10^5` → cần thuật toán `O(n)` (duyệt 3 vòng lặp `O(n^3)` hoặc `O(n^2)` đều sẽ bị TLE).
  - `-2^31 <= nums[i] <= 2^31 - 1` → có thể chứa số âm, số `0`, và số trùng lặp; cần khởi tạo ngưỡng bằng `+∞` (`float("inf")`).
  - **Follow-up:** Giải trong **`O(n)` Time** và **`O(1)` Space** (cách làm bên dưới đạt tối ưu này).

---

## 2. Ý tưởng (Intuition)
- **Trực giác cốt lõi (Greedy):** Chỉ cần duyệt mảng từ trái sang phải một lần và duy trì **2 ngưỡng nhỏ nhất có thể**:
  - `first`: giá trị **nhỏ nhất** từng gặp từ đầu mảng đến hiện tại (ứng viên tốt nhất cho phần tử thứ 1).
  - `second`: giá trị **nhỏ nhất** mà **có ít nhất một phần tử nhỏ hơn nó đứng trước** (ứng viên tốt nhất cho phần tử thứ 2).
- Khi ta giữ cho `first` và `second` càng nhỏ càng tốt, khả năng tìm được một phần tử thứ 3 `num > second` ở phía sau sẽ càng lớn.
- Với mỗi `num` trong `nums`:
  1. Nếu `num <= first`: cập nhật `first = num` (tìm được phần tử đầu nhỏ hơn hoặc bằng).
  2. Ngược lại, nếu `num <= second`: cập nhật `second = num` (lúc này chắc chắn `num > first`, nên đã tồn tại một cặp tăng độ dài 2 kết thúc tại `num`, và nó có phần tử thứ 2 nhỏ hơn hoặc bằng `second` cũ).
  3. Ngược lại (`num > second`): **đã tìm thấy bộ ba tăng ngặt** → `return True` ngay lập tức.
- **Vì sao cập nhật `first` sau khi `second` đã có giá trị vẫn đúng?**
  - Dù `first` bị ghi đè bởi một số nhỏ hơn nằm **sau** `second`, sự tồn tại của `second` vẫn chứng minh rằng trước đó **đã từng có** một `prev_first < second` hợp lệ về thứ tự chỉ số.
  - Do đó, khi gặp `num > second`, bộ ba `(prev_first, second, num)` chắc chắn hợp lệ. Việc hạ `first` chỉ giúp mở ra cơ hội hạ `second` thấp hơn về sau (nếu gặp số nằm giữa `first` mới và `second`).
- **Vì sao phải dùng `<=` thay vì `<`?**
  - Đề bài yêu cầu **tăng ngặt** (`nums[i] < nums[j] < nums[k]`). Nếu dùng `<`, các phần tử bằng nhau (như `[1, 1, 2]`) sẽ lọt xuống nhánh `elif` và gán nhầm `second = 1`, dẫn tới trả về `True` sai.

---

## 3. Minh họa từng bước (Dry Run)
- **Ví dụ chính:** `nums = [2, 1, 5, 0, 4, 6]`
  - Khởi tạo: `first = inf`, `second = inf`
  - **Bước 1 (`num = 2`):** `2 <= inf` → `first = 2`, `second = inf`
  - **Bước 2 (`num = 1`):** `1 <= 2` → `first = 1`, `second = inf`
  - **Bước 3 (`num = 5`):** `5 <= 1` (sai), `5 <= inf` (đúng) → `first = 1`, `second = 5`
  - **Bước 4 (`num = 0`):** `0 <= 1` → `first = 0`, `second = 5` *(cặp `(1, 5)` vẫn được bảo toàn ngầm)*
  - **Bước 5 (`num = 4`):** `4 <= 0` (sai), `4 <= 5` (đúng) → `first = 0`, `second = 4` *(hạ `second` từ `5` xuống `4` nhờ `0`)*
  - **Bước 6 (`num = 6`):** `6 <= 0` (sai), `6 <= 4` (sai) → vào `else` → trả về `True` (bộ ba `(0, 4, 6)`)
- **Output:** `True`

- **Ví dụ bẫy (minh họa `first` bị ghi đè sau `second`):** `nums = [2, 5, 0, 6]`
  - `num = 2` → `first = 2`, `second = inf`
  - `num = 5` → `first = 2`, `second = 5`
  - `num = 0` → `first = 0`, `second = 5`
  - `num = 6` → `6 > 0` và `6 > 5` → trả về `True` *(bộ ba hợp lệ thực tế là `(2, 5, 6)`, không phải `(0, 5, 6)`!)*

---

## 4. Code

```python
class Solution(object):
    def increasingTriplet(self, nums):
        """
        :type nums: List[int]
        :rtype: bool
        """
        first=float("inf")
        second=float('inf')
        for num in nums:
            if (num<=first):
                first=num
            elif (num<=second):
                second =num
            else: return True
        return False
```

---

## 5. Độ phức tạp
- **Time Complexity:** `O(n)` — duyệt qua mảng `nums` tối đa 1 lần; mỗi vòng lặp chỉ thực hiện tối đa 2 phép so sánh và 1 phép gán `O(1)` (có thể dừng sớm khi gặp đáp án).
- **Space Complexity:** `O(1)` — chỉ sử dụng 2 biến cố định `first` và `second`.

---

## 6. Edge Cases & Ghi chú mở rộng
- **Edge cases dễ sai:**
  - **Phần tử trùng lặp** (VD: `[1, 1, 2]`, `[2, 2, 2]`, `[1, 2, 2, 2]`): nhờ điều kiện `<=`, số bằng `first` không bị đẩy sang `second`, và số bằng `second` không lọt vào `else` → trả về `False` chính xác.
  - **Mảng có ít hơn 3 phần tử** (VD: `[1]`, `[1, 2]`): không đủ phần tử để kích hoạt nhánh `else` → trả về `False`.
  - **Mảng giảm dần** (VD: `[5, 4, 3, 2, 1]`): `first` liên tục bị giảm, `second` mãi là `inf` → trả về `False`.
  - **Số âm hoặc giá trị lớn sát biên `2^31 - 1`:** `float("inf")` luôn lớn hơn mọi số nguyên hợp lệ nên không cần lo chọn hằng số sentinel bị thiếu.
  - **Không dùng trực tiếp `(first, second, num)` để in bộ ba:** thuật toán chỉ kiểm tra *sự tồn tại*; khi `return True`, `first` hiện tại có thể nằm sau `second` (như ví dụ `[2, 5, 0, 6]`).
- **Pattern & Liên hệ mở rộng:**
  - **Cách tiếp cận dễ nghĩ hơn (`O(n)` Space):** tạo mảng `left_min[i]` (min từ `0..i`) và `right_max[i]` (max từ `i..n-1`), kiểm tra có tồn tại `i` sao cho `left_min[i] < nums[i] < right_max[i]` hay không.
  - **Tổng quát hóa lên dãy con tăng độ dài `k`:** chính là bài toán **LIS (Longest Increasing Subsequence)** dùng mảng `tails` + Binary Search (độ phức tạp `O(n log k)` Time, `O(k)` Space). Với `k = 3`, `tails` chỉ dài tối đa 2 nên ta rút gọn thành 2 biến `first`, `second`.
  - **Style Python (PEP 8):** có thể bỏ dấu ngoặc quanh điều kiện `if`/`elif`, thống nhất dấu nháy cho `float('inf')`, và tách `else:` xuống dòng để code dễ đọc hơn.
