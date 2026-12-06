# Nihongo Note — Học tiếng Nhật N5 ~ N2

Web tĩnh (1 file `index.html` duy nhất, không cần build, không cần server) hỗ trợ **tự học tiếng Nhật**:

- **Kanji: N5 — 103 chữ, N4 — 409 chữ, N3 — 370 chữ, N2 — 750 chữ** (tổng **1.632 chữ**), chia theo **chủ đề** và **tuần học** (số tuần theo cấp: N5 — 6 tuần, N4 — 10 tuần, N3 — 7 tuần, N2 — 12 tuần). Quy mô mục tiêu theo Kanji Look & Learn (N5–N4: 512 chữ), Nihongo Soumatome Kanji N3 (~370) và N2 (~700–800); việc chọn chữ đối chiếu chéo dữ liệu mở KANJIDIC2 + danh sách JLPT Waller/tanos (CC BY); toàn bộ nội dung tiếng Việt (Hán-Việt, nghĩa, gợi nhớ, ví dụ) tự biên soạn, không trích từ các sách trên.
- Mỗi chữ có: âm Hán-Việt, On/Kun, số nét, bộ/cấu tạo, nghĩa tiếng Việt, mẹo nhớ, ít nhất 2 từ ghép (kèm cách đọc + nghĩa), 1 câu ví dụ **và bản dịch tiếng Việt**.
- **Ôn tập SRS (lặp lại ngắt quãng)**: phiên học gồm xem chi tiết → flashcard tự chấm 4 mức (Quên/Khó/Được/Dễ) → gõ cách đọc hiragana. Tiến độ, lịch ôn, chuỗi ngày học (streak) và sổ tay đều lưu bằng `localStorage` trên trình duyệt.
- **Luyện thi theo cấu trúc JLPT** (ở các sub-tab Ôn tập — xem cấu trúc tab bên dưới): chọn cấp độ trước, rồi chọn một trong hai chế độ —
  - **Luyện theo dạng bài**: làm từng câu, có giải thích ngay sau mỗi câu. Đủ các dạng của đề thật: *文字・語彙* (đọc cách đọc Kanji, chọn chữ Kanji, điền từ theo ngữ cảnh, diễn đạt lại 言い換え, cách dùng/cụm từ đi kèm), *文法* (chọn dạng ngữ pháp, sắp xếp câu ★ kiểu 文の組み立て, ngữ pháp trong đoạn văn 文章の文法), *読解* (đọc hiểu), *聴解* (nghe hiểu bằng TTS). Có thể chọn một dạng cụ thể hoặc “trộn tất cả”. Câu hỏi được sinh tự động từ chính dữ liệu Kanji/từ vựng/ngữ pháp của web.
  - **Thi thử mini**: đề rút gọn giữ đúng thứ tự & tỉ lệ dạng bài JLPT — 文字・語彙 10 câu · 文法 8 câu · 読解 2 bài (4–6 câu) · 聴解 4 câu (tổng ~26–28 câu), bấm giờ (N5/N4: 25 phút, N3/N2: 35 phút, hết giờ tự nộp), không hiện đáp án trong lúc thi. Nộp bài xong có báo cáo % từng phần, mốc “đạt” mô phỏng (toàn bài ≥ 60% và mỗi phần ≥ 40%, phỏng theo cách JLPT xét điểm sàn từng phần — đây là ước lượng thu nhỏ để tự luyện, **không phải** thang điểm chính thức), phần chữa bài chi tiết kèm giải thích, và **lịch sử thi** lưu trong cùng `localStorage`.
  - **Ngân hàng đọc hiểu & nghe hiểu tự biên soạn**: 12 đoạn văn đọc hiểu (3 đoạn/cấp, mỗi đoạn 2–3 câu hỏi, có bản dịch tiếng Việt hiện ở phần chữa bài) và 20 câu nghe (5 câu/cấp: chọn nghĩa đúng / chọn câu đáp phù hợp), phát âm bằng TTS ja-JP của trình duyệt; script chỉ hiện khi xem lại đáp án.
