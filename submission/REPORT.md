# Báo cáo Lab 21 · Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Phạm Hồng Khánh Huy** · MSSV `2A202603588` · Mã đua `2A202603588`

**Máy đo** · AMD Ryzen 7 8745H, 8 lõi vật lý / 16 luồng, RAM 16 GB, Windows 11 Home (build 26300), Docker Desktop với `compose.yaml`. Các lượt đo PostgreSQL dùng IPv4 loopback qua `PGHOSTADDR=127.0.0.1`.

## Phần A · Ngân sách độ trễ

**A1.** Ngân sách đề xuất cho luồng phê duyệt 100 ms, theo [đề bài](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút).

| Bước | Ngân sách (ms) | Cơ sở |
|---|---:|---|
| Mạng và cổng vào/ra | 15 | Truyền, định tuyến và đóng gói phản hồi |
| Xác thực và kiểm tra request | 10 | Kiểm tra quyền, định dạng và giao dịch trùng |
| Lấy và chuẩn hoá feature | 15 | Đọc trạng thái cần thiết và tạo vector |
| Tra vector | 25 | Truy vấn top-k, lọc chi nhánh và trả kết quả |
| Luật, mô hình và quyết định | 20 | Chấm điểm và áp dụng chính sách phê duyệt |
| Ghi dấu vết tối thiểu | 5 | Bàn giao bản ghi kiểm toán theo cơ chế bền vững |
| Dự phòng | 10 | Dao động mạng, tài nguyên và hàng đợi |
| **Tổng** | **100** | **Ngân sách thiết kế** |

p99 phản ánh trải nghiệm của phần đuôi truy vấn. Trung bình có thể thấp dù một phần giao dịch thường xuyên gặp timeout khi hàng đợi dài. Đo p99 toàn luồng riêng vì percentile của các bước không cộng trực tiếp được.

**A2.** Exact search trên PaySim có p50 **8,771 ms** và p99 **10,453 ms** ở một client, với 70.119 dòng bộ nhớ. Exact đáp ứng ngân sách trong phép đo đó. Ngoại suy tuyến tính theo số dòng cho ngưỡng khoảng **168 nghìn dòng** `(70.119 × 25 / 10,453)` nếu giữ nguyên số chiều, kế hoạch truy vấn và chi phí mỗi dòng. Vượt mốc ước lượng này cần đo lại và đánh giá ANN hoặc thu hẹp tập ứng viên. Kích thước bộ nhớ và tải đồng thời có thể làm ngưỡng thực tế đổi. [Baseline `index=none`](../results/fraud.csv)

