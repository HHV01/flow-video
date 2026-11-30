# Visual Math & AI — Automated Local Video Pipeline

Dòng sản xuất video tiếng Việt về Toán học & AI (kiểu 3Blue1Brown), chạy 100% cục bộ trên Windows (RTX 3060, 32GB RAM, Python 3.14). Không dùng Google Flow/ComfyUI — thay vào đó dùng **Manim Community v0.22.1** cho animation toán học, **edge-tts** cho giọng đọc Việt Nam (vi-VN-NamMinhNeural / vi-VN-HoaiMyNeural), **FFmpeg** cho dựng.

## Cấu trúc repo (sau khi restructure)

```text
Script/
├── AGENTS.md                    # Ràng buộc trung thực, quy trình Flow, quy tắc lưu tệp
├── README.md                    # File này
├── config/                      # Cấu hình dùng chung
├── docs/                        # Tài liệu kỹ thuật
├── flow_gen/                    # Module Flow mới (độc lập, chưa nghiệm thu)
├── projects/                    # TẤT CẢ sản phẩm tập nằm ở đây (được .gitignore)
│   ├── visual-math-ai/          # Episode 1: Gradient Descent (HOÀN THÀNH)
│   │   ├── final/final.mp4      # Video xuất cuối (91.77s, 1920x1080, 7.3MB)
│   │   ├── manim_scenes/        # 7 scene classes + animations.py
│   │   ├── scripts/             # Kịch bản 7 cảnh
│   │   ├── voice/               # 7 file voice edge-tts
│   │   └── renders/             # 7 file MP4 Manim render
│   └── tap-02-mind-games/       # Episode 2: Mind Games (ĐANG LÀM)
│       ├── manim_scenes/        # 7 scene classes + animations.py
│       ├── scripts/             # Kịch bản 7 cảnh
│       ├── renders/             # 7 file MP4 Manim render (đã copy)
│       ├── voice/               # 7 file voice (đang tạo)
│       └── final/               # final.mp4 (chưa có)
├── run.py                       # CLI chính (cũ, cho pipeline Flow)
├── requirements.txt             # Dependencies đầy đủ
└── requirements-local.txt       # Dependencies cho Studio cục bộ
```

## Các tập đã làm / đang làm

| Tập | Chủ đề | Trạng thái | Video cuối |
|-----|--------|------------|------------|
| 1 | Gradient Descent (Đạo hàm & Gradient Descent) | ✅ Hoàn thành | `projects/visual-math-ai/final/final.mp4` (91.77s) |
| 2 | Mind Games — Cờ Vây/Vua/Tướng + AI (Minimax → AlphaZero) | ✅ Hoàn thành | `projects/tap-02-mind-games/final/final.mp4` (134s, 2:14) |

## Môi trường & Cài đặt

```powershell
git clone https://github.com/HHV01/flow-video.git
cd flow-video
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
# Cần MiKTeX trong PATH: C:\Users\VNTT\AppData\Local\Programs\MiKTeX\miktex\bin\x64
# Cần FFmpeg trong PATH
.\.venv\Scripts\python.exe run.py doctor --json
```

## Chạy Episode 1 (đã xong, tham khảo)

```powershell
$env:PATH += ";C:\Users\VNTT\AppData\Local\Programs\MiKTeX\miktex\bin\x64"
# Render từng scene (đã xong, output ở media/videos/scene_template/1080p30/)
# Copy sang projects/visual-math-ai/renders/
# Tạo voice: python projects/visual-math-ai/pipeline/generate_voices.py
# Ghép voice+video: python projects/visual-math-ai/pipeline/merge_voice_video.py
# Concat: python projects/visual-math-ai/pipeline/concat_final.py
```

## Chạy Episode 2 (HOÀN THÀNH)

```powershell
$env:PATH += ";C:\Users\VNTT\AppData\Local\Programs\MiKTeX\miktex\bin\x64"
# 1. Render 7 scene Manim (ĐÃ XONG)
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene01_Intro
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene02_GameTheory
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene03_Minimax
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene04_Go
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene05_MCTS
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene06_AlphaZero
manim -pql "projects\tap-02-mind-games\manim_scenes\scene_template.py" Scene07_Outro

# 2. Copy MP4 từ media/videos/scene_template/1080p30/ → projects/tap-02-mind-games/renders/ (ĐÃ XONG)

# 3. Tạo voice 7 cảnh (ĐÃ XONG)
python projects/tap-02-mind-games/pipeline/generate_voices.py

# 4. Ghép voice+video từng cảnh (ĐÃ XONG)
python projects/tap-02-mind-games/pipeline/merge_voice_video.py

# 5. Concat 7 đoạn → final.mp4 (ĐÃ XONG)
python projects/tap-02-mind-games/pipeline/concat_final.py

# Video cuối: projects/tap-02-mind-games/final/final.mp4 (134s, 1920x1080, 6.07 MB)
```

## Tham sốovisual thống nhất (Series)

