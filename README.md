# claude-ads-vn: soát quảng cáo bằng Claude Code, bản tiếng Việt

🇻🇳 Bản Việt hóa do **Hải Đăng** ([HaiDangNguyen99](https://github.com/HaiDangNguyen99)) làm cho học viên và người bán hàng Việt Nam, dựa trên [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) (giấy phép MIT). Bản tiếng Anh gốc: [README.en.md](README.en.md).

Bạn đưa số liệu tài khoản quảng cáo vào Claude Code, nó soát và nói rõ chỗ nào đang ổn, chỗ nào hỏng, nên sửa gì trước. Nó chỉ đọc và đề xuất, không tự sửa tài khoản của bạn.

## Bản này khác bản gốc ở đâu

- Trả lời bằng tiếng Việt, tiền tính bằng VND, giờ theo giờ Việt Nam.
- Ưu tiên 4 nơi người Việt chạy nhiều nhất: **Facebook/Instagram, TikTok, Google, Shopee**.
- Thêm phần soát **Shopee Ads** (Quảng cáo Sản phẩm, GMV Max, Shop Ads, Live/Video, AMS) từ tệp xuất ở Kênh Người Bán.
- Thêm các điểm cần kiểm theo luật quảng cáo Việt Nam (thực phẩm bảo vệ sức khỏe, mỹ phẩm, thuốc, KOL/KOC). Đây là gợi ý để bạn tự kiểm, không phải tư vấn pháp lý.
- Phần còn lại giữ nguyên bản gốc: soát được 12 nền tảng, mỗi mục ghi đạt, hỏng hay thiếu dữ liệu, kèm bằng chứng.

## Cài đặt

Cần Claude Code và Python 3.11 hoặc 3.12. Trong Claude Code gõ:

```text
/plugin marketplace add haidangnguyen99/claude-ads-vn
/plugin install ads-vn@ads-vn
```

Cài xong thì thoát Claude Code rồi mở lại.

Máy đã cài bản gốc `claude-ads@ai-marketing-hub-claude-ads` thì gỡ bản đó trước để khỏi chạy trùng.

## Dùng lần đầu (5 bước)

1. Gõ `/ads setup`, trả lời vài câu: bán gì, mục tiêu là đơn hàng hay khách để lại số, ngân sách tháng, đang chạy nền tảng nào. **Không dán mật khẩu, khóa API hay mã truy cập.**
2. Xuất số liệu từ trình quản lý quảng cáo (cách làm ở dưới), lưu tệp vào một thư mục trên máy.
3. Gõ ví dụ `/ads audit meta` rồi kéo tệp CSV vào khung chat, ghi kèm khoảng ngày.
4. Đọc báo cáo: mục **fail** là chỗ cần sửa, **unknown** là thiếu dữ liệu để kết luận, **pass** là ổn.
5. Gõ `/ads next` để xem việc cần sửa gấp nhất.

## Lấy số liệu ở đâu

| Nền tảng | Vào đâu | Bấm gì |
|---|---|---|
| Facebook/Instagram | adsmanager.facebook.com | Chọn khoảng ngày, bấm **Xuất**, chọn CSV |
| TikTok | ads.tiktok.com | Bảng chiến dịch hoặc Báo cáo, bấm **Xuất** |
| Google | ads.google.com | Bảng Chiến dịch, biểu tượng **Tải xuống**, chọn CSV |
| Shopee | banhang.shopee.vn | Kênh Marketing, Quảng cáo Shopee, chọn thời gian, **Xuất dữ liệu** |

Không có tệp thì chụp màn hình bảng số liệu hoặc dán số vào khung chat cũng được, nhưng kết quả kém chắc hơn. Nên lấy ít nhất 30 ngày gần nhất.

Mở CSV bằng Excel bị lỗi chữ tiếng Việt: vào Data, From Text/CSV, chọn mã UTF-8.

## Lệnh hay dùng

| Bạn muốn | Gõ |
|---|---|
| Khai thông tin shop, mục tiêu | `/ads setup` |
| Soát một nền tảng | `/ads meta`, `/ads tiktok`, `/ads google`, `/ads shopee` |
| Soát tất cả | `/ads audit all` |
| Tính ROAS hòa vốn, CPA, dự báo ngân sách | `/ads math` |
| Chia ngân sách giữa các kênh | `/ads budget` |
| Lên kế hoạch chiến dịch | `/ads plan` |
| Viết chữ quảng cáo, đề bài ảnh và video | `/ads create` |
| Xem lại báo cáo cũ | `/ads report` |
| Việc cần làm gấp nhất | `/ads next` |

Cài dạng plugin thì lệnh đầy đủ là `/ads-vn:ads`, gõ `/ads` cũng được khi máy không có skill trùng tên.

Gõ bằng tiếng Việt bình thường cũng được, ví dụ "soát giúp tôi tài khoản TikTok tháng 11, file đính kèm".

## Yên tâm ở chỗ

- Chỉ đọc và đề xuất. Muốn nó sửa tài khoản thì phải bật quyền riêng và duyệt từng thay đổi.
- Không cần khóa API. Tệp CSV, ảnh chụp, số dán vào là đủ.
- Không bịa con số "chuẩn ngành". Thiếu dữ liệu thì nó nói thiếu, không đoán.
- Xóa tên, số điện thoại, địa chỉ khách trong tệp trước khi đưa vào.

## Ghi công và giấy phép

- Bản gốc: [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads), giấy phép MIT.
- Bản Việt hóa: Hải Đăng ([HaiDangNguyen99](https://github.com/HaiDangNguyen99)), cùng giấy phép MIT.
- Đây là dự án cộng đồng, không phải sản phẩm chính thức của Anthropic, Meta, TikTok, Google hay Shopee.
- Chi tiết kỹ thuật, kiến trúc, cách kiểm bản phát hành: xem [README.en.md](README.en.md).
