# Chương 6: Backtest - Đánh Giá Hiệu Quả Chiến Lược Giao Dịch

## Mở đầu: Câu chuyện của một nhà đầu tư thông minh

Hãy tưởng tượng bạn vừa nghĩ ra một chiến lược giao dịch "hoàn hảo": mua cổ phiếu khi RSI dưới 30 và bán khi RSI trên 70. Bạn hào hứng áp dụng ngay với 100 triệu đồng tiết kiệm. Nhưng sau 3 tháng, tài khoản chỉ còn 70 triệu. Điều gì đã xảy ra?

Câu trả lời nằm ở việc bạn đã bỏ qua một bước quan trọng nhất trong quá trình phát triển chiến lược: **Backtest**. Đây chính là "cỗ máy thời gian" giúp bạn kiểm tra chiến lược trên dữ liệu quá khứ trước khi mạo hiểm với tiền thật.

## 1. Backtest là gì và tại sao nó lại quan trọng?

### Định nghĩa Backtest

Backtest (kiểm tra ngược) là quá trình mô phỏng việc thực hiện một chiến lược giao dịch trên dữ liệu lịch sử để đánh giá hiệu quả của nó. Theo Igor Tulchinsky trong "Finding Alphas", backtest là công cụ thiết yếu để "đo lường sức mạnh và tính ổn định của tín hiệu, cho biết liệu chiến lược có hoạt động hay không - liệu tín hiệu có mạnh mẽ hay yếu, có khả năng là tín hiệu thật hay chỉ là nhiễu".

Đơn giản hơn, backtest giống như việc bạn "du hành ngược thời gian" để xem chiến lược của mình sẽ hoạt động như thế nào trong quá khứ. Nếu nó không hiệu quả trong quá khứ, khả năng cao nó cũng sẽ không hiệu quả trong tương lai.

### Tại sao Backtest quan trọng?

Backtest mang lại giá trị to lớn cho nhà đầu tư thông qua việc tiết kiệm chi phí và rủi ro. Thay vì mạo hiểm với tiền thật, bạn có thể "thất bại" trên giấy. Một nghiên cứu của WorldQuant cho thấy họ đã tạo ra hơn 20 triệu alpha (tín hiệu giao dịch), nhưng chỉ một phần nhỏ được đưa vào giao dịch thực tế sau khi vượt qua các bài kiểm tra backtest nghiêm ngặt.

Hơn nữa, backtest giúp xác định tính khả thi của chiến lược bằng cách trả lời những câu hỏi quan trọng như chiến lược có thực sự tạo ra lợi nhuận hay không, mức độ rủi ro ra sao, và liệu có phù hợp với khẩu vị rủi ro của bạn. Quá trình này cũng cho phép tối ưu hóa tham số thông qua việc thử nghiệm các cấu hình khác nhau, chẳng hạn như thay đổi ngưỡng RSI từ 30-70 sang 20-80 để tìm ra thiết lập tối ưu.

Cuối cùng, backtest xây dựng niềm tin cho nhà đầu tư. Khi bạn thấy chiến lược hoạt động tốt trong 5-10 năm dữ liệu lịch sử, bạn sẽ tự tin hơn khi áp dụng nó trong thực tế.

### Ví dụ thực tế từ thị trường Việt Nam

Hãy xem xét chiến lược đơn giản: "Mua VN-Index khi giảm 3 phiên liên tiếp, bán sau 5 phiên". Nếu backtest trên dữ liệu VN-Index từ 2010-2023, bạn sẽ thấy:
- Tổng số lần giao dịch: 156 lần
- Tỷ lệ thắng: 62%
- Lợi nhuận trung bình mỗi giao dịch: 1.2%
- Drawdown tối đa: 8.5%

Những con số này giúp bạn đưa ra quyết định có nên áp dụng chiến lược hay không.

## 2. Xây dựng khung Backtest đơn giản

### Các bước cơ bản của Backtest

Việc xây dựng một hệ thống backtest hiệu quả cần tuân theo quy trình có hệ thống. Dưới đây là khung backtest đơn giản mà bất kỳ ai cũng có thể áp dụng.

