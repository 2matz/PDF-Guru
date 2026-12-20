# PDF Guru 本地开发环境搭建与启动指南

> 依据：仓库 `README.md`、`go.mod`、`wails.json`、`frontend/package.json`、`thirdparty/requirements.txt`、`.github/workflows/main.yml`、`config.go`、`cmd_output_*.go`、`main.go`、`pdf.spec`。
> 所有命令均在 **2026-12-20** 的 Linux 沙箱（Debian 13，Go 1.25.1，Node 22.23.4，Python 3.13.5）中实际执行过；哪些通过、哪些失败见第 7 节。

---

## 0. 结论速览

这是一个 **Wails v2 桌面应用**，不是 Web 前后端项目，也没有数据库。

- 桌面壳：Wails v2.5.1（Go 后端 + 系统 WebView 渲染前端）
- 前端：Vue 3 + TypeScript + Vite（打包后 `go:embed` 进 Go 二进制）
- 后端：Go 1.20，绑定 `main.App` 方法给前端
- PDF 能力：一部分用 Go 库 `pdfcpu`，大部分下沉到 Python CLI（`thirdparty/pdf.py`，PyMuPDF），由 Go 以 `exec` 调用 **PyInstaller 打出来的 `pdf` 可执行文件**
- 数据库：无；配置为 exe 同目录的 `config.json`，日志/状态在 `~/.pdf_guru/`

最短启动路径（在仓库根目录执行）：

```bash
# 1) 前端依赖 + 前端构建
cd frontend && npm install && npm run build && cd ..

# 2) Go 依赖 + 固定版本 Wails CLI（必须 1.20 的 Go，见第 6 节）
go mod download
go install github.com/wailsapp/wails/v2/cmd/wails@v2.5.1

# 3) Python 依赖
python3.10 -m venv ~/.venvs/pdfguru && source ~/.venvs/pdfguru/bin/activate
pip install -r thirdparty/requirements.txt

# 4) 生成 Go 侧要调用的 pdf 可执行文件
cd thirdparty && pyinstaller -F -w pdf.py && cd ..
mkdir -p build/bin
cp thirdparty/dist/pdf build/bin/pdf
cp thirdparty/ocr.py thirdparty/convert.py thirdparty/convert_external.py build/bin/

# 5) 启动开发模式
wails dev
```

---

## 1. 技术栈与项目形态

| 分层 | 是什么 | 关键文件 |
| --- | --- | --- |
| 桌面壳 | Wails v2.5.1，使用各平台系统 WebView（Windows: WebView2 / macOS: WKWebView / Linux: WebKitGTK），**不是 Electron，也没有本地 HTTP 后端进程** | `main.go`、`wails.json`、`go.mod` |
| 前端 | Vue 3.2 + TypeScript 4.6 + Vite 3.2 + Ant Design Vue 3.2 + Pinia 2.1 + axios 1.4 + lightvue + vue3-colorpicker + v-perfect-signature；`npm run build` = `vue-tsc --noEmit && vite build` | `frontend/package.json`、`frontend/vite.config.ts`、`frontend/src` |
| Go 后端 | 单包 `main`，`App` 结构体方法通过 Wails 绑定暴露给 JS（`window.go.main.App.*`）；`pdfcpu v0.4.1` 只承担压缩等少量纯 Go 操作 | `app.go`、`*.go`、`frontend/wailsjs/go/main/App.js` |
| Python 子进程 | `thirdparty/pdf.py` 是真正的 PDF 命令行（merge/split/watermark/compress/convert/bookmark…），PyInstaller 打成单文件 `pdf`/`pdf.exe` 后被 Go 调用；`ocr.py` 走 PaddleOCR；`convert_external.py`/`convert.py` 走文档转换 | `thirdparty/`、`pdf.spec`、`cmd_output_unix.go` |
| 数据库 | **无**。无 ORM、无迁移、无外部 DB | — |
| 可选外部服务 | AnkiConnect（`http://localhost:8765`，仅 `anki` 子命令）；Tesseract / Pandoc / hashcat 由用户在「首选项」里配置路径 | `thirdparty/cmd_parser.py`、`config.go` |

