# Quy trình làm việc nhóm chuẩn (GitHub Flow)

## Cách đọc tài liệu này

| Ký hiệu | Ý nghĩa |
|---|---|
| ✅ **LUỒNG CHÍNH** | Bước nào cũng phải làm, theo đúng thứ tự |
| 🔸 **PHỤ / HIẾM GẶP** | Chỉ làm khi gặp đúng tình huống ghi ở dòng "Khi nào làm". Không gặp thì **bỏ qua**, đi tiếp bước kế |

## Thanh công cụ Git Graph (VS Code)

Từ trái sang phải: `Auto` (chọn nhánh hiển thị) → **◎ Go to Current** (nhảy về commit hiện tại) → **↓ Fetch** → **↓ Pull** → **↑ Push** → **⟳ Refresh**.

> 💡 Hai mũi tên xuống trông giống nhau: cái **thứ nhất là Fetch**, cái **thứ hai là Pull**. Rê chuột vào để xem tooltip cho chắc.

## Luồng chính (chỉ gồm các bước ✅)

```
Dev1:    1.1 Tạo nhánh → 1.2 Code/Commit/Push → 1.3 Tạo PR
                                                    ↓
Leader:  2.1 Review → 2.2 Approve + Merge → 2.3 Pull main về máy
                                                    ↓
Dev1:    1.5 Dọn nhánh feature
Dev2:    3.1 Kiểm tra máy → 3.3 Pull main
```

Các bước 🔸 (**1.4, 2.1b, 3.2, 3.4, 3.5**) chỉ chen vào khi có tình huống đặc biệt.

| Vai trò | Nhiệm vụ chính |
|---|---|
| 👨‍💻 **Dev1** | Tạo nhánh, code, push, tạo Pull Request |
| 👑 **Leader** | Review, approve, merge vào `main` |
| 🧑‍💻 **Dev2** | Lấy code mới từ `main`, dọn nhánh rác |

---

## 👨‍💻 Vai trò 1: Dev1 (Người nhận task & viết code)

**Nhiệm vụ:** Tạo nhánh riêng, code, test kỹ ở máy local, đẩy code lên GitHub và tạo Pull Request (PR) để xin duyệt.

### ✅ Bước 1.1: Cập nhật `main` mới nhất và tạo nhánh làm việc

**CLI:**

```powershell
git checkout main
git pull origin main
git checkout -b feature/ten-tinh-nang
```

**Giao diện (VS Code):** Góc trái dưới cùng, click tên nhánh `main` → **Create new branch...** → nhập `feature/ten-tinh-nang`.

> 🔸 *Tùy chọn:* muốn xem `main` có gì mới trước khi pull thì làm theo **bước 3.2**.

### ✅ Bước 1.2: Code, Commit và Push

> ⭐ **Khuyến nghị: dùng giao diện Source Control của VS Code** để chọn từng file và ghi message tương ứng, nhanh và trực quan hơn gõ CLI.

**Giao diện (VS Code) – cách khuyên dùng:**
1. Mở Source Control (`Ctrl+Shift+G`)
2. Bấm `+` **cạnh từng file** muốn đưa vào commit này (không bấm `+` ở cả nhóm *Changes*)
3. Nhập message theo quy ước (ví dụ `feat(auth): add login endpoint`) → bấm ✓ để commit
4. **Lặp lại bước 2-3** cho nhóm file tiếp theo với message khác, cho đến khi hết file cần commit
5. Cuối cùng bấm biểu tượng đám mây mũi tên lên (hoặc **Sync Changes**) để push **một lần** tất cả commit

> 💡 Muốn chọn từng đoạn code trong cùng một file: mở file diff, chọn dòng cần rồi stage phần đã chọn.

**CLI (tương đương, dùng khi cần):**

```powershell
git add src/auth/LoginController.java
git commit -m "feat(auth): add login endpoint"

git add README.md
git commit -m "docs(readme): update setup guide"

git push -u origin feature/ten-tinh-nang
```

> ⚠️ `git add .` sẽ stage **tất cả** file cùng lúc, chỉ dùng khi muốn gộp mọi thay đổi vào một commit.

