# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED** → Label `NEED-0x` + Milestone (vd: `NEED-01: Tự động hóa đăng ký môn`)
- **FEAT** → Issue có label `feature` (đóng vai trò Epic)
- **UC** → Issue có label `use-case`
- **SUPL** → Issue có label `non-functional` + label `FURPS-*`

### Trạng thái yêu cầu
| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có acceptance criteria, sẵn sàng cho developer |
| In Development | Developer đang code |
| In Review | QA đang test, PR đang được review |
| Done | Đã hoàn thành, đã merge |

### Traceability
- Mỗi UC issue ghi `FEAT ID: FEAT-xx` và được liệt kê trong task list của FEAT cha.
- Mỗi PR (Pull Request) phải mention ít nhất 1 issue (vd: `Closes #n`).

### Liên kết nhanh
- [Kanban Board](https://github.com/Toby-boyyn/TMS-ICTU/projects)
- [Issue Templates](https://github.com/Toby-boyyn/TMS-ICTU/issues/new/choose)
- [Traceability Matrix](https://github.com/Toby-boyyn/TMS-ICTU/blob/main/docs/TRACEABILITY.md)
