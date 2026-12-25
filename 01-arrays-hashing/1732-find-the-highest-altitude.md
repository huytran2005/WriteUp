# 1732. Find the Highest Altitude

- **Link đề bài** [LeetCode 1732](https://leetcode.com/problems/find-the-highest-altitude/)
- **Độ khó** Easy
- **Chủ đề** Array, Prefix Sum
- **Lộ trình** LeetCode 75
- **Ngày làm** 2026-12-25

---

## 1. Tóm tắt đề bài & Ràng buộc

Một người đạp xe bắt đầu ở độ cao `0` (điểm `0`) và đi qua `n + 1` điểm. Cho mảng `gain` gồm `n` số nguyên, trong đó `gain[i]` là **độ chênh lệch độ cao** giữa điểm `i` và điểm `i + 1`. Trả về độ cao lớn nhất đạt được trên toàn hành trình.

Ví dụ với `gain = [-5, 1, 5, 0, -7]`, các độ cao lần lượt là `[0, -5, -4, 1, 1, -6]` nên độ cao lớn nhất là `1`.

- `1 <= len(gain) <= 100`
- `-100 <= gain[i] <= 100`

---

## 2. Ý tưởng (Intuition)

Mình chỉ cần cộng dồn dần các giá trị trong `gain` để biết độ cao hiện tại sau mỗi bước, đồng thời giữ lại giá trị lớn nhất từng gặp.

- `temp` lưu độ cao hiện tại (tổng cộng dồn / prefix sum), ban đầu bằng `0`.
- `max` lưu độ cao lớn nhất đạt được, ban đầu bằng `0` vì điểm xuất phát có độ cao `0`.

Duyệt từng phần tử `i` trong `gain`:

1. Cộng `i` vào `temp` để cập nhật độ cao hiện tại.
2. Nếu `max < temp`, cập nhật `max = temp`.

Khi duyệt hết mảng, trả về `max`.

---

## 3. Minh họa từng bước (Dry Run)

Xét `gain = [-5, 1, 5, 0, -7]`. Ban đầu `max = 0` và `temp = 0`.

| `i` | `temp` sau khi cộng | So sánh `max < temp` | `max` sau bước này |
|---|---|---|---|
| `-5` | `-5` | `0 < -5` (Sai) | `0` |
| `1` | `-4` | `0 < -4` (Sai) | `0` |
| `5` | `1` | `0 < 1` (Đúng) | `1` |
| `0` | `1` | `1 < 1` (Sai) | `1` |
| `-7` | `-6` | `1 < -6` (Sai) | `1` |

Kết thúc vòng lặp, hàm trả về `1`.

---

## 4. Code

```python
class Solution(object):
    def largestAltitude(self, gain):
        """
        :type gain: List[int]
        :rtype: int
        """
        max=0
        temp=0
        for i in gain:
            temp+=i
            if(max<temp):
                max=temp
        return max
```

---

## 5. Độ phức tạp

Gọi `n = len(gain)`.

- **Thời gian `O(n)`** — Duyệt qua mảng `gain` đúng một lần.
- **Bộ nhớ phụ `O(1)`** — Chỉ dùng các biến `max`, `temp` và biến lặp `i`.

---

## 6. Edge Cases & Ghi chú

| `gain` | Kết quả | Giải thích |
|---|---|---|
| `[-4, -3, -2, -1, 4, 3, 2]` | `0` | Độ cao tại các điểm tiếp theo là `[-4, -7, -9, -10, -6, -3, -1]`, không điểm nào cao hơn điểm xuất phát `0` |
| `[5]` | `5` | Chỉ có một bước tăng lên `5` |
| `[0, 0, 0]` | `0` | Độ cao không đổi trong suốt hành trình |

- **Ghi chú:** Tên biến `max` trùng với hàm built-in `max()` của Python, nhưng do trong hàm không gọi `max()` nên code vẫn chạy bình thường.
