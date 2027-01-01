# 1207. Unique Number of Occurrences

- **Link đề bài:** [LeetCode 1207](https://leetcode.com/problems/unique-number-of-occurrences/)
- **Độ khó:** Easy
- **Chủ đề:** Array, Hash Table (Dict / Set)
- **Lộ trình:** LeetCode 75
- **Ngày làm:** 2027-01-01

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng số nguyên `arr`. Trả về `True` nếu số lần xuất hiện (tần suất) của mỗi giá trị phân biệt trong mảng là **duy nhất** (không có hai giá trị khác nhau nào có cùng tần suất), ngược lại trả về `False`.

- **Ràng buộc:**
  - `1 <= len(arr) <= 1000`
  - `-1000 <= arr[i] <= 1000`

---

## 2. Ý tưởng (Intuition)

Bài toán chia làm hai bước rõ ràng: **đếm tần suất** của từng giá trị, sau đó **kiểm tra xem các tần suất có bị trùng lặp hay không**.

1. Dùng dictionary `a = {}` làm bảng đếm: duyệt từng phần tử `i` trong `arr` và cập nhật `a[i] = a.get(i, 0) + 1`.
   - Sau vòng lặp, `len(a)` chính là số lượng giá trị phân biệt trong `arr` (tương ứng với số lượng tần suất thu được).
2. Ép `a.values()` sang tập hợp `set(a.values())` để loại bỏ các tần suất trùng nhau:
   - Nếu mọi tần suất đều khác nhau đôi một, số phần tử trong `set(a.values())` sẽ bằng đúng `len(a)`.
   - Nếu có ít nhất hai giá trị khác nhau có cùng số lần xuất hiện, `set` sẽ gộp các tần suất trùng đó lại khiến `len(a) != len(set(a.values()))` → trả về `False`. Ngược lại trả về `True`.

---

## 3. Minh họa từng bước (Dry Run)

### Ví dụ 1 (`True`)
Xét `arr = [1, 2, 2, 1, 1, 3]`.

1. Đếm tần suất vào `a`:
   - `1` xuất hiện 3 lần, `2` xuất hiện 2 lần, `3` xuất hiện 1 lần.
   - `a = {1: 3, 2: 2, 3: 1}` → `len(a) = 3`.
2. Tạo tập hợp các tần suất:
   - `set(a.values()) = {3, 2, 1}` → `len(set(a.values())) = 3`.
3. So sánh: `3 == 3` (`len(a) == len(set(a.values()))`) → trả về `True`.

### Ví dụ 2 (`False`)
Xét `arr = [1, 2]`.

1. Đếm tần suất vào `a`: `a = {1: 1, 2: 1}` → `len(a) = 2`.
2. Tạo tập hợp các tần suất: `set(a.values()) = {1}` → `len(set(a.values())) = 1`.
3. So sánh: `2 != 1` → trả về `False`.

---

## 4. Code

```python
class Solution(object):
    def uniqueOccurrences(self, arr):
        """
        :type arr: List[int]
        :rtype: bool
        """
        a={}
        for i in arr:
            a[i]=a.get(i,0)+1
        if(len(a)!=len(set(a.values()))):
            return False 
        else:
            return True
```

---

## 5. Độ phức tạp

Gọi `n = len(arr)` và `k` là số giá trị phân biệt trong `arr` (`k <= n`).

- **Thời gian `O(n)`** — Duyệt qua mảng `arr` một lần để đếm vào dictionary `a` mất `O(n)` (tra cứu và cập nhật dict trung bình `O(1)` mỗi bước). Tạo `set(a.values())` duyệt qua `k` phần tử mất `O(k) <= O(n)`. Tổng thời gian là `O(n)`.
- **Bộ nhớ phụ `O(n)`** — Chính xác là `O(k)` (`k <= n`) để lưu dictionary `a` (tối đa `k` cặp khóa-giá trị) và tập hợp `set(a.values())` (tối đa `k` phần tử).

---

## 6. Edge Cases & Ghi chú

| Đầu vào `arr` | `a` (tần suất) | Kết quả | Giải thích |
|---|---|---|---|
| `[5]` | `{5: 1}` | `True` | Chỉ có 1 giá trị phân biệt nên tần suất luôn duy nhất |
| `[2, 2, 2]` | `{2: 3}` | `True` | Tất cả phần tử giống nhau, chỉ có 1 tần suất |
| `[1, 2]` | `{1: 1, 2: 1}` | `False` | Hai giá trị khác nhau có cùng tần suất `1` |
| `[-3, 0, 1, -3, 1, 1, 1, -3, 10, 0]` | `{-3: 3, 0: 2, 1: 4, 10: 1}` | `True` | Hỗ trợ số âm và `0`; các tần suất `3, 2, 4, 1` đều khác nhau |

- **Pattern ghi nhớ:** Khi cần kiểm tra **tính duy nhất của tần suất** (hoặc phát hiện trùng lặp trong một danh sách giá trị), kết hợp `dict` để đếm và `len(d) == len(set(d.values()))` là cách tiếp cận trực tiếp và tối ưu nhất.
- **Mẹo viết gọn:** Có thể rút gọn khối `if/else` ở cuối thành `return len(a) == len(set(a.values()))` (hoặc dùng `collections.Counter(arr)` để thay thế vòng lặp đếm).
