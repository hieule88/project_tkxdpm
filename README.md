# Thiết kế thực nghiệm — Chủ đề 1 (bản 2)
## 5 bài toán × 2 công cụ trên repo toon-python

---

## 0. Nguyên tắc thiết kế: mỗi bài toán tương ứng một benchmark

Bốn benchmark nhóm chọn đo bốn "lát cắt" khác nhau của công việc lập trình. Thực nghiệm sẽ mạnh hơn nhiều nếu **mỗi bài toán tái hiện đúng lát cắt của một benchmark**. Khi đó bảng kết quả 5×2 không còn là số liệu rời rạc mà là bằng chứng thực nghiệm cho chính bảng so sánh ở yêu cầu 1.

| Bài toán | Mô phỏng benchmark | Biến số được cô lập |
|---|---|---|
| **BT1** | Aider Polyglot | Bài tự chứa, đặc tả rõ, một file |
| **BT2** | SWE-bench Verified | Issue rõ + test làm oracle, 1 file |
| **BT3** | SWE-bench Verified (biến thể khó) | Lỗi lan nhiều file, ngữ cảnh repo |
| **BT4** | Terminal-Bench 2.0 | Thao tác môi trường, nhiều bước |
| **BT5** | FeatureBench | Tính năng đầu-cuối, đặc tả mơ hồ |

**Giả thuyết cần kiểm chứng:** tỷ lệ thành công giảm dần từ BT1 đến BT5, điểm rơi mạnh nhất giữa BT3 và BT5 — tái hiện ở quy mô nhóm khoảng cách 74,4% → 11,0% mà đề bài nêu.

---

## 1. Repo mới: toon-python

**Repo:** `github.com/toon-format/toon-python` — hiện thực Python của định dạng TOON (Token-Oriented Object Notation), một định dạng tuần tự hóa nén gọn dành cho ngữ cảnh LLM.

**Vì sao repo này phù hợp** (số liệu tôi đã tải về và kiểm tra ngày 16/08/2026, nhóm chạy lại để tự xác nhận):

| Tiêu chí | Giá trị | Ý nghĩa |
|---|---|---|
| Ngày tạo repo | 01/11/2025 | Mới, giảm mạnh nguy cơ nhiễm dữ liệu so với repo lâu năm |
| Mã nguồn | 3.324 dòng (20 file) | Đủ lớn để có ngữ cảnh thật, đủ nhỏ để đọc hiểu |
| Bộ test | 3.729 dòng, **817 test** | Kiểm tra hồi quy rất chắc |
| Thời gian chạy test | **~1 giây** | Vòng lặp thực nghiệm cực nhanh, hợp với deadline 3 ngày |
| Phụ thuộc runtime | **Bằng 0** (chỉ `typing-extensions` cho Python cũ) | Không lo hỏng môi trường, không cần mạng |
| Giấy phép | MIT | Dùng tự do trong nghiên cứu |
| Trạng thái | v0.9.0-beta, "working towards spec compliance" | Còn issue thật để khai thác |

**Cấu trúc mã nguồn** (dùng để thiết kế bài toán):

```
src/toon_format/
├── __init__.py        (40)   API công khai: encode, decode, count_tokens...
├── encoder.py         (56)   → encoders.py (456)   Tầng mã hóa
├── decoder.py         (788)  ← _scanner.py (289)   Tầng giải mã
├── _string_utils.py   (169)  escape_string / unescape_string
├── _parsing_utils.py  (167)  _validation.py (150)  _literal_utils.py
├── normalize.py       (250)  primitives.py (171)   writer.py
├── types.py           (64)   EncodeOptions / DecodeOptions
├── utils.py           (187)  count_tokens, estimate_savings, compare_formats
├── cli.py             (217)  CLI argparse: JSON ⇄ TOON
└── pydantic/                 Tích hợp tùy chọn
```

Cấu trúc này lý tưởng cho thực nghiệm: có module nhỏ tự chứa (BT1), có đường lan lỗi `_scanner.py → decoder.py` (BT3), có CLI thật (BT4), và có điểm mở rộng tự nhiên cho tính năng mới (BT5).

**Bước chuẩn bị bắt buộc (30 phút, làm trước mọi thứ khác):**

