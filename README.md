# Nihongo Note — Học tiếng Nhật N5 ~ N2

Web tĩnh (1 file `index.html` duy nhất, không cần build, không cần server) hỗ trợ **tự học tiếng Nhật**:

- **Kanji cốt lõi đầy đủ theo phân cấp JLPT truyền thống: N5 — 103 chữ, N4 — 181 chữ, N3 — 324 chữ, N2 — 415 chữ** (tổng **1.023 chữ**), chia theo **chủ đề** và **tuần học** (6 tuần/cấp, nhịp kiểu Soumatome; nhóm chủ đề tham chiếu cách chia bài của Kanji Look & Learn).
- Mỗi chữ có: âm Hán-Việt, On/Kun, số nét, bộ/cấu tạo, nghĩa tiếng Việt, mẹo nhớ, ít nhất 2 từ ghép (kèm cách đọc + nghĩa), 1 câu ví dụ **và bản dịch tiếng Việt**.
- **Ôn tập SRS (lặp lại ngắt quãng)**: phiên học gồm xem chi tiết → flashcard tự chấm 4 mức (Quên/Khó/Được/Dễ) → gõ cách đọc hiragana → quiz Moji-Goi sinh tự động từ toàn bộ dữ liệu. Tiến độ, lịch ôn, chuỗi ngày học (streak) và sổ tay đều lưu bằng `localStorage` trên trình duyệt.
- **Tra cứu Kanji**: tìm kiếm theo chữ / Hán-Việt (gõ không dấu cũng được) / nghĩa / On-Kun, lọc theo Cấp độ → Tuần → Chủ đề, xem chi tiết có phát âm TTS (ja-JP) và khung tập viết tự do.
- **214 bộ thủ Kangxi** chia 8 nhóm, có tìm kiếm và lọc bộ cốt lõi (đánh dấu ★).
- **Từ vựng N5–N2: 1.417 từ** (N5 — 374, N4 — 311, N3 — 367, N2 — 365), nhóm theo **chủ đề** (N5: 10 chủ đề, N4: 9, N3: 11, N2: 11), lọc theo Cấp độ → Chủ đề, có ô tìm kiếm. Mỗi từ có cách đọc, từ loại, nghĩa tiếng Việt, cụm từ đi kèm và 1 câu ví dụ kèm bản dịch.
- **Ngữ pháp N5–N2: 317 mẫu** (N5 — 64, N4 — 71, N3 — 76, N2 — 106), mỗi mẫu có cấu trúc kết hợp, nghĩa, ghi chú sắc thái tiếng Việt và ví dụ song ngữ; lọc theo cấp độ + tìm kiếm.
- Giao diện tiếng Việt, có **chế độ tối**, bật/tắt bản dịch ví dụ, dùng tốt trên điện thoại (thanh điều hướng dưới) và máy tính (sidebar).

## Cách dùng với GitHub Pages

Repo này chỉ gồm `index.html` + `README.md` nên GitHub Pages phục vụ trực tiếp:

1. Vào **Settings → Pages** của repo.
2. Source: **Deploy from a branch**, chọn branch `main`, thư mục `/ (root)`.
3. Lưu — sau ~1 phút web có địa chỉ `https://<tên-user>.github.io/Kanji/`.

Mở `index.html` trực tiếp bằng trình duyệt (file://) cũng chạy được, trừ phát âm TTS phụ thuộc trình duyệt.

## Nguồn dữ liệu & ghi công

- **Danh sách Kanji theo cấp JLPT**: phân cấp theo bảng **Test Content Specifications** của JLPT truyền thống (thứ tự chữ N3: số 285–608, N2: số 609–1023, tổng tích lũy 1.023 chữ), đối chiếu chéo 100% với trường cấp độ JLPT cũ của **KANJIDIC2**. JLPT không công bố danh sách chính thức từ sau 2010, nên mọi danh sách hiện hành đều là tái cấu trúc cộng đồng; bản này giữ cùng một hệ phân cấp cho cả bốn cấp để tránh trùng/thiếu chữ giữa các cấp.
- **Âm On/Kun, số nét, số hiệu bộ thủ**: **KANJIDIC2** (EDRDG — Electronic Dictionary Research and Development Group), qua bản JSON của dự án jmdict-simplified, và đối chiếu với **kanjiapi.dev**.
- **214 bộ thủ**: dữ liệu gốc của tác giả web (bản Nihongo Note trước).
- **Từ vựng & ngữ pháp**: gồm 13 từ + 9 mẫu gốc của tác giả web, phần còn lại do Nihongo Note tự biên soạn. **Phạm vi** từ/mẫu theo các bộ giáo trình phổ biến (Minna no Nihongo, Soumatome, Shinkanzen Master) — danh sách từ và mẫu ngữ pháp là dữ kiện phạm vi học; toàn bộ nghĩa tiếng Việt, ghi chú sắc thái, cụm từ đi kèm, câu ví dụ và bản dịch đều tự viết, **không sao chép** nguyên văn câu ví dụ/giải thích của bất kỳ giáo trình nào.
- **Âm Hán-Việt, nghĩa tiếng Việt, câu ví dụ, bản dịch và mẹo nhớ**: do Nihongo Note tự biên soạn. Nội dung **không sao chép** nguyên văn câu ví dụ/giải thích của bất kỳ giáo trình nào (Soumatome, Kanji Look & Learn chỉ là tham chiếu về nhịp học và phân nhóm chủ đề).

Dữ liệu từ điển EDRDG được dùng theo giấy phép Creative Commons Attribution-ShareAlike (CC BY-SA).

## Ghi chú kỹ thuật

- Toàn bộ CSS/JS nằm trong `index.html` (không phụ thuộc Tailwind CDN để chạy offline ổn định); chỉ font chữ (Be Vietnam Pro, Noto Sans JP) tải từ Google Fonts và có font dự phòng hệ thống.
- Dữ liệu học lưu ở `localStorage` khóa `nihongoNoteV2` — đổi máy/trình duyệt sẽ không mang theo tiến độ.
