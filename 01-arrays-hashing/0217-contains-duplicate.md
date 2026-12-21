# 217. Contains Duplicate

- **Link đề bài:** https://leetcode.com/problems/contains-duplicate/
- **Độ khó:** Easy
- **Chủ đề:** Array, Hash Table, Sorting
- **Ngày làm:** 2026-12-21

---

## 1. Tóm tắt đề bài & Ràng buộc
- **Yêu cầu:** Cho mảng số nguyên `nums`. Trả về `True` nếu có ít nhất một giá trị xuất hiện **từ 2 lần trở lên** trong mảng, ngược lại trả về `False` nếu mọi phần tử đều đôi một khác nhau.
- **Constraints cần chú ý:**
  - `1 <= nums.length <= 10^5` → thuật toán cần đạt `O(n)` hoặc `O(n log n)` (nếu duyệt 2 vòng lặp `O(n^2)` sẽ bị TLE).
  - `-10^9 <= nums[i] <= 10^9` → có thể chứa số âm, số `0`, hoặc mảng chỉ có 1 phần tử.

---

## 2. Ý tưởng (Intuition)
- Tận dụng tính chất của **`set`** (tập hợp dùng bảng băm): `set` **không chứa phần tử trùng lặp**.
- Khi ép kiểu `nums` thành `set(nums)`, mọi phần tử xuất hiện nhiều lần chỉ được giữ lại đúng 1 bản sao.
- Vì vậy, chỉ cần so sánh độ dài:
  - Nếu `len(set(nums)) != len(nums)`: có ít nhất 1 phần tử bị gộp lại → mảng **có** phần tử trùng (`True`).
  - Nếu `len(set(nums)) == len(nums)`: không phần tử nào bị mất → mảng **không** có phần tử trùng (`False`).

---

## 3. Minh họa từng bước (Dry Run)
- **Ví dụ 1:** `nums = [1, 2, 3, 1]`
  - `set(nums)` tạo ra `{1, 2, 3}` → `len(set(nums)) = 3`
  - `len(nums) = 4`
  - `3 != 4` → trả về `True`
- **Ví dụ 2:** `nums = [1, 2, 3, 4]`
  - `set(nums)` tạo ra `{1, 2, 3, 4}` → `len(set(nums)) = 4`
  - `len(nums) = 4`
  - `4 != 4` → trả về `False`

---

## 4. Code

```python
class Solution(object):
    def containsDuplicate(self, nums):
        """
        :type nums: List[int]
        :rtype: bool
        """
        return len(set(nums))!=len(nums)
```

---

## 5. Độ phức tạp
- **Time Complexity:** `O(n)` — đưa toàn bộ `n` phần tử của `nums` vào `set`, mỗi thao tác băm trung bình `O(1)`.
- **Space Complexity:** `O(n)` — trường hợp xấu nhất (không có phần tử trùng) `set` lưu toàn bộ `n` phần tử.

---

## 6. Edge Cases & Ghi chú mở rộng
- **Edge cases:**
  - Mảng chỉ có 1 phần tử (VD: `[5]`): `len(set(nums)) = 1 == len(nums)` → trả về `False`.
  - Mảng có số âm trùng nhau (VD: `[-3, -3]`): vẫn hoạt động bình thường vì `set` hỗ trợ số âm.
- **Pattern & Ghi chú thêm:**
  - Cách viết `len(set(nums)) != len(nums)` cực kỳ gọn và nhanh nhờ `set(nums)` chạy ở tầng C của Python.
  - Nếu muốn tối ưu dừng sớm (*early exit* — không cần tạo hết cả `set` khi phần tử trùng nằm ngay đầu mảng), có thể duyệt từng phần tử `x`, nếu `x in seen` thì `return True` ngay, còn không thì `seen.add(x)` (worst-case vẫn là `O(n)` time, `O(n)` space).
