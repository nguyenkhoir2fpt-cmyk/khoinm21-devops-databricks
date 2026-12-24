# Triển khai pipeline đơn hàng với Databricks và AWS

Dự án xử lý dữ liệu đơn hàng bằng Databricks Lakeflow. GitHub Actions chép CSV từ S3 landing vào Databricks Volume. Pipeline nạp dữ liệu thô vào Bronze, chuẩn hoá và lọc bản ghi lỗi ở Silver, rồi tổng hợp doanh thu theo ngày ở Gold. Khi dữ liệu đạt yêu cầu, workflow xuất kết quả ra S3 serving để truy vấn bằng Athena.

## Môi trường thực hành

| Thành phần | Cấu hình |
|---|---|
| AWS | US East (N. Virginia), `us-east-1`, cho S3, Secrets Manager và Athena |
| IAM role của lớp | `de-lab-devops-databrick-github`. GitHub Actions nhận quyền tạm thời qua OIDC. |
| Databricks Free Edition | Một workspace dùng cho dev, staging và prod. Mỗi môi trường có schema riêng. |
| Thông tin kết nối | Secret `retail-devops/databricks` trong AWS Secrets Manager lưu host và token của workspace. |

## Quy trình triển khai

1. Chạy thử trên dev và mở pull request từ nhánh `feature/*`. CI chạy unit test và kiểm tra cấu hình bundle.
2. Merge vào `main` để triển khai staging và chạy kiểm thử tích hợp.
3. Tạo tag phiên bản, chẳng hạn `v1.0.0`, trên commit đã qua staging. Người duyệt xác nhận trên GitHub trước khi job prod tiếp tục.

Bắt đầu từ Bước 0 trong [Hướng dẫn triển khai](HUONG_DAN_TRIEN_KHAI.md). Bước 2 hướng dẫn điền `workspace.host` trong `databricks.yml`. Bước 3 hướng dẫn lấy định danh OIDC của repo. Mục 4.6 hướng dẫn dùng role của lớp và cách tạo role trong tài khoản riêng.
