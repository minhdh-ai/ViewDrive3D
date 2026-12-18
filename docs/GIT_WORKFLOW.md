# Quy tắc làm việc với Git cho team (Bản dễ hiểu cho người mới)

Tài liệu này quy định cách dùng Git thống nhất để nhiều người cùng làm chung dự án (`ViewDrive3D`) mà **không bị ghi đè code của nhau** và **giảm tối đa xung đột (conflict)**.

---

## 1. Năm nguyên tắc vàng

1. **Không bao giờ code trực tiếp trên nhánh `main`**
   - `main` luôn là bản code sạch, chạy được.
   - Mọi thay đổi đều phải làm trên một **nhánh riêng (branch)**.
2. **Mỗi việc một nhánh riêng, đặt tên rõ ràng**
   - Không gom nhiều tính năng khác nhau vào chung 1 nhánh.
   - Cú pháp đặt tên: `<loai>/<ten-ngan-khong-dau>`
     - `feat/` — thêm tính năng mới (VD: `feat/hud-warning-color`)
     - `fix/` — sửa lỗi (VD: `fix/camera-rotation`)
     - `docs/` — sửa tài liệu (VD: `docs/update-readme`)
     - `chore/` — cấu hình, dọn dẹp (VD: `chore/update-gitignore`)
3. **Luôn kéo code mới nhất (`git pull`) trước khi làm việc**
   - Tránh tình trạng làm trên bản code cũ quá lâu dẫn đến xung đột lớn.
4. **Commit nhỏ, thường xuyên, ghi chú dễ hiểu**
   - Cú pháp gợi ý: `<loai>: <mo ta ngan>`
   - Ví dụ:
     - `feat: them canh bao khoang cach duoi 5m`
     - `fix: sua loi hien thi nhan khoang cach tren HUD`
     - `docs: them huong dan lam viec voi git`
5. **Chỉ đưa code vào `main` qua Pull Request (PR)**
   - Không tự ý `git push origin main` (trừ khi leader setup ban đầu).
   - Luôn có ít nhất 1 thành viên xem qua (review) trước khi bấm **Merge**.

---

## 2. Phân chia vùng code để tránh chồng chéo

Trong dự án `ViewDrive3D`, hai người **tránh sửa cùng 1 file cùng lúc**. Trước khi bắt đầu task, nhắn nhanh cho team biết mình đang sửa thư mục/file nào:

- `ViewDrive3D/` (file gốc) — `ViewDrive3DApp.swift`, `Info.plist`, `Assets.xcassets/`
- `ViewDrive3D/Capture/` — Thu camera, GPS, IMU
- `ViewDrive3D/AI/` — Model CoreML, nhận diện, chiếu 3D
- `ViewDrive3D/Scene3D/` — Dựng cảnh 3D RealityKit, model xe
- `ViewDrive3D/UI/` — Giao diện HUD, bản đồ MapKit
- `docs/` — Tài liệu hướng dẫn
- `scripts/` — Script hỗ trợ (Python, xuất model)
- Cấu hình root & CI — `project.yml`, `codemagic.yaml`, `.github/workflows/build-ios.yml`

> **Mẹo:** Nếu bắt buộc 2 người phải đụng chung 1 file, hãy thống nhất ai làm xong trước thì merge vào `main` trước, người còn lại kéo `main` về rồi mới sửa tiếp.

---

## 3. Quy trình 6 bước chuẩn mỗi ngày

### Bước 1: Về `main` và kéo code mới nhất của cả team
```powershell
git checkout main
git pull origin main
```

### Bước 2: Tạo nhánh riêng cho task của bạn
```powershell
git checkout -b feat/ten-task-cua-ban
```

### Bước 3: Code bình thường, kiểm tra các file đã sửa
```powershell
git status
```
*(Đảm bảo không lỡ commit file rác, file nặng như `.ipa`, `.pt`, `models/`, `build/`, `.venv/` — những file này đã được chặn trong `.gitignore`.)*

### Bước 4: Lưu lại thay đổi (Add + Commit)
```powershell
git add .
git commit -m "feat: mo ta ngan nhung gi da lam"
```

### Bước 5: Đẩy nhánh của bạn lên GitHub
```powershell
git push -u origin feat/ten-task-cua-ban
```

### Bước 6: Tạo Pull Request (PR) trên GitHub
1. Lên GitHub, bấm nút **Compare & pull request** vừa hiện ra.
2. Ghi ngắn gọn:
   - Làm gì?
   - Sửa những file nào?
   - Đã test chưa?
3. Nhờ 1 người khác xem qua (review).
4. Không có lỗi/conflict thì bấm **Merge pull request** và xóa nhánh cũ trên GitHub.

---

## 4. Làm sao cập nhật code mới từ `main` vào nhánh đang làm dở?

Khi bạn đang làm dở trên nhánh riêng mà đồng đội đã merge tính năng mới vào `main`:

