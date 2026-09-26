# Resume Vuejs Website

Ứng dụng quản lý hồ sơ xin việc (Resume/CV) cá nhân, được xây dựng với Vue 3 + Vite. Cho phép nhập liệu và quản lý toàn bộ thông tin CV dưới dạng structured data thông qua API.

**Live Demo:** https://datvt243.github.io/resume-vuejs-website/
**Backend API:** https://nodejs-resume-api-ts.onrender.com/

> ⚠️ Backend chạy trên Render free tier — có thể chậm ở lần gọi API đầu tiên (cold start ~30s).

---

## Wiki pages

- **[Getting Started](Getting-Started)** — requirements, cài đặt, chạy dev/build/preview
- **[Architecture](Architecture)** — project structure, model-driven forms, composables pattern
- **[Contributing & Release Process](Contributing)** — branch model, `/ship`, `/release`
- **[Roadmap & Known Issues](Roadmap)** — what's shipped, what's open

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Vue 3 (Composition API + `<script setup>`) |
| Build Tool | Vite 5 |
| State Management | Pinia |
| Routing | Vue Router 4 |
| Form Validation | VeeValidate 4 + Yup |
| HTTP Client | Axios |
| UI Framework | Bootstrap 5 |
| Rich Text Editor | CKEditor 5 |
| Icons | FontAwesome 6 |
| Dialog | SweetAlert2 |
| Language | TypeScript (partial) + JavaScript |

---

## Features

- **Thông tin cơ bản** — Họ tên, giới tính, ngày sinh, địa chỉ, số điện thoại, mạng xã hội
- **Thông tin chung** — Vị trí mong muốn, mức lương, kỹ năng chuyên môn, kỹ năng cá nhân, ngoại ngữ
- **Học vấn** — Quản lý danh sách trường học, chuyên ngành
- **Kinh nghiệm làm việc** — Công ty, vị trí, thời gian
- **Dự án** — Tên dự án, công nghệ, mô tả, link
- **Giải thưởng** — Danh sách giải thưởng đã đạt
- **Chứng chỉ** — Chứng chỉ chuyên môn
- **Người tham khảo** — Reference contacts

---

## Deployment

App tự động deploy lên GitHub Pages mỗi khi có push vào `main` (qua
[`.github/workflows/deploy.yml`](https://github.com/datvt243/resume-vuejs-website/blob/main/.github/workflows/deploy.yml)) — nghĩa là mỗi lần `/release` chạy xong.
Không có bước deploy thủ công/deploy hook riêng nào khác.

Live: https://datvt243.github.io/resume-vuejs-website/

---

## Author

**Đạt Võ** — [@datvt243](https://github.com/datvt243)

---

> This wiki is synced from the repo's [`README.md`](https://github.com/datvt243/resume-vuejs-website/blob/main/README.md) and [`CONTRIBUTING.md`](https://github.com/datvt243/resume-vuejs-website/blob/main/CONTRIBUTING.md) — those files remain the source of truth; update them first, then re-sync here.
