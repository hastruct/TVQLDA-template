# Mẫu Cấu Trúc Thư Mục — Tư Vấn Quản Lý Dự Án (TV-QLDA)

**Artelia Vietnam** | Mẫu tham khảo nội bộ

---

## 1. Giới Thiệu

Tài liệu này mô tả cấu trúc thư mục chuẩn được Artelia Vietnam áp dụng cho các dự án **Tư vấn Quản lý Dự án (TV-QLDA / PMC — Project Management Consultant)** trong lĩnh vực xây dựng.

Cấu trúc thư mục được tổ chức theo **nhóm chức năng quản lý dự án**, đảm bảo:
- Tra cứu nhanh, nhất quán giữa các thành viên nhóm dự án.
- Tuân thủ các tiêu chuẩn quốc tế về quản lý tài liệu và thông tin dự án.
- Phù hợp với quy định pháp luật xây dựng Việt Nam.

---

## 2. Cấu Trúc Thư Mục

### Bảng Danh Mục Thư Mục Cấp 1

| STT | Tên thư mục (VI) | Tên thư mục (EN) | Mô tả |
|-----|-----------------|-----------------|-------|
| 1 | `01-HS-doi-DA` | `01-ABC-Assignment` | Hồ sơ riêng thành viên tham gia dự án Cty ABC |
| 2 | `02-Tien-do` | `02-Shedule` | Các hồ sơ, tài liệu liên quan đến tiến độ |
| 3 | `03-Thiet-ke-va-Chi-dan-ky-thuat` | `03-Design-Specs` | Bản vẽ thiết kế, thuyết minh và chỉ dẫn kỹ thuật |
| 4 | `04-Dau-thau` | `04-Tender` | Hồ sơ, tài liệu liên quan đến đấu thầu |
| 5 | `05-Thi-cong` | `05-Construction` | Hồ sơ, tài liệu liên quan đến thi công |
| 6 | `06-Chu-dau-tu` | `06-Client` | Các hồ sơ, tài liệu phát hành qua lại với chủ đầu tư |
| 7 | `07-Tu-van` | `07-Consutant` | Tư vấn |
| 8 | `08-Nha-thau` | `08-Contractor` | Nhà thầu |
| 9 | `09-Nhat-ky-tai-lieu` | `09-Documents-Logs` | Nhật ký tài liệu |
| 10 | `10-Bao-cao` | `10-Reporting` | Các báo cáo |
| 11 | `11-Hop` | `11-Meetings` | Tài liệu các cuộc họp |
| 12 | `12-Ghi-nho-giua-cac-ben` | `12-Memo&Let-to-all` | Các biên bản, hồ sơ, tài liệu ghi nhớ giữa các bên tham gia dự án |
| 13 | `13-Hop-dong` | `13-Contracts` | Hợp đồng |
| 14 | `14-Tai-chinh` | `14-Financial-follow-up` | Theo dõi tài chính |
| 15 | `15-Anh` | `15-Photos` | Lưu trữ các hình ảnh dự án |
| 16 | `16-Sharepoint` | `16-Sharepoint` | Chia sẻ file cộng tác công việc trên Sharepoint của Microsoft |
| 17 | `17-Thanh-vien` | `17-Users` | Tài khoản người dùng |
| 18 | `18-Scan` | `18-Scan` | Các bản scan hồ sơ, tài liệu |

### Bảng Danh Mục Thư Mục Cấp 2 — `14-Financial-follow-up`

| STT | Tên thư mục (VI) | Tên thư mục (EN) | Mô tả |
|-----|-----------------|-----------------|-------|
| 14.1 | `1-Du-toan` | `1-Cost-estimate` | Dự toán |
| 14.2 | `2-Du-bao-dong-tien` | `2-Cash-flow-forecast` | Dự báo dòng tiền |
| 14.3 | `3-Nhat-ky-thay-doi` | `3-Variation-order-log` | Nhật ký ghi lại các thay đổi |
| 14.4 | `4-Ngan-sach-du-an` | `4-Project-Budget-follow-up` | Theo dõi ngân sách dự án |
| 14.5 | `5-Thanh-toan-tam-ung-lo-13` | `5-Interim-payment-certificate-plot-13` | Chứng chỉ thanh toán tạm ứng |

### Sơ Đồ Cây Thư Mục

