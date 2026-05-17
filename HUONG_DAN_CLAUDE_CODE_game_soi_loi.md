# Hướng dẫn dựng game "Soi Lỗi Tư Vấn" — copy sang Claude Code

> Cách dùng: mở Claude Code trong một thư mục mới (ví dụ `~/Documents/soi-loi-tu-van`), rồi dán **toàn bộ** file này vào làm prompt đầu tiên. Mọi quyết định thiết kế đã chốt sẵn — Claude Code không cần hỏi lại.

---

## 1. Bối cảnh & mục tiêu

Tôi cần một web game tên **"Soi Lỗi Tư Vấn"** dùng trong một buổi đào tạo online ~2 giờ cho khoảng 50 tư vấn viên phát triển bền vững (ESG) đã có kinh nghiệm. Game chơi ở Phần 2 của buổi ("Sai ở đâu?").

Cơ chế cốt lõi: hiển thị một **bản tư vấn ESG nghe hợp lý nhưng có lỗi**, người chơi phải **chọn hết các ô là lỗi sai**. Chọn đúng được cộng điểm, chọn nhầm ô "nhiễu/bẫy" bị trừ điểm. Sau mỗi màn hiện đáp án + giải thích ngay.

**Quyết định đã chốt (không cần hỏi lại):**
- 4 màn = 4 tình huống (nội dung đầy đủ ở mục 5 bên dưới)
- Chọn đúng lỗi: **+10 điểm**. Chọn nhầm ô nhiễu/bẫy: **−7 điểm**
- Người chơi **tự nhập tên thật** ở đầu game
- **Giải thích đáp án ngay sau mỗi màn** (không dồn cuối)
- **KHÔNG có bảng xếp hạng chung / không backend / không lưu trữ gì cả.** Game chạy hoàn toàn offline trên máy người chơi. Cuối game hiện **màn kết quả thiết kế đẹp để chụp màn hình** — học viên chụp gửi cho giảng viên qua chat Zoom. Đây là quyết định có chủ đích để tránh rủi ro kỹ thuật khi 50 người chơi cùng lúc.

---

## 2. Yêu cầu kỹ thuật

- **Một file `index.html` duy nhất**, chạy được khi mở trực tiếp bằng trình duyệt (double-click hoặc kéo vào browser), KHÔNG cần server, KHÔNG cần build, KHÔNG cần internet sau khi load font lần đầu.
- React + ReactDOM qua CDN, Babel standalone để viết JSX inline trong `<script type="text/babel">`. (Hoặc viết vanilla JS thuần nếu bạn thấy gọn hơn — miễn là 1 file, mở là chạy.)
- **Tuyệt đối không dùng** `localStorage`, `sessionStorage`, `window.storage`, fetch, hay bất kỳ API mạng/lưu trữ nào. Toàn bộ state giữ trong React state/biến JS, mất khi reload là chấp nhận được.
- Phải chạy tốt trên **màn hình điện thoại** (đa số học viên chơi bằng điện thoại trong lúc họp Zoom trên máy tính). Responsive, chữ đủ to, nút bấm đủ lớn cho ngón tay.
- Toàn bộ nội dung tiếng Việt, có dấu đầy đủ, encoding UTF-8.
- Sau khi dựng xong: chạy thử bằng cách mở file trong trình duyệt, tự bấm qua hết 4 màn + màn kết quả, kiểm tra không có lỗi console, rồi báo lại cho tôi. Nếu có thể, deploy luôn lên Vercel/Netlify và đưa tôi link (game tĩnh, deploy rất nhanh).

---

## 3. Luồng màn hình

**(A) Màn intro:**
- Tên game "Soi Lỗi Tư Vấn", một câu mô tả: *"4 bản tư vấn nghe rất hợp lý. Nhiệm vụ: tìm hết chỗ sai."*
- Hộp luật chơi 3 dòng: (+10 chọn đúng lỗi; −7 chọn nhầm ô nhiễu/bẫy; sau mỗi màn có giải thích ngay)
- Ô nhập tên (bắt buộc, tối thiểu 2 ký tự, tối đa ~28 ký tự)
- Nút "Bắt đầu soi lỗi →"

