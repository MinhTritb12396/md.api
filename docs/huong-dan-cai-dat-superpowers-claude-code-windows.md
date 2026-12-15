# Hướng dẫn cài đặt Superpowers cho Claude Code trên Windows + Visual Studio Code

> Cập nhật: 10/2026 · Áp dụng cho Windows 10 (build 1809+), Windows 11, Windows Server 2019+

---

## Mục lục

1. [Superpowers là gì?](#1-superpowers-là-gì)
2. [Yêu cầu trước khi cài](#2-yêu-cầu-trước-khi-cài)
3. [Cài từ đầu (chưa có gì)](#3-cài-từ-đầu-chưa-có-gì)
   - 3.1 Cài Git for Windows
   - 3.2 Cài Claude Code CLI
   - 3.3 Đăng nhập Claude Code
   - 3.4 Cài Visual Studio Code
   - 3.5 Cài extension Claude Code cho VS Code
4. [Cài Superpowers (khi đã có Claude CLI và VS Code)](#4-cài-superpowers-khi-đã-có-claude-cli-và-vs-code)
5. [Kiểm tra Superpowers đã hoạt động](#5-kiểm-tra-superpowers-đã-hoạt-động)
6. [Cách dùng Superpowers trong công việc hằng ngày](#6-cách-dùng-superpowers-trong-công-việc-hằng-ngày)
7. [Cập nhật, tắt, gỡ cài đặt](#7-cập-nhật-tắt-gỡ-cài-đặt)
8. [Xử lý lỗi thường gặp](#8-xử-lý-lỗi-thường-gặp)
9. [Tài liệu tham khảo](#9-tài-liệu-tham-khảo)

---

## 1. Superpowers là gì?

**Superpowers** (tác giả: Jesse Vincent – `obra/superpowers`) là một **plugin cho Claude Code**, gồm một bộ *skills* (mỗi skill là một thư mục có file `SKILL.md`) hướng dẫn Claude làm việc theo quy trình kỹ sư phần mềm bài bản:

| Skill | Khi nào kích hoạt | Tác dụng |
|---|---|---|
| `brainstorming` | Trước khi viết code | Hỏi lại yêu cầu, làm rõ thiết kế trước khi làm |
| `writing-plans` | Sau khi chốt thiết kế | Viết kế hoạch chi tiết: file nào, code gì, cách verify |
| `executing-plans` / `subagent-driven-development` | Khi triển khai | Làm từng task theo kế hoạch, có checkpoint |
| `test-driven-development` | Khi viết code | Ép quy trình RED → GREEN → REFACTOR |
| `systematic-debugging` | Khi gặp bug | Tìm root cause có phương pháp, không sửa mò |
| `verification-before-completion` | Trước khi báo "xong" | Bắt buộc chạy kiểm tra thật |
| `requesting-code-review` / `receiving-code-review` | Giữa các task | Review code, xử lý feedback |
| `using-git-worktrees`, `finishing-a-development-branch` | Quản lý nhánh | Làm việc song song an toàn với git |
| `using-superpowers` | Mỗi phiên | Giới thiệu hệ thống skills cho Claude |

Điểm hay: Claude **tự nạp skill phù hợp khi cần**, bạn không phải gọi thủ công.

Superpowers hiện có sẵn trong **marketplace plugin chính thức của Anthropic** (`claude-plugins-official`), nên cài rất nhanh.

---

## 2. Yêu cầu trước khi cài

| Thành phần | Bắt buộc? | Ghi chú |
|---|---|---|
| Windows 10 build 1809+ / Windows 11 / Windows Server 2019+ | ✅ | x64 hoặc ARM64 |
| Tài khoản Claude **Pro / Max / Team / Enterprise** hoặc Claude Console (API) | ✅ | Gói Free **không** dùng được Claude Code |
| Git for Windows | Khuyến nghị mạnh | Có Git Bash thì Claude dùng được Bash tool; không có thì Claude dùng PowerShell. Superpowers dùng git nhiều (worktree, branch) nên nên cài |
| Visual Studio Code | ✅ (theo yêu cầu bài này) | Bản mới nhất |
| Node.js | ❌ | Bộ cài native không cần Node.js |
| Kết nối Internet tới `claude.ai`, `github.com` | ✅ | Nếu ở mạng công ty có proxy, xem mục 8 |

---

## 3. Cài từ đầu (chưa có gì)

> Nếu bạn **đã có Claude Code CLI và VS Code** → nhảy thẳng tới [Mục 4](#4-cài-superpowers-khi-đã-có-claude-cli-và-vs-code).

### 3.1 Cài Git for Windows

1. Truy cập: https://git-scm.com/downloads/win
2. Tải bản **64-bit Git for Windows Setup**.
3. Chạy file cài, để **mặc định** các tuỳ chọn → Next đến hết.
4. Kiểm tra: mở **PowerShell** mới và chạy:

```powershell
git --version
# Kết quả ví dụ: git version 2.4x.x.windows.1
```

Cấu hình tối thiểu (nếu chưa từng dùng git):

```powershell
git config --global user.name "Ten Cua Ban"
git config --global user.email "email@congty.vn"
```

### 3.2 Cài Claude Code CLI

Mở **PowerShell** (không cần quyền Admin – bộ cài là per-user). Chọn **một** trong các cách:

**Cách A – PowerShell installer (khuyến nghị, chính thức):**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Cách B – winget:**

```powershell
winget install Anthropic.ClaudeCode
```

**Cách C – Dùng CMD (Command Prompt), không phải PowerShell:**

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> ⚠️ **Bẫy thường gặp:**
> - Chạy lệnh `irm ...` trong **CMD** → lỗi `'irm' is not recognized`.
> - Chạy lệnh `curl ... && ...` trong **PowerShell** → lỗi `The token '&&' is not a valid statement separator`.
> Hãy dùng đúng cửa sổ cho đúng lệnh.

Sau khi cài xong, **đóng và mở lại PowerShell**, rồi kiểm tra:

```powershell
claude --version
claude doctor      # kiểm tra môi trường cài đặt
```

Nếu báo `claude is not recognized` → xem [Mục 8](#8-xử-lý-lỗi-thường-gặp).

### 3.3 Đăng nhập Claude Code

```powershell
claude
```

- Lần đầu chạy, Claude Code hỏi chọn theme → chọn tuỳ thích.
- Chọn phương thức đăng nhập:
  - **Claude account with subscription** (Pro/Max/Team/Enterprise), hoặc
  - **Anthropic Console account** (trả theo API).
- Trình duyệt mở ra → đăng nhập → quay lại PowerShell.
- Khi thấy dấu nhắc `>` là đã dùng được. Gõ `/exit` để thoát.

> 💡 Muốn Claude trả lời bằng tiếng Việt mặc định: tạo/sửa file `%USERPROFILE%\.claude\CLAUDE.md` và thêm dòng:
> `Luôn trả lời bằng tiếng Việt.`

### 3.4 Cài Visual Studio Code

1. Tải tại: https://code.visualstudio.com/
2. Chạy bộ cài **User Installer**. Ở bước *Select Additional Tasks*, nên tick:
   - ✅ **Add "Open with Code" action to Windows Explorer file context menu**
   - ✅ **Add "Open with Code" action to Windows Explorer directory context menu**
   - ✅ **Add to PATH** (quan trọng để gõ `code .` từ terminal)
3. Kiểm tra:

```powershell
code --version
```

### 3.5 Cài extension Claude Code cho VS Code

**Cách 1 – Qua giao diện:**

1. Mở VS Code → bấm `Ctrl + Shift + X` (Extensions).
2. Tìm **"Claude Code"** – nhà phát hành **Anthropic** (có dấu tick xanh xác thực).
3. Bấm **Install**.
4. Biểu tượng Claude (hình tia sáng ✳) xuất hiện ở thanh bên / góc trên phải editor → bấm vào để mở khung chat.

**Cách 2 – Qua dòng lệnh:**

```powershell
code --install-extension anthropic.claude-code
```

**Cách 3 – Tự động:** mở **Terminal tích hợp** của VS Code (`` Ctrl + ` ``), chạy `claude`, Claude Code sẽ tự nhận diện VS Code và đề nghị cài extension.

> 📌 Extension VS Code và CLI dùng **chung cấu hình** trong thư mục `%USERPROFILE%\.claude\`, nên plugin cài từ CLI (như Superpowers) cũng dùng được trong VS Code.

---

## 4. Cài Superpowers (khi đã có Claude CLI và VS Code)

Đây là phần chính. Bạn chỉ cần **một** trong hai cách dưới đây (khuyến nghị **Cách 1**).

### Bước 0 – Mở Claude Code

Mở VS Code tại thư mục dự án → mở **Terminal tích hợp** (`` Ctrl + ` ``) → chạy:

```powershell
claude
```

(Hoặc dùng PowerShell / Windows Terminal bất kỳ – plugin cài ở phạm vi user, dùng cho mọi dự án.)

### Cách 1 – Cài từ marketplace chính thức của Anthropic (khuyến nghị)

Marketplace `claude-plugins-official` được Claude Code **tự đăng ký** ở lần chạy interactive đầu tiên. Trong phiên `claude`, gõ:

```text
/plugin install superpowers@claude-plugins-official
```

- Ở các bản Claude Code mới, lệnh này mở **bảng /plugin** tại trang chi tiết plugin → chọn **Install** (chọn phạm vi *User* để dùng cho mọi dự án) → xác nhận.
- Hoặc cài **không cần vào phiên chat**, chạy thẳng từ PowerShell:

```powershell
claude plugin install superpowers@claude-plugins-official
```

### Cách 2 – Cài từ marketplace riêng của Superpowers

Marketplace này có thêm một số plugin liên quan do tác giả phát hành:

```text
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

> ⚠️ Chỉ cài **một nguồn** (Cách 1 *hoặc* Cách 2). Cài cả hai sẽ bị trùng skill.

### Bước cuối – Khởi động lại phiên

Thoát phiên hiện tại (`/exit`) rồi chạy lại `claude` (hoặc đóng/mở lại khung Claude trong VS Code) để plugin được nạp.

### Cài bằng giao diện /plugin (không nhớ lệnh)

```text
/plugin
```

→ Tab **Discover / Browse** → tìm `superpowers` → **Install** → chọn phạm vi:

| Phạm vi | Lưu ở đâu | Dùng khi |
|---|---|---|
| **User** | `%USERPROFILE%\.claude\settings.json` | Dùng cho mọi dự án của bạn (khuyến nghị) |
| **Project** | `.claude\settings.json` trong repo (commit lên git) | Muốn cả team cùng dùng |
| **Local** | `.claude\settings.local.json` (không commit) | Chỉ bạn, chỉ dự án này |

### Chia sẻ cho cả team (tuỳ chọn)

Thêm vào file `.claude/settings.json` của repo rồi commit, đồng nghiệp mở repo trong Claude Code sẽ được nhắc cài:

```json
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true
  }
}
```

---

## 5. Kiểm tra Superpowers đã hoạt động

1. Trong phiên `claude`, gõ:

```text
/plugin
```

→ tab **Installed** phải thấy `superpowers` ở trạng thái **enabled**.

2. Xem danh sách skill đã nạp (gõ `/` để xem gợi ý lệnh, các skill/command của plugin có tiền tố `superpowers:`), hoặc hỏi thẳng:

```text
Bạn đang có những skill nào từ superpowers?
```

3. Thử thực tế:

```text
Tôi muốn thêm chức năng xuất báo cáo Excel cho module quản lý học sinh.
```

Nếu Superpowers hoạt động, Claude sẽ **không lao vào code ngay** mà bắt đầu bằng skill **brainstorming**: hỏi lại yêu cầu, đề xuất phương án, rồi mới viết plan.

---

## 6. Cách dùng Superpowers trong công việc hằng ngày

Quy trình chuẩn Superpowers khuyến khích:

```text
1. Brainstorm   →  "Hãy brainstorm với tôi về tính năng X"
2. Viết plan    →  "Viết kế hoạch triển khai chi tiết cho thiết kế vừa chốt"
3. Thực thi     →  "Thực thi kế hoạch theo từng task, dùng TDD"
4. Review       →  "Review code của task vừa làm"
5. Hoàn tất     →  "Kết thúc nhánh này, chuẩn bị merge"
```

Một số câu lệnh tự nhiên hữu ích:

| Bạn nói | Skill được kích hoạt |
|---|---|
| "Có bug: API trả 500 khi upload file > 100MB, debug giúp" | `systematic-debugging` |
| "Viết test trước rồi mới implement hàm này" | `test-driven-development` |
| "Làm song song 3 task này" | `dispatching-parallel-agents` / `using-git-worktrees` |
| "Kiểm tra lại toàn bộ trước khi báo xong" | `verification-before-completion` |

Tham khảo thêm: hỏi Claude *"Giải thích cách dùng superpowers"* – skill `using-superpowers` sẽ hướng dẫn.

---

## 7. Cập nhật, tắt, gỡ cài đặt

```powershell
# Cập nhật Superpowers (plugin cũng tự làm mới khi bắt đầu phiên)
claude plugin update superpowers@claude-plugins-official

# Hoặc trong phiên claude:
/plugin update superpowers
```

Tắt tạm / gỡ: vào `/plugin` → tab **Installed** → chọn `superpowers` → **Disable** hoặc **Uninstall**.

Cập nhật Claude Code CLI:

```powershell
claude update
```

(Bản native tự cập nhật nền; lệnh trên để ép cập nhật ngay.)

---

## 8. Xử lý lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `'irm' is not recognized` | Chạy lệnh PowerShell trong CMD | Mở PowerShell rồi chạy lại |
| `The token '&&' is not a valid statement separator` | Chạy lệnh CMD trong PowerShell | Dùng CMD, hoặc dùng lệnh `irm` |
| `claude : The term 'claude' is not recognized` | PATH chưa cập nhật | Đóng/mở lại terminal; nếu vẫn lỗi, sign out/in Windows. Kiểm tra `%USERPROFILE%\.local\bin` đã nằm trong PATH User |
| Bash tool not available / lỗi "Posix shell required" | Chưa có Git for Windows | Cài Git for Windows, khởi động lại Claude |
| `/plugin` không có hoặc báo lệnh không tồn tại | Claude Code bản cũ | Chạy `claude update` |
| Không thấy marketplace `claude-plugins-official` | Chưa chạy phiên interactive lần nào | Chạy `claude` một lần, hoặc `/plugin marketplace add anthropics/claude-plugins-official` |
| Cài marketplace báo lỗi clone / timeout | Mạng công ty chặn GitHub hoặc qua proxy | Đặt proxy trước khi chạy `claude`: `$env:HTTPS_PROXY="http://proxy.congty.vn:8080"`; cấu hình git: `git config --global http.proxy http://proxy.congty.vn:8080` |
| Lỗi SSL khi clone (proxy chèn chứng chỉ nội bộ) | Proxy SSL inspection | `git config --global http.sslBackend schannel` để git dùng kho chứng chỉ Windows |
| Cài xong nhưng Claude không dùng skill | Chưa restart phiên | `/exit` rồi `claude` lại; trong VS Code đóng/mở lại khung Claude |
| Lệnh chạy chậm, timeout | Windows Defender quét repo | Thêm thư mục dự án / `node_modules` vào Defender exclusions |
| Execution Policy chặn script | Policy Restricted | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |

---

## 9. Tài liệu tham khảo

- Superpowers (GitHub): https://github.com/obra/superpowers
- Superpowers marketplace: https://github.com/obra/superpowers-marketplace
- Cài đặt Claude Code: https://code.claude.com/docs/en/setup
- Claude Code trong VS Code: https://code.claude.com/docs/en/vs-code
- Plugins trong Claude Code: https://code.claude.com/docs/en/plugins
- Git for Windows: https://git-scm.com/downloads/win
- Visual Studio Code: https://code.visualstudio.com/

---

### Tóm tắt nhanh (đã có Claude CLI + VS Code)

```powershell
# 1. Mở terminal trong VS Code (Ctrl + `)
claude update                                              # đảm bảo bản mới
claude plugin install superpowers@claude-plugins-official  # cài Superpowers
claude                                                     # mở phiên mới
# 2. Trong phiên: /plugin  → kiểm tra superpowers đã enabled
```