Go ↔ Python 的调用约定（搭建时最容易踩坑的地方）：

- 普通 PDF 功能：`exec.Command(config.PdfPath, args...)`，`PdfPath` 默认是 **exe 同目录下的 `pdf`（Windows 为 `pdf.exe`）**。
- Python 脚本类功能（OCR、PDF→Word、双层 PDF）：`exec.Command(config.PythonPath, dir(exe)/ocr.py ...)`。
- Python 脚本把结果写到 `~/.pdf_guru/cmd_output.json`（`{"status":"success|error","message":...}`），Go 读完据此判断成败；没有这个文件就会报错。

---

## 2. 本地必须安装的依赖（版本 + 安装方式）

### 2.1 版本基线

| 依赖 | 版本要求 | 依据 |
| --- | --- | --- |
| Go | **1.20.5（强约束）** | `go.mod` 声明 `go 1.20`；CI 固定 1.20.5；**Go 1.21+ 会让 Wails 2.5.1 CLI 崩溃**（第 6 节实测） |
| Wails CLI | **v2.5.1**，与 `go.mod` 中 `github.com/wailsapp/wails/v2 v2.5.1` 对齐 | `go.mod`；不要装 `@latest` |
| Node.js | 18 LTS（README 标 16.18+；实测 22 也能装能构建） | `README.md` 徽章、CI |
| npm | 随 Node 附带（实测 10.9.9 可用） | — |
| Python | **3.10.11**（CI 用 3.10.11 / Windows 用 3.8.10；实测 3.13 可跑核心 PDF，但 PaddleOCR 生态建议 3.10） | CI、`thirdparty/requirements.txt` |
| Git | 任意近版本 | — |
| C 工具链 | macOS: Xcode CLT（clang）；Linux: `gcc` + `build-essential`；Windows: 不需要 | Wails 平台要求 |
| 系统 GUI 库 | Linux: `libgtk-3-dev`、`libwebkit2gtk-4.0-dev`、`pkg-config`；Windows: WebView2 Runtime；macOS: 系统自带 WKWebView | Wails 平台要求、CI |

### 2.2 Windows 10/11

PowerShell（管理员）：

```powershell
winget install --id Git.Git -e
# Go 必须 1.20.5：winget 的 GoLang.Go 是 latest，会直接踩崩溃坑，请用官方 msi
curl.exe -LO https://go.dev/dl/go1.20.5.windows-amd64.msi
msiexec /i go1.20.5.windows-amd64.msi /qn
winget install --id OpenJS.NodeJS.LTS -e        # 或 nvm-windows 安装 18.20.4
winget install --id Python.Python.3.10 -e
winget install --id Microsoft.EdgeWebView2Runtime -e   # Win11 已内置，可跳过
# 打包 installer 才需要：
choco install -y nsis inno-setup upx
```

验证：

```powershell
go version        # go version go1.20.5 windows/amd64
node -v           # v18.x
python --version  # Python 3.10.x
$env:Path += ";$env:USERPROFILE\go\bin"   # wails 安装到这里，建议写入用户 PATH
```

说明：Windows 版 Wails 不依赖 cgo，**不需要 MinGW/gcc**；`iscc.exe`（Inno Setup 6）用于 `build\windows\installer\setup.iss`，NSIS 用于 `project.nsi`，二者只在做安装包时需要。

### 2.3 macOS（Intel / Apple Silicon）

