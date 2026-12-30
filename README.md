<div align="center">

# STADIUA 2D: Pitch Masters

**Game bóng đá arcade 2.5D 5v5 đồ họa pixel-art, có xếp chiến thuật, bộ kỹ năng riêng cho cầu thủ và cốt truyện học đường.**

[![Latest Release](https://img.shields.io/github/v/release/hizeng-quan/stadiua2d-releases?label=Phi%C3%AAn%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t&color=0ea5e9)](https://github.com/hizeng-quan/stadiua2d-releases/releases/latest)
[![Platform](https://img.shields.io/badge/N%E1%BB%81n%20t%E1%BA%A3ng-Windows%20x64-2563eb)](#hướng-dẫn-tải-và-cài-đặt)
[![Engine](https://img.shields.io/badge/Engine-Unity%206-111827)](#cấu-hình-yêu-cầu)

<br />

<img width="1920" height="1080" alt="STADIUA 2D: Pitch Masters Banner" src="https://github.com/user-attachments/assets/6b8321e6-1fe7-4e37-845d-e448ff93161e" />

<br />

[Tải bản mới nhất](https://github.com/hizeng-quan/stadiua2d-releases/releases/latest) · [Hướng dẫn cài đặt](#hướng-dẫn-tải-và-cài-đặt) · [Điều khiển](#điều-khiển-cơ-bản) · [Báo lỗi](https://github.com/hizeng-quan/stadiua2d-releases/issues)

</div>

---

## Giới thiệu

**STADIUA 2D: Pitch Masters** là game bóng đá 5v5 (1 thủ môn và 4 cầu thủ) góc nhìn 2.5D, đồ họa pixel-art. Lối chơi đi theo hướng arcade (chuyền sệt, chuyền bổng, cứa lòng, căng ngang, đánh đầu, bắt vô-lê, chọc khe, qua người), đi kèm phần xây đội hình, chọn Playstyle và bộ kỹ năng chủ động/nội tại cho các cầu thủ bậc cao.

---

## Tính năng chính

<p align="center">
<img width="1920" height="1080" alt="STADIUA 2D: Lối chơi cốt lõi & Tính năng" src="https://github.com/user-attachments/assets/6e4ddb89-3f4a-4ecc-afde-7176a1050893" />
</p>

- **Lối chơi 5v5 2.5D:** bóng bay theo quỹ đạo 3 chiều có xoáy cứa lòng; hỗ trợ không chiến (đánh đầu, vô-lê, nửa nảy), các tình huống cố định (đá phạt có hàng rào, phạt góc, phạt đền, đá biên, phát bóng lên) và phát lại highlight nhiều góc quay.
- **Chiến thuật và AI 3 tuyến:** xếp đội hình trên lưới chiến thuật, chỉnh Pressing, Cự ly, Nhịp độ; đổi chiến thuật và thay người ngay trong trận.
- **Cốt truyện và rèn luyện:** đi theo hành trình đội bóng sinh viên qua các màn cốt truyện có hoạt cảnh và hội thoại, cùng các bài tập kỹ thuật từ cơ bản đến nâng cao và phòng Đá Luyện Tập Tự Do.
- **Cầu thủ, kỹ năng và Đột Phá:** 15 bậc hạng (`D-` đến `S+`), 20 Playstyle, nâng cấp chỉ số theo giới hạn, Đột Phá (`+1` đến `+5`), kèm kỹ năng Chủ động, Nội tại và Chí Mạng cho cầu thủ từ bậc `S-` trở lên.
- **Chiêu mộ, tùy biến và hoạt động hằng ngày:** chiêu mộ cầu thủ (có bảo hiểm Pity và Wishlist), kho mảnh, cửa hàng ngoại hình/sân đấu, điểm danh 7 ngày, nhiệm vụ ngày/tuần, hòm thư và đổi Giftcode.
- **Tự cập nhật (Auto-Updater):** kiểm tra bản mới từ GitHub Releases ngay trong game, đối chiếu mã băm tệp tải và giữ nguyên dữ liệu lưu.

---

## Hướng dẫn tải và cài đặt

### Bước 1: Tải bản mới nhất
1. Mở trang **[Releases mới nhất](https://github.com/hizeng-quan/stadiua2d-releases/releases/latest)**.
2. Trong mục **Assets**, tải tệp nén có tên dạng:
   ```text
   STADIUA_2D_vX.Y.Z_win64.zip
   ```
   *(Không cần tải `latest.json` hay `Source code`; `latest.json` dành cho trình tự cập nhật trong game.)*

### Bước 2: Giải nén
- Giải nén toàn bộ tệp `.zip` ra một thư mục riêng (ví dụ: `D:\Games\STADIUA 2D\`).
- **Lưu ý:** Không chạy `STADIUA 2D.exe` trực tiếp từ bên trong cửa sổ nén `.zip`, và nên tránh đặt thư mục game trong `C:\Program Files\` để trình cập nhật có quyền ghi tệp.

### Bước 3: Mở game
- Chạy **`STADIUA 2D.exe`**.
- **Nếu Windows SmartScreen hiện cảnh báo *"Windows protected your PC"*:** do game chưa ký chứng chỉ số thương mại, bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)**.

---

## Cập nhật tự động (Auto-Updater)

Từ bản `v1.9.0`, game có sẵn **Auto-Updater**:
- Mỗi lần mở game (hoặc khi bấm **Cài Đặt → Kiểm Tra Cập Nhật**), game sẽ kiểm tra bản mới nhất từ kho này.
- Nếu có bản mới, bấm **Cập Nhật Ngay** để game tự tải, kiểm tra mã băm **SHA-256**, chép tệp mới và khởi động lại.
- Thư mục lưu cục bộ **`SaveData/`** được giữ nguyên sau mỗi lần cập nhật.

---

## Điều khiển cơ bản

Game có **2 chế độ điều khiển**, đổi nhanh bằng phím **`V`** hoặc chỉnh lại từng phím trong **Cài Đặt**:

| Hành động | Chuột + phím (mặc định) | Thuần phím (`J/K`) |
| :--- | :--- | :--- |
| **Di chuyển** | `W` `A` `S` `D` | `W` `A` `S` `D` |
| **Chạy nhanh (Sprint)** | `Left Shift` | `Left Shift` |
| **Chuyền sệt / Chuyền bổng (giữ)** | `Chuột Phải (RMB)` | `K` |
| **Sút thường / Sút lốp (giữ / kết hợp)** | `Chuột Trái (LMB)` | `J` |
| **Cứa lòng xoáy Trái / Phải** | `Q` / `E` | `Q` / `E` |
| **Qua người / Tắc bóng / Đổi cầu thủ** | `Space` | `Space` |
| **Kèm người (Jockey)** | `Left Ctrl` | `Left Ctrl` |
| **Gọi thủ môn băng ra** | Nháy đúp `2× Left Ctrl` | Nháy đúp `2× Left Ctrl` |
| **Kích hoạt kỹ năng Active (`GK` và `4` cầu thủ)** | `1` `2` `3` `4` `5` | `1` `2` `3` `4` `5` |
| **Kích hoạt Ultimate (`S+`)** | `Shift + 1..5` | `Shift + 1..5` |
| **Đổi góc Camera / Tạm dừng** | `C` / `Esc` | `C` / `Esc` |

> Hướng dẫn chi tiết về cơ chế, chỉ số, Playstyle và Bộ Sưu Tầm Cầu Thủ có sẵn trong mục **Cẩm Nang** ở Menu chính.

---

## Cấu hình yêu cầu

| Hạng mục | Tối thiểu | Đề nghị |
| :--- | :--- | :--- |
| **Hệ điều hành** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | Intel Core i3 / AMD Ryzen 3 trở lên | Intel Core i5 / AMD Ryzen 5 trở lên |
| **RAM** | 4 GB | 8 GB |
| **GPU** | Hỗ trợ DirectX 11 | Hỗ trợ DirectX 11 |
| **Dung lượng trống** | ~500 MB | 1 GB |

---

## Dữ liệu lưu và sao lưu

- Tiến độ cục bộ của bản `.exe` nằm ngay trong thư mục game tại:
  ```text
  <Thư mục game>/SaveData/Saves/
  ```
- Khi chuyển máy hoặc cài thủ công sang thư mục khác, chép nguyên thư mục `SaveData/` sang thư mục game mới.
- Game cũng hỗ trợ đồng bộ tài khoản (Cloud Save) ngay tại màn hình đăng nhập.

---

## Báo lỗi và góp ý

Nếu bạn muốn đề xuất ý tưởng hay gặp lỗi khi tải, cập nhật hoặc chơi game, bạn có thể vào đường link **[Google Form](https://docs.google.com/forms/d/e/1FAIpQLSest98BH62ofPiZZbZ3Vw9-Pz9edR-ENDRnPUJqLSl0FU-gsg/viewform?usp=dialog)** này hoặc mở một **[Issue mới](https://github.com/hizeng-quan/stadiua2d-releases/issues/new)** kèm:
1. **Phiên bản game** (xem ở góc màn hình Menu chính hoặc trong *Cài Đặt*).
2. **Chế độ đang gặp lỗi** (Cốt Truyện, Đấu Nhanh, Luyện Tập, Chiêu Mộ, v.v.).
3. **Cách tái hiện ngắn gọn** và ảnh chụp màn hình hoặc video (nếu có).

---

<div align="center">
Cảm ơn bạn đã chơi thử <strong>STADIUA 2D: Pitch Masters</strong>.
</div>
