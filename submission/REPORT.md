# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phạm Hoàng Đức Minh · MSSV/team: `2A202604114`

Máy đo: Apple M5, 10 lõi logic, RAM 24 GiB, macOS 27.2 arm64, Docker Compose 5.6.1; dùng `compose.yaml` (không dùng `compose.small.yaml`). Đây là thông tin máy tại thời điểm đo.

Mọi số liệu hiệu năng dưới đây lấy từ các tệp `results/` của lượt đo này; cấu hình hoặc dòng dữ liệu được ghi cùng kết luận. Các phân bổ thời gian, ngoại suy và đề xuất được đánh dấu là ước lượng. Báo cáo gọn theo memo; Phần E là kết luận kiến trúc, không phải tư vấn pháp lý.

## Phần A: ngân sách SLO

### A1. Ngân sách 100 ms

| Bước luồng phê duyệt | Ngân sách | Cơ sở |
|---|---:|---|
| Nhận yêu cầu, xác thực, định tuyến | 8 ms *(ước lượng)* | Dự phòng cho gateway và kiểm tra đầu vào. |
| Đọc hồ sơ, lấy feature | 25 ms *(ước lượng)* | Dự phòng I/O dữ liệu giao dịch. |
| Tạo/chuẩn hóa embedding | 10 ms *(ước lượng)* | Dự phòng xử lý trước truy vấn. |
| Tra vector | **≤25 ms p99** | Ngân sách thành phần cần giữ trong luồng. |
| Chấm điểm và luật gian lận | 20 ms *(ước lượng)* | Dự phòng model và rule engine. |
| Ghi quyết định, audit | 7 ms *(ước lượng)* | Ghi nhận kết quả và dấu vết. |
| Trả phản hồi / mạng | 5 ms *(ước lượng)* | Dự phòng đường truyền và phản hồi. |
| **Tổng** | **100 ms** | |

Đây là ngân sách thiết kế, không phải đo từng thành phần. p99 hạn chế độ trễ ở đuôi, tránh việc trung bình thấp che khuất giao dịch chậm. Cần đo p99 toàn luồng riêng; p99 các bước không nhất thiết cộng thành p99 end-to-end.

### A2. Exact search

Ở [fraud.csv](../results/fraud.csv), dòng `index=none` (`setting=exact`, `k=10`), exact search có **p50 3,979 ms, p99 6,972 ms** trên PaySim subset **100.000 dòng** ([paysim-stats.json](../data/paysim/paysim-stats.json), `subset_rows`). Vì p99 thấp hơn ngân sách vector 25 ms, exact search vẫn đủ ở quy mô đo; ANN chưa bắt buộc chỉ để đáp ứng latency tại quy mô đó.

Ngoại suy đến 100 triệu dòng: giả định quét chính xác toàn bộ dòng, số chiều và chi phí mỗi dòng không đổi, không có cải thiện từ cache/phân phối/song song hóa; độ trễ tăng tuyến tính theo số dòng. Khi đó 1.000× dòng cho p99 ước lượng **6.972 giây**. Đây là mô hình thô để chỉ ra lý do ANN quan trọng ở quy mô lớn, không phải dự báo hiệu năng production.

### A3. Ramp, Little và replica

Các dòng ramp liền kề cho thấy đầu gối giữa `conc=16` và `conc=32`: QPS chỉ tăng từ 3.969,5 lên 3.999,2, nhưng p99 tăng từ 11,57 lên 32,03 ms, vượt SLO. Ở `conc=64`, QPS giảm còn 3.750,5 và p99 tăng lên 164,35 ms. Nguồn: [ramp.csv](../results/ramp.csv), các dòng `conc=16,32,64`; đường cong: [ramp.png](../results/ramp.png).

| conc | QPS | mean (ms) | p99 (ms) | `L = QPS × mean_ms / 1.000` | `conc` |
|---:|---:|---:|---:|---:|---:|
| 1 | 916,6 | 1,09 | 2,42 | 1,00 | 1 |
| 2 | 1.738,3 | 1,15 | 2,50 | 2,00 | 2 |
| 4 | 2.790,7 | 1,43 | 3,97 | 3,99 | 4 |
| 8 | 3.430,9 | 2,33 | 6,67 | 7,99 | 8 |
| 16 | 3.969,5 | 4,03 | 11,57 | 16,00 | 16 |
| 32 | 3.999,2 | 8,00 | 32,03 | 31,99 | 32 |
| 64 | 3.750,5 | 17,13 | 164,35 | 64,25 | 64 |

