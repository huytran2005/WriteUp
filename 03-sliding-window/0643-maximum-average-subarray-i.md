# 643. Maximum Average Subarray I

- **Link đề bài:** [LeetCode 643](https://leetcode.com/problems/maximum-average-subarray-i/)
- **Độ khó:** Easy
- **Chủ đề:** Array, Sliding Window
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2026-12-27

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng số nguyên `nums` gồm `n` phần tử và số nguyên `k`. Tìm một mảng con liên tiếp (contiguous subarray) có độ dài bằng `k` sao cho **giá trị trung bình** là lớn nhất, rồi trả về giá trị trung bình đó.

- `1 <= k <= len(nums) <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

---

## 2. Ý tưởng (Intuition)

Vì độ dài `k` là cố định, mảng con có **trung bình cộng lớn nhất** cũng chính là mảng con có **tổng lớn nhất**. Do đó, ta dùng kỹ thuật **Fixed Sliding Window** để tránh tính lại tổng từ đầu ở mỗi vị trí:

1. Tính tổng cửa sổ đầu tiên gồm `k` phần tử đầu: `window = sum(nums[:k])`.
2. Khởi tạo `best = window` để lưu tổng lớn nhất tìm được (không khởi tạo bằng `0` vì mảng có thể chứa toàn số âm).
3. Trượt cửa sổ sang phải bằng vòng lặp `for i in range(k, len(nums))`:
   - Cộng thêm phần tử mới bước vào cửa sổ là `nums[i]`.
   - Trừ đi phần tử vừa rời khỏi cửa sổ bên trái là `nums[i - k]`:
     `window += nums[i] - nums[i - k]`.
   - Cập nhật `best = max(best, window)`.
4. Sau khi duyệt hết mảng, chia tổng lớn nhất cho `float(k)` một lần duy nhất: `return best / float(k)`.

---

## 3. Minh họa từng bước (Dry Run)

Xét `nums = [1, 12, -5, -6, 50, 3]`, `k = 4`.

- Khởi tạo: `window = sum([1, 12, -5, -6]) = 2`, `best = 2`.

| `i` | Phần tử vào (`nums[i]`) | Phần tử ra (`nums[i - k]`) | `window` mới | `best` sau bước | Cửa sổ hiện tại |
|---|---|---|---|---|---|
| 4 | `50` | `nums[0] = 1` | `2 + 50 - 1 = 51` | `51` | `[12, -5, -6, 50]` |
| 5 | `3` | `nums[1] = 12` | `51 + 3 - 12 = 42` | `51` | `[-5, -6, 50, 3]` |

Kết thúc vòng lặp, trả về `51 / float(4) = 12.75`.

---

## 4. Code

```python
class Solution(object):
    def findMaxAverage(self, nums, k):
        """
        :type nums: List[int]
        :type k: int
        :rtype: float
        """
        window = sum(nums[:k])
        best = window
        for i in range(k, len(nums)):
            window += nums[i] - nums[i - k]
            best = max(best, window)
        return best / float(k)
```

---

## 5. Độ phức tạp

Gọi `n = len(nums)`.

- **Thời gian `O(n)`** — Tính `sum(nums[:k])` mất `O(k)`, vòng lặp chạy `n - k` bước và mỗi bước cập nhật trong `O(1)`, tổng thời gian là `O(n)`.
- **Bộ nhớ phụ `O(k)`** — Lát cắt `nums[:k]` tạo một danh sách tạm độ dài `k` (các biến `window`, `best`, `i` chỉ tốn `O(1)`). Nếu thay `sum(nums[:k])` bằng vòng lặp cộng trực tiếp `k` phần tử đầu thì bộ nhớ phụ sẽ là `O(1)`.

---

## 6. Edge Cases & Ghi chú

| Đầu vào | `k` | Kết quả | Giải thích |
|---|---|---|---|
| `[5]` | `1` | `5.0` | `k == len(nums)` nên vòng `for` không chạy, trả về `5 / float(1)` |
| `[-1, -2, -3]` | `2` | `-1.5` | Khởi tạo `best = window` nên xử lý đúng mảng toàn số âm |
| `[1, 2, 3]` | `2` | `2.5` | Dùng `float(k)` để đảm bảo phép chia luôn trả về số thực (kể cả trên Python 2) |
