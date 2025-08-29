# Chương 3: Gán nhãn (Labeling) - Phương pháp Bộ ba rào cản (Triple-Barrier Method)

## 1. Giới thiệu và Động lực

Trong lĩnh vực Machine Learning ứng dụng vào tài chính, việc gán nhãn cho dữ liệu là một bước quan trọng quyết định chất lượng của mô hình. Trong Chương 2, chúng ta đã học cách tạo ra ma trận đặc trưng X từ dữ liệu tài chính phi cấu trúc. Trong khi các thuật toán học không giám sát có thể học các mẫu từ ma trận X, các thuật toán học có giám sát yêu cầu mỗi hàng trong X phải được liên kết với một mảng nhãn hoặc giá trị y.

Việc gán nhãn trong tài chính không đơn giản như trong các lĩnh vực khác. Chúng ta cần phải xem xét đến tính chất đặc biệt của thị trường tài chính như volatility thay đổi theo thời gian, tính phụ thuộc vào đường đi của giá cả, và các giới hạn thực tế trong giao dịch.

## 2. Phương pháp Horizon Thời gian Cố định - Những hạn chế

Hầu hết các nghiên cứu Machine Learning trong tài chính sử dụng phương pháp horizon thời gian cố định để gán nhãn. Phương pháp này hoạt động như sau:

Giả sử có ma trận đặc trưng X với I hàng {Xi}i=1,...,I, được rút ra từ các thanh giá có chỉ số t = 1,...,T. Một quan sát Xi được gán nhãn yi ∈ {-1, 0, 1} theo công thức:

```
yi = {
  -1 nếu rti,0,ti,0+h < -τ
   0 nếu |rti,0,ti,0+h| ≤ τ  
   1 nếu rti,0,ti,0+h > τ
}
```

Trong đó:
- τ là ngưỡng được định trước
- ti,0 là chỉ số của thanh giá ngay sau khi Xi xảy ra
- ti,0 + h là chỉ số của thanh giá thứ h sau ti,0
- rti,0,ti,0+h là lợi nhuận giá trong khoảng thời gian h

### Những vấn đề của phương pháp này:

1. **Sử dụng time bars**: Time bars không có tính chất thống kê tốt như đã thảo luận trong Chương 2.

2. **Ngưỡng cố định**: Cùng một ngưỡng τ được áp dụng bất kể volatility quan sát được. Điều này dẫn đến:
   - Trong thời gian volatility thấp (như phiên đêm): ngưỡng quá cao so với biến động thực tế
   - Trong thời gian volatility cao (như lúc mở cửa): ngưỡng có thể quá thấp
   - Kết quả là đa số nhãn sẽ là 0, ngay cả khi lợi nhuận có thể dự đoán được

3. **Bỏ qua đường đi giá**: Phương pháp này không tính đến đường đi mà giá đi qua, trong khi thực tế mọi chiến lược đầu tư đều có giới hạn cắt lỗ.

## 3. Tính toán Ngưỡng Động

Trước khi giới thiệu Triple-Barrier Method, chúng ta cần hiểu cách tính toán ngưỡng động dựa trên volatility. Thay vì sử dụng ngưỡng cố định, chúng ta nên đặt giới hạn chốt lời và cắt lỗ như một hàm của rủi ro liên quan đến giao dịch.

### Code tính toán volatility hàng ngày:

```python
def getDailyVol(close, span0=100):
    """Tính toán volatility hàng ngày tại các điểm ước lượng trong ngày"""
    # Tìm giá đóng cửa của ngày trước
    df0 = close.index.searchsorted(close.index - pd.Timedelta(days=1))
    df0 = df0[df0 > 0]
    df0 = pd.Series(close.index[df0-1], 
                   index=close.index[close.shape[0]-df0.shape[0]:])
    
    # Tính lợi nhuận hàng ngày
    df0 = close.loc[df0.index]/close.loc[df0.values].values - 1
    
    # Tính độ lệch chuẩn có trọng số theo hàm mũ
    df0 = df0.ewm(span=span0).std()
    return df0
```

## 4. Phương pháp Bộ ba rào cản (Triple-Barrier Method)

### 4.1 Khái niệm cơ bản

Triple-Barrier Method là một phương pháp gán nhãn tiên tiến hơn, phù hợp với thực tế giao dịch. Phương pháp này gán nhãn cho một quan sát dựa trên rào cản đầu tiên được chạm tới trong ba rào cản:

