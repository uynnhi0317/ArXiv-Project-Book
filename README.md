# arXiv Project: Jupyter Book Report

Repo này chứa mã nguồn biên dịch báo cáo **Jupyter Book** (Milestone 1 và Milestone 2) cho đồ án môn Nhập môn Khoa học Dữ liệu của nhóm. Các bảng và biểu đồ được **sinh lại mỗi lần build** từ file dữ liệu trong repo, không phải ảnh tĩnh.

* **Đọc báo cáo (GitHub Pages):** https://uynnhi0317.github.io/ArXiv-Project-Book/
* **Repo code của nhóm (Shared Code Repository):** https://github.com/tkiet06-us/Intro2DS---ArXiv-Project

## Cấu trúc

```text
.
├── _config.yml            # cấu hình Jupyter Book (execute_notebooks: force)
├── _toc.yml               # mục lục
├── intro.md
├── requirements.txt       # thư viện để build
├── docs/
│   ├── m1_crawling.ipynb  # báo cáo Milestone 1
│   └── m2_parsing.ipynb   # báo cáo Milestone 2
├── m1_data/               # số liệu M1 mà notebook đọc khi build
│   ├── summary_stats_kien.json, m1_benchmark_kien.json
│   ├── discovery_full_kien.json, discovery_kien.jsonl, discovery_benchmark_result.json
│   ├── crawl_failures_kien.json, s2_failures_kien.json
│   └── sessions/summary_s1.json, summary_s2.json
├── images/                # logo
└── .github/workflows/deploy.yml
```

Notebook M1 đọc dữ liệu bằng đường dẫn tương đối (`../m1_data`), nên **thiếu một file trong `m1_data/` là build lỗi**.

## Build tại máy (local)

Repo dùng **Jupyter Book 1.x**. Bản 2.x dùng cấu hình khác nên phải ghim phiên bản (đã có trong `requirements.txt`).

```bash
python -m pip install -r requirements.txt
jupyter-book --version        # phải bắt đầu bằng 1.
jupyter-book build .
```

Mở `_build/html/index.html` để xem kết quả. Muốn build lại từ đầu: `jupyter-book clean . --all`.

`requirements.txt` cần tối thiểu:

```text
jupyter-book<2
pandas
matplotlib
numpy
ipykernel
```

## Cập nhật số liệu M1

Chạy lại pipeline ở [repo code](https://github.com/tkiet06-us/Intro2DS---ArXiv-Project) (xem `src/m1_crawling/README.md`), copy các file kết quả trong `reports/` vào `m1_data/` (tên và cấu trúc như trên), rồi build lại. Không cần sửa notebook.

## Deploy

Mỗi lần push lên nhánh `main`, GitHub Actions (`.github/workflows/deploy.yml`) build book và đưa lên GitHub Pages. Cần bật một lần: **Settings → Pages → Source: GitHub Actions**.