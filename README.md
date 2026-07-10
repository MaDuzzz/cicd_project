# CI/CD Pipeline hướng dẫn

Tài liệu ngắn cho `Jenkinsfile` trong repo này — pipeline đã cấu hình cho project Python.

## Các bước pipeline
- Pull code mới từ nhánh `main`.
- Kiểm tra style: `black --check` và `flake8`.
- (Tùy chọn) Quét SonarQube nếu có token.
- Build image Docker và đẩy lên registry.

## Cấu hình SonarQube

1. Trong `Jenkins`, vào **Credentials > System > Global credentials** và thêm **Secret text** với giá trị token SonarQube.
   - Ví dụ: ID = `sonar-token`.
2. Cập nhật `Jenkinsfile` để dùng credential (thay cho cách đặt biến trực tiếp):

```groovy
environment {
    SONAR_TOKEN = credentials('sonar-token')
    SONAR_HOST_URL = 'https://sonar.example.com'
    SONAR_PROJECT_KEY = 'your-project-key'
}
```

3. Pipeline hiện tại sẽ chạy SonarQube scan chỉ khi `SONAR_TOKEN` có giá trị.

## Cấu hình Docker push

1. Trong `Jenkins > Credentials` thêm **Username with password** để login Docker Hub.
   - Ví dụ: ID = `docker-hub` (username = DockerHub user, password = access token/password).
2. Cập nhật biến `DOCKER_REPO` trong `Jenkinsfile` (ví dụ `myuser/myrepo`).
3. Pipeline sẽ dùng credential `docker-hub` để `docker login`, build và push image với tag `${BUILD_NUMBER}`.

Ví dụ build & push (local test):

```bash
docker build -t myuser/myrepo:local-test .
docker push myuser/myrepo:local-test
```

## Style check (local)

Chạy nhanh trên local:

```bash
python -m pip install --user --upgrade pip
pip install black flake8
black --check .
flake8 .
```

Bạn có thể thêm `requirements-dev.txt` với nội dung:

```
black
flake8
```

## Ghi chú thêm
- Nếu muốn mình tự động thêm `requirements-dev.txt` hoặc cập nhật `Jenkinsfile` để dùng `credentials('sonar-token')`, báo mình biết — mình sẽ cập nhật ngay.
# cicd_project