# 🔍 Kiểm Tra Bản Quyền Windows & Office

Công cụ dòng lệnh (PowerShell) nhỏ gọn giúp kiểm tra nhanh tình trạng kích hoạt, loại giấy phép (OEM, Retail, Volume/KMS) và đối chiếu key gốc theo phần cứng cho **Windows** và **Microsoft Office**.

---

## 🚀 Cách sử dụng

1. Nhấn chuột phải vào nút **Start** (biểu tượng Windows trên thanh Taskbar).
2. Chọn **Terminal (Admin)** hoặc **Windows PowerShell (Admin)**, sau đó chọn **Yes**.
3. Copy toàn bộ dòng lệnh bên dưới, dán vào cửa sổ vừa mở và nhấn **Enter**:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/kiemtra.ps1/main/lenh?$(Get-Random)" | iex
```

---

## 📋 Công cụ này kiểm tra những gì?

* **Thông tin Windows:** Tên phiên bản, 5 ký tự cuối của key đang dùng, kênh phân phối (OEM đi kèm máy, Retail mua lẻ, hay Volume doanh nghiệp).
* **Đối chiếu phần cứng:** Kiểm tra key nhúng sẵn trong BIOS/Mainboard (nếu có) và so sánh với key hiện tại.
* **Cảnh báo kích hoạt không hợp lệ:** Phát hiện dấu hiệu kích hoạt qua máy chủ KMS bên ngoài (crack) so với KMS nội bộ hợp pháp của công ty/trường học.
* **Thông tin Microsoft Office:** Tự động tìm phiên bản Office cài đặt trên máy để hiển thị tên gói sản phẩm, trạng thái kích hoạt và 5 ký tự cuối của key.

---

## 🛡️ Cam kết an toàn & Minh bạch

* **Chỉ đọc dữ liệu (Read-only):** Script chỉ sử dụng các lệnh truy vấn thông tin có sẵn của Windows (`Get-CimInstance`, `OSPP.VBS`).
* **Không can thiệp hệ thống:** Tuyệt đối không chỉnh sửa Registry, không cài đặt thêm tệp tin và không thu thập hay gửi dữ liệu máy tính ra bên ngoài.
* **Mã nguồn mở:** Bạn có thể xem trực tiếp toàn bộ nội dung mã nguồn tại tệp [`lenh`](https://github.com) trước khi chạy.

> *Lưu ý: Kết quả hiển thị chỉ mang tính chất tham khảo kỹ thuật.*