Bước đầu tiên là chuẩn bị dữ liệu, vì dữ liệu chính là nền tảng của mọi backtest. Bạn cần thu thập dữ liệu giá lịch sử (OHLCV) đầy đủ và chính xác, kèm theo dữ liệu cổ tức, chia tách cổ phiếu và thông tin về chi phí giao dịch. Ví dụ, để backtest chiến lược trên VN30, bạn cần dữ liệu giá của 30 cổ phiếu trong rổ VN30 từ ít nhất 3-5 năm trở lại.

Tiếp theo, bạn cần định nghĩa tín hiệu giao dịch một cách rõ ràng và có thể lập trình được. Các điều kiện phải được mô tả cụ thể, chẳng hạn như điều kiện mua khi RSI nhỏ hơn 30 và giá lớn hơn MA20, điều kiện bán khi RSI lớn hơn 70 hoặc khi stop-loss đạt 5%, cùng với quy mô vị thế là 2% tổng tài sản mỗi lệnh.

Bước thứ ba là mô phỏng giao dịch bằng cách duyệt qua từng ngày trong dữ liệu lịch sử. Quá trình này bao gồm việc kiểm tra điều kiện mua/bán, và nếu có tín hiệu mua thì tính toán quy mô vị thế, ghi nhận giao dịch mua và trừ chi phí giao dịch. Tương tự, khi có tín hiệu bán, hệ thống sẽ đóng vị thế, tính toán lãi/lỗ và ghi nhận giao dịch bán, sau đó cập nhật giá trị danh mục.

Cuối cùng, sau khi hoàn thành mô phỏng, bạn cần tính toán các chỉ số hiệu quả quan trọng như Sharpe Ratio, Maximum Drawdown và CAGR để đánh giá chất lượng chiến lược.

### Ví dụ thực hành: Backtest chiến lược Mean Reversion

Hãy cùng xây dựng backtest cho chiến lược "Mua khi giá cổ phiếu giảm quá 2 độ lệch chuẩn so với trung bình 20 ngày":

Để minh họa, chúng ta sẽ thiết lập backtest với vũ trụ gồm top 50 cổ phiếu có thanh khoản cao nhất trên HOSE trong giai đoạn 2018-2023, sử dụng vốn ban đầu 1 tỷ đồng và chi phí giao dịch 0.3% mỗi lệnh.

Tín hiệu giao dịch được định nghĩa như sau: mua khi (Giá hiện tại - MA20) / StdDev20 nhỏ hơn -2, bán khi (Giá hiện tại - MA20) / StdDev20 lớn hơn 0 hoặc sau 10 ngày, với quy mô tối đa 20 vị thế và mỗi vị thế chiếm 5% tổng tài sản.

Kết quả mô phỏng cho thấy tổng lợi nhuận đạt 45% trong 5 năm, tương đương CAGR 7.8%, Sharpe Ratio 1.2, Maximum Drawdown 12% và tỷ lệ thắng 58%.

Kết quả này cho thấy chiến lược có tiềm năng, nhưng cần phân tích sâu hơn về các rủi ro.

### Công cụ Backtest phổ biến

Có nhiều công cụ backtest phổ biến mà bạn có thể lựa chọn. Python với thư viện Backtrader hoặc Zipline mang lại ưu điểm miễn phí, linh hoạt và có cộng đồng lớn, tuy nhiên đòi hỏi kiến thức lập trình. TradingView nổi bật với giao diện thân thiện và dễ sử dụng nhưng có hạn chế về khả năng tùy chỉnh. MetaTrader 4/5 cung cấp môi trường chuyên nghiệp với nhiều tính năng nhưng chủ yếu phục vụ giao dịch Forex. Cuối cùng, Excel tuy đơn giản và quen thuộc với mọi người nhưng lại chậm khi xử lý dữ liệu lớn.

## 3. Các chỉ số đánh giá hiệu quả chiến lược

Việc có một chiến lược backtest cho kết quả tích cực chỉ là bước đầu. Điều quan trọng hơn là hiểu được "chất lượng" của những kết quả đó thông qua các chỉ số đánh giá chuyên nghiệp.

