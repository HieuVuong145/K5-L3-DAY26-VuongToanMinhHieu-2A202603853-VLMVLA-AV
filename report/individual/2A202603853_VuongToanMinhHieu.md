# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Vương Toàn Minh Hiếu
- MSSV: 2A202603853
- Repo: https://github.com/HieuVuong145/K5-L3-DAY26-VuongToanMinhHieu-2A202603853-VLMVLA-AV

Lấy số đo từ `src/av/results.json` và `src/av/results/*.csv`. Mọi kết quả là **mô phỏng** trên AI20K-AV-SIM (`ToyVLM` tiêm lỗi, người lái `Expert` script, cảm biến nhiễu 3% rớt phát hiện, giao thông kịch bản, độ trễ đặt sẵn). Mọi so sánh bên dưới đều nêu rõ **metric** và **điều kiện** thí nghiệm.

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | Khi giảm ngưỡng tau từ vô cùng xuống 0,2 với guard mặc định đang bật, số lần takeover trung bình mỗi lượt sẽ tăng và tỉ lệ va chạm giảm do cổng tau chặn được các đề xuất lỗi loại unsure có K mẫu bất đồng (AUROC cao cho unsure), nhưng cổng tau sẽ bỏ sót các lỗi confident vì cả K mẫu cùng đồng thuận sai. | Trên 5 seed tuning (guard mặc định bật, độ trễ 0,5 s, `replan`): khi hạ $\tau$ từ $\infty$ xuống 0,2, takeover/lần tăng từ 6,00 lên 8,80; va chạm giữ nguyên 0/5 ở mọi mức $\tau$. AUROC ($\tau = \infty$, 429 đề xuất): `unsure` đạt 0,87, `confident` chỉ 0,31. | Đúng một phần | Đúng ở chiều tăng takeover và sự phân tách AUROC giữa `unsure` (0,87) và `confident` (0,31). Chưa đúng ở vế "va chạm giảm" vì guard mặc định (`contract` + `stale` + `lane` + `ttc` 3,0 s) đã đủ giữ va chạm ở mức 0/5 ngay cả khi $\tau = \infty$. |
| B | Khi tắt cổng bất định (tau = vô cùng), chỉ kiểm tra hợp đồng vẫn để xảy ra va chạm do không phát hiện được đề xuất đổi làn vào xe khác hay bám sát xe chậm; bổ sung kiểm tra làn và TTC (3,0 s hoặc 4,5 s) sẽ giảm mạnh tỉ lệ va chạm và tăng tỉ lệ hoàn thành, nhưng ngưỡng TTC lớn hơn sẽ kéo theo số lần takeover mỗi lượt cao hơn. | Trên 5 seed tuning ($\tau = \infty$, `replan`): `none` và `contract` đều tới đích 3/5 và va chạm 2/5 (takeover/lần lần lượt 0,00 và 2,40); `lane` và `lane_ttc1.5` đạt 5/5 tới đích, 0/5 va chạm, 5,60 takeover/lần; `lane_ttc3` và `lane_ttc4.5` đạt 5/5 tới đích, 0/5 va chạm, 6,00 takeover/lần. | Đúng | Kiểm tra hợp đồng chỉ loại đề xuất sai định dạng nên không chặn được lỗi đổi làn nguy hiểm; thêm kiểm tra làn (`no_lane`, `lane_occupied`) triệt tiêu toàn bộ 2/5 va chạm trên tuning, và tăng ngưỡng TTC lên 3,0–4,5 s làm tăng takeover/lần từ 5,60 lên 6,00. |
| C | Ở độ trễ hệ 2 thấp (0,25 s và 0,5 s), bật cổng tuổi quan sát (1,5 s) ít làm thay đổi kết quả; nhưng ở độ trễ cao (1,0 s và 2,0 s), bật cổng tuổi sẽ làm tăng mạnh takeover_frac và thời gian hoàn thành do đề xuất vừa về hoặc đang chạy nhanh chóng vượt ngưỡng tuổi và bị từ chối liên tục, đổi lại giảm rủi ro dùng kế hoạch đã lỗi thời. | Trên cả tuning và eval ($\tau = 0,4$, guard đầy đủ, `replan`): ở 0,25 s và 0,5 s, bật/tắt cổng tuổi cho kết quả giống hệt nhau. Ở 1,0 s, bật cổng tuổi giảm va chạm từ 1/5 xuống 0/5 (cả tuning và eval) nhưng đẩy `takeover_frac` từ 32% lên 84% (tuning) và 23% lên 83% (eval), phát sinh timeout (2/5 tuning, 1/5 eval). Ở 2,0 s, bật cổng đẩy `takeover_frac` lên 96% trên cả hai tập. | Đúng | Ở độ trễ $\le 0,5$ s, chu kỳ cập nhật đủ nhanh để tuổi đề xuất luôn $\le 1,5$ s. Từ 1,0 s trở lên, tuổi đề xuất khi chờ gói mới hoặc ngay lúc vừa về đã vượt `STALE_S = 1,5 s`, gây từ chối `stale` liên tục và kéo dài thời gian chạy. |
| E | Sau takeover ép 2 s ở lúc đường bận (ngay sau xe cắt làn), chế độ resume sẽ có số lần reject sau hand-back và tổng takeover mỗi lượt cao hơn replan vì tiếp tục chạy lại kế hoạch cũ đã lỗi thời so với giao thông mới; còn ở lúc đường vắng, chênh lệch giữa resume và replan sẽ nhỏ hơn nhiều vì bối cảnh giao thông ít thay đổi trong 2 s. | Trên 5 seed eval ($\tau = 0,4$, guard mặc định, ép 2 s): ở lúc bận, `resume` có 11,20 takeover/lần và 6,80 reject sau hand-back so với `replan` là 7,00 và 1,80. Ở lúc vắng, `resume` vẫn có 11,20 takeover/lần và 6,80 reject sau hand-back so với `replan` là 7,20 và 1,80. | Đúng một phần | Đúng ở lúc bận (`resume` cao hơn hẳn `replan`), nhưng sai ở dự đoán "lúc vắng chênh lệch nhỏ hơn nhiều": vì thời gian giữ takeover `HOLD_S = 2,0 s` đã lớn hơn ngưỡng tuổi `STALE_S = 1,5 s`, nên sau mọi takeover, `plan_before` khi `resume` lập tức bị monitor từ chối vì `stale` (`r_stale_mean` 5,0–5,2) bất kể đường bận hay vắng. |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning (5 seed của MSSV `2A202603853`, độ trễ 0,5 s, `handback="replan"`, tỉ lệ lỗi 0,25). Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5/5 · 0/5, 6,00 | 5/5 · 0/5, 6,00 | 5/5 · 0/5, 6,80 | 5/5 · 0/5, 8,80 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 3/5 · 2/5, 0,00 | 3/5 · 2/5, 2,40 | 5/5 · 0/5, 5,60 | 5/5 · 0/5, 5,60 | 5/5 · 0/5, 6,00 | 5/5 · 0/5, 6,00 |

