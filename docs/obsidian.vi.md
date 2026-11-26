# Dùng Obsidian quản lý Hermes

Obsidian hoạt động trên **markdown + wikilink**, rất hợp với cách Hermes lưu kiến thức dạng văn bản.
Quản lý agent qua vault = mở vault trong Obsidian, duyệt cấu trúc, và để agent ghi/học theo các ghi chú.

## 1. Cấu trúc vault gợi ý

```
~/.hermes/company/<Tên Brain>/
├── Hermes Company.md              # nơi gom liên kết chính, chỉ mục
└── Profiles/<vai-trò>/
    ├── SOUL.md                    # vai trò + cách làm việc của từng agent
    └── Sessions/
        └── <session-id>.md        # checkpoint “Điểm tiếp tục” riêng từng phiên
```

> Toàn bộ nằm trong `~/.hermes/company/` — agent đọc/ghi cùng Obsidian mà không cần sao chép dữ liệu.

## 2. Checkpoint “Điểm tiếp tục”

Mỗi giai đoạn kết thúc, agent cập nhật 1 file checkpoint có dạng:

```markdown
# Điểm tiếp tục
## Kết quả đã xác nhận
- (a) ... bằng chứng: <đường dẫn / lệnh>
- (b) ...
## Bước tiếp theo
1. ...
2. ...
## Rủi ro
- ...
```

Quy tắc: **cập nhật khi đổi giai đoạn**, ghi rõ kết quả + bằng chứng + bước tiếp. Mở phiên sau
chỉ cần đọc checkpoint là nắm ngay trạng thái.

## 3. Liên kết bằng wikilink

Dùng `[[Tên ghi chú]]` để nối mạng tri thức giống đồ thị Obsidian:

```markdown
Xem [[Hermes Company]] và [[cost.vi]] cho phần cấu hình.
```

Wikilink giúp Obsidian vẽ **graph view** — nhìn thấy các module/nhiệm vụ liên quan, và để agent
“đối chiếu nguồn trước khi dùng”.

## 4. Đối chiếu nguồn trước khi dùng

Trước khi agent hành động theo một ghi chú: mở ghi chú gốc, xem nguồn được ghi trong frontmatter
(ví dụ `Nguồn: ~/.hermes/profiles/<tên>/SOUL.md`), **đối chiếu trước khi dùng** — không tin ghi chú tóm tắt một cách mù quáng.

## 5. Điều khiển tác vụ từ vault

- **Bộ nhớ / skills**: ghi nhớ quy tắc vào `SOUL.md`/`config`; Obsidian chỉ để xem.
- **Kanban / cron / lịch**: Hermes có kanban riêng (`~/.hermes/kanban`), cron; dùng ghi chú trong vault
  làm checklist dẫn cho agent, không cần plugin plugin riêng.
- **An toàn**: vault chứa thông tin công ty/đội — chỉ mở vault trong Obsidian khi cần; không đẩy vault
  lên repo công khai.

## 6. Mẹo nhỏ

- Đặt tên file checkpoint gắn `session-id` để không trùng.
- Ghi “đã xong + bằng chứng” ngắn gọn, không lặp đề.
- Nếu ghi chú **hết hạn/sai**, cập nhật luôn — đừng để agent tiếp tục dùng thông tin cũ.