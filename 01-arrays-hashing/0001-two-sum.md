# 1. Two Sum

- **Link đề bài:** https://leetcode.com/problems/two-sum/
- **Link submission:** https://leetcode.com/problems/two-sum/submissions/2221568401/
- **Độ khó:** Easy
- **Chủ đề:** Array, Hash Table
- **Ngày làm:** 2026-12-21

---

## 1. Tóm tắt đề bài & Ràng buộc
- **Yêu cầu:** Cho mảng số nguyên `nums` và số nguyên `target`. Tìm **2 chỉ số khác nhau** `i`, `z` sao cho `nums[i] + nums[z] == target`. Đảm bảo luôn có đúng 1 đáp án hợp lệ.
- **Constraints cần chú ý:**
  - `2 <= nums.length <= 10^4` → kích thước mảng không quá lớn, cách duyệt 2 vòng lặp `O(n^2)` vẫn đủ thời gian chạy (AC).
  - `-10^9 <= nums[i], target <= 10^9` → có thể có số âm, số `0`, hoặc các phần tử có giá trị bằng nhau (VD: `[3, 3]`, `target = 6`).

---

## 2. Ý tưởng (Intuition)
- Hướng tiếp cận trực tiếp (**Brute Force**): thử mọi cặp chỉ số `(i, z)` trong mảng.
- Dùng 2 vòng lặp `i` và `z` đều chạy từ `0` đến `len_nums - 1`.
- Kiểm tra 2 điều kiện đồng thời:
  1. `i != z`: đảm bảo không lấy trùng một phần tử ở cùng vị trí hai lần.
  2. `nums[i] + nums[z] == target`: tổng 2 phần tử bằng đúng `target`.
- Khi tìm thấy cặp thỏa mãn đầu tiên, lưu `i` và `z` vào danh sách `a` rồi `return a` ngay lập tức.

---

## 3. Minh họa từng bước (Dry Run)
Input: `nums = [2, 7, 11, 15]`, `target = 9`

- Khởi tạo `a = []`, `len_nums = 4`
- `i = 0`:
  - `z = 0`: `i != z` là `False` → bỏ qua
  - `z = 1`: `0 != 1` (`True`) và `nums[0] + nums[1] = 2 + 7 = 9 == 9` (`True`)
  - `a.append(0)`, `a.append(1)` → `a = [0, 1]`
  - Trả về `[0, 1]`.

---

## 4. Code

```python
class Solution(object):
    def twoSum(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: List[int]
        """
        a=[]
        len_nums= len(nums)
        for i in range(len_nums):
            for z in range(len_nums):
                if(i!=z and nums[i]+nums[z]==target):

                    a.append(i)
                    a.append(z)
                    return a
```

---

## 5. Độ phức tạp
- **Time Complexity:** `O(n^2)` — sử dụng 2 vòng lặp lồng nhau chạy qua `len_nums` phần tử.
- **Space Complexity:** `O(1)` — chỉ dùng thêm biến `len_nums` và danh sách `a` kích thước cố định gồm 2 phần tử để trả kết quả.

---

## 6. Edge Cases & Ghi chú mở rộng
- **Edge cases đã xử lý:**
  - Trường hợp mảng có 2 số giống nhau như `nums = [3, 3], target = 6`: nhờ điều kiện `i != z`, vòng lặp không lấy nhầm `[0, 0]` mà lấy đúng `[0, 1]`.
- **Ghi chú nếu muốn tối ưu thêm sau này:**
  - Có thể cho vòng lặp trong chạy `range(i + 1, len_nums)` để bỏ điều kiện `i != z` và giảm một nửa số phép kiểm tra.
  - Nếu gặp bài có ràng buộc lớn hơn (`n <= 10^5`), dùng `HashMap` (`dict`) để tra cứu phần tử bù `target - num` giúp giảm Time Complexity từ `O(n^2)` xuống `O(n)` (đổi lại Space Complexity tăng lên `O(n)`).