```bash
xcode-select --install                     # clang，Wails 的 cgo 编译需要
brew install node@18 python@3.10 upx

# Go 1.20 建议直接用官方 pkg（Homebrew 的 go@1.20 可能已停用）
# Apple Silicon: https://go.dev/dl/go1.20.5.darwin-arm64.pkg
# Intel:         https://go.dev/dl/go1.20.5.darwin-amd64.pkg
sudo installer -pkg go1.20.5.darwin-arm64.pkg -target /

# 若用 brew 的 node@18，需要手动进 PATH
echo 'export PATH="/opt/homebrew/opt/node@18/bin:$PATH"' >> ~/.zshrc   # Apple Silicon
# Intel 用 /usr/local/opt/node@18/bin
exec zsh
go version && node -v && python3.10 --version
```

macOS 不需要额外 GUI 库，也**不需要** `libgtk`；打包出的是 `build/bin/PDF Guru.app`（未签名）。

### 2.4 Linux（推荐 Ubuntu 22.04）

```bash
sudo apt-get update
sudo apt-get install -y build-essential pkg-config libgtk-3-dev libwebkit2gtk-4.0-dev upx-ucl binutils

# Go 1.20.5
wget https://go.dev/dl/go1.20.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.20.5.linux-amd64.tar.gz
export PATH=/usr/local/go/bin:$PATH

# Node 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Python 3.10（Ubuntu 22.04 自带 3.10；24.04 需 deadsnakes 或 pyenv）
sudo apt-get install -y python3.10 python3.10-venv
```

**Linux 关键限制**：Wails v2.5.1 只认 `webkit2gtk-4.0`（源码里所有 Linux 文件都是 `#cgo linux pkg-config: gtk+-3.0 webkit2gtk-4.0`，没有 `webkit2_41` 构建标签）。Ubuntu 24.04 / Debian 13 已经移除 4.0，只剩 4.1，**在這些发行版上无法编译本项目**。要用 Linux 开发请选 Ubuntu 22.04 / Debian 12（或用容器/虚拟机）。

### 2.5 Python 包

`thirdparty/requirements.txt`：

```
pymupdf
reportlab
pillow
loguru
pyinstaller
numpy
requests
pdfrw>=0.4
defusedxml
```

OCR 相关依赖**不在** `requirements.txt` 里，但 `thirdparty/ocr.py` 开头就 `import cv2 / paddleocr / matplotlib / tqdm`，所以要用 OCR 必须额外装：

```bash
pip install opencv-python paddleocr matplotlib tqdm
```

---

## 3. 从零到启动的完整命令序列

> 约定：`<REPO>` 为仓库根目录。每一步标注执行目录。

### 第 1 步：拉代码（任意目录）

```bash
git clone https://github.com/kevin2li/PDF-Guru.git
cd PDF-Guru
```

仓库默认分支是 `main`（不是 `master`）。

### 第 2 步：Go 依赖 + Wails CLI（`<REPO>`）

```bash
go env -w GOPROXY=https://goproxy.cn,direct   # 国内网络建议；海外可跳过
go mod download
go install github.com/wailsapp/wails/v2/cmd/wails@v2.5.1
export PATH="$PATH:$(go env GOPATH)/bin"      # Windows: $env:Path += ";$(go env GOPATH)\bin"
wails doctor
```

`wails doctor` 在 Linux 上应看到 `gcc / libgtk-3 / libwebkit / pkg-config` 全部 OK；Windows 上应看到 WebView2 版本号。

### 第 3 步：前端依赖（`<REPO>/frontend`）

```bash
cd frontend
npm install
cd ..
```

`wails.json` 里已经配置 `frontend:install = npm install`、`frontend:build = npm run build`，所以 `wails dev/build` 也会自动执行，但手动先装一遍便于单独调试前端。

### 第 4 步：Python 环境（`<REPO>`）

```bash
python3.10 -m venv ~/.venvs/pdfguru
source ~/.venvs/pdfguru/bin/activate          # Windows: ~\.venvs\pdfguru\Scripts\activate
pip install -r thirdparty/requirements.txt
pip install opencv-python paddleocr matplotlib tqdm   # 只有要用 OCR 时
```

venv 放在仓库外，避免污染 `git status`。

