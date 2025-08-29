# Bài 1: Giới thiệu các loại dữ liệu tài chính

## 1. Động lực và tầm quan trọng

Trong thời đại Học máy (Machine Learning) áp dụng vào tài chính, việc hiểu và xử lý đúng các loại dữ liệu tài chính là yếu tố then chốt quyết định thành công của bất kỳ chiến lược đầu tư nào. Tuy nhiên, điều quan trọng không chỉ là biết cách xử lý dữ liệu, mà còn phải bắt đầu từ đúng nguồn dữ liệu. Như **Marcos López de Prado** - tác giả cuốn "Advances in Financial Machine Learning" cảnh báo:

> "Bạn không nên sử dụng tập dữ liệu đã xử lý của người khác, vì kết quả có thể xảy ra là bạn sẽ khám phá ra những gì người khác đã biết hoặc sẽ sớm tìm ra. Lý tưởng nhất, điểm khởi đầu của bạn là một tập hợp dữ liệu thô, chưa được cấu trúc mà bạn sẽ xử lý theo cách dẫn đến các đặc trưng có tính thông tin cao."
> 

Việc làm chủ dữ liệu tài chính không chỉ giúp chúng ta tránh được những sai lầm phổ biến mà còn mở ra cơ hội khám phá những góc nhìn độc đáo mà đối thủ cạnh tranh chưa khai thác được.

## 2. Các loại dữ liệu tài chính thiết yếu

Dữ liệu tài chính được phân loại thành bốn nhóm chính, được sắp xếp theo thứ tự tăng dần về độ đa dạng:

### Bảng tổng quan các loại dữ liệu tài chính

| Dữ liệu Cơ bản | Dữ liệu Thị trường | Phân tích | Dữ liệu Thay thế |
|---|---|---|---|
| • Tài sản<br>• Nợ phải trả<br>• Doanh thu<br>• Chi phí/Thu nhập<br>• Biến vĩ mô | • Giá/Lợi suất/Biến động ngầm<br>• Khối lượng<br>• Cổ tức/Phiếu lãi<br>• Lãi suất mở<br>• Báo giá/Hủy bỏ<br>• Bên tấn công | • Khuyến nghị của nhà phân tích<br>• Xếp hạng tín dụng<br>• Kỳ vọng thu nhập<br>• Tình cảm tin tức | • Hình ảnh vệ tinh/CCTV<br>• Tìm kiếm Google<br>• Twitter/Chat<br>• Metadata |

### 2.1 Dữ liệu Cơ bản (Fundamental Data)

#### Định nghĩa và đặc điểm
Dữ liệu cơ bản bao gồm thông tin có thể tìm thấy trong các báo cáo pháp lý và phân tích kinh doanh. Chủ yếu là dữ liệu kế toán, được báo cáo theo quý.

#### Các thành phần chính:
- **Tài sản**
- **Nợ phải trả** 
- **Doanh thu**
- **Chi phí/Thu nhập**
- **Biến số kinh tế vĩ mô**

Việc sử dụng dữ liệu cơ bản trong thực tế không hề đơn giản như vẻ ngoài của nó. Nhiều nhà đầu tư mới thường mắc phải những sai lầm nghiêm trọng khi làm việc với loại dữ liệu này, dẫn đến những kết quả đầu tư không như mong đợi. Hiểu rõ những thách thức này không chỉ giúp bạn tránh được những cạm bẫy phổ biến, mà còn là chìa khóa để khai thác hiệu quả nguồn dữ liệu quý giá này.

#### Những thách thức quan trọng:

**1. Vấn đề về thời gian phát hành (Publication Lag)**

Một sai lầm phổ biến của người mới bắt đầu là giả định rằng dữ liệu này được công bố vào cuối kỳ báo cáo. Điều này không bao giờ đúng.

*Ví dụ thực tế:* Dữ liệu cơ bản được Bloomberg công bố thường được gắn với ngày cuối cùng trong báo cáo, nhưng ngày này có thể sớm hơn ngày phát hành thực tế (thường là 1.5 tháng). Bloomberg đang gán những giá trị đó cho một ngày mà chúng chưa được biết đến.

**2. Vấn đề Backfilling và Reinstated Values**

