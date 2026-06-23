# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

## 1. Giải thích

Trong các hệ thống thương mại điện tử, kế toán và tài chính, **thứ tự tính toán** rất quan trọng vì mỗi bước đều ảnh hưởng đến kết quả của bước tiếp theo. Nếu áp dụng sai thứ tự (ví dụ tính VAT trước khi giảm giá hoặc tính phí vận chuyển trước khi xét miễn phí), tổng tiền cuối cùng sẽ sai, gây thất thoát doanh thu hoặc tính sai nghĩa vụ thuế. Vì vậy cần xác định đúng trình tự xử lý và sử dụng kiểu dữ liệu `BigDecimal` để tránh sai số khi tính tiền.

---

# 2. Prompt CoT

```text
Role:
Bạn là Senior Java Developer đồng thời là chuyên gia thiết kế hệ thống thương mại điện tử.

Goal:
Phân tích và xây dựng thuật toán tính tổng tiền đơn hàng theo đúng quy tắc nghiệp vụ của SpeedyCart.

Context:
Hệ thống có các quy tắc:
- Tính tổng tiền gốc.
- Giảm giá sản phẩm.
- Áp dụng Coupon (giảm tối đa 100.000 VND, chỉ áp dụng nếu đơn sau giảm sản phẩm >= 500.000 VND).
- Chiết khấu thành viên (Gold 5%, Platinum 10%).
- Tính VAT 10%.
- Tính phí vận chuyển (30.000 VND dưới 10km, mỗi km thêm 5.000 VND, miễn phí nếu tổng sau chiết khấu và trước VAT > 1.000.000 VND).

Constraint:
- Không viết code ngay.
- Hãy suy luận từng bước (Chain-of-thought).
- Xác định đúng thứ tự thực hiện.
- Liệt kê công thức tính ở từng bước.
- Dry-run với dữ liệu:
  + 2 sản phẩm A giá 400.000 VND, giảm 10%.
  + 1 sản phẩm B giá 300.000 VND.
  + Coupon giảm 50.000 VND.
  + Khách hàng Gold.
  + Khoảng cách giao hàng 12km.
- Sau cùng sinh class Java OrderCalculator với phương thức calculateTotal(Order order).
- Sử dụng BigDecimal cho toàn bộ phép tính tiền.

Format:
1. Phân tích thứ tự tính.
2. Công thức từng bước.
3. Dry-run.
4. Mã nguồn Java.
```

---

# 3. Minh chứng chạy thực tế

## Phân tích logic

Thứ tự đúng:

1. Tính tổng tiền gốc.
2. Trừ giảm giá sản phẩm.
3. Kiểm tra điều kiện và áp dụng Coupon.
4. Áp dụng chiết khấu thành viên.
5. Kiểm tra miễn phí vận chuyển hoặc tính phí ship.
6. Tính VAT.
7. Tổng thanh toán cuối cùng.

---

## Dry-run

### Bước 1

2 sản phẩm A:

```
2 × 400.000 = 800.000
```

Sản phẩm B:

```
300.000
```

Tổng gốc:

```
1.100.000 VND
```

---

### Bước 2

Giảm giá A:

```
800.000 × 10%
= 80.000
```

Sau giảm:

```
1.100.000 - 80.000
= 1.020.000
```

---

### Bước 3

Coupon:

```
-50.000
```

Sau coupon:

```
970.000
```

---

### Bước 4

Khách hàng Gold:

```
970.000 × 5%
= 48.500
```

Sau giảm:

```
921.500
```

---

### Bước 5

Khoảng cách:

```
12 km
```

Phí ship:

```
30.000
+ 2 × 5.000
= 40.000
```

Không miễn phí vì:

```
921.500 < 1.000.000
```

---

### Bước 6

VAT:

```
921.500 × 10%
= 92.150
```

---

### Bước 7

Tổng thanh toán:

```
921.500
+ 92.150
+ 40.000

= 1.053.650 VND
```

---

## Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    public BigDecimal calculateTotal(Order order) {

        BigDecimal total = order.getOriginalTotal();

        total = total.subtract(order.getProductDiscount());

        if (total.compareTo(new BigDecimal("500000")) >= 0) {
            total = total.subtract(order.getCouponDiscount());
        }

        if ("Gold".equals(order.getMemberLevel())) {
            total = total.subtract(total.multiply(new BigDecimal("0.05")));
        } else if ("Platinum".equals(order.getMemberLevel())) {
            total = total.subtract(total.multiply(new BigDecimal("0.10")));
        }

        BigDecimal shipping;

        if (total.compareTo(new BigDecimal("1000000")) > 0) {
            shipping = BigDecimal.ZERO;
        } else {
            shipping = new BigDecimal("30000");
            if (order.getDistance() > 10) {
                shipping = shipping.add(
                        new BigDecimal(order.getDistance() - 10)
                                .multiply(new BigDecimal("5000"))
                );
            }
        }

        BigDecimal vat = total.multiply(new BigDecimal("0.10"));

        return total
                .add(vat)
                .add(shipping)
                .setScale(0, RoundingMode.HALF_UP);
    }
}
```