**(B) Màn chơi (lặp 4 lần):**
- Thanh tiến độ 4 chấm + điểm hiện tại ở góc
- Tên ngành (nhãn nhỏ) + tiêu đề tình huống
- Khung "bản tư vấn" (đoạn `advice`) — nền đậm, chữ nghiêng, nổi bật như một trích dẫn
- Hướng dẫn: *"Chọn HẾT các ô bạn cho là lỗi sai. Chọn đúng +10, chọn nhầm −7."*
- Danh sách 6 ô (checkbox lớn), người chơi tích nhiều ô tùy ý
- Nút "Nộp đáp án (đã chọn N)" — disable khi chưa chọn ô nào
- Sau khi nộp: **reveal** — mỗi ô đổi màu:
  - Chọn đúng (là lỗi thật): xanh lá, tag "+10"
  - Chọn nhầm (ô nhiễu/bẫy): đỏ, tag "−7"
  - Bỏ sót (lỗi thật mà không chọn): viền nét đứt, tag "bỏ sót"
  - Hiện `e` (giải thích) ngay dưới mỗi ô
- Hiện "+X / −X điểm màn này" + nút "Màn tiếp theo →" (màn cuối: "Xem kết quả →")

**(C) Màn kết quả (quan trọng — thiết kế để CHỤP MÀN HÌNH):**
- Một "thẻ kết quả" (card) đẹp, gọn trong một khung, chứa:
  - Tên game + **tên người chơi** (to, rõ)
  - Ngày giờ hoàn thành
  - **Điểm tổng** cỡ rất lớn + "/ tối đa N điểm · X%"
  - Một câu nhận xét theo % điểm (xem hàm `scoreColorRank` ở mục 5)
  - **Breakdown 4 dòng**: mỗi dòng "Màn i · NGÀNH" + điểm màn đó (+/−)
  - Dòng chân: "Chương trình nâng cao năng lực Tư vấn viên PTBV · MCG"
- Bên dưới card: dòng kêu gọi nổi bật "📸 Chụp màn hình khung trên và gửi cho giảng viên"
- Nút "Chơi lại" (quay về intro)

---

## 4. Hệ thiết kế (bám brand MCG cho đồng bộ với slide buổi học)

Dùng CSS variables:

```
--navy:#1B4332;      /* tiêu đề, nền đậm */
--teal:#2D6A4F;      /* đúng / tích cực */
--teal-light:#52B788;
--red:#BC4749;       /* sai / cảnh báo */
--cream:#FAEDCD;     /* nền nhấn */
--paper:#FBF8F1;     /* nền trang */
--ink:#1B2820;       /* chữ thường */
--muted:#6C757D;     /* chữ phụ */
--line:#E3DCC9;      /* viền */
--gold:#D4A53D;      /* điểm nhấn, mốc */
```

- Font: tiêu đề dùng **Bitter** (serif), thân dùng **Barlow** — load từ Google Fonts. Tránh font generic (Inter, Roboto, Arial).
- Phong cách: editorial/tư vấn chuyên nghiệp, sạch, có chiều sâu (bóng đổ nhẹ, viền mảnh, nền có gradient rất nhẹ), KHÔNG lòe loẹt, KHÔNG kiểu "AI slop". Đối tượng là chuyên gia — nghiêm túc nhưng có cá tính.
- Có micro-interaction nhẹ khi đổi màn (fade/slide vào). Không lạm dụng animation.

---

## 5. NỘI DUNG GAME (dùng nguyên văn, không sửa câu chữ)

Cấu trúc dữ liệu mỗi tình huống: `industry`, `title`, `advice`, và mảng `options` gồm 6 ô; mỗi ô có `t` (text hiển thị), `correct` (true = lỗi thật cần chọn / false = ô nhiễu hoặc bẫy KHÔNG nên chọn), `e` (giải thích, cho phép thẻ `<b>` in đậm).

Hằng số điểm: `PT_CORRECT = 10`, `PT_WRONG = -7`.

`maxScore` = tổng số ô `correct:true` của cả 4 màn × 10.

Hàm nhận xét theo điểm:
```js
function scoreColorRank(score, maxScore){
  const pct = score / maxScore;
  if (pct >= 0.85) return "Bậc thầy soi lỗi — tư vấn của bạn khó ai cãi.";
  if (pct >= 0.65) return "Con mắt nghề tốt — vẫn còn vài điểm mù.";
  if (pct >= 0.40) return "Tạm ổn — nhưng khách hàng thật sẽ không tha những lỗi vừa rồi.";
  if (pct >= 0.15) return "Cần soi kỹ hơn — đây đúng là lý do có buổi hôm nay.";
  return "Điểm mù còn nhiều — tin tốt: giờ bạn đã thấy chúng.";
}
```