- **Backfilling**: Dữ liệu bị thiếu được gán giá trị, ngay cả khi những giá trị đó chưa được biết tại thời điểm đó
- **Reinstated Value**: Giá trị được sửa đổi để điều chỉnh bản phát hành ban đầu không chính xác

*Hậu quả:* Nhiều nghiên cứu trong lĩnh vực factor-investing sử dụng dữ liệu cơ bản không được căn chỉnh đúng thời gian, dẫn đến kết quả không thể tái tạo được khi dữ liệu được căn chỉnh chính xác.

#### Đánh giá tổng quan

Dữ liệu cơ bản có ưu điểm lớn về khả năng tiếp cận và tính chuẩn hóa cao, giúp việc so sánh và phân tích trở nên dễ dàng. Tuy nhiên, tần suất cập nhật thấp (chỉ theo quý) và tính phổ biến cao có thể làm giảm giá trị thông tin, vì hầu hết các cơ hội đầu tư dựa trên dữ liệu này đã được khai thác. Do đó, dữ liệu cơ bản thường phát huy hiệu quả tốt nhất khi được kết hợp với các loại dữ liệu khác để tạo ra góc nhìn toàn diện hơn.

### 2.2 Dữ liệu Thị trường (Market Data)

#### Định nghĩa
Dữ liệu thị trường bao gồm tất cả hoạt động giao dịch diễn ra trên sàn giao dịch (như CME) hoặc nền tảng giao dịch (như MarketAxess).

#### Các thành phần chính:
- **Giá/Lợi suất/Biến động giá ngầm định(Price/Yield/Implied Volatility)**
- **Khối lượng giao dịch (Volume)**
- **Cổ tức/Coupon (Dividend/Coupons)**
- **Lãi suất mở (Open Interest)**
- **Báo giá/Hủy lệnh (Quotes/Cancellations)**
- **Phía khởi xướng (Aggressor Side)**

Dữ liệu thị trường bao gồm nhiều lớp thông tin phong phú. Lớp cơ bản nhất là **giá, lợi suất và biến động giá ngầm định**, thể hiện định giá tài sản tại từng thời điểm. **Khối lượng giao dịch** cho biết mức độ quan tâm và thanh khoản của thị trường. **Cổ tức và coupon** phản ánh dòng tiền mà nhà đầu tư nhận được. **Lãi suất mở** (open interest) trong thị trường phái sinh cho thấy tổng số hợp đồng chưa đóng. Cuối cùng, **báo giá/hủy lệnh** và **phía khởi xướng** cung cấp thông tin chi tiết về động thái giao dịch và ý định của các bên tham gia.

Tuy nhiên, đằng sau những con số giá và khối lượng mà chúng ta thường thấy, còn ẩn chứa một kho báu thông tin vô cùng quý giá - đó chính là dữ liệu FIX Messages. Đây là "DNA" thực sự của mọi giao dịch, chứa đựng những thông tin chi tiết nhất về cách thức thị trường vận hành.

#### Dữ liệu FIX Messages - Kho báu thông tin ẩn giấu

**FIX Messages là gì?**
FIX (Financial Information eXchange) Messages là "ngôn ngữ" chuẩn mà các hệ thống giao dịch sử dụng để trao đổi thông tin. Hãy tưởng tượng như các tin nhắn WhatsApp giữa các máy tính giao dịch - mỗi lệnh mua/bán, hủy lệnh, hay thay đổi giá đều được ghi lại chi tiết.

**Tại sao FIX Messages lại quan trọng?**

Lý tưởng nhất là nhà cung cấp dữ liệu cung cấp cho bạn nguồn cấp dữ liệu thô (raw feed) này. Với dữ liệu FIX Messages, bạn có thể tái tạo hoàn toàn sổ lệnh giao dịch (order book) từng giây một cách chính xác. Quan trọng hơn, bạn sẽ hiểu được "ai đang làm gì" trên thị trường thông qua các mô hình giao dịch đặc trưng. Điều này mở ra khả năng phát hiện các mô hình giao dịch ẩn giấu mà các phương pháp phân tích truyền thống không thể nhận ra.

**Ứng dụng thực tế - Trở thành "thám tử" thị trường:**

