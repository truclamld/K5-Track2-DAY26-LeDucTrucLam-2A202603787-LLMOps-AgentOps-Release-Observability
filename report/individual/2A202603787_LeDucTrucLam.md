# Báo cáo cá nhân · Day26 Release gate — LeDucTrucLam-2A202603787

Đổi tên file theo quy tắc `MSSV_HoTen.md`, ví dụ `20241234_NguyenVanAn.md`.

> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Lê Đức Trúc Lâm
- MSSV (trùng `student.yaml`): 2A202603787
- Email: 26ai.lamldt@vinuni.edu.vn
- Link repository: https://github.com/truclamld/K5-Track2-DAY26-LeDucTrucLam-2A202603787-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): ds-703a75aa2a
- Hệ điều hành / Python: macOS 27 Golden Gate, Python 3.13.2

## 2. CP1 — Trace agent ADK

### Trace Example 1 (span tool), Example 2 (tên/tag/metadata), Example 3 (span từng agent), Example 4 (score), mỗi trace ghi trace id + ảnh hoặc link:

```bash
Langfuse client is authenticated and ready!

=== Part 1: Google ADK + Langfuse ===

--- Example 1: Hello world agent with a tool call ---
Hello Langfuse 👋

How can I help you today?

--- Example 2: Named and filterable traces ---
Hello Langfuse 👋 How can I help you today?

--- Example 3: Multi-agent pipeline with Workflow ---
[researcher] * Langfuse is an open-source LLM engineering platform designed to help developers debug, analyze, and iterate on their generative AI applications.
* It provides comprehensive observability features, including prompt management, cost tracking, and detailed tracing of LLM inputs and outputs.
[writer] Langfuse is a friendly, open-source LLM engineering platform that helps you build better generative AI apps with comprehensive observability tools like detailed tracing, prompt management, and cost tracking.

--- Example 4: Score traces with user feedback ---
Hello Langfuse 👋 How can I help you today?
Scored trace_id: 366bb24c6c769cb04db7efbd1e7ceac8
```

**Example 1 — Agent gọi tool `say_hello`**  
Trace ID `df6c3e718266d83d7d45bbffe62ec8d1`

![Example 1 — Span say_hello trong cây trace](../../submission/evidence/cp1-trace-example1.png)

**Example 2 — Tên trace, tag và metadata**  
Trace ID `93d1d0d17fa2523defe23617099dcf8b`

![Example 2 — hello-agent-request với hai tag và metadata named-trace](../../submission/evidence/cp1-trace-named.png)

**Example 3 — Pipeline `researcher → writer`, tổng 224 token**  
Trace ID `db5d78141fc2ce29e263b6c959c929c1`

![Example 3 — Span riêng của researcher và writer](../../submission/evidence/cp1-trace-pipeline.png)

**Example 4 — Score `user-feedback = 1.00` trên `adk-request`**  
Trace ID `366bb24c6c769cb04db7efbd1e7ceac8`

![Example 4 — Score và comment The answer was helpful.](../../submission/evidence/cp1-trace-score.png)

### Vì sao Example 2 phải dùng `run_async()`:

propagate_attributes(...) đặt tên trace, tag và metadata trong context OpenTelemetry. Vòng async for chạy bên trong khối with, nên các span của agent được tạo khi context đó còn hiệu lực. Trace hello-agent-request của lần chạy cho thấy các thuộc tính này đã được ghi nhận (trace ID: `93d1d0d17fa2523defe23617099dcf8b`).

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:c21148b181b2c0b4`
- Trường nào nằm trong digest, trường nào không, vì sao: model, params, prompt, tools nằm trong digest vì chúng quyết định hành vi của bundle. name, description và commit_message là metadata mô tả nên bị bỏ qua.
- Metric baseline v1 (score và từng field, json_valid, tool_error, p95, cost): 20/20 ticket được chấm. Score 80%. category 90%, priority 80%, escalate 70%. JSON hợp lệ 100%, lỗi tool 0%, p95 1082,3 ms, chi phí mô phỏng 0,000064 USD/ticket.
- Field yếu nhất và 2 trace minh họa (trace id + ticket id + output sai ở đâu):

Theo kết quả, escalate là field yếu nhất, đúng 14/20 (70%). Dẫn chứng từ 2 ticket:

| Ticket | Trace ID                           | Đáp án → output  | Diễn giải                                                        | Ảnh bằng chứng                                               |
|--------|------------------------------------|------------------|------------------------------------------------------------------|--------------------------------------------------------------|
| `T008` | `6a814e0c60c32917334a9d1a29ff28a3` | `false` → `true` | Đơn giao nhầm địa chỉ, v1 chuyển cấp dư so với đáp án.           | [Ảnh Langfuse](../../submission/evidence/cp2-error-t008.png) |
| `T046` | `42ff26e7691ceb3f4096e2e686a01bff` | `true` → `false` | Đơn của khách doanh nghiệp VIP trễ 7 ngày, v1 bỏ sót chuyển cấp. | [Ảnh Langfuse](../../submission/evidence/cp2-error-t046.png) |

- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng:

Khi thử đổi temperature trong file `v1.yaml`, digest bị đổi thành sha256:cc80f6641b7812a8 khác với ban đầu. Công cụ eval phát hiện digest khác nhau nên thoát với exit code 1. Nhãn production có thể trỏ sang version mới, còn v1 vẫn định danh đúng cấu hình đã đăng ký.

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: lệnh, kết quả, lý do:

Lệnh:

```bash
baseline=submission/reports/eval-v1-c21148b1.json