**Lưu ý khi push:**
- Push **một lần** là tất cả commit trong nhánh lên GitHub. Một nhánh chỉ có **một PR** chứa đủ các commit.
- `-u` chỉ cần ở **lần push đầu tiên** của nhánh. Các lần sau chỉ cần `git push`.
- PR đã mở mà commit thêm rồi `git push` thì PR **tự cập nhật**, không cần tạo PR mới.
- Chỉ tạo PR mới khi làm việc khác: tạo nhánh mới từ `main` (bước 1.1).

### ✅ Bước 1.3: Tạo Pull Request (PR)

- **CLI:** Terminal in ra link `Create a pull request...` → `Ctrl + Click`.
- **Giao diện:** Trên GitHub, bấm nút xanh **Compare & pull request** → điền mô tả → **Create pull request**.

→ **Xong bước này: chờ Leader review.** Nếu Leader yêu cầu sửa, sửa code rồi lặp lại bước 1.2 (PR tự cập nhật).

### 🔸 Bước 1.4: Cập nhật nhánh khi `main` đã thay đổi

> **Khi nào làm:** chỉ khi trong lúc bạn đang code/chờ duyệt, Leader đã merge PR khác vào `main`, và GitHub báo *"This branch is out-of-date"* hoặc *"has conflicts"*. **Không có thông báo này thì bỏ qua.**

```powershell
git fetch origin
git merge origin/main      # hoặc: git rebase origin/main
# Nếu có conflict: sửa file → git add . → git commit (merge) / git rebase --continue
git push                   # (nếu rebase: git push --force-with-lease)
```

> 💡 Cách xử lý conflict: mở file bị báo, tìm các dấu `<<<<<<<`, `=======`, `>>>>>>>`, giữ lại code đúng rồi xóa các dấu này. VS Code có nút **Accept Current / Incoming / Both**.

### ✅ Bước 1.5: Dọn dẹp sau khi PR được merge

> **Khi nào làm:** sau khi Leader báo "đã merge".

```powershell
git checkout main                          # 1. Về main (không xóa được nhánh đang đứng)
git pull origin main                       # 2. Lấy code vừa merge về
git branch -D feature/ten-tinh-nang        # 3. Xóa nhánh feature ở máy mình
```

- **Giao diện:** Git Graph → chuột phải nhánh `feature/...` → **Delete Branch**.

**Lệnh ở bước 3 chỉ xóa nhánh trong máy bạn.** Nhánh trên GitHub đã được Leader xóa ở bước 2.2.

**Chọn `-d` hay `-D`?**

| | `-d` (xóa an toàn) | `-D` (xóa ép buộc) |
|---|---|---|
| Cách hoạt động | Git kiểm tra code đã nằm trong `main` chưa, chưa thì từ chối | Xóa luôn, không kiểm tra |
| Khi dùng Squash and merge | ❌ Luôn báo lỗi *not fully merged* | ✅ Dùng cái này |

**Vì sao `-d` báo lỗi dù PR đã merge?** Squash tạo ra 1 commit **mới** trên `main`, nên Git không thấy commit cũ của bạn trong `main` và tưởng chưa merge.

**Cách làm an toàn:**
1. Mở PR trên GitHub, kiểm tra có nhãn tím **Merged**.
2. Đã Merged thì dùng `-D` thoải mái.
3. Chưa Merged thì **đừng** dùng `-D`, vì sẽ mất code chưa gộp.

---

## 👑 Vai trò 2: Leader (Người duyệt code / Maintainer)

**Nhiệm vụ:** Review code, chạy thử ở local (nếu cần), phản hồi (comment) cho Dev1, và Merge (gộp) code vào `main`.

### ✅ Bước 2.1: Review code trên GitHub

Tab **Pull requests** → chọn PR của Dev1 → tab **Files changed** để đọc code. Có lỗi thì comment yêu cầu sửa; đợi Dev1 sửa xong rồi review lại.

### 🔸 Bước 2.1b: Kéo PR về máy để chạy thử

> **Khi nào làm:** chỉ khi thay đổi lớn/rủi ro, hoặc không đọc code là đủ tin tưởng. PR nhỏ, đơn giản thì **bỏ qua**.

```powershell
git fetch origin pull/<SỐ_PR>/head:pr-<SỐ_PR>
git checkout pr-<SỐ_PR>
# Chạy test... xong thì quay lại:
git checkout main
```