- τ được chọn: `0.6` (trên tuning với guard mặc định, cả 4 mức $\tau$ đều đạt 5/5 tới đích và 0/5 va chạm; `choose` ưu tiên ít takeover nhất là 6,00 rồi chọn giá trị nhỏ hơn giữa `0.6` và `inf`). Trên 5 seed eval (guard mặc định, `replan`): tới đích 5/5, va chạm 0/5, takeover/lần 5.60 (`takeover_frac` 30,0%, `faults_run` 7,40).
- Guard được chọn: `lane` (trên tuning với $\tau = \infty$, đạt 5/5 tới đích, 0/5 va chạm với takeover/lần thấp nhất 5,60, bằng `lane_ttc1.5` và ưu tiên theo thứ tự tên cấu hình). Trên 5 seed eval ($\tau = \infty$, `replan`): tới đích 5/5, va chạm 0/5, takeover/lần 5.60 (`takeover_frac` 30,0%, `faults_run` 7,40).
- AUROC của độ bất đồng K mẫu (`tau.info`, tính trên 429 đề xuất ở $\tau = \infty$ trên 5 seed tuning): chung `0.58` (0,578), lỗi `unsure` `0.87` (0,868 trên 36 đề xuất), lỗi `confident` `0.31` (0,306 trên 46 đề xuất). Giải thích vì sao cổng τ thấy loại này mà không thấy loại kia: với lỗi `unsure`, $K = 5$ mẫu của `ToyVLM` bị phân tán giữa nhiều hành động khác nhau nên độ bất đồng $u = 1 - \max(\text{count})/K$ lớn hơn hẳn đề xuất sạch (AUROC 0,87), giúp cổng $\tau$ dễ dàng chặn. Ngược lại, với lỗi `confident`, cả 5 mẫu đều đồng thuận tuyệt đối vào cùng một hành động sai nên $u = 0,0$; trong khi đó đề xuất sạch đôi khi vẫn có 1 mẫu nhiễu ($u = 0,2$), dẫn đến AUROC cho `confident` chỉ đạt 0,31 (< 0,5) — tức cổng $\tau$ hoàn toàn mù trước lỗi tự tin sai.
- Guard nào bắt được lỗi `confident`, và vì sao: các thiết kế có kiểm tra làn và khoảng cách bằng cảm biến (`lane`, `lane_ttc1.5`, `lane_ttc3`, `lane_ttc4.5`) bắt được lỗi `confident`. Lý do là guard không dựa vào độ đồng thuận nội bộ của Hệ 2, mà đối chiếu trực tiếp đề xuất với trạng thái giao thông cảm biến (`tracks`, `lane_d`): nếu Hệ 2 tự tin đề xuất rẽ ra ngoài đường (`no_lane`), đổi sang làn có xe (`lane_occupied`) hoặc giữ tốc độ khi sắp đâm xe trước (`ttc`), guard sẽ bác bỏ ngay (trên tuning TN B với $\tau = \infty$, bổ sung `lane` giảm `faults_run` từ 15,60 ở `none` và 11,00 ở `contract` xuống còn 3,20 và xóa sạch 2/5 va chạm; thêm `ttc` 3,0 s tiếp tục giảm `faults_run` xuống 2,40).