`L` gần `conc` ở mọi điểm, phù hợp định luật Little trong sai số làm tròn của `mean_ms`. Chọn mức bảo thủ **1.738,3 truy vấn vector/s mỗi replica** tại `conc=2`, p99 2,50 ms. Giả định một truy vấn vector/giao dịch: `ceil(2.000 / 1.738,3) = 2` replica. Nếu có `v` truy vấn/giao dịch thì cần `ceil(2.000 × v / 1.738,3)` replica; phép tính chưa cộng headroom/HA.

## Phần B: index và đánh đổi

### B1. Điểm đạt recall ≥0,90

Chọn `--set` có mức thăm dò nhỏ nhất vẫn đạt recall ≥0,90 trong mỗi engine; QPS là sweep ở `conc=8`. Tham số build theo cấu hình lab trong [LAB.md](../docs/LAB.md) mục B1; số đo trong [sweep.csv](../results/sweep.csv) và [state.json](../results/state.json).

| Engine | `--opt` / kiểu index | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | `m=16,ef_construction=64`, HNSW float32 | 44,7 | 371,1 | 881,1 | `ef_search=20` | 0,9031 | 5.241,1 |
| pg-vchordrq | `lists=300,build_threads=4`, IVF + RaBitQ | 9,2 | 394,4 | 904,0 | `probes=10` | 0,9037 | 3.059,5 |
| qd-int8 | `m=16,ef_construct=64`, HNSW + int8 | 4,0 | 1.689,0 | 1.015,0 | `ef=32` | 0,9070 | 5.352,4 |

VectorChord build nhanh hơn HNSW **4,86×** (`44,7/9,2`), nhưng tại điểm recall vừa qua 0,90 QPS thấp hơn HNSW (3.059,5 so với 5.241,1). Qdrant int8 có QPS cao nhất ở điểm chọn nhưng dung lượng lớn nhất trong ba số đo này. [Biểu đồ Pareto](../results/pareto.png) thể hiện recall@10 so với QPS closed-loop.

Không có phép đo `pg-halfvec` trong `sweep.csv`; do đó không kết luận phần trăm giảm dung lượng hoặc QPS của halfvec trên máy này. Về biểu diễn thô, float16 dùng một nửa số byte/vector so với float32, nhưng tổng dung lượng index còn overhead và phải đo lại.

### B2. Độ dao động

Ba lần chạy lại `pg-hnsw`, `ef_search=40`, trong [sweep.csv](../results/sweep.csv): QPS **2.887,1; 3.722,4; 3.836,4**, recall **0,9538** ở cả ba lượt. Biên QPS là **949,3** (32,9% từ thấp nhất đến cao nhất); recall không dao động ở độ chính xác ghi trong tệp. Với chỉ ba lượt, chênh QPS dưới khoảng 950 chưa thuyết phục; đây là ngưỡng thực dụng theo biên quan sát, không phải kiểm định thống kê.

### B3. PaySim: recall và catch

`catch_at_fpr` dưới đây là **catch tại FPR 1%**. Nguồn: [fraud.csv](../results/fraud.csv); `k=10`, cấu hình hiển thị trong cột tham số.

| Index | Tham số | Recall@k | Fill | Catch@FPR 1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact | `index=none` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 6,972 |
| HNSW m=16 | `ef_search=5`, build 1 | 0,4885 | 0,5006 | 0,8774 | 0,9631 | 0,603 |
| HNSW m=16 | `ef_search=10`, build 1 | 0,9751 | 1,0000 | 0,8736 | 0,9762 | 0,406 |
| HNSW m=4 | `ef_search=5`, build 1 | 0,4368 | 0,5003 | 0,8650 | 0,9618 | 0,520 |
| IVFFlat | `lists=265, probes=1` | 0,8759 | 0,9988 | 0,8955 | 0,9789 | 0,508 |

**B3a.** HNSW `ef_search=5` chỉ thăm dò tối đa 5 ứng viên trong khi cần `k=10`, nên fill xấp xỉ 0,5; IVFFlat `probes=1` cũng có fill dưới 1 (0,9988). Truy vấn vẫn có thể chạy thành công nhưng trả ít hơn `k`. Production cần giám sát `fill = returned_rows/k` cùng recall; chỉ đếm exception sẽ bỏ sót kết quả thiếu.

