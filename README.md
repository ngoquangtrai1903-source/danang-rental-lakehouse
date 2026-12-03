# RentIQ — Da Nang Rental Data Platform

## Tổng quan nhanh

**RentIQ** là nền tảng phân tích thị trường và hỗ trợ quyết định đầu tư bất động sản cho thuê tại Đà Nẵng. Website đang triển khai tại [frontend-rental-analysis.vercel.app](https://frontend-rental-analysis.vercel.app/) cung cấp dashboard tương tác và chức năng dự đoán giá thuê; Dynamic Query Engine ở front-end hỗ trợ khám phá dữ liệu phản hồi theo truy vấn.

Repository này tập trung vào **pipeline dữ liệu ETL**: thu thập tin thuê phòng/căn hộ từ Nhà Tốt, Phongtro123 và Phongtro.vn; lưu payload nguồn vào Cloudflare R2; chuẩn hóa và bổ sung dữ liệu địa lý; sau đó nạp dữ liệu curated vào PostgreSQL. Website RentIQ dùng dữ liệu Gold trên Supabase/PostgreSQL; mã nguồn giao diện triển khai riêng, không nằm trong repository ETL này.

Đầu ra chính là bảng `gold.rental_room` trên Supabase/PostgreSQL và file CSV `data/final/rental_room.csv`. Gold là current-state, không lưu lịch sử thay đổi giá. Pipeline trong repository này không bao gồm bước huấn luyện model; chức năng dự đoán giá được cung cấp trên website RentIQ.

Muốn hiểu các bước ETL chi tiết, xem [DATA_PIPELINE.md](./DATA_PIPELINE.md). Tài liệu migration và kế hoạch SQL Server cũ được đánh dấu là tài liệu tham khảo/lịch sử ở [MIGRATION_PLAN_R2_POSTGRES.md](./MIGRATION_PLAN_R2_POSTGRES.md) và [DATA_LAKE_WAREHOUSE_IMPLEMENTATION_PLAN.md](./DATA_LAKE_WAREHOUSE_IMPLEMENTATION_PLAN.md).

## Kiến trúc và luồng dữ liệu

```text
Nhà Tốt / Phongtro123 / Phongtro.vn
                 │
                 ▼
Scrapers ──► Cloudflare R2 (Bronze JSONL + manifest)
                 │                     │
                 │                     └── PostgreSQL ops.bronze_payload_index
                 ▼
Replay payloads ─► PostgreSQL silver.listings
                 │
                 ├── merge/deduplicate by lowercase body ─► silver.merged
                 ├── geocode ───────────► silver.geocoded + silver.geocode_report
                 ├── spatial + flood ───► silver.spatial
                 ├── text features ─────► silver.rental_room
                 └── warehouse transform ► gold.rental_room

silver.rental_room ── export ──► data/final/rental_room.csv

gold.rental_room (Supabase/PostgreSQL)
   └──► RentIQ frontend (Vercel)
          ├── Dashboard phân tích thị trường
          └── Dự đoán giá thuê
```

Chạy `python main.py --step all` theo thứ tự: **scrape → replay/merge → geocode → spatial → flood → text → Gold → export CSV**. Payload nguồn được lưu thành JSONL bất biến trên R2; PostgreSQL lưu index/ledger Bronze cùng các lớp Silver/Gold. Merge replay toàn bộ payload đã index, nên có thể áp dụng parser mới lên dữ liệu Bronze đã lưu. Tại bước merge, tin trùng được nhận diện chỉ bằng `body` sau khi gộp khoảng trắng thừa và chuyển về chữ thường Unicode; body rỗng được giữ lại và nếu trùng thì giữ bản ghi đầu tiên.

Chi tiết từng bước, điều kiện chạy lại và đầu ra được mô tả trong [DATA_PIPELINE.md](./DATA_PIPELINE.md). [MIGRATION_PLAN_R2_POSTGRES.md](./MIGRATION_PLAN_R2_POSTGRES.md) là hồ sơ quyết định migration; [DATA_LAKE_WAREHOUSE_IMPLEMENTATION_PLAN.md](./DATA_LAKE_WAREHOUSE_IMPLEMENTATION_PLAN.md) là tài liệu lịch sử về phương án SQL Server cũ.

## Yêu cầu

- Python 3.10 trở lên.
- PostgreSQL có cài PostGIS; database phải tồn tại trước khi chạy migration.
- Cloudflare R2 bucket và quyền truy cập S3-compatible cho các bước scrape/replay.
- Kết nối Internet cho scraper và bước geocode.

## Cài đặt

PowerShell trên Windows:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Mở `.env` và cấu hình:

| Biến | Dùng cho |
|---|---|
| `POSTGRES_DSN` | Kết nối PostgreSQL, ví dụ database `rental_danang` trên localhost |
| `R2_ENDPOINT_URL` | Cloudflare R2 endpoint |
| `R2_BUCKET_NAME` | Tên bucket Bronze |
| `R2_ACCESS_KEY_ID` | R2 access key |
| `R2_SECRET_ACCESS_KEY` | R2 secret key |
| `R2_REGION` | Region S3-compatible; thường dùng `auto` |

Không commit `.env`, giá trị bí mật, payload scrape hoặc bản dump database. `.env.example` chỉ chứa giá trị mẫu, không dùng làm thông tin đăng nhập thật.

Khởi tạo schema và áp dụng các migration PostgreSQL chưa chạy:

```powershell
python scripts/init_db.py
```

Lệnh này không tạo database PostgreSQL thay cho bạn; hãy tạo database và bật PostGIS trước. Các migration được đọc từ `sql/postgres/`.

## Chạy pipeline

Chạy toàn bộ quy trình, bao gồm crawl nguồn:

```powershell
python main.py --step all
```

Bỏ qua crawl nhưng vẫn replay payload đã lưu/index trên R2:

```powershell
python main.py --step all --skip-scrape
```

Các bước có thể chạy riêng:

```powershell
python main.py --step scrape
python main.py --step merge
python main.py --step geocode
python main.py --step spatial
python main.py --step flood
python main.py --step text
python main.py --step warehouse
python main.py --step export
```

### Tự động cào hằng ngày bằng GitHub Actions

Workflow `.github/workflows/daily-scrape-r2.yml` chạy riêng `python main.py --step scrape` mỗi ngày lúc 02:17 giờ Việt Nam (19:17 UTC ngày trước đó). Có thể chạy thử thủ công tại **Actions → Daily scrape to R2 → Run workflow**.

Trước khi chạy, vào **Settings → Secrets and variables → Actions** và thêm các repository secrets:

- `POSTGRES_DSN`
- `R2_ENDPOINT_URL`
- `R2_BUCKET_NAME`
- `R2_ACCESS_KEY_ID`
- `R2_SECRET_ACCESS_KEY`

`R2_REGION` được đặt là `auto` trong workflow. Workflow theo lịch chỉ chạy khi file đã có trên default branch và GitHub Actions được bật. GitHub-hosted runner phải kết nối được tới PostgreSQL và R2; `localhost` hoặc database chỉ truy cập trong mạng riêng sẽ không dùng được. Không mở PostgreSQL công khai nếu chưa có biện pháp kiểm soát truy cập phù hợp. Lịch dùng UTC và GitHub có thể bắt đầu workflow trễ hơn giờ đã đặt.

Mặc định, bước `warehouse` loại các dòng có `size_m2 = 0`. Để thay vào đó điền size bằng KNN riêng theo category, chạy:

```powershell
python main.py --step warehouse --impute-size-knn
```

Mode này dùng log(size_m2) làm đích, fit `StandardScaler` và `KNNImputer` chỉ trên donor có size dương; căn hộ dùng `rooms_num`, latitude, longitude với `k=20`, còn phòng trọ dùng latitude/longitude và chín cờ tiện ích với `k=40`. Không thêm giá hay cột khác vào tập feature. Dòng được điền được đánh dấu `size_imputed_flag=1` trong `gold.rental_room`; dòng size thật có giá trị `0`. Áp dụng schema mới bằng `python scripts/init_db.py`. Cờ này được lưu ở Gold để downstream có thể dùng làm feature khi huấn luyện mô hình giá.

Ngoài KNN, có thể chọn mode điền bằng median theo nhóm thuộc tính `category_name`, `rooms`, `ward_name`:

```powershell
python main.py --step warehouse --impute-size-median
```

Median được tính chỉ từ các dòng trong cùng nhóm có `size_m2 > 0`; dòng size=0 không có donor cùng nhóm sẽ bị loại. Hai mode `--impute-size-knn` và `--impute-size-median` loại trừ lẫn nhau. Nếu không truyền mode nào thì warehouse tiếp tục loại các dòng `size_m2 = 0` như hiện tại. Các dòng được điền bằng median cũng có `size_imputed_flag=1`.

`--step merge` vẫn đọc và replay Bronze từ R2; `--skip-scrape` chỉ bỏ việc lấy tin mới, không bỏ replay. `warehouse` dựng lại `gold.rental_room` từ Silver hiện có; `export` xuất `silver.rental_room` ra CSV. Các tuỳ chọn hợp lệ được liệt kê bằng:

```powershell
python main.py --help
```

Flood step cần hai file GeoJSON đầu vào. Mặc định, chương trình tìm `notebooks/danang_flood_2022.geojson` và `notebooks/danang_flood_2025.geojson`; các file này bị `.gitignore` loại khỏi Git, nên cần tự cung cấp trên máy chạy hoặc truyền đường dẫn khác:

```powershell
python main.py --step flood `
  --flood-geojson-2022 path\to\flood_2022.geojson `
  --flood-geojson-2025 path\to\flood_2025.geojson
```

Nhãn `flood_risk_label` biểu thị số năm trong hai mốc 2022/2025 có ghi nhận ngập: `0` = không năm nào, `1` = một năm, `2` = cả hai năm. Đây là nhãn lịch sử, không phải dự báo rủi ro ngập tương lai.

## Các lớp dữ liệu

| Lớp | Lưu ở | Nội dung |
|---|---|---|
| Bronze | Cloudflare R2 | Payload JSON/HTML bất biến theo batch JSONL, kèm manifest/checksum |
| Ops | PostgreSQL `ops` | Metadata batch và index `(source, list_id)`; không lưu payload body |
| Silver | PostgreSQL `silver` | Listing đã parse, merge, geocode, spatial/text enrich |
| Gold | PostgreSQL `gold` | Dataset curated hiện tại cho downstream consumer |
| CSV export | `data/final/` | Bản xuất của `silver.rental_room`, UTF-8 BOM, không có cột index |

Gold hiện là current-state, không lưu lịch sử thay đổi giá. Warehouse transform không loại dòng trùng; bảng `gold.rental_room` vẫn áp dụng khóa chính `(source, list_id)`, do đó các dòng trùng khóa tự nhiên có thể làm nạp Gold thất bại. Transform loại giá/diện tích không hợp lệ và chỉ giữ `size_m2 < 120`; chuẩn hóa category, ward và số phòng; chỉ giữ tọa độ trong bbox `[107.3000, 15.9167, 108.3333, 16.2333]` theo thứ tự `[min_lon, min_lat, max_lon, max_lat]`; giới hạn giá `Phòng trọ` ở 10 triệu; điền rooms chưa xác định bằng mode số phòng của căn hộ trước khi chỉ giữ `rooms <= 3`. Xem `src/warehouse/transform.py` và kiểm thử tương ứng để biết chi tiết.

## Thư mục chính

```text
main.py                 CLI điều phối pipeline
src/scrape/             Scrapers cho bốn nguồn tin
src/storage/            Ghi/đọc Bronze trên R2
src/db/                 Kết nối PostgreSQL và repository
src/process/            Replay, merge, geocode, spatial, flood, text, export
src/warehouse/          Transform và nạp Gold
scripts/init_db.py      Áp dụng migration PostgreSQL
sql/postgres/           Migration có version
tests/                  Unit và contract tests
notebooks/              Notebook; GeoJSON flood cần cung cấp riêng
```

`data/raw/`, `data/processed/`, `data/final/`, `reports/`, `bronze_ops.sql` và các file GeoJSON bị `.gitignore` loại khỏi Git. Vì vậy, khi clone repo sang môi trường mới, hãy cung cấp GeoJSON nếu chạy bước `flood` hoặc toàn bộ pipeline. Bronze chính thức nằm trên R2.