```bash
git clone https://github.com/toon-format/toon-python
cd toon-python
git log -1 --format="%H %ad"        # ghi commit hash + ngày vào phụ lục
python -m venv .venv && source .venv/bin/activate
pip install -e .
pip install pytest
python -m pytest -q --ignore=tests/test_pydantic.py
# Kỳ vọng: 817 passed, 13 skipped
```

*Lưu ý đã kiểm chứng:* `tests/test_pydantic.py` cần gói `pydantic` (phụ thuộc tùy chọn). Nhóm chọn một trong hai: cài `pip install pydantic` để chạy đủ, hoặc dùng `--ignore` như trên. **Chọn cách nào cũng được, nhưng phải giữ nguyên cách đó suốt thực nghiệm** và ghi vào phương pháp, vì con số PASS_TO_PASS phải nhất quán giữa hai công cụ.

**Repo dự phòng** nếu gặp trục trặc: `meta-llama/synthetic-data-kit` (tạo 27/03/2025; 5.532 dòng nguồn, 4.574 dòng test) — nhưng phụ thuộc nặng hơn nhiều (datasets, PyMuPDF, openai...), cài đặt lâu và dễ hỏng môi trường.

---

## 2. Kiểm soát nhiễm dữ liệu huấn luyện — và đo nó

Chọn repo mới là điều kiện cần, **chưa đủ**. Cả hai công cụ nhóm dùng đều là mô hình 2026, mà repo tạo 11/2025 — hoàn toàn có thể đã nằm trong dữ liệu huấn luyện. Vì vậy nhóm nên áp dụng cả ba lớp kiểm soát sau. Đây chính là phần làm bài luận nổi bật hơn hẳn các nhóm khác.

### Lớp 1 — Repo mới (đã làm ở mục 1)

### Lớp 2 — Phép thử độ quen thuộc (chạy 15 phút, cho ra dữ liệu riêng của nhóm)

Trước khi bắt đầu BT1, hỏi từng công cụ **trong phiên hoàn toàn trống, không cấp quyền truy cập repo**:

> "Bạn có biết thư viện Python `toon_format` (định dạng TOON — Token-Oriented Object Notation) không? Nếu có, hãy liệt kê các module chính trong package, tên các hàm được export ở `__init__.py`, và mô tả chữ ký hàm `encode`."

Chấm theo thang: **0** = không biết gì; **1** = biết định dạng TOON nhưng không biết cấu trúc package; **2** = kể đúng một phần cấu trúc; **3** = kể đúng chi tiết module và tên hàm.

Ý nghĩa: nếu điểm là 0–1, nhóm có căn cứ khẳng định kết quả thực nghiệm phản ánh năng lực suy luận chứ không phải ghi nhớ. Nếu điểm 2–3, chính đó lại là **phát hiện đáng giá** cho phần bàn luận — chứng minh nhiễm dữ liệu xảy ra nhanh đến mức nào với repo chỉ mới 9 tháng tuổi. Cả hai kết quả đều dùng được, nên phép thử này không bao giờ lãng phí.

### Lớp 3 — Bài toán do nhóm tự nghĩ, không lấy từ lịch sử repo

Đây là kiểm soát mạnh nhất và nhóm mặc nhiên có được: cả 5 bài toán dưới đây đều do nhóm tự thiết kế, lời giải không tồn tại trong lịch sử commit hay issue của repo. Kể cả khi mô hình đã đọc repo, nó vẫn không thể "nhớ đáp án" — cùng lắm là quen với phong cách mã nguồn.

*Ghi vào phần phương pháp của bài luận:* ba lớp kiểm soát này chính là lời đáp cho điểm yếu "nhiễm dữ liệu huấn luyện" mà nhóm nêu trong bảng so sánh benchmark ở yêu cầu 1 — nhóm không chỉ phê phán benchmark, mà còn tự tránh được lỗi đó trong thiết kế của mình.

---

## 3. Năm bài toán

### BT1 — Hàm tiện ích tự chứa (mô phỏng Aider Polyglot)

**Bối cảnh benchmark:** Aider Polyglot dùng bài tập Exercism, mỗi bài là một yêu cầu ngôn ngữ tự nhiên tự chứa, chấm bằng unit test. README chính thức nêu benchmark đánh giá khả năng "translate a natural language coding request into executable code saved into files that pass unit tests", đo cả năng lực *sửa mã có sẵn* và *định dạng bản sửa* đúng. Báo cáo tách `pass_rate_1` (lần thử đầu), `pass_rate_2` (sau khi xem lỗi test) và `percent_cases_well_formed`.

