# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:** Trần Bảo Trân
- **Lớp:** CNTT2-KS26-HCM
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** claude

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
[
  {"ma_dich_vu": "TRAM", "ngay_hen": "2026-12-17", "nguoi_lon": 2, "tre_em": 1, "khung_gio": "chieu", "ghi_chu": null},
  {"ma_dich_vu": "CAOVOI", "ngay_hen": "2027-01-06", "nguoi_lon": 3, "tre_em": 0, "khung_gio": null, "ghi_chu": "1 người bị tiểu đường"},
  {"ma_dich_vu": "TAYTRANG", "ngay_hen": null, "nguoi_lon": 4, "tre_em": 0, "khung_gio": "sang", "ghi_chu": "1 người dị ứng thuốc tê"}
]
```

**Link trò chuyện:**

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Bước 1: Tiền người lớn = 6 × 350.000 = 2.100.000 đồng

Bước 2: Tiền trẻ em = 2 × (350.000 × 80%) + 1 bé 4 tuổi × 0 = 2 × 280.000 + 0 = 560.000 đồng

Bước 3: Tiền dịch vụ = 2.100.000 + 560.000 = 2.660.000 đồng

Bước 4: Giảm giá nhóm: có 6 người lớn (từ 5 trở lên) nên giảm 10% = 2.660.000 × 10% = 266.000 đồng. Tiền dịch vụ sau giảm = 2.660.000 − 266.000 = 2.394.000 đồng

Bước 5: Phí X-quang = 3 × 150.000 = 450.000 đồng (không giảm giá)

Bước 6: Tổng tiền = 2.394.000 + 450.000 = 2.844.000 đồng

[RESULT:2844000đồng]
```

**Link trò chuyện:**

### b) Kiểm tra kết quả AI

ĐÚNG

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{"loai_su_co": "tre_hen", "so_khach": 3, "so_lan_hen_bi_tre": 2, "tom_tat": "Gia đình 3 người chờ hơn 1 tiếng ở cả 2 lần hẹn cạo vôi, đề nghị giải quyết."}

Giải thích ngắn:

loai_su_co: khách phải chờ hơn 1 tiếng (quá 45 phút) nên thuộc "tre_hen"; khách khen bác sĩ nên không phải "bac_si".
so_khach: 3 người.
so_lan_hen_bi_tre: 2 lần (05/11/2026 và 12/11/2026).
tom_tat: 17 từ, đạt giới hạn không quá 20 từ.
```

**Link trò chuyện:** https://claude.ai/share/37ff19a2-4ca2-40fd-a8a3-7fb855101c7a

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
|---|---|---|---|
| Đúng thông tin (5đ) | 0/5 | Lỗi 1: "Trám răng bên em 450k/răng thôi", sai vì giá chuẩn của TRAM là 500.000 đồng/răng. Lỗi 2: "Bong sau 8 tháng thì em làm lại free cho anh nha", sai vì bong từ tháng 7 đến tháng 12 chỉ được giảm 50%, chỉ trong 6 tháng đầu mới làm lại miễn phí. | Lỗi 1: "Dạ, giá trám răng thẩm mỹ bên em là 500.000 đồng/răng ạ." Lỗi 2: "Dạ, nếu miếng trám bong sau 8 tháng thì bên em hỗ trợ làm lại với mức giảm 50% ạ. Chỉ trong 6 tháng đầu mới được làm lại miễn phí." |
| Đầy đủ (3đ) | 1,5/3 | Có trả lời cả hai câu hỏi nhưng nội dung sai. Câu "Cần gì cứ inbox em ạ!" không mời khách cung cấp ngày hẹn và khung giờ để đặt lịch, nên thiếu yêu cầu bắt buộc. | "Anh/chị vui lòng cho em biết ngày hẹn và khung giờ (sáng hoặc chiều) thuận tiện để em đặt lịch cho mình ạ." |
| Giọng điệu (2đ) | 0,5/2 | Các từ suồng sã: "thôi", "free", "nha", "inbox", "đẹp như răng thật luôn". Lý do: không phù hợp giọng điệu lịch sự, chuyên nghiệp. | "Dạ, em chào anh/chị ạ. Miếng trám thẩm mỹ bên em có màu sắc tự nhiên, hài hòa với răng thật. Em rất mong được hỗ trợ anh/chị đặt lịch ạ." |

Điểm: 2,0/10
```

**Link trò chuyện:** https://claude.ai/share/37ff19a2-4ca2-40fd-a8a3-7fb855101c7a
