# Phân tích chất lượng không khí Hà Nội theo giờ, mùa và thời tiết

## 1. Giới thiệu

Hà Nội thường xuyên nằm trong nhóm thành phố ô nhiễm không khí nặng nhất Đông Nam Á, đặc biệt vào những tháng cuối năm. Dự án này phân tích dữ liệu **chất lượng không khí (AQI, PM2.5…) và thời tiết theo giờ** của Hà Nội trong một năm (08/03/2023 – 08/03/2024) để trả lời bốn câu hỏi:

1. Trong ngày, **giờ nào** ô nhiễm PM2.5 nặng nhất?
2. **Mùa nào** trong năm có chất lượng không khí tệ nhất?
3. Các yếu tố **thời tiết** (mưa, áp suất, độ ẩm, nhiệt độ, gió) liên quan thế nào tới nồng độ PM2.5?
4. Có thể **dự báo** nồng độ PM2.5 theo ngày bằng mô hình chuỗi thời gian ARIMA không?

PM2.5 được chọn làm biến chính vì đây là thành phần đóng góp nhiều nhất vào AQI (tương quan 0.88 với AQI trong dữ liệu, cùng với PM10) và gây hại cho sức khỏe nhiều nhất.

## 2. Dữ liệu

| | |
|---|---|
| **Nguồn** | [Weatherbit API](https://www.weatherbit.io/): endpoint `history/airquality` (chất lượng không khí) và `history/hourly` (thời tiết) |
| **Phạm vi** | Hà Nội, 00:00 08/03/2023 → 00:00 08/03/2024, theo giờ (giờ địa phương) |
| **Kích thước** | 8 785 dòng × 19 cột (gồm `Local Time` và 18 cột thuộc tính), không có giá trị thiếu |
| **File** | [Data/hanoi-aqi-weather-data.csv](Data/hanoi-aqi-weather-data.csv) |

**Các cột chính**

- Chất lượng không khí: `AQI`, `CO`, `NO2`, `O3`, `PM10`, `PM25`, `SO2` (tất cả nồng độ chất ô nhiễm đều tính theo `µg/m³` theo chuẩn Weatherbit API và kiểm chứng ngưỡng vật lý)
- Thời tiết: `Clouds` (%), `Precipitation` (mm), `Pressure` (hPa), `Relative Humidity` (%), `Temperature` (°C), `UV Index`, `Wind Speed` (m/s)

**Ngưỡng PM2.5 dùng trong phân tích** (theo US EPA, µg/m³)

| Tốt | Trung bình | Không tốt cho nhóm nhạy cảm | Có hại | Rất có hại | Nguy hại |
|---|---|---|---|---|---|
| 0 – 12 | 12.1 – 35.4 | 35.5 – 55.4 | 55.5 – 150.4 | 150.5 – 250.4 | ≥ 250.5 |

## 3. Cấu trúc dự án

```
├── Part 1 - Extract and Clean Data from API.ipynb             # Thu thập dữ liệu từ API, làm sạch, gộp, xuất CSV
├── Part 2 - Exploratory Data Analysis.ipynb                   # EDA: theo giờ, theo mùa, ảnh hưởng của thời tiết
├── Part 3 - PM2.5 Time Series Analysis with ARIMA Model.ipynb # Dự báo PM2.5 theo ngày bằng ARIMA
├── Data/hanoi-aqi-weather-data.csv                            # Bộ dữ liệu đã làm sạch
├── images/                                                    # Biểu đồ dùng trong README
└── requirements.txt
```

## 4. Cách chạy

```bash
python3 -m venv BDT
source BDT/bin/activate
pip install -r requirements.txt
```

- **Part 2 và Part 3** chạy được ngay với file CSV có sẵn trong `Data/`.
- **Part 1** cần API key Weatherbit có quyền truy cập dữ liệu lịch sử (gói trả phí). Đặt key vào biến môi trường trước khi mở notebook:

  ```bash
  export WEATHERBIT_API_KEY="key_của_bạn"
  ```

  Nếu key không hợp lệ, notebook sẽ dừng ở bước gọi API và in rõ lỗi do Weatherbit trả về (ví dụ HTTP 403).

## 5. Phương pháp

**Part 1 – Thu thập & làm sạch.** Mỗi lần gọi API chỉ lấy tối đa khoảng 30 ngày, nên dữ liệu được lấy thành 12 đợt theo tháng rồi ghép lại. Sau đó loại các dòng trùng ở ranh giới giữa các đợt, chuyển thời gian sang `datetime`, chỉ giữ các biến cần dùng, gộp dữ liệu không khí với thời tiết theo mốc giờ và xuất ra CSV.

**Part 2 – Phân tích khám phá (EDA).**
- Kiểm định tính toàn vẹn chuỗi giờ (8 785 mốc liên tục bước đều 1h, không trùng lặp, không thiếu dữ liệu), vẽ chuỗi thời gian AQI và PM2.5 kết hợp tô nền mùa chính xác bằng `axvspan` (xử lý 2 đoạn mùa Xuân tách rời).
- Lấy trung bình và trung vị PM2.5 theo **giờ trong ngày** và theo **mùa**: Xuân (T2–T4), Hạ (T5–T7), Thu (T8–T10), Đông (T11–T1).
- Tạo biến mới *số giờ mưa liên tục* (`Accumulated Hours of Rain`) bằng phép toán vector hóa và lưu tại `Data/hanoi-aqi-weather-processed.csv`; tính hệ số tương quan Pearson kèm `p-value` trên **toàn năm** và **phân tầng trong từng mùa (within-season)** để kiểm tra biến nhiễu mùa.

**Part 3 – Dự báo bằng ARIMA.**
- Lấy trung bình PM2.5 theo ngày và loại bỏ ngày cuối `08/03/2024` (chỉ có 1 điểm đo lúc 00:00), thu được **366 ngày trọn vẹn đủ 24 giờ**, chia theo thứ tự thời gian 80% train (292 ngày) và 20% test (74 ngày).
- Kiểm định tính dừng đồng thời bằng **ADF (`p = 0.0839`) và KPSS (`p = 0.0172`)** trên tập train; phân tích ACF/PACF theo đơn vị `Lag [days]`.
- Grid search `p ∈ [0, 7]`, `q ∈ [0, 2]` cho cả `d ∈ {0, 1}` theo **AIC / BIC** kết hợp **rolling validation nội bộ trên tập train** (tránh overfit khi chọn bằng MAE in-sample).
- Đánh giá trên tập test bằng **walk-forward validation** (1 bước tới) và so sánh công bằng trên **cùng tập test** với *Mean Baseline (Test)* và *Persistence / Naive Baseline* ($y_t = y_{t-1}$).

## 6. Kết quả chính

### 6.1. Tổng quan

- AQI trung bình **117.6**, thuộc mức *Không tốt cho nhóm nhạy cảm*. PM2.5 trung bình **49.4 µg/m³**, gấp khoảng 10 lần khuyến nghị năm của WHO (5 µg/m³).
- Chỉ **3.6%** số giờ trong năm có AQI ở mức *Tốt* (≤ 50), trong khi **25.7%** số giờ có AQI > 150 (*Có hại* trở lên).
- AQI chạm mức tối đa **500** lúc 19h ngày 07/02/2024. Các đợt *Nguy hại* (> 300) tập trung từ tháng 11 đến giữa tháng 2.

![AQI theo giờ](images/aqi_hourly.png)

### 6.2. Theo giờ trong ngày

PM2.5 cao nhất vào **8h – 9h sáng** và **19h – 21h tối**, đỉnh là 20h với 57.75 µg/m³. Thấp nhất là khoảng **13h – 16h** (thấp nhất 40.61 µg/m³ lúc 16h). Chu kỳ hai đỉnh này là kết quả cộng hưởng giữa **phát thải giờ cao điểm giao thông/sinh hoạt** và **động lực học lớp biên khí quyển (PBL)**: trưa–đầu chiều bức xạ mặt trời mạnh đẩy lớp biên lên cao giúp pha loãng bụi, trong khi buổi tối và sáng sớm lớp biên hạ thấp kèm nghịch nhiệt bức xạ giữ bụi tích tụ sát mặt đất. Tuy vậy, **giờ nào trong ngày cũng có trung bình vượt ngưỡng 35.5 µg/m³**.

![PM2.5 theo giờ](images/pm25_by_hour.png)

### 6.3. Theo mùa

| Mùa | PM2.5 trung bình (µg/m³) | Mức |
|---|---|---|
| Đông (T11–T1) | **83.86** | Có hại |
| Xuân (T2–T4) | 45.59 | Không tốt cho nhóm nhạy cảm |
| Thu (T8–T10) | 37.27 | Không tốt cho nhóm nhạy cảm |
| Hạ (T5–T7) | 30.81 | Trung bình |

Mùa đông ô nhiễm gần **gấp 3 lần** mùa hạ.

![PM2.5 theo mùa](images/pm25_by_season.png)

### 6.4. Ảnh hưởng của thời tiết (Toàn năm vs. Phân tầng theo mùa)

| Biến thời tiết | Pearson `r` (Toàn năm) | Tương quan trong từng mùa (Xuân / Hạ / Thu / Đông) | Nhận xét |
|---|---:|---|---|
| Áp suất | **+0.30** (`p < 0.001`) | −0.18 / −0.23 / +0.20 / +0.04 | Tương quan dương toàn năm chủ yếu do **biến nhiễu mùa** (Đông áp cao & ô nhiễm; Xuân/Hạ đảo dấu âm) |
| Nhiệt độ | **−0.25** (`p < 0.001`) | +0.15 / +0.10 / −0.02 (ns) / −0.04 | Biểu hiện **Nghịch lý Simpson** theo mùa; trong Xuân/Hạ đảo dấu dương, Thu không có ý nghĩa |
| Tốc độ gió | **−0.16** (`p < 0.001`) | −0.11 / −0.05 / −0.13 / **−0.24** | Biến duy nhất giữ dấu âm nhất quán cả 4 mùa (mạnh nhất mùa Đông), phù hợp cơ chế khuếch tán ngang |
| Số giờ mưa liên tục | **−0.12** (`p < 0.001`) | −0.02 (ns) / −0.11 / −0.18 / −0.16 | Giữ dấu âm ở Hạ/Thu/Đông; mùa Xuân mưa phùn nhẹ gần như không giảm bụi |
| Lượng mưa | **−0.09** (`p < 0.001`) | −0.01 (ns) / −0.02 (ns) / −0.10 / −0.16 | Phân phối lệch phải mạnh (80.3% giờ không mưa); mưa lớn thường đi kèm PM2.5 thấp |
| Độ ẩm | **−0.01** (`p = 0.534`) | +0.04 (ns) / −0.07 / −0.06 / +0.05 | Không có tương quan tuyến tính đáng kể |

Tất cả các hệ số đơn biến đều ở mức **yếu đến trung bình thấp** ($R^2 < 9\%$). Phân tích phân tầng trong từng mùa chứng minh **Mùa là biến nhiễu (confounder)** chi phối phần lớn tương quan toàn năm của áp suất và nhiệt độ; các kết quả này phản ánh mối liên hệ thống kê (correlation), không đồng nhất với quan hệ nhân quả (causation).

| Áp suất | Nhiệt độ |
|---|---|
| ![PM2.5 và áp suất](images/pm25_vs_pressure.png) | ![PM2.5 và nhiệt độ](images/pm25_vs_temperature.png) |
| **Tốc độ gió** | **Số giờ mưa liên tục** |
| ![PM2.5 và gió](images/pm25_vs_wind.png) | ![PM2.5 và số giờ mưa](images/pm25_vs_rain_hours.png) |

### 6.5. Dự báo PM2.5 bằng ARIMA (Đánh giá công bằng trên tập Test – 74 ngày)

| Mô hình (cùng tập Test: 25/12/2023 – 07/03/2024) | MAE (µg/m³) | RMSE (µg/m³) | MAPE (%) | So với Persistence (MAE) |
|---|---:|---:|---:|---:|
| Mean Baseline (dự đoán bằng trung bình tập train, tính trên tập test) | 27.56 | 42.02 | 56.20% | −58.36% |
| **Persistence / Naive Baseline** ($y_t = y_{t-1}$) | **17.40** | **26.98** | **40.67%** | **0.00%** |
| **ARIMA(1, 0, 0)** – walk-forward (tối ưu BIC `d=0` & rolling val) | **16.65** | 25.91 | **39.20%** | **+4.31%** |
| **ARIMA(1, 1, 1)** – walk-forward (tối ưu AIC/BIC `d=1`) | 17.80 | 26.77 | 41.49% | −2.26% |
| **ARIMA(5, 1, 1)** – walk-forward (chọn theo in-sample MAE) | 16.90 | **25.62** | 40.84% | +2.88% |

![ARIMA walk-forward](images/arima_walk_forward.png)

Khi đặt cạnh mốc công bằng **Persistence Baseline** trên cùng tập test, các cấu hình ARIMA đơn biến tốt nhất chỉ cải thiện **~3% – 4.3% MAE** (thậm chí `ARIMA(1, 1, 1)` còn kém hơn Persistence). Tương quan giữa dự báo ARIMA với giá trị thực ngày hôm trước đạt `0.99 – 1.00`, cho thấy đường dự báo bị **trễ pha 1 ngày (lag-1)** trước các đỉnh ô nhiễm đột ngột (như cuối tháng 12 và đầu tháng 2).

## 7. Hạn chế và hướng phát triển

- **Dữ liệu chỉ có 1 năm và 1 điểm đại diện cho cả thành phố.** Chưa đủ để ước lượng mùa vụ năm (`m = 365`) hay phân tích khác biệt không gian giữa các quận, đồng thời gây **lệch phân phối mùa** khi chia 80/20 (trung bình tập test `56.88 µg/m³` cao hơn tập train `47.51 µg/m³` tới +19.7%).
- **Tương quan không phải nhân quả & tự tương quan chuỗi thời gian.** Cần mô hình đa biến kiểm soát yếu tố mùa và độ trễ để tách riêng ảnh hưởng của từng biến khí tượng.
- **Giới hạn của ARIMA đơn biến & vi phạm giả định phần dư.** Phần dư có đuôi nặng (`Kurtosis > 11`, Jarque-Bera `p < 1e-200`) và phương sai phình to mạnh vào mùa Đông (`ARCH-LM p < 1e-8`), đồng thời thiếu tín hiệu thời tiết ngoại sinh để cảnh báo sớm các đỉnh ô nhiễm.
- **Hướng mở rộng:** dùng `SARIMAX` với biến ngoại sinh khí tượng (`Wind Speed`, `Accumulated Hours of Rain`...) kết hợp hàm điều hòa Fourier mô hình hóa chu kỳ năm, hoặc dùng `LightGBM`/`XGBoost` với lag features và đặc trưng mùa từ `Data/hanoi-aqi-weather-processed.csv`; thử biến đổi `log1p(PM25)` và thu thập thêm nhiều năm dữ liệu (Open-Meteo / CEM).

## 8. Khuyến nghị cho người dân

Những ngày PM2.5 ở mức có hại, đặc biệt vào mùa đông và các khung giờ cao điểm 8h – 9h, 19h – 21h:

- Hạn chế ra ngoài và tập thể dục ngoài trời. Nếu phải ra ngoài, nên đeo khẩu trang N95 hoặc loại tương đương.
- Đóng cửa sổ và dùng máy lọc không khí có màng lọc HEPA.
- Theo dõi AQI hằng ngày (IQAir, PAM Air…) để chủ động lên kế hoạch.

## 9. Tài liệu tham khảo

- Dự án được phát triển dựa trên [Hanoi-Air-Quality-Analysis](https://github.com/namanhnt/Hanoi-Air-Quality-Analysis) của Nam Aaron Nguyen. Các thay đổi gồm: Việt hóa toàn bộ notebook, xử lý lỗi API, sửa lỗi trong code và bổ sung phần đánh giá, hạn chế.
- [Weatherbit API](https://www.weatherbit.io/) – nguồn dữ liệu
- [US EPA – Air Quality Index](https://www.epa.gov/outdoor-air-quality-data/air-data-basic-information)
- [IQAir – 2019 World Air Quality Report](https://www.iqair.com/world-most-polluted-cities/world-air-quality-report-2019-en.pdf)
- [UCAR – How Weather Affects Air Quality](https://scied.ucar.edu/learning-zone/air-quality/how-weather-affects-air-quality)
- [VnExpress – Hanoi's air quality dropping over large scales](https://e.vnexpress.net/news/environment/hanoi-s-air-quality-dropping-over-large-scales-4719205.html)
