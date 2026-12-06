# Nihongo Note — Học tiếng Nhật N5 ~ N2

Web tĩnh (1 file `index.html` duy nhất, không cần build, không cần server) hỗ trợ **tự học tiếng Nhật**:

- **Kanji cốt lõi đầy đủ theo JLPT thang mới: N5 — 103 chữ, N4 — 181 chữ** (tổng 284 chữ), chia theo **chủ đề** và **tuần học** (6 tuần/cấp, nhịp kiểu Soumatome; nhóm chủ đề tham chiếu cách chia bài của Kanji Look & Learn). N3/N2 đang bổ sung.
- Mỗi chữ có: âm Hán-Việt, On/Kun, số nét, bộ/cấu tạo, nghĩa tiếng Việt, mẹo nhớ, ít nhất 2 từ ghép (kèm cách đọc + nghĩa), 1 câu ví dụ **và bản dịch tiếng Việt**.
- **Ôn tập SRS (lặp lại ngắt quãng)**: phiên học gồm xem chi tiết → flashcard tự chấm 4 mức (Quên/Khó/Được/Dễ) → gõ cách đọc hiragana → quiz Moji-Goi sinh tự động từ toàn bộ dữ liệu. Tiến độ, lịch ôn, chuỗi ngày học (streak) và sổ tay đều lưu bằng `localStorage` trên trình duyệt.
- **Tra cứu Kanji**: tìm kiếm theo chữ / Hán-Việt (gõ không dấu cũng được) / nghĩa / On-Kun, lọc theo Cấp độ → Tuần → Chủ đề, xem chi tiết có phát âm TTS (ja-JP) và khung tập viết tự do.
- **214 bộ thủ Kangxi** chia 8 nhóm, có tìm kiếm và lọc bộ cốt lõi.
- **Từ vựng & ngữ pháp N5–N2** (dữ liệu gốc, đang bổ sung tiếp), có ô tìm kiếm.
- Giao diện tiếng Việt, có **chế độ tối**, bật/tắt bản dịch ví dụ, dùng tốt trên điện thoại (thanh điều hướng dưới) và máy tính (sidebar).

## Cách dùng với GitHub Pages

Repo này chỉ gồm `index.html` + `README.md` nên GitHub Pages phục vụ trực tiếp:

1. Vào **Settings → Pages** của repo.
2. Source: **Deploy from a branch**, chọn branch `main`, thư mục `/ (root)`.
3. Lưu — sau ~1 phút web có địa chỉ `https://<tên-user>.github.io/Kanji/`.

Mở `index.html` trực tiếp bằng trình duyệt (file://) cũng chạy được, trừ phát âm TTS phụ thuộc trình duyệt.

## Nguồn dữ liệu & ghi công

- **Danh sách Kanji theo cấp JLPT**: danh sách JLPT thang mới (N5: 103, N4: 181) của dự án **Tagaini Jisho** (nguồn tanos.co.uk / Jonathan Waller). JLPT không công bố danh sách chính thức từ sau 2010; đây là danh sách cộng đồng được dùng rộng rãi (cùng hệ với Jisho.org).
- **Âm On/Kun, số nét, số hiệu bộ thủ**: **KANJIDIC2** (EDRDG — Electronic Dictionary Research and Development Group), qua bản JSON của dự án jmdict-simplified, và đối chiếu với **kanjiapi.dev**.
- **214 bộ thủ, từ vựng, ngữ pháp**: dữ liệu gốc của tác giả web (bản Nihongo Note trước).
- **Âm Hán-Việt, nghĩa tiếng Việt, câu ví dụ, bản dịch và mẹo nhớ**: do Nihongo Note tự biên soạn. Nội dung **không sao chép** nguyên văn câu ví dụ/giải thích của bất kỳ giáo trình nào (Soumatome, Kanji Look & Learn chỉ là tham chiếu về nhịp học và phân nhóm chủ đề).

Dữ liệu từ điển EDRDG được dùng theo giấy phép Creative Commons Attribution-ShareAlike (CC BY-SA).

## Ghi chú kỹ thuật

- Toàn bộ CSS/JS nằm trong `index.html` (không phụ thuộc Tailwind CDN để chạy offline ổn định); chỉ font chữ (Be Vietnam Pro, Noto Sans JP) tải từ Google Fonts và có font dự phòng hệ thống.
- Dữ liệu học lưu ở `localStorage` khóa `nihongoNoteV2` — đổi máy/trình duyệt sẽ không mang theo tiến độ.
