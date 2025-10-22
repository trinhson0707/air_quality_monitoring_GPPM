# air_quality_monitoring_GPPM
Hệ thống giám sát và dự đoán chất lượng không khí ứng dụng AI
# 🌍 HỆ THỐNG GIÁM SÁT CHẤT LƯỢNG MÔI TRƯỜNG ĐA NGUỒN  
### *Air Quality Monitoring – GPPM Project*

---

## 🎯 Giới thiệu

**Hệ thống giám sát chất lượng môi trường đa nguồn** là một nền tảng **AI mã nguồn mở** được phát triển nhằm **theo dõi, phân tích và trực quan hóa dữ liệu môi trường đô thị**.  
Phần mềm kết hợp **nhiều nguồn dữ liệu khác nhau** như:

- Cảm biến không khí cục bộ (PM2.5, PM10, nhiệt độ, độ ẩm, v.v.)  
- Dữ liệu mở từ **OpenAQ API**  
- Phản hồi người dân (văn bản, bình luận)  
- Ảnh đô thị (camera, drone)  
- Dữ liệu tiếng ồn (dB, âm thanh)

---

## 🧠 Mục tiêu chính

- Giám sát tình trạng ô nhiễm môi trường theo thời gian thực.  
- Tạo hệ thống phân tích đa nguồn, tích hợp **AI và Big Data**.  
- Cung cấp **dashboard trực quan** giúp người dân và cơ quan dễ tiếp cận.  
- Phát triển **mã nguồn mở (FOSS)** để có thể mở rộng, đóng góp và tái sử dụng.

---

### ⚙️ Cấu trúc thư mục dự án

