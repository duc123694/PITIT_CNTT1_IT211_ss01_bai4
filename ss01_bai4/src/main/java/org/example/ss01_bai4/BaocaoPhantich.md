Kiến trúc đề xuất
Hệ thống Legacy Banking

Sử dụng SOAP Web Service vì:

hỗ trợ transaction mạnh
bảo mật cao
phù hợp hệ thống tài chính lớn
Hệ thống Microservices

Sử dụng REST API vì:

tốc độ nhanh
dễ triển khai cloud/microservices
tối ưu cho frontend và mobile
Khuyến nghị

Công ty nên dùng:

SOAP cho core banking
REST cho hệ thống mới

Mô hình này giúp:

giữ được độ ổn định của hệ thống cũ
đồng thời tăng hiệu suất và khả năng mở rộng cho hệ thống mới
Glossary
SOAP:

Giao thức Web Service dùng XML, bảo mật và transaction mạnh.

REST:

Kiến trúc Web Service hoạt động qua HTTP, thường dùng JSON.

WSDL:

Tài liệu mô tả dịch vụ SOAP.

Stateless:

Server không lưu trạng thái giữa các request.

JWT:

Token dùng xác thực trong REST API.

WS-Security:

Chuẩn bảo mật của SOAP hỗ trợ encryption và digital signature.