### Tình huống 1 — Ngành DỆT MAY
**Tiêu đề:** Tình huống 1 — DN dệt nhuộm

**Bản tư vấn (advice):** "Khách hàng là DN dệt nhuộm 600 lao động, xuất 70% sang EU. Tư vấn viên đề xuất: ưu tiên số 1 là lắp điện mặt trời áp mái để giảm Phạm vi 2 và 'xanh hóa thương hiệu'; song song làm báo cáo phát thải toàn vòng đời sản phẩm để chủ động trước CBAM; chứng nhận ISO 14001 là đủ để buyer EU yên tâm."

| # | Ô (t) | correct | Giải thích (e) |
|---|-------|---------|----------------|
| 1 | Ưu tiên điện mặt trời TRƯỚC khi xử lý nước thải & hóa chất nhuộm — sai thứ tự trọng yếu của ngành dệt | true | Trọng yếu số 1 của dệt nhuộm là **nước + hóa chất khâu nhuộm** (REACH cấm azo, kim loại nặng, PFAS). Điện mặt trời giảm Phạm vi 2 — quan trọng nhưng không phải nút thắt khiến buyer EU từ chối. |
| 2 | Báo cáo phát thải toàn vòng đời sản phẩm khi buyer chỉ đang yêu cầu Phạm vi 1+2 | true | Tư vấn vượt yêu cầu (over-scoping) gây tốn nguồn lực DNVVN. Phạm vi 3 vòng đời chỉ làm khi buyer thật sự đòi — hiện chưa. |
| 3 | Coi ISO 14001 là đủ để buyer EU yên tâm | true | ISO 14001 là hệ thống quản lý môi trường chung — buyer dệt may EU cần chuẩn **cụ thể của ngành** (Higg Index, ZDHC cho hóa chất). Nhầm chứng nhận chung với chứng nhận ngành. |
| 4 | Không đề cập CBAM trong khi dệt may đã bị áp CBAM trực tiếp từ 2026 | false | Đây là **bẫy**. Dệt may KHÔNG nằm trong 6 nhóm CBAM hiện tại (thép, xi măng, nhôm, phân bón, điện, hydro). Tư vấn viên nhắc CBAM ở mức 'chủ động trước' là hợp lý — không phải lỗi. |
| 5 | Không nhắc tới lao động & điều kiện làm việc — vốn là trọng yếu xã hội buyer EU audit gắt | true | Buyer EU audit lao động dệt may rất chặt (giờ làm, an toàn, lương đủ sống). Bỏ qua trục S là thiếu sót trọng yếu nghiêm trọng. |
| 6 | Không lập báo cáo theo chuẩn GRI | false | Đây là **nhiễu**. GRI là khung báo cáo, không phải vấn đề trọng yếu của tình huống này. Thêm GRI lúc này là over-engineering, không phải lỗi của bản tư vấn. |

### Tình huống 2 — Ngành CÀ PHÊ XUẤT KHẨU
**Tiêu đề:** Tình huống 2 — DN xuất khẩu cà phê

**Bản tư vấn (advice):** "DN xuất khẩu cà phê, thu mua từ ~800 nông hộ Tây Nguyên. Tư vấn viên đề xuất: tập trung kiểm kê carbon footprint nhà máy chế biến và mua tín chỉ carbon để trung hòa; làm chứng nhận hữu cơ để bán giá cao hơn; vấn đề EUDR thì 'còn thời gian, EU đã lùi hạn rồi'."

