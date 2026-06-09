# Mẫu cấu trúc thư mục - Tư vấn quản lý dự án (TV-QLDA)

**Artelia Vietnam** | Mẫu tham khảo nội bộ

---

## 1. Giới thiệu

File này mô tả cách Artelia Vietnam tổ chức thư mục cho các dự án tư vấn quản lý dự án (TV-QLDA / PMC) trong lĩnh vực xây dựng.

Toàn bộ 18 thư mục cấp 1 chia theo chức năng, không phải theo giai đoạn thi công. Lý do đơn giản: nhóm PMC phải xử lý nhiều việc song song, từ theo dõi tiến độ cho đến soạn báo cáo cho chủ đầu tư, từ quản lý đấu thầu cho đến điều phối nhà thầu. Phân thư mục theo chức năng giúp cả nhóm tìm đúng chỗ mà không cần hỏi nhau.

---

## 2. Cấu trúc thư mục

### Danh mục thư mục cấp 1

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

### Danh mục thư mục cấp 2 trong `14-Financial-follow-up`

| STT | Tên thư mục (VI) | Tên thư mục (EN) | Mô tả |
|-----|-----------------|-----------------|-------|
| 14.1 | `1-Du-toan` | `1-Cost-estimate` | Dự toán |
| 14.2 | `2-Du-bao-dong-tien` | `2-Cash-flow-forecast` | Dự báo dòng tiền |
| 14.3 | `3-Nhat-ky-thay-doi` | `3-Variation-order-log` | Nhật ký ghi lại các thay đổi |
| 14.4 | `4-Ngan-sach-du-an` | `4-Project-Budget-follow-up` | Theo dõi ngân sách dự án |
| 14.5 | `5-Thanh-toan-tam-ung-lo-13` | `5-Interim-payment-certificate-plot-13` | Chứng chỉ thanh toán tạm ứng |

### Sơ đồ cây thư mục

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

## 3. Căn cứ lập danh sách thư mục

Cấu trúc thư mục này được đối chiếu với bốn nhóm tài liệu: tiêu chuẩn quản lý dự án quốc tế, tiêu chuẩn quản lý thông tin xây dựng (BIM/CDE), thực tiễn ngành PMC, và quy định pháp luật Việt Nam. Không phải tất cả đều áp dụng cứng nhắc cho mọi dự án, nhưng hiểu nền tảng giúp điều chỉnh cấu trúc cho từng trường hợp cụ thể.

### 3.1 Tiêu chuẩn quản lý dự án quốc tế

#### PMBOK Guide (PMI)

PMBOK xác định 10 lĩnh vực tri thức của quản lý dự án. Mỗi lĩnh vực sinh ra một nhóm tài liệu riêng, và cấu trúc thư mục Artelia tương ứng trực tiếp với từng nhóm đó:

| Lĩnh vực PMBOK | Thư mục tương ứng |
|---------------|------------------|
| Project Schedule Management | `02-Shedule` |
| Project Procurement Management | `04-Tender`, `13-Contracts` |
| Project Cost Management | `14-Financial-follow-up` và các thư mục con |
| Project Communications Management | `10-Reporting`, `11-Meetings`, `12-Memo&Let-to-all` |
| Project Stakeholder Management | `06-Client`, `07-Consutant`, `08-Contractor` |
| Project Resource Management | `01-ABC-Assignment`, `17-Users` |

