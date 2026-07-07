# BÀI 1: Phân tích & Lựa chọn

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B tối ưu nhất vì mô tả đầy đủ và rõ ràng 5 thành phần cốt lõi của Prompt gồm: **Vai trò – Mục tiêu – Ngữ cảnh – Ràng buộc – Định dạng**. Nhờ đó, AI có thể refactor mã nguồn đúng hướng sử dụng **guard clauses / return sớm** mà vẫn bảo toàn logic nghiệp vụ ban đầu.

---

## 2. Phân tích phương án B theo 5 thành phần Prompt

### 1. Vai trò – Role

Câu:

**“Hãy đóng vai trò là một Java Senior Developer.”**

Prompt xác định rõ AI cần hành động như một lập trình viên Java cấp cao.

**Vai trò:** Định hướng AI áp dụng tư duy refactoring, Clean Code và tổ chức mã nguồn chuyên nghiệp, thay vì chỉ sửa cú pháp đơn giản.

---

### 2. Mục tiêu – Goal

Câu:

**“Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm).”**

Mục tiêu rất cụ thể:

* Refactor `DiscountService`.
* Giảm `if-else` lồng nhau.
* Sử dụng đúng kỹ thuật `guard clauses`.
* Áp dụng `return` sớm.

**Vai trò:** Giúp AI hiểu chính xác phương pháp tái cấu trúc cần sử dụng, tránh tự ý chuyển sang kỹ thuật khác.

---

### 3. Ngữ cảnh – Context

Ngữ cảnh được thể hiện qua:

* Class cần xử lý là `DiscountService`.
* Logic hiện tại có các nhánh điều kiện lồng nhau phức tạp.
* Mục đích là refactor mã nguồn Java cũ.
* Môi trường sử dụng Java 11.

**Vai trò:** Giúp AI hiểu đây là bài toán cải thiện mã nguồn có sẵn, không phải viết mới hoàn toàn.

---

### 4. Ràng buộc – Constraint

Câu:

**“Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11.”**

Đây là phần đặc biệt quan trọng vì yêu cầu AI:

* Không làm thay đổi mức chiết khấu.
* Không làm sai các nhánh VIP và không VIP.
* Không thay đổi tham số đầu vào.
* Không thay đổi kiểu trả về.
* Đảm bảo tương thích Java 11.

**Vai trò:** Ngăn AI tối ưu quá mức hoặc tự ý thay đổi hành vi của chương trình.

Ví dụ, logic cũ phải được bảo toàn:

* VIP, `amount > 1000`, ngày lễ → `25%`.
* VIP, `amount > 1000`, không phải ngày lễ → `20%`.
* VIP, `amount <= 1000` → `15%`.
* Không VIP, `amount > 500`, ngày lễ → `10%`.
* Không VIP, `amount > 500`, không phải ngày lễ → `5%`.
* Các trường hợp còn lại → `0`.

---

### 5. Định dạng – Format

Câu:

**“Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.”**

Prompt quy định rõ:

* Phải trả về mã nguồn Java hoàn chỉnh.
* Có thể sao chép và sử dụng.
* Có phần giải thích bằng tiếng Việt.
* Giải thích ngắn gọn, không lan man.

**Vai trò:** Giúp đầu ra rõ ràng, dễ kiểm tra và dễ áp dụng.

---

## 3. Vì sao phương án B tối ưu nhất?

Phương án B không chỉ yêu cầu “làm code đẹp hơn” mà xác định chính xác:

| Thành phần | Nội dung                                     |
| ---------- | -------------------------------------------- |
| Vai trò    | Java Senior Developer                        |
| Mục tiêu   | Refactor nested conditions                   |
| Ngữ cảnh   | Class `DiscountService`, mã Java cũ          |
| Ràng buộc  | Giữ nguyên nghiệp vụ, kiểu dữ liệu, Java 11  |
| Định dạng  | Code Java hoàn chỉnh + giải thích tiếng Việt |

Nhờ vậy, khả năng AI sinh đúng kết quả ngay từ lần đầu cao hơn và giảm nguy cơ phải chỉnh sửa thủ công.

