<p align="center">
  <img src="assets/AgentX-Avatar.png" alt="AgentX Avatar" width="120" />
</p>

# Zalo AI Challenge 2026: Track 2 DataMate

Kho lưu trữ mã nguồn, kết quả thực nghiệm, cấu hình Docker offline và ghi chép kỹ thuật từ mùa giải Zalo AI Challenge 2026 (Track 2: DataMate, tháng 10 đến tháng 11 năm 2026).

Mình không có giải ở vòng chung kết. Repo này giữ lại toàn bộ 37 module mã nguồn (hơn 27.300 dòng Python), 37 file kiểm thử, 5 notebook thử nghiệm LoRA và nhật ký 36 lần nộp bài trong [`ROADMAP.md`](ROADMAP.md), bao gồm cả những chỗ làm ổn trên Public Test lẫn cú hẫng khi bản Freeze gặp 7 ngành hoàn toàn mới ở hai vòng Private Test.

| Hạng mục | Kết quả ghi nhận | Ghi chú |
| :--- | :--- | :--- |
| Public Leaderboard cao nhất | `0.84900` PA (Sub #35 và Sub #36) | `993` câu trả lời, `7` câu `abstain` trên `1.000` câu (`14` doanh nghiệp) |
| Kiểm thử nội bộ (Freeze #36) | `3.000/3.000` Train, `710/710` Holdout | `0` câu sai, `0` câu `abstain`, commit `58f08e8` |
| Đóng gói Docker offline | `1.93 GB` image / `430 MB` `.tar.gz` | `zaic2026-datamate:freeze`, khớp từng byte trên `--network none --read-only` |
| Private Test 1 (20/11/2026) | `56` trả lời (`48` `unanswerable`), `444` `abstain` | Chạy `31.60s` trên `500` câu (`14` doanh nghiệp) bằng đúng image Freeze |
| Private Test 2 (27/11/2026) | `68` trả lời (`65` `unanswerable`), `432` `abstain` | Chạy `34.70s` trên `500` câu (`17` doanh nghiệp), tái lập byte-identical qua 2 lượt |

## 1. Giới thiệu Zalo AI Challenge 2026

Zalo AI Challenge 2026 (ZAIC 2026) là cuộc thi trí tuệ nhân tạo do Zalo AI (VNG) tổ chức tại [challenge.zalo.ai](https://challenge.zalo.ai), diễn ra từ tháng 10 đến tháng 12 năm 2026 với chủ đề *"Advancing AI Agents for Real Life"*. Thay vì chỉ sinh văn bản hay hình ảnh đơn lẻ, mùa giải 2026 tập trung vào AI Agent giải quyết tác vụ thực tế qua công cụ, mã lệnh và dữ liệu thô tiếng Việt.

Cuộc thi gồm hai bảng đấu độc lập:

- Track 1 (LifeMate): xây dựng tác tử giọng nói tiếng Việt nghe yêu cầu hội thoại tự nhiên và gọi công cụ xử lý chuỗi thao tác trên ứng dụng, giới hạn mô hình 6 tỷ tham số.
- Track 2 (DataMate, bảng đấu của repo này): xây dựng tác tử phân tích dữ liệu trả lời câu hỏi tiếng Việt trực tiếp trên sổ sách bảng tính và cơ sở dữ liệu (`.xlsx`, `.csv`, `.sqlite`), đồng thời tự từ chối khi dữ liệu không đủ căn cứ.

| Thông tin cuộc thi | Quy định chính thức |
| :--- | :--- |
| Đơn vị tổ chức | Zalo AI (VNG) |
| Quy mô đội thi | Cá nhân hoặc đội tối đa `5` thành viên (bao gồm đội trưởng), công dân Việt Nam (không gồm nhân sự VNG) |
| Lịch trình chính | Public Test (`26/10` đến `16/11`, tối đa `5` lượt nộp/ngày/bảng), đóng băng Docker (`16/11`), Private Test 1 (`20/11` đến `23/11`), Private Test 2 (`27/11` đến `29/11`), công bố chung cuộc (`12/12/2026`) |
| Ràng buộc DataMate | Tổng tham số mọi mô hình suy luận không quá `15` tỷ (tính tổng cả MoE và LoRA), chạy offline `--network none`, `/data` chỉ đọc, giấy phép mở chuẩn OSI |
| Máy chấm vòng Private | `2x NVIDIA RTX 5090` (`64 GB` VRAM), `512 GB` RAM, giới hạn `6` giờ chạy, sai lệch tái lập tối đa `0.03` PA |
| Giải thưởng mỗi bảng | Giải Nhất `90.412.000 VND` (tương đương `3.500 USD`), Giải Nhì `64.580.000 VND` (tương đương `2.500 USD`) |

Toàn bộ văn bản thể lệ (tiếng Việt và tiếng Anh) cùng tài liệu câu hỏi thường gặp của BTC được lưu trong thư mục `docs/competition/`.

## 2. Bài toán, dữ liệu và thước đo điểm số

Đề bài yêu cầu xây dựng tác tử dữ liệu trả lời câu hỏi tiếng Việt trên sổ sách thô (`.xlsx`, `.csv`, `.sqlite`) của hộ kinh doanh và doanh nghiệp nhỏ tại Việt Nam. Mỗi bộ dữ liệu đi kèm bảng lịch âm dương (`calendar.csv`) và trường `as_of_date` là ngày hiện tại của từng câu hỏi, nên mọi cách nói tương đối như "tháng này", "tuần rồi" hay "từ đầu năm tới hôm nay" đều phải cắt theo mốc ngày đó.

Hệ thống chấm điểm dùng Penalized Accuracy ($PA$):

$$PA = \frac{1}{N} \sum_{i=1}^N s_i, \quad s_i = \begin{cases} +1 & \text{trả lời đúng} \\ 0 & \text{abstain} \\ -1 & \text{trả lời sai} \end{cases}$$

Mỗi câu trả lời sai bị trừ 1 điểm, tức lệch 2 điểm so với một câu đúng. Để có điểm ròng dương, mọi nhánh xử lý mới phải đạt độ chính xác thực tế từ 50% trở lên.

Thể lệ tách rạch ròi hai dạng từ chối. Khi dữ liệu thật sự thiếu chỉ số được hỏi (như thiếu cột trạng thái đơn, thiếu định danh khách hàng) hoặc câu hỏi rơi hoàn toàn ngoài khoảng ngày có bản ghi, đáp án đúng là `unanswerable` và mang về `+1` điểm; đoán bừa một con số trong trường hợp này sẽ bị phạt `-1`. Ngược lại, khi truy vấn gặp lỗi kỹ thuật hoặc dữ liệu nhập nhằng không đủ căn cứ, hệ thống trả về `abstain` để nhận `0` điểm thay vì mạo hiểm.

| Tập dữ liệu | Số câu hỏi | Số doanh nghiệp | Phạm vi ngành hàng |
| :--- | :---: | :---: | :--- |
| Train (`biz_101` đến `biz_130`) | `3.000` | `30` | 6 ngành gốc: cà phê, nhà thuốc, vật liệu xây dựng, mẹ và bé, sửa xe, điện thoại trả góp |
| Public Test (`dev_001` đến `dev_014`) | `1.000` | `14` | Cùng 6 ngành gốc với nhiều biến thể bảng tính và câu hỏi |
| Private Test 1 (`pvt_004` đến `pvt_024`) | `500` | `14` | Mở rộng sang nhiều lĩnh vực mới ngoài tập Train |
| Private Test 2 (`pvt_003` đến `pvt_019`) | `500` | `17` | 6 ngành gốc cộng thêm 7 lĩnh vực mới: tiệm bánh, shop online sàn TMĐT, tiệm hoa, sổ chi tiêu gia đình, trường học, chấm công và bảng lương, nhà trọ |

Khi gặp 7 lĩnh vực chưa từng xuất hiện trong tập Train, hệ thống buộc phải trả `abstain` ở hơn 85% câu hỏi của hai vòng Private Test.

## 3. Kiến trúc hệ thống

Bản chốt cuối (`production_pipeline_config()` trong [`pipeline.py`](src/zaic_2026_datamate/pipeline.py)) chạy hoàn toàn bằng tầng xử lý xác định trên In-Memory DuckDB, đặt `enable_slow_path=False`, `seed=42`, `temperature=0.0`.

Repo vẫn giữ nhánh Slow Path dùng `Qwen2.5-Coder` (nhóm dưới 15 tỷ tham số) đã thử nghiệm ở Phase 3, bao gồm 5 notebook huấn luyện LoRA trên Colab A100/L4 theo tập tách `24/6` doanh nghiệp cùng cổng kiểm tra công thức doanh thu ([`revenue_metric.py`](src/zaic_2026_datamate/revenue_metric.py)) và bộ định tuyến có chọn lọc ([`selective_gate.py`](src/zaic_2026_datamate/selective_gate.py)). Mình tắt nhánh này ở bản Freeze #36 vì tầng SQL xác định khi đó đã phủ 100% tập Train và Holdout, chạy nhanh trên CPU và không gặp rủi ro sinh sai câu truy vấn trong container offline.

```mermaid
flowchart TD
    A["Dữ liệu gốc (.xlsx / .csv / .sqlite)"] --> B["data_loader.py: gỡ ô gộp, đọc nhiều sheet"]
    B --> C["cleaner.py: chuẩn hóa ngày, tiền tệ, đơn vị"]
    C --> D["BusinessContext + In-Memory DuckDB"]

    Q["Câu hỏi tiếng Việt + as_of_date + calendar.csv"] --> E["pipeline.py"]
    E --> E1["MTDGrowthAgent"]
    E1 --> E2["MonthlyGrowthAgent"]
    E2 --> E3["DailyOrderParaphraseAgent"]
    E3 --> F["HybridAgent + intent_parser.py"]

    D --> F
    F -->|"Fast Path: SQL xác định (mặc định ở Freeze #36)"| G["_technical_abstain_gate"]
    F -.->|"Slow Path tùy chọn (tắt ở Freeze #36)"| H["slow_path.py (Qwen2.5-Coder + Metric Guard)"]
    H -.-> G

    G -->|"Hợp lệ"| O1["number / percent / string / date / boolean / list / table / unanswerable"]
    G -->|"NaN / Inf / Sai kiểu"| O2["abstain"]
```

Cổng `_technical_abstain_gate` trong [`hybrid_agent.py`](src/zaic_2026_datamate/hybrid_agent.py) chặn đầu ra dựa trên tín hiệu thực thi thay vì ngưỡng tự tin cảm tính. Giá trị `NaN`/`Inf`, kiểu `bool` lọt vào `number`/`percent`, chuỗi hoặc bảng rỗng, ngày không tồn tại trên lịch, hay kết quả lệch kiểu câu hỏi đều bị ép về `abstain`.

### Các nhóm module chính trong `src/zaic_2026_datamate/`

Toàn bộ gói nguồn gồm 37 file Python (27.305 dòng), trong đó ba file nặng nhất là `semantic_contract.py` (6.178 dòng), `intent_parser.py` (3.159 dòng) và `domain_ext.py` (2.257 dòng).

| Nhóm chức năng | File mã nguồn chính | Nhiệm vụ |
| :--- | :--- | :--- |
| Đọc và làm sạch dữ liệu | [`data_loader.py`](src/zaic_2026_datamate/data_loader.py), [`cleaner.py`](src/zaic_2026_datamate/cleaner.py), [`schema_linker.py`](src/zaic_2026_datamate/schema_linker.py) | Gỡ ô gộp Excel, đọc sheet ẩn, dò tiêu đề nhiều dòng, cắt dòng tổng cuối bảng, đổi tiền tệ Việt Nam, đổi serial ngày Excel, liên kết thực thể bằng `rapidfuzz`. |
| Điều phối chuỗi agent | [`pipeline.py`](src/zaic_2026_datamate/pipeline.py), [`hybrid_agent.py`](src/zaic_2026_datamate/hybrid_agent.py), [`intent_parser.py`](src/zaic_2026_datamate/intent_parser.py), [`paraphrase_fast.py`](src/zaic_2026_datamate/paraphrase_fast.py), [`monthly_growth.py`](src/zaic_2026_datamate/monthly_growth.py), [`mtd_growth.py`](src/zaic_2026_datamate/mtd_growth.py) | Xếp lớp wrapper theo thứ tự ưu tiên, phân tách ngữ pháp thời gian tiếng Việt, chạy Fast Path và áp cổng kiểm tra kỹ thuật đầu ra. |
| Hợp đồng ngữ nghĩa | [`semantic_contract.py`](src/zaic_2026_datamate/semantic_contract.py), [`growth_semantics.py`](src/zaic_2026_datamate/growth_semantics.py), [`revenue_metric.py`](src/zaic_2026_datamate/revenue_metric.py), [`sales_status.py`](src/zaic_2026_datamate/sales_status.py) | Lọc đơn hủy và đơn trả hàng (kể cả trả một phần), phát hiện cột trạng thái biến thể, kiểm tra biên dữ liệu cho tăng trưởng kỳ trước và MTD. |
| Nghiệp vụ và phân tích | [`domain_ext.py`](src/zaic_2026_datamate/domain_ext.py), [`price_change.py`](src/zaic_2026_datamate/price_change.py), [`debt_analytics.py`](src/zaic_2026_datamate/debt_analytics.py), [`inventory_batch_analytics.py`](src/zaic_2026_datamate/inventory_batch_analytics.py), [`in_out_ledger.py`](src/zaic_2026_datamate/in_out_ledger.py), [`purchase_analytics.py`](src/zaic_2026_datamate/purchase_analytics.py), [`profit_analytics.py`](src/zaic_2026_datamate/profit_analytics.py), [`rolling_window.py`](src/zaic_2026_datamate/rolling_window.py), [`multi_month_revenue.py`](src/zaic_2026_datamate/multi_month_revenue.py) | Tính công nợ, lợi nhuận, lô hàng và hạn dùng, sổ nhập xuất tồn, biến động giá bán, cửa sổ trượt và doanh thu gộp nhiều tháng. |
| Đặc thù ngành hàng | [`repair_shop.py`](src/zaic_2026_datamate/repair_shop.py), [`mobile_installment.py`](src/zaic_2026_datamate/mobile_installment.py), [`mother_baby.py`](src/zaic_2026_datamate/mother_baby.py) | Xử lý phiếu sửa xe theo thợ, ghép sổ nợ với lịch trả góp điện thoại, quy đổi đơn vị đóng gói hàng mẹ và bé. |
| Slow Path (thử nghiệm LLM) | [`slow_path.py`](src/zaic_2026_datamate/slow_path.py), [`llm_client.py`](src/zaic_2026_datamate/llm_client.py), [`selective_gate.py`](src/zaic_2026_datamate/selective_gate.py), [`prompt_generator.py`](src/zaic_2026_datamate/prompt_generator.py), [`provenance.py`](src/zaic_2026_datamate/provenance.py) | Gọi endpoint tương thích OpenAI cho `Qwen2.5-Coder`, kiểm tra nguồn gốc checkpoint và rà AST câu SQL trước khi thực thi. |
| Chạy container và chấm điểm | [`container_runner.py`](src/zaic_2026_datamate/container_runner.py), [`evaluation.py`](src/zaic_2026_datamate/evaluation.py), [`submission.py`](src/zaic_2026_datamate/submission.py), [`engine.py`](src/zaic_2026_datamate/engine.py) | Tự động dò cấu trúc `/data` chỉ đọc, ghi file `submission.jsonl` cùng log từng câu hỏi vào `/result/logs/` và tính điểm PA theo luật chấm. |

## 4. Xử lý dữ liệu bảng tính tiếng Việt

Sổ sách ghi tay chuyển sang Excel của tiểu thương Việt Nam có rất nhiều bẫy ở tầng định dạng vật lý. Nếu bỏ qua lớp làm sạch này và chạy SQL trực tiếp, câu trả lời dễ sai lệch nặng dù công thức đúng.

Ở bước nạp file (`data_loader.py` và `cleaner.py`), hệ thống gỡ toàn bộ ô gộp (`merged cells`), mở các sheet bị ẩn, dò bảng có tiêu đề ghép 2 đến 3 dòng và tự cắt dòng `Tổng cộng` ở cuối bảng để `SUM()` không bị nhân đôi doanh thu. Dữ liệu số và ngày được đưa về chuẩn chung: tiền tệ viết tắt (`100k`, `1.5tr`, `100.000 đ`) đổi về số nguyên VND, số serial ngày Excel (`45xxx`) cùng chuỗi `dd/mm/yyyy` đổi về ngày chuẩn, còn các lỗi gõ Telex hay gặp trong câu hỏi (`hoom`, `thangs`, `ngayf`, `bua`, `toi`) và cụm mốc thời gian (`đến hết`, `tới cuối`, quý, ngày lễ âm lịch) được chuẩn hóa trước khi trích xuất bộ lọc ngày.

Ở tầng truy vấn (`cleaner.py`, `semantic_contract.py`, `domain_ext.py`), hàm `ws_norm_sql` ép kiểu `VARCHAR`, cắt khoảng trắng đầu cuối, chuyển chữ thường và gom khoảng trắng thừa trước khi `JOIN` để không bị trượt khóa do dữ liệu gõ tay. Bộ lọc trạng thái đơn dò cả những tên cột biến thể (`tinh_trang_giao`, `trang_thai_dh`), loại đơn hủy và đơn có trả hàng (kể cả đơn chỉ trả một phần vẫn bỏ cả đơn theo rulebook). Với dữ liệu bán lẻ có nhiều đơn vị hoặc món kèm, hệ thống tự tách món chính và topping qua dấu ` + `, ghép sổ nợ với bảng trả góp, và quy đổi `Thùng`, `Lốc`, `Hộp`, `Lon` về đơn vị cơ bản dựa trên bảng quy đổi của từng cửa hàng.

## 5. Diễn biến qua 36 lần nộp và hai vòng Private Test

| Giai đoạn | Mốc / Bản nộp | Điểm Public / Ghi nhận | Thay đổi kỹ thuật chính |
| :--- | :--- | :---: | :--- |
| Khởi đầu | `v1.0` (Sub #1) | `-0.16700` | Chưa có cổng `abstain`, câu sai kéo điểm xuống âm. |
| Dựng nền dương | `v2.2` (Sub #6) | `+0.04300` | Siết bộ lọc từ chối, lần đầu đưa điểm Public vượt mốc dương. |
| Phase 2 | `v2.8` (Sub #12) | `+0.13400` | Chuyển trọng tâm sang DuckDB xác định kết hợp cổng từ chối, đạt `99.87%` precision trên LBO 5-Fold. |
| Phase 3 | `v3.0` (Sub #13) | `+0.13400` | Huấn luyện thử LoRA `Qwen2.5-Coder` trên Colab và ghép bộ kiểm tra công thức doanh thu. |
| Mở rộng nghiệp vụ | Sub #25 đến #27 | `+0.56800` -> `+0.61000` | Sub #27 đạt `775` đúng, `165` sai, `60` `abstain`. |
| Sụt điểm | Sub #28 (`c66bbeb`) | `+0.60800` | Trả lời thêm `22` câu nhưng sai `12` câu, mất ròng 2 điểm. Kiểm toán `3.000` câu Train phát hiện `108` lỗi bị che khuất do nhánh hardcode `dev_*`. |
| Xóa hardcode | Sub #29 (Mũi 8) | `+0.64500` | Xóa sạch nhánh rẽ theo `business_id`, khóa lại bằng test tĩnh và dựng quy trình kiểm tra 3 cổng. |
| Mũi 9 đến Mũi 11 | Sub #30 đến #32 | `+0.65500` -> `+0.81100` | Đóng gói container offline sớm, xử lý Telex, bảng header + detail, tách topping ` + `, quy đổi đơn vị và hoạt chất dược phẩm. |
| Mũi 12 | Sub #33 (`62f3e37`) | `+0.82500` | Đạt `3.000/3.000` câu Train và `710/710` câu Holdout, sai `0` câu. |
| Mũi 13 và 14 | Sub #35 và #36 (`58f08e8`) | `+0.84900` | Sửa `12` câu sai tiềm ẩn, thêm chuẩn hóa khoảng trắng `ws_norm_sql` và nhận diện cột trạng thái biến thể; chốt Docker Freeze cuối cùng. |
| Private Test 1 | 20/11/2026 | `56` trả lời / `444` `abstain` | Chạy đúng image Freeze offline (`31.60s`), `48` `unanswerable`, `4` `number`, `2` `percent`, `2` `string`. |
| Private Test 2 | 27/11/2026 | `68` trả lời / `432` `abstain` | Chạy đúng image Freeze offline (`34.70s`), `65` `unanswerable`, `2` `number`, `1` `list`, xác minh 2 lượt byte-identical. |

<p align="center">
  <img src="assets/portal-submissions-v3.png" alt="Zalo AI Challenge 2026 DataMate Portal - Sub v2.8 va v3.0" />
</p>

*Ảnh chụp cổng nộp bài giai đoạn đầu (Sub #12 `v2.8` và Sub #13 `v3.0` tại mốc `0.13400`, trước đợt xóa hardcode và nâng điểm từ Mũi 8 đến Mũi 14).*

## 6. Kiểm thử 3 tầng và đóng gói Docker offline

Để sửa lỗi nhanh mà không làm gãy các nhóm câu hỏi cũ, mình tách kiểm thử thành ba tầng theo thời gian chạy:

1. Fast Gate (~20 giây): chạy `ruff check`, `pytest -m "not slow"` (501 unit tests) và kiểm toán nhanh 1 đến 2 doanh nghiệp liên quan trực tiếp tới phần vừa sửa.
2. Gate 1 và Gate 2 song song (~2 phút): chạy [`scripts/audit_train_errors.py`](scripts/audit_train_errors.py) với `--workers 8 --max-wrong 0` trên toàn bộ `3.000` câu Train (30 doanh nghiệp) đồng thời đối chiếu tập Holdout `710` câu (6 doanh nghiệp) trong `artifacts/v34-holdout/holdout.json`.
3. Gate 3 (Differential Diff): chạy [`scripts/compare_submissions.py`](scripts/compare_submissions.py) để soi từng câu chuyển từ `abstain` sang có đáp án hoặc đổi giá trị so với bản nộp trước đó. Những câu không chứng minh được trên dữ liệu song sinh ở tập Train sẽ giữ nguyên ở `abstain`.

Riêng bộ `pytest -m slow` dùng `BusinessContext` cache theo phiên trong `tests/conftest.py` và chạy một lần trước khi chốt đóng gói.

### Đóng gói và xác minh container offline

BTC chấm vòng chung kết bằng cách chạy lại chính Docker image đã nộp trong môi trường không có mạng (`--network none`), gắn `/data` chỉ đọc và yêu cầu sai lệch tái lập $|PA(\text{uploaded}) - PA(\text{re-run})| \le 0.03$.

[`Dockerfile`](Dockerfile) dựng từ `python:3.14-slim` kèm `uv 0.13.5`, cài phụ thuộc cố định qua `uv.lock`, đặt entrypoint `/code/predict.sh` gọi [`scripts/run_container.py`](scripts/run_container.py) và đẩy mọi file tạm sang `/tmp`. Khi chốt Freeze #36, script [`scripts/package_freeze_solution.sh`](scripts/package_freeze_solution.sh) build image `zaic2026-datamate:freeze`, chạy container với cờ `--network none --read-only --tmpfs /tmp:rw,exec,nosuid,size=2g`, hoàn thành `1.000` câu Public Test trong `277.93s` và khớp từng byte với bản chạy cục bộ.

| Thành phần xác minh | Giá trị checksum |
| :--- | :--- |
| Public Test `submission.jsonl` (SHA256) | `76b33a45349f183aac8c778b19c3f95966b90fd2af12e7badf4c0f60c33b924d` |
| Gói Docker Freeze `.tar.gz` (SHA256) | `dd32089d5acdf026b932cc63dba0dd64b1ea37865f7fd86c4f67499e9b2ad13d` |
| Gói Docker Freeze `.tar.gz` (MD5) | `ac7fb3c73fb3f158beb72b13ba57e43f` |
| Private Test 1 `submission.jsonl` (SHA256) | `f8705de81c3ca5c6fd319eef5c19fbb7cf638bd407349220f307252aaabcc4e4` |
| Private Test 2 `submission.jsonl` (SHA256) | `e35f92eebbe103bf44dc29557a3ea37a91e96c36a54ce3bcfc67176fee279f12` |

Thông tin gói Freeze lưu tại [`artifacts/freeze-package/checksums.txt`](artifacts/freeze-package/checksums.txt).

## 7. Năm bài học rút ra sau cuộc thi

### 1. Rẽ nhánh theo ID tập test làm mù hệ thống kiểm chứng
Từ Sub #25 đến Sub #28, mình thêm nhiều nhánh xử lý riêng cho một số cửa hàng `dev_*` trên Public Test để kéo điểm nhanh. Cách làm đó che mất lỗi gốc của bộ phân tích chung. Sau khi điểm tụt xuống `0.60800` ở Sub #28, chạy kiểm toán lại `3.000` câu Train lộ ra `108` câu đang tính sai.

Mình gỡ sạch mọi nhánh `dev_*` ở Sub #29, khóa quy tắc này bằng test tĩnh trong [`tests/test_phase1_dehardcode_and_rules.py`](tests/test_phase1_dehardcode_and_rules.py) rồi viết lại logic dựa trên cấu trúc cột và biên lịch chung. Qua 7 lần nộp tiếp theo, điểm Public đi từ `0.60800` lên `0.84900` trong khi tập Train và Holdout về `0` câu sai.

### 2. Tiền xử lý bảng tính quyết định phần lớn độ chính xác
Với sổ sách ghi tay của tiểu thương, lỗi hay rơi vào cấu trúc file đầu vào: tiêu đề nhiều tầng, ô gộp, dòng tổng cuối bảng, dấu cách thừa ở tên trạng thái đơn hay đơn vị đóng gói hỗn hợp. Làm sạch dứt điểm các lớp nhiễu này ngay tại `data_loader.py` và `cleaner.py` giúp câu SQL phía sau ngắn, dễ kiểm chứng và ổn định hơn hẳn việc đưa bảng thô vào prompt cho LLM.

### 3. Phân tầng kiểm thử giữ nhịp sửa lỗi mà không để lọt hồi quy
Đợi chạy xong `3.000` câu Train sau mỗi chỉnh sửa nhỏ khiến tốc độ lặp tụt mạnh. Tách rõ vòng phản hồi nhanh 20 giây cho từng lát cắt, vòng kiểm toán đa tiến trình 2 phút cho cả cụm thay đổi và bước so diff trước khi nộp giúp mình đi hết 14 mũi kỹ thuật mà không lặp lại cú sụt điểm kiểu Sub #28.

### 4. Kiểm thử container offline cần chạy từ sớm
Đưa bài kiểm tra `--network none --read-only` vào từ Mũi 10 (trước hạn chốt nhiều ngày) giúp phát hiện sớm các lỗi quyền ghi file tạm, đường dẫn tương đối và cách tìm thư mục `/data`. Nhờ vậy, khi vòng Private Test 1 và Private Test 2 mở ra sau đó, mình chỉ cần gắn dữ liệu mới vào đúng image Freeze cũ là chạy xong trong khoảng 35 giây, không phát sinh lỗi môi trường.

### 5. Hệ thống thuần luật xác định chạm trần rất thấp khi gặp ngành hàng mới
Trên 6 ngành đã có mặt trong tập Train, kiến trúc DuckDB xác định đạt `100%` Train/Holdout và `0.84900` Public. Kết quả đó khiến mình tắt Slow Path (`Qwen2.5-Coder`) ở bản Freeze để ưu tiên tốc độ và độ ổn định.

Sang Private Test 1 và Private Test 2, BTC tung ra 7 lĩnh vực mới (tiệm bánh, shop online sàn TMĐT, tiệm hoa, sổ chi tiêu gia đình, trường học, chấm công/lương, nhà trọ) với tên bảng và cấu trúc cột khác hoàn toàn. Vì không còn mô hình sinh truy vấn dự phòng, hệ thống chỉ trả lời được `56/500` câu ở Private 1 và `68/500` câu ở Private 2 (chủ yếu là câu `unanswerable` và một vài câu doanh thu trên `pos.sqlite`). Cơ chế `abstain` cứu được điểm không bị âm, nhưng khóa luôn khả năng cạnh tranh thứ hạng. Nếu làm lại bài toán tương tự, tầng xác định chỉ nên lo chuẩn hóa bảng tính, thực thi SQL an toàn và kiểm tra đầu ra; phần hiểu schema lạ bắt buộc phải có mô hình sinh SQL tổng quát hóa đa lĩnh vực đi cùng.

## 8. Cấu trúc thư mục

```text
.
├── assets/                  # Logo nhom va anh chup man hinh portal
├── artifacts/               # Cac moc replay, tap Holdout 710 cau, checksum Freeze va ket qua Private
│   ├── freeze-package/      # Checksum SHA256 & MD5 cua ban Docker Freeze #36
│   ├── private-test-final/  # Ket qua chay tap Private Test 1 ngay 20/11/2026
│   └── v34-holdout/         # Tap Holdout 710 cau / 6 doanh nghiep
├── docs/                    # Tai lieu kien truc va the le cuoc thi
│   ├── competition/         # The le PDF (VI/EN), FAQ va thong bao vong Private
│   ├── plans/               # 16 ban ke hoach nang cap tu v3.1 den Sub #36
│   ├── runbooks/            # 3 tai lieu huong dan danh gia local va phuc hoi checkpoint
│   └── specs/               # 8 ban dac ta ky thuat
├── notebooks/               # 5 notebook Colab huan luyen va phuc hoi LoRA Qwen2.5-Coder
├── scripts/                 # 24 script audit loi, so sanh ban nop, chay container va dong goi Docker
├── src/zaic_2026_datamate/  # 37 module ma nguon chinh (27.305 dong Python)
├── tests/                   # 37 file test (501 fast tests + slow regression tests)
├── AGENTS.md                # Quy uoc ky thuat cua repo
├── Dockerfile               # Cau hinh container chay offline (--network none)
├── IMPLEMENTATION_PLAN.md   # Ke hoach trien khai theo giai doan
├── ROADMAP.md               # Nhat ky 14 mui chien dich va 36 lan nop bai
├── ZAIC_2026_GUIDE.md       # Tom tat quy che cuoc thi
├── pyproject.toml & uv.lock # Khoa phien ban thu vien (Python >= 3.14)
└── submission.jsonl         # File ket qua nop bai sinh boi pipeline / container
```

## 9. Cài đặt và chạy lại cục bộ

Yêu cầu môi trường: Python `>= 3.14`, `uv` và Docker (nếu chạy kiểm thử container offline).

### Cài phụ thuộc

```bash
uv sync --frozen
```

### Chạy kiểm tra mã nguồn và bộ test nhanh (501 tests)

```bash
uv run ruff check src/ tests/
uv run python -m pytest -m "not slow" -q
```

### Kiểm toán tập Train (3.000 câu) và Holdout (710 câu)

Giải nén dữ liệu cuộc thi vào `data/train` và `data/public_test` trước khi chạy:

```bash
uv run python scripts/audit_train_errors.py --workers 8 --max-wrong 0
uv run python -m pytest -m slow -q
```

### Sinh `submission.jsonl` và chạy Docker offline

Chạy cục bộ trên tập Public Test:

```bash
uv run python scripts/generate_public_submission.py --output submission.jsonl
```

Đóng gói và kiểm chứng đối chiếu byte-identical trong Docker:

```bash
bash scripts/package_freeze_solution.sh
```

Hoặc chạy trực tiếp image `zaic2026-datamate:freeze` trên một thư mục dữ liệu bất kỳ theo đúng điều kiện chấm của BTC:

```bash
docker run --rm \
  --network none \
  --read-only \
  --tmpfs /tmp:rw,exec,nosuid,size=2g \
  -v "/duong/dan/toi/bo_du_lieu:/data:ro" \
  -v "/tmp/zaic_result:/result:rw" \
  zaic2026-datamate:freeze
```

## 10. Giấy phép

Mã nguồn trong kho lưu trữ phát hành theo giấy phép MIT, xem chi tiết tại [`LICENSE`](LICENSE). Các tài liệu thể lệ, câu hỏi thường gặp và thông báo trong thư mục `docs/competition/` thuộc bản quyền Ban Tổ chức Zalo AI Challenge.
