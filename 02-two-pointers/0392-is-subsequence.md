# 392. Is Subsequence

- **Link đề bài** [LeetCode 392](https://leetcode.com/problems/is-subsequence/)
- **Độ khó** Easy
- **Chủ đề** String, Two Pointers
- **Lộ trình** LeetCode 75
- **Ngày làm** 2026-12-24

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho hai chuỗi `s` và `t`. Trả về `True` nếu có thể xóa một số ký tự (hoặc không xóa ký tự nào) trong `t` để thu được `s`. Các ký tự giữ lại có thể cách nhau nhưng phải **đúng thứ tự**.

Xét hai ví dụ cùng dùng `t = "ahbgdc"`.

- `s = "abc"` → `True`. Xóa `h`, `g`, `d` thì còn lại `"abc"`.
- `s = "acb"` → `False`. Cả ba ký tự đều có trong `t`, nhưng sau `c` không còn `b` nào.

Đề cho `0 <= len(s) <= 100` và `0 <= len(t) <= 10^4`. Cả hai chuỗi chỉ gồm các chữ cái tiếng Anh viết thường.

---

## 2. Ý tưởng (Intuition)

Mình duyệt `t` từ trái sang phải và lần lượt tìm từng ký tự của `s`. Tìm thấy ký tự nào thì mình nối ký tự đó vào chuỗi `p`.

- `left` là chỉ số của ký tự tiếp theo cần tìm trong `s`, ban đầu bằng 0.
- `right` là **ký tự** đang xét trong `t` vì vòng lặp dùng `for right in t`.
- `p` lưu các ký tự đã khớp theo thứ tự, ban đầu là `""`.

Nếu `s` rỗng, mình trả về `True` ngay vì có thể xóa hết các ký tự trong `t`.

Trong mỗi vòng lặp, mình kiểm tra `left == len(s)` trước khi đọc `s[left]`. Nếu điều kiện đúng, mình đã tìm đủ ký tự nên dùng `break` để tránh truy cập quá cuối chuỗi.

Khi `s[left] == right`, mình nối `s[left]` vào `p` rồi tăng `left` lên 1. Nếu hai ký tự khác nhau, mình giữ nguyên `left` và tiếp tục tìm ký tự đó ở phần còn lại của `t`.

**Vì sao có thể chọn ngay lần khớp đầu tiên?** Chọn ký tự khớp sớm nhất sẽ chừa lại nhiều ký tự nhất trong `t` để tìm phần còn lại của `s`. Sau mỗi bước, `p` luôn bằng `s[:left]`. Cuối cùng, mình so sánh `s == p` để biết đã tìm đủ ký tự hay chưa.

---

## 3. Minh họa từng bước (Dry Run)

Xét `s = "abc"`, `t = "ahbgdc"`. Ban đầu `left = 0` và `p = ""`.

| `right` | `s[left]` cần tìm | Thao tác | `left` sau bước này | `p` sau bước này |
|---|---|---|---|---|
| `"a"` | `"a"` | Nối `"a"` vào `p` | 1 | `"a"` |
| `"h"` | `"b"` | Bỏ qua | 1 | `"a"` |
| `"b"` | `"b"` | Nối `"b"` vào `p` | 2 | `"ab"` |
| `"g"` | `"c"` | Bỏ qua | 2 | `"ab"` |
| `"d"` | `"c"` | Bỏ qua | 2 | `"ab"` |
| `"c"` | `"c"` | Nối `"c"` vào `p` | 3 | `"abc"` |

Duyệt hết `t`, mình có `p == s == "abc"` nên hàm trả về `True`.

Nếu đổi `s` thành `"acb"`, khi gặp `"b"` mình vẫn đang tìm `"c"` nên phải bỏ qua `"b"`. Đến cuối chuỗi, `p` chỉ ghép được `"ac"` nên hàm trả về `False`.

---

## 4. Code

```python
class Solution(object):
    def isSubsequence(self, s, t):
        """
        :type s: str
        :type t: str
        :rtype: bool
        """
        left=0;p=""
        if(s==""):return True
        for right in t:
            if(left==len(s)):break
            if(s[left]==right):
                p+=s[left];left+=1

        if(s==p):
            return True
        return False
```

---

## 5. Độ phức tạp

Gọi `m = len(s)` và `n = len(t)`.

- **Thời gian `O(n + m²)` trong trường hợp xấu nhất** — Vòng lặp duyệt tối đa `n` ký tự và nối vào `p` tối đa `m` lần. Nếu mỗi lần nối chuỗi Python phải sao chép lại nội dung cũ, tổng chi phí nối là `1 + 2 + ... + m = O(m²)`. Phép so sánh cuối cùng mất tối đa `O(m)`.
- **Bộ nhớ phụ `O(m)`** — Chuỗi `p` chứa tối đa `m` ký tự.

---

## 6. Edge Cases & Ghi chú

| `s` | `t` | Kết quả | Giải thích |
|---|---|---|---|
| `""` | `""` | `True` | Hàm trả về ngay khi `s` rỗng |
| `"a"` | `""` | `False` | Vòng lặp không chạy nên `p` vẫn rỗng |
| `"ab"` | `"abc"` | `True` | Khi đến `"c"`, `left == len(s)` nên vòng lặp dừng |
| `"aa"` | `"abc"` | `False` | Chỉ có một chữ `"a"` để ghép vào `p` |
| `"aa"` | `"aba"` | `True` | Hai chữ `"a"` có thể cách nhau |
