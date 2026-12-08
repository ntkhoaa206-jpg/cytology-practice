CYTOLOGY PRACTICE — XIAOMI PAD 8 EDITION

Nội dung:
- index.html: ứng dụng
- manifest.webmanifest: cấu hình cài đặt PWA
- sw.js: service worker hỗ trợ cache offline
- icons/: biểu tượng ứng dụng

CÁCH TRIỂN KHAI:
1. Giải nén ZIP trên máy tính.
2. Đưa toàn bộ nội dung bên trong thư mục lên một dịch vụ hosting HTTPS (ví dụ GitHub Pages hoặc Netlify).
   Lưu ý: cần giữ nguyên cấu trúc thư mục; index.html phải ở thư mục gốc của website.
3. Mở URL HTTPS trên Chrome của Xiaomi Pad 8.
4. Mở menu ⋮ > Cài đặt ứng dụng / Thêm vào màn hình chính.
5. Mở ứng dụng khi đang có Internet một lần. Sau đó thử bật chế độ máy bay để kiểm tra offline.

SỬ DỤNG:
- Vào “Ngân hàng câu hỏi” > chọn nhiều ảnh để lưu vào thư viện.
- Tạo từng câu hỏi, chọn ảnh tương ứng, nhập vị trí lấy mẫu, gợi ý, đáp án chuẩn và giải thích.
- Vào “Vào kiểm tra” để chọn số câu và làm bài ngẫu nhiên.
- Đáp án chỉ hiện sau khi nộp từng câu.
- Vào “Sao lưu & cài đặt” > “Xuất bản sao lưu” để lưu toàn bộ ảnh và câu hỏi thành JSON.

LƯU Ý:
- Dữ liệu ảnh/câu hỏi nằm trong IndexedDB của trình duyệt trên thiết bị, không tự đồng bộ qua thiết bị khác.
- Không xóa dữ liệu trang web/Chrome trước khi xuất bản sao lưu.
- PWA cache giúp ứng dụng mở offline; dữ liệu ngân hàng câu hỏi được lưu riêng trong IndexedDB.
- Đây là bản nền tảng thực dụng; chưa có tự chấm câu trả lời bằng AI hay tự trích ảnh từ PDF.