Nguồn: [PMBOK Guide - Project Management Institute](https://www.pmi.org/standards/pmbok) - [10 Project Management Knowledge Areas - ProjectManager](https://www.projectmanager.com/blog/10-project-management-knowledge-areas)

#### ISO 21500:2021

ISO 21500 cung cấp khung hướng dẫn về quản lý dự án, dùng nhiều trong ngành xây dựng. Tiêu chuẩn này yêu cầu tổ chức lưu trữ tài liệu theo nhóm chức năng, cụ thể là hoạch định, giám sát tiến độ, quản lý rủi ro và kiểm soát tài chính. Cách phân nhóm đó trùng với logic cấu trúc thư mục Artelia.

Nguồn: [ISO 21500:2021 - iso.org](https://www.iso.org/standard/75704.html) - [ISO 21500 A Practical Guide - CertBetter](https://certbetter.com/blog/iso-21500-a-practical-guide-for-modern-project-management-systems)

### 3.2 Tiêu chuẩn quản lý thông tin xây dựng

#### ISO 19650 và môi trường dữ liệu chung (CDE)

ISO 19650 quy định cách tổ chức, chia sẻ và lưu trữ thông tin trong môi trường dữ liệu chung cho dự án xây dựng có BIM. Nguyên tắc chính là phân thư mục theo trạng thái tài liệu và theo chức năng. Trong cấu trúc Artelia, điều này thể hiện ở cách tách biệt giữa thiết kế (`03`), đấu thầu (`04`), thi công (`05`) và lưu trữ kỹ thuật số (`16-Sharepoint`, `18-Scan`).

Nguồn: [BIM Associates - ISO 19650 Folder Structure](https://www.bimassociates.com/blog/setup-bim-project-folder-structure-iso-19650/) - [12d Synergy - CDE Guide](https://www.12dsynergy.com/blog/12d-synergy-iso-19650-common-data-environment/) - [VinaCDE](https://vina-cde.com/news/thiet-lap-cay-thu-muc-cde-chuan) - [OneCad Vietnam](https://onecadvn.com/blog/thiet-lap-cay-thu-muc-dien-hinh-trong-moi-truong-du-lieu-chung-cde)

### 3.3 Thực tiễn ngành PMC

#### Artelia Vietnam

Artelia có mặt tại Việt Nam từ năm 2006, cung cấp dịch vụ PMC cho các dự án xây dựng dân dụng, công nghiệp và hạ tầng. Cấu trúc thư mục này rút ra từ thực tế vận hành nhiều dự án, trong đó nhóm PMC phải cùng lúc theo dõi tiến độ, kiểm soát chi phí, quản lý đấu thầu và điều phối các bên liên quan. Mỗi nhóm việc đó có thư mục riêng.

Nguồn: [Project & Construction Management - Artelia Viet Nam](https://arteliagroup.vn/experties/project-construction-management/)

#### Thực tiễn ngành

Tài liệu dự án xây dựng cần phân loại theo loại tài liệu, giai đoạn và đơn vị tham gia. Nguyên tắc này xuất hiện nhất quán trong nhiều hướng dẫn thực hành của cộng đồng PM quốc tế.

Nguồn: [OnlinePMCourses](https://onlinepmcourses.com/project-document-management-organize-and-manage-project-information/) - [AllThingsConstructionPM](https://allthingsconstructionpm.com/project-management-folder-template/) - [eSUB](https://esub.com/how-to-organize-construction-documents/) - [ProjectManagement.com](https://www.projectmanagement.com/discussion-topic/180150/recommended-project-management-folder-structure)

### 3.4 Quy định pháp luật xây dựng Việt Nam

#### Nghị định 15/2021/NĐ-CP

Nghị định 15/2021 ngày 03/3/2021 của Chính phủ quy định chi tiết về quản lý dự án đầu tư xây dựng, bao gồm yêu cầu lập và thẩm định hồ sơ thiết kế, tổ chức đấu thầu, giám sát thi công, và quyết toán công trình. Các nhóm hồ sơ theo quy định này tương ứng trực tiếp với thư mục `03`, `04`, `05`, `13` và `14`.

Nguồn: [Nghị định 15/2021/NĐ-CP - Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/Dau-tu/Nghi-dinh-15-2021-ND-CP-huong-dan-mot-so-noi-dung-quan-ly-du-an-dau-tu-xay-dung-466771.aspx) - [Cổng Chính phủ](https://vanban.chinhphu.vn/?pageid=27160&docid=202756)

#### ISO 9001:2015

Điều khoản 7.5 của ISO 9001:2015 yêu cầu kiểm soát thông tin dạng văn bản (documented information). Đây là cơ sở để có thư mục nhật ký tài liệu (`09-Documents-Logs`), bản scan (`18-Scan`) và lưu trữ có kiểm soát hồ sơ pháp lý (`13-Contracts`).

Nguồn: [Quy trình lưu trữ hồ sơ theo ISO 9001 - BusinessWiki](https://businesswiki.codx.vn/quan-ly-tai-lieu-ho-so-dien-tu/) - [Hướng dẫn quản lý tài liệu xây dựng - Fastwork](https://fastcons.fastwork.vn/huong-dan-co-ban-ve-quan-ly-tai-lieu-trong-du-an-xay-dung/)

---

## 4. Nguyên tắc đặt tên và sử dụng

Tiền tố số (01, 02, ...) đảm bảo thứ tự hiển thị nhất quán trên mọi hệ điều hành, không cần sort thủ công. Tên thư mục bỏ dấu tiếng Việt để tránh lỗi encoding khi chuyển file qua lại giữa các hệ thống khác nhau. Tên tiếng Anh đi kèm dùng khi cộng tác với đối tác nước ngoài.

Thư mục `16-Sharepoint` chứa shortcut đến workspace SharePoint online, không lưu file trực tiếp ở đây. Thư mục `17-Users` lưu danh sách tài khoản và phân quyền truy cập hệ thống tài liệu.

---

## 5. Danh mục tài liệu tham khảo

| # | Tài liệu / Nguồn | Liên kết |
|---|-----------------|---------|
| 1 | PMBOK Guide - Project Management Institute | [pmi.org](https://www.pmi.org/standards/pmbok) |
| 2 | 10 Project Management Knowledge Areas - ProjectManager | [projectmanager.com](https://www.projectmanager.com/blog/10-project-management-knowledge-areas) |
| 3 | ISO 21500:2021 - Project, programme and portfolio management | [iso.org](https://www.iso.org/standard/75704.html) |
| 4 | ISO 21500 A Practical Guide for Modern Project Management Systems | [certbetter.com](https://certbetter.com/blog/iso-21500-a-practical-guide-for-modern-project-management-systems) |
| 5 | Setting Up a BIM Project Folder Structure Aligned with ISO 19650 | [bimassociates.com](https://www.bimassociates.com/blog/setup-bim-project-folder-structure-iso-19650/) |
| 6 | ISO 19650 CDE Folder Structure Guide - 12d Synergy | [12dsynergy.com](https://www.12dsynergy.com/blog/12d-synergy-iso-19650-common-data-environment/) |
| 7 | Thiết lập cây thư mục CDE chuẩn - VinaCDE | [vina-cde.com](https://vina-cde.com/news/thiet-lap-cay-thu-muc-cde-chuan) |
| 8 | Thiết lập cây thư mục điển hình trong CDE - OneCad Vietnam | [onecadvn.com](https://onecadvn.com/blog/thiet-lap-cay-thu-muc-dien-hinh-trong-moi-truong-du-lieu-chung-cde) |
| 9 | Project & Construction Management - Artelia Viet Nam | [arteliagroup.vn](https://arteliagroup.vn/experties/project-construction-management/) |
| 10 | Project Document Management: How to Organize and Manage - OnlinePMCourses | [onlinepmcourses.com](https://onlinepmcourses.com/project-document-management-organize-and-manage-project-information/) |
| 11 | Construction Project Management Folder Template - AllThingsConstructionPM | [allthingsconstructionpm.com](https://allthingsconstructionpm.com/project-management-folder-template/) |
| 12 | How to Organize Construction Documents Effectively - eSUB | [esub.com](https://esub.com/how-to-organize-construction-documents/) |
| 13 | Recommended Project Management Folder Structure - ProjectManagement.com | [projectmanagement.com](https://www.projectmanagement.com/discussion-topic/180150/recommended-project-management-folder-structure) |
| 14 | Nghị định 15/2021/NĐ-CP - Thư viện Pháp luật | [thuvienphapluat.vn](https://thuvienphapluat.vn/van-ban/Dau-tu/Nghi-dinh-15-2021-ND-CP-huong-dan-mot-so-noi-dung-quan-ly-du-an-dau-tu-xay-dung-466771.aspx) |
| 15 | Nghị định 15/2021/NĐ-CP - Cổng Chính phủ | [vanban.chinhphu.vn](https://vanban.chinhphu.vn/?pageid=27160&docid=202756) |
| 16 | Quy trình lưu trữ hồ sơ tài liệu theo ISO 9001 - BusinessWiki | [businesswiki.codx.vn](https://businesswiki.codx.vn/quan-ly-tai-lieu-ho-so-dien-tu/) |
| 17 | Hướng dẫn quản lý tài liệu trong dự án xây dựng - Fastwork | [fastcons.fastwork.vn](https://fastcons.fastwork.vn/huong-dan-co-ban-ve-quan-ly-tai-lieu-trong-du-an-xay-dung/) |

---

*Artelia Vietnam, cập nhật 2026-06-09*