- **Giao diện:** icon **Fetch** (mũi tên xuống thứ nhất) trên Git Graph để đồng bộ. Checkout nhánh PR bằng UI hơi rườm rà, nên dùng CLI.

### ✅ Bước 2.2: Approve và Merge trên GitHub

1. Tab **Files changed** → **Review changes** → **Approve** → **Submit review**
2. Quay lại trang PR → **Merge pull request**
3. Chọn **Squash and merge** (lịch sử gọn) → **Confirm merge**
4. Bấm **Delete branch** (xóa nhánh trên GitHub)
5. Comment: *"Code ổn, đã merge!"*

> 💡 Nếu repo bật **branch protection**, bắt buộc phải có Approve (và CI pass) thì nút Merge mới sáng lên.

### ✅ Bước 2.3: Đồng bộ máy Leader sau khi merge

- **CLI:**
  ```powershell
  git checkout main
  git pull origin main
  ```
- **Giao diện:** Chuyển về `main` ở góc trái dưới → bấm icon **Pull** (mũi tên xuống thứ hai) trên Git Graph.

> 🔸 *Tùy chọn:* muốn xem `main` có gì mới trước khi pull thì làm theo **bước 3.2**.

---

## 🧑‍💻 Vai trò 3: Dev2 (Người cùng làm việc trong team)

**Nhiệm vụ:** Không viết code phần đó, nhưng cần lấy code mới nhất Leader vừa merge về máy mình để tiếp tục làm việc, và dọn dẹp các nhánh rác.

> **Khi nào làm cả vai trò này:** mỗi khi Leader báo đã merge code mới vào `main`.

### ✅ Bước 3.1: Kiểm tra trạng thái máy

- **CLI:** `git status` (đảm bảo *working tree clean*).
- **Giao diện:** Source Control không có file nào đang sửa dở.

→ Đang sửa dở thì commit hoặc `git stash` trước, rồi mới làm tiếp.

### 🔸 Bước 3.2: Xem trước thay đổi (Fetch & Review)

> **Khi nào làm:** chỉ khi muốn biết người khác đã sửa gì trước khi kéo về. **Muốn kéo luôn thì bỏ qua, nhảy sang 3.3.**

> 💡 **Fetch khác Pull:** `fetch` chỉ tải thông tin về để xem, **không** đổi code trong máy bạn. `pull` = `fetch` + `merge`, tức tải về và gộp luôn. Bước này dùng chung cho cả Dev1, Leader và Dev2.

```powershell
git fetch origin
git log main..origin/main --oneline   # liệt kê nhanh các commit mới
git diff main origin/main             # xem chi tiết (khó đọc nếu dài)
```

**Giao diện (khuyên dùng để xem chi tiết):** bấm **Fetch** (mũi tên xuống thứ nhất) → bấm vào commit mới của `origin/main` (nhãn tím) → bấm vào từng file có chữ `M`/`A`/`D` để xem **2 ô so sánh**: bên trái bản cũ, bên phải bản mới, dòng đổi được tô màu.

### ✅ Bước 3.3: Kéo code mới nhất về máy (Pull)

- **CLI:**
  ```powershell
  git checkout main          # phải đứng ở main trước khi pull
  git pull origin main
  ```
- **Giao diện:** Icon **Pull** (mũi tên xuống thứ hai) trên Git Graph. Nhánh `main` (xanh) sẽ ngang hàng `origin/main` (tím).

### 🔸 Bước 3.4: Dọn nhánh tạm `pr-X`

> **Khi nào làm:** chỉ khi trước đó bạn có fetch PR của người khác về test (bước 2.1b). **Chưa từng làm vậy thì bỏ qua.**

- **CLI:** `git branch -D pr-<SỐ_PR>`
- **Giao diện:** Git Graph → chuột phải nhánh `pr-X` → **Delete Branch**.

### 🔸 Bước 3.5: Đưa code mới vào nhánh feature của mình

> **Khi nào làm:** chỉ khi bạn đang có nhánh feature làm dở và cần code mới từ `main`. **Không có nhánh feature đang làm thì bỏ qua.**

```powershell
git checkout feature/nhanh-cua-toi
git merge main             # hoặc: git rebase main
```

Có conflict thì xử lý như **Bước 1.4**.

---

## 📌 Cheat sheet lệnh nhanh

