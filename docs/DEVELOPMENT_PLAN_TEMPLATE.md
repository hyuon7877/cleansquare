# 개발계획서 템플릿

> GitHub 협업을 위한 표준 개발계획서 작성 가이드

## 📋 기본 정보

| 항목 | 내용 |
|------|------|
| **프로젝트명** | [프로젝트 이름] |
| **담당자** | [@GitHub아이디] |
| **생성일** | YYYY-MM-DD |
| **예상 완료일** | YYYY-MM-DD |
| **상태** | `계획중` / `진행중` / `완료` / `보류` |
| **우선순위** | `높음` / `보통` / `낮음` |

## 🎯 목표 및 범위

### 주요 목표
- [ ] 목표 1
- [ ] 목표 2  
- [ ] 목표 3

### 범위
#### 포함 사항
- 구현할 기능 1
- 구현할 기능 2

#### 제외 사항
- 현재 버전에서 제외할 기능
- 향후 버전으로 연기할 기능

## 🏗️ 아키텍처 및 기술 스택

### 기술 스택
```
Backend: Django 4.2.14, MySQL 8.0
Frontend: [예: HTML/CSS/JS, React, Vue 등]
Infrastructure: Docker, Docker Compose
CI/CD: [예: GitHub Actions]
```

### 데이터베이스 설계
```mermaid
erDiagram
    User ||--o{ Entity1 : "관계설명"
    Entity1 ||--o{ Entity2 : "관계설명"
```

## 📅 개발 단계 및 일정

### Phase 1: 기초 설정 (Week 1)
**복잡도: ⭐⭐ (중)**
- [ ] 작업 1 (담당자: @github-id, 기한: MM-DD)
- [ ] 작업 2 (담당자: @github-id, 기한: MM-DD)

**완료 조건:**
- [ ] 조건 1
- [ ] 조건 2

### Phase 2: 핵심 기능 구현 (Week 2-3)
**복잡도: ⭐⭐⭐ (상)**
- [ ] 작업 1 (담당자: @github-id, 기한: MM-DD)
- [ ] 작업 2 (담당자: @github-id, 기한: MM-DD)

**완료 조건:**
- [ ] 조건 1
- [ ] 조건 2

### Phase 3: 최적화 및 테스트 (Week 4)
**복잡도: ⭐⭐ (중)**
- [ ] 작업 1 (담당자: @github-id, 기한: MM-DD)
- [ ] 작업 2 (담당자: @github-id, 기한: MM-DD)

**완료 조건:**
- [ ] 조건 1
- [ ] 조건 2

## 🔧 개발 환경 및 도구

### 개발 환경 설정
```bash
# 프로젝트 클론 및 설정
git clone [repository-url]
cd [project-name]

# 환경 설정
docker-compose up -d
docker exec [container] python manage.py migrate
```

### 브랜치 전략
- `main`: 프로덕션 배포 브랜치
- `develop`: 개발 통합 브랜치
- `feature/[기능명]`: 기능 개발 브랜치
- `hotfix/[이슈명]`: 긴급 수정 브랜치

### 커밋 메시지 규칙
```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 변경
style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
refactor: 코드 리팩토링
test: 테스트 코드, 리팩토링 테스트 코드 추가
chore: 빌드 업무 수정, 패키지 매니저 수정
```

## 🧪 테스트 계획

### 테스트 범위
- [ ] 단위 테스트 (Unit Tests)
- [ ] 통합 테스트 (Integration Tests)
- [ ] 기능 테스트 (Functional Tests)
- [ ] 성능 테스트 (Performance Tests)

### 테스트 실행
```bash
# 모든 테스트 실행
python manage.py test

# 특정 앱 테스트
python manage.py test [app_name]

# 커버리지 확인
coverage run --source='.' manage.py test
coverage report
```

## 🚨 위험 요소 및 대응방안

| 위험 요소 | 영향도 | 발생 확률 | 대응방안 |
|-----------|---------|-----------|----------|
| 데이터 모델 복잡성 | 높음 | 중간 | 단계별 구현, 코드 리뷰 강화 |
| 성능 이슈 | 중간 | 낮음 | 부하 테스트, 쿼리 최적화 |
| 일정 지연 | 높음 | 중간 | 백업 계획, 범위 조정 |

## 📊 진행 상황 추적

### 전체 진행률
```
Phase 1: ████████████████████ 100% (완료)
Phase 2: ██████████░░░░░░░░░░ 50% (진행중)
Phase 3: ░░░░░░░░░░░░░░░░░░░░ 0% (대기)
```

### 주요 마일스톤
- [x] 2024-01-01: Phase 1 완료
- [ ] 2024-01-15: Phase 2 완료 목표
- [ ] 2024-01-30: Phase 3 완료 목표

## 📝 회고 및 개선사항

### 잘된 점
- 항목 1
- 항목 2

### 개선할 점
- 항목 1
- 항목 2

### 다음 프로젝트에 적용할 점
- 항목 1
- 항목 2

---

## 📚 참고 자료

- [Django 공식 문서](https://docs.djangoproject.com/)
- [프로젝트 Wiki](링크)
- [API 문서](링크)
- [관련 GitHub Issues](링크)

---

## 📞 연락처

- **프로젝트 매니저**: [@github-id](mailto:email@example.com)
- **기술 리더**: [@github-id](mailto:email@example.com)
- **Slack 채널**: #project-name

---

*이 문서는 [DEVELOPMENT_PLAN_TEMPLATE.md](./DEVELOPMENT_PLAN_TEMPLATE.md)를 기반으로 작성되었습니다.*