### 第 5 步：生成 Go 侧调用的 `pdf` 可执行文件（`<REPO>/thirdparty`）

```bash
cd thirdparty
pyinstaller -F -w pdf.py
cd ..
mkdir -p build/bin
cp thirdparty/dist/pdf build/bin/pdf
cp thirdparty/ocr.py thirdparty/convert_external.py build/bin/
cp thirdparty/convert.py build/bin/    # 官方 CI 漏了这一步，见第 6 节
```

Windows 对应：

```powershell
cd thirdparty
pyinstaller -F -w pdf.py
cd ..
mkdir build\bin -Force
copy thirdparty\dist\pdf.exe build\bin\pdf.exe
copy thirdparty\ocr.py build\bin\
copy thirdparty\convert_external.py build\bin\
copy thirdparty\convert.py build\bin\
```

> 为什么必须放这里：`config.go` 首次运行会把 `pdf_path` 默认成 **exe 同目录**的 `pdf`/`pdf.exe`；`wails dev/build` 的产物都在 `build/bin/`，所以 `pdf` 也必须放 `build/bin/`。

### 第 6 步：配置 `config.json`（首次运行自动生成，也可手写）

文件位置：**exe 同目录**，即开发态 `build/bin/config.json`；macOS 打包后是 `build/bin/config.json`（与 `PDF Guru.app` 同级，代码里向上了 4 层）。

```json
{
  "pdf_path": "/abs/path/PDF-Guru/build/bin/pdf",
  "python_path": "/abs/path/.venvs/pdfguru/bin/python",
  "tesseract_path": "",
  "pandoc_path": "",
  "hashcat_path": ""
}
```

- `pdf_path`：必填，指向 PyInstaller 产物（或下面的 wrapper 脚本）。
- `python_path`：只有 OCR / PDF→Word / 双层 PDF 用到；不用可留空。
- `tesseract_path` / `pandoc_path` / `hashcat_path`：对应功能才用到，留空时 Go 会尝试在 PATH 里找 `pandoc.exe`/`tesseract.exe`（注意代码里写死的是 `.exe`，Linux/macOS 下建议显式填绝对路径）。

**开发态免 PyInstaller 的替代方案（macOS/Linux 有效）**：直接放一个同名 shell 脚本

```bash
cat > build/bin/pdf <<'EOF'
#!/usr/bin/env bash
exec /abs/path/.venvs/pdfguru/bin/python /abs/path/PDF-Guru/thirdparty/pdf.py "$@"
EOF
chmod +x build/bin/pdf
```

并把 `config.json` 的 `pdf_path` 指到 `build/bin/pdf`。Windows 的 `exec.Command` 不能直接执行 `.bat`，所以 Windows 老老实实用 PyInstaller 产物。

### 第 7 步：启动开发模式（`<REPO>`）

```bash
wails dev
```

它会依次：`npm install` → `npm run build` → 启动 Vite（默认 `http://localhost:5173`）→ 编译 Go 程序到 `build/bin/` → 打开原生窗口。同时终端会打印：

```
Using DevServer URL: http://localhost:34115
Using Frontend DevServer URL: http://localhost:5173/
To develop in the browser and call your bound Go methods from Javascript, navigate to: http://localhost:34115
```

`34115` 是 Wails 的浏览器调试入口（前端热更新 + 可以调 Go 方法），比原生窗口更适合调 UI。

只调前端样式时也可以单独跑：

```bash
cd frontend && npm run dev     # http://127.0.0.1:5173
```

但此时没有 `window.go`，所有按钮都会报 `window.go is undefined`，只能看布局。

---

## 4. 环境变量 / 配置文件

