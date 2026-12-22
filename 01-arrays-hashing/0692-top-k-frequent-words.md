# 692. Top K Frequent Words

- **Link đề bài:** https://leetcode.com/problems/top-k-frequent-words/
- **Độ khó:** Medium
- **Chủ đề:** Array, Hash Table, String, Sorting, Heap (Priority Queue), Counting
- **Ngày làm:** 2026-12-22

---

## 1. Tóm tắt đề bài & Ràng buộc
- **Yêu cầu:** Cho mảng các chuỗi `words` và số nguyên `k`. Trả về **`k` từ xuất hiện nhiều nhất**, sắp xếp theo:
  1. Tần suất xuất hiện **giảm dần**.
  2. Nếu cùng tần suất, sắp xếp theo **thứ tự từ điển (lexicographical order) tăng dần**.
- **Constraints cần chú ý:**
  - `1 <= words.length <= 500` → kích thước `n` nhỏ, ngay cả thuật toán `O(n^2)` vẫn chạy thoải mái không bị TLE.
  - `1 <= words[i].length <= 10`, chỉ gồm chữ cái thường `'a'–'z'`.
  - `1 <= k <= số lượng từ phân biệt trong words`.

---

## 2. Ý tưởng (Intuition)
- **Bước 1 — Đếm tần suất:** Dùng **Hash Map** (`dict` `count`) duyệt qua mảng `words` để đếm số lần xuất hiện của từng từ.
- **Bước 2 — Sắp xếp theo 2 tiêu chí:** Lấy danh sách các từ phân biệt `list_key = list(count.keys())`. Dùng 2 vòng lặp lồng nhau để đưa các từ có thứ tự ưu tiên cao hơn lên đầu:
  - Đổi chỗ `list_key[i]` và `list_key[z]` nếu `list_key[z]` có **tần suất lớn hơn** (`count[list_key[i]] < count[list_key[z]]`), **hoặc** tần suất bằng nhau nhưng `list_key[z]` đứng trước theo thứ tự từ điển (`list_key[i] > list_key[z]`).
- **Bước 3 — Lấy kết quả:** Trả về `k` phần tử đầu tiên `list_key[:k]`.

---

## 3. Minh họa từng bước (Dry Run)
- **Input:** `words = ["i", "love", "leetcode", "i", "love", "coding"]`, `k = 2`
- **Bước 1 (Đếm tần suất):**
  - `count = {"i": 2, "love": 2, "leetcode": 1, "coding": 1}`
  - `list_key = ["i", "love", "leetcode", "coding"]`
- **Bước 2 (Sắp xếp 2 vòng lặp):**
  - So sánh `"i"` (2) và `"love"` (2): cùng tần suất `2`, `"i" < "love"` nên giữ nguyên `"i"` trước `"love"`.
  - So sánh `"leetcode"` (1) và `"coding"` (1): cùng tần suất `1`, `"leetcode" > "coding"` nên đổi chỗ → `"coding"` lên trước `"leetcode"`.
  - Danh sách sau khi sắp xếp: `["i", "love", "coding", "leetcode"]`.
- **Bước 3 (Cắt `k` phần tử đầu):** `list_key[:2]` → `["i", "love"]`
- **Output:** `["i", "love"]`

---

## 4. Code

```python
class Solution(object):
    def topKFrequent(self, words, k):
        """
        :type words: List[str]
        :type k: int
        :rtype: List[str]
        """
        count={}
        
        for word in words:
            if(word in count):
                count[word]+=1
            else:
                count[word]=1
        list_key=list(count.keys())
        for i in range(len(list_key)):
            for z  in range(i,len(list_key)):
                if (count[list_key[i]] < count[list_key[z]] or
                    (count[list_key[i]] == count[list_key[z]] and list_key[i] > list_key[z])):
                    list_key[i], list_key[z] = list_key[z], list_key[i]
        return (list_key[:k])
```

---

## 5. Độ phức tạp
- Gọi `n = len(words)` và `m = len(list_key)` (`m <= n` là số từ phân biệt).
- **Time Complexity:** `O(n + m^2)` (trường hợp xấu nhất `O(n^2)` khi mọi từ đều khác nhau) — đếm tần suất mất `O(n)`, sắp xếp 2 vòng lặp trên `m` từ mất `O(m^2)` (với `n <= 500` nên hoàn toàn đạt yêu cầu).
- **Space Complexity:** `O(n)` — dùng `dict` `count` và danh sách `list_key` lưu tối đa `m <= n` từ.

---

## 6. Edge Cases & Ghi chú mở rộng
- **Edge cases:**
  - Tất cả các từ có tần suất bằng nhau (VD: `["b", "a", "c"], k = 2`): nhánh `count[...] == count[...]` và `list_key[i] > list_key[z]` đảm bảo sắp xếp đúng theo bảng chữ cái → `["a", "b"]`.
  - Mảng chỉ có 1 từ hoặc `k = 1`: hoạt động bình thường, trả về `list_key[:1]`.
- **Tối ưu & Follow-up:**
  - **Dùng `sorted()` có sẵn của Python (`O(n log n)`):** `sorted(count.keys(), key=lambda w: (-count[w], w))[:k]` giúp code ngắn hơn và giảm độ phức tạp sắp xếp từ `O(m^2)` xuống `O(m log m)`.
  - **Follow-up (`O(n log k)` Time):** Có thể dùng **Heap** (giữ kích thước `k`) để không cần sắp xếp toàn bộ `m` từ khi `k << n`.
