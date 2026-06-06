# Phân tích tác động của các loại độ phủ mã nguồn



## Phần 1 - Phân tích logic

**1. Vì sao Line Coverage cao nhưng vẫn có nhiều bug logic?**

Một dự án có thể đạt Line Coverage cao, ví dụ 90%, nhưng vẫn tiềm ẩn nhiều lỗi logic vì Line Coverage chỉ đo tỷ lệ dòng mã nguồn đã được thực thi khi chạy test. Chỉ số này không đảm bảo rằng tất cả các kịch bản nghiệp vụ, các điều kiện rẽ nhánh và các tình huống thất bại đã được kiểm thử đầy đủ.

Nói cách khác, nếu một dòng code được chạy ít nhất một lần trong quá trình test, dòng đó sẽ được tính là đã được bao phủ. Tuy nhiên, việc dòng code được chạy không có nghĩa là logic bên trong đã được kiểm tra với tất cả các trường hợp có thể xảy ra.

Trong bối cảnh hệ thống quản lý đơn hàng, đội phát triển có thể viết test cho các trường hợp thành công như tạo đơn hàng thành công, thanh toán thành công hoặc hủy đơn hàng thành công. Những test này giúp nhiều dòng code được thực thi, làm Line Coverage tăng cao. Tuy nhiên, nếu bộ test chưa kiểm tra các trường hợp lỗi như đơn hàng không tồn tại, người dùng không có quyền, sản phẩm hết hàng, mã giảm giá hết hạn hoặc thanh toán thất bại thì nhiều lỗi logic vẫn có thể lọt lên môi trường staging.

Vì vậy, Line Coverage cao là một dấu hiệu tích cực, nhưng không đủ để kết luận bộ test đã toàn diện. Một dự án có 90% Line Coverage vẫn có thể có nhiều bug nếu 10% còn lại nằm ở các logic quan trọng, hoặc nếu các dòng đã được cover chỉ mới được kiểm thử theo một hướng xử lý duy nhất.



**2. Phân biệt Line Coverage và Branch Coverage**

Line Coverage là chỉ số đo tỷ lệ dòng code đã được thực thi trong quá trình chạy test. Nếu một dòng code được chạy ít nhất một lần, dòng đó được xem là đã được cover.

Ví dụ:

```java
if (orderTotal > 1000000) {
    discount = 100000;
}
```

Nếu test chạy qua đoạn code trên với `orderTotal = 1200000`, các dòng trong đoạn code có thể được tính là đã được cover. Tuy nhiên, Line Coverage không cho biết trường hợp `orderTotal <= 1000000` đã được kiểm thử hay chưa.

Branch Coverage là chỉ số đo tỷ lệ các nhánh logic đã được kiểm thử. Với các cấu trúc điều khiển luồng như `if/else`, `switch`, vòng lặp `for`, `while`, hoặc khối `try/catch`, Branch Coverage kiểm tra xem tất cả các hướng xử lý có thể xảy ra đã được chạy hay chưa.

Ví dụ:

```java
if (orderTotal > 1000000) {
    discount = 100000;
} else {
    discount = 0;
}
```

Với đoạn code trên, Branch Coverage yêu cầu test phải kiểm tra cả hai nhánh:

- Nhánh true: `orderTotal > 1000000`
- Nhánh false: `orderTotal <= 1000000`

| Tiêu chí | Line Coverage | Branch Coverage |
| --- | --- | --- |
| Mục tiêu | Đo số dòng code đã được chạy | Đo số nhánh logic đã được chạy |
| Tập trung vào | Dòng lệnh | Điều kiện và hướng xử lý |
| Khả năng phát hiện lỗi logic | Hạn chế | Tốt hơn |
| Ví dụ cần kiểm tra | Dòng code có được thực thi không | Cả nhánh true và false có được thực thi không |



**3. Vì sao Branch Coverage quan trọng hơn để tìm lỗi logic tiềm ẩn?**

Branch Coverage quan trọng hơn trong việc phát hiện lỗi logic vì phần lớn lỗi nghiệp vụ thường xuất hiện ở các nhánh điều kiện. Các lỗi này không nằm ở việc một dòng code có được chạy hay không, mà nằm ở việc hệ thống có xử lý đúng trong từng trường hợp cụ thể hay không.

Trong hệ thống quản lý đơn hàng, các quy tắc nghiệp vụ thường có dạng điều kiện:

- Nếu đơn hàng đã thanh toán thì không được hủy.
- Nếu sản phẩm hết hàng thì không được tạo đơn.
- Nếu mã giảm giá hết hạn thì không được áp dụng.
- Nếu người dùng không có quyền thì không được cập nhật đơn hàng.
- Nếu thanh toán thất bại thì phải giữ đơn hàng ở trạng thái phù hợp.

