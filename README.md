<h1 align="center">Hồ Trương Kha</h1>

<p align="center">
  <b>Fullstack Developer</b> · Hệ thống ERP cho chuỗi bán lẻ · Việt Nam
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/TypeORM-FE0803?style=flat-square" alt="TypeORM" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
</p>

---

### Giới thiệu

Tôi xây dựng **hệ thống ERP nội bộ cho chuỗi bán lẻ** — nơi một dòng code sai không chỉ làm vỡ layout, mà làm lệch tồn kho và lệch tiền.

Công việc hàng ngày của tôi là biến tài liệu nghiệp vụ (SRS, prototype của BA) thành module chạy thật: thiết kế schema, viết API, dựng màn hình, rồi theo nó qua các vòng review, QC và go-live.

- 🧩 **Fullstack thật** — tôi làm cả backend và frontend trên cùng một nghiệp vụ, nên hiểu được chi phí của mỗi quyết định ở cả hai đầu
- 🏭 **Môi trường nhiều người dùng đồng thời** — nhiều cửa hàng cùng ghi vào một kho, nên transaction, lock và race condition là chuyện thường ngày
- 📐 **Làm việc theo đặc tả** — bám SRS/FR, chốt lại với BA khi đặc tả có lỗ, và ghi rõ quyết định vào commit
- 🔍 **Review nhiều vòng** — tôi coi finding từ code review là một phần của công việc, không phải việc phát sinh

---

### Mảng nghiệp vụ đã làm

| Mảng | Nội dung |
|---|---|
| **Bán lẻ & Tồn kho** | Đơn hàng, hóa đơn bán lẻ/bán buôn, đơn đặt trước, quản lý IMEI & số khung/số máy, luân chuyển kho, phiếu nhập xuất |
| **Bảo hành & Sửa chữa** | Vòng đời phiếu sửa chữa, kho riêng cho thiết bị khách gửi, phiếu liên cửa hàng, đối soát toàn vẹn tồn kho |
| **Bảo hiểm vật chất** | Biểu phí theo khu vực có vòng đời phiên bản, nhóm tính phí dạng ma trận, cơ chế đính chính truy vết được, báo cáo đối chiếu, cấu hình hạch toán |
| **Quản lý tài sản** | Cấp phát / thu hồi / điều chuyển có duyệt nhiều cấp, bảo trì, kiểm kê bằng QR, thanh lý, khấu hao, định mức tồn & đề xuất mua lại |
| **Khuyến mại** | Chương trình voucher, gom nhóm voucher, kiểm tra hiệu lực tại điểm bán |
| **Tích hợp đối tác** | Đồng bộ dữ liệu bán hàng & tồn kho sang hệ thống đối tác theo lịch, adapter cho nhiều nhà phân phối |

---

### Một số việc tôi tự hào

**Module bảo hiểm vật chất** — Thiết kế trọn vòng đời biểu phí (Nháp → Chờ hiệu lực → Đang áp dụng) với ràng buộc không cho hai bản chồng nhau cùng khu vực, cơ chế **đính chính** cho phép sửa số đã chốt mà vẫn giữ nguyên vết bản gốc, và báo cáo đối chiếu giữa số khai và số thực thu.

**Quản lý tài sản** — Triển khai qua nhiều đợt từ CRUD cơ bản đến kiểm kê bằng QR trên mobile. Trong quá trình làm, phát hiện và sửa lỗi tính **nguyên giá theo lô bị thiếu 15–25 lần** — lỗi đã âm thầm tồn tại qua nhiều đợt trước.

**Kho sửa chữa** — Tách kho riêng cho thiết bị khách mang từ ngoài vào, nối vào vòng đời phiếu sửa chữa, kèm job đối soát toàn vẹn tồn kho có phân mức độ nghiêm trọng để vận hành biết cái nào cần xử lý trước.

**Nhóm voucher** — Thiết kế theo nguyên tắc *không được chặn bán hàng*: khi dịch vụ tra nhóm lỗi, điểm bán vẫn bán được bình thường thay vì dừng lại.

**Độ đúng của tồn kho** — Truy và sửa nhiều lỗi lệch tồn do ghi đồng thời: thêm transaction đúng chỗ, chặn xung đột cập nhật, xử lý `lock wait timeout` và cạn connection pool.

---

### Công cụ

```
Backend    NestJS · TypeORM · Express · Sequelize · BullMQ · node-cron · JWT · Swagger
Frontend   React · Next.js · Vue · TanStack Query · Redux Toolkit · Zustand · Ant Design · Vuetify · Tailwind
Dữ liệu    MySQL · PostgreSQL · Redis
Khác       ExcelJS (xuất báo cáo) · tích hợp Lark · GitLab CI
```

---

### Về các repo ở đây

Công việc chính của tôi nằm trên GitLab nội bộ của công ty nên không public được. Các repo trên profile này là **project cá nhân và giai đoạn học**, phần lớn từ 2023–2024 — giữ lại như một mốc thời gian, không phản ánh trình độ hiện tại.

Repo mới nhất đáng xem: [**my-portal**](https://github.com/CoderChicken1/my-portal) — portal cá nhân viết bằng Next.js 15, Tailwind v4 và shadcn/ui.

---

<p align="center">
  <a href="mailto:hokha714@gmail.com">
    <img src="https://img.shields.io/badge/Email-liên%20hệ-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
