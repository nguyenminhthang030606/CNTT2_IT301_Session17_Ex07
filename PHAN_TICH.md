# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Cây chia:

- [250, 290, 310, 250, 275, 290]
  - [250, 290, 310]
    - [250]
    - [290, 310]
      - [290]
      - [310]
  - [250, 275, 290]
    - [250]
    - [275, 290]
      - [275]
      - [290]

Các lần trộn:

- Lần 1: [290, 310]
- Lần 2: [250, 290, 310]
- Lần 3: [275, 290]
- Lần 4: [250, 275, 290]
- Lần 5: [250, 250, 275, 290, 290, 310]

Kết quả mã cũ:
FT103, FT101, FT110, FT105, FT108, FT102.

## 2. Lần trộn đưa FT103 lên trước

Ở lần trộn cuối, FT101 và FT103 cùng giá 250.
Do 250 < 250 là False nên FT103 bên phải được chọn trước.

## 3. Tính ổn định và dấu so sánh

Tính ổn định là giữ nguyên thứ tự ban đầu của các
phần tử có khóa bằng nhau.

Dấu < làm mất tính ổn định vì ưu tiên bên phải khi bằng nhau.

Sửa thành:

```python
if key(left[i]) <= key(right[j]):
```

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi giá khác nhau, hai phép so sánh < và <= cho cùng kết quả.

## 5. Lát cắt với k âm và cách sửa

- k = -1: ranked[:-1] bỏ phần tử cuối.
- Kết quả: [FT103, FT101, FT110, FT105, FT108].
- k = 0: ranked[:0] trả về [].

Sửa ở đầu hàm cheapest:

```python
if k <= 0:
    return []
```

## 6. Dùng sorted thay thế

```python
sorted(trips, key=lambda t: t[1])
```

Có thể dùng vì sorted có tính ổn định, giữ nguyên thứ tự
giờ khởi hành của các chuyến cùng giá.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- Thời gian: O(n log n) khi k > 0.
- Bộ nhớ phụ: O(n).
- Khi k <= 0: O(1).
- Khi k nhỏ, có thể dùng Max-Heap kích thước k,
  kết hợp vị trí ban đầu để xử lý các chuyến cùng giá.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 6 chuyến, k = 0 | [] | [] |
| 6 chuyến, k = 10 | [FT101, FT103, FT110, FT108, FT105, FT102] | [FT101, FT103, FT110, FT108, FT105, FT102] |
| List rỗng, k = 3 | [] | [] |
| A, B, C cùng giá theo giờ tăng dần, k = 3 | [A, B, C] | [A, B, C] |