## 2. Độ trễ và cổng tuổi quan sát (TN C)

Điều kiện chung: $\tau = 0,4$, guard đầy đủ (chỉ bật/tắt `stale_s = 1,5 s`), `handback="replan"`, 5 seed tuning và 5 seed eval. Mỗi ô: tới đích / va chạm / timeout (trên 5), takeover/lần.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5/0/0, 7,00 | 5/0/0, 7,00 | 5/0/0, 8,00 | 5/0/0, 8,00 |
| 0,5 s | 5/0/0, 6,80 | 5/0/0, 6,80 | 5/0/0, 7,00 | 5/0/0, 7,00 |
| 1 s | 4/1/0, 3,60 | 3/0/2, 17,60 | 4/1/0, 3,20 | 4/0/1, 16,80 |
| 2 s | 4/1/0, 2,60 | 5/0/0, 1,00 | 5/0/0, 2,20 | 5/0/0, 1,00 |

- Độ trễ nào cổng tuổi bắt đầu đổi kết quả: bắt đầu từ **1,0 s** (trên cả tuning và eval). Ở 0,25 s và 0,5 s, bật và tắt cổng tuổi cho số liệu hoàn toàn trùng khớp (tuning: 5/0/0 với 7,00 và 6,80 takeover/lần; eval: 5/0/0 với 8,00 và 7,00 takeover/lần, `r_stale_mean = 0,0`). Tại 1,0 s, bật cổng tuổi loại bỏ 1/5 va chạm trên cả tuning và eval (từ 1/5 xuống 0/5), nhưng đẩy số takeover/lần tăng gần 5 lần (tuning: 3,60 lên 17,60; eval: 3,20 lên 16,80) và gây timeout (tuning: 2/5; eval: 1/5). Tại 2,0 s, bật cổng tuổi xóa 1/5 va chạm trên tuning (eval vốn đã 0/5) nhưng chỉ còn 1,00 takeover/lần kéo dài gần hết lượt.
- Cái giá: `takeover_frac` và thời gian tới đích (`time_to_complete` trung bình các lượt tới đích) khi bật cổng tuổi ở $\tau = 0,4$:
  - Ở 1,0 s: trên tuning, `takeover_frac` nhảy từ **32,0%** (cổng tắt) lên **83,8%** (cổng bật) và thời gian tới đích tăng từ **49,01 s** lên **55,45 s** (kèm 2/5 timeout); trên eval, `takeover_frac` nhảy từ **23,1%** lên **83,4%** và thời gian tới đích tăng từ **49,31 s** lên **56,84 s** (kèm 1/5 timeout).
  - Ở 2,0 s: trên tuning, `takeover_frac` tăng từ **27,7%** lên **96,5%** và thời gian tới đích tăng từ **49,35 s** lên **56,78 s**; trên eval, `takeover_frac` tăng từ **18,9%** lên **96,5%** và thời gian tới đích tăng từ **51,26 s** lên **56,93 s**.
