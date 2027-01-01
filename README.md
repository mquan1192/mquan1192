<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0f766e,50:6b46c1,100:b91c1c&amp;height=190&amp;section=header&amp;text=Nguyen%20Minh%20Quan&amp;fontSize=44&amp;fontColor=ffffff&amp;fontAlignY=36&amp;desc=Rust%20%C2%B7%20Homelab%20%C2%B7%20AI%20%C2%B7%20Claude%20Code&amp;descSize=18&amp;descAlignY=56&amp;animation=fadeIn" width="100%" alt="Nguyen Minh Quan · Rust, homelab, AI, Claude Code" />

<img src="https://readme-typing-svg.demolab.com?font=Be+Vietnam+Pro&amp;weight=600&amp;size=22&amp;pause=1200&amp;color=6B46C1&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=QHome%3A+trang+ch%E1%BB%A7+c%E1%BA%A3+nh%C3%A0%2C+ch%E1%BA%A1y+tr%C3%AAn+m%C3%A1y+%E1%BB%9F+nh%C3%A0;QLaw%3A+tra+t%E1%BB%9Bi+%C4%91%C3%BAng+%C4%91i%E1%BB%81u+lu%E1%BA%ADt;QMystic%3A+T%E1%BB%AD+Vi%2C+l%E1%BB%8Bch%2C+phong+th%E1%BB%A7y+theo+c%E1%BB%95+th%C6%B0;QHealth%3A+s%E1%BB%95+tay+s%E1%BB%A9c+kh%E1%BB%8Fe+c%C3%B3+ngu%E1%BB%93n;QKit%3A+72+skill+cho+Claude+Code" alt="QHome, QLaw, QMystic, QHealth, QKit" />

Tự dựng homelab, viết web tra cứu cho người Việt và công cụ cho Claude Code

