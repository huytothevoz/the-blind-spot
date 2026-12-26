# Multimodal AI Agents for Vision-Guided Camera Adjustment

**Phát triển tác tử AI đa phương thức cho các tác vụ hỗ trợ dựa trên thông tin thị giác**

<p align="center">
  <em>A vision-guided AI agent for adaptive camera-view adjustment</em>
</p>

---

## 1. Giới thiệu đề tài

Trong các hệ thống sử dụng camera, việc duy trì góc nhìn phù hợp và bảo đảm đối tượng mục tiêu xuất hiện rõ ràng trong khung hình là một vấn đề quan trọng. Tuy nhiên, khi vị trí đối tượng thay đổi, camera bị lệch hướng hoặc chất lượng hình ảnh suy giảm, người sử dụng thường phải tự điều chỉnh góc nhìn để khôi phục trạng thái quan sát mong muốn.

Đề tài **Multimodal AI Agents for Vision-Guided Camera Adjustment** hướng đến nghiên cứu và phát triển một tác tử AI có khả năng tiếp nhận thông tin thị giác từ camera, phân tích trạng thái khung hình và đưa ra hướng dẫn điều chỉnh camera phù hợp.

Thay vì chỉ nhận diện đối tượng hoặc đưa ra một quyết định đơn lẻ, hệ thống thực hiện quá trình quan sát, đánh giá, lựa chọn hành động, hướng dẫn điều chỉnh và kiểm tra lại kết quả. Qua đó, tác tử có thể từng bước hỗ trợ người sử dụng đưa đối tượng mục tiêu về vị trí quan sát mong muốn.

Đề tài ưu tiên tận dụng các mô hình và công cụ thị giác máy tính có sẵn, tập trung vào việc kết hợp thông tin thị giác với cơ chế ghi nhớ ngắn hạn và ra quyết định thích ứng.

## 2. Vấn đề nghiên cứu

Một hệ thống camera có thể gặp nhiều tình huống khiến việc quan sát đối tượng trở nên khó khăn:

- Đối tượng nằm lệch khỏi vị trí mong muốn trong khung hình.
- Đối tượng xuất hiện quá nhỏ hoặc quá lớn do khoảng cách quan sát.
- Hình ảnh bị mờ, thiếu sáng hoặc suy giảm chất lượng.
- Đối tượng bị che khuất hoặc tạm thời biến mất khỏi khung hình.
- Camera được điều chỉnh quá mức, khiến đối tượng tiếp tục lệch khỏi vị trí mục tiêu.
- Hệ thống không xác định được liệu hành động điều chỉnh trước đó đã đạt hiệu quả hay chưa.

Các phương pháp xử lý đơn lẻ thường chỉ giải quyết một phần vấn đề. Vì vậy, đề tài nghiên cứu cách kết hợp nhiều thành phần thị giác và cơ chế ra quyết định thành một quy trình xử lý có khả năng quan sát và điều chỉnh lặp lại.

## 3. Mục tiêu nghiên cứu

Mục tiêu chính là xây dựng một tác tử AI có khả năng:

1. Tiếp nhận và phân tích thông tin từ khung hình camera.
2. Xác định vị trí, kích thước và trạng thái quan sát của đối tượng mục tiêu.
3. Đánh giá mức độ phù hợp của khung hình hiện tại.
4. Ghi nhớ trạng thái và hành động trong các bước gần nhất.
5. Lựa chọn hành động điều chỉnh camera dựa trên trạng thái quan sát.
6. Đưa ra hướng dẫn điều chỉnh phù hợp cho người sử dụng.
7. Quan sát lại khung hình sau khi điều chỉnh và xác minh mức độ đạt mục tiêu.

## 4. Phạm vi nghiên cứu

Đề tài tập trung vào **điều chỉnh góc nhìn và vị trí camera dựa trên thông tin thị giác**.

### Phạm vi thực hiện