1. **Rào cản trên (Upper Barrier)**: Giới hạn chốt lời
2. **Rào cản dưới (Lower Barrier)**: Giới hạn cắt lỗ  
3. **Rào cản dọc (Vertical Barrier)**: Giới hạn thời gian nắm giữ

### 4.2 Cách thức hoạt động

- Nếu rào cản trên được chạm đầu tiên → nhãn = 1 (chốt lời)
- Nếu rào cản dưới được chạm đầu tiên → nhãn = -1 (cắt lỗ)
- Nếu rào cản dọc được chạm đầu tiên → nhãn = dấu của lợi nhuận hoặc 0

### 4.3 Tính chất quan trọng

Phương pháp này có tính **phụ thuộc vào đường đi** (path-dependent). Để gán nhãn cho một quan sát, chúng ta phải xem xét toàn bộ đường đi giá trong khoảng [ti,0, ti,0 + h], trong đó h định nghĩa rào cản dọc.

### 4.4 Các cấu hình rào cản

Có thể biểu diễn cấu hình rào cản bằng bộ ba [pt, sl, t1], trong đó:
- pt = 1: rào cản chốt lời hoạt động, pt = 0: không hoạt động
- sl = 1: rào cản cắt lỗ hoạt động, sl = 0: không hoạt động  
- t1 = 1: rào cản thời gian hoạt động, t1 = 0: không hoạt động

#### Các cấu hình hữu ích:

1. **[1,1,1]**: Cấu hình tiêu chuẩn với cả ba rào cản
2. **[0,1,1]**: Chỉ có cắt lỗ và giới hạn thời gian
3. **[1,1,0]**: Chỉ có chốt lời và cắt lỗ, không giới hạn thời gian

#### Các cấu hình ít thực tế:

4. **[0,0,1]**: Tương đương phương pháp horizon cố định
5. **[1,0,1]**: Chỉ chốt lời và giới hạn thời gian
6. **[1,0,0]**: Chỉ chốt lời, có thể bị kẹt trong vị thế lỗ

#### Các cấu hình không hợp lý:

7. **[0,1,0]**: Chỉ có cắt lỗ, không có mục tiêu
8. **[0,0,0]**: Không có rào cản nào

## 5. Triển khai Code

### 5.1 Hàm áp dụng rào cản

```python
def applyPtSlOnT1(close, events, ptSl, molecule):
    """
    Áp dụng cắt lỗ/chốt lời nếu xảy ra trước t1 (kết thúc sự kiện)
    
    Parameters:
    - close: Series giá đóng cửa
    - events: DataFrame chứa thông tin sự kiện
    - ptSl: List [profit_taking_factor, stop_loss_factor]
    - molecule: List chỉ số sự kiện được xử lý
    """
    events_ = events.loc[molecule]
    out = events_[['t1']].copy(deep=True)
    
    # Thiết lập rào cản chốt lời
    if ptSl[0] > 0:
        pt = ptSl[0] * events_['trgt']
    else:
        pt = pd.Series(index=events.index)  # NaNs
    
    # Thiết lập rào cản cắt lỗ
    if ptSl[1] > 0:
        sl = -ptSl[1] * events_['trgt']
    else:
        sl = pd.Series(index=events.index)  # NaNs
    
    # Tìm thời điểm chạm rào cản đầu tiên
    for loc, t1 in events_['t1'].fillna(close.index[-1]).iteritems():
        df0 = close[loc:t1]  # Đường đi giá
        df0 = (df0/close[loc] - 1) * events_.at[loc, 'side']  # Lợi nhuận đường đi
        
        # Tìm thời điểm cắt lỗ sớm nhất
        out.loc[loc, 'sl'] = df0[df0 < sl[loc]].index.min()
        # Tìm thời điểm chốt lời sớm nhất
        out.loc[loc, 'pt'] = df0[df0 > pt[loc]].index.min()
    
    return out
```

### 5.2 Hàm tạo sự kiện