- **Tra cứu Kanji**: tìm kiếm theo chữ / Hán-Việt (gõ không dấu cũng được) / nghĩa / On-Kun, lọc theo Cấp độ → Tuần → Chủ đề, xem chi tiết có phát âm TTS (ja-JP) và khung tập viết tự do.
- **214 bộ thủ Kangxi** chia 8 nhóm, có tìm kiếm và lọc bộ cốt lõi (đánh dấu ★).
- **Từ vựng N5–N2: 1.417 từ** (N5 — 374, N4 — 311, N3 — 367, N2 — 365), nhóm theo **chủ đề** (N5: 10 chủ đề, N4: 9, N3: 11, N2: 11), lọc theo Cấp độ → Chủ đề, có ô tìm kiếm. Mỗi từ có cách đọc, từ loại, nghĩa tiếng Việt, cụm từ đi kèm và 1 câu ví dụ kèm bản dịch.
- **Ngữ pháp N5–N2: 317 mẫu** (N5 — 64, N4 — 71, N3 — 76, N2 — 106), mỗi mẫu có cấu trúc kết hợp, nghĩa, ghi chú sắc thái tiếng Việt và ví dụ song ngữ; lọc theo cấp độ + tìm kiếm.
- Giao diện tiếng Việt, có **chế độ tối**, bật/tắt bản dịch ví dụ, dùng tốt trên điện thoại (thanh điều hướng dưới) và máy tính (sidebar).
- **Cấu trúc tab chính** (theo đúng thứ tự này ở cả sidebar và thanh điều hướng dưới): **Dashboard → Kanji → Từ vựng → Ngữ pháp → Sổ tay → Cài đặt**.
  - **Kanji** có 3 sub-tab: **Bộ thủ** · **Theo cấp** (tra cứu/lọc Tuần–Chủ đề) · **Ôn tập** (flashcard SRS, gõ cách đọc, các dạng bài đọc Kanji/chọn chữ).
  - **Từ vựng** có 2 sub-tab: **Lý thuyết** (tra cứu theo cấp/chủ đề) · **Ôn tập** (các dạng bài *文字・語彙 — Moji-Goi*: điền từ, diễn đạt lại, cách dùng).
  - **Ngữ pháp** có 2 sub-tab: **Lý thuyết** (tra cứu mẫu câu) · **Ôn tập** (các dạng bài *文法 — Bunpou*: chọn dạng, sắp xếp câu ★, ngữ pháp đoạn văn).
  - Panel luyện tập là **một panel dùng chung**: từ sub-tab Ôn tập của Từ vựng/Ngữ pháp có nút mở panel đầy đủ (trộn tất cả 10 dạng bài, đọc hiểu, nghe hiểu, thi thử mini) — panel này nằm ở Kanji → Ôn tập và được liên kết sang, không nhân đôi.
  - Các sub-tab nằm **ngay trong sidebar bên trái**, lồng dưới tab chính tương ứng (chỉ khối của mục đang mở mới xổ xuống); trên điện thoại (sidebar ẩn) sub-tab hiện thành một hàng gọn ở đầu nội dung. Vùng nội dung chính không còn thanh sub-tab nữa.
  - **Sổ tay** chỉ còn ghi chú cá nhân. Mọi công tắc hiển thị (chế độ tối, hiện bản dịch ví dụ) và quản lý khóa PIN nằm ở tab **Cài đặt**; sidebar bên trái chỉ còn điều hướng.
  - Dấu **★** (cốt lõi) được tô **vàng gold (#FFB300)** cho dễ nhìn — áp dụng ở huy hiệu bộ thủ, chip lọc “★ Cốt lõi”, dòng chú giải ở Dashboard và cả vị trí ★ trong câu hỏi sắp xếp câu.
  - **Nhãn giao diện được rút gọn** (icon + tối đa ~2 từ) cho đỡ rối; nhãn đầy đủ vẫn còn trong `title` (di chuột/chạm giữ để xem). Bảng đối chiếu cũ → mới:

    | Khu vực | Nhãn cũ | Nhãn mới |
    |---|---|---|
    | Huy hiệu trạng thái (thẻ Kanji + Dashboard) | Đang học | ▶ Learning |
    | | Đã thuộc | ✓ Done |
    | | Đến hạn ôn | ↻ Due |
    | Sub-tab Kanji | Bộ thủ (214) | Bộ thủ |
    | | Kanji theo cấp độ | Theo cấp |
    | Sub-tab Từ vựng / Ngữ pháp | Ôn tập (Moji-Goi) / Ôn tập (Bunpou) | Ôn tập |
    | Tab chế độ ôn tập | Luyện theo dạng bài | Luyện tập |
    | | Thi thử mini | Thi thử |
    | Nút Dashboard | Ôn ngay | ↻ Ôn |
    | | Học / ôn N5… | Học N5… |
    | | Xem danh sách | Danh sách |
    | | Học tuần này | Học |
    | Nút phiên học | Bắt đầu phiên (đến hạn + chữ mới) | ▶ Bắt đầu |
    | Chip phạm vi luyện tập | Đủ 10 dạng + Đọc/Nghe | 🌐 Full 10 dạng |
    | Dạng bài (chip + nhãn câu hỏi) | Chọn chữ Kanji | Chọn chữ |
    | | Đọc cách đọc Kanji | Đọc Kanji |
    | | Điền từ theo ngữ cảnh | Điền từ |
    | | Cách dùng / cụm từ · Cách dùng — cụm từ đi kèm | Cách dùng |
    | | Chọn dạng ngữ pháp | Chọn dạng |
    | | Ngữ pháp trong đoạn văn | Ngữ pháp đoạn văn |
    | Đầu mục phần thi | Phần 1 — 文字・語彙（Chữ & từ vựng）… | P1 · 文字・語彙 … |
    | Cài đặt | Chế độ tối | 🌙 Dark mode |
    | | Hiện bản dịch ví dụ | Dịch ví dụ |
    | Modal chi tiết Kanji | Âm On / Âm Kun / Số nét / Bộ / cấu tạo / Trạng thái SRS | On / Kun / Nét / Bộ / SRS |
    | | Nghe phát âm · Lưu sổ tay · Xóa khung vẽ | 🔊 Nghe · 📓 Lưu · 🧹 Xóa |
    | Đếm số mục | Hiển thị X/Y chữ (bộ) | X/Y chữ (bộ) |
    | Bộ lọc | Tất cả các tuần | Tất cả tuần |

## Cách dùng với GitHub Pages

Repo này chỉ gồm `index.html` + `README.md` nên GitHub Pages phục vụ trực tiếp:

1. Vào **Settings → Pages** của repo.
2. Source: **Deploy from a branch**, chọn branch `main`, thư mục `/ (root)`.
3. Lưu — sau ~1 phút web có địa chỉ `https://<tên-user>.github.io/Kanji/`.

Mở `index.html` trực tiếp bằng trình duyệt (file://) cũng chạy được, trừ phát âm TTS phụ thuộc trình duyệt.

## Khóa PIN — một mã duy nhất do admin đặt

- **Một mã PIN cho mọi máy:** web dùng **một mã PIN duy nhất do admin (chủ web) tạo** — mở web bằng máy/trình duyệt nào cũng chỉ cần nhập đúng mã PIN đó là vào được. Không còn cơ chế mỗi máy tự đặt PIN, **không có nút “Bỏ qua”** và không có tự đặt lại PIN ở màn hình khóa.
- **Cách lưu:** mã PIN được admin nhúng sẵn vào file `index.html` dưới dạng **hash SHA-256 kèm salt** (hằng số `APP_PIN` trong mã nguồn) — file web không chứa PIN gốc. Kiểm chứng PIN chạy ngay trên trình duyệt (ưu tiên `crypto.subtle`, dự phòng bằng SHA-256 thuần JS cho cùng một kết quả).
- **Theo phiên trình duyệt:** nhập đúng PIN một lần thì trong cùng phiên (session) không bị hỏi lại khi tải lại trang/chuyển mục; đóng trình duyệt mở lại (phiên mới) sẽ bị hỏi lại. Nhập sai 5 lần liên tiếp thì khóa tạm 30 giây. Trong tab **Cài đặt** có trạng thái khóa và nút **“Khóa ngay”** để khóa lại tức thì.
- **Đổi / quên PIN:** muốn đổi PIN, admin phải **cập nhật lại hằng số `APP_PIN` trong file web** (không đổi PIN ngay trong trang được). Người dùng quên PIN thì **liên hệ admin để được cấp lại** — màn hình khóa ghi rõ điều này.
- **Nói thẳng về mức bảo vệ:** đây là khóa “lịch sự” để người khác cầm máy bạn không mở web xem ngay được — **không phải bảo mật thật**. Toàn bộ dữ liệu bài học nằm ngay trong file web, người rành kỹ thuật vẫn vượt qua được; đừng dùng PIN trùng với mật khẩu quan trọng nào.
- *Ghi chú nâng cấp:* bản trước từng có PIN theo từng máy (lưu ở `localStorage` khóa `nihongoNotePinV1`) — bản này tự dọn dẹp record cũ đó khi khởi động và không dùng nữa; dữ liệu học ở `nihongoNoteV2` không bị ảnh hưởng.

## Nguồn dữ liệu & ghi công

- **Danh sách Kanji theo cấp**: quy mô mục tiêu theo **Kanji Look & Learn** (N5–N4: 512 chữ), **Nihongo Soumatome Kanji N3** (~370 chữ) và **N2** (~700–800 chữ, bản này lấy 750). Việc chọn chữ đối chiếu chéo dữ liệu mở **KANJIDIC2** + danh sách JLPT **Waller/tanos** (CC BY): ưu tiên các chữ còn thiếu trong danh sách Waller/tanos đúng cấp, phần còn lại lấy chữ Jōyō theo cấp học kyōiku và tần suất báo chí trong KANJIDIC2. Nền 1.023 chữ đầu giữ nguyên phân cấp JLPT truyền thống (Test Content Specifications cũ trong KANJIDIC2) và không đổi vị trí để không xáo trộn tiến độ học đã lưu; 609 chữ bổ sung xếp vào các tuần nối tiếp (N4 tuần 7–10, N3 tuần 7, N2 tuần 7–12). JLPT không công bố danh sách chính thức từ sau 2010, nên mọi danh sách hiện hành đều là tái cấu trúc cộng đồng. Toàn bộ nội dung tiếng Việt (Hán-Việt, nghĩa, gợi nhớ, ví dụ) tự biên soạn, **không trích từ các sách trên**.
- **Âm On/Kun, số nét, số hiệu bộ thủ**: **KANJIDIC2** (EDRDG — Electronic Dictionary Research and Development Group), qua bản JSON của dự án jmdict-simplified, và đối chiếu với **kanjiapi.dev**.
- **214 bộ thủ**: dữ liệu gốc của tác giả web (bản Nihongo Note trước).
- **Từ vựng & ngữ pháp**: gồm 13 từ + 9 mẫu gốc của tác giả web, phần còn lại do Nihongo Note tự biên soạn. **Phạm vi** từ/mẫu theo các bộ giáo trình phổ biến (Minna no Nihongo, Soumatome, Shinkanzen Master) — danh sách từ và mẫu ngữ pháp là dữ kiện phạm vi học; toàn bộ nghĩa tiếng Việt, ghi chú sắc thái, cụm từ đi kèm, câu ví dụ và bản dịch đều tự viết, **không sao chép** nguyên văn câu ví dụ/giải thích của bất kỳ giáo trình nào.
- **Đoạn văn đọc hiểu, câu nghe và câu hỏi luyện thi**: toàn bộ do Nihongo Note tự biên soạn (không trích từ đề thi JLPT hay giáo trình); đáp án phần nghe/đọc được kiểm chứng bằng bộ kiểm tra tự động (mỗi câu sinh ra đều có đúng một đáp án, đủ 4 lựa chọn không trùng).
- **Âm Hán-Việt, nghĩa tiếng Việt, câu ví dụ, bản dịch và mẹo nhớ**: do Nihongo Note tự biên soạn. Nội dung **không sao chép** nguyên văn câu ví dụ/giải thích của bất kỳ giáo trình nào (Soumatome, Kanji Look & Learn chỉ là tham chiếu về nhịp học và phân nhóm chủ đề).

Dữ liệu từ điển EDRDG được dùng theo giấy phép Creative Commons Attribution-ShareAlike (CC BY-SA).

## Ghi chú kỹ thuật

- Toàn bộ CSS/JS nằm trong `index.html` (không phụ thuộc Tailwind CDN để chạy offline ổn định); chỉ font chữ (Be Vietnam Pro, Noto Sans JP) tải từ Google Fonts và có font dự phòng hệ thống.
- Dữ liệu học lưu ở `localStorage` khóa `nihongoNoteV2` — đổi máy/trình duyệt sẽ không mang theo tiến độ.
