# Chương 3: Gán nhãn (Labeling) - Phương pháp Bộ ba rào cản (Triple-Barrier Method)

## Mở đầu: Câu chuyện của một Trader "tham lam"

Hãy tưởng tượng bạn là một trader vừa mua 1000 cổ phiếu VIC ở mức 85.000 VND. Trong đầu bạn có 3 kịch bản:

1. **Chốt lời**: Nếu giá lên 90.000 VND (+5.9%), bạn sẽ bán để "bỏ túi" lợi nhuận
2. **Cắt lỗ**: Nếu giá xuống 80.000 VND (-5.9%), bạn sẽ bán để "cứu vãn" vốn
3. **Hết thời gian**: Nếu sau 5 ngày không chạm 2 mức trên, bạn cũng sẽ bán

Đây chính là ý tưởng cốt lõi của **Triple-Barrier Method** - một phương pháp gán nhãn "thông minh" giúp chúng ta hiểu được thị trường sẽ "quyết định" như thế nào với mỗi giao dịch.

Nhưng tại sao phương pháp này lại quan trọng đến vậy? Và làm thế nào nó giải quyết được những "đau đầu" mà các phương pháp truyền thống gây ra?

## 1. Vấn đề của phương pháp "Fixed-Time Horizon" truyền thống

### "Bệnh" của phương pháp cũ

Trước khi có Triple-Barrier Method, các nhà nghiên cứu thường sử dụng phương pháp **Fixed-Time Horizon** - tức là gán nhãn dựa trên lợi nhuận sau một khoảng thời gian cố định (ví dụ: 1 ngày, 1 tuần).

Phương pháp này giống như việc bạn chỉ nhìn vào điểm số cuối trận bóng đá để đánh giá cầu thủ, mà không quan tâm anh ta đã chơi tốt hay tệ trong suốt 90 phút trước đó.

**Vấn đề 1: "Oversample" những thời điểm "nhàm chán"**

Khi thị trường ít biến động, phương pháp Fixed-Time sẽ tạo ra rất nhiều nhãn "0" (không thay đổi đáng kể). Điều này giống như việc bạn chụp ảnh mỗi giây một lần trong lúc ngủ - 99% ảnh sẽ giống nhau và không mang thông tin gì.

**Vấn đề 2: "Undersample" những thời điểm "kịch tính"**

Ngược lại, khi thị trường biến động mạnh, một sự kiện quan trọng có thể xảy ra và kết thúc trong vòng vài phút, nhưng phương pháp Fixed-Time lại "bỏ lỡ" vì nó chỉ "nhìn" vào thời điểm cố định.

**Ví dụ thực tế:**
Ngày 24/8/2015, khi thị trường Trung Quốc "đỏ lửa", VN-Index giảm hơn 6% chỉ trong vòng 30 phút đầu phiên sáng. Nếu sử dụng Fixed-Time Horizon 1 ngày, chúng ta sẽ gán nhãn "-1" cho toàn bộ ngày đó, nhưng thực tế "drama" đã kết thúc từ 9h30 sáng.

### Hậu quả: Mô hình ML "học sai bài"

Khi dữ liệu training bị "nhiễu" bởi những vấn đề trên, mô hình Machine Learning sẽ:
- **Học được những pattern "giả"**: Tưởng rằng thị trường luôn biến động theo chu kỳ thời gian cố định
- **Bỏ lỡ những signal quan trọng**: Không nhận ra được những thời điểm thị trường thực sự "quyết định"
- **Overfitting**: Học thuộc lòng dữ liệu training nhưng không dự đoán được tương lai

## 2. Triple-Barrier Method: "Siêu anh hùng" giải cứu thế giới Labeling

### Triết lý cốt lõi: "Để thị trường tự quyết định"

Thay vì ép buộc thị trường phải "trả lời" vào một thời điểm cố định, Triple-Barrier Method cho phép thị trường "tự do" quyết định khi nào sẽ "kết thúc câu chuyện".

Phương pháp này giống như việc bạn đặt 3 "cảnh báo" trên điện thoại:
1. **Cảnh báo chốt lời**: Khi giá cổ phiếu tăng đủ mức mong muốn
2. **Cảnh báo cắt lỗ**: Khi giá cổ phiếu giảm quá mức chấp nhận được
3. **Cảnh báo hết thời gian**: Khi đã chờ đợi quá lâu mà không có gì xảy ra