1. **Phát hiện thuật toán TWAP (Time-Weighted Average Price)**:
   - TWAP là chiến lược chia nhỏ lệnh lớn thành nhiều lệnh nhỏ để tránh làm biến động giá
   - Ví dụ: Thay vì mua 1 triệu cổ phiếu một lúc, thuật toán sẽ mua 10.000 cổ phiếu mỗi 5 phút
   - **Mục đích phát hiện**: Các quỹ hedge khác có thể "đoán trước" và mua trước (front-run) để kiếm lời từ việc giá sẽ tăng khi lệnh lớn hoàn tất
     > *Lưu ý: Quỹ hedge (hedge fund) là các quỹ đầu tư chuyên nghiệp sử dụng nhiều chiến lược phức tạp để tạo lợi nhuận, bao gồm cả việc "hedge" (phòng ngừa rủi ro) bằng cách đầu tư ngược chiều để bảo vệ danh mục.*
   - **Ứng dụng**: Nếu bạn phát hiện được mô hình TWAP, bạn có thể tránh giao dịch cùng thời điểm hoặc tận dụng xu hướng giá

2. **Nhận diện trader GUI (giao dịch thủ công)**:
   - Trader con người thường giao dịch theo "lô tròn" (100, 500, 1000 cổ phiếu) vì dễ tính toán
   - Thuật toán thường giao dịch số lẻ (247, 1,337 cổ phiếu) để tối ưu hóa
   - **Mục đích phân tích**: Ước tính tỷ lệ giao dịch thủ công vs tự động tại thời điểm cụ thể
   - **Ứng dụng**: Khi tỷ lệ giao dịch thủ công cao, thị trường có thể biến động mạnh hơn do cảm xúc con người

#### Đánh giá tổng quan

Dữ liệu thị trường mang lại những lợi thế đáng kể cho những ai có khả năng khai thác. Độ phức tạp trong xử lý tạo ra rào cản cạnh tranh tự nhiên, giúp bảo vệ lợi thế của những người có kỹ năng. Với khối lượng khổng lồ (hơn 10 TB được tạo ra hàng ngày), dữ liệu này cung cấp nguồn thông tin phong phú cho nghiên cứu chiến lược. Tuy nhiên, điều này cũng đồng nghĩa với việc cần có kỹ năng xử lý dữ liệu cao và hạ tầng công nghệ mạnh mẽ. Dữ liệu thị trường đặc biệt phù hợp cho việc phát triển chiến lược giao dịch tần số cao và phân tích vi cấu trúc thị trường (nghiên cứu cách thức giao dịch diễn ra ở mức độ chi tiết nhất).

### 2.3 Dữ liệu Phân tích (Analytics)

#### Định nghĩa
Dữ liệu phân tích có thể được coi là dữ liệu phái sinh, dựa trên nguồn gốc ban đầu, có thể là dữ liệu cơ bản, dữ liệu thị trường, dữ liệu thay thế, hoặc thậm chí là tập hợp của các dữ liệu phân tích khác.

#### Đặc điểm nhận dạng
Điều đặc trưng của dữ liệu phân tích không phải là nội dung thông tin, mà là:
- Không sẵn có từ nguồn gốc ban đầu
- Đã được xử lý theo một cách cụ thể

#### Các thành phần chính:
- **Khuyến nghị của nhà phân tích (Analyst Recommendations)**
- **Xếp hạng tín dụng (Credit Ratings)**
- **Kỳ vọng thu nhập (Earnings Expectations)**
- **Tâm lý tin tức (News Sentiment)**

#### Nguồn cung cấp
- Ngân hàng đầu tư và công ty nghiên cứu bán thông tin có giá trị từ phân tích sâu về mô hình kinh doanh, hoạt động, cạnh tranh, triển vọng của công ty
- Các công ty chuyên môn bán thống kê từ dữ liệu thay thế (ví dụ: tâm lý thị trường từ báo cáo tin tức và mạng xã hội)

#### Đánh giá tổng quan

Dữ liệu phân tích có ưu điểm lớn là tín hiệu đã được trích xuất sẵn từ nguồn thô, giúp tiết kiệm thời gian và công sức xử lý. Tuy nhiên, sự tiện lợi này đi kèm với chi phí cao và một số rủi ro quan trọng. Phương pháp sản xuất có thể thiên lệch hoặc thiếu minh bạch, ảnh hưởng đến chất lượng tín hiệu. Hơn nữa, bạn sẽ không phải là người tiêu dùng duy nhất, có nghĩa là lợi thế cạnh tranh có thể bị giảm. Dữ liệu phân tích thường phát huy tác dụng tốt nhất khi được sử dụng để bổ sung cho các nguồn dữ liệu khác, đặc biệt hiệu quả trong phân tích tâm lý thị trường và xác nhận tín hiệu.