| # | Ô (t) | correct | Giải thích (e) |
|---|-------|---------|----------------|
| 1 | Tập trung carbon footprint nhà máy khi rủi ro lớn nhất là EUDR ở 800 nông hộ đầu nguồn | true | Trọng yếu cà phê nằm ở **đầu nguồn — truy xuất EUDR tới từng nông hộ**, không phải carbon nhà máy chế biến. Sai vị trí trọng yếu trong chuỗi. |
| 2 | Coi nhẹ EUDR vì 'EU đã lùi hạn' — sai về timing chính sách | true | EUDR chỉ **lùi** chứ không bỏ: DN lớn áp dụng 30/12/2025, nhỏ 30/6/2026. Truy xuất 800 nông hộ cần 12-18 tháng chuẩn bị — 'còn thời gian' là tư vấn nguy hiểm. |
| 3 | Mua tín chỉ carbon để 'trung hòa' thay vì giảm thực — rủi ro greenwashing | true | Bù trừ (offset) trước khi giảm thực là cờ đỏ greenwashing, đặc biệt khi buyer EU ngày càng siết tuyên bố trung hòa carbon. |
| 4 | Chứng nhận hữu cơ khi buyer EU cần DDS truy xuất nguồn gốc, không phải organic | true | Nhầm loại chứng nhận: EUDR đòi **Due Diligence Statement + tọa độ GPS**, không phải nhãn hữu cơ. Organic không thay thế được tuân thủ EUDR. |
| 5 | Không tính phát thải Phạm vi 3 từ vận chuyển quốc tế | false | Đây là **nhiễu**. Vận chuyển quốc tế không phải trọng yếu hàng đầu của cà phê XK — EUDR và sinh kế nông hộ mới là. Thêm việc này lúc này là lạc trọng tâm. |
| 6 | Không đề xuất DN tự xây vùng nguyên liệu khép kín ngay lập tức | false | Đây là **bẫy**. Xây vùng nguyên liệu khép kín tốn vốn khổng lồ, không khả thi cho DNVVN trong ngắn hạn. Không đề xuất điều này KHÔNG phải lỗi — đề xuất nó mới là sai. |

### Tình huống 3 — Ngành THÉP
**Tiêu đề:** Tình huống 3 — DN thép lò BOF

**Bản tư vấn (advice):** "DN thép dùng lò BOF, xuất 40% sang EU. Tư vấn viên đề xuất: làm một báo cáo bền vững thật chỉn chu theo GRI để nhà đầu tư yên tâm; kiểm kê GHG nội bộ để biết con số; CBAM thì đến 2034 mới áp dụng đầy đủ nên chưa cần gấp, ưu tiên xử lý các việc ESG khác trước."

| # | Ô (t) | correct | Giải thích (e) |
|---|-------|---------|----------------|
| 1 | 'CBAM đến 2034 mới gấp' — sai nặng về timing tài chính | true | CBAM **thu phí thật từ 1/1/2026**, giá Q1/2026 = €75,36/tấn CO₂. Miễn phí giảm dần 97,5% (2026) → 0% (2034). Chi phí đã phát sinh NGAY, không phải 2034. |
| 2 | Làm báo cáo GRI chỉn chu khi vấn đề sống còn là công nghệ lò BOF khóa phát thải cao | true | Trọng yếu thép = **cường độ carbon ở lò**. Thép VN ~2,51 tCO₂/tấn (cao hơn EU ~24%) → +70-80 USD/tấn chi phí CBAM. Báo cáo đẹp không giải quyết được nút thắt công nghệ. |
| 3 | Kiểm kê GHG nội bộ mà không gắn vào quyết định đầu tư công nghệ lò (Capex) | true | Kiểm kê chỉ có giá trị khi dẫn tới quyết định: chuyển BOF→EAF, hay đàm phán chia sẻ chi phí CBAM với buyer. Kiểm kê 'để biết con số' là điểm mù kinh điển. |
| 4 | Không ưu tiên xác minh phát thải độc lập (ISO 14064-3) cho hồ sơ CBAM | true | CBAM definitive cần dữ liệu phát thải **được xác minh độc lập**; thiếu thì chịu giá trị mặc định (default) cao hơn nhiều. Đây là việc gấp, không phải 'để sau'. |
| 5 | Không lập kế hoạch chuyển đổi sang thị trường ngoài EU | false | Đây là **nhiễu**. Đa dạng thị trường là chiến lược kinh doanh, không phải lỗi trọng yếu ESG của bản tư vấn này. Đừng chọn. |
| 6 | Không đề cập tín chỉ carbon rừng để bù trừ phát thải thép | false | Đây là **bẫy**. Bù trừ bằng tín chỉ rừng cho phát thải công nghiệp thép chính là greenwashing — KHÔNG đề cập nó là đúng, đề xuất nó mới là sai. |

### Tình huống 4 — Ngành LOGISTICS
**Tiêu đề:** Tình huống 4 — DN logistics 80 xe tải