---

## 4. Vì sao loại phương án A?

**Phương án A:**

> “Tái cấu trúc code Java trên để nó đẹp hơn.”

### Nhược điểm

**Vai trò:** Thiếu.
Không xác định AI là Java Developer hay chuyên gia Clean Code.

**Mục tiêu:** Quá mơ hồ.
Cụm từ “đẹp hơn” mang tính chủ quan. AI không biết phải:

* Dùng guard clauses.
* Tách method.
* Dùng Strategy Pattern.
* Dùng ternary operator.
* Hay chỉ đổi tên biến.

**Ngữ cảnh:** Chưa rõ mục tiêu bảo trì và vấn đề nested conditions.

**Ràng buộc:** Thiếu hoàn toàn.
Không yêu cầu giữ nguyên nghiệp vụ, nên AI có thể vô tình thay đổi mức chiết khấu.

**Định dạng:** Không có.
AI có thể chỉ đưa ra gợi ý lý thuyết mà không cung cấp class Java hoàn chỉnh.

### Hệ quả

Kết quả khó dự đoán và có nguy cơ không đúng yêu cầu đề bài về `guard clauses`.

---

## 5. Vì sao loại phương án C?

**Phương án C:**

> “Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể.”

### Nhược điểm

Phương án C có mục tiêu giảm `if-else`, nhưng lựa chọn công cụ chưa phù hợp.

#### Thứ nhất, sai hướng kỹ thuật

Đề bài yêu cầu sử dụng:

**Guard clauses / return sớm**

Trong khi phương án C lại ép AI sử dụng:

**Java Stream API**

Stream API phù hợp chủ yếu với xử lý tập hợp dữ liệu theo chuỗi thao tác như:

* `filter`
* `map`
* `reduce`
* `collect`

Trong bài toán này, phương thức chỉ đang xử lý một tập hợp các điều kiện nghiệp vụ trên ba biến:

```java
type
amount
isHoliday
```

Do đó, sử dụng Stream API có thể làm code phức tạp hơn thay vì dễ đọc hơn.

#### Thứ hai, “viết ngắn gọn nhất có thể” không đồng nghĩa với Clean Code

Code ngắn chưa chắc:

* Dễ đọc.
* Dễ bảo trì.
* Dễ kiểm thử.
* Dễ hiểu nghiệp vụ.

Việc cố rút ngắn có thể tạo ra:

* Lambda phức tạp.
* Điều kiện khó theo dõi.
* Ternary operator lồng nhau.
* Logic khó debug.

#### Thứ ba, thiếu ràng buộc bảo toàn nghiệp vụ

Phương án C không nói rõ:

* Giữ nguyên mức chiết khấu.
* Không thay đổi đầu vào.
* Không thay đổi kiểu trả về.

### Nguy cơ

AI có thể viết code ngắn hơn nhưng:

* Không còn đúng logic cũ.
* Khó đọc hơn.
* Không sử dụng guard clauses.
* Lạm dụng Stream API không cần thiết.

---

## 6. Kết luận

**Đáp án đúng: Phương án B.**

Phương án B tối ưu nhất vì cung cấp đầy đủ 5 thành phần Prompt và định hướng chính xác AI thực hiện đúng kỹ thuật yêu cầu:

**Vai trò → Java Senior Developer**
**Mục tiêu → Refactor nested conditions**
**Ngữ cảnh → DiscountService trong mã nguồn Java cũ**
**Ràng buộc → Giữ nguyên nghiệp vụ, kiểu dữ liệu, Java 11**
**Định dạng → Code Java hoàn chỉnh + giải thích tiếng Việt**

Trong khi đó:

* **A** quá mơ hồ, dễ khiến AI tự suy đoán cách refactor.
* **C** ép sử dụng Stream API không phù hợp và có nguy cơ làm code khó hiểu hoặc thay đổi logic.

**Kết luận cuối cùng: Chọn phương án B vì đây là Prompt rõ ràng, có cấu trúc và kiểm soát tốt cả phương pháp refactor lẫn tính đúng đắn của nghiệp vụ.**
