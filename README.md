# OriginVault

[한국어](README.md) | [English](README.en.md)

사진과 문서를 변환하지 않고 원본 그대로 보관하는 개인 서버용 파일 저장소입니다.

## 프로젝트 목적

사진 백업 서비스는 업로드 과정에서 파일을 압축하거나 메타데이터를 잃는 경우가 있습니다. OriginVault는 업로드한 바이트를 그대로 저장하고, 탐색과 미리보기에 필요한 정보만 따로 색인합니다. 서비스나 DB가 멈춰도 서버의 폴더에서 원본을 바로 꺼낼 수 있습니다.

## 주요 기능

- 폴더 업로드, 이어 올리기, 중복 이름 처리, 휴지통
- 이미지·RAW·동영상·PDF 썸네일과 미리보기
- 비밀번호와 만료를 설정하는 공개 공유 링크
- 폴더 범위를 제한하는 WebDAV
- 사용자별 저장 용량 제한

## 구조

```text
브라우저 / WebDAV ─▶ nginx frontend ─▶ Express API ─┬─▶ 원본 파일 (호스트 폴더)
                                                 └─▶ PostgreSQL (사용자·공유·색인)
```

## 기술적으로 다룬 문제

- **원본 보존:** 업로드 스트림을 그대로 기록하면서 SHA-256을 계산하고, 임시 파일을 원자적으로 이름 변경합니다.
- **중단 복구:** 파일을 교체할 때 작업 저널과 백업을 남겨, 도중에 멈춰도 파일과 DB를 맞출 수 있습니다.
- **응답 속도:** 썸네일은 업로드가 끝난 뒤 백그라운드에서 만들고, 화면에 보이는 항목을 먼저 처리합니다.
- **경로 보호:** 모든 경로가 사용자 저장 폴더 안에 있는지 검사합니다.

## 기술 스택

TypeScript, Node.js, Express, PostgreSQL, React, Vite, Docker Compose, ImageMagick, FFmpeg, ExifTool

## 실행

```sh
cp .env.example .env
cp docker-compose.yml.example docker-compose.yml
# .env의 필수 값을 입력합니다.
docker compose up -d --build
```

환경 변수와 운영 방법은 [배포 문서](docs/DEPLOYMENT.md), 설계는 [아키텍처](docs/ARCHITECTURE.md)와 [공유 설계](docs/SHARING.md)를 참고하세요.

## 진행도

- [x] 파일 관리, 미리보기, 공유, WebDAV
- [x] 이어 올리기와 파일 교체 복구
- [x] 단위·통합 테스트
- [ ] 모바일 앱 (`app/`에 Expo 초기 구성만 있음)

## TODO

- [ ] 모바일 자동 업로드
- [ ] GitHub Actions에서 PostgreSQL 통합 테스트 실행
