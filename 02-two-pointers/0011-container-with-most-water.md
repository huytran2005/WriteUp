# 11. Container With Most Water

- **Link đề bài:** [LeetCode 11](https://leetcode.com/problems/container-with-most-water/)
- **Độ khó:** Medium
- **Chủ đề:** Array, Two Pointers, Greedy
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2026-12-26

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng số nguyên `heights` gồm `n` cột thẳng đứng, cột thứ `i` có chiều cao `heights[i]`. Chọn hai cột bất kỳ để tạo thành thùng chứa nước (không nghiêng thùng) sao cho lượng nước chứa được là lớn nhất, rồi trả về diện tích lớn nhất đó.

- `2 <= len(heights) <= 10^5`
- `0 <= heights[i] <= 10^4`

---

## 2. Ý tưởng (Intuition)

Dùng kỹ thuật **Two Pointers** đặt ở hai đầu mảng để bắt đầu với chiều rộng lớn nhất:

- `left = 0`, `right = len(heights) - 1`
- `max_ = 0` để lưu diện tích lớn nhất tìm được.
- Code có thêm dòng `if(len(heights)<=0):return False` để chặn trường hợp mảng rỗng (trả về `False` luôn thay vì chạy tiếp).

Trong mỗi bước của vòng `while left < right`:

1. Tính `chieu_rong = right - left`.
2. Tính `chieu_cao = min(heights[left], heights[right])` (mực nước bị giới hạn bởi cột thấp hơn).
3. Tính `dien_tich = chieu_rong * chieu_cao`, nếu lớn hơn `max_` thì cập nhật `max_`.
4. Di chuyển con trỏ: nếu `heights[left] < heights[right]` thì `left += 1`, ngược lại (kể cả khi hai cột cao bằng nhau) thì `right -= 1`.

**Vì sao dịch cột thấp hơn?** Khi thu hẹp khoảng cách hai con trỏ, `chieu_rong` chắc chắn giảm. Nếu giữ lại cột thấp hơn thì chiều cao tối đa vẫn không vượt quá cột đó, nên diện tích mới chỉ có thể nhỏ hơn hoặc giữ nguyên. Vì vậy phải bỏ cột thấp hơn để tìm cơ hội gặp cột cao hơn ở phía trong.

---

## 3. Minh họa từng bước (Dry Run)

Xét `heights = [1, 8, 6, 8, 5]`. Ban đầu `left = 0`, `right = 4`, `max_ = 0`.

| `left` | `right` | `chieu_rong` | `chieu_cao` | `dien_tich` | `max_` sau bước | Di chuyển |
|---|---|---|---|---|---|---|
| 0 (`1`) | 4 (`5`) | 4 | 1 | 4 | 4 | `1 < 5` → `left = 1` |
| 1 (`8`) | 4 (`5`) | 3 | 5 | 15 | 15 | `8 >= 5` → `right = 3` |
| 1 (`8`) | 3 (`8`) | 2 | 8 | 16 | 16 | `8 == 8` (vào `else`) → `right = 2` |
| 1 (`8`) | 2 (`6`) | 1 | 6 | 6 | 16 | `8 >= 6` → `right = 1` |

Khi `left == right == 1`, vòng lặp dừng và trả về `16`.

---

## 4. Code

```python
class Solution(object):
    def maxArea(self, heights):
        """
        :type height: List[int]
        :rtype: int
        """
        left = 0
        if(len(heights)<=0):return False
        max_=0 
        right = len(heights) - 1
        while left <right:
            chieu_rong=right-left
            chieu_cao = min(heights[left], heights[right])
            dien_tich=chieu_rong*chieu_cao
            if(max_<dien_tich):
                max_=dien_tich
            if heights[left] < heights[right]:
                left += 1
            else:
                right -= 1
        return max_
```

---

## 5. Độ phức tạp

Gọi `n = len(heights)`.

- **Thời gian `O(n)`** — Mỗi vòng lặp dịch `left` sang phải 1 bước hoặc `right` sang trái 1 bước, nên vòng `while` chạy tối đa `n - 1` lần.
- **Bộ nhớ phụ `O(1)`** — Chỉ dùng vài biến đơn (`left`, `right`, `max_`, `chieu_rong`, `chieu_cao`, `dien_tich`).

---

## 6. Edge Cases & Ghi chú

| Đầu vào | Kết quả | Giải thích |
|---|---|---|
| `[]` | `False` | Chạm điều kiện `len(heights) <= 0` nên trả về `False` (LeetCode gốc đảm bảo `n >= 2`) |
| `[0, 0]` | `0` | Chiều cao bằng 0 nên diện tích bằng 0 |
| `[5, 5]` | `5` | Hai cột bằng nhau rơi vào nhánh `else`, giảm `right` và kết thúc |
