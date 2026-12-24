# 443. String Compression

- **Link đề bài** [LeetCode 443](https://leetcode.com/problems/string-compression/)
- **Độ khó** Medium
- **Chủ đề** Array, String, Two Pointers
- **Lộ trình** LeetCode 75
- **Ngày làm** 2026-12-24

---

## 1. Tóm tắt đề bài & Ràng buộc

Cho mảng ký tự `chars`. Nén từng nhóm ký tự giống nhau **đứng liên tiếp** theo hai quy tắc sau.

- Nhóm có một ký tự thì chỉ ghi ký tự đó. Ví dụ `"a"` → `["a"]`.
- Nhóm có từ hai ký tự trở lên thì ghi ký tự, sau đó ghi từng chữ số của số lần lặp. Ví dụ 12 chữ `b` → `["b", "1", "2"]`.

Ghi kết quả vào đầu mảng `chars` và **trả về độ dài mới `k`**. LeetCode chỉ kiểm tra `chars[:k]`, nên có thể giữ nguyên các phần tử dư ở cuối mảng.

Đề cho `1 <= len(chars) <= 2000`. Mỗi phần tử có thể là chữ cái, chữ số hoặc ký tự đặc biệt. Thuật toán phải dùng `O(1)` bộ nhớ phụ.

---

## 2. Ý tưởng (Intuition)

Với `"aabaa"`, hai nhóm `"aa"` bị ngăn cách bởi `"b"` nên kết quả là `"a2ba2"`. Mình chỉ cần đếm số lần lặp trong **nhóm hiện tại**.

Nếu mảng chỉ có một phần tử, hàm dừng ngay. Với mảng dài hơn, mình khởi tạo `count = 1` vì đã tính ký tự đầu tiên và dùng mảng `a` để lưu kết quả.

### So sánh từng cặp ký tự

`left` bắt đầu từ 0, `right` bắt đầu từ 1. Sau mỗi vòng lặp, cả hai cùng tăng lên 1 nên luôn trỏ đến hai ký tự liền kề.

- Nếu `chars[left] == chars[right]`, ký tự tiếp theo vẫn thuộc nhóm hiện tại nên mình tăng `count` lên 1.
- Nếu `chars[left] != chars[right]`, nhóm hiện tại kết thúc ở `left`. Mình ghi nhóm vào `a` theo bảng dưới rồi đặt lại `count = 1` vì `chars[right]` đã là ký tự đầu tiên của nhóm mới.

| Số lần lặp | Cách ghi vào `a` | Ví dụ với ký tự `"b"` |
|---|---|---|
| `count == 1` | Chỉ thêm ký tự | `["b"]` |
| `1 < count < 10` | Thêm ký tự rồi thêm `str(count)` | `["b", "3"]` |
| `count >= 10` | Thêm ký tự rồi dùng `for i in str(count)` để thêm từng chữ số | `["b", "1", "2"]` |

### Xử lý nhóm cuối

Trong vòng lặp, mình chỉ ghi một nhóm vào `a` khi gặp một ký tự khác đứng sau nó. **Nhóm cuối không có ký tự nào đứng sau**, nên dù đã đếm đủ số lần lặp, mình vẫn chưa ghi nhóm này vào `a`.

Sau vòng lặp, mình thêm `chars[-1]` rồi xử lý `count` theo cùng quy tắc ở trên. Cuối cùng, `chars[:] = a` thay toàn bộ nội dung của mảng gốc bằng kết quả nén.

---

## 3. Minh họa từng bước (Dry Run)

Xét `chars = ["a", "a", "b", "c", "c", "c"]`. Ban đầu `count = 1` và `a = []`.

| `left` | `right` | So sánh | Thao tác | Mảng `a` sau bước này |
|---|---|---|---|---|
| 0 | 1 | `a == a` | Tăng `count` lên 2 | `[]` |
| 1 | 2 | `a != b` | Ghi nhóm `aa`, đặt lại `count = 1` | `["a", "2"]` |
| 2 | 3 | `b != c` | Chỉ ghi `b`, bắt đầu đếm `c` từ 1 | `["a", "2", "b"]` |
| 3 | 4 | `c == c` | Tăng `count` lên 2 | `["a", "2", "b"]` |
| 4 | 5 | `c == c` | Tăng `count` lên 3 | `["a", "2", "b"]` |
| — | — | Hết vòng lặp | Ghi nhóm cuối `ccc` | `["a", "2", "b", "c", "3"]` |

Sau phép gán `chars[:] = a`, mảng `chars` là `["a", "2", "b", "c", "3"]` và có độ dài 5.

---

## 4. Code

```python
class Solution(object):
    def compress(self, chars):
        """
        :type chars: List[str]
        :rtype: int
        """
        len_chars=len(chars)
        if(len_chars==1):return
        right=1
        count = 1
        a=[]
        #Xu ly dau
        for left in (range(len_chars-1)):
            if (chars[left]!=chars[right]):
                if(count >1):
                    a.append(chars[left])
                    if(count>=10):
                        for i in str(count):
                            a.append(i)
                    else:
                        a.append(str(count))
                elif(count==1):
                    a.append(chars[left])
                count=1
            else:
                count+=1
            right+=1

        #Xu ly cuoi
        a.append(chars[-1])

        if(count>=10):
            for i in str(count):
                a.append(i)
        elif(1<count<10):
            a.append(str(count))
        chars[:] = a
```

---

## 5. Độ phức tạp

Gọi `n` là độ dài ban đầu của `chars`.

- **Thời gian `O(n)`** — Vòng lặp chính so sánh `n - 1` cặp ký tự. Tổng số chữ số cần ghi không vượt quá `n`. Bước cuối sao chép nội dung của `a` vào `chars` cũng mất tối đa `O(n)` thời gian.
- **Bộ nhớ phụ `O(n)`** — Nếu mọi cặp ký tự kề nhau đều khác nhau, mảng `a` chứa đủ `n` phần tử.

---

## 6. Edge Cases & Ghi chú

| Đầu vào | `chars` sau khi chạy | Giải thích |
|---|---|---|
| `["a"]` | `["a"]` | Hàm dừng ngay ở điều kiện `len_chars == 1` |
| `["a", "b", "a"]` | `["a", "b", "a"]` | Hai chữ `a` thuộc hai nhóm khác nhau |
| `["x"] * 10` | `["x", "1", "0"]` | Cả nhóm được ghi sau vòng lặp, kể cả chữ số 0 |
| `["a"] + ["b"] * 12` | `["a", "b", "1", "2"]` | Nhóm cuối có số lần lặp gồm hai chữ số |

**Ghi chú về giá trị trả về** — Đoạn code trên cập nhật `chars` và trả về `None`. Đề bài yêu cầu trả về độ dài sau khi nén.