**A3.** Đầu gối ở khoảng **8 client**. Từ 4 lên 8 client, QPS tăng **1.863,3 → 2.582,6**. Lên 16 client, QPS còn **2.503,5** và p99 tăng **6,62 → 15,16 ms**. Ở 32 client, p99 **34,51 ms** vượt SLO. Kiểm Little tại 4 client cho `1.863,3 × 0,00215 ≈ 4,01`, tại 8 client cho `2.582,6 × 0,00310 ≈ 8,01`. Tính với một lookup mỗi giao dịch và điểm vận hành 8 client, tối thiểu **1 replica** theo `ceil(2.000 / 2.582,6)` trên tải chỉ đọc. Nếu yêu cầu chịu mất một replica thì bố trí **2** và xác minh lại trên tải hỗn hợp. [Ramp CSV](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

## Phần B · Chỉ mục và đánh đổi

**B1.** Điểm có tham số tìm kiếm thấp nhất trong sweep đạt recall@10 ≥ 0,90, ở 8 client. Cả ba lần build dùng `--opt` mặc định.

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall | QPS |
|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | 79,0 | 371,1 | 891,2 | `ef_search=20` | 0,9024 | 3.527,5 |
| `pg-vchordrq` | 9,0 | 394,4 | 905,8 | `probes=10` | 0,9052 | 2.193,9 |
| `qd-int8` | 7,0 | 402,0 | 621,6 | `ef=32` | 0,9047 | 3.571,9 |

VectorChord build mất khoảng **1/8,8** thời gian HNSW `(9,0/79,0)`. IVF + RaBitQ phân vùng và lượng tử hoá ứng viên, trong khi HNSW phải xây cạnh đồ thị. Tại điểm recall gần 0,90, VectorChord có QPS thấp hơn khoảng **38%** và chỉ mục lớn hơn **23,3 MB** trong phép đo này. Tăng số cụm dò giúp tăng recall nhưng tăng công việc mỗi truy vấn. Cột dung lượng của PostgreSQL đo index, còn của Qdrant đo cả collection. `halfvec` không nằm trong sweep này. [Sweep CSV](../results/sweep.csv) · [Biểu đồ recall–QPS](../results/pareto.png)

**B2.** Ba lượt lặp riêng ở `pg-hnsw/ef_search=40` đạt **2.463,6 / 2.508,2 / 2.464,5 QPS**, cùng recall **0,9545**. Biên độ QPS **44,6** (khoảng **1,8%** trung bình) là độ dao động quan sát được. Chênh lệch cỡ này cần lặp thêm ở cả hai cấu hình trước khi kết luận. Chẳng hạn, chênh **44,4 QPS** giữa hai dòng `qd-int8/ef=32` và `pg-hnsw/ef_search=20` quá nhỏ để xếp hạng chắc chắn từ bộ số hiện có. [Sweep CSV, các lượt lặp 16:26](../results/sweep.csv)

**B3.** Bảng PaySim trích các điểm phục vụ so sánh. A/B là hai lượt build độc lập của mỗi cấu hình HNSW. [Fraud CSV](../results/fraud.csv)

| Index · tham số · lượt | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 10,453 |
| HNSW m=16 · ef=5 · A | 0,4923 | 0,5005 | 0,8964 | 0,9678 | 1,094 |
| HNSW m=16 · ef=5 · B | 0,4913 | 0,5006 | 0,8920 | 0,9678 | 1,681 |
| HNSW m=16 · ef=40 · A | 0,9830 | 1,0000 | 0,8906 | 0,9787 | 1,251 |
| HNSW m=4 · ef=5 · A | 0,4582 | 0,5006 | 0,8624 | 0,9641 | 0,985 |
| HNSW m=4 · ef=5 · B | 0,4357 | 0,5008 | 0,8338 | 0,9558 | 1,008 |
| HNSW m=4 · ef=40 · A | 0,8684 | 1,0000 | 0,8820 | 0,9775 | 1,378 |
| HNSW m=4 · ef=40 · B | 0,8625 | 1,0000 | 0,8502 | 0,9741 | 1,009 |
| IVFFlat · lists=265 · probes=1 | 0,8809 | 0,9989 | 0,8895 | 0,9776 | 1,033 |
| IVFFlat · lists=265 · probes=8 | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 1,953 |

- **B3a.** `ef_search=5` với `k=10` cho khoảng nửa số hàng yêu cầu. Truy vấn thành công với tập ứng viên ngắn. Theo dõi `returned_count/k` và tỷ lệ request thiếu top-k theo chi nhánh hoặc cấu hình.
- **B3b.** So với exact, `m=16,ef=5` mất **50,77–50,87 điểm phần trăm (pp)** recall, còn catch dao động **cao hơn 0,05–0,49 pp**. Ở cùng ef, `m=4` mất **54,18–56,43 pp** recall và **2,91–5,77 pp** catch. Chênh catch nhỏ nhất giữa hai dải là **2,96 pp**, gần bằng biên độ **2,86 pp** giữa hai lần build m=4, nên độ lớn hiệu ứng còn bất định. `ef_construction` cũng đổi từ 64 xuống 16. Điểm gian lận ưu tiên hàng xóm gần theo trọng số nghịch đảo khoảng cách, nên mất hàng xóm có nhãn giống nhau có thể ít ảnh hưởng hơn mất vài hàng xóm gần mang nhãn quyết định. Theo dõi cả recall làm chỉ báo chất lượng tìm kiếm và catch tại FPR cố định làm chỉ số nghiệp vụ.
- **B3c.** HNSW `m=16,ef=40` (A) hạ p99 từ **10,453 xuống 1,251 ms** với catch **0,8906** so với **0,8915**. ANN mua thêm dư địa độ trễ và khả năng mở rộng. Nhân tuyến tính baseline lên 100 triệu dòng cho p99 khoảng **14,9 giây**. Đây là phép ngoại suy cảnh báo, cần benchmark theo số chiều, RAM, lọc và tải thật.
- **B3d.** Khi phân bố gian lận thay đổi theo tuần, bộ nhớ cũ có thể thiếu các mẫu mới và làm catch giảm ngay cả khi recall ổn định. Đo catch theo cửa sổ thời gian và dùng SLO độ tươi 2 s để hạn chế thời gian từ khi ca mới được xác nhận đến khi truy vấn thấy ca đó. [Đề bài B3d](../docs/LAB.md#b3-recall-có-phải-chỉ-số-nghiệp-vụ-không-paysim)

## Phần C · Lọc theo chi nhánh và RLS

Mỗi ô ghi **fill / recall / p99 ms**. Cả 21 dòng có `foreign_rows=0`. [Branch CSV](../results/branch.csv)

| Chế độ | Nhánh 1 · 9,78% | Nhánh 18 · 1,04% | Nhánh 95 · 0,20% |
|---|---|---|---|
| Post-filter | 0,388 / 0,3743 / 1,152 | 0,045 / 0,0440 / 1,425 | 1 / 1 / 1,053 |
| Iterative strict | 1 / 0,9360 / 2,090 | 1 / 0,9270 / 12,876 | 1 / 1 / 1,389 |
| Iterative relaxed | 1 / 0,9493 / 1,560 | 1 / 0,9710 / 5,388 | 1 / 1 / 1,257 |
| Exact btree | 1 / 1 / 6,869 | 1 / 1 / 2,449 | 1 / 1 / 1,384 |
| RLS | 0,388 / 0,3743 / 3,750 | 0,045 / 0,0440 / 4,170 | 1 / 1 / 4,205 |
| RLS iterative | 1 / 0,9360 / 5,609 | 1 / 0,9270 / 14,808 | 1 / 1 / 4,128 |
| Qdrant | 1 / 1 / 6,075 | 1 / 1 / 3,407 | 1 / 1 / 3,893 |

- **C1.** Với `ef_search=40` và `k=10`, giả sử ứng viên có cùng tỷ lệ chi nhánh như dữ liệu chung, fill kỳ vọng lần lượt là **0,391 / 0,042 / 0,008** theo `40 × share / 10`. Post-filter và RLS cùng cho **0,388 / 0,045 / 1**. Ở nhánh 1%, giao dịch viên nhận trung bình **0,45/10** kết quả. Kiểm thử chỉ đếm dòng lạ cũng đạt với tập rỗng, nên cần thêm kiểm tra fill trên truy vấn có đủ hàng cùng nhánh.
- **C2.** PostgreSQL dùng HNSW cho post-filter, iterative và RLS ở hai nhánh lớn hơn. Ở nhánh nhỏ nhất, planner lọc bằng **btree bitmap rồi sort theo khoảng cách**, tính đủ ứng viên hợp lệ nên recall bằng 1. Exact btree ở nhánh gần 10% có p99 **6,869 ms**, so với **2,449 ms** ở nhánh 1%. Ưu tiên exact cho tập nhỏ và thử iterative ANN khi số hàng cùng nhánh tăng. Xác nhận quyết định bằng `EXPLAIN`, fill, recall và p99.
- **C3.** Ở nhánh 1%, strict đạt recall **0,9270**, p99 **12,876 ms**. Relaxed đạt **0,9710** và **5,388 ms** trong lượt đo. Relaxed cho phép ứng viên đến hơi sai thứ tự khoảng cách, nên cần sort ngoài CTE materialized để đầu ra xếp hạng đúng trong tập ứng viên đã tìm. Một lượt với 300 truy vấn chỉ cho bằng chứng ban đầu về chênh lệch p99. [Branch CSV](../results/branch.csv)

**C4.** Kết quả kiểm tra trên dữ liệu giả lập. [JSON 8 phép thử](../results/leak-20261207-163520.json)

| Phép thử | Thấy | Khác nhánh | Kết quả |
|---|---:|---:|---|
| Analyst có ngữ cảnh nhánh hợp lệ | 1.864 | 0 | Chỉ thấy dữ liệu trong phạm vi |
| Analyst thiếu ngữ cảnh | 0 | 0 | Từ chối mặc định |
| Pool giữ ngữ cảnh cũ | 17.605 | 17.605 | Lẫn ngữ cảnh giữa request |
| View theo quyền owner | 180.000 | 178.136 | Quyền view vượt phạm vi analyst |
| View theo quyền người gọi | 1.864 | 0 | Áp dụng phạm vi analyst |
| Hàm theo quyền owner | 10 | 8 | Top-k có dữ liệu ngoài phạm vi |
| Hàm theo quyền người gọi | 2 | 0 | Top-k trong phạm vi |
| Role ETL có `BYPASSRLS` | 180.000 | 178.136 | Quyền đặc biệt của ETL |

| Kiểm soát | Điều kiện CI phải xác nhận |
|---|---|
| Đặt ngữ cảnh ở phạm vi transaction và giải phóng sạch connection | Request sau khi tái sử dụng connection chỉ thấy nhánh được xác thực. Thiếu ngữ cảnh thì trả 0 dòng hoặc bị từ chối. |
| View giao dịch dùng `security_invoker` | Với role ứng dụng và fixture hai nhánh, kết quả view chỉ chứa nhánh được cấp. |
| Hàm top-k dùng `SECURITY INVOKER` | Với cùng fixture, kể cả khi vector gần nhất thuộc nhánh khác, mọi hàng hàm trả về đều đúng nhánh. |
| Tách role ETL ra khỏi role ứng dụng, thu hẹp grant | Tài khoản ứng dụng thiếu `BYPASSRLS`, thiếu quyền kế thừa role ETL và không thấy hàng ngoài nhánh. |

**C5.** Qdrant dùng payload index để quét exact cho **358** và **1.864** điểm ở nhánh nhỏ. Nhánh lớn có **17.605** điểm nên dùng filtered HNSW khi vượt ngưỡng khoảng **2.560** vector. Quyết định theo số ứng viên cùng nhánh tương tự C2. API nội bộ lấy nhánh từ danh tính đã xác thực, gắn filter bắt buộc, từ chối thiếu ngữ cảnh và chỉ cấp quyền mạng đến Qdrant cho API đó. Đổi lại phải vận hành thêm lớp xác thực, theo dõi độ trễ và kiểm thử mọi đường truy cập. [Branch CSV](../results/branch.csv)

## Phần D · Cuộc đua giờ cao điểm

`2A202603588` · `qd-int8` · build mặc định · `ef=64` · **4.079,7 QPS**. p99 **7,58 ms**, recall@10 **0,9521**, **0 lỗi**, **0 ghost**, insert lag p99 **0,101 s**, erasure lag p99 **0,083 s** và `write_ratio=0,996` trên leaderboard. Lượt chính thức đạt cả 6 ngưỡng của lab. Điểm xếp hạng phụ thuộc lượt giảng viên chạy lại. [Leaderboard](../results/leaderboard.csv) · [Race JSON](../results/race-2A202603588-qd-int8-20261207-164326.json)

1. Ở 16 client, baseline HNSW đã qua điểm bão hoà khoảng 8 client và p99 tăng từ **6,62 lên 15,16 ms**, nên cần so dư địa trước tải ghi/xoá. [Ramp](../results/ramp.csv)
2. `qd-int8/ef=64` đạt **3.409,1 QPS** ở recall **0,9503**, so với **2.395,6 QPS** của `pg-hnsw/ef_search=40` ở recall **0,9545** trong sweep. [Sweep](../results/sweep.csv)
3. `ef=32` chỉ đạt recall **0,9047**, còn `ef=64` đạt **0,9503** với mức giảm khoảng **4,6%** QPS, vì vậy chọn điểm có dư địa recall. [Sweep](../results/sweep.csv)
4. HNSW PaySim `m=16,ef=5` (A) có recall **0,4923** và catch **0,8964**, nên cấu hình thắng theo recall vẫn cần một phép đo catch riêng trước khi dùng nghiệp vụ. [Fraud](../results/fraud.csv)
5. Qdrant ở nhánh khoảng 1% có fill **1,000** và **0 dòng lạ** khi gắn filter, nên triển khai thử phải giữ filter bắt buộc bên cạnh các kiểm tra SLO của race. [Branch](../results/branch.csv)

## Phần E · Memo kiến trúc gửi Hội đồng Rủi ro

**Đề xuất thử nghiệm có điều kiện.** Giữ PostgreSQL làm nguồn chuẩn và dùng Qdrant làm chỉ mục tái tạo được. `qd-int8/ef=64` đạt **4.079,7 QPS**, recall **0,9521**, p99 **7,58 ms** trong race. Phép lọc Qdrant riêng đạt fill **1,000** ở nhánh khoảng 1%. Catch@1% **0,8915** là baseline exact PaySim. Cần đo trực tiếp catch của Qdrant trên dữ liệu mục tiêu trước khi cấp quyền ảnh hưởng quyết định thẻ. [Race](../results/leaderboard.csv) · [Chi nhánh](../results/branch.csv) · [PaySim](../results/fraud.csv)

**Cô lập.** Bắt buộc filter từ danh tính đã xác thực tại API. CI bao phủ sót ngữ cảnh pool, view/hàm dùng quyền owner và đặc quyền ETL. Tài khoản quản trị, snapshot và truy cập trực tiếp cần được kiểm soát riêng. [Kiểm thử cách ly](../results/leak-20261207-163520.json)

**Xoá và lưu giữ.** Xử lý vector còn liên kết với lịch sử giao dịch như dữ liệu nhạy cảm theo NĐ 356, Điều 4 khoản 1 điểm k và khoản 2. Luật 91, Điều 4 khoản 1 điểm d và Điều 14 quy định quyền yêu cầu xoá, ngoại lệ và xoá an toàn. Dùng bảng lineage ánh xạ `customer_id` đến mọi vector, chặn tái nhập và truyền lệnh xoá đến cả index cũ, cache và bản phục hồi. Erasure lag p99 **0,083 s** chỉ đo bước kỹ thuật. Mốc phản hồi **2 ngày làm việc** và thực hiện **20 ngày** theo Điều 5 khoản 4 NĐ 356 còn phụ thuộc quy trình. VACUUM hay optimizer không chứng minh xoá an toàn trên đĩa và backup. Chỉ giữ hồ sơ khi bộ phận pháp chế xác nhận căn cứ theo Điều 14 khoản 2 và Điều 19 hoặc luật chuyên ngành, trong kho hạn chế quyền. Gỡ vector khỏi chỉ mục phục vụ nếu mục đích tra cứu đã hết. [Luật 91](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [NĐ 356](https://vanban.chinhphu.vn/?classid=0&docid=216387&pageid=27160) · [Race](../results/leaderboard.csv)

**Vận hành.** Giả định tối thiểu cấp 3 vì luồng thẻ phục vụ 24/7. Rà lại tiêu chí cấp 4 và cấp cao nhất của các thành phần (Điều 5). Xếp vector là thông tin cá nhân giao dịch và đề xuất phân loại nội bộ hạn chế tiếp cận, mã hoá khi lưu, chống thất thoát (Điều 4, 8). Áp dụng sao lưu và diễn tập khôi phục (Điều 22), log tập trung và log hiệu năng (Điều 26), tài khoản dịch vụ có người chịu trách nhiệm (Điều 28). Qdrant cần được đưa vào kiểm thử an toàn và quy trình thay đổi riêng (Điều 37, 41, 42). [TT 09/2020](https://congbao.chinhphu.vn/tai-ve-van-ban-so-09-2020-tt-nhnn-32321-33063?format=pdf) · [Bản hợp nhất TT 50/2024, có ghi việc bãi bỏ Điều 25 của TT 09](https://congbaocdn.chinhphu.vn/180507251028987904/2026/4/10/469216-1775814957_v1_1775815851_signed.pdf)

**Quay lui và giới hạn.** Nếu catch giảm ở canary, chuyển cờ định tuyến về phiên bản đã duyệt và giữ đồng bộ sự kiện xoá. Mục tiêu đổi tuyến trong vài phút cần xác minh bằng diễn tập. PaySim là mô phỏng, Cohere là proxy, closed loop có thể đánh giá thấp đuôi độ trễ và 100K vector nằm trong RAM. Cần xác nhận trên quy mô thật và tải open loop trước khi triển khai.

## Ghi chú dùng AI

Dùng ChatGPT/Codex để cài đặt, gỡ lỗi kết nối, chạy các lệnh gốc của lab, tổng hợp số đo và soạn bản nháp A–E. Người học chọn cấu hình race sau khi xem kết quả dượt. Các phép tính và trích dẫn số đo được đối chiếu từ CSV/JSON có liên kết trong bài. Trước khi nộp, người học rà lại lập luận chọn replica, phân biệt recall với catch, kiểm tra cấu hình trong leaderboard và xác nhận các giả định của memo.