### 2.4 Dữ liệu Thay thế (Alternative Data)

#### Định nghĩa và bản chất

**Dữ liệu thay thế (Alternative Data)** là loại dữ liệu đặc biệt được định nghĩa là **"thông tin chính"** (primary information) - nghĩa là thông tin gốc, chưa được xử lý hoặc phản ánh trong bất kỳ nguồn dữ liệu nào khác.

**Tại sao gọi là "thông tin chính"?**

Hãy tưởng tượng một chuỗi sự kiện diễn ra theo thứ tự thời gian:

1. **Thực tế xảy ra** → Tàu chở dầu di chuyển, máy khoan hoạt động, đường ống vận chuyển dầu tăng
2. **Báo cáo tài chính** → Exxon Mobile công bố lợi nhuận tăng (sau vài tháng)
3. **Thị trường phản ứng** → Giá cổ phiếu tăng vọt
4. **Phân tích thứ cấp** → Các nhà phân tích viết bình luận về báo cáo

> *"Trước khi Exxon Mobile công bố lợi nhuận tăng, trước khi giá thị trường tăng vọt, trước khi các nhà phân tích viết bình luận về báo cáo mới nhất, trước tất cả những điều đó, đã có sự di chuyển của tàu chở dầu, máy khoan và lưu lượng đường ống. Chúng xảy ra trước các hoạt động này được phản ánh trong các loại dữ liệu khác hàng tháng."*

**Điểm khác biệt cốt lõi:**
- **Dữ liệu truyền thống** (dữ liệu cơ bản, dữ liệu thị trường): Phản ánh những gì đã xảy ra và được báo cáo
- **Dữ liệu thay thế**: Ghi nhận những gì đang xảy ra ngay tại thời điểm hiện tại, trước khi được "dịch" thành các báo cáo chính thức

**Ví dụ minh họa đơn giản:**

Giả sử bạn muốn dự đoán doanh thu của một chuỗi cửa hàng bán lẻ:

- **Cách truyền thống**: Đợi báo cáo tài chính quý (sau 1.5 tháng) → Phân tích doanh thu đã qua
- **Cách sử dụng dữ liệu thay thế**: 
  - Đếm số xe trong bãi đỗ qua hình ảnh vệ tinh (real-time)
  - Theo dõi lưu lượng truy cập website (hàng ngày)
  - Phân tích dữ liệu thẻ tín dụng (hàng tuần)
  
→ **Kết quả**: Dự đoán được xu hướng doanh thu trước khi công ty công bố, tạo lợi thế đầu tư

#### Các loại dữ liệu thay thế phổ biến

Dữ liệu thay thế được phân biệt theo ba nguồn sản xuất chính:

**1. Dữ liệu từ cá nhân (Individual-Generated Data):**
- Mạng xã hội (Social Media)
- Tin tức và bài viết (News Articles)
- Tìm kiếm web (Web Searches)
- Đánh giá và bình luận trực tuyến

**2. Dữ liệu từ quy trình kinh doanh (Business Process Data):**
- **Giao dịch thương mại** phản ánh hoạt động kinh tế thực tế đang diễn ra. 
- **Dữ liệu doanh nghiệp nội bộ** cung cấp thông tin chi tiết về hoạt động công ty. 
- **Thông tin từ cơ quan chính phủ** mang lại dữ liệu chính thức về các chỉ số kinh tế. 
- **Dữ liệu chuỗi cung ứng** cho phép theo dõi luồng hàng hóa và dịch vụ.
- **Dữ liệu từ cảm biến (Sensor Data)**:
- **Hình ảnh vệ tinh** cho phép theo dõi hoạt động kinh tế từ không gian. 
- **Dữ liệu định vị địa lý** và **thông tin thời tiết** cung cấp bối cảnh môi trường. 
- **Camera giám sát** và **cảm biến IoT** ghi nhận hoạt động thời gian thực tại các địa điểm cụ thể.

#### Ví dụ ứng dụng thực tế và giá trị kinh tế