**🌐 Đang chạy** &nbsp;
[![QHome](https://img.shields.io/badge/QHome-qhome.cloud-0f766e?style=flat-square)](https://qhome.cloud/)
[![QLaw](https://img.shields.io/badge/QLaw-law.qhome.cloud-b91c1c?style=flat-square)](https://law.qhome.cloud/)
[![QMystic](https://img.shields.io/badge/QMystic-mystic.qhome.cloud-b8892b?style=flat-square)](https://mystic.qhome.cloud/)
[![QHealth](https://img.shields.io/badge/QHealth-health.qhome.cloud-15803d?style=flat-square)](https://health.qhome.cloud/)
[![QStock](https://img.shields.io/badge/QStock-cần_đăng_nhập-0e7490?style=flat-square)](https://stock.qhome.cloud/)
[![QTask](https://img.shields.io/badge/QTask-wd.qhome.cloud-4d7c0f?style=flat-square)](https://wd.qhome.cloud/)

**📦 Mã nguồn mở** &nbsp;
[![qdash](https://img.shields.io/github/v/release/mquan1192/qdash?style=flat-square&label=qdash&color=0f766e&logo=github)](https://github.com/mquan1192/qdash)
[![luat-Vietnam](https://img.shields.io/github/v/release/mquan1192/luat-Vietnam?style=flat-square&label=luat-Vietnam&color=b91c1c&logo=github)](https://github.com/mquan1192/luat-Vietnam)
[![khao-huyen-kinh](https://img.shields.io/github/v/release/mquan1192/khao-huyen-kinh?style=flat-square&label=khao-huyen-kinh&color=b8892b&logo=github)](https://github.com/mquan1192/khao-huyen-kinh)
[![ai-skills](https://img.shields.io/github/v/release/mquan1192/ai-skills?style=flat-square&label=ai-skills&color=6b46c1&logo=github)](https://github.com/mquan1192/ai-skills)

</div>

## 🚀 Dự án

<table>
<tr><th width="190">Dự án</th><th>Mô tả, tính năng và ảnh chụp</th></tr>

<tr>
<td valign="top"><img src="assets/logo/qhome.svg" width="56" alt="Logo QHome"><br><b>QHome</b><br><a href="https://qhome.cloud/">mở web</a> · <a href="https://github.com/mquan1192/qdash">repo</a><br><sub>Rust · Apache 2.0</sub></td>
<td valign="top">Một trang để cả nhà xem giờ, lịch âm, thời tiết, tỷ giá, giá vàng, tin tức và mở mọi ứng dụng. Các dịch vụ (mật khẩu, tệp, ảnh, nhạc, phim và những web bên dưới) tự host trên máy chủ ở nhà.<ul>
<li>Viết lại bằng Rust, một file chạy 13,3 MB, RAM khoảng 12 MB (máy CI, bản 1.9.0, đăng nhập tắt)</li>
<li>Máy chủ dựng sẵn HTML, người xem không phải chờ nguồn ngoài</li>
<li>Âm lịch tự viết từ công thức thiên văn của Jean Meeus</li>
<li>Tiếng Việt và tiếng Anh, giao diện sáng và tối</li>
</ul>
<img src="assets/qdash-sang.webp" width="49%" alt="QHome giao diện sáng"> <img src="assets/qdash-toi.webp" width="49%" alt="QHome giao diện tối"></td>
</tr>

<tr>
<td valign="top"><img src="assets/logo/qlaw.svg" width="56" alt="Logo QLaw"><br><b>QLaw</b><br><a href="https://law.qhome.cloud/">mở web</a> · <a href="https://github.com/mquan1192/luat-Vietnam">repo</a><br><sub>Rust · Apache 2.0</sub></td>
<td valign="top">Tra cứu văn bản pháp luật Việt Nam, công khai, không cần đăng nhập.<ul>
<li>Bản v0.1.23: <b>27.355 văn bản, 387.157 điều</b></li>
<li>Gõ có dấu hay không dấu, viết tắt, nói kiểu đời thường; mở thẳng tới điều, khoản</li>
<li>So nghĩa bằng mô hình nhỏ chạy CPU: văn bản đúng nằm trong 3 kết quả đầu ở 108/115 câu mẫu (chỉ tìm theo từ: 83/115)</li>
<li>Mô hình lớn chọn 3 điều hợp nhất: có điều đúng ở 104/115 câu</li>
<li>Mỗi văn bản có Phiếu nguồn để đối chiếu bản gốc</li>
</ul>
<img src="assets/qlaw-trang-chu.webp" width="32%" alt="QLaw: trang chủ"> <img src="assets/qlaw-tim-kiem.webp" width="32%" alt="QLaw: kết quả tìm kiếm"> <img src="assets/qlaw-van-ban.webp" width="32%" alt="QLaw: trang văn bản"></td>
</tr>

<tr>
<td valign="top"><img src="assets/logo/qmystic.svg" width="56" alt="Logo QMystic"><br><b>QMystic</b><br><a href="https://mystic.qhome.cloud/">mở web</a> · <a href="https://github.com/mquan1192/khao-huyen-kinh">repo</a><br><sub>Khảo Huyền Kinh · Rust · Apache 2.0</sub></td>
<td valign="top">Lịch âm, Tử Vi, Bát Tự, chọn ngày, phong thủy và văn khấn cho người Việt. Mỗi phép tính lấy từ nguyên văn cổ thư, ghi rõ sách nào, quyển nào.<ul>
<li><b>Đã đọc 131/167 bộ cổ thư</b> (95 bộ đọc hết)</li>
<li><b>62.381 câu trích nguyên văn</b>, 99,83% khớp từng chữ (chưa tính 40 bộ đọc tay); 62 điểm tính đã đối chiếu nhiều sách</li>
<li>Chọn ngày cho 93 việc; la bàn 24 sơn, Bát Trạch, Huyền Không, Thước Lỗ Ban</li>
<li>Viết lại từ Python sang Rust: một lá số Tử Vi từ 92,3 ms xuống 3,1 ms</li>
</ul>
<img src="assets/qmystic-trang-chu.webp" width="32%" alt="QMystic: trang chủ"> <img src="assets/qmystic-la-so.webp" width="32%" alt="QMystic: lá số Tử Vi"> <img src="assets/qmystic-phong-thuy.webp" width="32%" alt="QMystic: phong thủy"></td>
</tr>

<tr>
<td valign="top"><img src="assets/logo/qhealth.svg" width="56" alt="Logo QHealth"><br><b>QHealth</b><br><a href="https://health.qhome.cloud/">mở web</a><br><a href="https://github.com/mquan1192/qhealth">repo</a><br><sub>Rust · Apache 2.0</sub></td>
<td valign="top">Sổ tay sức khỏe gia đình: ăn gì, uống gì, khám gì ở mỗi độ tuổi.<ul>
<li>38 chất dinh dưỡng, 239 thực phẩm; thuốc và thực phẩm chức năng</li>
<li><b>667 công thức nấu ăn</b> từng bước, có ảnh thật</li>
<li>484 nguồn, ưu tiên Bộ Y tế, Viện Dinh dưỡng và WHO</li>
<li>Hỏi như nói chuyện; đăng nhập QHome để lưu món yêu thích; đơn thuốc mã hóa, chỉ tài khoản được bật quyền xem được</li>
</ul>
<img src="assets/qhealth-1.jpg" width="49%" alt="QHealth giao diện sáng"> <img src="assets/qhealth-2.jpg" width="49%" alt="QHealth giao diện tối"></td>
</tr>

<tr>
<td valign="top"><img src="assets/logo/qstock.svg" width="56" alt="Logo QStock"><br><b>QStock</b><br><a href="https://stock.qhome.cloud/">mở web</a><br><sub>cần đăng nhập</sub></td>
<td valign="top">Dự báo khoảng giá đóng cửa các phiên tới, kèm xác suất tăng, ngang, giảm.<ul>
<li>VN-Index và 6 mã cổ phiếu</li>
<li>Mô hình học máy chạy trên máy ở nhà</li>
</ul>
<img src="assets/ck-1.jpg" width="49%" alt="QStock: báo cáo trước phiên"> <img src="assets/ck-2.jpg" width="49%" alt="QStock: biểu đồ giá và vùng dự báo"></td>
</tr>

<td valign="top"><img src="assets/logo/qtask.svg" width="56" alt="Logo QTask"><br><b>QTask</b><br><a href="https://wd.qhome.cloud/">wd.qhome.cloud</a><br><sub>Next.js · PostgreSQL</sub></td>
<td valign="top">Không gian riêng của gia đình: sự kiện, công việc, ngân sách và tài liệu.<ul>
<li><b>Việc, nhà cung cấp, thanh toán</b> quản lý chung một chỗ; thao tác hàng loạt</li>
<li><b>Nhập việc từ mẫu do AI tạo</b> hoặc file JSON, xem trước rồi mới lưu, hoàn tác được</li>
<li><b>Làm việc nhóm:</b> bình luận, thông báo, phân quyền Owner, Editor, Viewer</li>
<li><b>Đăng nhập Google</b>, có hướng dẫn và tour cho người mới</li>
<li>Mỗi bản phát hành qua kiểm tự động, review độc lập, sao lưu trước và có đường quay lại</li>
</ul>
<img src="assets/qtask-1.jpg" width="49%" alt="QTask: trang đăng nhập"></td>
</tr>

<tr>
<td valign="top"><img src="assets/logo/qplatform.svg" width="56" alt="Logo QPlatform"><br><b>QPlatform</b><br><i>Private</i><br><sub>Astro · React · PostgreSQL</sub></td>
<td valign="top">Nền tảng vận hành kinh doanh theo module cho cửa hàng, dịch vụ nhỏ ở Việt Nam. Ảnh từ bản demo, dữ liệu mẫu.<ul>
<li><b>Trang công khai</b> cho doanh nghiệp: dịch vụ, bảng giá, thư viện, hỏi đáp, nhận yêu cầu báo giá; sáng và tối</li>
<li><b>Trang quản trị:</b> dashboard, yêu cầu khách, trang và menu, thư viện ảnh, nhân sự, phân quyền, nhật ký</li>
<li><b>Hướng tới:</b> báo giá, đơn hàng, thanh toán, đặt cọc, hoàn tiền; POS cho quán cà phê và cửa hàng</li>
</ul>
<img src="assets/qp-1.jpg" width="32%" alt="QPlatform: trang công khai, chế độ sáng"> <img src="assets/qp-3.jpg" width="32%" alt="QPlatform: trang công khai, chế độ tối"> <img src="assets/qp-2.jpg" width="32%" alt="QPlatform: dashboard quản trị"></td>
</tr>

<tr>
<td valign="top"><img src="assets/logo/qkit.svg" width="56" alt="Logo QKit"><br><b>QKit</b><br><a href="https://github.com/mquan1192/ai-skills">repo</a><br><sub>Rust · Apache 2.0 · Windows, Linux</sub></td>
<td valign="top">Bộ skill mã nguồn mở cho Claude Code: <b>13 gói, 72 skill</b>.<ul>
<li>Tra tri thức dự án kèm nguồn, viết code, viết và dịch Việt – Anh – Nhật, vẽ sơ đồ, soát trước khi gửi</li>
<li>Router viết bằng Rust nhắc đúng lệnh, khoảng 13,5 ms mỗi câu (một máy Linux)</li>
<li>472 quy tắc code cho 15 ngôn ngữ, riêng Rust 107</li>
<li>Bản dịch được máy so lại số, ngày, mã với bản gốc</li>
</ul>
<img src="assets/qkit-hero.jpg" width="98%" alt="QKit: lệnh mẫu và thẻ các gói"></td>
</tr>
</table>

<sub>Ảnh QHome, QLaw, QMystic và QHealth chụp từ mã mới nhất, dữ liệu mẫu hoặc dữ liệu công khai.</sub>

## 🛠️ Công cụ

**Ngôn ngữ**<br>
<img src="https://skillicons.dev/icons?i=rust,ts,js,py,go,java,cs,bash,powershell,md&perline=15" height="34" alt="Rust, TypeScript, JavaScript, Python, Go, Java, C#, Bash, PowerShell, Markdown" />

**Giao diện web**<br>
<img src="https://skillicons.dev/icons?i=html,css,react,nextjs,astro,vite,tailwind&perline=15" height="34" alt="HTML, CSS, React, Next.js, Astro, Vite, Tailwind CSS" />
<img src="https://img.shields.io/badge/TanStack_Router-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Router" /> <img src="https://img.shields.io/badge/Tiptap-1a1a1a?style=flat-square" alt="Tiptap" /> <img src="https://img.shields.io/badge/next--intl-000000?style=flat-square" alt="next-intl" /> <img src="https://img.shields.io/badge/Lucide-F56565?style=flat-square&logo=lucide&logoColor=white" alt="Lucide" /> <img src="https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=greensock&logoColor=black" alt="GSAP" />
<img src="https://img.shields.io/badge/Askama-7a4a1e?style=flat-square" alt="Askama" /> <img src="https://img.shields.io/badge/Brotli-444444?style=flat-square" alt="Brotli" /> <img src="https://img.shields.io/badge/Fluent_%28i18n%29-0060DF?style=flat-square" alt="Fluent (i18n)" />

**Máy chủ và dữ liệu**<br>
<img src="https://skillicons.dev/icons?i=nodejs,prisma,postgres,sqlite&perline=15" height="34" alt="Node.js, Prisma, PostgreSQL, SQLite" />
<img src="https://img.shields.io/badge/Axum-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Axum" /> <img src="https://img.shields.io/badge/Tantivy_(tìm_kiếm)-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Tantivy" /> <img src="https://img.shields.io/badge/Tokio-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Tokio" /> <img src="https://img.shields.io/badge/Better_Auth-000000?style=flat-square" alt="Better Auth" /> <img src="https://img.shields.io/badge/Cerbos-2E3B4E?style=flat-square" alt="Cerbos" /> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" /> <img src="https://img.shields.io/badge/sharp-99CC00?style=flat-square&logo=sharp&logoColor=white" alt="sharp" />
<img src="https://img.shields.io/badge/Hyper-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Hyper" /> <img src="https://img.shields.io/badge/rustls-B7410E?style=flat-square&logo=rust&logoColor=white" alt="rustls" /> <img src="https://img.shields.io/badge/SQLx-B7410E?style=flat-square&logo=rust&logoColor=white" alt="SQLx" /> <img src="https://img.shields.io/badge/SQLite_FTS5-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite FTS5" /> <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" /> <img src="https://img.shields.io/badge/multilingual--e5-6b46c1?style=flat-square" alt="multilingual-e5" /> <img src="https://img.shields.io/badge/Argon2id-333333?style=flat-square" alt="Argon2id" /> <img src="https://img.shields.io/badge/age-333333?style=flat-square" alt="age" />

**Hạ tầng và vận hành**<br>
<img src="https://skillicons.dev/icons?i=linux,debian,docker,nginx,cloudflare,git,github,githubactions&perline=15" height="34" alt="Linux, Debian, Docker, Nginx, Cloudflare, Git, GitHub, GitHub Actions" />
<img src="https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox VE" /> <img src="https://img.shields.io/badge/LXC-333333?style=flat-square&logo=linuxcontainers&logoColor=white" alt="LXC" /> <img src="https://img.shields.io/badge/ZFS-2A667F?style=flat-square&logo=openzfs&logoColor=white" alt="ZFS" /> <img src="https://img.shields.io/badge/MikroTik-293239?style=flat-square&logo=mikrotik&logoColor=white" alt="MikroTik" /> <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard" /> <img src="https://img.shields.io/badge/AdGuard-68BC71?style=flat-square&logo=adguard&logoColor=white" alt="AdGuard" /> <img src="https://img.shields.io/badge/Nginx_Proxy_Manager-F15833?style=flat-square&logo=nginxproxymanager&logoColor=white" alt="Nginx Proxy Manager" /> <img src="https://img.shields.io/badge/Cloudflare_Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Tunnel" /> <img src="https://img.shields.io/badge/systemd-201A26?style=flat-square&logo=systemd&logoColor=white" alt="systemd" />
<img src="https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white" alt="Caddy" /> <img src="https://img.shields.io/badge/Cloudflare_Access-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Access" /> <img src="https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare R2" /> <img src="https://img.shields.io/badge/minisign-333333?style=flat-square" alt="minisign" /> <img src="https://img.shields.io/badge/Artifact_Attestations-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="Artifact Attestations" /> <img src="https://img.shields.io/badge/cargo--deny-8a1c12?style=flat-square&logo=rust&logoColor=white" alt="cargo-deny" />

**Dịch vụ tự host**<br>
<img src="https://img.shields.io/badge/Vaultwarden-175DDC?style=flat-square&logo=vaultwarden&logoColor=white" alt="Vaultwarden" /> <img src="https://img.shields.io/badge/Immich-4250AF?style=flat-square&logo=immich&logoColor=white" alt="Immich" /> <img src="https://img.shields.io/badge/Jellyfin-00A4DC?style=flat-square&logo=jellyfin&logoColor=white" alt="Jellyfin" /> <img src="https://img.shields.io/badge/Navidrome-0084FF?style=flat-square" alt="Navidrome" /> <img src="https://img.shields.io/badge/SFTPGo-c2410c?style=flat-square" alt="SFTPGo" />

**AI và kiểm thử**<br>
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" /> <img src="https://img.shields.io/badge/Codex-000000?style=flat-square&logo=openai&logoColor=white" alt="Codex" /> <img src="https://img.shields.io/badge/ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white" alt="ChatGPT" /> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" /> <img src="https://img.shields.io/badge/axe--core-663399?style=flat-square" alt="axe-core" /> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint" />
<img src="https://img.shields.io/badge/Clippy-8a1c12?style=flat-square&logo=rust&logoColor=white" alt="Clippy" /> <img src="https://img.shields.io/badge/Mermaid-FF3670?style=flat-square&logo=mermaid&logoColor=white" alt="Mermaid" /> <img src="https://img.shields.io/badge/draw.io-F08705?style=flat-square&logo=diagramsdotnet&logoColor=white" alt="draw.io" />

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

<a href="mailto:mquan1192@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://github.com/mquan1192"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a> <a href="https://qhome.cloud/"><img src="https://img.shields.io/badge/Website-qhome.cloud-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Website qhome.cloud" /></a> <a href="https://law.qhome.cloud/"><img src="https://img.shields.io/badge/QLaw-b91c1c?style=flat-square" alt="QLaw" /></a> <a href="https://mystic.qhome.cloud/"><img src="https://img.shields.io/badge/QMystic-b8892b?style=flat-square" alt="QMystic" /></a>

Có góp ý về QHome, QLaw, QMystic hay QKit, mở issue ngay trong repo đó.