**B3b.** So với exact (recall 1,0000; catch 0,8915), hai lượt HNSW `m=16, ef=5` giảm recall lần lượt **0,5115/0,5186**, nhưng catch chỉ giảm **0,0141/0,0119**. Hai build HNSW `m=4, ef=5` giảm recall **0,5632/0,6206**, catch giảm **0,0265/0,1597** ([fraud.csv](../results/fraud.csv), các dòng `hnsw.ef_search=5`, build `m=16` và `m=4`). Recall đếm mọi hàng xóm bị bỏ lỡ như nhau; catch phụ thuộc các hàng xóm bị bỏ lỡ có mang nhãn gian lận hay không. Biến động giữa build `m=4` lớn, nên cần nhiều lượt hơn trước khi khái quát.

**B3c.** Exact đạt p99 6,972 ms ở 100.000 dòng, thấp hơn ngân sách; ANN ở các điểm trên có p99 khoảng 0,4–0,6 ms. ANN mua thêm headroom/throughput, nhưng ở quy mô này không bắt buộc để đạt p99 25 ms. Nếu quét tuyến tính đến 100 triệu dòng, ngoại suy thô ở A2 cho p99 khoảng 6,972 giây; ANN khi đó có giá trị rõ hơn, đổi lại cần kiểm soát recall/catch.

**B3d.** Tỷ lệ gian lận PaySim theo tuần là **0,225%; 0,149%; 0,335%; 1,881%; 2,815%** ở tuần 0–4 ([paysim-stats.json](../data/paysim/paysim-stats.json), `fraud_rate_by_week`). Bộ nhớ chỉ chứa hồ sơ cũ có thể không đại diện hành vi gian lận mới, làm giảm chất lượng hàng xóm và catch. Hồ sơ vừa xác nhận phải truy vấn được trong tối đa 2 giây; race đo insert lag p99 0,094 giây, nhưng p99 không chứng minh mọi insert đều dưới giới hạn.

## Phần C: lọc theo chi nhánh và RLS

### C1. Bảng 3 × 7 và fill kỳ vọng

`ef_search=40`, `k=10`; số ứng viên kỳ vọng trước filter là `40 × share`; fill kỳ vọng là số đó chia cho `k`, chặn tối đa ở 1. Với share thực đo trong [branch.csv](../results/branch.csv): branch 1: `40×0,0978=3,912` ứng viên, fill kỳ vọng **0,3912**; branch 18: `40×0,0104=0,416`, fill **0,0416**; branch 95: `40×0,002=0,080`, fill **0,0080**. Đây là kỳ vọng gần đúng cho hậu lọc ANN, không phải giới hạn cứng.

| Chi nhánh (share) | Chế độ | Fill | Recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (0,0978) | post-filter | 0,390 | 0,3650 | 0,751 | 0 | HNSW index scan |
| 1 (0,0978) | iterative-strict | 1,000 | 0,9037 | 0,877 | 0 | HNSW index scan |
| 1 (0,0978) | iterative-relaxed | 1,000 | 0,9147 | 0,678 | 0 | HNSW index scan |
| 1 (0,0978) | exact-btree | 1,000 | 1,0000 | 3,935 | 0 | btree bitmap + sort |
| 1 (0,0978) | rls | 0,390 | 0,3650 | 1,788 | 0 | HNSW index scan |
| 1 (0,0978) | rls-iterative | 1,000 | 0,9037 | 1,715 | 0 | HNSW index scan |
| 1 (0,0978) | qdrant | 1,000 | 0,9900 | 0,884 | 0 | Qdrant filtered HNSW |
| 18 (0,0104) | post-filter | 0,044 | 0,0443 | 0,532 | 0 | HNSW index scan |
| 18 (0,0104) | iterative-strict | 1,000 | 0,8967 | 7,997 | 0 | HNSW index scan |
| 18 (0,0104) | iterative-relaxed | 1,000 | 0,9367 | 2,901 | 0 | HNSW index scan |
| 18 (0,0104) | exact-btree | 1,000 | 1,0000 | 0,793 | 0 | btree bitmap + sort |
| 18 (0,0104) | rls | 0,044 | 0,0443 | 2,158 | 0 | HNSW index scan |
| 18 (0,0104) | rls-iterative | 1,000 | 0,8967 | 9,196 | 0 | HNSW index scan |
| 18 (0,0104) | qdrant | 1,000 | 1,0000 | 0,795 | 0 | Qdrant payload-index scan (exact) |
| 95 (0,0020) | post-filter | 1,000 | 1,0000 | 0,342 | 0 | btree bitmap + sort |
| 95 (0,0020) | iterative-strict | 1,000 | 1,0000 | 0,396 | 0 | btree bitmap + sort |
| 95 (0,0020) | iterative-relaxed | 1,000 | 1,0000 | 0,677 | 0 | btree bitmap + sort |
| 95 (0,0020) | exact-btree | 1,000 | 1,0000 | 0,383 | 0 | btree bitmap + sort |
| 95 (0,0020) | rls | 1,000 | 1,0000 | 1,660 | 0 | btree bitmap + sort |
| 95 (0,0020) | rls-iterative | 1,000 | 1,0000 | 1,276 | 0 | btree bitmap + sort |
| 95 (0,0020) | qdrant | 1,000 | 1,0000 | 0,641 | 0 | Qdrant payload-index scan (exact) |