- **Background**: `#0F0F1A` (Dark navy)
- **MAX / Policy / Progress**: `#00D4FF` (Cyan)
- **MIN / Value / Prune**: `#FF6B6B` (Red)
- **Highlight / Alpha-Beta cut / UCT**: `#FFD93D` (Gold)
- **Neural / Network**: `#AA66FF` (Purple)
- **MCTS / Search**: `#00FF88` (Green)
- **Text**: `#FFFFFF` / `#CCCCCC`
- **Font**: Sans cho text, Monospace cho công thức/code
- **Không dùng LaTeX** — toàn bộ công thức dùng `Text(font="Monospace")`

## Pipeline cũ (Flow/ComfyUI) — vẫn giữ cho tham khảo

Xem phần dưới đây nếu cần chạy pipeline cũ (nhân vật stick-orange, nền giấy kem, Google Flow):

## Cài đặt trên Windows

Mở PowerShell trong thư mục repo. Cần Python tương thích với các thư viện sẽ dùng; lệnh dưới dùng Python 3.12. Giữ môi trường đang hoạt động nếu đã có.

```powershell
git clone https://github.com/HHV01/Script.git
cd Script
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-local.txt
.\.venv\Scripts\python.exe run.py doctor --json
.\.venv\Scripts\python.exe run.py studio
```

