# 2215. Find the Difference of Two Arrays

- **Link đề bài:** [LeetCode 2215](https://leetcode.com/problems/find-the-difference-of-two-arrays/)
- **Độ khó:** Easy
- **Chủ đề:** Array, Hash Table (Set)
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2026-12-31

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho hai mảng số nguyên `nums1` và `nums2`. Trả về một danh sách gồm 2 danh sách con `[answer0, answer1]`:
- `answer0`: tất cả các số **phân biệt** (không trùng lặp) có trong `nums1` nhưng **không** có trong `nums2`.
- `answer1`: tất cả các số **phân biệt** có trong `nums2` nhưng **không** có trong `nums1`.
- Thứ tự các phần tử trong mỗi danh sách con không quan trọng.

- **Ràng buộc:**
  - `1 <= len(nums1), len(nums2) <= 1000`
  - `-1000 <= nums1[i], nums2[i] <= 1000`

---

## 2. Ý tưởng (Intuition)

Đề bài yêu cầu kết quả vừa phải **loại bỏ phần tử trùng lặp**, vừa phải lấy **hiệu của hai tập hợp** (thuộc mảng này nhưng không thuộc mảng kia), và không yêu cầu giữ nguyên thứ tự gốc. Cấu trúc dữ liệu **`set`** trong Python đáp ứng trọn vẹn cả hai yêu cầu này:

1. Chuyển `nums1` thành `set1 = set(nums1)` và `nums2` thành `set2 = set(nums2)`:
   - Tự động loại bỏ các giá trị trùng lặp trong từng mảng.
   - Hỗ trợ tra cứu phần tử trong `O(1)` trung bình nhờ bảng băm.
2. Dùng toán tử hiệu tập hợp (`-`) trong Python:
   - `set1 - set2`: trả về tập các phần tử nằm trong `set1` nhưng không nằm trong `set2`.
   - `set2 - set1`: trả về tập các phần tử nằm trong `set2` nhưng không nằm trong `set1`.
3. Ép kiểu hai tập hiệu này về `list` rồi trả về `[list(set1 - set2), list(set2 - set1)]`.

---

## 3. Minh họa từng bước (Dry Run)

Xét `nums1 = [1, 2, 3, 3]`, `nums2 = [1, 1, 2, 2]`.

1. Tạo tập hợp (loại bỏ trùng lặp):
   - `set1 = set([1, 2, 3, 3]) = {1, 2, 3}`
   - `set2 = set([1, 1, 2, 2]) = {1, 2}`
2. Tính hiệu hai tập hợp:
   - `set1 - set2 = {1, 2, 3} - {1, 2} = {3}` → `list(set1 - set2) = [3]`
   - `set2 - set1 = {1, 2} - {1, 2, 3} = set()` → `list(set2 - set1) = []`
3. Kết quả trả về: `[[3], []]`.

---

## 4. Code

```python
class Solution(object):
    def findDifference(self, nums1, nums2):
        """
        :type nums1: List[int]
        :type nums2: List[int]
        :rtype: List[List[int]]
        """
        set1 = set(nums1)
        set2 = set(nums2)
        return [list(set1 - set2), list(set2 - set1)]
```

---

## 5. Độ phức tạp

Gọi `n = len(nums1)` và `m = len(nums2)`.

- **Thời gian `O(n + m)`** — Tạo `set1` mất `O(n)`, tạo `set2` mất `O(m)`. Phép hiệu `set1 - set2` duyệt qua các phần tử của `set1` và kiểm tra tồn tại trong `set2` với chi phí trung bình `O(1)` mỗi phần tử (`O(n)`), tương tự `set2 - set1` mất `O(m)` và chuyển sang `list` mất tối đa `O(n + m)`.
- **Bộ nhớ phụ `O(n + m)`** — Lưu trữ `set1` (tối đa `n` phần tử) và `set2` (tối đa `m` phần tử), không tính mảng kết quả trả về.

---

## 6. Edge Cases & Ghi chú

| `nums1` | `nums2` | Kết quả | Giải thích |
|---|---|---|---|
| `[1, 2]` | `[1, 2]` | `[[], []]` | Hai mảng có tập giá trị giống hệt nhau |
| `[1, 1, 1]` | `[2, 2]` | `[[1], [2]]` | Hai mảng hoàn toàn rời nhau và có phần tử trùng lặp |
| `[-5, 0, 5]` | `[0]` | `[[-5, 5], []]` | Hỗ trợ số âm và số `0` bình thường |

- **Pattern ghi nhớ:** Khi đề bài yêu cầu **tìm phần tử khác biệt/giao nhau** giữa hai mảng, **không quan tâm thứ tự** và cần **distinct**, luôn nghĩ ngay đến `set` và các phép toán tập hợp (`-`, `&`, `|`, `^`).
- Nếu không dùng toán tử `-`, có thể viết tường minh bằng list comprehension: `[x for x in set1 if x not in set2]` (vẫn đạt `O(n + m)`), nhưng `set1 - set2` ngắn gọn hơn và chạy ở tầng C của Python nên nhanh hơn.
