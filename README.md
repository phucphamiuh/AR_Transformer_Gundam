# AR Transformer Gundam

Dự án game chiến thuật hành động 3D theo lượt (**Turn-Based Mecha Combat + Deep Learning AI + Online Co-op / PvP + Cloud Backend**) phát triển trên **Unity 6 (`6000.5.8f1`)**, **FastAPI**, **PostgreSQL 16**, **Docker** và **Unity AI Inference (Sentis)**.

---

## Mục lục

1. [Tổng quan & Tính năng chính](#1-tổng-quan--tính-năng-chính)
2. [Kiến trúc hệ thống & Công nghệ](#2-kiến-trúc-hệ-thống--công-nghệ)
3. [Cấu trúc thư mục dự án](#3-cấu-trúc-thư-mục-dự-án)
4. [Yêu cầu môi trường](#4-yêu-cầu-môi-trường)
5. [Hướng dẫn cài đặt & chạy dự án](#5-hướng-dẫn-cài-đặt--chạy-dự-án)
6. [Hướng dẫn xuất bản ứng dụng Windows (.exe)](#6-hướng-dẫn-xuất-bản-ứng-dụng-windows-exe)
7. [Web Console quản trị Cloud](#7-web-console-quản-trị-cloud)
8. [Bảng phím tắt trong game](#8-bảng-phím-tắt-trong-game)

---

## 1. Tổng quan & Tính năng chính

### Hệ thống Tài khoản & Sảnh chính Hangar 3D (`HomeLobby.unity`)
- **Đăng ký / Đăng nhập Cloud:** Xác thực qua REST API (`PBKDF2` + `Bearer Token`), giới hạn 1 phiên đăng nhập đồng thời trên 1 tài khoản, hỗ trợ chọn máy chủ (`S1`, `S2`, `S3`) và đồng bộ tiến trình người chơi theo thời gian thực qua WebSocket.
- **Hướng dẫn tân thủ (Onboarding Tutorial):** Tự động dẫn dắt người chơi mới từ Sảnh chính vào trận tập huấn đầu tiên.
- **3 Gundam điều khiển chính:**
  - **Unicorn Gundam** (`RX-0 / Psycho Frame`) — Công thủ toàn diện.
  - **Strike Rouge Ootori** (`MBF-02`) — Đột kích tầm xa.
  - **Extreme Gundam** (`EXA / Eclipse`) — Xung kích lăng kính.
- **Quản lý đội hình & nâng cấp:** Đổi Gundam trực tiếp trên bệ bảo trì 3D, cộng điểm chỉ số (`HP`, `Tấn Công`, `Phòng Thủ`, `Tốc Độ`), nâng cấp cấp độ, quản lý Mô-đun vũ khí, Ngoại hình, Kho đồ, Cửa hàng và Hồ sơ Chỉ huy.

### Hệ thống 6 Bản đồ Chiến trường 3D
1. `StreetCity` — Khu phố đô thị (`StreetCity_Battle.unity`)
2. `Warehouse` — Nhà kho công nghiệp (`Warehouse_Battle.unity`)
3. `Desert` — Sa mạc hoang dã (`Desert_Battle.unity`)
4. `SunkenHarbor` — Bến cảng chìm (`SunkenHarbor_Battle.unity`)
5. `Volcano` — Miệng núi lửa (`Volcano_Battle.unity`)
6. `OrbitalFrontier` — Vành đai quỹ đạo (`OrbitalFrontier_Battle.unity`)

### Các chế độ chiến đấu
- **Cốt truyện (Story) & Tập luyện (Training):** Vượt ải theo chương, luyện kỹ năng tự do trên toàn bộ 6 bản đồ.
- **Thử thách (Challenge `CH-1` → `CH-6`) & Boss Cuối:**
  - Chinh phục 6 tầng thử thách tăng dần độ khó; tầng 6 đối đầu **Trùm cuối Full Giáp Unicorn (Cấp 30)**.
  - **Lãnh địa vũ điệu (Factory Audition Domain):** Khi Boss xuống ≤ 50% HP, trận đấu chuyển cảnh mượt sang sân khấu `FactoryAuditionDomain.unity` để chơi minigame nhịp điệu Audition 100 BPM — vượt qua sẽ gây sát thương phá giáp cực lớn lên Boss.
- **Online Co-op (2–4 người):** Tạo/vào phòng bằng mã phòng, đồng bộ HP/Giáp Boss và lượt đánh theo thời gian thực, đồng bộ minigame Audition giữa các thành viên còn sống, hỗ trợ theo dõi đồng đội khi tử trận và bỏ phiếu chơi lại tổ đội.
- **Online PvP 1v1:** Chọn tự do cả 6 bản đồ, đấu theo lượt đồng bộ hai máy, tự động xử thắng/thua và đưa cả hai về Sảnh chính khi có người thoát trận.

### AI Học sâu chạy trực tiếp trên Client (Unity Sentis ONNX)
| Mô hình ONNX | Dung lượng | Vai trò |
|---|---:|---|
| `GundamSkillAdvisor.onnx` | 424.6 KB | AI gợi ý đòn đánh chiến thuật cho người chơi kèm xác suất thắng & sát thương ước tính |
| `GundamBotPolicy.onnx` | 247.6 KB | AI phe địch huấn luyện theo PPO + GRU |
| `GundamAlphaZeroNet.onnx` | 310.3 KB | AI phe địch kiến trúc AlphaZero + MCTS (chuyển đổi trực tiếp trong panel `[F3]`) |

---

## 2. Kiến trúc hệ thống & Công nghệ

| Tầng | Công nghệ & Phiên bản |
|---|---|
| **Game Engine** | Unity `6000.5.8f1` (Unity 6) |
| **Đồ họa** | Universal Render Pipeline (`URP 17.5.0`), HDR, MSAA 4x, Cascade Shadows |
| **Input & XR/AR** | Unity Input System `1.20.0`, AR Foundation `6.5.0`, ARCore `6.5.0`, ARKit `6.5.0`, XR Interaction Toolkit `3.5.1` |
| **AI Inference** | Unity AI Inference / Sentis `2.6.1`, glTFast `6.20.0` |
| **Backend API** | FastAPI `0.115.6`, Uvicorn `0.32.1`, Pydantic `2.10.3`, WebSocket Realtime |
| **Cơ sở dữ liệu** | PostgreSQL 16 (`psycopg[binary,pool] 3.2.3`) |
| **Triển khai** | Docker / Docker Compose (Local) & Render Cloud (`https://gundam-cloud-api.onrender.com`) |

---

## 3. Cấu trúc thư mục dự án

```text
AR_Transformer_Gundam/
├── Assets/
│   ├── Game/
│   │   ├── Core/                  # Cài đặt hệ thống, đa ngôn ngữ (VI/EN), Pause Overlay
│   │   ├── Features/
│   │   │   ├── Administration/    # Bảng quản trị F8, BattleDebugSession, quyền Admin
│   │   │   ├── AR/                # Tích hợp AR Foundation
│   │   │   ├── Challenge/         # Hệ thống thử thách CH-1..CH-6 & Boss
│   │   │   ├── Characters/        # Hồ sơ & kỹ năng Gundam
│   │   │   ├── Combat/            # Hệ thống chiến đấu & hiệu ứng
│   │   │   ├── MainMenu/          # Sảnh chính Hangar 3D, Đăng nhập, Đổi Gundam, Shop, Kho đồ, Online Sync
│   │   │   ├── Story/             # Cốt truyện, StoryArenaHost, HUD chiến đấu
│   │   │   └── World/
│   │   │       ├── BossDomain/    # Sân khấu FactoryAuditionDomain & minigame nhịp điệu
│   │   │       ├── CampaignSystem/# Bản đồ chiến dịch 6 map
│   │   │       ├── Environments/  # 6 môi trường chiến đấu 3D
│   │   │       └── TurnBasedBattle/
│   │   │           └── AI/        # 3 mô hình ONNX (SkillAdvisor, PPO+GRU, AlphaZero+MCTS)
│   │   └── Scenes/
│   │       ├── HomeLobby.unity    # Scene khởi động chính (Đăng nhập + Sảnh Hangar 3D)
│   │       ├── Story/             # Các scene cốt truyện
│   │       └── Challenge/         # Các scene thử thách
│   ├── Models/                    # Các mô hình Gundam 3D
│   └── Settings/                  # Cấu hình URP (PC & Mobile)
├── Backend/
│   ├── app/
│   │   ├── main.py                # FastAPI REST + WebSocket (Rooms, PvP, Co-op, Audition, Admin)
│   │   ├── auth.py                # Đăng ký, đăng nhập, quản lý phiên & token
│   │   ├── db.py                  # Kết nối PostgreSQL Pool & khởi tạo schema
│   │   ├── administration.py      # Lệnh quản trị & cấp quyền Admin
│   │   ├── progression.py         # Logic tiến trình người chơi
│   │   └── static/index.html      # Cloud Admin Web Console
│   ├── Dockerfile                 # Đóng gói container Backend
│   ├── docker-compose.yml         # Chạy trọn bộ PostgreSQL + FastAPI API
│   ├── .env.example               # Mẫu biến môi trường
│   └── requirements.txt           # Thư viện Python Backend
├── Packages/                      # Unity Package Manager manifest & lock
├── ProjectSettings/               # Cấu hình Unity Build Settings, Graphics, Input
└── README.md                      # Tài liệu hướng dẫn dự án
```

---

## 4. Yêu cầu môi trường

- **Hệ điều hành:** Windows 10 / 11 (64-bit)
- **Unity:** Unity Hub + Unity Editor **`6000.5.8f1`** (khuyến nghị cài kèm `Windows Build Support (IL2CPP)` nếu build `.exe`, hoặc `Android Build Support` nếu build APK)
- **Git & Git LFS:** Bắt buộc cài **Git LFS** để tải đầy đủ asset 3D, texture, âm thanh và mô hình `.onnx`
- **Backend (tùy chọn nếu tự chạy server cục bộ):**
  - Cách 1 (Khuyến nghị): **Docker Desktop**
  - Cách 2: **Python 3.11+** và **PostgreSQL 16**

---

## 5. Hướng dẫn cài đặt & chạy dự án

### Bước 1: Clone mã nguồn (có Git LFS)

```bash
git lfs install
git clone https://github.com/phucphamiuh/AR_Transformer_Gundam.git
cd AR_Transformer_Gundam
git lfs pull
```

### Bước 2: Mở và chạy Game trong Unity Editor

1. Mở **Unity Hub** → chọn **Add → Add project from disk** → trỏ tới thư mục `AR_Transformer_Gundam`.
2. Chọn đúng phiên bản Unity **`6000.5.8f1`** và mở dự án (lần đầu Unity sẽ mất vài phút để import package & asset).
3. Trong cửa sổ **Project**, mở scene khởi động:
   ```text
   Assets/Game/Scenes/HomeLobby.unity
   ```
4. Bấm nút **Play (▶)** trên Unity Editor:
   - Mặc định game tự kết nối tới Cloud Backend đang chạy sẵn tại `https://gundam-cloud-api.onrender.com` (khai báo trong `CloudSyncClient.cs`).
   - Có thể đăng ký tài khoản mới trực tiếp trên màn hình Đăng nhập và bắt đầu chơi ngay.

### Bước 3: Tự chạy Backend cục bộ (Tùy chọn)

#### Cách A: Chạy bằng Docker Compose (khuyên dùng)

```bash
cd Backend
cp .env.example .env
```

Mở file `Backend/.env` và điền 2 khóa bí mật bất kỳ cho `GUNDAM_AUTH_SECRET` và `GUNDAM_ADMIN_KEY`, sau đó chạy:

```bash
docker compose up -d --build
```

Kiểm tra server hoạt động tại:
- Health check: `http://localhost:8000/health`
- Swagger API Docs: `http://localhost:8000/docs`
- Web Admin Console: `http://localhost:8000/`

#### Cách B: Chạy trực tiếp bằng Python (không dùng Docker)

```bash
cd Backend
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Thiết lập biến môi trường (`DATABASE_URL`, `GUNDAM_AUTH_SECRET`, `GUNDAM_ADMIN_KEY`) rồi chạy:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

> **Lưu ý:** Để Unity trỏ về Backend cục bộ (`http://127.0.0.1:8000`), bạn có thể đổi URL server trong phần Cài đặt / `CloudSyncClient.BaseUrl` trong game.

---

## 6. Hướng dẫn xuất bản ứng dụng Windows (`.exe`)

1. Trong Unity Editor, mở **File → Build Profiles** (hoặc `Ctrl + Shift + B`).
2. Chọn nền tảng **Windows** (Architecture: `x86_64`).
3. Kiểm tra **Scene List** đảm bảo đã tích chọn đầy đủ các scene (mặc định đã cấu hình sẵn trong `ProjectSettings/EditorBuildSettings.asset`), đặc biệt:
   - `Assets/Game/Scenes/HomeLobby.unity` (đứng đầu tiên — index `0`)
   - 6 scene môi trường chiến đấu (`StreetCity`, `Warehouse`, `Desert`, `SunkenHarbor`, `Volcano`, `OrbitalFrontier`)
   - `Assets/Game/Features/World/BossDomain/Scenes/FactoryAuditionDomain.unity` *(bắt buộc có để sân khấu Audition Boss hoạt động trong bản `.exe`)*
4. Kiểm tra chất lượng hình ảnh trong **Edit → Project Settings → Quality** (URP Asset bật `HDR`, `MSAA 4x`, `Shadows`).
5. Bấm **Build** → chọn thư mục xuất file (ví dụ `Builds/Windows/`) → đợi biên dịch xong và chạy file `.exe`.

---

## 7. Web Console quản trị Cloud

Truy cập trang gốc của Backend (ví dụ `https://gundam-cloud-api.onrender.com/` hoặc `http://localhost:8000/`):

1. Nhập giá trị `GUNDAM_ADMIN_KEY` vào ô **Admin key** ở góc trên bên phải → bấm **CONNECT ADMIN**.
2. Các chức năng quản trị trực tiếp trên trình duyệt:
   - **Cloud Player Profiles (Live Sync):** Xem danh sách người chơi, Credits, Crystals, F-Core, số phiên bản đồng bộ (`Ver`), trạng thái `LIVE`/`IDLE`, và bấm **XÓA** từng tài khoản hoặc **XÓA ACC THƯỜNG (GIỮ ADMIN)** / **XÓA TẤT CẢ ACC**.
   - **Online Rooms:** Theo dõi trực tiếp các phòng PvP 1v1 và Co-op 2–4 người đang hoạt động.
   - **Provision Admin Account:** Tạo mới hoặc nâng quyền tài khoản thành `Admin` và mở khóa nhanh toàn bộ 3 Gundam + 6 bản đồ (`CH-1`..`CH-6`).
   - **Live Remote Config:** Đẩy thông báo sự kiện, hệ số thưởng Credits và MOTD trực tiếp xuống mọi client mà không cần build lại game.

---

## 8. Bảng phím tắt trong game

| Phím | Chức năng |
|---|---|
| `ESC` / `P` | Mở hoặc đóng menu **Tạm dừng nhiệm vụ** trong trận |
| `H` | Ẩn / Hiện khung **AI Chiến thuật gợi ý đòn đánh** |
| `B` / `F3` | Mở bảng **AI HUD** (chuyển đổi AI địch PPO+GRU ↔ AlphaZero+MCTS) |
| `F4` | Bật / Tắt bảng thông số chi tiết **Telemetry AI** |
| `F8` | Mở bảng **Công cụ quản trị / Nhà phát triển** *(chỉ tài khoản Admin)* |
| `F9` | Kích hoạt nhanh màn **Audition Boss Domain** để demo *(chỉ tài khoản Admin)* |
| `M` | Bật / Tắt nhạc nền BGM trong trận |
| `Space` / `↑ ↓ ← →` | Điều khiển nhịp điệu trong **Lãnh địa vũ điệu (Audition)** |