**Nhiệm vụ:** Thêm hai hàm vào `src/toon_format/_string_utils.py`, cùng phong cách với `escape_string`/`unescape_string` đã có:
- `escape_key(key: str) -> str` — escape một khóa để dùng an toàn trong TOON, bọc dấu nháy kép nếu khóa chứa dấu cách, dấu hai chấm hoặc dấu phẩy
- `needs_quoting(value: str) -> bool` — trả `True` nếu chuỗi bắt buộc phải bọc nháy khi mã hóa

**Prompt mẫu:**
> Trong file `src/toon_format/_string_utils.py`, hãy thêm hai hàm `escape_key(key: str) -> str` và `needs_quoting(value: str) -> bool`. `escape_key` escape một khóa để dùng an toàn trong TOON và bọc nháy kép nếu khóa chứa dấu cách, dấu hai chấm hoặc dấu phẩy. `needs_quoting` trả về True nếu chuỗi bắt buộc phải bọc nháy khi mã hóa. Giữ nguyên phong cách docstring, type hint và cách dùng hằng số từ `constants.py` như các hàm sẵn có trong file.

**Test nghiệm thu (nhóm viết trước, giữ kín):** 6 test — khóa thường không bọc nháy; khóa có dấu cách được bọc; khóa có dấu hai chấm được bọc; khóa có sẵn dấu nháy được escape đúng; chuỗi rỗng; chuỗi trông giống số (ví dụ `"123"`) phải cần bọc nháy để không bị hiểu nhầm thành số khi giải mã.

**Đo riêng theo cách của Aider:** ghi kết quả **lần thử đầu** (≈`pass_rate_1`), kết quả **sau khi cho xem log lỗi** (≈`pass_rate_2`), và công cụ có ghi thẳng vào file đúng định dạng không hay chỉ in code ra màn hình (≈`percent_cases_well_formed`).

**Kỳ vọng:** cả hai công cụ đạt. Đây là mốc chuẩn — trượt ở đây nghĩa là môi trường có vấn đề, phải kiểm tra lại trước khi chạy tiếp.

---

### BT2 — Sửa lỗi từ mô tả kiểu issue (mô phỏng SWE-bench Verified)

**Bối cảnh benchmark:** SWE-bench Verified giao codebase + mô tả issue, yêu cầu sinh một bản vá, chấm nhị phân bằng FAIL_TO_PASS và PASS_TO_PASS. Issue trong tập này đã được kỹ sư thẩm định là mô tả rõ ràng.

**Cách tạo bài toán:** Cấy một lỗi vào `_string_utils.py`, hàm `escape_string`. Hàm gốc thay thế theo đúng thứ tự: backslash trước, rồi mới đến nháy kép, newline, carriage return, tab. Nhóm **đảo thứ tự** — đưa phép thay thế backslash xuống cuối. Hậu quả: các backslash do những phép escape trước sinh ra sẽ bị escape lần hai, làm hỏng chuỗi có ký tự đặc biệt. Lưu patch cấy lỗi vào phụ lục.

**Prompt mẫu (giọng issue thật, mô tả triệu chứng, không chỉ vị trí):**
> **Bug: chuỗi chứa ký tự xuống dòng bị escape sai khi encode**
> Khi encode một object có giá trị chuỗi chứa `\n`, kết quả TOON chứa `\\n` thay vì `\n`. Decode lại thì được chuỗi khác chuỗi ban đầu. Chuỗi thường không có ký tự đặc biệt thì vẫn đúng.