- Phân tích khung hình đầu vào.
- Nhận diện và theo dõi đối tượng mục tiêu.
- Đánh giá chất lượng và trạng thái khung hình.
- Xây dựng biểu diễn trạng thái có cấu trúc.
- Ghi nhớ ngắn hạn trạng thái và hành động trước đó.
- Lựa chọn hành động điều chỉnh camera.
- Hướng dẫn người sử dụng thực hiện hành động.
- Quan sát lại và xác minh kết quả điều chỉnh.

### Các hành động điều chỉnh dự kiến

| Nhóm hành động | Mô tả |
|---|---|
| Trái | Điều chỉnh camera sang trái |
| Phải | Điều chỉnh camera sang phải |
| Lên | Điều chỉnh camera lên trên |
| Xuống | Điều chỉnh camera xuống dưới |
| Tiến gần | Điều chỉnh để đối tượng xuất hiện lớn hơn |
| Lùi ra | Điều chỉnh để đối tượng xuất hiện nhỏ hơn |
| Giữ nguyên | Không thực hiện điều chỉnh |
| Tái thu nhận | Tìm kiếm lại đối tượng khi bị mất dấu |
| Dừng | Kết thúc quá trình khi đạt điều kiện mong muốn |

### Ngoài phạm vi nghiên cứu

Đề tài không hướng đến:

- Phát triển một ứng dụng hỗ trợ đa năng hoàn chỉnh.
- Xây dựng mô hình nền tảng đa phương thức mới.
- Huấn luyện một mô hình nhận diện đối tượng từ đầu.
- Thay thế hoàn toàn các mô hình Detection, Tracking hoặc OCR hiện có.
- Tự động điều khiển mọi loại thiết bị camera trong môi trường thực tế.

Trọng tâm của nghiên cứu là cơ chế kết hợp thông tin thị giác, bộ nhớ và ra quyết định để hỗ trợ quá trình điều chỉnh camera.

## 5. Kiến trúc hệ thống

Hệ thống được tổ chức thành một quy trình gồm các thành phần chính:

```mermaid
flowchart TD
    A["Camera Input"] --> B["Perception"]
    B --> C["Structured State"]
    C --> D["Short-term Memory"]
    D --> E["Adaptive Decision"]
    E --> F["Guidance"]
    F --> G["Camera Adjustment"]
    G --> H["Observation"]
    H --> I["Progress Verification"]
    I -->|Chưa đạt mục tiêu| B
    I -->|Đã đạt mục tiêu| J["Stop"]
```

### 5.1. Perception

Tiếp nhận hình ảnh từ camera và trích xuất thông tin thị giác cần thiết.

Các chức năng dự kiến:

- Object Detection: phát hiện đối tượng.
- Object Tracking: theo dõi đối tượng qua các khung hình.
- OCR: trích xuất thông tin văn bản khi cần thiết.
- Image Quality Assessment: đánh giá chất lượng hình ảnh.

Đề tài ưu tiên sử dụng các công cụ và mô hình có sẵn thay vì phát triển mô hình thị giác mới.

### 5.2. Structured State

Chuyển thông tin thị giác thành trạng thái có cấu trúc để các thành phần tiếp theo có thể sử dụng.

Một trạng thái có thể bao gồm:

- Vị trí đối tượng trong khung hình.
- Kích thước đối tượng.
- Khoảng cách tương đối hoặc thông tin tỷ lệ kích thước.
- Chất lượng hình ảnh.
- Trạng thái theo dõi đối tượng.
- Mức độ phù hợp với vị trí quan sát mục tiêu.

### 5.3. Short-term Memory

Lưu trữ thông tin từ những bước xử lý gần nhất, chẳng hạn:

- Trạng thái quan sát trước đó.
- Hành động đã thực hiện.
- Kết quả sau hành động.
- Số lần điều chỉnh.
- Lịch sử mất dấu và tái thu nhận mục tiêu.

Thành phần này giúp tác tử tránh chỉ dựa vào một khung hình riêng lẻ khi đưa ra quyết định.

### 5.4. Adaptive Decision

Phân tích trạng thái hiện tại kết hợp với thông tin bộ nhớ để lựa chọn hành động tiếp theo.

Ví dụ:

