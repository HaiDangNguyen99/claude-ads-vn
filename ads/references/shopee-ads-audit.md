# Shopee Ads: danh mục soát (kênh bổ sung, không chấm điểm tổng)

<!-- Bản Việt hóa claude-ads-vn, Hải Đăng (HaiDangNguyen99), 29/11/2026. Mã SH01 trở đi là mã riêng của bản này, không có trong danh mục gốc. -->

## Cách chạy

- Shopee không thuộc 12 nền tảng có hồ sơ chấm điểm. Báo kết quả Shopee thành mục riêng "Shopee Ads (kênh bổ sung)", không cộng vào điểm tổng.
- Bắt đầu bằng: loại quảng cáo đang chạy, ngành hàng, khoảng ngày, giá vốn hoặc biên lợi nhuận, ROAS hoặc CIR mục tiêu do chủ shop đặt.
- Trả `not_applicable` khi loại quảng cáo không dùng, `unknown` khi thiếu bằng chứng.
- Không dùng ngưỡng cố định cho ROAS, CIR, CTR, tỉ lệ chuyển đổi. Chỉ so với mục tiêu chủ shop đặt, với chính shop ở kỳ trước, hoặc với biên lợi nhuận tính ra.
- Tên loại quảng cáo, vị trí hiển thị và cách tính chỉ số trên Shopee hay đổi. Kiểm trong tài khoản hoặc Học viện Shopee lúc chạy trước khi kết luận.

## Loại quảng cáo (tra ngày 29/11/2026, cần kiểm lại trong tài khoản)

- Quảng cáo Sản phẩm: đấu thầu thủ công (Tìm kiếm, Khám phá) hoặc GMV Max (hệ thống tự phân phối theo ROAS mục tiêu).
- Quảng cáo Shop (Shop Ads, Shop+): hiện gian hàng ở đầu kết quả tìm kiếm.
- Quảng cáo Live và Video: đẩy lượt xem vào Shopee Live, Shopee Video.
- Tiếp thị liên kết (AMS): trả hoa hồng theo đơn qua đối tác, KOL, KOC. Đây là chi phí theo đơn, báo riêng với chi phí quảng cáo.
- Quảng cáo ngoài sàn kéo về Shopee (Meta, Google): soát ở `/ads meta`, `/ads google`, chỉ ghi chú liên kết ở đây.

## Chỉ số và cách tính

| Chỉ số | Cách tính | Ghi chú |
|---|---|---|
| Chi phí | Tổng tiền quảng cáo đã tiêu | VND |
| Doanh thu (GMV) | Giá trị đơn phát sinh từ quảng cáo | Ghi rõ là trực tiếp hay tổng nếu tệp có cả hai |
| ROAS | Doanh thu / Chi phí | |
| CIR | Chi phí / Doanh thu x 100% | Nghịch đảo ROAS, tương tự ACOS |
| CTR | Lượt click / Lượt xem x 100% | |
| Tỉ lệ chuyển đổi | Đơn / Lượt click x 100% | |

ROAS hòa vốn tính bằng `1 / biên lợi nhuận gộp sau phí sàn`. Dùng `/ads math` khi có giá vốn và phí sàn; thiếu thì trả `unknown`, không đoán.

## Danh mục soát

| ID | Mục soát | Cách xử lý |
|---|---|---|
| SH01 | Tệp xuất đủ cột chi phí, doanh thu, lượt xem, click, đơn theo từng chiến dịch hoặc sản phẩm | Kiểm dữ liệu: thiếu cột thì `unknown` và nói cột nào thiếu |
| SH02 | Có mục tiêu ROAS hoặc CIR từ chủ shop hoặc tính được từ biên lợi nhuận | Thiếu thì `unknown`; các mục so mục tiêu bên dưới cũng `unknown` |
| SH03 | Chiến dịch có ROAS dưới ROAS hòa vốn trong khoảng ngày đủ dữ liệu | Có điều kiện: chỉ `fail` khi có ROAS hòa vốn và đủ đơn để tin; nêu số đơn |
| SH04 | Sản phẩm tiêu tiền nhưng không ra đơn | Có điều kiện: so với chi phí trên mỗi đơn của chính shop, không dùng ngưỡng chung |
| SH05 | Từ khóa tìm kiếm tốn tiền, không đơn (đấu thầu thủ công) | Có điều kiện: cần báo cáo từ khóa; không có thì `unknown` |
| SH06 | GMV Max: ROAS mục tiêu đặt khớp với biên lợi nhuận | Có điều kiện: chỉ soát khi dùng GMV Max |
| SH07 | Trang sản phẩm đủ ảnh, giá, đánh giá trước khi đổ tiền quảng cáo | Có điều kiện: cần ảnh chụp hoặc link; không tự cào trang Shopee |
| SH08 | Ngân sách hết sớm trong ngày | Có điều kiện: cần dữ liệu theo giờ hoặc ảnh chụp trạng thái |
| SH09 | Chi phí AMS tách riêng khỏi chi phí quảng cáo khi tính lãi | Có điều kiện: chỉ khi shop dùng AMS |
| SH10 | Ngành hàng cần giấy tờ (thực phẩm bảo vệ sức khỏe, mỹ phẩm, thiết bị y tế) có đủ trước khi quảng cáo | Kiểm theo `references/vietnam-market.md`; không rõ thì `unknown` |
| SH11 | Cùng sản phẩm chạy cả trong sàn và ngoài sàn: đã tách doanh thu để không đếm trùng | Có điều kiện: chỉ khi có quảng cáo ngoài sàn |

## Giới hạn

- Bản này chưa có bộ chuyển dữ liệu Shopee riêng trong `claude_ads_core`. Đọc CSV bằng phân tích thông thường và ghi rõ trong báo cáo.
- Chỉ đọc và đề xuất. Không đăng nhập Kênh Người Bán, không sửa giá thầu hay ngân sách thay chủ shop.

## Nguồn

- Kênh Người Bán: https://banhang.shopee.vn
- Học viện Shopee: https://banhang.shopee.vn/edu
