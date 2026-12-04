# M1: Discovery & Crawling

Hướng dẫn cài đặt và chạy pipeline **Milestone 1** (thu thập mã nguồn LaTeX của mọi version, metadata và references). Tài liệu chung của dự án nằm ở [README gốc](../../README.md); file này chỉ nói về M1.

* **Báo cáo M1 (Jupyter Book):** https://uynnhi0317.github.io/ArXiv-Project-Book/
* **Repo báo cáo:** https://github.com/uynnhi0317/ArXiv-Project-Book

## 1. Pipeline

```text
discovery.py ──► data/raw/discovery_<name>.jsonl      (ID, số version, ngày từng version)
                       │
          ┌────────────┴─────────────┐
          ▼                          ▼
   luồng arXiv                 luồng Semantic Scholar
   downloader.py + extractor.py      s2_api.py
   (tuần tự, ≥ 3 s/request)          (POST /paper/batch, 100 bài/lô)
          │                          │
          ▼                          ▼
 data/raw/papers_<name>/<id>/v{n}/*.tex,*.bib     references.json, references_all.json
```

`run_m1.py` chạy cả ba bước, đo thời gian, RAM và đĩa bằng `profiler.py`, rồi ghi thống kê vào `reports/`.

| File | Vai trò |
|---|---|
| `run_m1.py` | Điểm vào: điều phối discovery, crawl arXiv và S2 song song, ghi thống kê |
| `discovery.py` | Phân giải ID thành số version và ngày từng version (arXiv API + snapshot Kaggle, vá bằng OAI-PMH) |
| `crawler.py` | Điều phối tải theo version, checkpoint/resume, ghi `crawl_log.jsonl` |
| `downloader.py` | `PoliteFetcher`: một kết nối, giãn cách ≥ 3 s, tải tiếp bằng `Range`, bỏ qua body PDF |
| `extractor.py` | Giải nén an toàn, chỉ giữ file `.tex`, `.bib`, `.bbl` |
| `s2_api.py` | Lấy references từ Semantic Scholar |
| `profiler.py` | Đo thời gian, RAM (psutil), đĩa |
| `limits.py` | Giới hạn kích thước dùng chung |

## 2. Cài đặt

**Yêu cầu:** Python **3.11 trở lên** (code dùng `typing.Self`; benchmark chạy trên Google Colab, Python 3.13), khoảng **12 GB** đĩa trống cho 5.000 bài (output ≈ 3,8 GB, snapshot Kaggle ≈ 5,3 GiB, spool tối đa 2 GB), RAM tối thiểu **~4 GB** (bước quét Kaggle đỉnh khoảng 3,3 GB).

```bash
git clone https://github.com/tkiet06-us/Intro2DS---ArXiv-Project.git
cd Intro2DS---ArXiv-Project

python -m venv .venv
# Windows (cmd):  .venv\Scripts\activate
# Linux/macOS:    source .venv/bin/activate

pip install -r requirements.txt
```

M1 cần các thư viện sau; nếu `requirements.txt` chưa có thì cài thêm: `requests`, `pandas`, `psutil`, `pydantic`, `pyyaml`, `python-dotenv`, `sickle`, `feedparser`, `kaggle`.

### Biến môi trường

```bash
cp .env.example .env        # Windows (cmd): copy .env.example .env
```

Mở `.env` và điền (M1 đọc hai biến này):

```dotenv
ARXIV_CONTACT=email-cua-ban@example.com   # bắt buộc: email ghi vào User-Agent theo quy định arXiv
S2_API_KEY=...                            # khuyến nghị: không có khóa thì S2 dễ bị HTTP 429
```

Hoặc truyền `--contact` trên dòng lệnh thay cho `ARXIV_CONTACT`. Không commit file `.env`.

### Tải snapshot Kaggle (một lần)

Discovery dùng snapshot metadata của Cornell để lấy ngày từng version mà không tốn request tới arXiv. Cần tài khoản Kaggle và API token (`~/.kaggle/kaggle.json`):

```bash
mkdir -p data
kaggle datasets download -d Cornell-University/arxiv --unzip -p data
# tạo ra data/arxiv-metadata-oai-snapshot.json (khoảng 5,3 GiB)
```

## 3. Chạy