**Dữ liệu vệ tinh và hình ảnh:**
- **Giám sát tàu chở dầu**: Theo dõi di chuyển của tàu chở dầu để dự báo giá năng lượng trước khi báo cáo tồn kho chính thức được công bố
- **Hoạt động giao thông qua đường hầm**: Đánh giá mức độ hoạt động kinh tế của khu vực
- **Mức độ đầy của bãi đỗ xe**: Dự báo doanh thu bán lẻ của các trung tâm thương mại
- **Hoạt động tại cảng biển**: Theo dõi xuất nhập khẩu để dự báo GDP và hoạt động thương mại
- **Mức độ hoạt động nhà máy**: Đánh giá sản lượng công nghiệp thực tế

**Dữ liệu từ cá nhân:**
- **Phân tích sentiment từ Twitter/Reddit**: Dự đoán biến động giá cổ phiếu dựa trên tâm lý nhà đầu tư
- **Google Trends**: Phân tích xu hướng tìm kiếm để dự đoán nhu cầu sản phẩm và doanh thu
- **Dữ liệu thẻ tín dụng**: Theo dõi chi tiêu tiêu dùng để dự báo doanh thu công ty bán lẻ

**Giá trị kinh tế độc đáo:**
*"Dữ liệu thay thế mang lại cơ hội làm việc với các tập dữ liệu thực sự độc đáo và khó xử lý. Hãy nhớ rằng, dữ liệu khó lưu trữ, thao tác và vận hành luôn là dữ liệu hứa hẹn nhất. Bạn sẽ nhận ra rằng một tập dữ liệu có thể hữu ích nếu nó làm phiền đội ngũ cơ sở hạ tầng dữ liệu của bạn."*

#### Nguyên tắc thành công với Alternative Data

Một nguyên tắc quan trọng: *"Có thể các đối thủ cạnh tranh của bạn đã không thử sử dụng dữ liệu này vì lý do hậu cần, đã từ bỏ giữa chừng, hoặc đã xử lý nó không chính xác."*

**Dấu hiệu nhận biết dữ liệu có giá trị:**
- Dữ liệu làm "phiền" đội ngũ cơ sở hạ tầng dữ liệu
- Khó lưu trữ, thao tác và vận hành
- Đòi hỏi kỹ năng xử lý chuyên môn cao
- Có rào cản gia nhập về mặt kỹ thuật và tài chính

#### Đánh giá tổng quan

Dữ liệu thay thế mang trong mình tiềm năng tạo ra alpha cao nhờ tính độc đáo và ít bị khai thác. Chúng cung cấp những góc nhìn hoàn toàn mới về thị trường mà các nguồn dữ liệu truyền thống không thể có được. Tuy nhiên, con dao hai lưỡi này cũng đi kèm với những thách thức đáng kể.

Chất lượng dữ liệu thường không ổn định và khó xác minh, đòi hỏi quá trình kiểm tra kỹ lưỡng. Chi phí có thể rất cao, đặc biệt với các nguồn dữ liệu độc quyền. Hơn nữa, việc xử lý và phân tích đòi hỏi kỹ năng chuyên môn cao và tư duy sáng tạo. Khi được sử dụng hiệu quả, dữ liệu thay thế có thể tạo ra các factor đầu tư mới và cải thiện đáng kể khả năng dự báo xu hướng thị trường.

**Ưu điểm chính:**
- Thông tin chính (primary information) chưa được xử lý
- Cung cấp tín hiệu sớm hàng tháng trước dữ liệu chính thức
- Tạo lợi thế cạnh tranh bền vững do rào cản gia nhập cao
- Cơ hội làm việc với tập dữ liệu độc đáo

**Thách thức cần lưu ý:**
- Chi phí thu thập và xử lý rất cao
- Vấn đề pháp lý và đạo đức phức tạp
- Khó lưu trữ, thao tác và vận hành
- Đòi hỏi chuyên môn kỹ thuật cao

**Ứng dụng thực tế:** Dự báo sớm, phân tích sentiment thời gian thực, theo dõi hoạt động kinh tế thực, alpha generation

## 3. So sánh và lựa chọn loại dữ liệu

### Bảng so sánh tổng quan

