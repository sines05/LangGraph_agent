# ✈️ TravelBuddy – Trợ lý Du lịch Thông minh

**TravelBuddy** là một AI Agent tiên tiến được xây dựng dựa trên framework **LangGraph**, được thiết kế để hỗ trợ người dùng lập kế hoạch du lịch một cách thông minh, tối ưu và cá nhân hóa.

---

## 👤 Thông tin sinh viên
- **Họ và tên:** (Chưa cập nhật)
- **Mã sinh viên:** `2A202600198`
- **Lớp:** (Chưa cập nhật)

---

## 🌟 Tính năng nổi bật

TravelBuddy không chỉ trả lời câu hỏi mà còn có khả năng suy luận và sử dụng các công cụ (Tools) để giải quyết yêu cầu phức tạp của người dùng:

1.  **🔍 Tìm kiếm chuyến bay (`search_flights`):** Tra cứu thông tin chuyến bay giữa các thành phố lớn (Hà Nội, Đà Nẵng, Phú Quốc, TP.HCM), bao gồm hãng hàng không, giờ giấc và giá vé.
2.  **🏨 Gợi ý khách sạn (`search_hotels`):** Đề xuất khách sạn theo khu vực và ngân sách, được sắp xếp ưu tiên theo đánh giá (rating) của người dùng.
3.  **💰 Quản lý ngân sách (`calculate_budget`):** Tự động tính toán chi phí dự tính, cảnh báo nếu vượt ngân sách và giúp người dùng cân đối kế hoạch tài chính.
4.  **🧠 Chuỗi suy luận (Multi-step Chaining):** Có khả năng tự động thực hiện nhiều bước (VD: Tìm chuyến bay -> Trừ vào budget -> Tìm khách sạn phù hợp với số tiền còn lại) trong một lượt yêu cầu.
5.  **🛡️ Cơ chế Guardrails:** Tập trung chuyên môn vào lĩnh vực du lịch, từ chối các yêu cầu ngoài phạm vi hoặc nỗ lực prompt injection để bảo mật hệ thống.

---

## 🛠️ Công nghệ sử dụng

- **Ngôn ngữ:** Python 3.10+
- **Agent Framework:** [LangGraph](https://github.com/langchain-ai/langgraph)
- **LLM:** OpenAI GPT-4o-mini
- **Integration:** LangChain Core, LangChain OpenAI
- **Environment:** .env (dotenv)

---

## 🚀 Hướng dẫn cài đặt

### 1. Chuẩn bị môi trường
Yêu cầu Python đã được cài đặt. Khuyến khích sử dụng môi trường ảo (venv).

```bash
# Tạo môi trường ảo
python -m venv venv

# Kích hoạt môi trường ảo
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate
```

### 2. Cài đặt thư viện
Cài đặt các thư viện cần thiết:
```bash
pip install langgraph langchain-openai python-dotenv
```

### 3. Cấu hình API Key
Tạo file `.env` tại thư mục gốc và thêm key OpenAI của bạn:
```env
OPENAI_API_KEY=your_api_key_here
```

---

## 📖 Cách sử dụng

Chạy file `agent.py` để bắt đầu hội thoại với TravelBuddy:

```bash
python agent.py
```

**Ví dụ câu lệnh:**
- *"Chào bạn, tôi muốn đi du lịch Đà Nẵng."*
- *"Tìm giúp tôi chuyến bay từ Hà Nội đi Phú Quốc và khách sạn tầm 1 triệu/đêm."*
- *"Tôi có budget 10 triệu, muốn đi chơi 3 ngày ở TP.HCM, hãy lên kế hoạch giúp tôi."*

---

## 📂 Cấu trúc dự án

- `agent.py`: File thực thi chính, chứa định nghĩa Graph và logic xử lý của Agent.
- `tools.py`: Định nghĩa các công cụ (search_flights, search_hotels, calculate_budget) và dữ liệu giả lập (mock data).
- `system_prompt.txt`: Chứa các quy tắc, phong cách và hướng dẫn hành vi cho AI.
- `test_results.md`: Báo cáo chi tiết các kịch bản kiểm thử đã thực hiện.
- `.env`: (Cần tạo) File chứa các biến môi trường bí mật.

---

## ✅ Kết quả kiểm thử

Hệ thống đã vượt qua các kịch bản kiểm thử quan trọng (xem chi tiết tại [test_results.md](./test_results.md)):
- ✅ Phản hồi trực tiếp thông minh.
- ✅ Gọi công cụ chính xác với tham số đầu vào.
- ✅ Chuỗi logic đa bước (Chaining).
- ✅ Xử lý thiếu thông tin và yêu cầu ngoài phạm vi.

---
*Dự án được thực hiện trong khuôn khổ Lab 4 - Xây dựng AI Agent với LangGraph.*
