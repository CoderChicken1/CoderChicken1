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

Tính tới nay: **hơn 460 merge request** đã merge trên **9 hệ thống** — từ ERP lõi, cổng tích hợp, nhân sự, tới cổng nhà phân phối và app hội viên.

- 🧩 **Fullstack thật** — tôi làm cả backend và frontend trên cùng một nghiệp vụ, nên hiểu được chi phí của mỗi quyết định ở cả hai đầu
- 🏭 **Môi trường nhiều người dùng đồng thời** — nhiều cửa hàng cùng ghi vào một kho, nên transaction, lock và race condition là chuyện thường ngày
- 🔗 **Hệ phân tán** — các hệ thống nói chuyện với nhau qua gateway, webhook và job đồng bộ theo lịch; tôi làm cả phần nối
- 📐 **Làm việc theo đặc tả** — bám SRS/FR, chốt lại với BA khi đặc tả có lỗ, và ghi rõ quyết định vào commit
- 🔍 **Review nhiều vòng** — tôi coi finding từ code review là một phần của công việc, không phải việc phát sinh

---

### Mảng nghiệp vụ đã làm

| Mảng | Nội dung |
|---|---|
| **Thu cũ đổi mới** | Chương trình thu cũ, phiếu định giá, tiêu chí phân loại máy & giá thu cuối, cập nhật giá hàng loạt, vòng đời phiếu và log hành vi nhân viên, thông báo cho khách, đồng bộ sang app hội viên |
| **Bán lẻ & Đơn hàng** | Đơn hàng, hóa đơn bán lẻ/bán buôn, đơn đặt trước, đổi trạng thái hàng loạt, hoàn tiền & đối soát còn thừa/còn thiếu, import đơn bằng Excel |
| **Tồn kho** | Quản lý IMEI và số khung/số máy/serial, nhập xuất chuyển kho, kiểm kê, định mức tồn tối thiểu kèm cảnh báo, đồng bộ tồn |
| **Bảo hành & Sửa chữa** | Vòng đời phiếu sửa chữa, kho riêng cho thiết bị khách gửi, phiếu liên cửa hàng, đối soát toàn vẹn tồn kho |
| **Bảo hiểm vật chất** | Biểu phí theo khu vực có vòng đời phiên bản, nhóm tính phí dạng ma trận, cơ chế đính chính truy vết được, báo cáo đối chiếu, cấu hình hạch toán |
| **Quản lý tài sản** | Cấp phát / thu hồi / điều chuyển có duyệt nhiều cấp, bảo trì, kiểm kê bằng QR, thanh lý, khấu hao, đề xuất mua lại |
| **Khuyến mại** | Chương trình voucher & gom nhóm voucher, coupon, bộ phụ kiện tặng kèm, sao chép và khóa/mở chương trình, kiểm tra hiệu lực tại điểm bán |
| **Thu chi & Kế toán** | Phiếu yêu cầu duyệt chi, thu chi tiền mặt, công nợ thẻ tín dụng, quẹt thẻ, đồng bộ hệ thống tài khoản kế toán, trả góp nhiều kỳ hạn |
| **Phân quyền** | Xác thực, phân quyền theo vai trò, CRUD quyền, quan hệ người dùng–cửa hàng, gác quyền theo màn hình và theo trường dữ liệu |
| **Tích hợp** | Cổng API cho website và sàn thương mại điện tử (nhận webhook đơn hàng), đồng bộ dữ liệu bán hàng & tồn kho sang hệ thống nhà phân phối theo lịch, đồng bộ nội dung từ CMS, API tra cứu khách hàng cho hệ CRM/chatbot, kích hoạt gói dịch vụ số của đối tác |
| **Hội viên & Affiliate** | Hạng thành viên tại thời điểm mua, lịch sử giao dịch trên mobile app, quản lý affiliate và sản phẩm affiliate |
| **CSKH & Vận hành** | Trạng thái cuộc gọi CSKH, phân quyền xem lý do huỷ đơn, thông báo vận hành qua chat nội bộ, xuất Excel theo bộ lọc trên gần như mọi module |
| **In ấn chứng từ** | Mẫu bill K80/A4/A6, tem IMEI, in hàng loạt, mẫu riêng theo thương hiệu cửa hàng |

---

### Một số việc tôi tự hào

**Module bảo hiểm vật chất** — Thiết kế trọn vòng đời biểu phí (Nháp → Chờ hiệu lực → Đang áp dụng) với ràng buộc không cho hai bản chồng nhau cùng khu vực, cơ chế **đính chính** cho phép sửa số đã chốt mà vẫn giữ nguyên vết bản gốc, và báo cáo đối chiếu giữa số khai và số thực thu.

**Quản lý tài sản** — Triển khai qua nhiều đợt từ CRUD cơ bản đến kiểm kê bằng QR trên mobile. Trong quá trình làm, phát hiện và sửa lỗi tính **nguyên giá theo lô bị thiếu 15–25 lần** — lỗi đã âm thầm tồn tại qua nhiều đợt trước.

**Thu cũ đổi mới** — Mảng tôi làm lâu nhất và sâu nhất: từ tiêu chí phân loại máy, giá thu cuối lấy theo phiếu nhập kho thực tế, tới ghi log hành vi nhân viên để truy được ai định giá thế nào, và đẩy thông báo phiếu thu cũ về cho khách.

**Cổng tích hợp** — Nhận webhook đơn hàng từ sàn thương mại điện tử, tách dòng sản phẩm IMEI cho đơn từ website, và quản lý trạng thái đồng bộ CMS kèm cronjob retry cho các lần đồng bộ lỗi.

**Kho sửa chữa** — Tách kho riêng cho thiết bị khách mang từ ngoài vào, nối vào vòng đời phiếu sửa chữa, kèm job đối soát toàn vẹn tồn kho có phân mức độ nghiêm trọng để vận hành biết cái nào cần xử lý trước.

**Độ đúng của tồn kho** — Truy và sửa nhiều lỗi lệch tồn do ghi đồng thời: thêm transaction đúng chỗ, chặn xung đột cập nhật, xử lý `lock wait timeout` và cạn connection pool.

---

### Công cụ

```
Backend    NestJS · TypeORM · Express · Sequelize · BullMQ · node-cron · JWT · Swagger
Frontend   React · Next.js · Vue · TanStack Query · Redux Toolkit · Zustand · Ant Design · Vuetify · Tailwind
Dữ liệu    MySQL · PostgreSQL · Redis
Khác       ExcelJS (xuất báo cáo) · webhook & job đồng bộ · tích hợp chat nội bộ · GitLab CI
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
