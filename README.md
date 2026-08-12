# class-link-shortener

[YOURLS](https://yourls.org/)를 이용한 수업용 링크 단축 서비스입니다. Docker Compose로 MySQL과 YOURLS 컨테이너를 함께 실행합니다.

## 구성

- `yourls-db`: MySQL 8.0 (YOURLS 데이터 저장용)
- `yourls`: YOURLS 링크 단축 서비스 (포트 8080)

## 사전 준비

- Docker, Docker Compose 설치

## 실행 방법

1. `.env.example`을 복사해서 `.env` 파일을 만들고 값을 실제 환경에 맞게 채웁니다.

   ```bash
   cp .env.example .env
   ```

2. `.env` 파일의 값을 수정합니다.

   | 변수 | 설명 |
   | --- | --- |
   | `MYSQL_ROOT_PASSWORD` | MySQL root 비밀번호 |
   | `MYSQL_DATABASE` | YOURLS가 사용할 데이터베이스 이름 |
   | `MYSQL_USER` | MySQL 접속 계정 |
   | `MYSQL_PASSWORD` | MySQL 접속 계정 비밀번호 |
   | `YOURLS_SITE` | YOURLS가 서비스될 주소 (예: `http://서버IP:8080`) |
   | `YOURLS_USER` | YOURLS 관리자 계정 |
   | `YOURLS_PASS` | YOURLS 관리자 비밀번호 |

3. 컨테이너를 실행합니다.

   ```bash
   docker compose up -d
   ```

4. 브라우저에서 `.env`에 설정한 `YOURLS_SITE` 주소로 접속해 관리자 계정으로 로그인합니다.

## 주의사항

- `.env` 파일에는 비밀번호 등 민감정보가 들어가므로 절대 커밋하지 않습니다 (`.gitignore`에 이미 제외 설정되어 있음).
- 운영 환경에 배포할 때는 `.env`의 기본 비밀번호를 반드시 변경하세요.