Ở branch 1 và 18, fill post-filter/RLS gần kỳ vọng 0,3912 và 0,0416; nhiều hàng bị filter bỏ đi nên kết quả thiếu dù `foreign_rows=0`. Ở branch 95, planner chọn B-tree exact nên fill thực tế là 1, không phải 0,008.

### C2–C3. Chọn đường truy vấn

Chi nhánh nhỏ nhất (branch 95, share 0,0020) dùng `btree bitmap + sort` cho cả bảy chế độ, recall 1,0; quét chính xác tập nhỏ rẻ hơn ANN. Ở chi nhánh lớn (branch 1, share 0,0978), exact-btree cũng đạt recall 1,0, p99 **3,935 ms**; cao hơn các phép đo ANN có filter nhưng vẫn dưới ngân sách vector 25 ms ([branch.csv](../results/branch.csv), `branch=1, mode=exact-btree`). Đề xuất để planner quét B-tree chính xác ở chi nhánh nhỏ, dùng iterative ANN ở chi nhánh lớn khi chi phí exact tăng; chọn theo cardinality/số điểm khớp chứ không chỉ theo phần trăm. Qdrant cũng chọn payload exact khi 1.864 hoặc 358 điểm khớp nhỏ hơn `full_scan_threshold≈2.560`, và filtered HNSW cho 17.605 điểm ở branch 1.

Trên cùng branch 18, iterative-strict đạt recall 0,8967, p99 7,997 ms; iterative-relaxed đạt recall 0,9367, p99 2,901 ms ([branch.csv](../results/branch.csv), `branch=18`). Relaxed cho phép thứ tự khoảng cách hơi lệch để giảm chi phí quét; p99 là một lượt 300 truy vấn nên cần thận trọng khi so. Phải bọc bằng CTE `MATERIALIZED` rồi sắp xếp lại ở ngoài để bảo đảm thứ tự top-k cuối cùng; nếu bỏ bước đó, kết quả có thể đủ `k` nhưng không theo khoảng cách chính xác.

### C4. Kiểm thử cô lập

Nguồn: [leak-20261207-202005.json](../results/leak-20261207-202005.json). `expected foreign` là kết quả mong đợi của probe; `1` chỉ dành cho ETL đã được cấp quyền bypass và phải nằm trong audit.

