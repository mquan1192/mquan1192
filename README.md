<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0f766e,50:6b46c1,100:b91c1c&amp;height=190&amp;section=header&amp;text=Nguyen%20Minh%20Quan&amp;fontSize=44&amp;fontColor=ffffff&amp;fontAlignY=36&amp;desc=Rust%20%C2%B7%20Homelab%20%C2%B7%20AI%20%C2%B7%20Claude%20Code&amp;descSize=18&amp;descAlignY=56&amp;animation=fadeIn" width="100%" alt="Nguyen Minh Quan · Rust, homelab, AI, Claude Code" />

<img src="https://readme-typing-svg.demolab.com?font=Be+Vietnam+Pro&amp;weight=600&amp;size=22&amp;pause=1200&amp;color=6B46C1&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=QHome%3A+trang+ch%E1%BB%A7+c%E1%BA%A3+nh%C3%A0%2C+ch%E1%BA%A1y+tr%C3%AAn+m%C3%A1y+%E1%BB%9F+nh%C3%A0;QLaw%3A+tra+t%E1%BB%9Bi+%C4%91%C3%BAng+%C4%91i%E1%BB%81u+lu%E1%BA%ADt;QMystic%3A+T%E1%BB%AD+Vi%2C+l%E1%BB%8Bch%2C+phong+th%E1%BB%A7y+theo+c%E1%BB%95+th%C6%B0;QHealth%3A+s%E1%BB%95+tay+s%E1%BB%A9c+kh%E1%BB%8Fe+c%C3%B3+ngu%E1%BB%93n;Q+Kit%3A+66+skill+cho+Claude+Code" alt="QHome, QLaw, QMystic, QHealth, Q Kit" />

Tự dựng homelab, viết web tra cứu cho người Việt và công cụ cho Claude Code

