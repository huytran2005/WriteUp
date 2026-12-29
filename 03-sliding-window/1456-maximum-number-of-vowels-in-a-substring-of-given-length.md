# 1456. Maximum Number of Vowels in a Substring of Given Length

- **Link đề bài:** [LeetCode 1456](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)
- **Độ khó:** Medium
- **Chủ đề:** String, Sliding Window
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2026-12-29

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho chuỗi `s` chỉ gồm các chữ cái tiếng Anh viết thường và số nguyên `k`. Tìm **số lượng nguyên âm lớn nhất** có trong một chuỗi con liên tiếp (substring) bất kỳ của `s` có độ dài bằng `k`. Các nguyên âm gồm `'a'`, `'e'`, `'i'`, `'o'`, `'u'`.

- `1 <= len(s) <= 10^5`
- `s` chỉ chứa chữ cái thường `'a'`–`'z'`
- `1 <= k <= len(s)`

---

## 2. Ý tưởng (Intuition)

Vì độ dài chuỗi con luôn cố định bằng `k`, ta dùng **Fixed Sliding Window** để chỉ duyệt qua chuỗi `s` một lần thay vì đếm lại từ đầu cho mỗi cửa sổ:

1. Tạo tập `vowels = set("aeiou")` để kiểm tra một ký tự có phải nguyên âm hay không trong `O(1)`.
2. **Tạo cửa sổ đầu tiên** trên `k` ký tự đầu (`s[:k]`): đếm số nguyên âm vào biến `temp`, rồi gán `max = temp`.
3. **Trượt cửa sổ** sang phải từ chỉ số `i = k` đến `len(s) - 1`:
   - Nếu ký tự mới đi vào cửa sổ là `s[i]` thuộc `vowels` → `temp += 1`.
   - Nếu ký tự vừa rời khỏi cửa sổ bên trái là `s[i - k]` thuộc `vowels` → `temp -= 1`.
   - Nếu `max < temp` thì cập nhật `max = temp`.
4. Kết thúc vòng lặp, trả về `max`.

---

## 3. Minh họa từng bước (Dry Run)

Xét `s = "abciiidef"`, `k = 3`.

- Khởi tạo: `vowels = {'a', 'e', 'i', 'o', 'u'}`.
- Cửa sổ đầu `s[:3] = "abc"` chỉ có `'a'` là nguyên âm → `temp = 1`, `max = 1`.

| `i` | Ký tự vào (`s[i]`) | Ký tự ra (`s[i - k]`) | Thay đổi `temp` | `temp` mới | `max` sau bước | Cửa sổ hiện tại |
|---|---|---|---|---|---|---|
| 3 | `'i'` (nguyên âm) | `'a'` (nguyên âm) | `+1 - 1 = 0` | `1` | `1` | `"bci"` |
| 4 | `'i'` (nguyên âm) | `'b'` (phụ âm) | `+1` | `2` | `2` | `"cii"` |
| 5 | `'i'` (nguyên âm) | `'c'` (phụ âm) | `+1` | `3` | `3` | `"iii"` |
| 6 | `'d'` (phụ âm) | `'i'` (nguyên âm) | `-1` | `2` | `3` | `"iid"` |
| 7 | `'e'` (nguyên âm) | `'i'` (nguyên âm) | `+1 - 1 = 0` | `2` | `3` | `"ide"` |
| 8 | `'f'` (phụ âm) | `'i'` (nguyên âm) | `-1` | `1` | `3` | `"def"` |

Kết thúc vòng lặp, trả về `3`.

---

## 4. Code

```python
class Solution(object):
    def maxVowels(self, s, k):
        """
        :type s: str
        :type k: int
        :rtype: int
        """
        max=0
        vowels = set("aeiou")
        # Tạo sliding win trước tiên
        temp=0
        for z in s[:k]:
            if(z in vowels):
                temp+=1
        max=temp
        # Trượt

        for i in range(k,len(s)):
            if(s[i] in vowels):
                temp+=1
            if(s[i-k] in vowels):
                temp-=1 
            if(max<temp):
                max= temp 
        return max
```

---

## 5. Độ phức tạp

Gọi `n = len(s)`.

- **Thời gian `O(n)`** — Tạo `set("aeiou")` mất `O(1)` vì kích thước cố định 5 ký tự. Vòng lặp đầu duyệt `k` ký tự mất `O(k)`, vòng lặp trượt duyệt `n - k` ký tự với mỗi bước kiểm tra `in vowels` mất `O(1)`. Tổng thời gian là `O(n)`.
- **Bộ nhớ phụ `O(k)`** — Lát cắt `s[:k]` tạo một chuỗi tạm độ dài `k` (tập `vowels` chỉ gồm 5 phần tử nên tốn `O(1)`). Nếu duyệt `for i in range(k):` và truy cập `s[i]` thay cho `s[:k]`, bộ nhớ phụ sẽ giảm xuống `O(1)`.

---

## 6. Edge Cases & Ghi chú

| Đầu vào `s` | `k` | Kết quả | Giải thích |
|---|---|---|---|
| `"aeiou"` | `2` | `2` | Toàn bộ đều là nguyên âm, kết quả tối đa luôn bằng `k` |
| `"rhythms"` | `4` | `0` | Không có nguyên âm nào trong chuỗi |
| `"a"` | `1` | `1` | `k == len(s)` nên vòng trượt không chạy, trả về kết quả từ cửa sổ đầu |

- **Lưu ý đặt tên biến:** Trong Python, `max` là tên hàm dựng sẵn (`built-in`); ở lời giải ngắn này vẫn chạy đúng, nhưng nên tránh trùng tên (ví dụ đặt `ans` hoặc `best`) nếu sau này cần gọi hàm `max(...)`.
- **Tối ưu nhỏ:** Nếu `max == k` ngay trong lúc trượt, có thể `return k` sớm vì một cửa sổ độ dài `k` không thể chứa nhiều hơn `k` nguyên âm.