### Sharpe Ratio - Chỉ số vàng của nhà đầu tư

**Định nghĩa và ý nghĩa**
Sharpe Ratio, được phát triển bởi William Sharpe (người đoạt giải Nobel Kinh tế 1990), đo lường lợi nhuận vượt trội trên mỗi đơn vị rủi ro:

```
Sharpe Ratio = (Lợi nhuận trung bình - Lãi suất phi rủi ro) / Độ lệch chuẩn lợi nhuận
```

**Cách tính thực tế:**
Giả sử chiến lược của bạn có:
- Lợi nhuận trung bình hàng năm: 15%
- Lãi suất phi rủi ro (trái phiếu chính phủ): 5%
- Độ lệch chuẩn lợi nhuận hàng năm: 12%

Sharpe Ratio = (15% - 5%) / 12% = 0.83

Để đánh giá Sharpe Ratio, chúng ta có thể sử dụng các mức chuẩn sau: Sharpe lớn hơn 1.0 được coi là rất tốt, từ 0.5 đến 1.0 là tốt, từ 0 đến 0.5 là chấp nhận được, và nhỏ hơn 0 là kém.

Ví dụ so sánh trong giai đoạn 2018-2023 cho thấy VN-Index có Sharpe Ratio khoảng 0.3, chiến lược momentum đơn giản đạt khoảng 0.6, trong khi chiến lược đa yếu tố tối ưu có thể đạt tới 1.1.

### Maximum Drawdown - Đo lường nỗi đau

**Định nghĩa**
Maximum Drawdown (MDD) là mức sụt giảm lớn nhất từ đỉnh đến đáy trong suốt quá trình backtest. Đây là chỉ số đo lường "nỗi đau" mà nhà đầu tư phải chịu đựng.

**Cách tính:**
```
Drawdown tại thời điểm t = (Giá trị đỉnh - Giá trị hiện tại) / Giá trị đỉnh
Maximum Drawdown = MAX(tất cả Drawdown)
```

**Ví dụ thực tế:**
Giả sử danh mục của bạn có diễn biến:
- Tháng 1: 1.0 tỷ (đỉnh)
- Tháng 2: 0.95 tỷ (Drawdown = 5%)
- Tháng 3: 0.85 tỷ (Drawdown = 15%)
- Tháng 4: 0.90 tỷ (Drawdown = 10%)
- Tháng 5: 1.05 tỷ (đỉnh mới)

Maximum Drawdown = 15%

Về ngưỡng chấp nhận, Maximum Drawdown dưới 10% được coi là rất tốt, từ 10-20% là tốt, từ 20-30% là chấp nhận được, và trên 30% cần cân nhắc kỹ lưỡng.

**Tại sao MDD quan trọng?**
Một chiến lược có thể có Sharpe Ratio cao nhưng MDD cũng cao, điều này có nghĩa là bạn sẽ phải chịu đựng những giai đoạn thua lỗ kéo dài. Nhiều nhà đầu tư không thể tâm lý chịu được MDD quá 20% và thường bỏ cuộc ở đáy.

### CAGR - Tốc độ tăng trưởng thực tế

**Định nghĩa**
CAGR (Compound Annual Growth Rate) là tỷ lệ tăng trưởng kép hàng năm, cho biết tốc độ tăng trưởng trung bình của danh mục qua nhiều năm.

**Công thức:**
```
CAGR = (Giá trị cuối / Giá trị đầu)^(1/số năm) - 1
```

**Ví dụ:**
Danh mục tăng từ 1 tỷ lên 2 tỷ trong 5 năm:
CAGR = (2/1)^(1/5) - 1 = 14.87%

Khi so sánh với các kênh đầu tư khác, gửi tiết kiệm thường mang lại 4-6% mỗi năm, VN-Index trong giai đoạn 2010-2023 đạt khoảng 8% mỗi năm, các quỹ cân bằng dao động từ 8-12% mỗi năm, trong khi chiến lược định lượng tốt có thể đạt 15-25% mỗi năm.

### Các chỉ số bổ sung quan trọng