```
TVQLDA-templates/
├── 01-ABC-Assignment/         # Hồ sơ phân công thành viên
├── 02-Shedule/                # Tiến độ dự án
├── 03-Design-Specs/           # Thiết kế & chỉ dẫn kỹ thuật
├── 04-Tender/                 # Đấu thầu
├── 05-Construction/           # Thi công
├── 06-Client/                 # Trao đổi với chủ đầu tư
├── 07-Consutant/              # Tư vấn
├── 08-Contractor/             # Nhà thầu
├── 09-Documents-Logs/         # Nhật ký tài liệu
├── 10-Reporting/              # Báo cáo
├── 11-Meetings/               # Họp
├── 12-Memo&Let-to-all/        # Ghi nhớ & thư chung
├── 13-Contracts/              # Hợp đồng
├── 14-Financial-follow-up/    # Tài chính
│   ├── 1-Cost-estimate/
│   ├── 2-Cash-flow-forecast/
│   ├── 3-Variation-order-log/
│   ├── 4-Project-Budget-follow-up/
│   └── 5-Interim-payment-certificate-plot-13/
├── 15-Photos/                 # Hình ảnh dự án
├── 16-Sharepoint/             # Cộng tác Sharepoint
├── 17-Users/                  # Tài khoản người dùng
└── 18-Scan/                   # Bản scan hồ sơ
```

---

## 3. Cơ Sở Lý Giải — Căn Cứ Lập Danh Sách Thư Mục

Danh sách thư mục của Artelia Vietnam được xây dựng dựa trên sự hội tụ của **bốn nhóm căn cứ** sau:

### 3.1 Tiêu Chuẩn Quốc Tế về Quản Lý Dự Án

#### PMBOK® Guide (PMI — Project Management Body of Knowledge)

PMBOK xác định **10 lĩnh vực tri thức** của quản lý dự án, trong đó mỗi lĩnh vực sinh ra một nhóm tài liệu tương ứng. Cấu trúc thư mục Artelia ánh xạ trực tiếp vào các lĩnh vực này:

| Lĩnh vực PMBOK | Thư mục tương ứng |
|---------------|------------------|
| Project Schedule Management | `02-Shedule` |
| Project Procurement Management | `04-Tender`, `13-Contracts` |
| Project Cost Management | `14-Financial-follow-up` và các thư mục con |
| Project Communications Management | `10-Reporting`, `11-Meetings`, `12-Memo&Let-to-all` |
| Project Stakeholder Management | `06-Client`, `07-Consutant`, `08-Contractor` |
| Project Resource Management | `01-ABC-Assignment`, `17-Users` |

