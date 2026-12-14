# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Trung Duy
Mã sinh viên: 2A202603387

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Haiku rẻ hơn Sonnet **20 lần** per call (`$0.0005` vs `$0.0100`), nhưng đắt hơn **3.93 lần** per resolved ticket (`$0.6486` vs `$0.1652`). Phần lớn cost của B là **human escalation** (`$45.00 / $45.40`, chiếm **99.1%**).
2. A và B có cost per resolved ticket bằng nhau khi chi phí escalation xấp xỉ **`$0.0851/ticket`** (giải `(3.2 + 8H)/92 = (0.4 + 30H)/70`).
3. Đo theo "requests served" hay "per token" chỉ thấy giá từng call mà bỏ qua số lần retry và tỉ lệ thất bại (escalation). Model rẻ hơn per call nhưng giải quyết kém hơn sẽ làm tổng cost per resolved ticket tăng mạnh.

## Bài 2 · Visibility & attribution

1. Tenant tốn nhất trên `prod` là **`acme`** (`$0.1320`, 40.8%), kế tiếp là `lawfirm` (`$0.1160`, 35.8%) và `startup_x` (`$0.0487`, 15.1%). Nhóm **`(untagged)`** chiếm `$0.0270` (8.3%), lớn hơn khoảng chênh giữa `acme` và `lawfirm` (`$0.0160`), nên nếu phần untagged thuộc về `lawfirm` thì kết luận có thể sai.
2. Gateway tự gắn `user_id`/`tenant` từ API key hoặc JWT, cảnh báo trước ở giai đoạn đầu (shadow/warn), sau đó chặn (HTTP 400) các request `prod` thiếu `feature` (trừ healthcheck có tag mặc định).
3. Nên bắt đầu bằng **showback** để làm sạch tagging và thống nhất cách tính trước khi thu tiền thật. Rủi ro là các team ít động lực tối ưu chi phí vì chưa bị trừ ngân sách trực tiếp.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, chọn ngưỡng **`0.6`** (`resolution 90.5%`, `$0.00199/resolved`), tiết kiệm **75.6%** so với gọi thẳng Sonnet (`$0.00819/resolved`).
2. Khi `human_cost_usd = 1.5`, ngưỡng tối ưu nhảy lên **`1.0`** (`$0.03454/resolved`, còn gọi thẳng Sonnet là `$0.03413/resolved`). Vì mỗi ticket thất bại tốn tới `$1.50` — đắt hơn rất nhiều so với tiền gọi Sonnet — nên phải ưu tiên resolution cao nhất thay vì tiết kiệm vài phần nghìn đô từ Haiku.
3. Ở ngưỡng **`1.0`**, cascade (`$0.00860`) đắt hơn gọi thẳng Sonnet (`$0.00819`), vì mọi ticket đều bị escalate và phải **trả cả hai lần call** (Haiku + Sonnet).
4. Trước khi đưa lên production cần kiểm thêm: độ hiệu chuẩn (calibration) của confidence trên dữ liệu thật, độ trễ p95/TTFT khi bị gọi 2 lần, và chạy shadow/canary để theo dõi drift.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn trên Sonnet 5.5 là **20.8%** với TTL 5m và **51.3%** với TTL 1h. Nên dùng TTL 1h khi traffic thưa (khoảng cách giữa các request từ 5–60 phút) khiến TTL 5m hay hết hạn và phải ghi lại liên tục, còn TTL 1h giữ được hit rate vượt 51.3%.
2. Prefix cache khớp từ đầu prompt. Đặt `order_id` lên đầu làm mỗi đơn hàng có prefix khác nhau ngay từ segment đầu (`2 hit / 8 miss` ở mẫu, ngoài thực tế gần 0%), nhưng vẫn bị tính phụ phí ghi cache (1.25× hoặc 2×).
3. Sau khi cache (hit 80%), tổng cost là `$0.01004/req`, trong đó **output** (`$0.00500`) chiếm **49.8% (~50%)**. Đòn bẩy tiếp theo là rút gọn output, routing/cascade sang model nhỏ hơn, hoặc dùng Batch API cho tác vụ không cần realtime.
4. *(Tuỳ chọn — chưa chạy)*

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng `0.85`, false-hit rate là **88%** (`7/8` hits là sai). Hậu quả là trả nhầm thông tin đơn hàng/tài khoản của khách khác, gây sai nghiệp vụ và rủi ro lộ dữ liệu cá nhân.
2. Tăng ngưỡng lên `0.95` làm `hits = 0`: chặn được false hit nhưng cũng loại bỏ toàn bộ paraphrase hợp lệ, khiến cache vô dụng.
3. Entity guard hiện tại chỉ bắt từ có chữ số nên sẽ bỏ sót: từ phủ định ("có" vs "không", "đã" vs "chưa"), tên sản phẩm/địa điểm, ngày tháng viết bằng chữ, và ngữ cảnh theo `user_id`/`tenant`.
4. Với embedding thật, câu paraphrase có điểm cao hơn nhưng các cặp near-miss cũng có điểm rất cao (thường > 0.92), nên bẫy near-miss vẫn nặng nếu không dùng guard hoặc tách key theo entity. *(Chưa đo bằng API key thật)*

## Bài 6 · Log sampling

1. Volume giảm từ **50,000 → 8,538** log (**5.9×**), giữ đủ **98/98** log `ERROR`; chi phí 1M log/ngày giảm từ `$2.10` xuống `$0.36`. Thấp hơn mức 10–100× trên slide vì tập giả lập có tới **11.3%** trace (`567/5,000`) bị giữ 100% do lỗi/chậm/đắt.
2. Dùng chung `bucket(trace_id)` để giữ hoặc bỏ **nguyên cả trace**. Nếu tung đồng xu riêng từng log thì một trace sẽ bị mất bước giữa chừng, không debug được.
3. Head sampling quyết định ngay lúc request mới vào nên chưa biết latency cuối cùng hay tổng cost; nó sẽ bỏ sót phần lớn trace chậm > 10s, trace cost > `$1` và trace lỗi ở các bước sau.
4. Có thể áp dụng sampling theo từng `feature`/`tenant` (đảm bảo tối thiểu một số trace mẫu mỗi giờ), cho phép bật debug flag có thời hạn theo `user_id` test, và giữ metrics 100% thay vì index toàn bộ log DEBUG.

## Bài 7 · Cut-validation gate

1. Rẻ nhất là **`100% Haiku 5.5`** (giảm **-94%** cost), nhưng bị FAIL vì `eval_below_min` (`0.818 < 0.900`) và `eval_regression` (giảm quá mức cho phép so với baseline `0.920`).
2. `cut_scale_to_zero` FAIL vì cold start làm `p95 latency = 9400 ms` và `p95 TTFT = 8900 ms` vượt SLO. Cách xử lý: khi instance đang cold start thì tạm fallback sang API hosted để đảm bảo TTFT, kết hợp pre-warm theo khung giờ cao điểm hoặc giữ tối thiểu 1 replica nhỏ.
3. `cut_prefix_order_id_first` làm cost **tăng +11%** nên gate phải FAIL (`no_savings`). Một thay đổi cắt cost nhưng không giảm được chi phí đơn vị thì không có ý nghĩa và chỉ tăng rủi ro vận hành.
4. Gắn script vào **CI/CD** (chạy bắt buộc khi sửa cấu hình router, prompt hoặc scaling) và trước bước deploy canary/prod. Chỉ cho phép override khi có phê duyệt của cả **Tech Lead/Service Owner** và **Product/FinOps Owner**, kèm lý do lưu audit log.
