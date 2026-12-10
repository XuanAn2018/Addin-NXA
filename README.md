# NXA Tools — Excel Add-in Trợ lý AI Đa Năng (`v4.0`)

Excel Add-in tích hợp trợ lý AI (**Gemini**, **OpenRouter**, **Cloudflare AI**, **HuggingFace**, **OmniRoute + 9Route**), dịch thuật đa nguồn (`Google` / `DeepL`), đọc số tiền Tiếng Việt (`=DocSoTien` / `=VND`), tạo mã QR và bộ macro bảng tính/may mặc trên tab **NXA Tools**.

**Tác giả:** Nguyễn Chí Công ([chicong-personal-bio.pages.dev](https://chicong-personal-bio.pages.dev/)) — hỗ trợ phát triển: Antigravity AI

---

## Tải về & Cài đặt

1. Tải file **`NXA_v4.0.xlam`** tại mục **[Releases](https://github.com/XuanAn2018/Addin-NXA/releases/tag/v4.0)** (hoặc trực tiếp từ repository).
2. Tắt toàn bộ cửa sổ Microsoft Excel đang mở.
3. Mở Excel → **File → Options → Add-ins → Manage: Excel Add-ins → Go...**.
4. Bỏ dấu tick các bản `NXA` cũ (nếu có) → nhấn **Browse...** → chọn **`NXA_v4.0.xlam`** → **OK**.
5. Tab **NXA Tools** sẽ xuất hiện trên thanh Ribbon.

---

## Tính năng chính trên Ribbon (`NXA Tools`)

| Nhóm | Chức năng nổi bật |
|---|---|
| **AI & Chat** | **AI Chat** (hợp nhất nhiều nhà cung cấp), **Chọn Skill**, **Hỏi Nhanh**, **Danh sách Skill**, **Xóa Memory** |
| **Cấu hình API** | **Cấu hình Key** (Gemini, DeepL, OpenRouter, Cloudflare, OmniRoute/9Route, HuggingFace), **Kiểm tra Key** (che khóa `****`) |
| **May mặc & Bảng tính** | **Sao chép Sheet**, **Chèn mẫu XLTX**, **Tạo Form ECRS**, **Text → Link**, **Đọc số tiền** (`=DocSoTien` / `=VND`) |
| **Hình ảnh & Comment** | **Chèn ảnh URL**, **Ảnh → Comment**, **Thêm & Fit**, **Fit Comments**, **Trích Comment** |
| **Thao tác & Trợ giúp** | **Thao tác nhanh**, **Tạo mã QR**, **Cài Macro**, **Hướng dẫn**, **Dữ liệu AI**, **About** |

---

## Các hàm công thức Excel (`=`)

```excel
=NNCT_Translate(A1)                   ' Dịch tự động sang tiếng Việt (Google, dự phòng DeepL)
=NNCT_Translate(A1, "en", "vi", "DL") ' Dịch chỉ định DeepL
=DocSoTien(A1)                        ' Đọc số tiền thành chữ Tiếng Việt (hoặc =VND(A1))
=OmniAsk(A1)                          ' Hỏi nhanh OmniRoute / 9Route
=OmniAskMemorized(A1)                 ' Chat OmniRoute có lưu lịch sử
=OmniAskWithSkill("1", A1)            ' Chạy Skill theo tên hoặc số thứ tự
=HF_AIMemoriesHF(A1)                  ' Chat HuggingFace có lưu lịch sử
=NXA_askGemini(A1)                    ' Hỏi Gemini AI
=NXA_Translator(A1, "vi")             ' Dịch bằng Gemini AI
```

---

## Quyền riêng tư dữ liệu

Toàn bộ API Key, Skill và lịch sử hội thoại AI của bạn được lưu **100% cục bộ trên máy tính cá nhân** tại thư mục `Documents\ChatLogs` (bạn có thể nhấn nút **Dữ liệu AI** trên Ribbon để mở trực tiếp thư mục này).
