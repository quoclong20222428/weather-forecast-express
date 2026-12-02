# Weather Forecast Express API

Backend API cho ứng dụng dự báo thời tiết, được xây dựng bằng Express 5, TypeScript, Prisma, PostgreSQL và Redis. API quản lý xác thực người dùng, dữ liệu thành phố, dự báo thời tiết và tích hợp OpenWeatherMap.

## Introduction

Backend cung cấp REST API cho frontend React. PostgreSQL lưu thông tin người dùng, thành phố đã lưu và dữ liệu địa điểm; Redis hỗ trợ cache các kết quả thời tiết và thành phố. Đăng nhập OAuth dùng Google hoặc GitHub, với token được trao đổi qua cookie.

## Key Features

- Tra cứu thời tiết hiện tại, dự báo hàng giờ và dự báo nhiều ngày theo tọa độ.
- Tìm kiếm địa điểm bằng PostgreSQL full-text search.
- Lưu thành phố theo người dùng; các route cần tài khoản được bảo vệ bằng middleware xác thực.
- Đăng nhập Google/GitHub, đăng xuất và xóa tài khoản.
- Cache thời tiết và danh sách thành phố bằng Redis.
- Kiểm tra trạng thái API và kết nối cơ sở dữ liệu tại `/health`.

## Overall Architecture

![Sơ đồ kiến trúc ứng dụng Dự báo Thời tiết](./docs/architecture.svg)

Luồng chính: frontend → Express API → OpenWeatherMap. API dùng PostgreSQL cho dữ liệu bền vững và Redis cho cache. Các route được tổ chức theo xác thực, thành phố và yêu cầu xóa dữ liệu.

Một số endpoint:

```text
GET    /health
GET    /api/cities/by-lat-lon/21.0285/105.8542/weather
GET    /api/cities/by-lat-lon/21.0285/105.8542/daily
GET    /api/cities/search/Hanoi
GET    /api/auth/google
```

## Installation

### Yêu cầu

- Node.js 20+ (Dockerfile dùng Node.js 22).
- npm.
- Chọn một phương thức chạy:
  - Docker và Docker Compose; hoặc
  - PostgreSQL 16 và Redis 7 đã cài đặt cục bộ.
- OpenWeatherMap API key.
- OAuth credentials của Google và/hoặc GitHub để sử dụng đăng nhập tương ứng.

### Cài đặt

```bash
git clone https://github.com/quoclong20222428/weather-forecast-express.git
cd weather-forecast-express
npm ci
cp .env.example .env
```

Chỉnh `.env` theo môi trường của bạn trước khi chạy API. Cần cấu hình `DATABASE_URL`, `REDIS_URL`, `OW_API_KEY` và `CORS_ORIGIN`; thêm thông tin OAuth nếu sử dụng đăng nhập Google hoặc GitHub.

## Running the project

### Phương thức 1: Chạy toàn bộ stack bằng Docker

Đảm bảo Docker Engine và Docker Compose đang hoạt động. Sau khi cấu hình `.env`, chạy từ thư mục dự án:

```bash
docker compose up -d --build
```

Docker Compose khởi động API, PostgreSQL và Redis. Container API tự áp dụng Prisma migrations khi khởi động. API mặc định chạy tại `http://localhost:5001`; kiểm tra trạng thái bằng:

```bash
curl http://localhost:5001/health
```

Xem log hoặc dừng các container:

```bash
docker compose logs -f api
docker compose down
```

### Phương thức 2: Chạy không dùng Docker

Cài và khởi động PostgreSQL 16 cùng Redis 7 trên máy, tạo database theo thông tin trong `.env`, rồi đảm bảo `DATABASE_URL` và `REDIS_URL` trỏ đến các dịch vụ đó. Tạo Prisma Client, áp dụng migrations và chạy server phát triển:

```bash
npx prisma generate
npx prisma migrate deploy
npm run dev
```

API mặc định chạy tại `http://localhost:5001`. Có thể xác nhận kết nối bằng `curl http://localhost:5001/health`.

Để tạo bản production:

```bash
npm run build
npm start
```

### Tùy chọn: Nạp dữ liệu địa điểm