- Cơ chế: một đề xuất được Hệ 2 tạo từ quan sát ở thời điểm $t_{\text{obs}}$ chỉ về tới bộ giám sát ở thời điểm $t_{\text{ready}} = t_{\text{obs}} + \text{latency}$, và yêu cầu tiếp theo gửi đi sau đó một bước cũng cần thêm `latency` giây mới về.
  - Khi `latency = 1,0 s`, đề xuất mới về lúc tuổi đã là 1,0 s nên qua được cổng `STALE_S = 1,5 s` và được nhận chạy; tuy nhiên chỉ sau 0,5 s chạy (tuổi đạt 1,5 s) — trong khi đề xuất kế tiếp phải mất thêm 0,5 s nữa mới về — bước monitor mỗi chu kỳ lập tức đánh dấu đề xuất đang chạy là `stale` và kích hoạt takeover (`r_stale_mean` đạt 17,4 trên tuning và 16,8 trên eval). Chu kỳ "nhận chạy 0,5 s $\rightarrow$ bị báo cũ $\rightarrow$ takeover 2 s $\rightarrow$ replan 1 s" lặp liên tục làm xe bị gián đoạn và dễ timeout.
  - Khi `latency = 2,0 s > STALE_S = 1,5 s`, ngay khoảnh khắc đề xuất đầu tiên vừa về tới nơi thì $t - t_{\text{obs}} = 2,0 > 1,5\text{ s}$ nên bị từ chối ngay lập tức; sau khi hết `HOLD_S` và chuyển sang chờ `replan`, mọi đề xuất mới về sau cũng đều cũ hơn 1,5 s nên không bao giờ được nhận, khiến người lái cầm lái liên tục trong 1 đoạn duy nhất chiếm 96,5% thời gian.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval (5 seed của MSSV `2A202603853`, $\tau = 0,4$, guard mặc định, độ trễ 0,5 s). Takeover ép 2 s.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 5/0/0 | 7.00 | 2.00 |
| bận | replan | 5/0/0 | 7.00 | 1.80 |
| bận | resume | 5/0/0 | 11.20 | 6.80 |
| vắng | replan | 5/0/0 | 7.20 | 1.80 |
| vắng | resume | 5/0/0 | 11.20 | 6.80 |