Win Rate (Tỷ lệ thắng) được tính bằng số giao dịch có lãi chia cho tổng số giao dịch. Cần lưu ý rằng Win Rate cao không đồng nghĩa với chiến lược tốt, vì một chiến lược có thể có Win Rate 40% nhưng vẫn sinh lời nếu lợi nhuận trung bình của giao dịch thắng lớn hơn nhiều so với thua lỗ.

Profit Factor được tính bằng tổng lợi nhuận từ giao dịch thắng chia cho tổng thua lỗ từ giao dịch thua. Profit Factor lớn hơn 1.5 được coi là tốt.

Calmar Ratio là tỷ số giữa CAGR và Maximum Drawdown, giúp cân bằng giữa lợi nhuận và rủi ro. Calmar Ratio lớn hơn 1.0 được coi là tốt.

Sortino Ratio tương tự như Sharpe Ratio nhưng chỉ tính độ lệch chuẩn của lợi nhuận âm, do đó phản ánh rủi ro downside chính xác hơn.

### Bảng tổng hợp đánh giá chiến lược

| Chỉ số | Rất tốt | Tốt | Chấp nhận | Kém |
|--------|---------|-----|-----------|-----|
| Sharpe Ratio | >1.5 | 1.0-1.5 | 0.5-1.0 | <0.5 |
| CAGR | >20% | 15-20% | 10-15% | <10% |
| Max Drawdown | <10% | 10-15% | 15-25% | >25% |
| Win Rate | >60% | 50-60% | 40-50% | <40% |
| Profit Factor | >2.0 | 1.5-2.0 | 1.2-1.5 | <1.2 |

## 4. Sai lầm thường gặp khi Backtest

Backtest tuy mạnh mẽ nhưng cũng tiềm ẩn nhiều "cạm bẫy" có thể dẫn đến kết quả sai lệch. Hiểu và tránh được những sai lầm này là điều phân biệt giữa nhà đầu tư chuyên nghiệp và nghiệp dư.

### Look-ahead Bias - Sai lầm "nhìn về tương lai"

**Định nghĩa và nguy hiểm**
Look-ahead bias xảy ra khi bạn vô tình sử dụng thông tin từ tương lai để đưa ra quyết định trong quá khứ. Đây là một trong những sai lầm nghiêm trọng nhất trong backtest.

**Ví dụ điển hình:**

*Sai lầm 1: Sử dụng dữ liệu chưa công bố*
Bạn backtest chiến lược mua cổ phiếu dựa trên báo cáo tài chính Q1, nhưng lại sử dụng dữ liệu báo cáo ngay từ ngày 31/3, trong khi thực tế báo cáo chỉ được công bố vào ngày 30/4.

*Sai lầm 2: Sử dụng giá đóng cửa để ra quyết định trong ngày*
```python
# SAI: Sử dụng giá đóng cửa để quyết định mua trong cùng ngày
if close_price > ma_20:
    buy_signal = True
    entry_price = close_price  # Không thể mua ở giá đóng cửa!

# ĐÚNG: Sử dụng tín hiệu hôm trước, thực hiện lệnh hôm sau
if yesterday_close > yesterday_ma_20:
    buy_signal = True
    entry_price = today_open  # Mua ở giá mở cửa ngày hôm sau
```

*Sai lầm 3: Sử dụng dữ liệu đã được điều chỉnh*
Khi cổ phiếu chia tách 1:2, dữ liệu lịch sử thường được điều chỉnh ngược. Nếu bạn không cẩn thận, có thể sử dụng dữ liệu đã điều chỉnh để đưa ra quyết định tại thời điểm chưa có sự điều chỉnh này.

Để tránh Look-ahead Bias, trước tiên bạn cần luôn đặt câu hỏi "Thông tin này có sẵn tại thời điểm đó không?" cho mọi dữ liệu sử dụng. Tiếp theo, cần sử dụng độ trễ (lag) phù hợp cho từng loại dữ liệu: dữ liệu giá có ngay nhưng cần chú ý thời điểm trong ngày, báo cáo tài chính cần lag 30-45 ngày, còn dữ liệu kinh tế vĩ mô cần lag 1-3 tháng. Bên cạnh đó, việc kiểm tra timestamp của dữ liệu một cách cẩn thận và sử dụng point-in-time database nếu có thể cũng rất quan trọng.

