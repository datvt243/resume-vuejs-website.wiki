# Getting Started

## Yêu cầu

- Node.js >= 18
- npm hoặc yarn

## Cài đặt

```bash
# Clone repo
git clone https://github.com/datvt243/resume-vuejs-website.git
cd resume-vuejs-website

# Cài dependencies
npm install
```

## Cấu hình môi trường

`.env.development` và `.env.production` đã có sẵn trong repo (chỉ chứa
URL API công khai, không có secret) — chạy `npm run dev`/`npm run build`
là dùng được ngay, không cần tạo gì thêm.

Muốn override cục bộ (vd: trỏ tới backend khác), copy [`.env.example`](https://github.com/datvt243/resume-vuejs-website/blob/main/.env.example)
thành `.env` hoặc `.env.development.local` — 2 file này đã gitignore sẵn:

```bash
cp .env.example .env
```

## Chạy development

```bash
npm run dev
```

App sẽ chạy tại: http://localhost:5173

## Build production

```bash
npm run build
```

Output tại thư mục `dist/`.

## Preview build

```bash
npm run preview
```

---

See also: [Architecture](Architecture) · [Contributing & Release Process](Contributing)