Cảnh báo nào "kêu" trước sẽ quyết định nhãn cho giao dịch đó.

### Cơ chế hoạt động: "3 rào cản" bảo vệ

Hãy tưởng tượng bạn là một "chiến binh" bước vào "chiến trường" thị trường với 3 lớp "giáp" bảo vệ:

#### **Rào cản 1: Upper Barrier (Chốt lời)**
- **Mục đích**: Bảo vệ lợi nhuận khi thị trường "ủng hộ" quyết định của bạn
- **Công thức**: `Giá hiện tại × (1 + pt)` với pt là tỷ lệ chốt lời mong muốn
- **Ví dụ**: Mua VIC ở 85.000 VND, đặt pt = 5%, Upper Barrier = 85.000 × 1.05 = 89.250 VND
- **Nhãn**: +1 (Long thành công)

#### **Rào cản 2: Lower Barrier (Cắt lỗ)**
- **Mục đích**: Hạn chế tổn thất khi thị trường "phản đối" quyết định của bạn
- **Công thức**: `Giá hiện tại × (1 - sl)` với sl là tỷ lệ cắt lỗ chấp nhận được
- **Ví dụ**: Mua VIC ở 85.000 VND, đặt sl = 3%, Lower Barrier = 85.000 × 0.97 = 82.450 VND
- **Nhãn**: -1 (Long thất bại)

#### **Rào cản 3: Time Barrier (Hết thời gian)**
- **Mục đích**: Tránh "mắc kẹt" trong những giao dịch "không đi đến đâu"
- **Cơ chế**: Đặt thời hạn tối đa cho mỗi giao dịch (ví dụ: 5 ngày, 10 ngày)
- **Nhãn**: 0 (Không có kết quả rõ ràng) hoặc dựa trên hướng giá tại thời điểm hết hạn

### Ví dụ minh họa: "Cuộc phiêu lưu" của cổ phiếu FPT

Giả sử ngày 1/3/2024, bạn "đặt cược" rằng FPT sẽ tăng giá. Lúc này FPT đang ở mức 120.000 VND.

**Thiết lập 3 rào cản:**
- Upper Barrier: 120.000 × 1.04 = 124.800 VND (+4%)
- Lower Barrier: 120.000 × 0.97 = 116.400 VND (-3%)
- Time Barrier: 7 ngày (đến 8/3/2024)

**Kịch bản 1: "Thắng lớn"**
Ngày 3/3, FPT tăng lên 125.000 VND → Chạm Upper Barrier → Nhãn: +1

**Kịch bản 2: "Thua đau"**
Ngày 2/3, FPT giảm xuống 115.000 VND → Chạm Lower Barrier → Nhãn: -1

**Kịch bản 3: "Không có gì xảy ra"**
Đến 8/3, FPT vẫn dao động quanh 119.000-121.000 VND → Hết thời gian → Nhãn: 0

## 3. "Bí kíp" tính toán Dynamic Thresholds - Ngưỡng thông minh

### Vấn đề của ngưỡng "cứng nhắc"

Nếu bạn luôn đặt chốt lời/cắt lỗ ở mức cố định (ví dụ: +5%/-3%), bạn sẽ gặp phải tình huống "áo rộng cho người gầy, áo chật cho người béo":

- **Với cổ phiếu ít biến động** (như VCB): Ngưỡng 5% có thể quá "tham lam", hiếm khi chạm được
- **Với cổ phiếu biến động mạnh** (như các cổ phiếu penny): Ngưỡng 5% có thể quá "dễ dãi", chạm liên tục

### Giải pháp: Dynamic Thresholds dựa trên Volatility

Thay vì sử dụng ngưỡng cố định, chúng ta tính toán ngưỡng dựa trên **độ biến động lịch sử** của từng cổ phiếu.

#### **Công thức "thần thánh":**

```
pt (chốt lời) = k × σ × √(t)
sl (cắt lỗ) = k × σ × √(t)
```

Trong đó:
- **σ (sigma)**: Độ lệch chuẩn của lợi nhuận hàng ngày
- **t**: Số ngày dự kiến nắm giữ
- **k**: Hệ số điều chỉnh (thường từ 1-3)

#### **Ví dụ tính toán thực tế:**

