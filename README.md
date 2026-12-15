<div align="center">

# Xin chào, mình là Quân 👋

**NGUYEN MINH QUAN** · tự dựng homelab, viết công cụ cho Claude Code và web tra cứu cho người Việt

[![Luật Việt Nam](https://img.shields.io/badge/Luật_Việt_Nam-qhome.cloud%2Fluat-b91c1c?style=for-the-badge)](https://qhome.cloud/luat/)
[![Q Kit](https://img.shields.io/badge/Q_Kit-Claude_Code_skills-6b46c1?style=for-the-badge)](https://github.com/mquan1192/ai-skills)

</div>

## 🚀 Dự án

<table>
<tr><th>Dự án</th><th>Mô tả và tính năng chính</th></tr>
<tr>
<td width="180" valign="top"><b>🏠 Q Home</b><br><a href="https://qhome.cloud/">qhome.cloud</a><br><br><img src="assets/thumb-qhome.jpg" width="170" alt="Màn hình 🏠 Q Home"></td>
<td valign="top">Homelab tự dựng tại nhà, nơi chạy mọi dự án bên dưới.<ul><li><b>Trang nhà</b> gom mọi app, kèm lịch âm, dự báo mưa, giá vàng, tỷ giá, thị trường</li><li><b>Tự chạy dịch vụ riêng:</b> ảnh (Immich), nhạc (Navidrome), phim (Jellyfin), mật khẩu (Vaultwarden), lưu trữ file (SFTPGo)</li><li><b>Mạng chia 4 vùng</b> cho hạ tầng, gia đình, IoT và khách; VPN WireGuard; chặn quảng cáo bằng AdGuard</li><li><b>Ra Internet qua Cloudflare Tunnel</b>, không mở cổng web nào vào nhà</li><li><b>Sao lưu tự động</b> các máy ảo ra ổ USB riêng hai lần mỗi tuần</li></ul></td>
</tr>
<tr>
<td width="180" valign="top"><b>⚖️ Luật Việt Nam</b><br><a href="https://qhome.cloud/luat/">mở web</a> · <a href="https://github.com/mquan1192/luat-Vietnam">repo</a><br><br><img src="assets/thumb-luat.jpg" width="170" alt="Màn hình ⚖️ Luật Việt Nam"></td>
<td valign="top">Web tra cứu văn bản pháp luật Việt Nam, viết bằng Rust.<ul><li><b>18.206 văn bản:</b> Luật, Nghị định, Nghị quyết, Chỉ thị, Thông tư, Quyết định</li><li><b>Tìm tới từng điều</b>, gom theo văn bản, ưu tiên luật trước</li><li><b>Lọc</b> theo loại văn bản, năm, lĩnh vực và tình trạng hiệu lực</li><li><b>Sơ đồ văn bản</b> và danh sách văn bản liên quan</li><li><b>Sổ ghi:</b> gom các điều cần dùng, xuất Markdown hoặc thành prompt cho AI</li><li>Văn bản rất dài vẫn mở trong khoảng 1 giây</li></ul></td>
</tr>
<tr>
<td width="180" valign="top"><b>✅ Q Task</b><br><a href="https://wd.qhome.cloud/">wd.qhome.cloud</a><br><br><img src="assets/thumb-qtask.jpg" width="170" alt="Màn hình ✅ Q Task"></td>
<td valign="top">Không gian riêng của gia đình: sự kiện, công việc, ngân sách và tài liệu. Next.js, React, Prisma, PostgreSQL.<ul><li><b>Việc, nhà cung cấp, thanh toán</b> quản lý chung một chỗ</li><li><b>Nhập việc từ mẫu do AI tạo</b> hoặc từ file JSON, xem trước rồi mới lưu, hoàn tác được</li><li><b>Thao tác hàng loạt</b> trên nhiều việc, nhiều nhà cung cấp</li><li><b>Làm việc nhóm:</b> bình luận, thông báo, phân quyền Owner, Editor, Viewer</li><li><b>Đăng nhập Google</b>, có hướng dẫn và tour cho người mới</li><li>Mỗi bản phát hành qua kiểm tự động, review độc lập, sao lưu trước và có đường quay lại</li></ul></td>
</tr>
<tr>
<td width="180" valign="top"><b>📈 Q Stock</b><br><a href="https://qhome.cloud/chung-khoan/">mở web</a> (cần mã)</td>
<td valign="top">Bảng theo dõi chứng khoán cá nhân.<ul><li><b>Báo cáo phân tích sau mỗi phiên</b> cho từng mã theo dõi</li><li><b>Biểu đồ</b> từng mã, xem tốt trên điện thoại</li><li>Dữ liệu khóa bằng mã riêng</li></ul></td>
</tr>
<tr>
<td width="180" valign="top"><b>🏢 Q Platform</b><br><i>Private</i></td>
<td valign="top">Nền tảng vận hành kinh doanh theo module, làm cho thị trường Việt Nam.<ul><li><b>Bán hàng:</b> báo giá, đơn hàng, thanh toán, đặt cọc, hoàn tiền</li><li><b>POS</b> cho quán cà phê và cửa hàng bán lẻ</li><li>Đang ở giai đoạn nghiên cứu thị trường và thiết kế kiến trúc</li></ul></td>
</tr>
<tr>
<td width="180" valign="top"><b>🧰 Q Kit</b><br><a href="https://github.com/mquan1192/ai-skills">repo</a></td>
<td valign="top">Bộ skill mã nguồn mở cho Claude Code: 11 gói, 48 skill, giấy phép Apache 2.0.<ul><li><b>q-kb:</b> tra tri thức dự án, trả lời kèm nguồn</li><li><b>q-flow:</b> sửa code theo card, có kiểm, đóng băng, review và phát hành</li><li><b>q-write:</b> viết, sửa, dịch Việt – Anh – Nhật, giữ đúng số liệu</li><li><b>q-design:</b> vẽ sơ đồ, biểu đồ, báo cáo in, thiết kế giao diện web</li><li><b>q-review, q-code:</b> soát code và thiết kế, sửa code theo quy tắc dự án</li></ul></td>
</tr>
<tr>
<td width="180" valign="top"><b>☯️ Khảo Huyền</b><br><a href="https://qhome.cloud/khk/">mở web</a><br><br><img src="assets/thumb-khk.jpg" width="170" alt="Màn hình ☯️ Khảo Huyền"></td>
<td valign="top">Lịch âm, Tử Vi và phong thủy, viết bằng Python.<ul><li><b>Lá số Tử Vi, Bát Tự</b>, và <b>Mai Hoa</b> để hỏi một việc</li><li><b>Lịch:</b> âm lịch, can chi, giờ hoàng đạo từng ngày; chọn ngày cho cưới hỏi, làm nhà</li><li><b>Phong thủy:</b> Thước Lỗ Ban, Huyền Không</li><li><b>Văn khấn</b> và <b>từ điển thuật ngữ</b> hơn 500 mục, chạm vào chữ là ra nghĩa</li></ul></td>
</tr>
</table>

## 🛠️ Công cụ

**Ngôn ngữ**

<img src="https://skillicons.dev/icons?i=py,ts,js,rust,go,java,cs,bash,powershell&perline=12" alt="Python, TypeScript, JavaScript, Rust, Go, Java, C#, Bash, PowerShell" />

**Giao diện web**

<img src="https://skillicons.dev/icons?i=html,css,react,nextjs,astro,tailwind&perline=12" alt="HTML, CSS, React, Next.js, Astro, Tailwind CSS" />

**Máy chủ và dữ liệu**

<img src="https://skillicons.dev/icons?i=nodejs,prisma,postgres,sqlite&perline=12" alt="Node.js, Prisma, PostgreSQL, SQLite" />

**Hạ tầng và vận hành**

<img src="https://skillicons.dev/icons?i=linux,docker,nginx,cloudflare,git,github&perline=12" alt="Linux, Docker, Nginx, Cloudflare, Git, GitHub" />

<img src="https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox VE" /> <img src="https://img.shields.io/badge/MikroTik-293239?style=flat-square&logo=mikrotik&logoColor=white" alt="MikroTik" /> <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard" /> <img src="https://img.shields.io/badge/AdGuard-68BC71?style=flat-square&logo=adguard&logoColor=white" alt="AdGuard" />

**AI và kiểm thử**

<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" /> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" />

## 📊 Hoạt động

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=mquan1192&show_icons=true&locale=vi&hide_border=true&theme=transparent" height="165" alt="Thống kê GitHub" />
  <img src="https://streak-stats.demolab.com/?user=mquan1192&locale=vi&hide_border=true&theme=transparent" height="165" alt="Chuỗi ngày đóng góp" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mquan1192/mquan1192/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/mquan1192/mquan1192/output/snake.svg" alt="Rắn ăn lịch đóng góp" />
</picture>

## 📫 Liên hệ

<a href="mailto:mquan1192@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://github.com/mquan1192"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a> <a href="https://qhome.cloud/"><img src="https://img.shields.io/badge/Website_qhome.cloud-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Website qhome.cloud" /></a> <a href="https://qhome.cloud/luat/"><img src="https://img.shields.io/badge/Luật_Việt_Nam-b91c1c?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Luật Việt Nam" /></a>

Có góp ý về Luật Việt Nam hay Q Kit, mở issue ngay trong repo đó.
