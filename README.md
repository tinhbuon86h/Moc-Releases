# Mộc Premium — Hướng dẫn cài đặt giọng đọc AI

Áp dụng cho Mộc Premium từ phiên bản 0.4.1. [Tải APK mới nhất](https://github.com/tinhbuon86h/Moc-Releases/releases/latest).

Bạn chỉ cần chọn **một** nguồn giọng đọc. Giọng Android Offline không cần API key hay máy chủ; Gemini, Edge và Azure cần Internet khi tạo audio. Audio đã tải có thể nghe lại offline.

| Nguồn giọng | Cần chuẩn bị | Gateway |
| --- | --- | --- |
| Gemini TTS | Gemini API key | Không |
| Edge TTS | URL HTTPS và token của gateway | Có |
| Azure Neural | Azure Speech key và mã vùng | Không |
| Android Offline | Giọng tiếng Việt trên điện thoại | Không |

## 1. Gemini TTS (dễ thiết lập nhất)

1. Đăng nhập [Google AI Studio](https://aistudio.google.com/apikey).
2. Chọn **Create API key**, chọn hoặc tạo project nếu được yêu cầu, rồi sao chép khóa API.
3. Trong Mộc, mở **Cài đặt → Âm thanh & giọng đọc → Giọng AI & tài khoản** (hoặc nút **Giọng AI** trên trình nghe).
4. Chọn **Gemini TTS**, dán khóa vào **Gemini API key**.
5. Chọn **Gemini 3.8 Flash TTS** hoặc **Gemini 3.8 Flash-Lite TTS** và giọng đọc (ví dụ `Kore`).
6. Bỏ tích **Chỉ nghe audio đã tải** nếu muốn tạo audio mới. Nhấn **Lưu cấu hình** rồi thử nghe một đoạn truyện ngắn.

**Lưu ý:** Khi mở lại cài đặt, ô key không hiển thị giá trị cũ. Nếu thấy dòng **Đã lưu, bỏ trống để giữ khóa**, bạn không phải nhập lại. Key được giữ trong kho mã hóa của ứng dụng. Không đăng key lên GitHub, không gửi qua chat, không đưa key vào mã nguồn.

Gemini có hạn mức và có thể yêu cầu kích hoạt thanh toán. Bạn có thể thử giọng tại [Generate Speech](https://aistudio.google.com/generate-speech). Tài liệu chính thức: [Gemini TTS](https://ai.google.dev/gemini-api/docs/interactions/speech-generation).

## 2. Edge TTS — gateway riêng

Edge TTS cần máy chủ HTTPS tương thích. Mộc không có gateway công cộng mặc định. Gateway sử dụng thư viện `edge-tts` không chính thức; tính khả dụng và điều khoản dịch vụ có thể thay đổi.

Nếu đã có gateway tương thích, bỏ qua bước triển khai và vào phần cấu hình trong Mộc.

### Triển khai gateway trên Render (dành cho chủ dự án hoặc người có mã nguồn gateway được cấp phép)

1. Từ bộ mã nguồn Mộc, tìm thư mục `edge-gateway` chứa `server.py` và `requirements.txt`. Không cần công khai kho mã nguồn ứng dụng hay khóa ký APK.
2. Tạo repository GitHub **Private** riêng, chẳng hạn `Moc-Edge-Gateway`, và đưa hai file gateway vào thư mục gốc của repository đó. Người tải APK không có các file này cần có gateway tương thích của mình hoặc được quản trị viên cung cấp quyền dùng gateway.
3. Truy cập [Render Dashboard](https://dashboard.render.com/), đăng nhập, chọn **New → Web Service** và kết nối repository gateway.
4. Cấu hình dịch vụ:

| Trường | Giá trị |
| --- | --- |
| Name | `moc-edge-gateway` (hoặc tên còn khả dụng) |
| Language | Python 3 |
| Branch | `main` (hoặc nhánh chứa 2 file) |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn server:app --host 0.0.0.0 --port $PORT --no-access-log` |

5. Tạo token ngẫu nhiên trên Windows bằng PowerShell:

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()
[Convert]::ToBase64String($bytes) | Set-Clipboard
```

Đoạn lệnh đưa token vào clipboard. Tại Render → **Environment Variables**, thêm `MOC_EDGE_TOKEN` với giá trị vừa sao chép. Lưu token an toàn; không đưa token vào GitHub hay chia sẻ công khai. Gateway đi kèm yêu cầu token dài tối thiểu 24 ký tự.

6. Chọn **Deploy Web Service**. Khi máy chủ báo Live, lấy URL HTTPS do Render cấp và thêm `/synthesize` ở cuối. Ví dụ minh họa: `https://moc-edge-gateway.onrender.com/synthesize` (thay bằng URL thực tế của bạn).

Gói Free nếu có phù hợp để thử nghiệm; máy chủ có thể ngủ khi không hoạt động và lần tạo audio đầu có thể chậm. Xem [hướng dẫn triển khai FastAPI trên Render](https://render.com/docs/deploy-fastapi) và [giới hạn gói Free](https://render.com/docs/free).

### Cấu hình trong Mộc

- Nguồn giọng: **Edge TTS (gateway)**.
- **URL gateway HTTPS:** URL đầy đủ kết thúc bằng `/synthesize`.
- **Token gateway:** đúng token đã cấu hình trên máy chủ (chỉ nhập token, không thêm chữ `Bearer`).
- Giọng tiếng Việt: **Hoài My · Nữ** hoặc **Nam Minh · Nam**.
- Bỏ tích **Chỉ nghe audio đã tải** trong lần thử đầu, rồi lưu cấu hình.

Gateway tương thích nhận `POST /synthesize` với JSON có hai trường `text`, `voice` và header `Authorization: Bearer <token>`, trả về audio MP3 (`audio/mpeg`). Hai mã giọng được hỗ trợ: `vi-VN-HoaiMyNeural` và `vi-VN-NamMinhNeural`. Mở URL bằng trình duyệt có thể báo 404/405 vì gateway chỉ nhận POST — không hẳn là máy chủ bị lỗi.

## 3. Azure Neural — giọng Hoài My và Nam Minh

1. Đăng nhập [Azure Portal](https://portal.azure.com/).
2. Chọn **Create a resource**, tìm **Speech**, chọn **Create**.
3. Chọn subscription, resource group, tên resource, vùng (ví dụ Southeast Asia) và gói phù hợp. Chọn Free F0 nếu khả dụng hoặc kiểm tra giá gói trả phí trước khi tạo.
4. Sau khi tạo resource, mở **Keys and Endpoint**, sao chép **KEY 1** và ghi lại mã vùng của resource.
5. Trong Mộc, chọn **Azure Neural (Microsoft)**.
6. Dán key vào **Azure Speech key**. Nhập trường **Vùng Azure Speech** (ví dụ `southeastasia` chỉ khi resource thực sự ở Southeast Asia).
7. Chọn **Hoài My · Nữ** hoặc **Nam Minh · Nam**, bỏ tích chế độ chỉ nghe audio đã tải và lưu.

Thông tin đối chiếu: [Mã vùng Azure Speech](https://learn.microsoft.com/azure/ai-services/speech-service/regions) · [Các giọng Azure Speech](https://learn.microsoft.com/azure/ai-services/speech-service/language-support).

## 4. Khắc phục lỗi và giảm thời gian chờ

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Ô key trống khi mở lại | Nếu có dòng “Đã lưu”, ứng dụng đã giữ key; để trống khi không muốn đổi key. |
| Chờ tạo audio hơi lâu | Thử Flash-Lite TTS, kiểm tra Internet hoặc tải trước chương để nghe offline. Bản 0.4.1 tạo từng cụm văn bản, chưa tải trước đoạn tiếp theo khi nghe. |
| HTTP 400 / 404 | Kiểm tra model, giọng, cấu hình, URL gateway hoặc vùng Azure; kiểm tra thêm trạng thái API key và project. |
| HTTP 401 / 403 | Kiểm tra khóa, token và quyền truy cập. Với Azure, kiểm tra vùng đúng với key. |
| HTTP 429 | Kiểm tra hạn mức hoặc tốc độ gửi yêu cầu; thử lại sau. |
| Edge 502 / 504 | Kiểm tra log gateway, trạng thái Render và khả năng kết nối với dịch vụ Edge. |
| Đoạn chưa tải không phát được | Tắt “Chỉ nghe audio đã tải” để cho phép tạo audio qua mạng. |

### Nghe ngoại tuyến

Chọn đúng nguồn và giọng đọc, mở sách trên Mộc → **Offline** → **Tải chương hiện tại**. Sau khi tải hoàn tất, có thể bật **Chỉ nghe audio đã tải**. Audio đã lưu được tái sử dụng khi dùng cùng giọng và từ điển phát âm. Hãy thử một đoạn/chương ngắn trước; việc tạo audio cho cả truyện dài có thể dùng nhiều hạn mức, dung lượng, thời gian và phát sinh chi phí.

**Bảo mật:** Văn bản cần đọc sẽ được gửi tới nhà cung cấp giọng đã chọn (hoặc gateway riêng). Chỉ xử lý văn bản bạn có quyền gửi. Không công bố key API, token gateway, file ký APK hoặc mã nguồn riêng tư lên repository phát hành. Khi báo lỗi, chỉ gửi ảnh thông báo lỗi đã che thông tin bí mật và phiên bản ứng dụng.