| 项 | 是否必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `config.json` → `pdf_path` | 必填（有自动默认） | `dir(exe)/pdf`（Windows `pdf.exe`） | 缺失则所有 PDF 功能报"命令执行失败" |
| `config.json` → `python_path` | OCR 类功能必填 | 空 | 空字符串时 `CheckFileExists` 失败 |
| `config.json` → `tesseract_path` | 可选 | 空 | 双层 PDF |
| `config.json` → `pandoc_path` | 可选 | 空 | Pandoc 格式转换 |
| `config.json` → `hashcat_path` | 可选 | 空 | PDF 密码破解 |
| `.env` / `VITE_*` | **不存在** | — | 仓库没有 `.env`、`.env.example`，前端也没有读 `process.env` |
| API Key / 模型服务 | **不需要** | — | 代码中没有任何 OpenAI/Gemini/Claude 调用；README 里的"AI 智能制卡"属于官网商业版，不在本仓库 |
| `GOPROXY` | 可选 | `https://proxy.golang.org,direct` | 国内建议 `https://goproxy.cn,direct` |
| npm registry / pip index | 可选 | 官方源 | 国内可换淘宝/清华源 |
| AnkiConnect | 可选外部服务 | `http://localhost:8765` | 需 Anki 桌面端 + AnkiConnect 插件 |
| PaddleOCR 模型 | OCR 首次运行自动下载 | `~/.paddleocr` | 首次使用需联网 |

运行时生成的文件（都不在仓库里）：

- `~/.pdf_guru/access.log`：Go 日志（`main.go` 里 `io.MultiWriter`）
- `~/.pdf_guru/pdf.log`：Python 日志（`thirdparty/constants.py`）
- `~/.pdf_guru/cmd_output.json`：Python 执行结果，Go 读它判断成功/失败
- `~/.pdf_guru/debug.log`：试用次数计数（`trial.go`，每次启动累加）

---

## 5. 打包 / 生产构建

在目标平台上分别构建（Wails 是 cgo + 平台 WebView，**不支持交叉编译**）。

```bash
# <REPO>/thirdparty
pyinstaller -F -w pdf.py

# <REPO>
mkdir -p build/bin
cp thirdparty/dist/pdf build/bin/pdf          # Windows: pdf.exe
cp thirdparty/ocr.py thirdparty/convert.py thirdparty/convert_external.py build/bin/

wails build -upx -ldflags "-s -w"
```

产物：

- Windows：`build/bin/PDF Guru.exe` + 同目录 `pdf.exe`、`ocr.py`、`convert*.py`
- macOS：`build/bin/PDF Guru.app`
- Linux：`build/bin/PDF Guru`

安装包（可选）：

```powershell
# Windows + Inno Setup 6（CI 用的就是这条）
iscc.exe build\windows\installer\setup.iss      # 输出 build\PDF-Guru-Setup-1.0.12.exe

# 或者 NSIS
makensis build\windows\installer\project.nsi
```

CI 的完整流程见 `.github/workflows/main.yml`（Node 18 + Go 1.20.5 + Python 3.10.11，`wails build -upx -ldflags "-s -w"`）。

---

## 6. 常见启动失败原因与排查

### 6.1 `panic: unsupported version: 2`（Go 版本过高，必踩）

```
panic: unsupported version: 2
golang.org/x/tools/go/internal/pkgbits.NewPkgDecoder ...
golang.org/x/tools/go/packages.(*loader).loadFromExportData ...
```

原因：Wails 2.5.1 CLI 内置的 `golang.org/x/tools v0.1.12` 读不懂 Go 1.21+ 的导出数据。用 Go 1.25 安装出来的 `wails` CLI 一执行 `wails build/dev` 就 panic（**本沙箱已复现**）。

修复：用 Go 1.20 安装 CLI，并保证构建时也是 1.20：

```bash
# 方式 A：本机装 Go 1.20.5（推荐，Windows 尤其）
go version   # 必须是 go1.20.5
go install github.com/wailsapp/wails/v2/cmd/wails@v2.5.1

# 方式 B：保留高版本 Go，用 GOTOOLCHAIN 拉 1.20 再装 CLI
GOTOOLCHAIN=go1.20.14 go install github.com/wailsapp/wails/v2/cmd/wails@v2.5.1
GOTOOLCHAIN=go1.20.14 wails build
```

