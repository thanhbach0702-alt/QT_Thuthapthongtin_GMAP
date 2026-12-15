# Quy trình Tìm kiếm Doanh nghiệp & Lập Bảng Theo dõi Liên hệ (SOP)

**Mục tiêu:** Tìm kiếm doanh nghiệp mục tiêu trên Google Maps, thu thập đầy đủ thông tin pháp lý và đa kênh liên hệ, sau đó chuẩn hóa thành bảng Excel có ô kiểm tra **Tình trạng liên hệ** cho từng kênh.

---

## Bước 1: Tìm kiếm và sàng lọc doanh nghiệp trên Google Maps
1. Mở [Google Maps](https://www.google.com/maps) và tìm kiếm theo cú pháp: `<lĩnh vực> + <khu vực>` (ví dụ: `công ty xây dựng kết cấu thép`).
2. Ưu tiên chọn doanh nghiệp có hồ sơ rõ ràng và có gắn **Trang web** chính thức.
3. Ghi nhận các trường cơ bản từ Google Maps:
   - Tên công ty
   - Địa chỉ
   - Số điện thoại
   - Địa chỉ website
4. **Xử lý ngoại lệ:** Nếu website của kết quả đầu tiên bị lỗi kết nối hoặc trả về trang trắng, quay lại Google Maps chọn doanh nghiệp phù hợp tiếp theo.

---

## Bước 2: Khai thác thông tin trên Website chính thức
Truy cập website doanh nghiệp và rà soát theo thứ tự các mục sau:
- **Trang Liên hệ & Footer:** Lấy Email, Hotline, số điện thoại văn phòng/nhà máy, các biểu tượng/link mạng xã hội (Facebook, LinkedIn, YouTube, WhatsApp/Zalo).
- **Trang Giới thiệu / Ban điều hành / Hồ sơ năng lực:** Tìm **Người liên hệ / Đại diện** (ví dụ: Giám đốc điều hành/CEO hoặc trưởng bộ phận liên quan) và **Mã số thuế** nếu có công bố.
- **Lưu ý kiểm chứng:** Kiểm tra kỹ đường dẫn thực tế của nút liên hệ (ví dụ phân biệt nút gọi điện `tel:...` với link WhatsApp/Zalo chính thức `wa.me/...`, `zalo.me/...`), không tự suy đoán thông tin không có thật.

---

## Bước 3: Tra cứu bổ sung thông tin còn thiếu
Với các trường chưa thấy trên Google Maps hoặc website:
1. **Mã số thuế (MST):** Tìm kiếm theo `"Tên đầy đủ công ty" mã số thuế` để xác định MST, tên quốc tế và tình trạng hoạt động.
2. **Mạng xã hội chuyên môn (LinkedIn, v.v.):** Tìm kiếm theo `"Tên công ty" site:linkedin.com` để bổ sung link trang doanh nghiệp nếu website chưa gắn.

---

## Bước 4: Chuẩn hóa dữ liệu vào bảng Excel (`.xlsx`)
Tổ chức file Excel gồm 2 sheet để vừa dễ tổng hợp nhiều công ty, vừa dễ tác nghiệp hằng ngày:

1. **Sheet 1 – `Thong_Tin_Cong_Ty` (Bảng tổng hợp theo hàng ngang):**
   - Nhóm thông tin chung: `STT`, `Tên công ty`, `Mã số thuế`, `Lĩnh vực hoạt động`, `Địa chỉ`, `Trang web`, `Người liên hệ / Đại diện`.
   - Nhóm kênh liên hệ (mỗi kênh đi kèm ngay 1 cột kiểm tra tình trạng):
     - `Điện thoại / Hotline` → `Tình trạng liên hệ (Điện thoại)`
     - `Email` → `Tình trạng liên hệ (Email)`
     - `WhatsApp / Zalo` → `Tình trạng liên hệ (WhatsApp)`
     - `LinkedIn` → `Tình trạng liên hệ (LinkedIn)`
     - `Facebook` → `Tình trạng liên hệ (Facebook)`
     - `YouTube` → `Tình trạng liên hệ (YouTube)`
   - Cột `Ghi chú` ghi nguồn dữ liệu.

2. **Sheet 2 – `Theo_Doi_Lien_He` (Checklist theo từng kênh):**
   - Mỗi dòng là một kênh liên hệ cụ thể (`Email`, `Điện thoại văn phòng`, `Hotline`, `WhatsApp / Zalo`, `LinkedIn`, `Facebook`, `YouTube`, `Người liên hệ trực tiếp`).
   - Các cột: `STT`, `Kênh liên hệ`, `Thông tin chi tiết`, `Người liên hệ / Bộ phận`, `Tình trạng liên hệ`, `Ngày liên hệ`, `Ghi chú`.

3. **Chuẩn hóa ô Tình trạng liên hệ (Data Validation Dropdown):**
   - `Chưa liên hệ`
   - `Đã gửi / Đã gọi`
   - `Đang phản hồi`
   - `Đã kết nối`
   - `Không phản hồi`
   - `Không có thông tin` *(dùng cho kênh chưa tìm thấy hoặc không công khai)*

---

## Bước 5: Kiểm tra & Bàn giao
- Đối chiếu lại từng trường thông tin với nguồn đã kiểm tra (Google Maps, website chính thức, kết quả tra cứu MST).
- Đảm bảo file Excel mở được chuẩn xác, không lỗi font tiếng Việt và dropdown tình trạng hoạt động đúng.
