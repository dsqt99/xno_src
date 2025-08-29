# Chương 2: Cấu trúc Dữ liệu Tài chính
## Cách xử lý và cấu trúc dữ liệu chuỗi thời gian tài chính để phù hợp với các thuật toán Machine Learning

### 2.1 Động lực (Motivation)

Trong chương này, chúng ta sẽ học cách làm việc với dữ liệu tài chính không có cấu trúc và từ đó tạo ra một tập dữ liệu có cấu trúc phù hợp với các thuật toán Machine Learning (ML). Nói chung, bạn không nên sử dụng tập dữ liệu đã được xử lý bởi người khác, vì kết quả có thể là bạn sẽ khám phá ra những gì mà người khác đã biết.

### 2.2 Các loại dữ liệu tài chính thiết yếu

Dữ liệu tài chính có nhiều hình thức và dạng khác nhau. Bảng dưới đây cho thấy bốn loại dữ liệu tài chính thiết yếu, được sắp xếp từ trái sang phải theo thứ tự tăng dần về độ đa dạng:

| Dữ liệu Cơ bản | Dữ liệu Thị trường | Phân tích | Dữ liệu Thay thế |
|---|---|---|---|
| • Tài sản<br>• Nợ phải trả<br>• Doanh thu<br>• Chi phí/Thu nhập<br>• Biến vĩ mô | • Giá/Lợi suất/Biến động ngầm<br>• Khối lượng<br>• Cổ tức/Phiếu lãi<br>• Lãi suất mở<br>• Báo giá/Hủy bỏ<br>• Bên tấn công | • Khuyến nghị của nhà phân tích<br>• Xếp hạng tín dụng<br>• Kỳ vọng thu nhập<br>• Tình cảm tin tức | • Hình ảnh vệ tinh/CCTV<br>• Tìm kiếm Google<br>• Twitter/Chat<br>• Metadata |

#### 2.2.1 Dữ liệu Cơ bản (Fundamental Data)

Dữ liệu cơ bản bao gồm thông tin có thể tìm thấy trong các hồ sơ quy định và phân tích kinh doanh. Chủ yếu là dữ liệu kế toán, được báo cáo hàng quý. Một khía cạnh đặc biệt của dữ liệu này là nó được báo cáo với độ trễ.

**Đặc điểm quan trọng:**
- Dữ liệu được báo cáo với độ trễ (thường 1.5 tháng)
- Thường bị "backfill" (điền ngược) hoặc "reinstated" (khôi phục)
- Có tính quy chuẩn cao và tần suất thấp
- Dễ tiếp cận nên ít có giá trị khai thác

#### 2.2.2 Dữ liệu Thị trường (Market Data)

Dữ liệu thị trường bao gồm tất cả hoạt động giao dịch diễn ra trong sàn giao dịch (như CME) hoặc nơi giao dịch (như MarketAxess). Lý tưởng nhất là nhà cung cấp dữ liệu đã cung cấp cho bạn nguồn cấp dữ liệu thô, với tất cả các loại thông tin không có cấu trúc.

**Ưu điểm:**
- Không đơn giản để xử lý (khác với dữ liệu cơ bản)
- Rất phong phú (hơn 10 TB được tạo ra hàng ngày)
- Tạo ra tập dữ liệu thú vị hơn cho nghiên cứu chiến lược

#### 2.2.3 Phân tích (Analytics)

Bạn có thể nghĩ về phân tích như dữ liệu phái sinh, dựa trên nguồn gốc, có thể là cơ bản, thị trường, thay thế, hoặc thậm chí là tập hợp của các phân tích khác.

**Ưu điểm và nhược điểm:**
- Ưu điểm: Tín hiệu đã được trích xuất từ nguồn thô
- Nhược điểm: Có thể tốn kém, phương pháp có thể thiên lệch hoặc mờ ám, không phải người tiêu dùng duy nhất

#### 2.2.4 Dữ liệu Thay thế (Alternative Data)

Dữ liệu thay thế được phân biệt thành ba loại:
- Được tạo ra bởi cá nhân (mạng xã hội, tin tức, tìm kiếm web)
- Quy trình kinh doanh (giao dịch, dữ liệu doanh nghiệp, cơ quan chính phủ)
- Cảm biến (vệ tinh, định vị địa lý, thời tiết, CCTV)

**Đặc điểm:**
- Thông tin chính, chưa được xử lý
- Khó lưu trữ, thao tác và vận hành
- Cung cấp cơ hội làm việc với tập dữ liệu độc đáo