### Overfitting - Sai lầm "khớp quá mức"

**Định nghĩa**
Overfitting xảy ra khi chiến lược được tối ưu hóa quá mức trên dữ liệu lịch sử, dẫn đến hiệu quả tốt trong backtest nhưng thất bại trong thực tế. Theo nghiên cứu của WorldQuant, đây là "một trong những thách thức lớn nhất trong việc phát triển alpha".

Có một số dấu hiệu giúp nhận biết Overfitting. Thứ nhất là khi chiến lược có quá nhiều tham số, thường là hàng chục tham số có thể điều chỉnh. Thứ hai là kết quả quá tốt so với thực tế, chẳng hạn như Sharpe Ratio lớn hơn 3.0 hoặc Win Rate trên 80%. Thứ ba là tính không ổn định, khi hiệu quả thay đổi mạnh chỉ với những thay đổi nhỏ về tham số. Cuối cùng là độ phức tạp không cần thiết, như việc sử dụng 20 chỉ báo kỹ thuật cho một tín hiệu đơn giản.

**Ví dụ Overfitting:**

Giả sử bạn tối ưu chiến lược RSI với các tham số:
- Chu kỳ RSI: 5, 10, 14, 20, 25, 30
- Ngưỡng mua: 20, 25, 30, 35
- Ngưỡng bán: 65, 70, 75, 80
- Stop-loss: 3%, 5%, 7%, 10%

Tổng cộng: 6 × 4 × 4 × 4 = 384 tổ hợp!

Nếu bạn chọn tổ hợp tốt nhất (RSI 17, mua 23, bán 73, stop 4.5%), khả năng cao đây là overfitting.

Để tránh Overfitting, có một số phương pháp hiệu quả. Đầu tiên là chia dữ liệu thành ba phần: Training set (60%) để phát triển chiến lược, Validation set (20%) để tối ưu tham số, và Test set (20%) để kiểm tra cuối cùng.

Thứ hai là sử dụng Walk-Forward Analysis thay vì backtest trên toàn bộ dữ liệu. Phương pháp này chia dữ liệu thành các khoảng thời gian nhỏ, tối ưu trên 2 năm đầu, test trên 6 tháng tiếp theo, rồi lặp lại quá trình.

Thứ ba là giữ chiến lược đơn giản với tối đa 3-5 tham số, logic rõ ràng dễ hiểu và dựa trên cơ sở lý thuyết vững chắc. Cuối cùng là áp dụng Cross-validation bằng cách kiểm tra chiến lược trên nhiều thị trường và nhiều giai đoạn khác nhau.

### Survivorship Bias - Sai lầm "người sống sót"

**Định nghĩa**
Survivorship bias xảy ra khi bạn chỉ backtest trên các cổ phiếu vẫn còn tồn tại, bỏ qua những cổ phiếu đã bị hủy niêm yết.

Ví dụ thực tế cho thấy nếu bạn backtest chiến lược trên "Top 100 cổ phiếu có vốn hóa lớn nhất hiện tại" từ năm 2010, bạn đã bỏ qua các cổ phiếu bị hủy niêm yết, các cổ phiếu sáp nhập và các cổ phiếu phá sản. Điều này làm kết quả backtest tích cực hơn thực tế.

Để khắc phục, bạn cần sử dụng dữ liệu "point-in-time" universe, bao gồm cả cổ phiếu đã hủy niêm yết và mô phỏng chi phí thanh lý khi cổ phiếu bị hủy niêm yết.

### Data Snooping - Sai lầm "dò dữ liệu"

**Định nghĩa**
Data snooping xảy ra khi bạn thử quá nhiều chiến lược khác nhau trên cùng một bộ dữ liệu cho đến khi tìm được một chiến lược "hoạt động".

