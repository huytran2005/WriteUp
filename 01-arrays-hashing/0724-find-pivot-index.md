# 724. Find Pivot Index

- **Link đề bài:** [LeetCode 724](https://leetcode.com/problems/find-pivot-index/)
- **Độ khó:** Easy
- **Chủ đề:** Array, Prefix Sum
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2026-12-29

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng số nguyên `nums`. Tìm **pivot index** nhỏ nhất (trái nhất) — là chỉ số `i` sao cho tổng tất cả phần tử nằm chặt bên trái `i` bằng tổng tất cả phần tử nằm chặt bên phải `i`. Nếu `i` nằm ở đầu mảng (`i = 0`) thì tổng bên trái tính là `0`; tương tự nếu `i` nằm ở cuối mảng (`i = len(nums) - 1`) thì tổng bên phải tính là `0`. Nếu không tồn tại chỉ số nào thỏa mãn, trả về `-1`.

- `1 <= len(nums) <= 10^4`
- `-1000 <= nums[i] <= 1000`

---

## 2. Ý tưởng (Intuition)

Thay vì tạo thêm mảng prefix sum tốn `O(n)` bộ nhớ, ta chỉ cần tính trước tổng toàn mảng `a = sum(nums)` và giữ một biến cộng dồn `left` (ban đầu bằng `0`) trong khi duyệt từ trái sang phải:

1. Tại mỗi chỉ số `i`, phần tử `nums[i]` chia mảng thành ba phần: `left`, `nums[i]`, và `right`.
2. Vì `left + nums[i] + right == a`, ta suy ra ngay tổng bên phải:
   `right = a - nums[i] - left`.
3. Kiểm tra `if left == right`: vì ta duyệt `i` từ `0` trở đi, lần đầu tiên khớp chính là pivot index trái nhất → `return i` ngay.
4. Nếu chưa khớp, cộng `nums[i]` vào `left` (`left += nums[i]`) rồi xét phần tử tiếp theo.
5. Nếu hết vòng lặp vẫn không tìm thấy, trả về `-1`.

---

## 3. Minh họa từng bước (Dry Run)

Xét `nums = [1, 7, 3, 6, 5, 6]`.

- Khởi tạo: `a = sum(nums) = 28`, `left = 0`.

| `i` | `nums[i]` | `left` hiện tại | `right = a - nums[i] - left` | `left == right`? | `left` sau bước |
|---|---|---|---|---|---|
| 0 | 1 | 0 | `28 - 1 - 0 = 27` | Sai | `1` |
| 1 | 7 | 1 | `28 - 7 - 1 = 20` | Sai | `8` |
| 2 | 3 | 8 | `28 - 3 - 8 = 17` | Sai | `11` |
| 3 | 6 | 11 | `28 - 6 - 11 = 11` | **Đúng** → trả về `3` | — |

Kết quả trả về là `3`.

---

## 4. Code

```python
class Solution(object):
    def pivotIndex(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        a= sum(nums)
        left=0
        for i in range(len(nums)):
            right=a-nums[i]-left
            if(left==right):
                return i
            left+=nums[i]
        return -1
```

---

## 5. Độ phức tạp

Gọi `n = len(nums)`.

- **Thời gian `O(n)`** — Tính `sum(nums)` duyệt qua mảng 1 lần mất `O(n)`, vòng lặp `for` duyệt tối đa `n` phần tử với mỗi bước thực hiện các phép tính trong `O(1)`. Tổng thời gian là `O(n)`.
- **Bộ nhớ phụ `O(1)`** — Chỉ sử dụng các biến đơn `a`, `left`, `right`, `i`.

---

## 6. Edge Cases & Ghi chú

| Đầu vào `nums` | Kết quả | Giải thích |
|---|---|---|
| `[2, 1, -1]` | `0` | Tại `i = 0`, `left = 0` và `right = 1 + (-1) = 0` → pivot nằm ngay đầu mảng |
| `[-1, -1, 0, 1, 1, 0]` | `5` | Tại `i = 5`, `left = 0` và `right = 0` → pivot nằm ở cuối mảng |
| `[5]` | `0` | Mảng chỉ có 1 phần tử nên `left = 0` và `right = 0` |
| `[1, 2, 3]` | `-1` | Không có vị trí nào thỏa mãn `left == right` |

- **Lưu ý thứ tự cập nhật:** Phải tính `right` và kiểm tra `left == right` **trước** khi thực hiện `left += nums[i]`, vì tại vị trí `i` phần tử `nums[i]` không được tính vào cả `left` lẫn `right`.