### 2.3 Bars (Thanh)

Để áp dụng các thuật toán ML trên dữ liệu không có cấu trúc, chúng ta cần phân tích cú pháp, trích xuất thông tin có giá trị và lưu trữ những trích xuất đó ở định dạng quy chuẩn. Hầu hết các thuật toán ML giả định biểu diễn bảng của dữ liệu đã trích xuất.

Các nhà thực hành tài chính thường gọi các hàng của những bảng đó là "bars". Chúng ta có thể phân biệt giữa hai loại phương pháp bar:
1. **Phương pháp bar tiêu chuẩn** - phổ biến trong tài liệu
2. **Phương pháp nâng cao, dựa trên thông tin** - được các nhà thực hành tinh vi sử dụng

#### 2.3.1 Bars Tiêu chuẩn

##### 2.3.1.1 Time Bars (Thanh Thời gian)

Time bars được tạo bằng cách lấy mẫu thông tin theo khoảng thời gian cố định, ví dụ: mỗi phút một lần.

**Thông tin thu thập bao gồm:**
- Timestamp (Dấu thời gian)
- Volume-weighted average price (VWAP - Giá trung bình gia quyền theo khối lượng)
- Open price (Giá mở)
- Close price (Giá đóng)
- High price (Giá cao nhất)
- Low price (Giá thấp nhất)
- Volume traded (Khối lượng giao dịch)

**Tại sao nên tránh Time Bars:**
1. Thị trường không xử lý thông tin theo khoảng thời gian cố định
2. Giờ sau khi mở cửa hoạt động nhiều hơn giờ trưa (hoặc giờ nửa đêm)
3. Dẫn đến lấy mẫu quá mức trong thời gian hoạt động cao và lấy mẫu dưới mức trong thời gian hoạt động thấp

##### 2.3.1.2 Tick Bars (Thanh Tick)

Ý tưởng đằng sau tick bars rất đơn giản: Các biến mẫu sẽ được trích xuất mỗi khi một số lượng giao dịch được xác định trước diễn ra, ví dụ: 1.000 tick.

**Ưu điểm:**
- Đồng bộ hóa việc lấy mẫu với proxy của sự xuất hiện thông tin
- Mandelbrot và Taylor (1967) nhận ra rằng lấy mẫu như một hàm của số lượng giao dịch thể hiện các tính chất thống kê mong muốn
- Cho phép đạt được lợi nhuận gần với IID Normal

##### 2.3.1.3 Volume Bars (Thanh Khối lượng)

Volume bars được hình thành mỗi khi một lượng đơn vị tài sản được xác định trước đã được trao đổi.

**Công thức:**
```
V̄ = (1/T) ∑(t=1 to T) Vt
```
Trong đó:
- V̄ là khối lượng trung bình
- T là số lượng bars
- Vt là khối lượng tại thời điểm t

##### 2.3.1.4 Dollar Bars (Thanh Đô la)

Dollar bars được hình thành mỗi khi một giá trị thị trường được xác định trước đã được trao đổi.

**Lý do ưu tiên Dollar Bars:**
1. Số lượng cổ phiếu được giao dịch là một hàm của giá trị thực tế được trao đổi
2. Số lượng cổ phiếu lưu hành thường thay đổi nhiều lần trong suốt vòng đời của chứng khoán
3. Cung cấp tần suất ổn định hơn so với time, tick, hoặc volume bars

**Công thức:**
```
Dollar Volume = Price × Volume
D̄ = (1/T) ∑(t=1 to T) (Pt × Vt)
```

#### 2.3.2 Information-Driven Bars (Thanh dựa trên Thông tin)

Mục đích của information-driven bars là lấy mẫu thường xuyên hơn khi thông tin mới đến thị trường.

##### 2.3.2.1 Tick Imbalance Bars (Thanh Mất cân bằng Tick)

Xem xét một chuỗi tick {(pt, vt)}t=1,...,T, trong đó pt là giá liên quan đến tick t và vt là khối lượng liên quan đến tick t.

**Tick Rule:**
```
bt = {
  bt-1  nếu Δpt = 0
  Δpt/|Δpt|  nếu Δpt ≠ 0
}
```

**Tick Imbalance:**
```
θt = ∑(i=1 to t) bi
```

##### 2.3.2.2 Volume/Dollar Imbalance Bars

Tương tự như tick imbalance bars nhưng sử dụng khối lượng hoặc giá trị đô la thay vì số lượng tick.

### 2.4 Xử lý Chuỗi Đa sản phẩm