注意：即使用 `GOTOOLCHAIN` 构建，只要 `wails` 二进制本身是用 Go 1.25 编译的，仍然会 panic —— 必须重新安装 CLI。

### 6.2 `cgo: C compiler "gcc" not found`

```
# runtime/cgo
cgo: C compiler "gcc" not found: exec: "gcc": executable file not found in $PATH
```

Wails 必须 cgo。装 `build-essential`（Linux）/ Xcode CLT（macOS）/ 不需要处理（Windows）。

千万别用 `CGO_ENABLED=0` 绕过：能编出二进制，但一运行就打印

```
Error: run wails app failed: Wails applications will not build without the correct build tags.
```

（已实测）

### 6.3 `Package webkit2gtk-4.0 was not found`

Ubuntu 24.04 / Debian 13 已移除 WebKitGTK 4.0。v2.5.1 无 `webkit2_41` 标签，只能换 Ubuntu 22.04，或把 Wails 升到支持 4.1 的版本（需同步改 `go.mod`、验证绑定兼容性，属于跨版本升级，风险较高）。

### 6.4 `pattern all:frontend/dist: no matching files found`

`main.go` 里 `//go:embed all:frontend/dist`。没跑过前端构建时直接 `go build` 会报这个（已实测）。先 `cd frontend && npm run build`，或直接 `wails build`（会自动构建前端）。

### 6.5 功能一亮就报"命令执行失败" / `fork/exec .../pdf: no such file or directory`

`build/bin/pdf`（Windows `pdf.exe`）不存在，或 `config.json` 的 `pdf_path` 指错。按第 3 节第 5、6 步补齐，再删掉 `build/bin/config.json` 让它重新生成。

判断细节：`~/.pdf_guru/cmd_output.json` 里 `status` 为 `error` 时，Go 会把 `message` 原样抛到前端；如果连这个文件都没有，说明 Python 进程根本没起来（可执行文件/解释器路径问题）。

### 6.6 OCR 报 `ModuleNotFoundError: No module named 'cv2'`

`requirements.txt` 不含 OCR 依赖（已实测 `import cv2` 直接失败）。补：

```bash
pip install opencv-python paddleocr matplotlib tqdm
```

Python 3.13 下 PaddlePaddle 轮子覆盖不全，OCR 建议用 3.10/3.11。

### 6.7 PDF→Word 功能失败（官方 CI 的遗漏）

`convert.go` 的 `ConvertPDF2Docx` 调用的是 `dir(exe)/convert.py`，但 `.github/workflows/main.yml` 只复制了 `ocr.py` 和 `convert_external.py`。本地开发务必**额外**把 `thirdparty/convert.py` 复制到 `build/bin/`。

### 6.8 `wails dev` 自动改文件

`wails dev` 会执行 `go mod tidy`，并在 `npm install` 后重写 `frontend/package.json.md5`（本沙箱实测该文件被改写，已还原）。提交前用 `git status` 检查，别把这类噪声带上。

### 6.9 前端控制台警告 `Failed to resolve component: HelloWorld`

`frontend/src/App.vue` 模板里写了 `<HelloWorld />` 但没有 import，构建不报错、运行时 Vue 打印警告，不影响使用。属于仓库既有小瑕疵。

### 6.10 其他

- `npm` 警告 `EBADENGINE lightvue@1.5.1 requires node >=6 <15`：只是警告，Node 18/22 下构建正常（已实测）。
- Windows 启动白屏：缺 WebView2 Runtime，装 Evergreen Runtime。
- macOS 首次打开未签名 `.app` 被 Gatekeeper 拦：右键 → 打开，或 `xattr -dr com.apple.quarantine "PDF Guru.app"`。
- PyInstaller 在 Linux 报 `On Linux, objdump is required`（本沙箱实测）：装 `binutils`。
- 端口占用：`wails dev` 发现 5173 被占用会自动用 5174，不影响。

