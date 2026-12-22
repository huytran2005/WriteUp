# 169. Majority Element

- **Link đề bài:** https://leetcode.com/problems/majority-element/
- **Độ khó:** Easy
- **Chủ đề:** Array, Hash Table, Divide and Conquer, Sorting, Counting
- **Ngày làm:** 2026-12-22

---

## 1. Tóm tắt đề bài & Ràng buộc
- **Yêu cầu:** Cho mảng số nguyên `nums` có kích thước `n`. Tìm và trả về **phần tử đa số** (*majority element*) — tức là phần tử xuất hiện **nhiều hơn `⌊n / 2⌋` lần** trong mảng.
- **Constraints cần chú ý:**
  - `n == nums.length`, `1 <= n <= 5 * 10^4` → cần thuật toán `O(n)` hoặc `O(n log n)` để tránh TLE.
  - `-10^9 <= nums[i] <= 10^9` → giá trị có thể âm, bằng `0` hoặc rất lớn (không nên dùng mảng đếm chỉ số trực tiếp).
  - Đề bài **đảm bảo luôn tồn tại** phần tử đa số trong mảng.

---

## 2. Ý tưởng (Intuition)
- **Trực giác cốt lõi:** Vì phần tử đa số xuất hiện nhiều hơn `n / 2` lần, nên nó chắc chắn cũng là phần tử có **tần suất xuất hiện lớn nhất** trong mảng.
- Dùng một **Hash Map** (`dict` `a` trong Python) để đếm số lần xuất hiện của từng phần tử trong khi duyệt mảng một lần:
  - Duy trì `max_count` (tần suất lớn nhất hiện tại) và `max_frequency` (giá trị phần tử đạt `max_count`).
  - Với mỗi `num` trong `nums`:
    - Nếu `num` đã có trong `a`, tăng `a[num]` lên `1`; ngược lại gán `a[num] = 1`.
    - Nếu `a[num] > max_count`, cập nhật `max_count = a[num]` và `max_frequency = num`.
- Kết thúc vòng lặp, `max_frequency` chính là phần tử xuất hiện nhiều nhất (cũng là phần tử đa số).

---

## 3. Minh họa từng bước (Dry Run)
- **Input:** `nums = [2, 2, 1, 1, 1, 2, 2]` (`n = 7`, `⌊7 / 2⌋ = 3`)
- Khởi tạo: `a = {}`, `max_count = 0`, `max_frequency = 0`
- **Bước 1 (`num = 2`):** `a = {2: 1}` → `1 > 0` → `max_count = 1`, `max_frequency = 2`
- **Bước 2 (`num = 2`):** `a = {2: 2}` → `2 > 1` → `max_count = 2`, `max_frequency = 2`
- **Bước 3 (`num = 1`):** `a = {2: 2, 1: 1}` → `1 > 2` (sai) → giữ nguyên `max_frequency = 2`
- **Bước 4 (`num = 1`):** `a = {2: 2, 1: 2}` → `2 > 2` (sai) → giữ nguyên `max_frequency = 2`
- **Bước 5 (`num = 1`):** `a = {2: 2, 1: 3}` → `3 > 2` → `max_count = 3`, `max_frequency = 1`
- **Bước 6 (`num = 2`):** `a = {2: 3, 1: 3}` → `3 > 3` (sai) → giữ nguyên `max_frequency = 1`
- **Bước 7 (`num = 2`):** `a = {2: 4, 1: 3}` → `4 > 3` → `max_count = 4`, `max_frequency = 2`
- **Output:** `2`

---

## 4. Code

```python
class Solution(object):
    def majorityElement(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        a={};max_count=0;max_frequency=0
        for num in nums:
            if(num in a):
                a[num]+=1
                if(a[num]>max_count):
                    max_count=a[num]
                    max_frequency=num
            else:
                a[num]=1
                if(a[num]>max_count):
                    max_count=a[num]
                    max_frequency=num
            
                
        return max_frequency
```

---

## 5. Độ phức tạp
- **Time Complexity:** `O(n)` — duyệt qua `n` phần tử của `nums` đúng 1 lần; mỗi thao tác kiểm tra, truy cập và cập nhật trong `dict` mất trung bình `O(1)`.
- **Space Complexity:** `O(n)` — trong trường hợp xấu nhất, `dict` `a` lưu tối đa `⌊n / 2⌋ + 1` khóa khác nhau, tương ứng `O(n)` bộ nhớ.

---

## 6. Edge Cases & Ghi chú mở rộng
- **Edge cases:**
  - Mảng chỉ có 1 phần tử (VD: `[3]`): `a[3] = 1 > 0` → `max_frequency = 3`, trả về `3`.
  - Mảng chứa số âm hoặc `0` (VD: `[-1, -1, 2]`): `dict` hỗ trợ mọi số nguyên nên hoạt động bình thường.
- **Ghi chú tối ưu & Follow-up:**
  - **Làm gọn code:** Có thể viết `a[num] = a.get(num, 0) + 1` và đưa đoạn `if a[num] > max_count:` ra ngoài `if/else` để tránh lặp logic.
  - **Follow-up (`O(1)` Space):** Để giải bài toán trong `O(n)` time và **`O(1)` space**, có thể dùng **Boyer-Moore Voting Algorithm** (giữ một biến `candidate` và `count`, tăng `count` nếu gặp `candidate`, giảm `count` nếu gặp số khác, và đổi `candidate` khi `count == 0`).