#### 2.4.1 ETF Trick

Một cách để tránh các vấn đề này là tạo ra một chuỗi thời gian phản ánh giá trị của $1 được đầu tư vào một spread.

**Công thức:**
```
Kt = K0 × ∏(i=1 to t) (1 + ri)
```
Trong đó:
- Kt là giá trị đầu tư $1 tại thời điểm t
- ri là tỷ suất sinh lời tại thời điểm i

#### 2.4.2 PCA Weights

Sử dụng Principal Component Analysis để xác định trọng số cho các sản phẩm khác nhau trong danh mục.

#### 2.4.3 Single Future Roll

Xử lý việc chuyển đổi hợp đồng tương lai để duy trì tính liên tục của chuỗi dữ liệu.

### 2.5 Lấy mẫu Đặc trưng

#### 2.5.1 Lấy mẫu để Giảm thiểu

Một lý do để lấy mẫu đặc trưng từ tập dữ liệu có cấu trúc là để giảm lượng dữ liệu được sử dụng để fit thuật toán ML.

**Phương pháp:**
- Sequential sampling với bước cố định (linspace sampling)
- Random sampling

#### 2.5.2 Event-Based Sampling

Lấy mẫu dựa trên sự kiện, chỉ lấy mẫu khi có sự kiện quan trọng xảy ra.

**CUSUM Filter:**
```
St = max(0, St-1 + yt - h)
```
Trong đó:
- St là thống kê CUSUM
- yt là quan sát tại thời điểm t
- h là ngưỡng

### Code Implementation Examples

#### Snippet 2.1: Tick Rule
```python
def getTicks(gRaw, lags=1):
    """
    Áp dụng tick rule để xác định hướng giao dịch
    """
    dfTicks = gRaw.copy(deep=True)
    dfTicks['dPx'] = dfTicks.groupby(level=0)['Price'].diff(lags)
    dfTicks['Tick'] = dfTicks['dPx'].apply(lambda x: 1 if x > 0 else (-1 if x < 0 else np.nan))
    dfTicks['Tick'] = dfTicks.groupby(level=0)['Tick'].fillna(method='ffill')
    return dfTicks
```

#### Snippet 2.2: Dollar Bars
```python
def getDollarBars(df, dPx):
    """
    Tạo dollar bars từ dữ liệu tick
    """
    df['cum_dollar_value'] = (df['Price'] * df['Volume']).cumsum()
    df['bar'] = df['cum_dollar_value'] // dPx
    
    bars = df.groupby('bar').agg({
        'Price': ['first', 'max', 'min', 'last'],
        'Volume': 'sum',
        'cum_dollar_value': 'last'
    })
    
    bars.columns = ['Open', 'High', 'Low', 'Close', 'Volume', 'Dollar_Value']
    return bars
```

#### Snippet 2.3: CUSUM Filter
```python
def cusum_filter(gRaw, h):
    """
    Áp dụng CUSUM filter để lấy mẫu dựa trên sự kiện
    """
    tEvents, sPos, sNeg = [], 0, 0
    diff = gRaw.diff()
    
    for i in diff.index[1:]:
        sPos, sNeg = max(0, sPos + diff.loc[i]), min(0, sNeg + diff.loc[i])
        if sNeg < -h:
            sNeg = 0
            tEvents.append(i)
        elif sPos > h:
            sPos = 0
            tEvents.append(i)
    
    return pd.DatetimeIndex(tEvents)
```

### Kết luận

Việc cấu trúc dữ liệu tài chính đúng cách là bước quan trọng đầu tiên trong việc áp dụng Machine Learning vào tài chính. Các phương pháp bars khác nhau có ưu nhược điểm riêng:

- **Time bars**: Dễ hiểu nhưng không phù hợp với bản chất của thị trường
- **Tick bars**: Tốt hơn time bars, đồng bộ với hoạt động giao dịch
- **Volume bars**: Tính đến khối lượng giao dịch
- **Dollar bars**: Thường được ưa thích nhất, tính đến giá trị thực tế
- **Information-driven bars**: Phức tạp nhưng hiệu quả nhất, lấy mẫu khi có thông tin mới

Việc lựa chọn phương pháp phù hợp phụ thuộc vào mục tiêu cụ thể và đặc điểm của dữ liệu. Quan trọng nhất là hiểu rõ bản chất của dữ liệu tài chính và cách thức hoạt động của thị trường để có thể xử lý dữ liệu một cách hiệu quả cho các thuật toán Machine Learning.