# 283. Move Zeroes

- **Link đề bài** [LeetCode 283](https://leetcode.com/problems/move-zeroes/)
- **Độ khó** Easy
- **Chủ đề** Array, Two Pointers
- **Lộ trình** LeetCode 75
- **Ngày làm** 2026-12-24

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng số nguyên `nums`. Đưa tất cả các số `0` về cuối mảng và **giữ nguyên thứ tự tương đối của các số khác 0**. Hàm thay đổi trực tiếp mảng `nums` và không cần trả về kết quả.

Ví dụ, `[0, 1, 0, 3, 12]` sau khi xử lý sẽ thành `[1, 3, 12, 0, 0]`. Ba số `1`, `3`, `12` vẫn xuất hiện theo đúng thứ tự ban đầu.

- `1 <= len(nums) <= 10^4`
- `-2^31 <= nums[i] <= 2^31 - 1`

---

## 2. Ý tưởng (Intuition)

Mình lần lượt đưa các số khác `0` về đầu mảng theo thứ tự gặp chúng. Mỗi lần đổi chỗ, số `0` ở phía trước sẽ được đẩy về phía sau.

Mình dùng hai con trỏ cùng bắt đầu ở vị trí `0`.

- `right` duyệt từng phần tử từ trái sang phải.
- `left` đánh dấu vị trí sẽ đặt số khác `0` tiếp theo.

Nếu `nums[right] == 0`, mình giữ nguyên `left` để dành vị trí đó cho số khác `0` tiếp theo. Vòng `for` tiếp tục tăng `right`.

Nếu `nums[right] != 0`, mình đổi chỗ `nums[left]` và `nums[right]`, sau đó tăng `left` lên 1 vì vị trí vừa ghi đã có số khác `0`.

**Vì sao thứ tự được giữ nguyên?** Trước mỗi lần xét `right`, đoạn `nums[:left]` đã chứa các số khác `0` theo đúng thứ tự gặp, còn đoạn `nums[left:right]` chỉ chứa số `0` hoặc rỗng. Mỗi số khác `0` mới được đặt ngay sau các số đã gặp. Khi duyệt hết mảng, các vị trí từ `left` trở đi đều là `0`.

---

## 3. Minh họa từng bước (Dry Run)

Ban đầu `nums = [0, 1, 0, 3, 12]` và `left = 0`.

| `right` | `nums[right]` trước khi xét | Thao tác | `left` sau bước này | `nums` sau bước này |
|---|---|---|---|---|
| 0 | 0 | Bỏ qua | 0 | `[0, 1, 0, 3, 12]` |
| 1 | 1 | Đổi vị trí 0 và 1 | 1 | `[1, 0, 0, 3, 12]` |
| 2 | 0 | Bỏ qua | 1 | `[1, 0, 0, 3, 12]` |
| 3 | 3 | Đổi vị trí 1 và 3 | 2 | `[1, 3, 0, 0, 12]` |
| 4 | 12 | Đổi vị trí 2 và 4 | 3 | `[1, 3, 12, 0, 0]` |

Ở bước `right = 2`, mình gặp số `0` nên `left` vẫn bằng 1. Nhờ vậy, khi gặp số `3` ở bước kế tiếp, mình đặt được nó ngay sau số `1`.

---

## 4. Code

```python
class Solution(object):
    def moveZeroes(self, nums):
        """
        :type nums: List[int]
        :rtype: None Do not return anything, modify nums in-place instead.
        """
        left = 0
        for right in range(len(nums)):
            if(nums[right]!=0):
                nums[left],nums[right]=nums[right],nums[left]
                left+=1
```

---

## 5. Độ phức tạp

Gọi `n = len(nums)`.

- **Thời gian `O(n)`** — `right` duyệt qua đúng `n` phần tử. Mỗi bước thực hiện tối đa một lần đổi chỗ.
- **Bộ nhớ phụ `O(1)`** — Hai con trỏ `left` và `right` cùng thao tác trực tiếp trên `nums`.

---

## 6. Edge Cases & Ghi chú

| Đầu vào | `nums` sau khi chạy | Giải thích |
|---|---|---|
| `[0]` | `[0]` | Vòng lặp bỏ qua phần tử duy nhất |
| `[0, 0, 0]` | `[0, 0, 0]` | `left` giữ nguyên ở 0 suốt vòng lặp |
| `[1, 2, 3]` | `[1, 2, 3]` | `left == right` ở mỗi bước nên từng phần tử đổi chỗ với chính nó |
| `[0, -2, 0, -1]` | `[-2, -1, 0, 0]` | Điều kiện `!= 0` giữ cả số âm theo đúng thứ tự |