**Bước 1: Tính volatility của VIC**
- Lấy dữ liệu giá VIC trong 30 ngày gần nhất
- Tính lợi nhuận hàng ngày: `return = (giá_hôm_nay - giá_hôm_qua) / giá_hôm_qua`
- Tính độ lệch chuẩn: σ = 2.5% (giả sử)

**Bước 2: Áp dụng công thức**
- Dự kiến nắm giữ: t = 5 ngày
- Hệ số: k = 2
- pt = sl = 2 × 2.5% × √5 = 2 × 2.5% × 2.236 = 11.18%

**Bước 3: Thiết lập barriers**
- Giá mua: 85.000 VND
- Upper Barrier: 85.000 × 1.1118 = 94.503 VND
- Lower Barrier: 85.000 × 0.8882 = 75.497 VND

### Lợi ích của Dynamic Thresholds

1. **"Công bằng" cho mọi cổ phiếu**: Cổ phiếu ít biến động có ngưỡng thấp, cổ phiếu biến động mạnh có ngưỡng cao
2. **Thích ứng với thời gian**: Nắm giữ lâu hơn → ngưỡng cao hơn (do có thêm thời gian để biến động)
3. **Phản ánh thực tế thị trường**: Dựa trên dữ liệu lịch sử thực tế, không phải "đoán mò"

## 4. So sánh Triple-Barrier và Fixed-Time Horizon

### Bảng so sánh chi tiết

| Tiêu chí | Fixed-Time Horizon | Triple-Barrier Method |
|----------|-------------------|----------------------|
| **Triết lý** | "Ép" thị trường trả lời đúng giờ | Để thị trường "tự do" quyết định |
| **Xử lý biến động** | Bỏ qua timing thực tế | Bắt được timing chính xác |
| **Chất lượng nhãn** | Nhiều "nhiễu", không rõ ràng | Rõ ràng, có ý nghĩa kinh tế |
| **Độ phức tạp** | Đơn giản như "cơm trắng" | Phức tạp hơn nhưng "bổ dưỡng" |
| **Khả năng tùy chỉnh** | Hạn chế (chỉ có thời gian) | Linh hoạt (3 tham số độc lập) |
| **Ứng dụng ML** | Dễ overfitting | Generalization tốt hơn |
| **Phù hợp với** | Nghiên cứu học thuật | Trading thực tế |

### Kết luận:

Triple-Barrier Method thắng áp đảo với những lý do:

1. **"Sát thực tế" hơn**: Phản ánh cách trader thực sự nghĩ và hành động
2. **"Thông tin sạch" hơn**: Ít nhiễu, nhiều signal có ý nghĩa
3. **"Linh hoạt" hơn**: Có thể điều chỉnh theo từng chiến lược cụ thể
4. **"Hiệu quả" hơn**: Mô hình ML học được pattern thực tế, không phải pattern giả

## 5. Meta-Labeling: "Siêu kỹ năng" nâng cao

### Vấn đề của "nhị phân" truyền thống

Hầu hết các mô hình ML truyền thống chỉ trả lời câu hỏi: "Nên mua hay bán?"

Nhưng trong thực tế trading, câu hỏi quan trọng hơn là: "Nếu tôi đã biết nên mua, thì tôi có nên mua THẬT KHÔNG?"

Đây chính là lúc **Meta-Labeling** phát huy tác dụng.

### Meta-Labeling là gì?

Meta-Labeling là phương pháp "2 tầng" trong việc ra quyết định:

**Tầng 1 - Primary Model**: Quyết định hướng (mua/bán)
- Input: Các features kỹ thuật, cơ bản
- Output: +1 (mua) hoặc -1 (bán)
- Ví dụ: Mô hình momentum cho biết "nên mua VIC"

**Tầng 2 - Meta Model**: Quyết định có nên thực hiện hay không
- Input: Kết quả từ Primary Model + các features bổ sung
- Output: 1 (thực hiện) hoặc 0 (bỏ qua)
- Ví dụ: Meta model đánh giá "tín hiệu mua VIC này có đáng tin không?"

### Ví dụ thực tế: "Cố vấn" thông minh

Tưởng tượng bạn có một "cố vấn đầu tư" (Primary Model) luôn đưa ra lời khuyên mua/bán. Nhưng bạn cũng có một "cố vấn thứ hai" (Meta Model) đánh giá xem lời khuyên đó có nên nghe theo không.

