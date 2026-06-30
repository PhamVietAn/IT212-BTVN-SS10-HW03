# BÀI 3: ĐỌC HIỂU CODE & CẬP NHẬT ĐẶC TẢ HỆ THỐNG

### 1. Nội dung Prompt thiết kế cho Antigravity

```markdown
[Vai trò]
Act as a Senior System Analyst.

[Ngữ cảnh]
Bạn đang tiến hành rà soát chất lượng mã nguồn và đối chiếu tài liệu SRS của module Giỏ hàng (Cart) trong dự án Guai-api. Đoạn mã xử lý thêm sản phẩm vào giỏ hàng tại lớp `CartService.java` hiện có nội dung như sau:

```java
@Service
public class CartService {
    @Autowired
    private CartRepository cartRepository;
    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
        
        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }
        cartRepository.save(item);
    }
}
```

[Nhiệm vụ]
Hãy phân tích đoạn mã trên và thực hiện đồng thời hai nhiệm vụ sau:
1. Chỉ ra chi tiết các lỗ hổng logic nghiệp vụ (Business Logic Vulnerabilities) có thể xảy ra trong đoạn code hiện tại (chú ý phân tích kỹ các tham số đầu vào và mối quan hệ với thực thể Product).
2. Xuất ra danh sách "Quy tắc nghiệp vụ (Business Rules)" theo chuẩn đặc tả tài liệu SRS để làm căn cứ kỹ thuật cho bộ phận Phát triển (Dev) tiến hành viết bản vá lỗi.

[Định dạng yêu cầu]
Trình bày câu trả lời rõ ràng bằng Tiếng Việt, cấu trúc mạch lạc sử dụng Markdown. Danh sách Business Rules cần được định mã hóa (Ví dụ: BR-CART-001, BR-CART-002,...) kèm theo điều kiện và hành động tương ứng khi vi phạm quy tắc.
```

---

### 2. Phản hồi phân tích lỗi logic và danh sách Business Rules từ AI

```markdown
Chào bạn, dưới đây là phân tích chi tiết về lỗ hổng logic trong file `CartService.java` và danh sách Quy tắc nghiệp vụ (Business Rules) đề xuất cho tài liệu SRS.

## 1. Phân tích lỗ hổng logic nghiệp vụ trong Code hiện tại

Đoạn mã nguồn hiện tại đang mắc phải **3 lỗ hổng logic nghiệp vụ nghiêm trọng** có thể bị người dùng khai thác hoặc gây lỗi tính nhất quán dữ liệu:

* **Lỗ hổng 1: Không kiểm soát giá trị của biến số lượng (`quantity`) đầu vào:**
  * Tham số `quantity` nhận vào kiểu dữ liệu `int` nhưng không hề được kiểm tra giới hạn dưới. Nếu kẻ tấn công hoặc client gửi lên một request có `quantity <= 0` (ví dụ: `quantity = -5` hoặc `quantity = -100`):
    * Ở nhánh `if (item != null)` (sản phẩm đã có trong giỏ): Số lượng sản phẩm trong giỏ sẽ bị giảm đi một cách bất hợp pháp (`item.getQuantity() + (-5)`). Người dùng có thể lợi dụng điều này để giảm số lượng sản phẩm hoặc đưa số lượng giỏ hàng về số âm.
    * Ở nhánh `else` (sản phẩm chưa có trong giỏ): Một `CartItem` mới được tạo với số lượng âm (`quantity = -5`) và lưu trực tiếp vào cơ sở dữ liệu.
* **Lỗ hổng 2: Không đối chiếu với số lượng tồn kho (Inventory Stock) của sản phẩm:**
  * Hệ thống truy vấn đối tượng `Product` từ cơ sở dữ liệu nhưng chỉ dùng để kiểm tra sản phẩm có tồn tại hay không (`orElseThrow`), mà không hề kiểm tra số lượng tồn kho khả dụng của sản phẩm (`product.getStockQuantity()`).
  * Người dùng có thể thêm số lượng sản phẩm vào giỏ lớn hơn rất nhiều so với số lượng thực tế đang có trong kho (ví dụ: sản phẩm chỉ còn 2 chiếc nhưng người dùng thêm 100 chiếc vào giỏ hàng). Điều này sẽ dẫn đến lỗi tranh chấp hoặc lỗi xử lý khi tiến hành thanh toán (Overselling).
* **Lỗ hổng 3: Rủi ro tranh chấp đồng thời (Race Condition):**
  * Khi nhiều luồng cùng gọi `addToCart` cho cùng một sản phẩm hoặc khi kiểm tra tồn kho đồng thời mà không áp dụng cơ chế khóa (Locking) thích hợp, số lượng giỏ hàng được tính toán và lưu có thể bị sai lệch so với thực tế.

---

## 2. Danh sách Quy tắc nghiệp vụ (Business Rules - SRS) đề xuất

Để bộ phận Phát triển (Dev) có cơ sở triển khai bản vá lỗi cho phương thức `addToCart`, chúng ta thiết lập các Quy tắc nghiệp vụ sau trong tài liệu SRS:

| Mã Quy Tắc | Tên Quy Tắc | Mô tả chi tiết | Hành động khi vi phạm |
| :--- | :--- | :--- | :--- |
| **BR-CART-001** | Tính hợp lệ của số lượng yêu cầu | Số lượng sản phẩm yêu cầu thêm vào giỏ hàng (`quantity`) trong mỗi yêu cầu gửi lên phải là một số nguyên dương lớn hơn 0 (`quantity > 0`). | Từ chối yêu cầu. Trả về mã lỗi HTTP 400 Bad Request. Thông điệp hiển thị: `"Số lượng sản phẩm thêm vào giỏ hàng phải lớn hơn 0."` |
| **BR-CART-002** | Giới hạn tồn kho khả dụng | Tổng số lượng của một sản phẩm trong giỏ hàng sau khi thêm mới không được vượt quá số lượng hàng tồn kho khả dụng trong cơ sở dữ liệu.<br>Công thức:<br>`Lượng_Hiện_Tại_Trong_Giỏ + Lượng_Thêm_Mới <= Lượng_Tồn_Kho` | Từ chối yêu cầu. Trả về mã lỗi HTTP 400 Bad Request. Thông điệp hiển thị: `"Số lượng yêu cầu vượt quá số lượng hàng còn lại trong kho. Hiện tại sản phẩm này chỉ còn [X] sản phẩm khả dụng."` *(Trong đó X = Lượng_Tồn_Kho - Lượng_Hiện_Tại_Trong_Giỏ)* |
| **BR-CART-003** | Trạng thái hoạt động của sản phẩm | Chỉ cho phép thêm sản phẩm vào giỏ hàng khi sản phẩm đó ở trạng thái đang kinh doanh (`status = 'ACTIVE'`) và không bị đánh dấu xóa tạm thời (`is_deleted = false`). | Từ chối yêu cầu. Trả về mã lỗi HTTP 400 Bad Request. Thông điệp hiển thị: `"Sản phẩm hiện không còn kinh doanh hoặc đã bị ngừng bán."` |
| **BR-CART-004** | Giới hạn tối đa một loại sản phẩm | Nhằm tránh hành vi tấn công từ chối dịch vụ (DoS) giỏ hàng, tổng số lượng của một mã sản phẩm (SKU) trong giỏ hàng của một người dùng không được phép vượt quá **99** đơn vị sản phẩm. | Từ chối yêu cầu. Trả về mã lỗi HTTP 400 Bad Request. Thông điệp hiển thị: `"Bạn chỉ có thể thêm tối đa 99 sản phẩm này vào giỏ hàng."` |
```