**🌐 Đang chạy** &nbsp;
[![QHome](https://img.shields.io/badge/QHome-qhome.cloud-0f766e?style=flat-square)](https://qhome.cloud/)
[![QLaw](https://img.shields.io/badge/QLaw-qlaw.qhome.cloud-b91c1c?style=flat-square)](https://qlaw.qhome.cloud/)
[![QMystic](https://img.shields.io/badge/QMystic-qmystic.qhome.cloud-b8892b?style=flat-square)](https://qmystic.qhome.cloud/)
[![QHealth](https://img.shields.io/badge/QHealth-qhealth.qhome.cloud-15803d?style=flat-square)](https://qhealth.qhome.cloud/)
[![Q Stock](https://img.shields.io/badge/Q_Stock-cần_mã-0e7490?style=flat-square)](https://qstock.qhome.cloud/)
[![Q Task](https://img.shields.io/badge/Q_Task-wd.qhome.cloud-4d7c0f?style=flat-square)](https://wd.qhome.cloud/)

**📦 Mã nguồn mở** &nbsp;
[![qdash](https://img.shields.io/github/v/release/mquan1192/qdash?style=flat-square&label=qdash&color=0f766e&logo=github)](https://github.com/mquan1192/qdash)
[![luat-Vietnam](https://img.shields.io/github/v/release/mquan1192/luat-Vietnam?style=flat-square&label=luat-Vietnam&color=b91c1c&logo=github)](https://github.com/mquan1192/luat-Vietnam)
[![khao-huyen-kinh](https://img.shields.io/github/v/release/mquan1192/khao-huyen-kinh?style=flat-square&label=khao-huyen-kinh&color=b8892b&logo=github)](https://github.com/mquan1192/khao-huyen-kinh)
[![ai-skills](https://img.shields.io/github/v/release/mquan1192/ai-skills?style=flat-square&label=ai-skills&color=6b46c1&logo=github)](https://github.com/mquan1192/ai-skills)

</div>

## 🏠 QHome: trang chủ của cả nhà

[qhome.cloud](https://qhome.cloud/) · [repo qdash](https://github.com/mquan1192/qdash) · Rust · Apache 2.0

Một trang để cả nhà xem giờ, lịch âm, thời tiết, tỷ giá, giá vàng, tin tức và mở mọi ứng dụng. Bản mới viết lại bằng Rust, đóng gói thành một file chạy, có tiếng Việt và tiếng Anh. Các dịch vụ (mật khẩu, tệp, ảnh, nhạc, phim và những web bên dưới) tự host trên máy chủ ở nhà.

<p align="center">
  <img src="assets/qdash-demo.webp" width="24%" alt="Ảnh động: mở trang QHome trên điện thoại rồi vuốt xuống" />
  <img src="assets/qdash-sang.webp" width="36%" alt="QHome giao diện sáng" />
  <img src="assets/qdash-toi.webp" width="36%" alt="QHome giao diện tối" />
</p>

- Máy chủ dựng sẵn HTML, tác vụ nền lấy dữ liệu nên người xem không phải chờ nguồn ngoài.
- File chạy 9,2 MB, RAM khoảng 10 MB (máy CI, bản 1.1.2).
- Âm lịch tự viết từ công thức thiên văn của Jean Meeus.
- Hiệu ứng chỉ chạy khi có việc: đứng yên 10 giây thì không vẽ khung hình nào.

## ⚖️ QLaw: tra cứu pháp luật Việt Nam

[qlaw.qhome.cloud](https://qlaw.qhome.cloud/) · [repo](https://github.com/mquan1192/luat-Vietnam) · Rust · Apache 2.0

Công khai, không cần đăng nhập. Gõ có dấu hay không dấu, viết tắt hoặc nói kiểu đời thường đều tìm được, và mở thẳng tới điều, khoản cần đọc. Mỗi văn bản có Phiếu nguồn để đối chiếu bản gốc. Bản v0.1.10 có **27.568 văn bản, 383.903 điều**, dữ liệu đến 20/12/2026.

<p align="center">
  <img src="assets/qlaw-demo.webp" width="24%" alt="Ảnh động: hỏi nghỉ thai sản được mấy tháng, AI chọn 3 điều, mở tới đúng điều" />
  <img src="assets/qlaw-trang-chu.webp" width="36%" alt="QLaw: trang tổng quan" />
  <img src="assets/qlaw-tim-kiem.webp" width="36%" alt="QLaw: kết quả tìm kiếm" />
</p>

| Kỹ thuật | Kết quả đo được (bộ câu mẫu, máy thử 4 nhân) |
|---|---|
| So nghĩa câu hỏi với từng điều bằng mô hình nhỏ chạy CPU, trộn với tìm theo từ | Văn bản đúng nằm trong 3 kết quả đầu ở 99/115 câu; chỉ tìm theo từ thì 80/115 |
| Khôi phục dấu theo thống kê cặp âm tiết của chính kho | Điều đúng trong 3 điều đầu ở 58/111 câu không dấu; không thêm dấu thì 7/111 |
| Mô hình lớn đọc khoảng 30 điều rồi chọn 3, máy đông thì dùng mô hình nhỏ | Có điều đúng ở 87/115 câu; chỉ dùng mô hình nhỏ thì 73/115 |

## ☯️ QMystic: Khảo Huyền Kinh

[qmystic.qhome.cloud](https://qmystic.qhome.cloud/) · [repo](https://github.com/mquan1192/khao-huyen-kinh) · Rust · Apache 2.0

Tử Vi, Bát Tự, lịch âm, chọn ngày cho 93 việc, phong thủy và văn khấn cho người Việt. Mỗi phép tính lấy từ nguyên văn cổ thư và ghi rõ sách nào, quyển nào.

<p align="center">
  <img src="assets/qmystic-demo.webp" width="24%" alt="Ảnh động: lập lá số Tử Vi rồi chạm cung Mệnh" />
  <img src="assets/qmystic-la-so.webp" width="36%" alt="QMystic: lá số Tử Vi" />
  <img src="assets/qmystic-phong-thuy.webp" width="36%" alt="QMystic: phong thủy, la bàn 24 sơn" />
</p>

- Đã đọc **125/161 bộ cổ thư** (89 bộ đọc hết).
- **62.381 câu trích nguyên văn**, 99,83% khớp từng chữ với bản gốc (chưa tính 34 bộ đọc tay).
- 61 điểm tính đã đối chiếu nhiều sách; chỗ sách chép khác nhau thì theo đa số, lệch nhiều thì ghi lý do.
- Viết lại từ Python sang Rust, so từng ca với bản cũ: một lá số Tử Vi từ 92,3 ms xuống 3,1 ms.

## 🩺 QHealth: sổ tay sức khỏe gia đình

[qhealth.qhome.cloud](https://qhealth.qhome.cloud/) · tiếng Việt, Anh, Nhật

Ăn gì, uống gì, khám gì ở mỗi độ tuổi; chất dinh dưỡng, thực phẩm, thuốc và thực phẩm chức năng. Nội dung ghi nguồn từ Bộ Y tế, Viện Dinh dưỡng và WHO.

<p align="center">
  <img src="assets/qhealth-1.jpg" width="49%" alt="QHealth: trang chủ giao diện sáng" />
  <img src="assets/qhealth-2.jpg" width="49%" alt="QHealth: trang chủ giao diện tối" />
</p>

## 📈 Q Stock: dự báo chứng khoán

[qstock.qhome.cloud](https://qstock.qhome.cloud/) · cần mã

Dự báo khoảng giá đóng cửa 10 phiên tới của VN-Index và 6 mã cổ phiếu, mô hình học máy chạy ở nhà.

## ✅ Q Task và 🏢 Q Platform

<table>
<tr><th width="190">Dự án</th><th>Mô tả, tính năng và ảnh chụp</th></tr>

<tr>
<td valign="top"><b>✅ Q Task</b><br><a href="https://wd.qhome.cloud/">wd.qhome.cloud</a><br><sub>Next.js · PostgreSQL</sub></td>
<td valign="top">Không gian riêng của gia đình: sự kiện, công việc, ngân sách và tài liệu.<ul>
<li><b>Việc, nhà cung cấp, thanh toán</b> quản lý chung một chỗ; thao tác hàng loạt</li>
<li><b>Nhập việc từ mẫu do AI tạo</b> hoặc file JSON, xem trước rồi mới lưu, hoàn tác được</li>
<li><b>Làm việc nhóm:</b> bình luận, thông báo, phân quyền Owner, Editor, Viewer</li>
<li><b>Đăng nhập Google</b>, có hướng dẫn và tour cho người mới</li>
<li>Mỗi bản phát hành qua kiểm tự động, review độc lập, sao lưu trước và có đường quay lại</li>
</ul>
<img src="assets/qtask-1.jpg" width="49%" alt="Q Task: trang đăng nhập"></td>
</tr>

<tr>
<td valign="top"><b>🏢 Q Platform</b><br><i>Private</i><br><sub>Astro · React · PostgreSQL</sub></td>
<td valign="top">Nền tảng vận hành kinh doanh theo module cho cửa hàng, dịch vụ nhỏ ở Việt Nam. Ảnh từ bản demo, dữ liệu mẫu.<ul>
<li><b>Trang công khai</b> cho doanh nghiệp: dịch vụ, bảng giá, thư viện, hỏi đáp, nhận yêu cầu báo giá; sáng và tối</li>
<li><b>Trang quản trị:</b> dashboard, yêu cầu khách, trang và menu, thư viện ảnh, nhân sự, phân quyền, nhật ký</li>
<li><b>Hướng tới:</b> báo giá, đơn hàng, thanh toán, đặt cọc, hoàn tiền; POS cho quán cà phê và cửa hàng</li>
</ul>
<img src="assets/qp-1.jpg" width="32%" alt="Q Platform: trang công khai, chế độ sáng"> <img src="assets/qp-3.jpg" width="32%" alt="Q Platform: trang công khai, chế độ tối"> <img src="assets/qp-2.jpg" width="32%" alt="Q Platform: dashboard quản trị"></td>
</tr>
</table>

## 🧰 Q Kit: skill cho Claude Code

[repo](https://github.com/mquan1192/ai-skills) · Rust · Apache 2.0 · Windows và Linux

**13 gói, 66 skill** để tra tri thức dự án kèm nguồn, viết code, viết và dịch Việt – Anh – Nhật, vẽ sơ đồ, soát trước khi gửi.

<p align="center"><img src="assets/qkit-hero.jpg" width="88%" alt="Q Kit: lệnh mẫu và thẻ các gói" /></p>

- Một router viết bằng Rust nhắc đúng lệnh khi việc khớp skill, khoảng 13,5 ms mỗi câu nhắc (một máy Linux).
- 372 quy tắc code cho 12 ngôn ngữ, riêng Rust 93, mỗi quy tắc có mã và nguồn.
- Bản dịch được máy so lại số, ngày, mã với bản gốc.

## 🛠️ Công cụ

**Ngôn ngữ**<br>
<img src="https://skillicons.dev/icons?i=rust,ts,js,py,go,java,cs,bash,powershell,md&perline=15" height="34" alt="Rust, TypeScript, JavaScript, Python, Go, Java, C#, Bash, PowerShell, Markdown" />

**Giao diện web**<br>
<img src="https://skillicons.dev/icons?i=html,css,react,nextjs,astro,vite,tailwind&perline=15" height="34" alt="HTML, CSS, React, Next.js, Astro, Vite, Tailwind CSS" />
<img src="https://img.shields.io/badge/TanStack_Router-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Router" /> <img src="https://img.shields.io/badge/Tiptap-1a1a1a?style=flat-square" alt="Tiptap" /> <img src="https://img.shields.io/badge/next--intl-000000?style=flat-square" alt="next-intl" /> <img src="https://img.shields.io/badge/Lucide-F56565?style=flat-square&logo=lucide&logoColor=white" alt="Lucide" /> <img src="https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=greensock&logoColor=black" alt="GSAP" />

**Máy chủ và dữ liệu**<br>
<img src="https://skillicons.dev/icons?i=nodejs,prisma,postgres,sqlite&perline=15" height="34" alt="Node.js, Prisma, PostgreSQL, SQLite" />
<img src="https://img.shields.io/badge/Axum-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Axum" /> <img src="https://img.shields.io/badge/Tantivy_(tìm_kiếm)-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Tantivy" /> <img src="https://img.shields.io/badge/Tokio-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Tokio" /> <img src="https://img.shields.io/badge/Better_Auth-000000?style=flat-square" alt="Better Auth" /> <img src="https://img.shields.io/badge/Cerbos-2E3B4E?style=flat-square" alt="Cerbos" /> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" /> <img src="https://img.shields.io/badge/sharp-99CC00?style=flat-square&logo=sharp&logoColor=white" alt="sharp" />

**Hạ tầng và vận hành**<br>
<img src="https://skillicons.dev/icons?i=linux,debian,docker,nginx,cloudflare,git,github,githubactions&perline=15" height="34" alt="Linux, Debian, Docker, Nginx, Cloudflare, Git, GitHub, GitHub Actions" />
<img src="https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox VE" /> <img src="https://img.shields.io/badge/LXC-333333?style=flat-square&logo=linuxcontainers&logoColor=white" alt="LXC" /> <img src="https://img.shields.io/badge/ZFS-2A667F?style=flat-square&logo=openzfs&logoColor=white" alt="ZFS" /> <img src="https://img.shields.io/badge/MikroTik-293239?style=flat-square&logo=mikrotik&logoColor=white" alt="MikroTik" /> <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard" /> <img src="https://img.shields.io/badge/AdGuard-68BC71?style=flat-square&logo=adguard&logoColor=white" alt="AdGuard" /> <img src="https://img.shields.io/badge/Nginx_Proxy_Manager-F15833?style=flat-square&logo=nginxproxymanager&logoColor=white" alt="Nginx Proxy Manager" /> <img src="https://img.shields.io/badge/Cloudflare_Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Tunnel" /> <img src="https://img.shields.io/badge/systemd-201A26?style=flat-square&logo=systemd&logoColor=white" alt="systemd" />

**Dịch vụ tự host**<br>
<img src="https://img.shields.io/badge/Vaultwarden-175DDC?style=flat-square&logo=vaultwarden&logoColor=white" alt="Vaultwarden" /> <img src="https://img.shields.io/badge/Immich-4250AF?style=flat-square&logo=immich&logoColor=white" alt="Immich" /> <img src="https://img.shields.io/badge/Jellyfin-00A4DC?style=flat-square&logo=jellyfin&logoColor=white" alt="Jellyfin" /> <img src="https://img.shields.io/badge/Navidrome-0084FF?style=flat-square" alt="Navidrome" /> <img src="https://img.shields.io/badge/SFTPGo-c2410c?style=flat-square" alt="SFTPGo" />

**AI và kiểm thử**<br>
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" /> <img src="https://img.shields.io/badge/Codex-000000?style=flat-square&logo=openai&logoColor=white" alt="Codex" /> <img src="https://img.shields.io/badge/ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white" alt="ChatGPT" /> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" /> <img src="https://img.shields.io/badge/axe--core-663399?style=flat-square" alt="axe-core" /> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint" />

## 📊 Hoạt động

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=mquan1192&locale=vi&hide_border=true&theme=transparent" height="165" alt="Chuỗi ngày đóng góp" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mquan1192/mquan1192/output/pacman-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mquan1192/mquan1192/output/pacman-contribution-graph.svg" />
  <img src="https://raw.githubusercontent.com/mquan1192/mquan1192/output/pacman-contribution-graph.svg" alt="Pac-Man ăn lịch đóng góp" />
</picture>

## 📫 Liên hệ

<a href="mailto:mquan1192@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://github.com/mquan1192"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a> <a href="https://qhome.cloud/"><img src="https://img.shields.io/badge/Website-qhome.cloud-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Website qhome.cloud" /></a> <a href="https://qlaw.qhome.cloud/"><img src="https://img.shields.io/badge/QLaw-b91c1c?style=flat-square" alt="QLaw" /></a> <a href="https://qmystic.qhome.cloud/"><img src="https://img.shields.io/badge/QMystic-b8892b?style=flat-square" alt="QMystic" /></a>

Có góp ý về QHome, QLaw, QMystic hay Q Kit, mở issue ngay trong repo đó.