> Nguồn: [PMBOK Guide — Project Management Institute](https://www.pmi.org/standards/pmbok) · [10 Project Management Knowledge Areas — ProjectManager](https://www.projectmanager.com/blog/10-project-management-knowledge-areas)

#### ISO 21500:2021 — Hướng dẫn Quản lý Dự án

ISO 21500 là tiêu chuẩn quốc tế cung cấp khung hướng dẫn về quản lý dự án được áp dụng rộng rãi trong ngành xây dựng, bao gồm việc tổ chức hoạch định, giám sát tiến độ, quản lý rủi ro và kiểm soát tài chính. Tiêu chuẩn nhấn mạnh việc chuẩn hóa hệ thống lưu trữ tài liệu theo nhóm chức năng — phù hợp với logic phân nhóm thư mục mà Artelia áp dụng.

> Nguồn: [ISO 21500:2021 — iso.org](https://www.iso.org/standard/75704.html) · [ISO 21500 A Practical Guide — CertBetter](https://certbetter.com/blog/iso-21500-a-practical-guide-for-modern-project-management-systems)

### 3.2 Tiêu Chuẩn Quản Lý Thông Tin Xây Dựng (BIM / CDE)

#### ISO 19650 — Common Data Environment (CDE)

ISO 19650 quy định cách tổ chức, chia sẻ và lưu trữ thông tin trong môi trường dữ liệu chung (CDE) cho dự án xây dựng và BIM. Nguyên tắc cốt lõi là **phân tầng thư mục theo trạng thái tài liệu và theo chức năng**, tương đồng với cấu trúc Artelia phân chia theo: thiết kế (`03`), đấu thầu (`04`), thi công (`05`), và lưu trữ kỹ thuật số (`16-Sharepoint`, `18-Scan`).

> Nguồn: [Setting Up a BIM Project Folder Structure Aligned with ISO 19650 — BIM Associates](https://www.bimassociates.com/blog/setup-bim-project-folder-structure-iso-19650/) · [ISO 19650 CDE Folder Structure Guide — 12d Synergy](https://www.12dsynergy.com/blog/12d-synergy-iso-19650-common-data-environment/) · [Thiết lập cây thư mục CDE chuẩn — VinaCDE](https://vina-cde.com/news/thiet-lap-cay-thu-muc-cde-chuan)

### 3.3 Thực Tiễn Ngành PMC Quốc Tế và Việt Nam

#### Artelia Group — Kinh Nghiệm PMC Tại Việt Nam

Artelia là tập đoàn tư vấn kỹ thuật và quản lý dự án thuộc Top 10 châu Âu, hiện diện tại Việt Nam từ năm 2006. Các dịch vụ PMC của Artelia bao gồm giám sát tiến độ, kiểm soát chi phí, quản lý đấu thầu, điều phối các bên liên quan — tất cả các lĩnh vực này đều được thể hiện bằng một thư mục riêng biệt trong cấu trúc hiện tại.

> Nguồn: [Project & Construction Management — Artelia Viet Nam](https://arteliagroup.vn/experties/project-construction-management/)

#### Thực Tiễn Ngành — Quản Lý Tài Liệu Xây Dựng

Hệ thống quản lý tài liệu dự án xây dựng hiệu quả cần phân loại tài liệu theo **loại, giai đoạn và đơn vị tham gia** (thiết kế, đấu thầu, thi công, quyết toán; chủ đầu tư, tư vấn, nhà thầu). Nguyên tắc này phổ biến trong cộng đồng PM quốc tế và được xác nhận qua nhiều diễn đàn thực hành.

> Nguồn: [Project Document Management — OnlinePMCourses](https://onlinepmcourses.com/project-document-management-organize-and-manage-project-information/) · [Construction Project Management Folder Template — AllThingsConstructionPM](https://allthingsconstructionpm.com/project-management-folder-template/) · [How to Organize Construction Documents Effectively — eSUB](https://esub.com/how-to-organize-construction-documents/) · [Recommended Project Management Folder Structure — ProjectManagement.com](https://www.projectmanagement.com/discussion-topic/180150/recommended-project-management-folder-structure)

### 3.4 Quy Định Pháp Luật Xây Dựng Việt Nam

#### Nghị Định 15/2021/NĐ-CP

Nghị định 15/2021/NĐ-CP ngày 03/3/2021 của Chính phủ quy định chi tiết một số nội dung về **quản lý dự án đầu tư xây dựng**, bao gồm các yêu cầu về lập, thẩm định, phê duyệt hồ sơ thiết kế; tổ chức đấu thầu; giám sát thi công; và quyết toán công trình. Các nhóm hồ sơ theo luật định này tương ứng trực tiếp với nhóm thư mục `03`, `04`, `05`, `13`, `14` trong cấu trúc Artelia.

> Nguồn: [Nghị định 15/2021/NĐ-CP — Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/Dau-tu/Nghi-dinh-15-2021-ND-CP-huong-dan-mot-so-noi-dung-quan-ly-du-an-dau-tu-xay-dung-466771.aspx) · [Nghị định 15/2021/NĐ-CP — Cổng Chính phủ](https://vanban.chinhphu.vn/?pageid=27160&docid=202756)

#### ISO 9001:2015 — Hệ Thống Quản Lý Chất Lượng

Yêu cầu kiểm soát thông tin dạng văn bản (documented information) theo ISO 9001:2015, điều khoản 7.5, là cơ sở để thiết lập các thư mục nhật ký (`09-Documents-Logs`), bản scan (`18-Scan`) và lưu trữ có kiểm soát các hồ sơ pháp lý (`13-Contracts`).

> Nguồn: [Quy trình lưu trữ hồ sơ tài liệu theo ISO 9001 — BusinessWiki](https://businesswiki.codx.vn/quan-ly-tai-lieu-ho-so-dien-tu/) · [Hướng dẫn quản lý tài liệu dự án xây dựng — Fastwork](https://fastcons.fastwork.vn/huong-dan-co-ban-ve-quan-ly-tai-lieu-trong-du-an-xay-dung/)

---

## 4. Nguyên Tắc Đặt Tên & Sử Dụng

- **Tiền tố số**: đảm bảo thứ tự hiển thị nhất quán trên mọi hệ điều hành.
- **Song ngữ**: tên VI dùng trong trao đổi nội bộ, tên EN dùng khi cộng tác với đối tác quốc tế.
- **Không dấu tiếng Việt** trong tên thư mục: tránh lỗi encoding trên các hệ thống khác nhau.
- Thư mục `16-Sharepoint` chứa liên kết/shortcut đến workspace SharePoint trực tuyến; không lưu file trực tiếp.
- Thư mục `17-Users` lưu danh sách tài khoản, phân quyền truy cập hệ thống tài liệu.

---

## 5. Danh Mục Tài Liệu Tham Khảo

| # | Tài liệu / Nguồn | Liên kết |
|---|-----------------|---------|
| 1 | PMBOK Guide — Project Management Institute | [pmi.org](https://www.pmi.org/standards/pmbok) |
| 2 | 10 Project Management Knowledge Areas — ProjectManager | [projectmanager.com](https://www.projectmanager.com/blog/10-project-management-knowledge-areas) |
| 3 | ISO 21500:2021 — Project, programme and portfolio management | [iso.org](https://www.iso.org/standard/75704.html) |
| 4 | ISO 21500 A Practical Guide for Modern Project Management Systems | [certbetter.com](https://certbetter.com/blog/iso-21500-a-practical-guide-for-modern-project-management-systems) |
| 5 | Setting Up a BIM Project Folder Structure Aligned with ISO 19650 | [bimassociates.com](https://www.bimassociates.com/blog/setup-bim-project-folder-structure-iso-19650/) |
| 6 | ISO 19650 CDE Folder Structure Guide — 12d Synergy | [12dsynergy.com](https://www.12dsynergy.com/blog/12d-synergy-iso-19650-common-data-environment/) |
| 7 | Thiết lập cây thư mục CDE chuẩn — VinaCDE | [vina-cde.com](https://vina-cde.com/news/thiet-lap-cay-thu-muc-cde-chuan) |
| 8 | Thiết lập cây thư mục điển hình trong CDE — OneCad Vietnam | [onecadvn.com](https://onecadvn.com/blog/thiet-lap-cay-thu-muc-dien-hinh-trong-moi-truong-du-lieu-chung-cde) |
| 9 | Project & Construction Management — Artelia Viet Nam | [arteliagroup.vn](https://arteliagroup.vn/experties/project-construction-management/) |
| 10 | Project Document Management: How to Organize and Manage — OnlinePMCourses | [onlinepmcourses.com](https://onlinepmcourses.com/project-document-management-organize-and-manage-project-information/) |
| 11 | Construction Project Management Folder Template — AllThingsConstructionPM | [allthingsconstructionpm.com](https://allthingsconstructionpm.com/project-management-folder-template/) |
| 12 | How to Organize Construction Documents Effectively — eSUB | [esub.com](https://esub.com/how-to-organize-construction-documents/) |
| 13 | Recommended Project Management Folder Structure — ProjectManagement.com | [projectmanagement.com](https://www.projectmanagement.com/discussion-topic/180150/recommended-project-management-folder-structure) |
| 14 | Nghị định 15/2021/NĐ-CP — Thư viện Pháp luật | [thuvienphapluat.vn](https://thuvienphapluat.vn/van-ban/Dau-tu/Nghi-dinh-15-2021-ND-CP-huong-dan-mot-so-noi-dung-quan-ly-du-an-dau-tu-xay-dung-466771.aspx) |
| 15 | Nghị định 15/2021/NĐ-CP — Cổng Chính phủ | [vanban.chinhphu.vn](https://vanban.chinhphu.vn/?pageid=27160&docid=202756) |
| 16 | Quy trình lưu trữ hồ sơ tài liệu theo ISO 9001 — BusinessWiki | [businesswiki.codx.vn](https://businesswiki.codx.vn/quan-ly-tai-lieu-ho-so-dien-tu/) |
| 17 | Hướng dẫn quản lý tài liệu trong dự án xây dựng — Fastwork | [fastcons.fastwork.vn](https://fastcons.fastwork.vn/huong-dan-co-ban-ve-quan-ly-tai-lieu-trong-du-an-xay-dung/) |

---

*Tài liệu được lập bởi Artelia Vietnam — Cập nhật: 2026-06-09*