```powershell
git fetch origin
git merge origin/main
```

- **Nếu không có conflict:** Git tự gộp xong, bạn tiếp tục code bình thường.
- **Nếu bị báo `CONFLICT`:**
  1. Mở file bị báo đỏ trong VS Code (sẽ thấy `<<<<<<<`, `=======`, `>>>>>>>`).
  2. Chọn giữ phần đúng (hoặc gộp cả hai) — có thể hỏi trực tiếp người sửa file đó nếu chưa chắc.
  3. Lưu file rồi chạy:
     ```powershell
     git add .
     git commit -m "chore: resolve merge conflict voi main"
     ```

---

## 5. Những điều tuyệt đối tránh (khi mới dùng Git)

- **KHÔNG** dùng `git push --force` lên `main` (có thể xóa sạch lịch sử làm việc của cả team).
- **KHÔNG** commit file mật khẩu, API key, token cá nhân, hoặc file model/build quá nặng.
- **KHÔNG** để 1 nhánh sống quá 3–5 ngày mà không kéo `main` về cập nhật.
- **KHÔNG** tự ý bấm xóa nhánh của người khác khi chưa hỏi.

---

## 6. Bảng lệnh tra cứu nhanh cho người mới

| Việc cần làm | Lệnh |
|---|---|
| Xem đang ở nhánh nào & file nào đã sửa | `git status` |
| Chuyển sang nhánh khác | `git checkout <ten-nhanh>` |
| Tạo nhánh mới từ nhánh hiện tại | `git checkout -b <ten-nhanh-moi>` |
| Kéo code mới nhất từ `main` | `git pull origin main` |
| Xem lịch sử commit gần nhất | `git log --oneline -n 10` |
| Bỏ thay đổi nháp ở 1 file chưa commit | `git restore <duong-dan-file>` |

---

## 7. Khi làm việc cá nhân (Solo) & Quy tắc duyệt Pull Request (PR)

Trên GitHub, bạn **không thể tự bấm nút "Approve"** trên chính PR do tài khoản của bạn tạo ra. Tùy số người trong dự án:

- **Khi làm 1 mình (hiện tại):**
  - Bạn **không cần** bật rule bắt buộc phải có người approve (`Require approvals`).
  - Bạn vẫn nên tạo PR, tự kiểm tra lại code (self-review) rồi tự bấm **Merge pull request**.
- **Khi có từ 2 người trở lên:**
  - Người tạo PR **không tự merge**, mà để **ít nhất 1 thành viên khác** (hoặc leader) xem qua và bấm **Approve** trước khi merge.

### Checklist tự review & duyệt PR (áp dụng cho cả Solo lẫn Team)
Chỉ bấm **Merge** khi đạt đủ các mục sau:
- [ ] **Đúng phạm vi:** PR chỉ giải quyết 1 việc duy nhất, không trộn lẫn sửa linh tinh.
- [ ] **Không có file rác / nhạy cảm:** Không dính mật khẩu, token, `.venv/`, `models/`, `build/`, `.ipa`, file tạm.
- [ ] **Không xung đột (conflict):** GitHub báo *Able to merge* (màu xanh).
- [ ] **Code đọc lại dễ hiểu:** Đã xem tab **Files changed**, không bỏ sót `print`/log test hoặc code comment nháp.
- [ ] **Build / CI pass (nếu có):** Workflow GitHub Actions không báo lỗi đỏ.
- [ ] **Đã kiểm tra thực tế:** Ghi ngắn trong mô tả PR bạn đã test những gì.

---

## 8. Quy trình Research (`docs/research/`) + GitHub Issues

1. **Ghi nhận nghiên cứu:** Thực hiện research thủ công và lưu kết quả vào `docs/research/001-ten-chu-de.md` (dựa trên `docs/research/TEMPLATE.md`, đánh số tăng dần).
2. **Phân tích & lập kế hoạch:** Lead phân tích và lập kế hoạch triển khai (có thể review chéo với Leader 2 trực tiếp trên tài liệu).
3. **Mở GitHub Issue khi chốt hướng làm:** Khi đã thống nhất hướng triển khai, mở GitHub Issue mới trỏ tới file tương ứng trong `docs/research/`.
4. **Giao Worker triển khai code:** Tạo nhánh mới và mở Pull Request (PR) ghi rõ `Closes #<số-issue>` để tự động liên kết và đóng Issue khi merge.

---

## 9. Quy tắc cập nhật `docs/timeline.html` (Bảng tiến độ trực quan)

- **Thời điểm cập nhật:** Chỉ cập nhật sau khi PR được duyệt và **Merge** vào `main`.
- **Cách viết:** Ngắn gọn bằng tiếng Việt dễ hiểu cho người quan sát, luôn kèm link PR tương ứng.
- **Phân công:** Do **Leader** giao **Worker** cập nhật (không tự ý chỉnh sửa trước khi PR được merge).