```python
def getEvents(close, tEvents, ptSl, trgt, minRet, numThreads, t1=False):
    """
    Tìm thời điểm chạm rào cản đầu tiên
    
    Parameters:
    - close: Series giá đóng cửa
    - tEvents: Index thời gian của các sự kiện
    - ptSl: Hệ số rào cản [profit_taking, stop_loss]
    - trgt: Series mục tiêu (volatility)
    - minRet: Lợi nhuận tối thiểu yêu cầu
    - numThreads: Số luồng xử lý song song
    - t1: Series thời gian rào cản dọc
    """
    # 1) Lấy mục tiêu
    trgt = trgt.loc[tEvents]
    trgt = trgt[trgt > minRet]  # Lọc theo lợi nhuận tối thiểu
    
    # 2) Thiết lập t1 (thời gian nắm giữ tối đa)
    if t1 is False:
        t1 = pd.Series(pd.NaT, index=tEvents)
    
    # 3) Tạo đối tượng sự kiện
    side_ = pd.Series(1., index=trgt.index)
    events = pd.concat({'t1': t1, 'trgt': trgt, 'side': side_}, 
                      axis=1).dropna(subset=['trgt'])
    
    # 4) Áp dụng rào cản song song
    df0 = mpPandasObj(func=applyPtSlOnT1, pdObj=('molecule', events.index),
                     numThreads=numThreads, close=close, events=events, 
                     ptSl=[ptSl, ptSl])
    
    # 5) Tìm thời điểm chạm rào cản đầu tiên
    events['t1'] = df0.dropna(how='all').min(axis=1)
    events = events.drop('side', axis=1)
    
    return events
```

### 5.3 Hàm gán nhãn

```python
def getBins(events, close):
    """
    Tính toán kết quả của sự kiện (bao gồm thông tin về phía, nếu có)
    
    Parameters:
    - events: DataFrame sự kiện
    - close: Series giá đóng cửa
    """
    # 1) Căn chỉnh giá với sự kiện
    events_ = events.dropna(subset=['t1'])
    px = events_.index.union(events_['t1'].values).drop_duplicates()
    px = close.reindex(px, method='bfill')
    
    # 2) Tạo đối tượng kết quả
    out = pd.DataFrame(index=events_.index)
    out['ret'] = px.loc[events_['t1'].values].values / px.loc[events_.index] - 1
    
    # 3) Gán nhãn dựa trên dấu của lợi nhuận
    out['bin'] = np.sign(out['ret'])
    
    return out
```

## 6. Ưu điểm của Triple-Barrier Method

### 6.1 Phù hợp với thực tế giao dịch
- Tính đến giới hạn cắt lỗ và chốt lời
- Xem xét đường đi giá, không chỉ điểm cuối
- Linh hoạt trong việc thiết lập các rào cản

### 6.2 Thích ứng với volatility
- Sử dụng ngưỡng động dựa trên volatility ước lượng
- Tránh được vấn đề ngưỡng cố định

### 6.3 Tính mô-đun cao
- Có thể bật/tắt từng rào cản theo nhu cầu
- Dễ dàng tùy chỉnh cho các chiến lược khác nhau

## 7. Meta-Labeling

Triple-Barrier Method còn hỗ trợ meta-labeling - một kỹ thuật quan trọng trong thực tế:

### 7.1 Khái niệm
Meta-labeling được sử dụng khi chúng ta đã có mô hình chính để xác định phía giao dịch (mua/bán), và cần mô hình phụ để học kích thước giao dịch (bao gồm khả năng không giao dịch).

### 7.2 Triển khai
Trong meta-labeling, nhãn có giá trị {0, 1} thay vì {-1, 0, 1}:
- 1: Thực hiện giao dịch
- 0: Không giao dịch

## 8. Kết luận

Triple-Barrier Method là một bước tiến quan trọng trong việc gán nhãn dữ liệu tài chính. Phương pháp này:

1. **Khắc phục những hạn chế** của phương pháp horizon cố định
2. **Phản ánh thực tế giao dịch** với các giới hạn rủi ro
3. **Linh hoạt và có thể tùy chỉnh** cho nhiều chiến lược khác nhau
4. **Hỗ trợ meta-labeling** cho các ứng dụng thực tế

Việc áp dụng Triple-Barrier Method sẽ giúp tạo ra các mô hình Machine Learning chính xác và thực tế hơn trong lĩnh vực tài chính định lượng.

---

*Tài liệu tham khảo: Marcos López de Prado - Advances in Financial Machine Learning (2018), Chapter 3: Labeling*