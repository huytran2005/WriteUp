# LeetCode WriteUps & DSA Notes

Kho lưu trữ lời giải, phân tích tư duy và ghi chú ôn tập thuật toán (LeetCode 75, Top Interview 150, NeetCode, Daily Challenge...).

---

## Cấu trúc thư mục (18 nhóm DSA)

| # | Thư mục | Bao gồm các kỹ thuật / chủ đề |
|---|---|---|
| 01 | `01-arrays-hashing/` | Array, String, Hash Map / Set, Prefix Sum, Counting |
| 02 | `02-two-pointers/` | Two Pointers (cùng chiều, ngược chiều) |
| 03 | `03-sliding-window/` | Fixed & Variable Sliding Window |
| 04 | `04-stack-queue/` | Stack, Queue, Deque, Monotonic Stack / Queue |
| 05 | `05-binary-search/` | Binary Search cơ bản & Binary Search on Answer |
| 06 | `06-linked-list/` | Singly / Doubly Linked List, Fast & Slow Pointers |
| 07 | `07-trees/` | Binary Tree (DFS/BFS), Binary Search Tree (BST) |
| 08 | `08-tries/` | Prefix Tree (Trie) |
| 09 | `09-heap-priority-queue/` | Min/Max Heap, Top-K, Two Heaps |
| 10 | `10-backtracking/` | Tổ hợp, hoán vị, tập con, cắt tỉa nhánh |
| 11 | `11-graphs/` | Graph DFS/BFS, Topological Sort, Union-Find (DSU) |
| 12 | `12-advanced-graphs/` | Dijkstra, Bellman-Ford, Floyd-Warshall, MST |
| 13 | `13-1d-dynamic-programming/` | Quy hoạch động 1 chiều |
| 14 | `14-2d-dynamic-programming/` | Quy hoạch động 2 chiều / nhiều chiều |
| 15 | `15-greedy/` | Thuật toán tham lam |
| 16 | `16-intervals/` | Merge Intervals, Sweep Line, Non-overlapping Intervals |
| 17 | `17-math-geometry/` | Số học, ma trận, hình học cơ bản |
| 18 | `18-bit-manipulation/` | Thao tác bit (`AND`, `OR`, `XOR`, bitmask) |

---

## Quy ước đặt tên file

Đặt tên theo định dạng `<4-chữ-số-bài>-<tên-bài-viết-thường>.md` để luôn sắp xếp đúng thứ tự:

```text
0001-two-sum.md
0283-move-zeroes.md
1768-merge-strings-alternately.md
```

Khi tạo bài mới, copy nội dung từ [template.md](./template.md).

---

## Bảng quy đổi nhanh từ LeetCode 75

Nếu bạn đang làm theo lộ trình **LeetCode 75**, phân loại bài vào thư mục theo bảng sau:

- `Array / String`, `Prefix Sum`, `Hash Map / Set` → `01-arrays-hashing/`
- `Two Pointers` → `02-two-pointers/`
- `Sliding Window` → `03-sliding-window/`
- `Stack`, `Queue`, `Monotonic Stack` → `04-stack-queue/`
- `Binary Search` → `05-binary-search/`
- `Linked List` → `06-linked-list/`
- `Binary Tree - DFS`, `Binary Tree - BFS`, `Binary Search Tree` → `07-trees/`
- `Trie` → `08-tries/`
- `Heap / Priority Queue` → `09-heap-priority-queue/`
- `Backtracking` → `10-backtracking/`
- `Graphs - DFS`, `Graphs - BFS` → `11-graphs/`
- `DP - 1D` → `13-1d-dynamic-programming/`
- `DP - Multidimensional` → `14-2d-dynamic-programming/`
- `Intervals` → `16-intervals/`
- `Bit Manipulation` → `18-bit-manipulation/`

---

## Danh sách bài đã giải