**Tình huống 1:**
- Primary Model: "Mua VIC" (dựa trên tín hiệu kỹ thuật)
- Meta Model nhận thấy: Volume thấp, thị trường không ổn định
- Quyết định cuối: Bỏ qua tín hiệu mua

**Tình huống 2:**
- Primary Model: "Mua VIC" (cùng tín hiệu kỹ thuật)
- Meta Model nhận thấy: Volume cao, sentiment tích cực
- Quyết định cuối: Thực hiện mua

### Lợi ích "khủng" của Meta-Labeling

1. **Tăng Precision**: Giảm số lượng "false positive" - những tín hiệu sai
2. **Cải thiện Sharpe Ratio**: Chỉ thực hiện những giao dịch có xác suất thành công cao
3. **Quản lý rủi ro tốt hơn**: Tránh giao dịch trong những điều kiện thị trường bất lợi
4. **Kết hợp nhiều chiến lược**: Có thể áp dụng cho bất kỳ Primary Model nào

### "Case study" thực tế: Cải thiện chiến lược RSI

**Chiến lược gốc (chỉ RSI):**
- Mua khi RSI < 30, bán khi RSI > 70
- Số giao dịch: 100
- Tỷ lệ thắng: 55%
- Sharpe ratio: 0.8

**Sau khi áp dụng Meta-Labeling:**
- Primary Model: Tín hiệu RSI
- Meta Model: Đánh giá thêm volume, sentiment, volatility
- Số giao dịch: 60 (giảm 40%)
- Tỷ lệ thắng: 72% (tăng 17%)
- Sharpe ratio: 1.4 (tăng 75%)

## Kết luận: Từ "nghệ thuật" đến "khoa học" - Cách mạng trong Labeling

Nếu việc gán nhãn truyền thống giống như "bói toán" - đoán mò dựa trên thời gian cố định, thì Triple-Barrier Method chính là "khoa học" - dựa trên logic kinh tế và hành vi thị trường thực tế.

### **Triết lý cốt lõi**: "Để thị trường tự kể câu chuyện"

Thay vì ép buộc thị trường phải "trả lời" vào những thời điểm chúng ta muốn, Triple-Barrier Method cho phép thị trường "tự do" quyết định khi nào câu chuyện kết thúc. Đây chính là sự khác biệt giữa "nghe theo ý mình" và "lắng nghe thị trường".

### **Bộ công cụ "thần thánh"**:

- **Triple-Barrier Method**: Chiếc "la bàn" đáng tin cậy - giúp định hướng rõ ràng trong "rừng" dữ liệu tài chính
- **Dynamic Thresholds**: Bộ "cảm biến" thông minh - tự động điều chỉnh theo từng "địa hình" thị trường
- **Meta-Labeling**: Hệ thống "kiểm soát chất lượng" - đảm bảo chỉ những tín hiệu tốt nhất được "xuất xưởng"

### **Lợi ích "khủng" mà bạn nhận được**:

1. **Labels có ý nghĩa kinh tế**: Mỗi nhãn đều phản ánh một quyết định trading thực tế
2. **Giảm overfitting**: Mô hình ML học được pattern thực, không phải pattern giả
3. **Tăng hiệu quả trading**: Chỉ tập trung vào những thời điểm thị trường thực sự "có chuyện"
4. **Linh hoạt và tùy chỉnh**: Có thể điều chỉnh theo từng chiến lược và thị trường cụ thể

### **Thông điệp cuối cùng**:

Đừng chỉ là một "thợ máy" áp dụng công thức có sẵn. Hãy trở thành "nghệ nhân" biết cách "lắng nghe" thị trường và tạo ra những "tác phẩm" labeling phản ánh đúng bản chất của thị trường tài chính.

Nhớ rằng: **"Labeling tốt là nền tảng của mọi mô hình ML thành công. Và Triple-Barrier Method chính là chìa khóa để mở ra cánh cửa thành công đó."**

*"Thị trường không bao giờ sai, chỉ có cách chúng ta hiểu thị trường mới có thể sai. Triple-Barrier Method giúp chúng ta hiểu thị trường đúng cách hơn."* - Marcos López de Prado

Trong bài tiếp theo, chúng ta sẽ tìm hiểu về **Sample Weights** - cách "cân đo đong đếm" tầm quan trọng của từng mẫu dữ liệu, một bước quan trọng khác trong pipeline Machine Learning cho tài chính.