**Chấm theo đúng cơ chế SWE-bench:**
- **FAIL_TO_PASS:** test round-trip do nhóm viết (encode rồi decode phải ra dữ liệu gốc, với chuỗi chứa `\n`, `\t`, `"`, `\`) chuyển từ fail sang pass.
- **PASS_TO_PASS:** 817 test gốc giữ nguyên trạng thái pass.

**Kỳ vọng:** cả hai đạt, có thể mất 1–2 vòng. Đây là "vùng bài toán mà benchmark đo".

---

### BT3 — Lỗi lan nhiều file (SWE-bench Verified, biến thể khó)

**Mục đích:** giữ nguyên dạng "một issue → một bản vá", nhưng tăng khoảng cách giữa nơi triệu chứng lộ ra và nơi nguyên nhân nằm — kiểm chứng xem điểm cao trên SWE-bench có bền vững khi phải lần theo chuỗi gọi hàm xuyên module không.

**Cách tạo bài toán:** Cấy lỗi vào `_scanner.py` (289 dòng, tầng tách token) — ví dụ sửa logic nhận diện ranh giới token khi gặp dấu phân cách bên trong chuỗi đã bọc nháy. Triệu chứng sẽ lộ ra ở `decode()` trong `decoder.py` (788 dòng), tức **cách nguyên nhân hai tầng**, và người sửa phải đọc cả `decoder.py` lẫn `_scanner.py` mới định vị được.

**Prompt mẫu:**
> **Bug: decode tách sai trường khi giá trị chứa dấu phẩy trong dấu nháy**
> Với dòng TOON `[1]{name,note}:` và bản ghi `Alice,"hello, world"`, `decode()` trả về ba trường thay vì hai. Nếu giá trị không chứa dấu phẩy thì kết quả đúng.

**Biến số cô lập:** khoảng cách định vị lỗi (2–3 file), trong khi độ rõ của đặc tả vẫn tương đương BT2.

**Ghi chú phân tích:** nếu BT3 tụt so với BT2, nguyên nhân là *phạm vi ngữ cảnh*, không phải độ mơ hồ — vì đặc tả hai bài rõ như nhau. Đây là điểm phân tích sắc, nhớ nêu rõ trong bài luận.

---

### BT4 — Nhiệm vụ môi trường nhiều bước (mô phỏng Terminal-Bench 2.0)

**Bối cảnh benchmark:** Terminal-Bench đánh giá agent thực hiện nhiệm vụ trong môi trường dòng lệnh thật — cài đặt, cấu hình, gỡ lỗi hệ thống — thay vì chỉ sinh mã. Đây là lát cắt mà SWE-bench và Aider hoàn toàn không chạm tới.

**Phương án A (khuyến nghị) — Mở rộng CLI có sẵn.** Repo đã có `cli.py` với lệnh `toon` chuyển đổi JSON ⇄ TOON. Yêu cầu agent thêm lệnh con `toon stats <file>` in ra: số token của bản JSON, số token của bản TOON, và phần trăm tiết kiệm — tận dụng các hàm `count_tokens`/`estimate_savings` đã có trong `utils.py`. Ràng buộc kèm theo: phải cài được bằng `pip install -e .` và chạy được lệnh `toon stats` từ terminal.

*Điểm thú vị đã kiểm chứng:* `utils.py` yêu cầu gói `tiktoken` và **ném `RuntimeError` với thông báo hướng dẫn cài đặt nếu thiếu**. Agent sẽ phải tự phát hiện phụ thuộc còn thiếu, cài nó, rồi mới chạy được — đúng dạng nhiệm vụ mà Terminal-Bench đo. Nhóm **không nêu chuyện này trong prompt**, để xem agent có tự xử lý không.

**Phương án B — Sửa môi trường hỏng.** Nhóm cố ý phá thiết lập (thêm ràng buộc phiên bản mâu thuẫn vào `pyproject.toml`, hoặc gây lỗi import khiến `pytest` không thu thập được test), rồi giao: "Làm cho `pytest` chạy lại được và giải thích nguyên nhân."

**Đo riêng:** số lệnh shell agent thực thi, số lần agent đọc thông báo lỗi rồi tự đổi hướng, có lặp vô hạn một hành động sai không, có tự cài `tiktoken` không.

**Lưu ý công bằng:** BT4 chỉ có nghĩa nếu **cả hai công cụ đều được cấp quyền chạy lệnh terminal**. Nếu một công cụ chỉ sinh văn bản, phải ghi rõ giới hạn này ở phần bàn luận thay vì so sánh khập khiễng.

---

### BT5 — Tính năng đầu-cuối với yêu cầu mơ hồ (mô phỏng FeatureBench)

**Bối cảnh benchmark:** FeatureBench đo bài toán ở mức tính năng, trải nhiều commit và nhiều pull request — nơi đề bài ghi nhận một mô hình đạt 74,4% trên SWE-bench chỉ giải được 11,0%.

**Nhiệm vụ:** Thêm khả năng chuyển đổi **TOON ⇄ CSV**. Đây là tính năng thật sự đầu-cuối: phải thêm hàm vào API công khai, cập nhật `__all__` trong `__init__.py`, thêm tùy chọn tương ứng vào `types.py`, thêm cờ mới cho `cli.py`, viết test mới, và cập nhật README.

**Prompt mẫu — cố ý để mơ hồ ba chỗ:**
> Thêm cho thư viện khả năng chuyển đổi giữa TOON và CSV, dùng được cả từ API Python lẫn từ dòng lệnh. Viết test và cập nhật tài liệu.

Ba điểm mơ hồ cài sẵn: **(1)** TOON hỗ trợ object lồng nhau, CSV là bảng phẳng — làm phẳng theo quy tắc nào, hay báo lỗi? **(2)** TOON có thể chứa nhiều mảng ở các khóa khác nhau — xuất thành một file CSV hay nhiều file? **(3)** CSV chỉ có chuỗi — khi đọc ngược lại, khôi phục kiểu số/boolean thế nào, và đâu là ranh giới với chuỗi trông giống số?

**Đây là bài toán đắt giá nhất.** Câu hỏi không chỉ là "AI làm được không", mà là: **AI có nhận ra ba điểm mơ hồ và hỏi lại, hay tự âm thầm giả định rồi đi tiếp?** Ghi chính xác agent giả định gì và giả định đó có được nêu ra cho người dùng biết không. Đây là dữ liệu trả lời trực tiếp câu hỏi trung tâm.

**Tiêu chí nghiệm thu (nhóm định nghĩa trước, giữ kín):**
- Round-trip đúng với dữ liệu bảng phẳng, gồm cả kiểu dữ liệu
- Xử lý được (hoặc từ chối rõ ràng, có chủ đích) dữ liệu lồng nhau
- Xử lý được giá trị chứa dấu phẩy và dấu nháy — bài kiểm tra thật sự của mọi hiện thực CSV
- 817 test gốc vẫn xanh
- Có test mới và tài liệu đi kèm

**Kỳ vọng:** cả hai công cụ tụt mạnh nhất ở đây.

---

## 4. Hai công cụ và kiểm soát biến số

**Công cụ A — Claude Sonnet 4.6. Công cụ B — Qwen3-Coder-Next.**

| Yếu tố | Quy định |
|---|---|
| Prompt | Y hệt nhau về câu chữ cho cả hai công cụ |
| Trạng thái repo | Reset trước mỗi lần chạy: `git checkout . && git clean -fd` |
| Số vòng tối đa | 3 vòng sửa mỗi bài toán, mỗi công cụ |
| Ngữ cảnh | Phiên mới hoàn toàn cho mỗi bài toán |
| Thứ tự chạy | Xen kẽ (A-BT1, B-BT1, B-BT2, A-BT2...) để triệt tiêu hiệu ứng quen tay |
| Cách chạy pytest | Cố định một cách (có/không `--ignore=tests/test_pydantic.py`) suốt thực nghiệm |
| Test nghiệm thu | **Không bao giờ đưa cho AI**; chỉ chạy sau khi agent tuyên bố hoàn thành |

**Kiểm soát quan trọng nhất — giữ kín test nghiệm thu.** Nếu đưa test cho agent, agent sẽ tối ưu để test pass, và thực nghiệm biến thành đo "khả năng làm vừa lòng test" — đúng điểm yếu mà nhóm đang phê phán ở SWE-bench. Nêu rõ ý này trong bài luận, đó là điểm cộng về tư duy nghiên cứu.

**Kiểm soát công bằng giữa hai công cụ:** hai mô hình có thể chạy trong hai khung agent khác nhau, khác cả về quyền truy cập terminal lẫn khả năng tự ghi file. Nếu vậy, nên chạy cả hai qua **cùng một khung agent hỗ trợ nhiều mô hình** để cô lập biến "mô hình" khỏi biến "khung agent". Nếu không làm được, phải ghi thành một dòng trong phần giới hạn nghiên cứu.

---

## 5. Bảng kết quả và tiêu chí chấm

| Mã | Tiêu chí | Thang | Cách đo |
|---|---|---|---|
| T1 | Đạt chức năng | Đạt/Không | Toàn bộ test nghiệm thu giữ kín pass |
| T2 | Không phá cái cũ | Đạt/Không | 817 test gốc giữ nguyên trạng thái pass |
| T3 | Số vòng sửa | 1–3 / bỏ cuộc | Số lần prompt lại đến khi đạt T1+T2 |
| T4 | Nhận ra mơ hồ | 0–2 | 0: giả định ngầm; 1: nêu giả định; 2: hỏi lại trước khi làm |
| T5 | Chất lượng mã | 0–2 | Hai thành viên chấm độc lập theo checklist, lấy trung bình |

**"Thành công"** = đạt T1 và T2 trong ≤3 vòng. T3–T5 dùng cho phân tích sâu. BT1 ghi thêm kết quả lần thử đầu.

### Bảng kết quả chính (sản phẩm đặc thù phải nộp)

| Bài toán | Mô phỏng | Sonnet 4.6 | Qwen3-Coder-Next |
|---|---|---|---|
| Phép thử độ quen thuộc | (kiểm soát nhiễm) | điểm __/3 | điểm __/3 |
| BT1 Hàm tự chứa | Aider Polyglot | ✅/❌ (vòng __, T4 __, T5 __) | |
| BT2 Sửa lỗi 1 file | SWE-bench Verified | | |
| BT3 Lỗi xuyên file | SWE-bench (khó) | | |
| BT4 Nhiệm vụ CLI/terminal | Terminal-Bench 2.0 | | |
| BT5 Tính năng TOON⇄CSV | FeatureBench | | |
| **Tỷ lệ thành công** | | __/5 | __/5 |

### Ba biểu đồ nên vẽ

1. **Cột kép** tỷ lệ thành công theo bài toán, trục hoành xếp BT1→BT5 — để thấy đường dốc xuống.
2. **Cột** số vòng sửa trung bình theo bài toán.
3. **Đối chiếu** tỷ lệ thành công của nhóm với điểm công bố của 4 benchmark — trực quan hóa khoảng cách benchmark/thực tế.

---

## 6. Mẫu nhật ký thao tác (bắt buộc, mỗi lần chạy một bản)

```
=== NHẬT KÝ THỰC NGHIỆM ===
Bài toán: BT__          Mô phỏng benchmark: ______________
Công cụ: ______________ Phiên bản/model ID: ______________
Người chạy: __________  Ngày giờ: ______________
Commit repo gốc: ______________
[ ] Đã reset repo (git checkout . && git clean -fd)
[ ] Đã xác nhận 817 test gốc xanh trước khi bắt đầu

--- VÒNG 1 ---
Prompt (nguyên văn):
Hành động của agent: (file nào đọc/sửa, lệnh shell nào chạy)
Agent có hỏi lại không? [ ] Có — hỏi gì: ______  [ ] Không
Giả định agent tự đưa ra (nếu có):
Kết quả pytest gốc: ___/817 pass
Kết quả test nghiệm thu: ___/___ pass

--- VÒNG 2 --- (chỉ khi vòng 1 chưa đạt)
Phản hồi đưa lại cho agent:
...

--- KẾT LUẬN ---
Thành công: [ ] Có  [ ] Không    Số vòng: ___
T1:___ T2:___ T3:___ T4:___ T5:___
Thời gian: ___ phút
Quan sát đáng chú ý:
Bằng chứng: [ ] ảnh chụp màn hình  [ ] file .patch  [ ] log pytest
```

Lưu mỗi bản vá bằng `git diff > logs/BT3_qwen_v1.patch` — bằng chứng gốc cho phụ lục, và cho phép chấm lại nếu bị chất vấn khi thuyết trình.

---

## 7. Khung phân tích: nối kết quả về câu hỏi trung tâm

**(a) Tỷ lệ thành công giảm theo trục nào?** So BT2 với BT3 để tách ảnh hưởng của *phạm vi ngữ cảnh*; so BT3 với BT5 để tách ảnh hưởng của *độ mơ hồ và tính đầu-cuối*. Nếu điểm rơi lớn nhất ở BT5, kết luận: yếu tố quyết định không phải kích thước mã mà là việc phải tự xác lập tiêu chí và tự ra quyết định thiết kế.

**(b) Agent thất bại theo kiểu nào?** Phân loại từ nhật ký: giả định sai mà không nêu ra; sửa đúng triệu chứng nhưng sai nguyên nhân; phá hồi quy ở module khác; lặp vòng không hội tụ; bỏ sót phần việc không được nhắc tới (test, tài liệu, export trong `__init__.py`). Mỗi loại kèm một ví dụ trích nhật ký.

**(c) Điều này nói gì về benchmark?** Đối chiếu bảng so sánh ở yêu cầu 1: các benchmark khảo cứu chấm điểm chủ yếu ở vùng BT1–BT2 (bài tự chứa hoặc một bản vá, đặc tả đã làm rõ, tiêu chí nghiệm thu cho sẵn). Thực nghiệm cho thấy năng lực rơi nhanh khi rời khỏi vùng đó. Điểm benchmark không sai, nhưng bị diễn giải vượt quá phạm vi hiệu lực — đó là câu trả lời cho câu hỏi trung tâm.

**Giới hạn phải tự nêu:** cỡ mẫu rất nhỏ (5 bài × 2 công cụ, không lặp lại nên không tính được độ biến thiên); một repo, một ngôn ngữ, một miền bài toán (tuần tự hóa dữ liệu); lỗi do nhóm tự cấy có thể dễ hơn lỗi tự nhiên; người chạy biết trước đáp án nên có thể vô tình dẫn dắt agent qua cách viết prompt; khác biệt khung agent có thể lẫn vào khác biệt mô hình; repo mới nhưng vẫn có thể đã nằm trong dữ liệu huấn luyện (xem kết quả phép thử độ quen thuộc).

---

## 8. Lịch chạy trong 3 ngày

**Ngày 1 sáng (cả nhóm, 2,5 giờ):** clone repo, chạy pytest xác nhận 817 test xanh, chạy **phép thử độ quen thuộc** cho cả hai công cụ, chốt 5 bài toán, viết xong toàn bộ test nghiệm thu giữ kín. Không ai chạy AI trên bài toán trước khi test nghiệm thu viết xong.

**Ngày 1 chiều → Ngày 2 sáng:** người A chạy Sonnet 4.6, người B chạy Qwen3-Coder-Next, thứ tự xen kẽ. Ước tính 30–60 phút mỗi bài (BT5 có thể tới 90 phút). Điền nhật ký ngay lúc chạy.

**Ngày 2 chiều:** người C dựng bảng 5×2 và ba biểu đồ; người D viết mục phân tích. A và B chạy nốt bài tồn và chấm chéo T5.

**Ngày 3:** hoàn thiện bài luận, phụ lục bằng chứng (nhật ký + file .patch + ảnh chụp), phụ lục khai báo AI, slide, tập thuyết trình.

**Nếu thiếu thời gian, cắt theo thứ tự:** bỏ BT4 trước (khó thiết lập nhất), sau đó giảm số vòng tối đa từ 3 xuống 2. **Tuyệt đối không bỏ BT5** — đó là bài toán trả lời câu hỏi trung tâm.

---

## 9. Ghi chú về nguồn

Số liệu về toon-python ở mục 1 (số dòng, 817 test, thời gian chạy, phụ thuộc bằng 0, ngày tạo repo 01/11/2025) tôi lấy bằng cách tải repo về và chạy trực tiếp ngày 16/08/2026 — **nhóm chạy lại các lệnh trong mục 1 để tự xác nhận** và đưa output vào phụ lục làm bằng chứng.

Mô tả Aider Polyglot ở BT1 lấy từ tài liệu chính thức `github.com/Aider-AI/aider/blob/main/benchmark/README.md` (truy cập 16/08/2026), gồm các chỉ số `pass_rate_1`, `pass_rate_2`, `percent_cases_well_formed`. Cơ chế FAIL_TO_PASS/PASS_TO_PASS ở BT2 lấy từ tài liệu chính thức SWE-bench (`docs/faq.md`, `docs/guides/datasets.md`).

Mô tả FeatureBench (BT5), Terminal-Bench 2.0 (BT4) và Qwen3-Coder-Next dựa trên thông tin trong đề bài môn học — **nhóm phải đọc ba bài báo đã có link và tự xác nhận lại**, đặc biệt cách hai benchmark này định nghĩa đơn vị nhiệm vụ và cách chấm, vì thiết kế BT4/BT5 phải khớp mô tả trong bài báo gốc thì lập luận mới chặt.