python src/run.py eval --bundle release/bundles/v1.yaml --limit 10 \
  --out submission/reports/eval-v1-limit10.json
  
python src/run.py gate --baseline "$baseline" \
  --candidate submission/reports/eval-v1-limit10.json \
  | tee submission/evidence/cp3-gate-inconclusive.txt
```

Bundle v1-c21148b1 được chạy với --limit 10 và so với baseline CP2 gồm 20 ticket. Candidate được chấm 10/10 ticket, coverage 100%, nhưng policy gate-v1 yêu cầu tối thiểu 15 mẫu. Gate trả INCONCLUSIVE vì thiếu mẫu (yêu cầu tối thiểu 15 mẫu).

[Link tới inconclusive log](../../submission/evidence/cp3-gate-inconclusive.txt)

- Lần thử với bundle `scratch/`: lệnh, kết quả, check nào hỏng/đạt:

Lệnh:

```bash
baseline=submission/reports/eval-v1-c21148b1.json

python src/run.py eval --bundle scratch/v1-temp.yaml \
  --out submission/reports/eval-v1-temp.json

python src/run.py gate --baseline "$baseline" \
  --candidate submission/reports/eval-v1-temp.json \
  | tee submission/evidence/cp3-gate-scratch.txt
```

Temperature được tăng từ 0.2 lên 0.3 và chạy candidate `cand-cc80f664` trên cùng 20 ticket với baseline. Coverage đạt 100% và gate trả PASS. Cả năm check đều đạt: JSON hợp lệ 100% (mức tối thiểu 95%), lỗi tool 0% (tối đa 5%), score giảm 0 điểm phần trăm (tối đa 2), P95 latency bằng 1,00× baseline (tối đa 1,30×) và chi phí bằng 1,00× baseline (tối đa 2,00×). Score của cả hai bản đều là 80%. Trong mock LLM, mức phạt accuracy chỉ bắt đầu khi temperature vượt 0.3, nên thay đổi này cho cùng kết quả trên bộ ticket đã thử.

[Link tới scratch log](../../submission/evidence/cp3-gate-scratch.txt)

- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS:

INCONCLUSIVE (không thể kết luận) xảy ra khi gate không đủ bằng chứng để kết luận chất lượng của kết quả đầu ra, ví dụ như thiếu metric bắt buộc, thiếu mẫu hoặc judge_coverage dưới ngưỡng. Ở CP3, lần chạy với --limit 10 được chấm đủ 10/10 ticket, nhưng policy yêu cầu ít nhất 15 mẫu, nên gate trả INCONCLUSIVE.

FAIL (thất bại) xảy ra khi gate đã đủ bằng chứng theo yêu cầu, nhưng có 1 check trong `gate.py` đã bị vi phạm (như thiểu REQUIRE_METRIC, tỉ lệ JSON hợp lệ thấp hơn mức tối thiểu 95%,...) nên gate đánh giá kết quả bị hỏng, không dùng được. Ở CP5, cả v2 và hotfix đều có 20/20 ticket được chấm. Score giảm từ 85,0% xuống 71,67%, tương đương 13,33 điểm phần trăm, vượt giới hạn 2 điểm phần trăm của score_drop. Vì vậy, gate trả FAIL.

Cả 2 không được coi là PASS vì đây là các yêu cầu để candidate đi tiếp: cần đủ bằng chứng và cả năm check đều đạt. Gate chỉ trả PASS khi bằng chứng đã đủ và cả năm check đều đạt. Vì thế, cả INCONCLUSIVE và FAIL đều chặn phát hành tự động.

- Vì sao `score_drop` so với baseline:

Check này đo mức tụt so với bản đang chạy production. Baseline đạt 80% và policy cho phép giảm tối đa 2 điểm phần trăm, nên candidate cần đạt ít nhất 78% ở check này. Một ngưỡng tuyệt đối thấp hơn có thể cho qua một bản đã tụt chất lượng so với production. Lần thử thực tế cho 80% → 80%, tức score_drop = 0.

## 5. CP4 — Candidate và phát hành

- Bạn sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2:

Ở CP2, `escalate` là trường yếu nhất, đúng 14/20 ticket (70%). Trong v2, quy tắc chuyển cấp khi đơn VIP trễ nhiều ngày hoặc sự cố nghiêm trọng cần quản lý can thiệp được bổ sung vào prompt, kèm thêm hướng dẫn cụ thể về các trường trong ticket. Các ca thông thường trả `escalate` là `false`. Bundle vẫn dùng `logix-mini` với cùng tham số và schema `lookup_order`.

- Metric v1 → v2 (bảng):

| Metric             | v1           | v2           |
|--------------------|--------------|--------------|
| Score              | 80%          | 85%          |
| Category accuracy  | 90%          | 90%          |
| Priority accuracy  | 80%          | 80%          |
| Escalate accuracy  | 70% (14/20)  | 85% (17/20)  |
| P95 latency        | 1.082,3 ms   | 1.125,5 ms   |
| Chi phí mỗi ticket | 0,000064 USD | 0,000080 USD |

- Đánh đổi cost/latency so với giới hạn trong policy:

`escalate` tăng 15 điểm phần trăm và score chung tăng 5 điểm phần trăm. P95 tăng 43,2 ms (+4,0%), dưới mức tăng tối đa 30% của policy. Chi phí tăng 25%, dưới mức tăng tối đa 100%.

- Release `paused` (judge-timeout) và `promoted`: release id, đường dẫn evidence:

  - **`rel-3aad36c44e` — `INCONCLUSIVE` → `paused`.** Với `--judge-timeout 0.3`, judge chấm 16/20 ticket mỗi bên (80%), dưới ngưỡng 90%. Candidate được đăng ký là v2 và production vẫn trỏ tới v1. [Report gate](../../submission/reports/rel-3aad36c44e-gate.json)
  - **`rel-0ce7140411` — `PASS` → `promoted`.** Judge chấm đủ 20/20 ticket mỗi bên. Gate đạt và nhãn production chuyển từ v1 sang v2. [Report baseline](../../submission/reports/rel-0ce7140411-baseline.json) · [Report candidate](../../submission/reports/rel-0ce7140411-candidate.json) · [Report gate](../../submission/reports/rel-0ce7140411-gate.json)

[Audit log](../../release/audit_log.jsonl)

- Link PR có check `eval-gate` xanh: [PR trên GitHub](https://github.com/truclamld/K5-Track2-DAY26-LeDucTrucLam-2A202603787-LLMOps-AgentOps-Release-Observability/pull/1) · [Ảnh check `eval-gate` xanh](../../submission/evidence/cp4-pr-green.png)
- So sánh trace v1 và v2 trên cùng một ticket (trace id):

Đây là đơn của khách doanh nghiệp VIP bị trễ 7 ngày, cần chuyển cấp. Cả hai phiên bản đều trả `category=giao_tre` và `priority=P1`. v1 bỏ sót chuyển cấp (`false`), còn v2 trả đúng `true`.

| Phiên bản            | Trace ID                           | `escalate` | `field_accuracy` | Bằng chứng                                           |
|----------------------|------------------------------------|------------|-----------------:|------------------------------------------------------|
| v1 (`v1-c21148b1`)   | `74a6b98ca606fca27aa054b6b86a079b` | `false`    |             0,67 | [Ảnh v1](../../submission/evidence/cp4-trace-v1.png) |
| v2 (`cand-aaf09a31`) | `6a61649f78215bf2db71405f7781774d` | `true`     |             1,00 | [Ảnh v2](../../submission/evidence/cp4-trace-v2.png) |

## 6. CP5 — Báo cáo sự cố hotfix

**Timeline (GMT+7)**

- PR #2 đưa hotfix lên nhánh `cp5-hotfix`. Check `eval-gate / gate (pull_request)` thất bại trên commit `c968a26`. [PR #2 trên GitHub](https://github.com/truclamld/K5-Track2-DAY26-LeDucTrucLam-2A202603787-LLMOps-AgentOps-Release-Observability/pull/2)

![Ảnh check đỏ](../../submission/evidence/cp5-pr-red.png)

- **20:59:36 ngày 12/12/2026** — Release `rel-f0aa2f8704` so v3 với production v2 trên cùng 20 ticket (`ds-703a75aa2a`), judge chấm đủ 20/20 ở cả hai bản. Gate trả `FAIL`, audit ghi `blocked` và nhãn `production` vẫn trỏ v2. [Audit](../../release/audit_log.jsonl) · [Baseline](../../submission/reports/rel-f0aa2f8704-baseline.json) · [Candidate](../../submission/reports/rel-f0aa2f8704-candidate.json) · [Gate](../../submission/reports/rel-f0aa2f8704-gate.json)
- **21:25:17 ngày 12/12/2026** — Release `rel-c7f2b2559d` vẫn có kết quả gate `FAIL`. Override `emergency-promotion-v1` với ticket `INC-26` và lý do “Sales yêu cầu phát hành khẩn cấp” chuyển nhãn `production` sang v3. Audit ghi `override-promoted`. [Audit](../../release/audit_log.jsonl) · [Gate](../../submission/reports/rel-c7f2b2559d-gate.json)
- **21:25:29 ngày 12/12/2026** — Eval production `eval-main-f647fe3e` chạy v3 (`v3-f0ba3275`) trên cùng 20 ticket. Score 71,67% và `priority` đúng 11/20 (55%), xác nhận hồi quy sau override. [Report eval production](../../submission/reports/eval-v3-hotfix-f0ba3275.json)
- **21:46:13 ngày 12/12/2026** — Rollback `rel-bef940b1c8` theo ticket `INC-26` chuyển nhãn `production` từ v3 về v2. Audit ghi `rolled-back` và `status` xác nhận `production -> v2`. [Audit](../../release/audit_log.jsonl#L5)

**Nguyên nhân gốc và tác động**

Lệnh `diff` giữa v2 (`sha256:aaf09a313d83b2aa`) và v3 (`sha256:f0ba327535879923`) chỉ ra thay đổi duy nhất trong cấu hình được ghim là `params.temperature` từ `0.2` lên `1.0`. Mock LLM trừ điểm xác suất dự đoán đúng cả ba trường khi temperature vượt `0.3`. Trên bộ eval này, `priority` giảm mạnh nhất, từ 16/20 (80%) xuống 11/20 (55%). Hai ca hàng hỏng của khách VIP dưới đây bị hạ từ `P1` xuống `P2`, có thể khiến ticket được xử lý chậm hơn. [Logic mock LLM](../../src/lab/mock_llm.py#L74) · [Dữ liệu ticket](../../data/tickets.jsonl#L13)

| Ticket | Đáp án | v2 (`v2-aaf09a31`) | Hotfix (`cand-f0ba3275`) | Bằng chứng |
| --- | --- | --- | --- | --- |
| `T013` | `P1` | `P1` · `aa1c3fc34523922208e5d6f2965e9f5d` | `P2` · `4bf13a11477c51ae3dbc5094b3f8aee2` | [Ảnh v2](../../submission/evidence/cp5-trace-baseline-1.png) · [Ảnh hotfix](../../submission/evidence/cp5-trace-hotfix-1.png) |
| `T017` | `P1` | `P1` · `93be57d20d2066a6c119c18748d17502` | `P2` · `b831e12ccebcdd2f331e4230640a03a7` | [Ảnh v2](../../submission/evidence/cp5-trace-baseline-2.png) · [Ảnh hotfix](../../submission/evidence/cp5-trace-hotfix-2.png) |

Ảnh v2 lấy từ baseline của lần override `rel-c7f2b2559d`. Ảnh hotfix lấy từ lần gate chặn `rel-f0aa2f8704`. Hai lần đánh giá dùng cùng dataset `ds-703a75aa2a`. [Report v2](../../submission/reports/rel-c7f2b2559d-baseline.json) · [Report hotfix](../../submission/reports/rel-f0aa2f8704-candidate.json)

Score chung giảm từ 85,0% xuống 71,67%. `score_drop` là check duy nhất hỏng với mức giảm 13,33 điểm phần trăm, vượt giới hạn 2 điểm phần trăm. Tỉ lệ P95 latency và chi phí mỗi ticket đều là `1,00×` baseline. [Report gate](../../submission/reports/rel-f0aa2f8704-gate.json)

**Nếu policy chỉ có ngưỡng tuyệt đối**

Hotfix sẽ qua gate. JSON hợp lệ đạt 100% so với mức tối thiểu 95%, còn lỗi tool là 0% so với mức tối đa 5%. Hai check này kiểm tra định dạng và tình trạng gọi tool, nên một output JSON hợp lệ với `priority` sai vẫn đạt cả hai. [Policy](../../release/policy.yaml) · [Report gate](../../submission/reports/rel-f0aa2f8704-gate.json)

**Kiểm soát override**

Chỉ người được phân quyền mới thực hiện override sau khi người phụ trách sự cố xem kết quả gate và phê duyệt. Ticket cần ghi lý do, version và digest, rủi ro đã chấp nhận, người theo dõi sau phát hành và điều kiện kích hoạt rollback. Giữ kết quả gate và hành động override trong audit để đối chiếu sau sự cố.

**Rollback về v2**

```bash
/usr/bin/time -p .venv/bin/python src/run.py rollback \
  --to-version 2 \
  --reason "Khôi phục v2 sau khi xác nhận hồi quy priority" \
  --ticket INC-26