**Ví dụ:**
Bạn thử 1000 chiến lược khác nhau. Theo xác suất, sẽ có khoảng 50 chiến lược cho kết quả tích cực chỉ do may mắn (với mức ý nghĩa 5%). Nếu bạn chọn chiến lược tốt nhất trong số này, bạn đã mắc phải data snooping.

Để tránh data snooping, bạn cần giới hạn số lượng chiến lược test, sử dụng Bonferroni correction cho multiple testing, luôn test out-of-sample và có cơ sở lý thuyết vững chắc cho mỗi chiến lược.

### Transaction Cost Ignorance - Bỏ qua chi phí giao dịch

Nhiều backtest cho kết quả ấn tượng nhưng bỏ qua chi phí giao dịch, điều này có thể gây ra sai lệch nghiêm trọng. Tại Việt Nam, chi phí giao dịch bao gồm phí môi giới (0.15-0.25%), thuế (0.1% khi bán), phí lưu ký (0.02%) và bid-ask spread (0.1-0.5%), tổng cộng từ 0.4-1.0% mỗi lượt mua/bán.

**Ví dụ tác động:**
Chiến lược có 200 giao dịch/năm, mỗi giao dịch lãi 0.8% trước chi phí:
- Lợi nhuận trước chi phí: 200 × 0.8% = 160%
- Chi phí giao dịch: 200 × 0.5% = 100%
- Lợi nhuận thực: 60%

Chi phí giao dịch đã "ăn mất" 62.5% lợi nhuận!

### Regime Change - Thay đổi chế độ thị trường

**Định nghĩa**
Thị trường tài chính trải qua các "chế độ" khác nhau (bull market, bear market, sideways), và chiến lược hiệu quả trong một chế độ có thể thất bại trong chế độ khác.

**Ví dụ:**
Chiến lược momentum hoạt động tốt trong bull market 2017-2018 nhưng thất bại trong bear market 2022. Nếu backtest chỉ trên giai đoạn 2015-2020, bạn sẽ có cái nhìn sai lệch.

Để khắc phục vấn đề này, bạn cần backtest trên nhiều chu kỳ thị trường khác nhau, phân tích hiệu quả theo từng chế độ và xây dựng chiến lược có tính thích ứng (adaptive).

## Kết luận: Nghệ thuật và Khoa học của Backtest

Backtest là cầu nối quan trọng giữa ý tưởng và thực tế trong đầu tư định lượng. Như Igor Tulchinsky đã nhấn mạnh: "Cho đến khi một alpha được kiểm tra kỹ lưỡng, đưa vào sản xuất và quan sát ngoài mẫu, rất khó để biết nó thực sự tốt đến mức nào".

Việc thành thạo backtest không chỉ giúp bạn tránh được những sai lầm tốn kém mà còn xây dựng được niềm tin vững chắc vào chiến lược của mình. Tuy nhiên, hãy nhớ rằng backtest chỉ là công cụ - kết quả cuối cùng vẫn phụ thuộc vào chất lượng ý tưởng, dữ liệu và cách thực hiện.

### Checklist cho một Backtest chất lượng:

Về mặt dữ liệu, bạn cần đảm bảo dữ liệu đầy đủ và chính xác, bao gồm cả cổ phiếu đã hủy niêm yết, đồng thời điều chỉnh cổ tức và chia tách một cách đúng đắn.

Trong thiết kế backtest, cần tránh look-ahead bias, mô phỏng chi phí giao dịch thực tế và chia dữ liệu thành in-sample và out-of-sample một cách hợp lý.

Khi đánh giá kết quả, hãy tính toán đầy đủ các chỉ số quan trọng, phân tích theo từng giai đoạn và so sánh với benchmark phù hợp.

Cuối cùng, trong quá trình kiểm tra, cần thực hiện walk-forward analysis, sensitivity analysis và stress testing để đảm bảo tính robust của chiến lược.

Cuối cùng, hãy nhớ rằng "quá khứ không đảm bảo tương lai". Backtest tốt là điều kiện cần nhưng không đủ cho thành công. Sự kết hợp giữa backtest chất lượng, quản lý rủi ro tốt và tâm lý vững vàng mới là chìa khóa dẫn đến thành công lâu dài trong đầu tư định lượng.