SOAP

Ưu điểm

Bảo mật cao với WS-Security.

Hỗ trợ transaction tốt.

Đảm bảo tính toàn vẹn dữ liệu.

Phù hợp hệ thống ngân hàng và doanh nghiệp lớn.

Nhược điểm

XML nặng nên xử lý chậm hơn.

Phát triển và bảo trì phức tạp.

REST

Ưu điểm

Nhanh và nhẹ nhờ JSON.

Dễ mở rộng cho microservices.

Dễ phát triển cho mobile/web.

Nhược điểm

Không mạnh về transaction như SOAP.

Bảo mật cần tự triển khai thêm như JWT/OAuth2.

Đề xuất
Legacy Core Banking → SOAP

Vì:

cần bảo mật rất cao
cần transaction ổn định
đảm bảo dữ liệu tài chính chính xác
Microservices mới → REST

Vì:

hiệu suất cao
dễ scale
phát triển nhanh
phù hợp mobile/web hiện đại