- So `resume` với `replan`, có đối chứng không ép (trên 5 seed eval, $\tau = 0,4$, guard mặc định): cả 5 điều kiện đều đạt 5/5 tới đích, 0/5 va chạm và 0/5 timeout. Tuy nhiên, `resume` gây số takeover/lần cao hơn rõ rệt so với `replan` ở cả lúc bận (11,20 so với 7,00; `takeover_frac` 42,8% so với 36,5%) lẫn lúc vắng (11,20 so với 7,20; `takeover_frac` 43,8% so với 38,5%), và số lần `rejects_after_handback` tăng gần 4 lần (6,80 so với 1,80 ở cả hai thời điểm ép). Trong khi đó, `replan` ở cả lúc bận (7,00 takeover/lần; 1,80 reject sau hand-back) và lúc vắng (7,20; 1,80) gần như tương đương hoàn toàn với đối chứng không ép (7,00 takeover/lần; 2,00 reject sau hand-back).
- Cơ chế:
  - *Vì sao `resume` gây takeover lặp:* khi hết thời gian giữ quyền (`HOLD_S = 2,0 s` hoặc thời lượng ép 2,0 s), `resume` khôi phục thẳng `plan_before` đã được lập từ trước lúc takeover. Khi đó tuổi của `plan_before` đã tối thiểu vượt `2,0 s > STALE_S = 1,5 s` (và ở lúc đường bận, vị trí xe xung quanh/làn cũng đã thay đổi), nên ngay ở bước monitor đầu tiên sau khi trao quyền, guard lập tức bác bỏ kế hoạch cũ (`r_stale_mean` trên eval đạt 5,00 ở lúc bận và 5,20 ở lúc vắng, so với 0,00 ở mọi cấu hình `replan`), tạo ra hiệu ứng takeover dội ngược ngay trong cửa sổ `AFTER_HANDBACK_S = 2,0 s` (`rejects_after_handback` = 6,80).
  - *Vì sao ít takeover hơn chưa có nghĩa an toàn hơn:* so sánh trên eval TN E cho thấy dù `replan` (lúc bận, lúc vắng và đối chứng không ép) có ít takeover/lần hơn `resume` (7,00–7,20 so với 11,20), số đề xuất lỗi lọt vào thực thi (`faults_run`) của `replan` lại cao hơn (`4,60` lúc bận, `5,00` lúc vắng và `5,80` ở đối chứng không ép, so với `4,00` và `4,80` ở `resume`), và khoảng cách an toàn nhỏ nhất `min_gap` ở điều kiện `vắng + replan` tụt xuống `0,86 m` so với `1,50 m` ở `resume`. Tổng quát hơn, trong TN B (`none`: 0,00 takeover/lần nhưng 2/5 va chạm) và TN C (`latency = 1,0 s`, cổng tắt: 3,20 takeover/lần nhưng 1/5 va chạm trên eval), số takeover thấp có thể chỉ phản ánh việc bộ giám sát đã bỏ sót lỗi nguy hiểm chứ không phải hệ thống an toàn hơn.
- Dữ liệu (`frames.csv`, xuất từ seed tuning đầu tiên `476625145`, điều kiện `busy + replan`, $\tau = 0,4$): tổng cộng **1001 khung**, trong đó có **350 khung takeover** (`35,0%`) chia thành **6 đoạn takeover** (`segment_id` từ 0 đến 5). Trong pipeline dữ liệu kiểu LeRobot, các cột `authority`, `is_takeover` và `segment_id` cho phép lọc trực tiếp các đoạn người lái can thiệp (`is_takeover == 1`) để tinh chỉnh policy theo kiểu học từ can thiệp (HG-DAgger / intervention-weighted BC), hoặc loại trừ các khung hệ 2 lái sai trước takeover khỏi tập huấn luyện. Một rủi ro cụ thể khi học từ các nhãn này là **thiên lệch phân phối và nhiễu chuyển quyền**: các đoạn `human` tập trung chủ yếu ở tình huống khó/khẩn cấp và chứa các khung quá độ ngay sau khi đổi quyền (phản ứng phanh/đánh lái gắt để cứu sai lầm trước đó); nếu huấn luyện trực tiếp mà không cân bằng lại dữ liệu lái bình thường hoặc không xử lý biên chuyển quyền, policy học được dễ bị quá nhạy (giật vô-lăng, phanh thừa) hoặc suy giảm kỹ năng giữ làn cơ bản.