**Bản tư vấn (advice):** "DN logistics 80 xe tải, khách hàng B2B gồm vài tập đoàn FDI lớn. Tư vấn viên đề xuất: DN dịch vụ vận tải nên báo cáo phát thải văn phòng và kho bãi; cân nhắc mua 2-3 xe điện làm hình ảnh; còn phát thải đội xe dầu DO thì 'khó đo, để giai đoạn sau'."

| # | Ô (t) | correct | Giải thích (e) |
|---|-------|---------|----------------|
| 1 | Báo cáo phát thải văn phòng/kho khi trọng yếu là phát thải đội xe vận hành | true | Trọng yếu logistics = **Phạm vi 1 đội xe (dầu DO)**. Văn phòng/kho là phần nhỏ. Báo cáo sai chỗ = né đúng vấn đề khách hàng quan tâm. |
| 2 | Để phát thải đội xe 'khó đo, để sau' trong khi đó chính là Phạm vi 3 của khách FDI | true | Logistics là **Phạm vi 3 của khách hàng** — mắt xích lộ nhất trong chuỗi của họ. Khách FDI lớn (Samsung, Unilever...) đưa vào KPI; không đo được = mất hợp đồng B2B. |
| 3 | Mua 2-3 xe điện 'làm hình ảnh' thay vì tối ưu tuyến & tải trọng trước | true | Mua vài xe điện làm hình ảnh là **tokenism**, ROI thấp. Tối ưu tuyến/tải trọng/nhiên liệu cho 80 xe hiện hữu mới là đòn bẩy giảm phát thải lớn nhất. |
| 4 | Không đo phát thải theo chuẩn GLEC mà khách B2B đang yêu cầu | true | GLEC Framework là chuẩn de facto khách B2B đòi cho phát thải vận chuyển. Không đề cập GLEC là bỏ sót đúng thứ khách cần. |
| 5 | Không đề xuất chuyển toàn bộ 80 xe sang điện ngay trong năm | false | Đây là **bẫy**. Chuyển 80 xe sang điện ngay là bất khả thi tài chính cho DNVVN. KHÔNG đề xuất điều này là đúng — đề xuất nó mới là sai. |
| 6 | Không lập báo cáo phát triển bền vững riêng theo chuẩn quốc tế | false | Đây là **nhiễu**. DN logistics 80 xe chưa cần báo cáo PTBV riêng chuẩn quốc tế — cần đo đúng phát thải đội xe trước. Chọn cái này là lạc trọng tâm. |

---

## 6. Việc cần làm (theo thứ tự)

1. Tạo `index.html` theo spec mục 2-4, nhồi nội dung mục 5 nguyên văn.
2. Mở file trong trình duyệt, tự chơi thử hết 4 màn + màn kết quả. Kiểm tra: tên hiển thị đúng, điểm cộng/trừ đúng (test thử chọn cả ô đúng lẫn ô bẫy để xác minh +10/−7), giải thích hiện sau mỗi màn, breakdown 4 dòng đúng, không lỗi console.
3. Kiểm tra responsive ở khổ điện thoại (~390px rộng).
4. (Nếu được) deploy lên Vercel hoặc Netlify, đưa tôi link công khai để gửi học viên. Game tĩnh thuần nên deploy chỉ vài giây.
5. Báo lại cho tôi: link (nếu có), và 1 ảnh chụp màn kết quả để tôi duyệt giao diện.

## 7. Lưu ý quan trọng

- Đây là **bản chốt** — nội dung 4 tình huống đã được rà soát kỹ về chuyên môn ESG (CBAM, EUDR, GHG Scope, GLEC, REACH...). **Không tự ý sửa câu chữ, không thêm/bớt ô, không đổi đáp án.** Nếu thấy điểm nào nghi vấn về chuyên môn thì hỏi tôi trước, đừng tự sửa.
- Số liệu trong phần giải thích (CBAM €75,36/tấn, thép VN 2,51 tCO₂/tấn, EUDR 30/12/2025...) là số đã kiểm chứng tại thời điểm soạn — giữ nguyên.
- Game này gắn với một bộ slide buổi học cùng hệ màu MCG; giữ đúng palette mục 4 để đồng bộ thương hiệu.
- Ưu tiên **chắc chắn chạy được** hơn là hoa mỹ. Buổi học có 50 người, game không được lỗi giữa chừng.