Mở [giao diện xưởng](http://127.0.0.1:8787). `requirements-local.txt` chỉ cài thư viện cho giao diện cục bộ, không gồm toàn bộ công cụ tạo nội dung. Có thể nhấp đúp `START.cmd` để mở menu; menu không tự cài thư viện và không tự đăng video.

Khi cần sản xuất, cài thêm trong cùng môi trường:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m playwright install chromium
```

- **LLM:** provider và model theo `src/pipeline/llm.py`, `config/settings.yaml`; cấu hình key tương ứng trong `.env`. Cấu hình mặc định dùng OpenCode, không phải tài khoản ChatGPT.
- **Voice:** mặc định VieNeu `v3turbo`, giọng Hải Đăng. Lần đầu có thể tải model; tốc độ phụ thuộc máy. Chế độ audio thủ công cần thêm `faster-whisper` để căn lời đọc.
- **Media:** cần FFmpeg và ffprobe trong PATH hoặc `tools/ffmpeg/bin/`.
- **Flow:** cần tài khoản truy cập Google Flow, Playwright và phiên đăng nhập trong profile riêng.

Nếu thiếu thư viện hoặc browser, chạy `run.py doctor --fix` để cài phần thiếu bằng pip/Playwright. Lệnh này không sửa `.env`, không tạo profile, không mở browser và không đụng vào `projects/`; FFmpeg vẫn phải cài tay.

Chỉ tạo `.env` từ [.env.example](.env.example) nếu chưa có; không ghi đè key đang dùng. `YOUTUBE_API_KEY` dùng cho nghiên cứu dữ liệu công khai; quyền Analytics/upload dùng OAuth riêng. `doctor` kiểm tra môi trường cục bộ, không xác minh đăng nhập, quota hoặc quyền truy cập provider.

## Tạo và lưu một tập

Bản Git chỉ chứa mã nguồn, cấu hình, tài liệu và template. Các tập thực tế trong `projects/` đang được `.gitignore` loại trừ, nên clone repo không mang theo ảnh, voice hay video đã làm trên máy khác.

Ví dụ tạo tập mới, đổi số và tên để không trùng tập hiện có:

```powershell
.\.venv\Scripts\python.exe run.py new tap-08-ten-chu-de
.\.venv\Scripts\python.exe run.py doctor tap-08-ten-chu-de --json
```

Lệnh `new` sao chép template. Sửa `project.yaml` để điền chủ đề, đối tượng, thời lượng mục tiêu, nguồn và URL Flow; thêm `README.md` ghi bản hiện hành, trạng thái thực và việc còn thiếu. Mỗi tập có một thư mục chính:

```text
projects/tap-08-ten-chu-de/
  project.yaml
  README.md
  hinh/       # ảnh, prompt, hồ sơ gửi Flow
  video/      # voice, mốc giọng, phụ đề, clip và bản xuất
  kich-ban/   # nguồn, kịch bản, phân cảnh, phiếu và metadata
```

Không tạo bản song song ngoài repo. Một số tập cũ còn bố cục phẳng; mã có hỗ trợ đọc đường dẫn cũ, không tự di chuyển chúng khi chưa kiểm phụ thuộc.

## Chạy từng bước

Các lệnh sau là ví dụ thao tác, không phải chứng nhận các cổng đầu vào đã đạt:

```powershell
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only script
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only review
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only voice
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only scenes
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only prompts
```

Kiểm nguồn và nội dung văn bản trước khi thu; nghe voice và đối chiếu phân cảnh trước khi tạo ảnh. Model review, ASR và mốc từ không thay thế kiểm tra nghe/xem thực tế. Công cụ tạo và ghép voice không tự cung cấp khả năng nghe âm thanh cho assistant đang điều khiển repo.

`--only` giới hạn một bước; `--from` chạy bước đó và các bước sau. `run` không có hai tùy chọn này sẽ chạy cả luồng. `--force` có thể ghi đè kết quả hoặc gọi dịch vụ có phí; không dùng để thử trạng thái.

## Google Flow: một ảnh mỗi lần gửi

Luồng mặc định dùng **Playwright + `.flow-profile`**, không yêu cầu extension hoặc CDP. Thực hiện lần lượt:

```powershell
.\.venv\Scripts\python.exe run.py flow tap-08-ten-chu-de --action open --timeout 60
.\.venv\Scripts\python.exe run.py flow tap-08-ten-chu-de --action check --timeout 60
.\.venv\Scripts\python.exe run.py flow tap-08-ten-chu-de --action generate-one --scene 1 --timeout 60
```

Trong cửa sổ `open`, đăng nhập và mở đúng project Flow; quay lại terminal nhấn Enter để lưu URL/đóng helper. Kiểm tra `flow_url` trước khi tiếp tục. Chrome thường đăng nhập sẵn không có nghĩa profile này đã đăng nhập.

`open` và `check` không gửi tạo ảnh. `generate-one` có thể tiêu credit và yêu cầu cổng kịch bản/phân cảnh hợp lệ. Trước mỗi submit, công cụ phải chọn và xác nhận **x1 trong mục tạo hình ảnh**, lưu cài đặt; không xác nhận được thì dừng. Giữ nguyên số cảnh cần để phủ nhịp video, không giảm ảnh để tiết kiệm lượt.

Trước khi tạo ảnh, có thể rà cảnh gần trùng lời đọc:

```powershell
.\.venv\Scripts\python.exe run.py dedupe projects\tap-08-ten-chu-de\scenes.json --threshold 0.85
```

Lệnh này **chỉ báo cáo**, không tự xoá hay sửa cảnh; cắt cảnh là quyết định biên tập của chủ repo.

Chỉ một worker dùng profile tại một thời điểm. Giữ ảnh và hồ sơ `flow-attempts` khi tiếp tục; nếu submit chưa rõ kết quả, đối chiếu gallery trước khi gửi lại. Không xóa profile/lock hoặc dùng `--force` để ép chạy. Xem [hướng dẫn Flow](docs/FLOW.md).

## Chuyển động, dựng và xuất bản

Ưu tiên hiện hành là animate từ đúng ảnh cảnh đã tạo. Adapter ComfyUI/SVD là thử nghiệm riêng, cần cài worker/model; không nằm trong cài đặt cơ bản và không tự chạy thành công chỉ bằng lệnh `render`. Mẫu SVD đầu tiên bị đánh giá chưa đạt do biến dạng mặt/tay. Xem [image-to-video](docs/IMAGE-TO-VIDEO.md).

Template bật `render.require_object_motion: true`, nên renderer chặn việc dùng ảnh tĩnh làm phương án thay thế khi thiếu chuyển động phù hợp. Phần dựng theo lớp là prototype khác; xem [giới hạn và điều kiện dùng](docs/LAYER-MOTION.md). Cần chuẩn bị đầu vào chuyển động hợp lệ và kiểm nội dung trước khi dựng.

Với cảnh không có clip chuyển động thật, có thể tạo nhịp zoom chậm/lia nhẹ và chuyển cảnh mờ từ chính ảnh đã tạo:

```powershell
.\.venv\Scripts\python.exe run.py motion projects\tap-08-ten-chu-de\hinh\canh --out projects\tap-08-ten-chu-de\video\nhip-can.mp4 --duration 6 --fade 0.6
```

Đây là **nhịp dựng, không phải animation**: ảnh gốc không được vẽ lại. Không ghi nhận các khung này là "đã có chuyển động" khi kiểm duyệt.

```powershell
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only render
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only publish
.\.venv\Scripts\python.exe run.py run tap-08-ten-chu-de --only qc
```

`publish` chuẩn bị tiêu đề, mô tả và tag. **Lệnh sản xuất mặc định không upload**, kể cả cấu hình auto-upload cũ. Chỉ thêm `--upload` khi đã có yêu cầu đăng rõ ràng, OAuth đúng kênh và đủ các cổng kiểm duyệt. Kiểm tra hồ sơ upload nếu kết quả chưa rõ để tránh đăng trùng.

FFprobe, kiểm thử phần mềm và tệp xuất tồn tại chỉ chứng minh phần kỹ thuật tương ứng; không chứng minh giọng đọc, hình ảnh hoặc nội dung hấp dẫn. Không hứa lượt xem/đăng ký.

## Tài liệu và kiểm thử

- [Quy trình sản xuất, kiểm duyệt](HUONG-DAN.md)
- [AI tiếp quản repo](docs/AI-START-HERE.md)
- [Quy tắc trung thực và lưu tệp](AGENTS.md)

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Một số bài kiểm thử cần FFmpeg, trình duyệt hoặc kết nối server cục bộ. Kết quả test không chứng nhận nội dung của từng tập.

Không commit/chia sẻ `.env`, token OAuth hoặc `.flow-profile`. Manager mặc định tắt; mở giao diện không đồng nghĩa đã có worker hoặc lịch tự vận hành.
