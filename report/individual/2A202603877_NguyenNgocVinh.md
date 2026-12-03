# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Ngọc Vinh  
- MSSV: 2A202603877
- Lớp: L3B
- Repo bài nộp: [K5-L3L4-Track2-DAY19-NguyenNgocVinh-2A202603877-Lakehouse-AI-Data](https://github.com/cuakicuc4444/K5-L3L4-Track2-DAY19-NguyenNgocVinh-2A202603877-Lakehouse-AI-Data)
- Commit được nộp: Chưa chốt mã commit chứa code, báo cáo và các file bằng chứng.
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10 trong `.venv`, Windows build 26300, NumPy 2.0.2 và pytest 8.4.2.

## 2. Tóm tắt cách làm

Lab quản lý phiên bản dữ liệu chính sách của trợ lý LogiX-VN. M1 lưu snapshot và cấu hình của một lượt chạy vào `run_manifest.json` để đọc lại dữ liệu cũ sau khi cập nhật. M2 so sánh quyền ghi qua đường dẫn trực tiếp và qua catalog. M3 kiểm tra riêng việc xóa logic, hết hạn snapshot và dọn file. M4 tái sử dụng vector theo hash nội dung và cấu hình embedding. M5 dùng thông tin phân vùng để bỏ qua file khi truy vấn. S1 kiểm tra khả năng đọc snapshot trước và sau khi nâng bảng lên v3.

Engine của bài mô phỏng bảng và metadata Iceberg bằng JSON/JSONL. Embedder tạo vector xác định bằng hash. Nhờ vậy, có thể kiểm tra số lượt gọi khi dữ liệu hoặc số chiều thay đổi bằng kết quả tái lập được.

## 3. Kết quả và bằng chứng

Phần triển khai nằm trong [template.py](../../lab/src/template.py). Các lệnh dưới đây tái hiện ba bộ kiểm tra từ thư mục gốc repo. Mỗi bộ dùng một thư mục tạm ngắn để tránh lỗi đường dẫn trên Windows.

```powershell
$labTag = [guid]::NewGuid().ToString('N').Substring(0, 8)
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch" --basetemp (Join-Path $env:TEMP "l19-c-$labTag")
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q --basetemp (Join-Path $env:TEMP "l19-e-$labTag")
python lab/tools/test_lab.py lab/tests/autograder -q -m stretch --basetemp (Join-Path $env:TEMP "l19-s-$labTag")
```

| Bộ kiểm tra | Kết quả | Bằng chứng |
|---|---:|---|
| Core M1–M5 | 8 test đạt | [pytest-core.txt](../../lab/results/pytest-core.txt) |
| Edge cases và FROZEN | 20 test đạt | [pytest-edge.txt](../../lab/results/pytest-edge.txt) |
| Stretch S1 | 2 test đạt | [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) |

### M1 — Time Travel và Run Manifest

Manifest ghim snapshot `1001` của bảng `logix.policy_chunks` cùng model, chiều vector `64`, phiên bản prompt và phiên bản index. Khi đọc `CHUNK-COD-01A` bằng snapshot ID trong manifest, phí COD là **1,5%**. Khi đọc bản mới nhất, phí là **2,0%**. Con trỏ snapshot hiện tại vẫn ở v2 sau lần đọc lịch sử. [Manifest](../../lab/results/run_manifest.json) · [Log core](../../lab/results/pytest-core.txt)

### M2 — Direct Path và Catalog

Đọc trực tiếp từ file metadata trả về **8 dòng**. Khi gọi `write_rows()`, direct reader phát sinh `PermissionError`. Mở lại bảng qua catalog và thêm một chunk cho kết quả **9 dòng** cùng snapshot mới. [Log core](../../lab/results/pytest-core.txt)

### M3 — Delete-But-Still-There

Sau `logical_delete()`, `CHUNK-RECALL-01` biến mất khỏi snapshot mới nhất. Snapshot cũ vẫn đọc được chunk và file vật lý vẫn tồn tại. Sau `expire_snapshots(keep_last=1)`, đọc snapshot cũ phát sinh `KeyError` và file vẫn còn trên đĩa. File chỉ biến mất sau khi chạy `remove_orphan_files()`. [Log core](../../lab/results/pytest-core.txt)

### M4 — Hash-Keyed Incremental Re-Embed

Lượt đầu tạo **8 vector 64 chiều**. Khi chuyển dữ liệu sang v2 ở cùng cấu hình, embedder chỉ được gọi **2 lần** cho hai chunk đổi nội dung. Khi chuyển sang 128 chiều, embedder được gọi thêm **8 lần**. Đầu ra giữ đủ **18 bản ghi** với cả hai chiều vector. [Log core](../../lab/results/pytest-core.txt)

### M5 — Partition Pruning

Corpus v1 được ghi thành **4 file** theo bưu cục. Khi lọc vùng `HN` và bưu cục `HN-CG`, kế hoạch truy vấn bỏ qua ít nhất **2 file** dựa trên thông tin phân vùng và trả về đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`. [Log core](../../lab/results/pytest-core.txt)

### Stretch S1: v2→v3 (tùy chọn, +5)

Sau khi nâng bảng từ v2 lên v3 và xóa logic `CHUNK-SLA-04B`, snapshot v2 vẫn đọc được **8 dòng**. Snapshot v3 đọc được **7 dòng** có `_row_id`. Engine tạo file `puffin/dv-*.json` để mô phỏng deletion vector. Cả **2 test** stretch đạt. [Log stretch](../../lab/results/pytest-stretch.txt)

## 4. Quyết định kỹ thuật

M4 dùng khóa `(chunk_hash, model_id, dimension)` để quyết định có thể dùng lại vector hay cần tạo vector mới. Hash đổi khi nội dung đổi. Hai thành phần còn lại giữ riêng các vector có cùng nội dung nhưng khác model hoặc chiều. Giữ cả vector cũ giúp dùng song song hai cấu hình khi chuyển đổi, đổi lại số bản ghi lưu trữ tăng từ 10 lên 18 sau khi tạo thêm vector 128 chiều. Trong lab, vector được tạo bằng hash và phép đo tập trung vào số lượt gọi embedder.

## 5. Khó khăn và cách xử lý

- Ban đầu `.venv` dùng Python 3.14 nên pip tải mã nguồn NumPy 2.0.2 và thử biên dịch. Quá trình dừng ở lỗi thiếu trình biên dịch. Tạo môi trường với Python 3.12.10 giúp cài đúng các phiên bản được ghim trong `requirements.txt`.
- Khi chạy M1, pytest báo `PermissionError` tại thư mục tạm mặc định. Chỉ định một thư mục tạm riêng bằng `--basetemp` giúp test chạy được.
- Khi chạy M5, đường dẫn tới file manifest trong thư mục tạm dài 265 ký tự và gây `FileNotFoundError`. Rút ngắn tên thư mục dùng cho `--basetemp` giúp lần chạy sau hoàn tất với cùng code M5.

## 6. Tự đánh giá và sử dụng AI

Ba phần bắt buộc M1, M3 và M4 có bằng chứng tương ứng về khả năng đọc lại snapshot cũ, thời điểm file thu hồi thực sự bị xóa và số lần tính lại vector. M2 và M5 có bằng chứng về quyền ghi của catalog và việc bỏ qua file theo phân vùng. Kết quả S1 được ghi riêng ở bộ test stretch. [Rubric](../../docs/RUBRIC.md)

Codex đã hỗ trợ giải thích lỗi cài đặt, phân tích lỗi pytest, triển khai code M1–M5 và S1, và viết phần mô tả báo cáo dựa trên log. Tôi chạy kiểm thử trong PowerShell bằng Python của `.venv` và lưu đầu ra vào `lab/results/` để đối chiếu với các kết quả nêu trên.

## 7. Tài liệu tham khảo

- Yêu cầu từng milestone và tiêu chí đối chiếu. [Student Guide](../../docs/student_guide.md) · [Rubric](../../docs/RUBRIC.md)
- Phiên bản Python tương thích với NumPy 2.0.2. [NumPy 2.0.2 Release Notes](https://numpy.org/devdocs/release/2.0.2-notes.html)
- Giới hạn đường dẫn được dùng để xác định lỗi khi ghi manifest trên Windows. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation)