Luôn chạy từ **thư mục gốc repo**. Ví dụ crawl dải 5.000 bài `2506.00788` đến `2506.05787`:

```bash
python -m src.m1_crawling.run_m1 \
    --name kien \
    --id_start 2506.00788 --id_end 2506.05787 \
    --kaggle_json data/arxiv-metadata-oai-snapshot.json \
    --max_disk_gb 10
```

Chạy thử nhanh trước khi chạy cả dải: thêm `--limit 20`.

Kết quả:

```text
data/raw/discovery_<name>.jsonl            # danh sách bài và số version
data/raw/papers_<name>/<yymm-nnnnn>/       # mỗi bài một thư mục
    metadata.json                          # bảng papers (1 dòng)
    references.json                        # reference có arXiv ID (bảng references)
    references_all.json                    # mọi reference S2 trả về
    v1/ v2/ ...                            # file .tex/.bib của từng version (rỗng nếu không có TeX)
data/raw/papers_<name>/crawl_log.jsonl     # mỗi dòng một version (checkpoint)
reports/summary_stats_<name>.json          # số liệu cho báo cáo
reports/profile_m1_<name>.json             # thời gian, RAM, đĩa
reports/crawl_failures_<name>.json, reports/s2_failures_<name>.json
```

### Tham số chính

| Tham số | Ý nghĩa |
|---|---|
| `--name` | Tên bản chạy (chữ, số, `-`, `_`); tạo `papers_<name>/` riêng |
| `--id_start`, `--id_end` | ID đầu và cuối của dải (hoặc dùng `--ranges <file>` với nhiều dải) |
| `--kaggle_json` | Đường dẫn snapshot Kaggle (cần khi chạy discovery) |
| `--contact` | Email cho User-Agent (hoặc biến `ARXIV_CONTACT`) |
| `--delay` | Giây giữa hai request arXiv; **phải ≥ 3** (quy định arXiv) |
| `--max_disk_gb` | Dừng khi thư mục output vượt ngưỡng này |
| `--limit N` | Chỉ crawl N bài đầu (chạy thử) |
| `--skip_discovery`, `--skip_crawl`, `--skip_s2` | Bỏ qua từng bước |
| `--fresh_discovery`, `--fresh_crawl`, `--fresh_s2` | Bỏ checkpoint, làm lại từ đầu |
| `--s2_batch` | Số bài mỗi lô gọi S2 (mặc định 100) |
| `--max_consecutive_errors` | Dừng sau chừng này lỗi liên tiếp (mặc định 10) |

### Chạy lại và khôi phục

Pipeline có **checkpoint/resume**: nếu bị ngắt (Ctrl+C, hết phiên Colab, mất mạng), chạy lại **đúng lệnh cũ**. Version đã xong được bỏ qua, version đang lỗi được thử lại, gói đã tải dở được tải tiếp. Chỉ dùng `--fresh_*` khi muốn làm lại từ đầu.

Mã thoát của `run_m1.py`: `0` xong, `1` còn version lỗi, `2` sai tham số, `3` bị arXiv chặn (HTTP 403), `4` quá nhiều lỗi liên tiếp, `5` đầy đĩa, `6` discovery thất bại.

### Chạy trên Google Colab

Colab giới hạn thời gian mỗi phiên nên crawl 5.000 bài phải chạy **nhiều phiên** và nối bằng resume (lần benchmark của nhóm mất 2 phiên). Cách làm gợi ý:

1. Mount Google Drive và sao lưu `data/raw/` lên Drive định kỳ (Colab reset thì dữ liệu local mất).
2. Mỗi phiên mới: cài lại thư viện, khôi phục `data/raw/` từ Drive, chạy lại **cùng lệnh**.
3. Bọc lệnh bằng `timeout` và `/usr/bin/time -v` để đo RAM đỉnh và thời gian mỗi phiên.

## 4. Quy định arXiv mà crawler tuân thủ

* Chỉ tải từ `export.arxiv.org`, không tải từ `arxiv.org`.
* Một kết nối tại một thời điểm; hai request cách nhau tối thiểu 3 giây.
* User-Agent mô tả rõ dự án và có email liên hệ.
* Gặp HTTP 403 thì dừng ngay, không thử lại.