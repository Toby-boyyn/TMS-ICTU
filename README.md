# TMS - Hệ thống Quản lý Đào tạo (ICTU)
 
## Thông tin dự án
- Môn học: Phân tích và Quản lý Yêu cầu
- Team: 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- Mô hình: Hybrid (upfront planning + Agile/Scrum)
 
## Cấu trúc quản lý yêu cầu
- NEED  -> Label NEED-0x + Milestone
- FEAT  -> Issue có label "feature" (đóng vai trò Epic)
- UC    -> Issue có label "use-case"
- SUPL  -> Issue có label "non-functional"
 
## Trạng thái (cột trên Project board)
Backlog | In Analysis | Specified | In Development | In Review | Done
 
## Traceability
- Mỗi UC ghi "FEAT ID: FEAT-xx" và được liệt kê trong task list của FEAT cha.
- Mỗi Pull Request phải mention ít nhất 1 issue (Closes #n).
