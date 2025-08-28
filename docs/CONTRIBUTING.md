# 기여 가이드

M-Square 프로젝트에 기여해주셔서 감사합니다! 이 가이드는 효과적인 협업을 위한 규칙과 절차를 설명합니다.

## 🚀 기여하기 전에

### 1. 환경 설정
```bash
# 1. Fork 후 클론
git clone https://github.com/[your-username]/msquare.git
cd msquare

# 2. upstream 저장소 추가
git remote add upstream https://github.com/[original-owner]/msquare.git

# 3. 개발 환경 설정
docker-compose up -d
docker exec msquare_web python manage.py migrate
```

### 2. 개발 워크플로우
```bash
# 1. 최신 코드 동기화
git checkout main
git pull upstream main

# 2. 새 브랜치 생성
git checkout -b feature/your-feature-name

# 3. 개발 진행
# ... 코드 작성 및 테스트 ...

# 4. 변경사항 커밋
git add .
git commit -m "feat: 새로운 기능 추가"

# 5. 본인 저장소에 푸시
git push origin feature/your-feature-name

# 6. Pull Request 생성
```

## 📝 커밋 메시지 규칙

### 형식
```
<타입>(<범위>): <제목>

<본문 (선택사항)>

<푸터 (선택사항)>
```

### 타입
- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 변경
- `style`: 코드 포맷팅 (기능 변경 없음)
- `refactor`: 코드 리팩터링
- `test`: 테스트 추가/수정
- `chore`: 빌드, 설정 등

### 예시
```bash
feat(customer): 고객 검색 기능 추가

- 이름, 연락처 기반 실시간 검색
- 페이지네이션 적용
- 검색 히스토리 저장

Closes #123
```

## 🔍 코드 리뷰 체크리스트

### 자기 점검
- [ ] 코드가 요구사항을 충족하는가?
- [ ] 테스트가 작성되었는가?
- [ ] 에러 처리가 적절한가?
- [ ] 성능 이슈가 없는가?
- [ ] 보안 취약점이 없는가?

### 리뷰어 체크포인트
- [ ] 코드 가독성 및 유지보수성
- [ ] Django 모범 사례 준수
- [ ] 데이터베이스 최적화
- [ ] 에러 처리 및 로깅
- [ ] 보안 및 권한 관리

## 🧪 테스트 가이드라인

### 테스트 작성 원칙
1. **모든 새로운 코드는 테스트 포함**
2. **기존 테스트 깨뜨리지 않기**
3. **의미 있는 테스트 작성**

### 테스트 실행
```bash
# 전체 테스트
python manage.py test

# 특정 앱 테스트
python manage.py test apps.customers

# 커버리지 확인
coverage run --source='.' manage.py test
coverage report
coverage html
```

### 테스트 구조
```python
from django.test import TestCase
from django.contrib.auth import get_user_model
from apps.customers.models import Customer

class CustomerModelTest(TestCase):
    def setUp(self):
        self.user = get_user_model().objects.create_user(
            username='testuser',
            password='testpass123'
        )
    
    def test_customer_creation(self):
        customer = Customer.objects.create(
            name='테스트 고객',
            phone='010-1234-5678',
            created_by=self.user
        )
        self.assertEqual(customer.name, '테스트 고객')
        self.assertTrue(customer.is_active)
```

## 📋 이슈 및 버그 리포트

### 버그 리포트 템플릿
```markdown
## 🐛 버그 설명
간단하고 명확한 버그 설명

## 🔍 재현 단계
1. [첫 번째 단계]
2. [두 번째 단계]
3. [세 번째 단계]

## ✅ 예상 동작
예상했던 동작에 대한 설명

## ❌ 실제 동작
실제로 발생한 동작에 대한 설명

## 🖼️ 스크린샷
가능하다면 스크린샷 첨부

## 🌍 환경
- OS: [예: macOS 12.0]
- 브라우저: [예: Chrome 95.0]
- Python: [예: 3.9.0]
- Django: [예: 4.2.14]

## ➕ 추가 컨텍스트
기타 관련 정보
```