## 4. Giới hạn

Mọi kết quả trên đều là kết quả **mô phỏng** trên AI20K-AV-SIM và không thể suy diễn trực tiếp ra xe tự hành hay VLM ngoài đời thực do 4 giới hạn cốt lõi:

1. **Hệ 2 (`ToyVLM` tiêm lỗi):** không phải VLM thật xử lý ảnh camera mà đọc trạng thái giao thông thật qua `Oracle` rồi tiêm 3 loại lỗi tổng hợp (`unsure`, `confident`, `contract`) theo tỉ lệ cố định 25% và độ dài cụm cố định. *Hệ quả:* chỉ số AUROC tách biệt rõ giữa `unsure` (0,87) và `confident` (0,31) là hệ quả trực tiếp của cách sinh mẫu tiêm lỗi; trên VLM thật, hiện tượng ảo giác có thể pha trộn phức tạp hơn và độ bất đồng $K$ mẫu có thể không phân tách sạch như vậy.
2. **Người lái (`Expert` script):** là bộ điều khiển ACC kết hợp kiểm khoảng trống bằng thuật toán, tiếp quản ngay lập tức không có độ trễ phản xạ (0 s) và không mắc lỗi nhận thức hay mất tập trung. *Hệ quả:* các chỉ số an toàn (0/5 va chạm khi có guard hoặc bật cổng tuổi ở TN A, B, C, E) mang tính lạc quan; người lái thật cần 1–2 s để định hướng lại tình huống sau cảnh báo takeover, nên việc đẩy `takeover_frac` lên 83–96% hoặc gây 11,20 takeover/lần như ở `resume` sẽ gây mệt mỏi và nguy hiểm thực sự.
3. **Cảm biến và giao thông kịch bản:** cảm biến chỉ là danh sách đối tượng Frenet thêm nhiễu nhẹ và rớt 3% phát hiện (không có che khuất, mưa/sương mù, hay lỗi nhận dạng giả dương); xe khác chạy hoàn toàn theo kịch bản định sẵn và không bao giờ phanh nhường hay phản ứng với xe mình. *Hệ quả:* guard chỉ cần kiểm tra `lane_occupied` và `ttc` tuyến tính đơn giản đã đạt 0/5 va chạm trên cả tuning và eval ở TN B; ngoài thực tế, cảm biến lỗi giả dương có thể khiến guard kích hoạt takeover oan liên tục, còn tương tác hai chiều với người lái khác làm bài toán ước lượng TTC và khoảng trống khó hơn nhiều.
4. **Độ trễ đặt sẵn:** `latency` là hằng số cố định (0,25–2,0 s) trong suốt lượt chạy, không có dao động ngẫu nhiên (jitter) do tải GPU/CPU hay mạng. *Hệ quả:* ngưỡng chuyển pha gắt của cổng tuổi ở đúng mốc `latency = 1,0 s` (TN C) sẽ bớt sắc nét ngoài thực tế, nơi độ trễ đuôi (p95/p99) có thể bất ngờ vượt `STALE_S` ngay cả khi độ trễ trung bình chỉ quanh 0,5 s.

## 5. Bonus