| Tiêu chí | Fundamental | Market | Analytics | Alternative |
|----------|-------------|---------|-----------|-------------|
| **Độ phức tạp xử lý** | Thấp | Trung bình-Cao | Thấp-Trung bình | Rất cao |
| **Chi phí** | Thấp | Trung bình | Cao | Rất cao |
| **Tần suất cập nhật** | Thấp (Quý) | Rất cao (Real-time) | Trung bình | Cao |
| **Độ độc đáo** | Thấp | Trung bình | Thấp | Rất cao |
| **Rào cản gia nhập** | Thấp | Trung bình-Cao | Thấp | Rất cao |
| **Tiềm năng alpha** | Thấp | Trung bình-Cao | Trung bình | Rất cao |

### Chiến lược kết hợp

Cách tiếp cận tối ưu là:

1. **Bắt đầu với dữ liệu thay thế** để tìm tín hiệu độc đáo
2. **Bổ sung dữ liệu thị trường** để hiểu microstructure và timing
3. **Sử dụng dữ liệu phân tích** để xác nhận và làm mịn tín hiệu
4. **Kết hợp dữ liệu cơ bản** để hiểu bối cảnh kinh tế vĩ mô

## 4. Những sai lầm phổ biến cần tránh

### 4.1 Sai lầm về thời gian (Temporal Misalignment)
- Sử dụng dữ liệu cơ bản với timestamp không chính xác
- Không tính đến độ trễ thời gian phát hành (publication lag)
- Sử dụng giá trị được điều chỉnh lại (reinstated values) với thời gian gốc

### 4.2 Sai lầm về chất lượng dữ liệu
- Bỏ qua vấn đề backfilling
- Không kiểm tra tính nhất quán của dữ liệu
- Không xử lý các giá trị bất thường (outliers) và sự kiện doanh nghiệp (corporate actions)

### 4.3 Sai lầm về chiến lược
- Chỉ dựa vào một loại dữ liệu
- Không tính đến chi phí thu thập và xử lý
- Bỏ qua vấn đề pháp lý và đạo đức

## 5. Kết luận

Việc hiểu rõ các loại dữ liệu tài chính là nền tảng không thể thiếu trong hành trình xây dựng các mô hình định lượng hiệu quả. Mỗi loại dữ liệu đều có vai trò và giá trị riêng trong bức tranh tổng thể.

Dữ liệu cơ bản mang lại sự ổn định và dễ tiếp cận, nhưng cơ hội alpha có thể đã được khai thác. Dữ liệu thị trường cung cấp thông tin phong phú và tiềm năng lớn, song đòi hỏi kỹ năng xử lý chuyên sâu. Dữ liệu phân tích tiết kiệm thời gian nhưng có thể thiếu tính độc đáo cần thiết để tạo ra lợi thế cạnh tranh. Cuối cùng, dữ liệu thay thế mở ra những cơ hội mới đầy hứa hẹn, nhưng cũng đi kèm với rủi ro và chi phí đáng kể.

**Vai trò của từng loại dữ liệu:**
- **Dữ liệu cơ bản**: Nền tảng cho phân tích dài hạn và hiểu bối cảnh kinh tế vĩ mô
- **Dữ liệu thị trường**: Thiết yếu cho giao dịch tần số cao và phân tích microstructure thị trường
- **Dữ liệu phân tích**: Hữu ích cho việc xác nhận tín hiệu và phân tích tâm lý thị trường
- **Dữ liệu thay thế**: Chìa khóa để tạo ra lợi thế cạnh tranh và phát hiện tín hiệu sớm

Thành công trong học máy tài chính hiện đại không chỉ đến từ việc chọn đúng thuật toán, mà quan trọng hơn là khả năng hiểu sâu và khai thác thông minh các nguồn dữ liệu phù hợp. Điều quan trọng là phải nhớ lời cảnh báo của Marcos López de Prado: chất lượng của mô hình phụ thuộc hoàn toàn vào chất lượng của dữ liệu đầu vào. 

Dữ liệu khó xử lý thường là dữ liệu có giá trị nhất - và đó chính là nơi cơ hội thực sự nằm. Hành trình đó bắt đầu từ việc hiểu sâu sắc bản chất, ưu nhược điểm của từng loại dữ liệu - chính là nền tảng để xây dựng những chiến lược đầu tư bền vững và hiệu quả trong thời đại số.