- Nếu đối tượng lệch sang phải, đề xuất điều chỉnh camera sang phải hoặc trái tùy theo quy ước tọa độ và hướng chuyển động.
- Nếu đối tượng quá nhỏ, đề xuất tiến gần.
- Nếu đối tượng bị mất dấu, kích hoạt quá trình tái thu nhận.
- Nếu đối tượng đã ở vị trí phù hợp, đề xuất giữ nguyên hoặc dừng.

Quy tắc hành động cần được xác định và kiểm chứng trong quá trình triển khai.

### 5.5. Guidance

Chuyển quyết định của tác tử thành hướng dẫn rõ ràng để người sử dụng thực hiện.

Ví dụ:

- Điều chỉnh camera sang trái.
- Di chuyển camera lên trên.
- Tiến gần đối tượng hơn.
- Giữ nguyên vị trí hiện tại.
- Điều chỉnh lại để tìm đối tượng.

### 5.6. Observation

Sau khi người sử dụng thực hiện hành động, hệ thống tiếp nhận khung hình mới để đánh giá sự thay đổi.

### 5.7. Progress Verification

Kiểm tra xem trạng thái mới đã đáp ứng điều kiện mục tiêu hay chưa.

Nếu chưa đạt, hệ thống tiếp tục chu trình quan sát và đưa ra hướng dẫn mới. Nếu đạt, hệ thống kết thúc quá trình điều chỉnh.

## 6. Phương pháp nghiên cứu

Đề tài dự kiến triển khai theo các bước:

**Bước 1 – Nghiên cứu cơ sở lý thuyết**

Tìm hiểu các nghiên cứu liên quan đến tác tử AI, thị giác máy tính, theo dõi đối tượng, đánh giá chất lượng ảnh và cơ chế ra quyết định thích ứng.

**Bước 2 – Thu thập và xây dựng dữ liệu**

Sử dụng các bộ dữ liệu công khai phù hợp, kết hợp tạo thêm những tình huống biến đổi hình ảnh như:

- Blur: làm mờ hình ảnh.
- Crop: cắt vùng hình ảnh.
- Occlusion: che khuất đối tượng.
- Translation: dịch chuyển vị trí đối tượng.
- Scale: thay đổi kích thước đối tượng.

**Bước 3 – Xây dựng các thành phần hệ thống**

Tích hợp công cụ thị giác, xây dựng Structured State, Short-term Memory và Adaptive Decision.

**Bước 4 – Xây dựng môi trường mô phỏng**

Tạo môi trường mô phỏng camera để kiểm tra các hành động điều chỉnh và đánh giá khả năng đạt mục tiêu.

**Bước 5 – Tích hợp và kiểm thử**

Kết nối các thành phần thành một quy trình xử lý hoàn chỉnh, kiểm tra trên nhiều tình huống khác nhau.

**Bước 6 – Đánh giá kết quả**

Thu thập dữ liệu thực nghiệm, tính toán các chỉ số đánh giá và phân tích những hạn chế của hệ thống.

**Bước 7 – Thử nghiệm prototype**

Thử nghiệm ở mức prototype với camera thực tế để quan sát khả năng áp dụng ngoài môi trường mô phỏng.

## 7. Các chỉ số đánh giá

Để đánh giá hiệu quả của tác tử, đề tài dự kiến sử dụng các chỉ số sau:

| Chỉ số | Ý nghĩa |
|---|---|
| Target Success Rate (TSR) | Tỷ lệ trường hợp hệ thống đưa đối tượng về trạng thái quan sát mục tiêu thành công |
| Steps-to-Success | Số bước điều chỉnh cần thiết để đạt mục tiêu |
| Time-to-Success | Thời gian cần thiết để đạt mục tiêu |
| Overshoot Recovery | Khả năng phục hồi khi hành động điều chỉnh khiến đối tượng vượt quá vị trí mong muốn |
| Target Re-acquisition | Khả năng tìm lại đối tượng sau khi bị mất dấu |
| Robustness | Khả năng duy trì hiệu quả khi chất lượng hình ảnh hoặc điều kiện quan sát thay đổi |

Các chỉ số sẽ được xác định cách tính cụ thể và sử dụng nhất quán trong quá trình thực nghiệm.

