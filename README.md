# 🤖 Tool gợi ý đáp án AI V1 - Universal Exam Solver

![Version](https://img.shields.io/badge/Version-1.1--Stable-blue)
![AI-Powered](https://img.shields.io/badge/AI-Gemini_3.1-orange)
![Platform](https://img.shields.io/badge/Platform-Chrome_|_Edge_|_Gear-green)

là một Extension trình duyệt mạnh mẽ được thiết kế để hỗ trợ học sinh, sinh viên tự động hóa quá trình giải đề trắc nghiệm trên các nền tảng phổ biến như **YoungTest** và **Wayground**. Công cụ tích hợp trí tuệ nhân tạo Gemini thế mới nhất từ Google, giúp phân tích sâu và nhả đáp án với độ chính xác cực cao.

---

## ✨ Tính năng nổi bật

* **Smart Router:** Tự động nhận diện trang web (YoungTest hoặc Wayground) để áp dụng logic giải phù hợp.
* **Deep Thinking (V21):** Ép AI suy luận từng bước (Chain of Thought) trước khi chọn đáp án, đặc biệt hiệu quả với dạng câu hỏi **Đúng/Sai (True/False)**.
* **Dual Engine:** * **YoungTest:** Ưu tiên độ chính xác cao với các model Pro (3.1 Pro Preview).
    * **Wayground:** Ưu tiên tốc độ phản xạ với các model Flash Lite.
* **Checkbox Detection:** Tự động nhận diện câu hỏi nhiều đáp án đúng trên Wayground.
* **User UI:** Giao diện HUD (Heads-Up Display) hiển thị tiến trình và lời giải thích của AI ngay trên màn hình thi.

---

## 🛠️ Danh sách Model hỗ trợ

Bạn có thể tùy chỉnh "não bộ" của Bot thông qua bảng điều khiển:
* **Gemini 3.1 Pro Preview:** "Giáo sư" siêu logic, chuyên trị đề khó.
* **Gemini 3.0 Flash Preview:** Cân bằng giữa tốc độ và suy luận.
* **Gemini 3.1 Flash Lite Preview:** Tốc độ "bàn thờ", tối ưu cho đua Top.

---

## 🚀 Hướng dẫn cài đặt nhanh

1.  **Tải về:** Download mã nguồn và giải nén thư mục.
2.  **Mở trình duyệt:** Truy cập `chrome://extensions/`.
3.  **Developer Mode:** Bật "Chế độ dành cho nhà phát triển" ở góc trên bên phải.
4.  **Load Unpacked:** Bấm "Tải tiện ích đã giải nén" và chọn thư mục chứa code.
5.  **Cấu hình:** Bấm vào icon Extension trên thanh công cụ, nhập **Gemini API Key** để bắt đầu.

> [!IMPORTANT]
> **Hướng dẫn lấy API Key chi tiết:** [Xem tại đây](https://docs.google.com/document/d/1iDypY8pO7eSTRxGc7GwaYGfNKR2BSjeRmQv2hd1f1OA/edit?usp=sharing)

---

## ⚠️ Lưu ý

* Dữ liệu câu sai sẽ được lưu vào bộ nhớ đệm (Cache) để AI không lặp lại lỗi cũ. Bạn có thể xóa Cache trong bảng điều khiển.
* Công cụ này phát triển cho mục đích học tập và tham khảo kỹ thuật. Vui lòng sử dụng có trách nhiệm.