| Phép thử | `visible_rows` | `foreign_rows` | Mong đợi / ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL branch` | 1.864 | 0 | 0: truy vấn an toàn |
| analyst quên đặt branch | 0 | 0 | 0: fail-closed |
| pool giữ `SET` của request trước | 17.605 | 17.605 | 0: rò; ngữ cảnh session còn sót |
| view superuser, `security_invoker=false` | 180.000 | 178.136 | 0: rò; view bỏ qua RLS |
| view `security_invoker=true` | 1.864 | 0 | 0: đã sửa |
| hàm `SECURITY DEFINER` top-k | 10 | 8 | 0: rò; chạy bằng quyền owner |
| hàm `SECURITY INVOKER` top-k | 2 | 0 | 0: đã sửa |
| role `BYPASSRLS` (ETL) | 180.000 | 178.136 | 1: bypass có chủ đích, phải audit |

Phòng ngừa và CI cho bốn đường lách ([GUIDE.md](../docs/GUIDE.md), mục 2.4):

1. **Connection pool:** đặt `app.branch_id` bằng `set_config(..., true)` trong mọi transaction, không dùng `SET` ở mức session. CI chạy request branch 1 rồi request thiếu branch trên cùng connection; request sau phải thấy 0 dòng.
2. **View:** dùng `security_invoker=true` và role ứng dụng không có `BYPASSRLS`. CI truy vấn view với hai branch khác nhau, xác nhận chỉ thấy dữ liệu branch được cấp.
3. **Hàm definer:** tránh `SECURITY DEFINER` cho top-k; nếu bắt buộc, kiểm tra quyền và lọc branch rõ ràng. CI gọi hàm bằng role analyst; `foreign_rows` phải bằng 0.
4. **Role bypass:** không dùng role ETL trong ứng dụng; giới hạn mục đích, quyền và audit. CI xác nhận role ứng dụng không có thuộc tính `BYPASSRLS`, role ETL chỉ thuộc allowlist và mọi truy vấn vượt phạm vi được ghi log.

### C5. Qdrant

Payload index lọc `branch_id` trước/trong lúc tìm; branch 18 và 95 dùng payload-index exact vì số điểm khớp dưới ngưỡng khoảng 2.560, branch 1 dùng filtered HNSW nên là approximate ([branch.csv](../results/branch.csv), các dòng `mode=qdrant`). Qdrant không có RLS: API truy vấn tin cậy phải lấy branch từ claim đã xác thực, tự thêm filter và từ chối request thiếu claim; không cho client tự chọn filter tùy ý. Cái giá là thêm hop/dịch vụ, độ trễ và vận hành, cùng trách nhiệm phân quyền, audit, backup/restore và xoá ở hệ thống thứ hai.

## Phần D: cuộc đua giờ cao điểm

**Cấu hình chính thức:** `team=2A202604114`, `engine=qd-int8`, `opt=""` (build mặc định), `set="ef=32"`; khớp [race-config.json](race-config.json), [race-attempts.csv](../results/race-attempts.csv) và dòng duy nhất trong [leaderboard.csv](../results/leaderboard.csv). JSON tương ứng: [race-2A202604114-qd-int8-20261207-204638.json](../results/race-2A202604114-qd-int8-20261207-204638.json).

| QPS | Recall sau churn | p99 (ms) | Lỗi | Ghost | `insert_lag_p99_s` | `erasure_lag_p99_s` | `write_ratio` | Sáu SLO |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 7.263,2 | 0,9049 | 5,62 | 0 | 0 | 0,094 | 0,074 | 0,996 | **Đạt cả 6** |

Sáu kiểm tra trong JSON đều `true`: recall ≥0,90; p99 ≤25 ms; không lỗi; không ghost; insert lag p99 ≤2 s; write ratio ≥0,95. Write ratio dùng tỷ lệ thấp hơn giữa insert và số khách đã xoá: 2.995/3.000 insert và 239/240 khách được xoá. Các lag là giây, từ cùng lượt race.

Hai lượt tập dượt: qd-int8 đạt QPS 5.690,6, p99 7,39 ms, recall sau churn 0,9522, insert/erasure lag p99 0,096/0,084 s; pg-vchordrq đạt QPS 3.361,4, p99 14,77 ms, recall 0,9031, lag 0,094/0,076 s ([churn-qd-int8-20261207-202407.json](../results/churn-qd-int8-20261207-202407.json), [churn-pg-vchordrq-20261207-202256.json](../results/churn-pg-vchordrq-20261207-202256.json)). Đây là tập dượt, không thay thế lượt race chính thức.

Năm lý do chọn cấu hình:

1. Exact p99 6,972 ms đạt ngân sách ở 100K dòng, nhưng ngoại suy tuyến tính đến 100M cho thấy cần ANN để mở rộng.
2. Qd-int8 `ef=32` đạt recall 0,907 và QPS 5.352,4 ở sweep; race xác nhận recall 0,9049, p99 5,62 ms dưới tải ghi/xoá.
3. QPS race 7.263,2 vượt nhu cầu giả định 2.000 truy vấn vector/s; insert lag p99 0,094 s đáp ứng mục tiêu độ tươi 2 s.
4. Lọc ANN hậu kiểm ở chi nhánh khoảng 1% chỉ cho fill 0,044 và recall 0,0443; cần iterative scan, exact theo cardinality hoặc Qdrant payload filter.
5. Qdrant đạt tải tốt nhưng không có RLS; chỉ đưa vào production sau khi gateway bắt buộc filter và kiểm soát được việc xoá/backup ở hệ thống riêng.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất có điều kiện:** Postgres là nguồn sự thật cho giao dịch, `customer_id`, lineage và quyền; Qdrant int8 là tầng ANN riêng sau một retrieval API tin cậy. Số đo ủng hộ hiệu năng: race `qd-int8, ef=32` đạt QPS 7.263,2, p99 5,62 ms, recall 0,9049; Qdrant ở branch khoảng 1% (`branch=18`) fill/recall 1,0/1,0 vì payload-index exact. Tuy nhiên **catch@FPR 1% của qd-int8 chưa được đo**: lệnh fraud chỉ hỗ trợ exact, HNSW và IVFFlat. Số tham chiếu PaySim không thay thế được phép đo đó; cần benchmark catch theo cấu hình production trước khi phê duyệt.

Gateway phải lấy `branch_id` từ danh tính/claim đã xác thực và luôn gắn filter; test leak phát hiện rò qua pool giữ session, view owner và hàm definer (lần lượt 17.605/17.605, 180.000/178.136 và 10/8 dòng thấy/chéo). Rủi ro còn lại là lỗi gateway, bypass quyền và hai hệ thống không đồng bộ; RLS ở Postgres không bảo vệ truy vấn trực tiếp Qdrant.

Giao dịch/thẻ và lịch sử tài khoản là dữ liệu nhạy cảm theo NĐ 356/2025 Điều 4 khoản 1 điểm k; giới hạn quyền và quy trình theo khoản 2. Luật 91/2025 Điều 4 khoản 1 điểm d và Điều 14 quy định quyền xoá có ngoại lệ; NĐ 356 Điều 5 khoản 4 nêu thời hạn thực hiện. Dùng lineage `customer_id` để tạo tombstone, chặn kết quả ngay, rồi xoá cả bản ghi và vector; race đo erasure lag p99 0,074 s và 0 ghost, nhưng chỉ xác nhận không còn truy vấn thấy, không xác nhận mọi byte đã bị loại khỏi đĩa/backup. VACUUM/optimizer thu hồi bản ghi chết hoặc segment, không tự chứng minh xoá an toàn; cần quy trình backup retention và biện pháp xoá/cryptographic erasure được kiểm chứng. Nếu có nghĩa vụ lưu hồ sơ theo ngoại lệ Luật 91 Điều 14 khoản 2/Điều 19, cách ly hồ sơ theo mục đích pháp lý và loại vector khỏi index phục vụ.

Giả định sơ bộ hệ thống phê duyệt thẻ trực tuyến là cấp độ 3 theo TT 09/2020 Điều 5; cần chủ hệ thống xác nhận cấp độ và kiểm tra hiệu lực văn bản sửa đổi. Giao dịch là thông tin cá nhân theo Điều 4; phân loại vector theo khả năng nhận diện, mã hóa khi lưu theo Điều 8. Thiết kế vận hành cần backup/restore (Điều 22), log tập trung/retention (Điều 26), role tối thiểu và service account có chủ trách nhiệm (Điều 28), tách production khỏi test (Điều 20). Thêm Qdrant nghĩa là phải áp dụng các kiểm soát này, khôi phục thử và lập phương án dự phòng riêng.

**Rollback:** kích hoạt khi recall/catch, p99, freshness hoặc cô lập vi phạm; giữ index/collection cũ và chuyển alias/feature flag về phiên bản trước, đồng thời dừng cấp dữ liệu cho index mới. Ước lượng **10–15 phút**, giả định phiên bản cũ còn nóng và chuyển route đã được diễn tập; chưa đo trong lab. Giới hạn bằng chứng: PaySim là mô phỏng; Cohere 100K chỉ proxy; dữ liệu branch tổng hợp; closed-loop có coordinated omission; 100K vector không đại diện quy mô production. Không đưa dữ liệu khách hàng thật vào môi trường lab.

## Ghi chú dùng AI

Dùng AI để tổng hợp số liệu từ CSV/JSON, tính các tỷ lệ/độ dao động và biên soạn giải thích C–E. Đã kiểm lại các con số trong `results/fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `churn-*.json`, `leaderboard.csv` và race JSON. Kết luận kiến trúc và giả định pháp lý/vận hành cần chủ hệ thống/pháp chế xác nhận trước khi áp dụng production.