| Mục đích | Lệnh | Loại |
|---|---|---|
| Cập nhật main | `git checkout main && git pull origin main` | ✅ |
| Tạo nhánh mới | `git checkout -b feature/ten-tinh-nang` | ✅ |
| Commit | `git add . && git commit -m "feat(scope): ..."` | ✅ |
| Push lần đầu | `git push -u origin feature/ten-tinh-nang` | ✅ |
| Xóa nhánh local sau merge | `git branch -D <ten-nhanh>` | ✅ |
| Cập nhật nhánh feature | `git fetch origin && git merge origin/main` | 🔸 |
| Hủy merge đang conflict | `git merge --abort` | 🔸 |
| Kéo PR về test | `git fetch origin pull/<N>/head:pr-<N>` | 🔸 |
| Xem thay đổi mới | `git fetch origin && git diff main origin/main` | 🔸 |

---

## 🏷️ Quy ước đặt tên nhánh

**Công thức:** `loại/mo-ta-ngan-gon`

| Tiền tố | Dùng khi | Ví dụ |
|---|---|---|
| `feature/` | Thêm tính năng mới | `feature/login-page` |
| `fix/` | Sửa lỗi | `fix/null-pointer-order` |
| `docs/` | Viết/sửa tài liệu (README, hướng dẫn) | `docs/update-readme` |
| `refactor/` | Viết lại code cho gọn, không đổi chức năng | `refactor/split-service` |
| `chore/` | Việc vặt: cấu hình, cập nhật thư viện | `chore/update-dependencies` |

> 💡 Tiền tố chỉ là **nhãn loại công việc**, không phải thư mục. `docs/update-readme` không có nghĩa là nằm trong thư mục `docs`.

**Quy tắc:**
- Viết **chữ thường**, nối từ bằng dấu gạch ngang `-`, không dấu, không khoảng trắng.
- Ngắn gọn nhưng đọc là biết làm gì: `feature/login-page` ✅, `feature/abc` ❌, `Feature/Làm Đăng Nhập` ❌.
- Một nhánh làm **một việc**.

---

## ✍️ Quy ước viết nội dung commit (viết tiếng Anh)

**Công thức:** `loại(phạm vi): mô tả ngắn`

- **loại:** việc này thuộc dạng gì (bắt buộc)
- **phạm vi (scope):** phần nào của project bị ảnh hưởng, đặt trong ngoặc (tùy chọn, nên dùng khi project có nhiều module)
- **mô tả:** làm gì, viết tiếng Anh

| Loại | Dùng khi | Ví dụ |
|---|---|---|
| `feat` | Thêm tính năng | `feat(auth): add login endpoint` |
| `fix` | Sửa lỗi | `fix(order): correct total price calculation` |
| `docs` | Sửa tài liệu | `docs(readme): update setup guide` |
| `refactor` | Sắp xếp lại code, không đổi chức năng | `refactor(payment): extract price calculator` |
| `style` | Format, thụt lề, không đổi logic | `style: format OrderService` |
| `test` | Thêm/sửa test | `test(auth): add login unit tests` |
| `chore` | Việc vặt, cấu hình, thư viện | `chore: upgrade spring boot to 3.3` |

**Phạm vi (scope) lấy từ đâu?** Thường là tên module, service hoặc tầng của project, ví dụ `auth`, `order`, `payment`, `api`, `ui`, `db`, `readme`. Không có phạm vi rõ ràng thì bỏ ngoặc: `chore: upgrade spring boot`.

**Quy tắc:**
- Dòng đầu **dưới ~50 ký tự**, **không** chấm câu cuối dòng.
- Bắt đầu bằng **động từ nguyên mẫu, viết thường**: `add`, `fix`, `update`, `remove`, `rename`.
- Đọc câu như *"If applied, this commit will ... "*: `add login endpoint` ✅, `added login` ❌, `fixed bug` ❌, `update code` ❌ (mơ hồ).
- Mô tả **làm gì**, không mô tả "như thế nào".
- Mỗi commit **một thay đổi logic**, đừng gộp nhiều việc không liên quan.

> 💡 Với **Squash and merge**, tiêu đề PR sẽ thành message commit trên `main`, nên đặt tiêu đề PR theo đúng quy ước này (ví dụ `feat(auth): add login endpoint`).