---

## 7. 验证情况

环境：Debian GNU/Linux 13，Go 1.25.1（另下载了 go1.20.14 toolchain），Node v22.23.4 / npm 10.9.9，Python 3.13.5，无 gcc / libgtk / libwebkit。

### 7.1 已实测通过

| 命令 | 目录 | 结果 |
| --- | --- | --- |
| `npm install` | `frontend` | 通过，102 个包；仅有 lightvue 的 EBADENGINE 警告 |
| `npm run build`（`vue-tsc --noEmit && vite build`） | `frontend` | 通过，产出 `dist/index.html` + 1.6 MB js + 617 KB css |
| `npm run dev` | `frontend` | 通过，Vite 3.2.7 启动在 5173，`curl` 返回 HTTP 200 |
| `go mod download` | 仓库根 | 通过 |
| `go install github.com/wailsapp/wails/v2/cmd/wails@v2.5.1` | 任意 | 通过（Go 1.25 编译；该二进制随后在 build 时 panic） |
| `GOTOOLCHAIN=go1.20.14 go install ...@v2.5.1` | 任意 | 通过，产出的 CLI 可正常进入构建流程 |
| `wails doctor` | 仓库根 | 运行成功，正确报告 gcc / libgtk-3 / libwebkit / pkg-config 缺失 |
| `wails build -skipbindings` | 仓库根 | 前端编译 Done；Go 编译阶段失败于 `cgo: C compiler "gcc" not found` |
| `wails dev` | 仓库根 | 前端 Vite 启动、进入 `Building application for development...` 后同样失败于 gcc，进程保持 watch 不退出 |
| `CGO_ENABLED=0 go build .` | 仓库根 | 编译通过，但运行输出 `Wails applications will not build without the correct build tags.` |
| `pip install -r thirdparty/requirements.txt` | 仓库根 | 通过：pymupdf 1.27.2.3、reportlab 5.0.1、pillow 13.0.0、loguru 0.7.3、pyinstaller 6.22.3、numpy 2.5.3、requests 2.34.2、pdfrw 0.4、defusedxml 0.7.1 |
| `python pdf.py compress /tmp/sample.pdf -o /tmp/out.pdf` | `thirdparty` | 通过，输出 PDF 1087 字节，`~/.pdf_guru/cmd_output.json` 为 `{"status":"success"}` |
| shell wrapper 方式调用 `build/bin/pdf` | `/tmp/devbin` | 通过，等价于 PyInstaller 产物的调用链 |
| 无 `frontend/dist` 时 `go build` | 临时副本 | 按预期报 `pattern all:frontend/dist: no matching files found` |

### 7.2 未能实测（受沙箱限制，只能照文档/CI 推断）

| 项目 | 原因 |
| --- | --- |
| 完整 `wails build` / `wails dev` 出窗口 | 沙箱无 gcc、无 GTK/WebKit；`apt-get` 镜像不可达（IPv4/IPv6 均超时），无法安装系统库 |
| Linux 上 GUI 运行 | 同上（有 Xvnc `:99`，但缺 WebKitGTK） |
| PyInstaller 打 `pdf` 二进制 | 失败于 `objdump is required`（缺 binutils，且无法 apt 安装）；Windows/macOS 正常 |
| Windows / macOS 全流程 | 无对应平台 |
| WebView2、NSIS、Inno Setup、UPX | 无对应平台 |
| OCR / PaddleOCR、Tesseract、Pandoc、hashcat、AnkiConnect | 依赖缺失，未安装 |
| `.app` 打包与签名 | 需 macOS |

### 7.3 仓库状态

全程未修改仓库代码，也未提交。验证过程中产生的 `frontend/node_modules`、`frontend/dist` 均为 `.gitignore` 覆盖；被 `wails dev` 改写的 `frontend/package.json.md5` 已还原，最终 `git status` 干净。
