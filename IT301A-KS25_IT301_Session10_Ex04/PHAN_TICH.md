# Phân tích lỗi: nút Quay lại, Tiến tới

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | Trang đang xem (`_current`) | Ngăn quay lại (`_back`) | Ngăn tiến tới (`_forward`) |
|---|---|---|---|
| Khởi tạo `"Trang chủ"` | `Trang chủ` | `[]` | `[]` |
| `visit("Điện thoại")` | `Điện thoại` | `[Trang chủ]` | `[]` |
| `visit("iPhone 15")` | `iPhone 15` | `[Trang chủ, Điện thoại]` | `[]` |
| `visit("Ốp lưng")` | `Ốp lưng` | `[Trang chủ, Điện thoại, iPhone 15]` | `[]` |
| `back()` lần 1 | `iPhone 15` | `[Trang chủ, Điện thoại]` | `[Ốp lưng]` |
| `back()` lần 2 | `Điện thoại` | `[Trang chủ]` | `[Ốp lưng, iPhone 15]` |
| `forward()` | `iPhone 15` | `[Trang chủ]` *(quên cất `Điện thoại`)* | `[Ốp lưng]` |
| `back()` (dòng 4) | **`Trang chủ`** *(sai, lẽ ra `Điện thoại`)* | `[]` | `[Ốp lưng, iPhone 15]` |
| `visit("Sạc dự phòng")` | `Sạc dự phòng` | `[Trang chủ]` | `[Ốp lưng, iPhone 15]` *(không xóa)* |
| `forward()` (dòng 5) | **`iPhone 15`** *(sai, vẫn nhảy sang trang cũ)* | `[Trang chủ]` | `[Ốp lưng]` |
| `back()` x 4 (dòng 6) | Dừng ở lần gọi `back()` thứ 2 | `[]` | Lỗi `IndexError: pop from empty list` |

* **Dòng thứ tư sai vì đâu?** Trong `forward()` của mã cũ, hàm chỉ lấy phần tử từ `_forward` mà **quên đẩy trang đang xem (`"Điện thoại"`) vào `_back`**. Do `"Điện thoại"` bị mất, khi bấm `back()` ở dòng thứ tư, đỉnh `_back` lại là `"Trang chủ"`.

## 2. Sửa forward; chạy tay lại

```python
def forward(self):
    if self._forward:
        self._back.append(self._current)
        self._current = self._forward.pop()
    return self._current
```

* **Chạy tay lại từ dòng `forward()` đến dòng thứ tư:**
  * Trước `forward()`: `_current = "Điện thoại"`, `_back = ["Trang chủ"]`, `_forward = ["Ốp lưng", "iPhone 15"]`.
  * Sau `forward()`: đẩy `"Điện thoại"` vào `_back`, lấy `"iPhone 15"` ra $\rightarrow$ `_current = "iPhone 15"`, `_back = ["Trang chủ", "Điện thoại"]`, `_forward = ["Ốp lưng"]`.
  * Sau `back()` (dòng 4): đẩy `"iPhone 15"` vào `_forward`, lấy `"Điện thoại"` từ `_back` $\rightarrow$ `_current = "Điện thoại"`, `_back = ["Trang chủ"]`, `_forward = ["Ốp lưng", "iPhone 15"]`. (Đúng!).

## 3. Sửa visit

* **Vì sao mở trang mới rồi vẫn tiến tới được?** Vì `visit(page)` ở mã cũ không xóa ngăn tiến tới (`_forward`), nên các trang cũ của nhánh trước vẫn nằm lại trong `_forward`; khi bấm `forward()` trình duyệt vẫn nhảy sang các trang cũ đó.
* **Sửa `visit`:**
  ```python
  def visit(self, page):
      self._back.append(self._current)
      self._current = page
      self._forward.clear()
  ```

## 4. Sửa back

* **Vì sao quay lại ở Trang chủ báo lỗi?** Khi ở Trang chủ, ngăn `_back` rỗng (`[]`). Mã cũ không kiểm tra rỗng trước khi `pop()`, nên vẫn đẩy `"Trang chủ"` vào `_forward` rồi gọi `self._back.pop()` trên list rỗng, gây lỗi `IndexError: pop from empty list`.
* **Sửa `back` theo đặc tả:** Chỉ cất và lấy trang khi `_back` không rỗng; nếu `_back` rỗng thì giữ nguyên `_current`:
  ```python
  def back(self):
      if self._back:
          self._forward.append(self._current)
          self._current = self._back.pop()
      return self._current
  ```

## 5. So sánh với hoàn tác, làm lại

| ProductBrowser (trình duyệt Tiki) | DescriptionEditor (hoàn tác / làm lại) |
|---|---|
| `_back` (ngăn quay lại) | Ngăn xếp hoàn tác (`undo` stack) |
| `_forward` (ngăn tiến tới) | Ngăn xếp làm lại (`redo` stack) |
| `_current` (trang đang xem) | Nội dung/trạng thái hiện tại |
| `visit(page)` (mở trang mới, xóa `_forward`) | Chỉnh sửa mới (lưu trạng thái cũ vào `undo`, xóa sạch `redo`) |
| `back()` (cất vào `_forward`, lấy từ `_back`) | `undo()` (cất hiện tại vào `redo`, lấy từ `undo`) |
| `forward()` (cất vào `_back`, lấy từ `_forward`) | `redo()` (cất hiện tại vào `undo`, lấy từ `redo`) |

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Quay lại khi chưa mở trang nào: `ProductBrowser("Home").back()` | `"Home"` (giữ nguyên, không lỗi) | `"Home"` (đạt) |
| Tiến tới khi chưa quay lại: `b = make("A", "B"); b.forward()` | `"B"` (giữ nguyên, không lỗi) | `"B"` (đạt) |
| Quay lại hết rồi tiến tới hết: `b = make("A", "B")`, `back()` 3 lần rồi `forward()` 3 lần | Lùi về `"Home"` (giữ nguyên ở lần 3), tiến tới `"B"` (giữ nguyên ở lần 3) | `"Home"` rồi `"B"` (đạt) |
| Mở trang mới xen giữa: `b = make("A", "B"); b.back(); b.visit("X"); b.forward(); b.back()` | `forward()` ra `"X"` (ngăn tiến tới đã bị xóa), `back()` ra `"A"` | `"X"` rồi `"A"` (đạt) |

## 7. Big-O của visit, back, forward

| Phương thức | Big-O thời gian | Ghi chú |
|---|---|---|
| `back()` | $O(1)$ | Kiểm tra rỗng, `append` và `pop` ở cuối `list` đều tốn $O(1)$ |
| `forward()` | $O(1)$ | Kiểm tra rỗng, `append` và `pop` ở cuối `list` đều tốn $O(1)$ |
| `visit(page)` | $O(k)$ trong một lần gọi ($k$ là số phần tử trong `_forward`), **khấu hao $O(1)$** | `self._forward.clear()` giải phóng $k$ phần tử nên một lần gọi riêng lẻ tối đa $O(n)$; nhưng mỗi trang chỉ bị đẩy vào `_forward` tối đa 1 lần và bị `clear()` tối đa 1 lần nên trung bình khấu hao qua chuỗi thao tác vẫn là $O(1)$ |