| # | Tên bài | Độ khó | Nhóm DSA | Độ phức tạp | Ghi chú |
|---|---|---|---|---|---|
| 0001 | [Two Sum](./01-arrays-hashing/0001-two-sum.md) | Easy | Arrays & Hashing | `O(n^2)` / `O(1)` | Brute Force (2 vòng lặp) |
| 0217 | [Contains Duplicate](./01-arrays-hashing/0217-contains-duplicate.md) | Easy | Arrays & Hashing | `O(n)` / `O(n)` | Dùng `set` so sánh độ dài |
| 0169 | [Majority Element](./01-arrays-hashing/0169-majority-element.md) | Easy | Arrays & Hashing | `O(n)` / `O(n)` | Dùng Hash Map đếm tần suất |
| 0692 | [Top K Frequent Words](./01-arrays-hashing/0692-top-k-frequent-words.md) | Medium | Arrays & Hashing | `O(n^2)` / `O(n)` | Hash Map + Sắp xếp 2 tiêu chí |
| 0334 | [Increasing Triplet Subsequence](./15-greedy/0334-increasing-triplet-subsequence.md) | Medium | Greedy | `O(n)` / `O(1)` | Duy trì 2 ngưỡng `first`, `second` |
| 0443 | [String Compression](./01-arrays-hashing/0443-string-compression.md) | Medium | Array / String | `O(n)` / `O(n)` | So sánh hai ký tự kề nhau, lưu kết quả vào mảng `a` |
| 0283 | [Move Zeroes](./02-two-pointers/0283-move-zeroes.md) | Easy | Two Pointers | `O(n)` / `O(1)` | Đổi chỗ mỗi số khác 0 với phần tử tại `left` |
| 0392 | [Is Subsequence](./02-two-pointers/0392-is-subsequence.md) | Easy | Two Pointers | `O(n + m²)` / `O(m)` | Duyệt `t`, ghép các ký tự khớp vào `p` rồi so sánh với `s` |
| 1732 | [Find the Highest Altitude](./01-arrays-hashing/1732-find-the-highest-altitude.md) | Easy | Prefix Sum | `O(n)` / `O(1)` | Cộng dồn độ cao bằng `temp`, cập nhật `max` |
| 0011 | [Container With Most Water](./02-two-pointers/0011-container-with-most-water.md) | Medium | Two Pointers | `O(n)` / `O(1)` | Hai con trỏ hai đầu, tính `dien_tich` rồi dịch cột thấp hơn |
| 1679 | [Max Number of K-Sum Pairs](./01-arrays-hashing/1679-max-number-of-k-sum-pairs.md) | Medium | Arrays & Hashing | `O(n)` / `O(n)` | Dùng dict `a` đếm số dư chưa ghép, tìm `need_find = k - nums[i]` |
| 0643 | [Maximum Average Subarray I](./03-sliding-window/0643-maximum-average-subarray-i.md) | Easy | Sliding Window | `O(n)` / `O(k)` | Fixed Sliding Window: giữ tổng `window` trượt qua mảng rồi chia `float(k)` |
| 1456 | [Maximum Number of Vowels in a Substring of Given Length](./03-sliding-window/1456-maximum-number-of-vowels-in-a-substring-of-given-length.md) | Medium | Sliding Window | `O(n)` / `O(k)` | Fixed Sliding Window: dùng `set("aeiou")`, đếm `temp` trượt qua `s` và cập nhật `max` |
| 0724 | [Find Pivot Index](./01-arrays-hashing/0724-find-pivot-index.md) | Easy | Prefix Sum | `O(n)` / `O(1)` | Dùng tổng `a = sum(nums)` và biến cộng dồn `left`, suy ra `right = a - nums[i] - left` |
| 2215 | [Find the Difference of Two Arrays](./01-arrays-hashing/2215-find-the-difference-of-two-arrays.md) | Easy | Arrays & Hashing | `O(n + m)` / `O(n + m)` | Ép kiểu sang `set1`, `set2` rồi lấy hiệu tập hợp `set1 - set2` và `set2 - set1` |
| 1207 | [Unique Number of Occurrences](./01-arrays-hashing/1207-unique-number-of-occurrences.md) | Easy | Arrays & Hashing | `O(n)` / `O(n)` | Dùng dict `a` đếm tần suất rồi kiểm tra `len(a) == len(set(a.values()))` |