### 기능 요청 템플릿
```markdown
## 🎯 기능 설명
원하는 기능에 대한 명확한 설명

## 💡 동기
이 기능이 필요한 이유와 해결하려는 문제

## 📋 상세 요구사항
- [ ] 요구사항 1
- [ ] 요구사항 2
- [ ] 요구사항 3

## 🎨 UI/UX 제안
가능하다면 UI 목업이나 와이어프레임

## 🔄 대안
고려해본 다른 해결책들

## ➕ 추가 컨텍스트
기타 관련 정보, 참고 자료
```

## 🎯 PR(Pull Request) 가이드라인

### PR 생성 전 체크리스트
- [ ] 브랜치명이 규칙에 맞는가?
- [ ] 커밋 메시지가 규칙에 맞는가?
- [ ] 모든 테스트가 통과하는가?
- [ ] 문서가 업데이트되었는가?
- [ ] 충돌이 없는가?

### PR 제목 및 설명
```markdown
## 📝 변경 사항
- 주요 변경사항 1
- 주요 변경사항 2

## 🎯 관련 이슈
Closes #123
Fixes #456

## 🧪 테스트
- [ ] 단위 테스트 작성/수정
- [ ] 통합 테스트 작성/수정
- [ ] 수동 테스트 완료

## 📸 스크린샷 (UI 변경 시)
Before: [이전 스크린샷]
After: [이후 스크린샷]

## ✅ 체크리스트
- [ ] 코드 리뷰 준비 완료
- [ ] 마이그레이션 파일 확인
- [ ] 성능 영향 검토
- [ ] 보안 검토 완료
```

## 🚨 보안 관련 기여

### 보안 이슈 발견 시
1. **공개적으로 이슈를 생성하지 말 것**
2. **security@example.com으로 비공개 이메일 발송**
3. **최소 7일간 공개 금지 (책임 있는 공개)**

### 보안 모범 사례
- 사용자 입력 검증 및 이스케이프
- SQL 인젝션 방지 (Django ORM 사용)
- XSS 방지 (템플릿 자동 이스케이프)
- CSRF 토큰 사용
- 민감 정보 로깅 금지

## 📚 코딩 스타일 가이드

### Python/Django 스타일
```python
# Good
class CustomerManager(models.Manager):
    def active_customers(self):
        return self.filter(is_active=True)

class Customer(models.Model):
    name = models.CharField(max_length=100)
    phone = models.CharField(max_length=20)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    objects = CustomerManager()
    
    class Meta:
        db_table = 'customers'
        ordering = ['-created_at']
    
    def __str__(self):
        return self.name
```

### HTML/CSS 스타일
```html
<!-- Good -->
<div class="customer-card">
    <h3 class="customer-name">{{ customer.name }}</h3>
    <p class="customer-phone">{{ customer.phone }}</p>
</div>
```

### JavaScript 스타일
```javascript
// Good
const CustomerService = {
    async fetchCustomers() {
        try {
            const response = await fetch('/api/customers/');
            return await response.json();
        } catch (error) {
            console.error('Failed to fetch customers:', error);
            throw error;
        }
    }
};
```

## 🏆 기여자 인정

### 기여 유형
- 💻 코드 기여
- 📖 문서 작성/개선
- 🐛 버그 리포트
- 💡 기능 제안
- 🎨 디자인/UI 개선
- 🧪 테스트 작성
- 🔍 코드 리뷰

### 기여자 목록
프로젝트에 기여한 모든 분들의 이름이 [CONTRIBUTORS.md](./CONTRIBUTORS.md)에 기록됩니다.

## ❓ 질문이나 도움이 필요한가요?

- 💬 [GitHub Discussions](https://github.com/[username]/msquare/discussions)
- 📧 이메일: [developer@example.com](mailto:developer@example.com)
- 📚 [프로젝트 Wiki](https://github.com/[username]/msquare/wiki)

---

다시 한번 기여해주셔서 감사드립니다! 🎉