Tính năng tìm kiếm địa điểm cần dataset. Tải `seed_location.ndjson` từ [Google Drive](https://drive.google.com/file/d/1229nlkpceRMzy3vb1oErkJQ71AQDeVDw/view?usp=sharing) (khoảng 535 MB) và đặt tại:

```text
prisma/seeds/seed_location.ndjson
```

Với phương thức không dùng Docker, nạp dữ liệu bằng:

```bash
npm run seed
```

Với phương thức Docker, sao chép dataset vào container API rồi chạy seed đã biên dịch:

```bash
docker exec weather_api mkdir -p /app/prisma/seeds
docker cp prisma/seeds/seed_location.ndjson weather_api:/app/prisma/seeds/seed_location.ndjson
docker exec weather_api node dist/seeds/seed.js
```

Seed tạo extension PostgreSQL `unaccent` và trigger tìm kiếm khi chạy. Quá trình này **xóa dữ liệu hiện có trong bảng `Location` trước khi nạp lại**; chỉ chạy khi bạn chủ động muốn thay thế dữ liệu địa điểm.

## Environment configuration

Các biến chính trong `.env`:

| Biến | Mục đích |
|---|---|
| `PORT` | Cổng HTTP, mặc định `5001`. |
| `DATABASE_URL` | Chuỗi kết nối PostgreSQL cho Prisma. |
| `PG_USER`, `PG_PASSWORD`, `PG_DATABASE` | Thông tin PostgreSQL dùng bởi Docker Compose. |
| `REDIS_URL` | Chuỗi kết nối Redis, ví dụ `redis://localhost:6379`. |
| `CORS_ORIGIN` | Danh sách origin frontend, phân tách bằng dấu phẩy. |
| `CLIENT_URL` | URL frontend dùng cho các redirect OAuth. |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Secret riêng, đủ mạnh cho access/refresh token. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` | Cấu hình Google OAuth. |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_CALLBACK_URL` | Cấu hình GitHub OAuth. |
| `OW_API_KEY`, `OW_BASE_URL` | OpenWeatherMap API key và base URL. |

Ví dụ phát triển cục bộ:

```env
PORT=5001
DATABASE_URL=postgresql://weather_user:change-me@localhost:5432/weather_forecast?schema=public
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:5173
CLIENT_URL=http://localhost:5173
```

Tạo secret JWT riêng và không commit `.env`, API key hoặc OAuth secret. Khi chạy qua Docker Compose, các dịch vụ nội bộ dùng hostname `postgres` và `redis`.

## Folder structure

```text
weather-forecast-express/
├── docs/                   # Tài liệu và sơ đồ kiến trúc
├── prisma/
│   ├── migrations/         # Database migrations
│   ├── seeds/              # Script và dữ liệu seed
│   └── schema.prisma       # Prisma data model
├── public/                 # Tệp tĩnh của API
├── src/
│   ├── config/             # Database và Passport
│   ├── controllers/        # Xử lý HTTP theo module
│   ├── middleware/         # Auth, cache, logging và lỗi
│   ├── routes/             # Auth, city và data-deletion routes
│   ├── services/           # Nghiệp vụ và tích hợp thời tiết
│   └── utils/              # Redis và tiện ích dùng chung
├── .env.example
├── docker-compose.yml
└── package.json
```

## Contribution guidelines

1. Mở issue trước khi thay đổi lớn và tạo nhánh riêng cho mỗi thay đổi.
2. Giữ code theo cấu trúc module hiện có; cập nhật tài liệu khi thay đổi API hoặc cấu hình.
3. Trước khi gửi pull request, chạy:

   ```bash
   npx prisma generate
   npm run build
   ```

4. Mô tả thay đổi, cách kiểm tra và các migration có liên quan trong pull request.

## License

Dự án được phát hành theo [MIT License](./LICENSE).

## Roadmap

Các hướng dưới đây là đề xuất, chưa phải cam kết phát hành:

- Mở rộng kiểm thử tự động cho route, xác thực và tích hợp dữ liệu.
- Bổ sung tài liệu API có thể kiểm thử và ví dụ request/response.
- Cải thiện theo dõi lỗi, cache và hiệu năng tìm kiếm trong môi trường production.
