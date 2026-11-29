# Thị trường Việt Nam: mặc định và điểm cần kiểm

<!-- Bản Việt hóa claude-ads-vn, Hải Đăng (HaiDangNguyen99), 29/11/2026. Nạp tệp này khi người dùng viết tiếng Việt, ghi địa bàn Việt Nam, hoặc tiền tệ là VND. -->

## Mặc định

- Trả lời người dùng bằng tiếng Việt, câu ngắn, dễ hiểu cho chủ shop và học viên mới. Giữ nguyên tên chỉ số gốc (CPA, ROAS, CTR, CPM) và giải thích một lần ở lần đầu xuất hiện.
- Tiền tệ `VND`, viết số nguyên có dấu chấm ngăn hàng nghìn (ví dụ 1.250.000 đ). Không tự quy đổi sang USD nếu người dùng không hỏi.
- Múi giờ `Asia/Ho_Chi_Minh` (UTC+7, không có giờ mùa hè). Khi xuất tệp có khung giờ khác, ghi rõ và quy về giờ Việt Nam trước khi so ngày.
- JSON, mã kiểm (ID) và trạng thái `pass`, `fail`, `unknown`, `not_applicable` giữ nguyên tiếng Anh để bộ chấm điểm chạy đúng; chỉ phần lời giải thích và báo cáo cho người đọc là tiếng Việt.

## Thứ tự ưu tiên nền tảng

Người bán và doanh nghiệp nhỏ ở Việt Nam chạy nhiều nhất bốn nơi sau, nên hỏi và soát theo thứ tự này trước khi đụng tới nền tảng khác:

1. Facebook và Instagram (Meta Ads): `references/meta-audit.md`, lệnh `/ads meta`.
2. TikTok Ads, gồm TikTok Shop và GMV Max nếu có: `references/tiktok-audit.md`, lệnh `/ads tiktok`.
3. Google Ads, gồm YouTube: `references/google-audit.md`, `references/youtube-audit.md`, lệnh `/ads google`, `/ads youtube`.
4. Shopee Ads (quảng cáo trong sàn): `references/shopee-ads-audit.md`, xử lý như kênh bổ sung (xem dưới).

Shopee không nằm trong 12 nền tảng có hồ sơ chấm điểm của bản gốc. Kết quả Shopee được báo riêng, không cộng vào điểm tổng của 12 nền tảng, và luôn ghi rõ là kênh bổ sung.

Zalo Ads, Lazada, Tiki: chỉ lập kế hoạch hoặc ghi nhận theo `references/additional-platforms.md`, không chấm điểm.

## Dữ liệu học viên hay có

Phần lớn học viên không có API. Nhận theo thứ tự dễ nhất:

- Meta: Trình quản lý quảng cáo (adsmanager.facebook.com), chọn khoảng ngày, bấm Xuất, chọn tệp CSV hoặc Excel.
- TikTok: TikTok Ads Manager (ads.tiktok.com), mục Báo cáo hoặc bảng chiến dịch, bấm Xuất.
- Google: Google Ads (ads.google.com), bảng Chiến dịch, biểu tượng Tải xuống, chọn CSV.
- Shopee: Kênh Người Bán (banhang.shopee.vn), Kênh Marketing, Quảng cáo Shopee, chọn khoảng thời gian, Xuất dữ liệu.
- Ảnh chụp màn hình hoặc số dán vào khung chat cũng nhận được, nhưng ghi độ tin cậy thấp hơn tệp xuất.

Tệp CSV tiếng Việt mở bằng Excel bị lỗi chữ thì nhắc người dùng mở bằng Data, From Text/CSV, chọn mã UTF-8. Bỏ thông tin khách hàng (tên, số điện thoại, địa chỉ) trước khi phân tích.

## Luật quảng cáo Việt Nam: điểm cần kiểm

Các điểm dưới đây tra ngày 29/11/2026, chưa đối chiếu toàn văn. Không dùng để kết luận vi phạm. Khi một điểm ảnh hưởng tới kết quả, ghi `unknown` kèm câu "cần kiểm văn bản gốc" và nguồn chính thức, trừ khi người dùng đưa văn bản hoặc ý kiến pháp lý.

- Luật Quảng cáo 2012 và luật sửa đổi năm 2025 (hiệu lực từ 01/01/2026), cùng nghị định hướng dẫn và nghị định xử phạt mới. Kiểm số hiệu và hiệu lực tại vanban.chinhphu.vn trước khi dẫn.
- Quảng cáo trên mạng phải nhận ra được là quảng cáo; quảng cáo bật lên hoặc video phải tắt được dễ dàng. Mức thời gian cụ thể cần kiểm văn bản gốc.
- Ngành cần xin xác nhận nội dung trước hoặc có điều kiện riêng: thực phẩm bảo vệ sức khỏe, thuốc, mỹ phẩm, trang thiết bị y tế, dịch vụ khám chữa bệnh. Quy định từng ngành đã thay đổi trong năm 2026, nên hỏi người dùng đã có giấy xác nhận hay số công bố chưa và trả `unknown` nếu chưa rõ.
- Thực phẩm bảo vệ sức khỏe: thường phải có câu "Thực phẩm này không phải là thuốc và không có tác dụng thay thế thuốc chữa bệnh". Không dùng hình ảnh, danh nghĩa bác sĩ, cơ sở y tế.
- Người nổi tiếng, KOL, KOC nhận quảng cáo: phải nói rõ là đang quảng cáo, đã dùng hoặc hiểu sản phẩm, và có trách nhiệm khi nội dung sai sự thật.
- Nội dung so sánh, "số 1", "tốt nhất", "cam kết khỏi" cần bằng chứng; gắn cờ để người dùng tự kiểm.

Ngoài luật Việt Nam, chính sách quảng cáo của từng nền tảng vẫn áp dụng (`references/compliance.md`). Không đưa lời khuyên pháp lý; chỉ nêu điểm cần kiểm và nơi kiểm.

## Nguồn chính thức

- Văn bản pháp luật: https://vanban.chinhphu.vn
- Bộ Văn hóa, Thể thao và Du lịch: https://bvhttdl.gov.vn
- Cục Quản lý Dược: https://dav.gov.vn
- Cục An toàn thực phẩm: https://vfa.gov.vn
- Kênh Người Bán Shopee: https://banhang.shopee.vn
