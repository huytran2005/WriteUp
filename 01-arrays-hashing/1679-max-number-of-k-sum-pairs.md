# 1679. Max Number of K-Sum Pairs

- **Link đề bài:** [LeetCode 1679](https://leetcode.com/problems/max-number-of-k-sum-pairs/)
- **Độ khó:** Medium
- **Chủ đề:** Array, Hash Table, Two Pointers
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2026-12-26

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng số nguyên `nums` và số nguyên `k`. Trong mỗi thao tác, có thể chọn **hai số** bất kỳ trong mảng có tổng bằng `k` rồi xóa cả hai số đó khỏi mảng. Trả về **số thao tác tối đa** có thể thực hiện.

- `1 <= len(nums) <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= k <= 10^9`

---

## 2. Ý tưởng (Intuition)

Dùng **Hash Map** (`a = {}`) để lưu số lượng từng phần tử đã đi qua nhưng chưa được ghép cặp, kết hợp biến `count = 0` để đếm số cặp hợp lệ.

Duyệt `i` từ `0` đến `len(nums) - 1`:

1. Tính số cần tìm để ghép cặp: `need_find = k - nums[i]`.
2. Kiểm tra `a.get(need_find, 0) > 0`:
   - Nếu có ít nhất 1 số `need_find` đang chờ ghép: tăng `count += 1` và trừ `a[need_find] -= 1` (đã dùng 1 phần tử để ghép cặp với `nums[i]`, nên cũng không thêm `nums[i]` vào `a`).
   - Ngược lại: chưa có số để ghép thì lưu `nums[i]` vào `a` bằng `a[nums[i]] = a.get(nums[i], 0) + 1`.
3. Duyệt hết mảng thì `return count`.

---

## 3. Minh họa từng bước (Dry Run)

Xét `nums = [3, 1, 3, 4, 3]`, `k = 6`. Ban đầu `a = {}`, `count = 0`.

| `i` | `nums[i]` | `need_find` | `a.get(need_find, 0) > 0`? | Thao tác | `count` | `a` sau bước |
|---|---|---|---|---|---|---|
| 0 | 3 | 3 | Không | Lưu `3` vào `a` | 0 | `{3: 1}` |
| 1 | 1 | 5 | Không | Lưu `1` vào `a` | 0 | `{3: 1, 1: 1}` |
| 2 | 3 | 3 | Có (`1 > 0`) | Ghép cặp, giảm `a[3]` | 1 | `{3: 0, 1: 1}` |
| 3 | 4 | 2 | Không | Lưu `4` vào `a` | 1 | `{3: 0, 1: 1, 4: 1}` |
| 4 | 3 | 3 | Không (`0 > 0` sai) | Lưu `3` vào `a` | 1 | `{3: 1, 1: 1, 4: 1}` |

Kết thúc vòng lặp, trả về `1`.

---

## 4. Code

```python
class Solution(object):
    def maxOperations(self, nums, k):
        """
        :type nums: List[int]
        :type k: int
        :rtype: int
        """
        a={}
        count = 0
        for i in range(len(nums)):
            need_find=k-nums[i]
            if(a.get(need_find,0)>0):
                count+=1
                a[need_find]-=1
            else:
                a[nums[i]] = a.get(nums[i], 0) + 1

        return count
            
                
        
        return count
```

---

## 5. Độ phức tạp

Gọi `n = len(nums)`.

- **Thời gian `O(n)`** — Duyệt qua mảng đúng 1 lần; mỗi lần tra cứu và cập nhật trong dictionary `a` mất `O(1)` trung bình.
- **Bộ nhớ phụ `O(n)`** — Dictionary `a` lưu tối đa `n` phần tử khi không có cặp nào ghép được.

---

## 6. Edge Cases & Ghi chú

| Đầu vào | `k` | Kết quả | Giải thích |
|---|---|---|---|
| `[5]` | `5` | `0` | Chỉ có 1 phần tử nên không thể ghép cặp |
| `[3, 3, 3, 3]` | `6` | `2` | `need_find == nums[i]`, mỗi lần ghép xong giảm `a[3]` nên không tự ghép với chính nó |
| `[1, 2, 3, 4]` | `10` | `0` | Không có cặp nào có tổng bằng `k` |