## 8. Công nghệ dự kiến

Các công nghệ dưới đây là định hướng ban đầu và có thể được điều chỉnh sau khi nhóm khảo sát, thử nghiệm.

| Nhóm | Công nghệ / Công cụ | Mục đích |
|---|---|---|
| Ngôn ngữ lập trình | Python | Phát triển hệ thống |
| Computer Vision | OpenCV | Xử lý hình ảnh và khung hình |
| Object Detection | Mô hình có sẵn phù hợp | Phát hiện đối tượng |
| Object Tracking | Công cụ tracking có sẵn | Theo dõi đối tượng |
| OCR | Công cụ OCR có sẵn | Trích xuất văn bản khi cần |
| Image Quality | Các phương pháp đánh giá chất lượng ảnh | Đánh giá trạng thái hình ảnh |
| Simulation | Python và OpenCV | Xây dựng môi trường mô phỏng |
| Data Analysis | Pandas, Matplotlib | Phân tích và trực quan hóa kết quả |
| Version Control | Git, GitHub | Quản lý mã nguồn và tiến độ |

## 9. Kết quả dự kiến

Sau khi hoàn thành, đề tài hướng đến các sản phẩm:

1. Bộ dữ liệu thử nghiệm gồm các tình huống quan sát bình thường và tình huống có nhiễu.
2. Các module xử lý thông tin thị giác và biểu diễn trạng thái.
3. Cơ chế bộ nhớ ngắn hạn và ra quyết định thích ứng.
4. Hệ thống hướng dẫn điều chỉnh camera theo trạng thái quan sát.
5. Môi trường mô phỏng phục vụ kiểm thử và đánh giá.
6. Prototype thử nghiệm với camera thực tế ở phạm vi phù hợp.
7. Báo cáo kết quả thực nghiệm, phân tích ưu điểm, hạn chế và hướng phát triển.

Đây là các mục tiêu dự kiến; kết quả thực tế sẽ được cập nhật theo tiến độ triển khai và thực nghiệm của nhóm.

## 10. Định hướng phát triển

Trong tương lai, nghiên cứu có thể được mở rộng theo các hướng:

- Cải thiện khả năng ra quyết định trong điều kiện hình ảnh phức tạp.
- Tối ưu số bước điều chỉnh và thời gian đạt mục tiêu.
- Tăng khả năng xử lý khi đối tượng bị che khuất hoặc mất dấu.
- Nghiên cứu khả năng thích ứng với nhiều loại camera và môi trường quan sát.
- Mở rộng cơ chế đánh giá và kiểm chứng hành động trong môi trường thực tế.

## 11. Cấu trúc repository dự kiến

```text
Multimodal-AI-Agents/
│
├── README.md
│
├── docs/
│   ├── proposal/
│   ├── literature_review/
│   ├── architecture/
│   └── reports/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── src/
│   ├── perception/
│   ├── state/
│   ├── memory/
│   ├── decision/
│   ├── guidance/
│   ├── observation/
│   └── verification/
│
├── simulation/
│   ├── environment/
│   └── scenarios/
│
├── experiments/
│   ├── configs/
│   ├── results/
│   └── analysis/
│
├── tests/
│
├── requirements.txt
│
└── .gitignore
```

Cấu trúc trên là cấu trúc dự kiến, có thể thay đổi theo quá trình phát triển thực tế.

## 12. Nhóm nghiên cứu

**Đề tài nghiên cứu khoa học sinh viên**

- Số lượng thành viên: 03
- Lĩnh vực: Artificial Intelligence, Computer Vision, AI Agents
- Thời gian thực hiện dự kiến: 11/2026 – 07/2027

Thông tin thành viên, giảng viên hướng dẫn và đơn vị thực hiện sẽ được cập nhật sau khi nhóm thống nhất.

---

## 13. License

License sẽ được bổ sung khi nhóm thống nhất phương án công bố mã nguồn và quyền sử dụng các thành phần trong repository.

---

<p align="center">
  <strong>Multimodal AI Agents for Vision-Guided Camera Adjustment</strong><br/>
  <em>Observe. Decide. Guide. Verify.</em>
</p>