Nếu bộ test chỉ kiểm tra các trường hợp thành công, nhiều dòng code vẫn được thực thi và Line Coverage vẫn cao. Tuy nhiên, các nhánh thất bại hoặc nhánh ngoại lệ có thể chưa từng được test. Đây chính là nguyên nhân khiến lỗi logic nhỏ nhưng quan trọng liên tục lọt lên staging.

Theo dõi Branch Coverage giúp đội QA nhìn rõ hơn những nhánh logic nào chưa được kiểm thử. Từ đó, nhóm có thể bổ sung test cho các kịch bản còn thiếu, đặc biệt là các kịch bản thất bại và ngoại lệ. Điều này phù hợp với mục tiêu chất lượng của dự án là giảm số lỗi nghiêm trọng trên staging xuống dưới 2 lỗi mỗi tháng.



**4. Ví dụ minh họa 1: Tính giảm giá đơn hàng**

```java
public int calculateDiscount(int totalAmount) {
    int discount = 0;

    if (totalAmount >= 1000000) {
        discount = 100000;
    }

    return discount;
}
```

Test hiện tại:

```java
@Test
void testCalculateDiscountForLargeOrder() {
    int result = calculateDiscount(1200000);
    assertEquals(100000, result);
}
```

Với test trên, hàm `calculateDiscount` được gọi và các dòng code chính trong hàm đã được thực thi. Vì vậy, Line Coverage có thể rất cao. Tuy nhiên, test chỉ kiểm tra trường hợp `totalAmount >= 1000000`.

Trường hợp `totalAmount < 1000000` chưa được kiểm thử. Nếu logic ở trường hợp không được giảm giá bị sai, Line Coverage không thể hiện rõ vấn đề này. Ví dụ, nếu lập trình viên sửa nhầm điều kiện hoặc gán sai giá trị mặc định cho `discount`, lỗi có thể không bị phát hiện nếu chỉ test đơn hàng giá trị lớn.

Branch Coverage sẽ chỉ ra rằng nhánh false của điều kiện sau chưa được kiểm thử:

```java
if (totalAmount >= 1000000)
```

Cần bổ sung test:

```java
@Test
void testCalculateDiscountForSmallOrder() {
    int result = calculateDiscount(500000);
    assertEquals(0, result);
}
```

Như vậy, Branch Coverage giúp đảm bảo cả hai trường hợp có giảm giá và không có giảm giá đều được kiểm tra.



**5. Ví dụ minh họa 2: Hủy đơn hàng theo trạng thái**

```java
public String cancelOrder(String status) {
    if (status.equals("PAID")) {
        return "Cannot cancel paid order";
    } else {
        return "Order cancelled successfully";
    }
}
```

Test hiện tại:

```java
@Test
void testCancelPendingOrder() {
    String result = cancelOrder("PENDING");
    assertEquals("Order cancelled successfully", result);
}
```

Test trên chỉ kiểm tra trường hợp đơn hàng đang chờ xử lý và có thể hủy. Khi chạy test, hàm `cancelOrder` được thực thi, nên Line Coverage có thể tăng. Tuy nhiên, nhánh xử lý đơn hàng đã thanh toán `status.equals("PAID")` chưa được kiểm thử.

Đây là một thiếu sót nghiêm trọng trong nghiệp vụ quản lý đơn hàng. Nếu hệ thống cho phép hủy đơn hàng đã thanh toán, đây có thể là lỗi logic ảnh hưởng trực tiếp đến quy trình vận hành và tài chính. Line Coverage không đảm bảo lỗi này bị phát hiện, vì nó không bắt buộc test phải chạy qua cả hai nhánh true và false.

Branch Coverage sẽ phát hiện rằng nhánh true của điều kiện sau chưa được test:

```java
if (status.equals("PAID"))
```

Cần bổ sung test:

```java
@Test
void testCancelPaidOrder() {
    String result = cancelOrder("PAID");
    assertEquals("Cannot cancel paid order", result);
}
```

Khi đó, cả hai nhánh logic đều được kiểm thử:

- Đơn hàng chưa thanh toán: được phép hủy.
- Đơn hàng đã thanh toán: không được phép hủy.



**6. Kết luận**

Line Coverage là chỉ số hữu ích để đánh giá mức độ code được thực thi, nhưng không đủ để kết luận bộ test đã toàn diện. Một bộ test có Line Coverage cao vẫn có thể bỏ sót nhiều lỗi logic nếu chưa kiểm tra đầy đủ các nhánh điều kiện, các kịch bản thất bại và các trường hợp ngoại lệ.

Branch Coverage cung cấp góc nhìn sâu hơn về chất lượng kiểm thử vì nó tập trung vào các đường đi logic trong chương trình. Đối với dự án hệ thống quản lý đơn hàng, việc theo dõi Branch Coverage giúp đảm bảo các quy tắc nghiệp vụ quan trọng được kiểm tra đầy đủ, từ đó giảm nguy cơ lỗi nghiêm trọng xuất hiện trên môi trường staging.