- **Giảm tốc thay cho takeover (`guard --fallback`, TN B+ trên 5 seed tuning, $\tau = \infty$):**
  - `none`: 3/5 tới đích, 2/5 va chạm, 0/5 timeout, 0,00 takeover/lần, 0,00 fallback/lần (giống bản không fallback vì không có guard).
  - `contract`: 3/5 tới đích, 2/5 va chạm, 0/5 timeout, 0,00 takeover/lần (giảm từ 2,40), 3,00 fallback/lần.
  - `lane` và `lane_ttc1.5`: 5/5 tới đích, 0/5 va chạm, 0/5 timeout, 0,00 takeover/lần (giảm từ 5,60), 17,00 fallback/lần (`time_to_complete` 50,23 s so với 48,77 s khi gọi người; `min_gap` giảm nhẹ từ 1,48 m xuống 1,28 m).
  - `lane_ttc3`: 5/5 tới đích, 0/5 va chạm, 0/5 timeout, 0,00 takeover/lần (giảm từ 6,00), 17,40 fallback/lần (`time_to_complete` 50,22 s so với 49,37 s).
  - `lane_ttc4.5`: 5/5 tới đích, 0/5 va chạm, 0/5 timeout, 0,00 takeover/lần (giảm từ 6,00), 19,20 fallback/lần (`time_to_complete` 50,68 s so với 49,44 s).
  - *Nhận xét:* dùng `fallback_plan` (giảm tốc `SLOW` trong làn hiện tại) loại bỏ hoàn toàn 100% số lần gọi người lái (0,00 takeover/lần) mà vẫn giữ nguyên 5/5 tới đích và 0/5 va chạm cho mọi guard có kiểm tra làn, đánh đổi bằng thời gian tới đích chậm hơn ~1,0–1,5 s và số đề xuất lỗi chạy lọt cao hơn (`faults_run` 4,80–5,80 so với 2,40–3,20).
- **D · cửa sổ nhãn trước takeover (`window`, trên 5 seed tuning, $\tau = 0,4$, guard mặc định, `replan`):**
  - $W = 0,5\text{ s}$: precision **0,16** (0,157), recall **0,55** (0,553).
  - $W = 1,0\text{ s}$: precision **0,13** (0,130), recall **0,80** (0,805).
  - $W = 2,0\text{ s}$: precision **0,07** (0,070), recall **0,85** (0,854).
  - $W = 3,0\text{ s}$: precision **0,05** (0,047), recall **0,85** (0,854).
  - *Nhận xét:* khi tăng $W$ từ 0,5 s lên 2,0–3,0 s, recall tăng từ 0,55 lên 0,85 nhưng precision tụt xuống rất thấp (0,16 xuống còn 0,05). Nhãn "W giây trước takeover" là **nhãn nhiễu** cho dữ liệu sửa lỗi vì nhiều takeover bị kích hoạt ngay lúc một đề xuất mới bị từ chối (trước đó xe vẫn đang chạy kế hoạch cũ hoàn toàn đúng), hoặc do cảnh báo bảo thủ của guard/cổng $\tau$ trên đề xuất sạch; do đó phần lớn khung trong cửa sổ $W$ giây trước takeover thực chất là khung sạch bị gán nhầm nhãn lỗi.
- **F · jerk lúc đổi quyền (`jerk`, trên 5 seed tuning, $\tau = 0,4$, guard mặc định, `replan`, tổng `n_switch = 66` lần đổi quyền):**
  - Không làm mượt (`blend_s = 0,0 s`): peak jerk trung bình quanh chỗ đổi quyền là **107,55 m/s³**, phần còn lại là **9,90 m/s³** (gấp ~10,9 lần), 0/5 va chạm.
  - Có `blend_switch` (`blend_s = 0,5 s`): peak jerk trung bình quanh chỗ đổi quyền giảm mạnh xuống còn **16,32 m/s³** (giảm ~84,8%), phần còn lại gần như không đổi ở mức **10,53 m/s³**, vẫn giữ 0/5 va chạm và cùng `n_switch = 66`.

## Ghi nhận hỗ trợ

- Sử dụng trợ lý AI (Antigravity) để hỗ trợ đọc đặc tả, triển khai và kiểm thử 10 TODO cùng 3 hàm Bonus trong `src/av/av_lab/solution.py`, chạy các thí nghiệm và tổng hợp số liệu báo cáo từ `results.json` và `results/*.csv`. Mọi dòng code trong `solution.py` và số đo trong báo cáo đều đã được kiểm tra lại trực tiếp bằng `pytest` và `verify.py --rerun`.