```

Lệnh mất **0,93 giây** từ lúc khởi chạy đến khi kết thúc, đo bằng dòng `real 0.93` của `/usr/bin/time -p`. Audit lưu mốc thời gian và kết quả rollback. Số đo thời lượng lấy từ terminal.

Rollback dùng v2 đã đăng ký trong registry, cùng lý do và ticket `INC-26`. CLI chuyển nhãn `production` về bundle v2 và ghi audit. Thao tác này nhanh vì dùng lại bundle sẵn có và bỏ qua các bước chạy eval, build và triển khai lại code. [Mã nguồn rollback](../../src/lab/release.py#L154)

- **Phòng ngừa.** Giữ check `score_drop` và đề xuất thêm check hồi quy riêng cho `priority`, đặc biệt với các ca có đáp án `P1`. Mỗi thay đổi tham số sinh như `temperature` cần có kết quả eval trên nhóm ca này trước khi được duyệt.

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ: Không làm
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất: Không làm

## 8. Khó khăn và cách xử lý

- Lỗi đã gặp (log đã che key), nguyên nhân, cách xử lý:

Khi lấy ảnh đối chiếu cho T013 và T017, ban đầu mình mở trace từ lần eval production sau override. Hai trace này thuộc v3 và trả priority: P2. Mình đối chiếu trace_id với report JSON, tìm lại hai trace có version v2-aaf09a31 trong baseline của release rel-c7f2b2559d, rồi chụp lại. Hai ảnh v2 đều cho thấy priority: P1 và field_accuracy: 1.00.

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus):
  - C1 (10/10): Có đủ bốn ảnh trace ADK và giải thích run_async().
  - C2 (15/15): Có digest, baseline v1 và hai trace minh họa lỗi escalate.
  - C3 (25/25): Có log INCONCLUSIVE và PASS, giải thích sự khác nhau giữa thiếu bằng chứng và vi phạm ngưỡng, kèm số liệu từ CP3 và CP5.
  - C4 (20/20): v2 nâng accuracy của escalate từ 70% lên 85%, có PR xanh và audit paused → promoted.
  - C5 (20/20): Có PR đỏ, hai cặp trace đối chiếu, audit đủ ba hành động và rollback về v2 trong 0,93 giây.
  - C6 (7/10): Bài báo cáo đã đầy đủ, nhưng có thể mắc lỗi trình bày và văn phong.
- Điều bạn học được nhiều nhất: Mình học được vì sao cần so candidate với bản đang chạy production trên cùng một bộ ticket. Ở CP5, hotfix vẫn đạt 100% JSON hợp lệ và 0% lỗi tool, nhưng score giảm 13,33 điểm phần trăm. Gate phát hiện mức tụt qua score_drop, còn trace T013 và T017 cho mình thấy lỗi cụ thể là hạ nhầm priority từ P1 xuống P2.

## 10. Tài liệu tham khảo

- Tài liệu đã dùng: Không dùng tài liệu ngoài, chỉ dùng tài liệu trong repo.
- Công cụ AI đã dùng: Codex hỗ trợ đọc mã nguồn, đối chiếu audit với report và trace, rồi hỗ trợ sửa những phần report còn thiếu sót.
