# 238. Product of Array Except Self

- **Link:** https://leetcode.com/problems/product-of-array-except-self/
- **Độ khó:** Medium
- **Chủ đề:** Array, Prefix Sum (Prefix / Suffix Product)
- **Nguồn / Lộ trình:** LeetCode 75 / Blind 75 / Top Interview 150
- **Ngày làm:** 2026-12-21

---

## 1. Tóm tắt đề bài & Ràng buộc
- **Yêu cầu:** Cho mảng số nguyên `nums`. Trả về mảng `answer` sao cho `answer[i]` bằng tích của **tất cả các phần tử trong `nums` trừ `nums[i]`**.
- **Constraints cần chú ý:**
  - `2 <= nums.length <= 10^5` → bắt buộc `O(n)`, `O(n^2)` chắc chắn bị TLE.
  - `-30 <= nums[i] <= 30`, tích nằm gọn trong số nguyên 32-bit.
  - **Không được dùng phép chia (`/`)** — đây là điều kiện mấu chốt (tránh cách tính tổng tích rồi chia cho `nums[i]`, vốn cũng dễ gãy khi mảng có số `0`).

---

## 2. Ý tưởng (Intuition)

### Cách 1: Brute Force
- Với mỗi vị trí `i`, chạy vòng lặp tính tích mọi `nums[j]` với `j != i`.
- Độ phức tạp `O(n^2)` → TLE với `n = 10^5`.

### Cách 2: Prefix & Suffix Product (Optimal Approach)
- **Trực giác cốt lõi:** Tích các phần tử trừ `nums[i]` thực chất được tách thành 2 nửa độc lập:
  $$\text{answer}[i] = (\text{tích bên trái } i) \times (\text{tích bên phải } i)$$
- Nếu tạo 2 mảng `prefix` và `suffix` kích thước `n`, ta dễ dàng giải trong `O(n)` time và `O(n)` space.
- **Tối ưu bộ nhớ xuống `O(1)`:** Đề bài không tính mảng kết quả `res` là extra space. Vì vậy:
  1. **Lượt 1 (Trái → Phải):** Dùng chính `res[i]` để lưu tích tất cả phần tử đứng **trước** `i` (bằng biến tích lũy `prefix`).
  2. **Lượt 2 (Phải → Trái):** Dùng một biến `suffix = 1` tích lũy dần tích các phần tử đứng **sau** `i`, rồi nhân trực tiếp vào `res[i]`.

---

## 3. Minh họa từng bước (Dry Run)
Input: `nums = [1, 2, 3, 4]`

- Khởi tạo `res = [1, 1, 1, 1]`
- **Lượt 1 (Prefix, trái → phải), `prefix = 1`:**
  - `i = 0`: `res[0] = 1`, `prefix = 1 * 1 = 1`
  - `i = 1`: `res[1] = 1`, `prefix = 1 * 2 = 2`
  - `i = 2`: `res[2] = 2`, `prefix = 2 * 3 = 6`
  - `i = 3`: `res[3] = 6`, `prefix = 6 * 4 = 24`
  - Sau lượt 1: `res = [1, 1, 2, 6]`
- **Lượt 2 (Suffix, phải → trái), `suffix = 1`:**
  - `i = 3`: `res[3] = 6 * 1 = 6`, `suffix = 1 * 4 = 4`
  - `i = 2`: `res[2] = 2 * 4 = 8`, `suffix = 4 * 3 = 12`
  - `i = 1`: `res[1] = 1 * 12 = 12`, `suffix = 12 * 2 = 24`
  - `i = 0`: `res[0] = 1 * 24 = 24`, `suffix = 24 * 1 = 24`
- Output: `[24, 12, 8, 6]`

---

## 4. Code

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        res = [1] * n

        # Lượt 1: tính tích các phần tử bên trái i
        prefix = 1
        for i in range(n):
            res[i] = prefix
            prefix *= nums[i]

        # Lượt 2: nhân thêm tích các phần tử bên phải i
        suffix = 1
        for i in range(n - 1, -1, -1):
            res[i] *= suffix
            suffix *= nums[i]

        return res
```

---

## 5. Độ phức tạp
- **Time Complexity:** `O(n)` — duyệt mảng đúng 2 lần độc lập (`2n` thao tác).
- **Space Complexity:** `O(1)` extra space (không tính mảng `res` trả về).

---

## 6. Edge Cases & Bài học rút ra
- **Edge cases dễ sai:**
  - Mảng có **1 số `0`** (VD: `[-1, 1, 0, -3, 3]` → `[0, 0, 9, 0, 0]`): cách Prefix/Suffix xử lý hoàn toàn tự nhiên, không cần `if/else` đếm số lượng số `0`.
  - Mảng có **từ 2 số `0` trở lên** (VD: `[0, 0, 2]` → `[0, 0, 0]`): cũng tự động đúng.
- **Pattern ghi nhớ:** Khi kết quả tại vị trí `i` phụ thuộc vào **toàn bộ phần bên trái `i` và phần bên phải `i`** (không tính `i`) → nghĩ ngay đến kỹ thuật **Prefix + Suffix 2 lượt duyệt**.
