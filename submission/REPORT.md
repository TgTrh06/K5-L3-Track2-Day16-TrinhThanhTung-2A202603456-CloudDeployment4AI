# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Trịnh Thanh Tùng · 2A202603456 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`) |
| Tên lab và Region | `day16-2a202603456` · `ap-southeast-2` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:1c1c6c4836fdca6024463c967a5dde78fc72f22a48fc04df8854bb501f29d586` |

## Deploy và kiểm chứng API

- Kết quả deploy:

```text
Deployed v1 (sha256:1c1c6c4836fdca6024463c967a5dde78fc72f22a48fc04df8854bb501f29d586). Run aws/lab.sh endpoint to get the task URL.
```

- Kết quả `DAY16_SMOKE` từ lượt chạy cloud (`http://3.25.117.136:8080`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "4e0cc8315cc14b36908d083abcecf0ed", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS hoặc Google Cloud) cơ bản bao gồm các bước sau:\n\n1.  **Đóng gói ứng dụng:** Xây dựng container image cho chatbot.\n2.  **Lưu trữ:** Đẩy image lên kho lưu trữ (AWS ECR hoặc Google Artifact Registry).\n3.  **Triển khai:**\n    *   Trên AWS: Sử dụng **ECS** kết hợp với **Fargate** để chạy container.\n    *   Trên Google Cloud: Sử dụng **Cloud Run** để phục vụ container.\n4.  **Giám sát:** Sử dụng CloudWatch (AWS) hoặc Cloud Logging (GCP) để theo dõi nhật ký (logs) hoạt động của chatbot.\n\n*Lưu ý về bảo mật:* Các thông tin nhạy cảm (secrets) như API keys cần được quản lý thông qua các dịch vụ bảo mật chuyên dụng của từng nền tảng thay vì hard-code trong mã nguồn."}
```

## Đối chiếu log

- Dòng log `chat_ok` từ CloudWatch Logs (`/ecs/day16-2a202603456`) khớp `request_id`:

```text
2026-12-02T04:23:41.382000+00:00 ecs/chatbot/bfba42e2c8cf49b9ba9a2eab27ed1ae2 INFO:     chat_ok request_id=4e0cc8315cc14b36908d083abcecf0ed version=v1 latency_ms=13259 tool_calls=2
```

- Đối chiếu: `request_id=4e0cc8315cc14b36908d083abcecf0ed`, `version=v1`, `tool_calls=2`, `latency_ms=13259`.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM User (`day16-admin`) của học viên dùng AWS CLI chạy `./aws/lab.sh` để tạo secret trong AWS Secrets Manager, triển khai CloudFormation stack (`CAPABILITY_IAM`) và đẩy Docker image lên Amazon ECR.
- **Danh tính runtime:** ECS Task Execution Role (`TaskExecutionRole` do CloudFormation tạo) được cấp quyền tối thiểu để: lấy token đăng nhập và kéo image từ đúng ECR repository của stack (`ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`), ghi log vào `/ecs/day16-2a202603456` (`logs:CreateLogStream`, `logs:PutLogEvents`), và đọc đúng secret chứa key (`secretsmanager:GetSecretValue` trên `KeyArn`). Container chatbot không cần ECS task role riêng vì chỉ gọi API LLM qua HTTPS.
- **Đường đi request:** Request HTTP từ IPv4 công cộng `/32` của máy học viên (`StudentCidr`) đi qua Internet Gateway vào Public Subnet (`10.16.1.0/24` / `10.16.2.0/24`) tới public IPv4 của ECS Fargate task trên cổng `8080`, được lọc bởi `ChatbotSecurityGroup` (chỉ mở ingress TCP `8080` từ `StudentCidr` và egress TCP `443` tới `0.0.0.0/0` để container gọi Gemini API).
- **Cách runtime nhận key từ secret:** Học viên tự tạo secret `day16/day16-2a202603456/llm-api-key/gemini` trong AWS Secrets Manager bằng `./aws/lab.sh create-secret` từ `.env`. Khi container khởi động, ECS dùng `TaskExecutionRole` đọc giá trị secret theo ARN (`Secrets` trong `TaskDefinition`) và tiêm vào biến môi trường `LLM_API_KEY` của container; giá trị key không nằm trong Docker image hay application logs.

## Dọn tài nguyên

- Tên lab: `day16-2a202603456`
- Lệnh dọn stack: `./aws/lab.sh destroy`
- Bằng chứng hoàn tất:

```text
cleanup_ok lab=day16-2a202603456
```

- Lệnh xóa secret tự tạo (`aws secretsmanager delete-secret --region ap-southeast-2 --secret-id <AWS_LLM_SECRET_ARN>`):

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:221385284181:secret:day16/day16-2a202603456/llm-api-key/gemini-d51R38",
    "Name": "day16/day16-2a202603456/llm-api-key/gemini",
    "DeletionDate": "2027-01-01T11:26:24.005000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

- Chỉ thực hiện phần Core (`v1` và `destroy`), không chạy phần tự chọn `v2 → v1`.
- Ở lần gọi `verify` đầu tiên (`request_id=b54edaec56fa4405bbdc1dab31f7a15b`), `/chat` trả HTTP `502` với log CloudWatch `chat_failed request_id=b54edaec56fa4405bbdc1dab31f7a15b error_type=GoogleAPIError` (lỗi tạm thời phía provider Gemini); gọi lại `app/smoke.py` ngay sau đó thành công hoàn toàn (`status: ok`).
