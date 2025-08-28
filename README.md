# M-Square 고객/계약/현장 관리 시스템

> Django 기반의 고객, 계약, 현장을 통합 관리하는 어드민 시스템

![Django](https://img.shields.io/badge/Django-4.2.14-092E20?style=flat-square&logo=django)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql)
![Docker](https://img.shields.io/badge/Docker-20.10-2496ED?style=flat-square&logo=docker)

## 📋 프로젝트 개요

**M-Square**는 서비스업체의 고객 관계 관리(CRM)를 위한 Django 웹 애플리케이션입니다.

### 주요 기능
- 👥 **고객 관리**: 고객 정보 CRUD 및 분류 시스템
- 📄 **계약 관리**: 가격, 기간, 상태별 계약 관리
- 🏗️ **현장 관리**: 주소, 면적, 스케줄링 시스템
- 🔐 **권한 관리**: 관리자/스태프 권한별 접근 제어

## 🚀 빠른 시작

### 전제조건
- Docker & Docker Compose
- Git

### 설치 및 실행
```bash
# 1. 저장소 클론
git clone https://github.com/[username]/msquare.git
cd msquare

# 2. 개발 환경 실행
docker-compose up -d

# 3. 데이터베이스 마이그레이션
docker exec msquare_web python manage.py migrate

# 4. 관리자 계정 생성
docker exec msquare_web python manage.py createsuperuser

# 5. 접속
# - 웹 애플리케이션: http://localhost:8000
# - 관리자 페이지: http://localhost:8000/admin
```

### 개발 모드
```bash
# 개발 서버 로그 확인
docker-compose logs -f web

# 컨테이너 내부 접속
docker exec -it msquare_web bash

# Django 명령어 실행
docker exec msquare_web python manage.py [명령어]
```

## 🤝 협업 가이드라인

### 브랜치 전략

```
main
├── develop
│   ├── feature/customer-management
│   ├── feature/contract-system  
│   └── feature/site-scheduling
├── hotfix/critical-bug-fix
└── docs/planning
```

#### 브랜치 명명 규칙
- `feature/[기능명]`: 새로운 기능 개발
- `fix/[이슈명]`: 버그 수정
- `docs/[문서명]`: 문서 작업
- `refactor/[리팩터링명]`: 코드 개선
- `hotfix/[긴급수정명]`: 긴급 수정

### 커밋 메시지 규칙

```bash
<타입>(<범위>): <제목>

<본문>

<푸터>
```

#### 커밋 타입
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 변경
- `style`: 코드 포맷팅 (기능 변경 없음)
- `refactor`: 코드 리팩터링
- `test`: 테스트 추가/수정
- `chore`: 빌드 설정, 패키지 매니저 설정

#### 예시
```bash
feat(customer): 고객 검색 필터 기능 추가

- 이름, 연락처, 주소 기반 검색 지원
- 페이지네이션 적용
- API 응답 성능 최적화

Closes #123
```

### Pull Request 가이드라인

#### PR 생성 전 체크리스트
- [ ] 기능이 완전히 구현되었는가?
- [ ] 테스트가 작성되었는가?
- [ ] 문서가 업데이트되었는가?
- [ ] 코드 리뷰를 위한 설명이 충분한가?

#### PR 제목 형식
```
[타입] 간단한 설명 (#이슈번호)
```

#### PR 템플릿
```markdown
## 변경 사항
- 변경사항 1
- 변경사항 2

## 테스트
- [ ] 단위 테스트 통과
- [ ] 통합 테스트 통과
- [ ] 수동 테스트 완료

## 스크린샷 (UI 변경사항이 있는 경우)
[스크린샷]

## 체크리스트
- [ ] 코드 리뷰 준비 완료
- [ ] 관련 문서 업데이트
- [ ] 마이그레이션 파일 확인
```

### 코드 리뷰 가이드라인

#### 리뷰어 체크포인트
- **기능성**: 요구사항이 올바르게 구현되었는가?
- **성능**: 쿼리 최적화, N+1 문제 등
- **보안**: SQL 인젝션, XSS 등 보안 취약점
- **가독성**: 코드가 이해하기 쉬운가?
- **테스트**: 충분한 테스트 커버리지

#### 리뷰 코멘트 가이드
- **Approve**: 승인 (수정사항 없음)
- **Request Changes**: 필수 수정사항 있음
- **Comment**: 제안사항, 질문

### 이슈 관리

#### 이슈 라벨링
- `bug`: 버그 리포트
- `feature`: 새로운 기능 요청
- `enhancement`: 기존 기능 개선
- `documentation`: 문서 관련
- `good first issue`: 초보자 친화적 이슈
- `help wanted`: 도움이 필요한 이슈

#### 이슈 템플릿

**버그 리포트**
```markdown
## 버그 설명
간단한 버그 설명

## 재현 방법
1. [첫 번째 단계]
2. [두 번째 단계]
3. [세 번째 단계]

## 예상 동작
예상했던 동작 설명

## 실제 동작
실제로 일어난 동작 설명

## 환경
- OS: [예: macOS 12.0]
- 브라우저: [예: Chrome 95.0]
- Django 버전: 4.2.14
```

**기능 요청**
```markdown
## 기능 설명
새로운 기능에 대한 설명

## 동기
이 기능이 필요한 이유

## 상세 요구사항
- [ ] 요구사항 1
- [ ] 요구사항 2

## 추가 컨텍스트
스크린샷, 관련 자료 등
```

## 🏗️ 프로젝트 구조

```
msquare/
├── code/                   # Django 프로젝트 루트
│   ├── config/            # Django 설정
│   │   ├── settings.py    # 메인 설정
│   │   ├── urls.py        # URL 라우팅
│   │   └── wsgi.py        # WSGI 설정
│   ├── apps/              # Django 앱들
│   │   ├── accounts/      # 사용자 관리
│   │   ├── customers/     # 고객 관리
│   │   ├── contracts/     # 계약 관리
│   │   └── sites/         # 현장 관리
│   ├── static/            # 정적 파일
│   ├── media/             # 미디어 파일
│   ├── templates/         # 템플릿
│   └── manage.py          # Django 관리 스크립트
├── docs/                  # 프로젝트 문서
│   ├── DEVELOPMENT_PLAN_TEMPLATE.md
│   └── API.md
├── docker-compose.yml     # Docker Compose 설정
├── Dockerfile             # Docker 이미지 정의
└── requirements.txt       # Python 의존성
```

## 🧪 테스트

### 테스트 실행
```bash
# 모든 테스트 실행
docker exec msquare_web python manage.py test

# 특정 앱 테스트
docker exec msquare_web python manage.py test apps.customers

# 커버리지 포함 테스트
docker exec msquare_web coverage run --source='.' manage.py test
docker exec msquare_web coverage report
```

### 테스트 작성 가이드라인
- 모든 모델에 대해 기본 CRUD 테스트 작성
- 비즈니스 로직에 대한 단위 테스트
- API 엔드포인트에 대한 통합 테스트
- 권한 및 보안 관련 테스트

## 📊 개발 진행 상황

현재 개발 단계를 확인하려면 [CLAUDE.md](./code/CLAUDE.md)를 참고하세요.

### 로드맵
- [x] **Phase 0**: 프로젝트 초기 설정 및 계획 수립
- [ ] **Phase 1**: 기초 설정 및 사용자 권한 시스템
- [ ] **Phase 2**: 핵심 데이터 모델 구현
- [ ] **Phase 3**: 어드민 인터페이스 최적화
- [ ] **Phase 4**: 고급 기능 및 성능 최적화

## 🔧 개발 도구

### 권장 IDE 설정
- **VS Code**: Python, Django 익스텐션
- **PyCharm**: Django 프로젝트 설정

### 코드 품질 도구
```bash
# Linting
flake8 .

# 코드 포맷팅
black .

# Import 정렬
isort .
```

## 📚 문서

- [개발 계획서](./code/CLAUDE.md)
- [개발계획서 템플릿](./docs/DEVELOPMENT_PLAN_TEMPLATE.md)
- [API 문서](./docs/API.md) (추후 추가)
- [배포 가이드](./docs/DEPLOYMENT.md) (추후 추가)

## 🤔 FAQ

<details>
<summary>Docker 컨테이너가 실행되지 않아요</summary>

1. Docker Desktop이 실행 중인지 확인
2. 포트 충돌 확인 (8000, 3306)
3. `docker-compose down && docker-compose up --build` 실행
</details>

<details>
<summary>데이터베이스 연결 오류가 발생해요</summary>

1. MySQL 컨테이너 상태 확인: `docker-compose ps`
2. 데이터베이스 설정 확인: `config/settings.py`
3. 컨테이너 재시작: `docker-compose restart db web`
</details>

## 🙋‍♂️ 지원 및 기여

### 기여하기
1. 이 저장소를 Fork
2. 기능 브랜치 생성 (`git checkout -b feature/amazing-feature`)
3. 변경사항 커밋 (`git commit -m 'feat: Add amazing feature'`)
4. 브랜치에 Push (`git push origin feature/amazing-feature`)
5. Pull Request 생성

### 도움이 필요하신가요?
- 🐛 버그 리포트: [Issues](https://github.com/[username]/msquare/issues) 
- 💬 질문 및 토론: [Discussions](https://github.com/[username]/msquare/discussions)
- 📧 직접 연락: [이메일](mailto:developer@example.com)

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참고하세요.

---

<div align="center">
  Made with ❤️ by <a href="https://github.com/[username]">개발팀</a>
</div>