```plaintext
air_quality_monitoring_GPPM/
├── data/                     # Dữ liệu đầu vào và đầu ra
│   ├── sensor/               # Dữ liệu cảm biến cục bộ (PM2.5, nhiệt độ, độ ẩm...)
│   ├── openaq/               # Dữ liệu từ OpenAQ API
│   ├── feedback/             # Phản hồi người dân (văn bản)
│   ├── images/               # Ảnh đô thị (camera, drone...)
│   ├── processed/            # Dữ liệu đã xử lý
│   └── merged/               # Dữ liệu đã ghép từ nhiều nguồn
│
├── models/                   # Mô hình AI đã huấn luyện
│   ├── sensor_model.pkl      # Dự đoán từ cảm biến
│   ├── image_model.h5        # Phân tích ảnh đô thị
│   ├── feedback_model.pkl    # NLP xử lý phản hồi người dân
│   └── calibration_model.pkl # Hiệu chỉnh cảm biến với dữ liệu OpenAQ
│
├── src/                      # Mã nguồn chính
│   ├── preprocessing/        # Xử lý dữ liệu đầu vào
│   ├── training/             # Huấn luyện mô hình
│   ├── inference/            # Dự đoán đầu ra
│   ├── visualization/        # Biểu đồ, bản đồ, heatmap
│   └── utils/                # Các hàm tiện ích chung
│
├── api/                      # FastAPI backend
├── dashboard/                # Giao diện người dùng (Streamlit)
├── app/                      # Ứng dụng phản hồi (tùy chọn)
├── notebooks/                # Phân tích thử nghiệm (Jupyter Notebook)
├── tests/                    # Kiểm thử tự động
├── docs/                     # Tài liệu kỹ thuật
└── README.md                 # Tệp mô tả dự án


---

✨ Tính năng nổi bật
🔹 Phân tích cảm biến không khí

Dự đoán chỉ số PM2.5, PM10, nhiệt độ, độ ẩm bằng mô hình Random Forest.
Cho phép hiệu chỉnh dữ liệu cảm biến với dữ liệu tham chiếu từ OpenAQ.

🔹 Phân tích ảnh đô thị (CNN)

Nhận diện mức độ ô nhiễm trong ảnh chụp khu đô thị, phân loại theo thang ô nhiễm thị giác.
Ứng dụng mạng nơ-ron tích chập (Convolutional Neural Network).

🔹 Phân tích phản hồi người dân (NLP)

Hiểu nội dung phản ánh của người dân qua mô hình xử lý ngôn ngữ tự nhiên (spaCy hoặc transformers).
Phân loại phản hồi thành nhóm “ô nhiễm”, “mùi khó chịu”, “bụi”, “ồn”, v.v.

🔹 Phân tích tiếng ồn (Sound AI)

Phát hiện và phân loại mức độ ô nhiễm tiếng ồn thông qua dữ liệu âm thanh (dB).
Mở rộng cho các khu đô thị đông dân, khu công nghiệp.

🔹 Dashboard trực quan (Streamlit)

Hiển thị bản đồ ô nhiễm, biểu đồ xu hướng theo thời gian, và phản hồi người dân.
Cho phép người dùng xem tình trạng môi trường theo từng khu vực.

🔹 Chatbot AI (tùy chọn)

Giải đáp câu hỏi như:
“Khu vực tôi có ô nhiễm không?”, “Chỉ số PM2.5 hôm nay là bao nhiêu?”.
Tích hợp dễ dàng trong dashboard hoặc ứng dụng web.

---

💻 Cách sử dụng

1️⃣ Cài đặt môi trường
```bash
git clone https://github.com/<your-username>/air_quality_monitoring_GPPM.git
cd air_quality_monitoring_GPPM
python -m venv .venv
source .venv/bin/activate      # Hoặc .venv\Scripts\activate (Windows)
pip install -r requirements.txt
```

2️⃣ Chạy API (FastAPI)
cd api
uvicorn main:app --reload
API sẽ chạy tại: http://127.0.0.1:8000/docs

3️⃣ Chạy Dashboard (Streamlit)
cd dashboard
streamlit run dashboard.py
Giao diện hiển thị tại: http://localhost:8501

🧩 Kiến trúc hoạt động
flowchart TD
    A[📡 Cảm biến / Ảnh / Phản hồi / OpenAQ] --> B[⚙️ Tiền xử lý dữ liệu]
    B --> C[🤖 Mô hình AI (RF, CNN, NLP)]
    C --> D[🌐 FastAPI Backend]
    D --> E[📊 Streamlit Dashboard]
    E --> F[👥 Người dùng & Quản lý]
📈 Quy trình triển khai
Giai đoạn	Mô tả
1. Thu thập dữ liệu	Cảm biến, ảnh đô thị, OpenAQ, phản hồi, tiếng ồn.
2. Tiền xử lý	Làm sạch, chuẩn hóa, hợp nhất dữ liệu.
3. Huấn luyện mô hình AI	RandomForest, CNN, NLP, mô hình âm thanh.
4. Hiệu chỉnh mô hình	So sánh sensor ↔ OpenAQ.
5. Dự đoán & hiển thị	Dashboard, API, bản đồ, chatbot.
6. Phản hồi & cải tiến	Người dân phản ánh → hệ thống tự học thêm.

🧾 Giấy phép
Dự án được phát hành theo giấy phép MIT License.
Bạn có thể tự do sao chép, chỉnh sửa và sử dụng mã nguồn cho mục đích học tập, nghiên cứu hoặc mở rộng.

🤝 Đóng góp
Fork repo.

Tạo nhánh mới: git checkout -b feature/ten-tinh-nang.

Commit thay đổi: git commit -m "Add new feature".

Push nhánh: git push origin feature/ten-tinh-nang.

Tạo Pull Request để thảo luận và hợp nhất.

## 🧑‍💻 Nhóm phát triển

| **Thành viên**          | **Vai trò**  | **Nhiệm vụ chính** |
|--------------------------|--------------|---------------------|
| **Vũ Lưu Minh Toàn**     | Leader       | Quản lý tiến độ, API, tích hợp mô hình |
| **Trịnh Sơn**            | Developer    | Xử lý dữ liệu, huấn luyện AI, tài liệu kỹ thuật |
| **Bùi Nguyễn Kiều Linh** | UI/UX        | Dashboard, giao diện người dùng, kiểm thử |
