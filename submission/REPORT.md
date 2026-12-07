# LAB 21 · LoRA SFT trên LogiX

DoTrieuDucPhuong · 2A202603843 · L3B · Colab Tesla T4

Model `Qwen/Qwen3-0.6B` · Adapter `n21-lora` tự train · Các lượt đánh giá mang nhãn `live`.

Repo `K5-L3B-Track3-Day21-DoTrieuDucPhuong-2A202603843-LoRASFT` · [Thành viên và đóng góp](../TEAM.md)

[Link adapter và các file GGUF trên Google Drive](https://drive.google.com/drive/folders/1742kgkhJL6qOCOn5kfDBPCT2k6tWhCSb?usp=sharing).

## 1 · Mask audit

Ở quyết định thứ ba của task `A-0002`, 37/1.194 token nhận loss, gồm lời gọi `assign_vehicle` và dấu kết thúc lượt. Danh sách xe do công cụ trả về là dữ kiện để chọn xe nên chỉ xuất hiện trong ngữ cảnh. Prompt inference của quyết định này khớp phần đầu của mẫu train. [Mask audit](mask_audit.md)

## 2 · Dữ liệu và huấn luyện

Dữ liệu LogiX được tách theo `task_id` để các quyết định của cùng một task luôn thuộc cùng tập. Trong 1.058 trajectory đã đọc, còn 782 sau lọc verdict và 727 sau khử trùng. Huấn luyện trên contract tool dùng 1.040 dòng quyết định, với 3,08% token nhận loss. LoRA dùng rank 16, α = 32, dropout 0,05, target `all-linear`, learning rate 2 × 10⁻⁴ và batch hiệu dụng 8. Một epoch mất 11,5 phút. Loss ghi nhận giảm từ 0,6457 ở bước 5 xuống 0,0047 ở bước 130. Mức giảm phản ánh việc học token mục tiêu trên tập train. Thành công của toàn bộ task được đo riêng trên dev.

## 3 · Base và adapter trên dev

Mỗi contract có 60 task, mỗi task chạy 3 lượt. Một task đạt pass^3 khi cả ba lượt đều thành công. Cột token/lượt PASS tính cả token đã chi cho các lượt thất bại. [Tổng hợp từng run](../results/summary.md) · [Số liệu so sánh](../results/compare.json)

| Contract | Model | Prompt | pass^3 | Token/lượt PASS |
|---|---|---|---:|---:|
| Tool | Base | zero-shot | 0.07 | 17.228 |
| Tool | Base | few-shot | 0.27 | 13.769 |
| Tool | LoRA | zero-shot | 1.00 | 3.396 |
| SQL | Base | few-shot | 0.15 | 1.650 |
| SQL | LoRA | few-shot | 0.43 | 1.152 |

Trên tool, few-shot là baseline mạnh nhất. Adapter giải đủ ba lượt ở 60/60 task, so với 16/60 của baseline, và tiêu tốn ít hơn khoảng 75% token cho mỗi lượt PASS. Trên SQL, contract nằm ngoài tập huấn luyện LoRA, số task đạt cả ba lượt tăng từ 9 lên 26 khi giữ nguyên prompt few-shot. Phép đo này chưa cho thấy suy giảm trên SQL.

## 4 · Chạy lại sau export

| Định dạng | Dung lượng (MB) | Task đạt cả 3 lượt trên cùng 30 task tool | pass^3 |
|---|---:|---:|---:|
| Hugging Face trước export | — | 30/30 | 1.00 |
| n21-f16.gguf | 1.198,2 | 30/30 | 1.00 |
| n21-Q8_0.gguf | 639,4 | 30/30 | 1.00 |
| n21-Q4_K_M.gguf | 396,7 | 26/30 | 0.87 |

Q8_0 giữ điểm của bản Hugging Face trên 30 task đã thử. Q4_K_M nhỏ nhất và vẫn đạt đúng định dạng ở mọi lượt, nhưng có 4 task thất bại ít nhất một lần. Bước export xác nhận GGUF có chat template và các bản được chấm trên cùng task IDs. [Kết quả export](../results/export.json)

## 5 · Giới hạn

Thí nghiệm dùng một seed huấn luyện và ba lượt đánh giá mỗi task. Kết luận về lượng tử hóa chỉ áp dụng cho 30 task tool đã chạy lại. Hiện điểm base tool few-shot có trong bảng tổng hợp và compare.json, còn file từng lượt của run này chưa có trong repo để đối chiếu độc lập.
