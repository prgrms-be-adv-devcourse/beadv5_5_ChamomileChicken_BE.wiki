### 

# 1. Issue Convention

## Issue 생성 규칙

- 모든 작업은 **Issue 생성 후 진행**
- 작업 단위별로 Issue 생성
- 기능/버그/리팩토링 목적을 명확히 작성
- Label과 작업 내용을 일치시킨다.

---

## Issue Label 종류

| Label | 설명 |
|---|---|
| feature | 새로운 기능 |
| fix | 버그 수정 |
| hotfix | 긴급 수정 |
| refactor | 리팩토링 |
| deploy | 배포 |
| chore | 기타 작업 |
| test | 테스트 |

---

## Issue Template

```yaml
name: "Feature"
description: "새로운 기능 추가"
title: "feature: "
labels: ["feature"]

body:
  - type: input
    id: branch_keyword
    attributes:
      label: "Branch keyword"
      description: "브랜치 키워드 (예: login-api, user-create)"
      placeholder: "login-api"
    validations:
      required: true

  - type: textarea
    id: description
    attributes:
      label: "이슈 설명"
      description: "구현할 내용 / 요구사항 / 배경"
      placeholder: |
        예)
        - user crud 구현
        - 회원가입/로그인 API 추가
    validations:
      required: true
```

---

## Issue 작성 항목

### 📄 설명
- 구현할 기능 설명
- 요구사항 및 배경 작성

### ✅ TO-DO-LIST
- 가능한 세분화하여 체크박스로 작성

예시:

```md
- [ ] 회원가입 API 구현
- [ ] JWT 발급 로직 추가
- [ ] 예외 처리 구현
- [ ] 테스트 코드 작성
```

### 🤔 고민해볼 점
- 설계 고민 사항
- 예외 처리
- 성능 이슈
- 구조 개선 포인트 등

### 🙋🏻 참고 자료
- 참고 링크
- 문서
- API 명세 등

---

# 2. Branch Convention

## Branch 전략

- `main`
  - 배포 브랜치

- `dev`
  - 개발 브랜치

- 모든 작업은 `dev` 브랜치를 기준으로 진행한다.

---

## Branch 생성 규칙

```text
{prefix}/{package-name}/{branch-keyword}/{issue-number}
```

### 구성 요소

| 항목 | 설명 |
|---|---|
| prefix | 이슈 라벨명 |
| package-name | 작업 대상 모듈 |
| branch-keyword | 작업 키워드 |
| issue-number | 이슈 번호 |

---

## Prefix 종류

- `feature`
- `fix`
- `refactor`
- `chore`
- `test`
- `deploy`
- `hotfix`

---

## Branch 예시

```bash
feature/user/login/12
fix/payment/validation-error/18
refactor/order/service-split/23
```

---

## 작업 흐름

```text
Issue 생성
    ↓
dev 기준 branch 생성
    ↓
기능 개발
    ↓
PR 생성 (target: dev)
    ↓
Merge 후 branch 삭제
    ↓
배포 시 dev → main merge
```

---

# 3. Commit Convention

## Commit 규칙

- Udacity Convention 사용
- 기능 단위로 commit 작성
- 제목은 간결하게 작성

---

## Commit Format

```md
feat: commit 핵심 내용

---
body -> 해결 내용(필요한 경우 이유 설명)
- 1번 기능 구현
- 2번 기능 구현
---

Closes: #이슈번호
See also: #이슈번호
Co-authored-by: 이름 <이메일>
```

---

## Commit Prefix

| Prefix | 설명 |
|---|---|
| feat | 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 작업 |
| refactor | 리팩토링 |
| hotfix | 긴급 수정 |
| test | 테스트 |
| chore | 기타 작업 |
| style | 코드 스타일 수정 |
| build | 의존성/빌드 관련 |
| ui/ux | UI 관련 |

---

## Commit 예시

```bash
feat: 회원가입 API 구현

---
- 회원가입 API 추가
- 비밀번호 암호화 적용
- JWT 발급 로직 구현
---

Closes: #12
```

---

# 4. Pull Request Convention

## PR 작성 규칙

- PR 템플릿 사용 필수
- 리뷰어를 배려하여 상세히 작성
- 제목 형식:

```text
브랜치명 : PR 요약
```

예시:

```text
feature/user/login/12 : 로그인 API 구현
```

---

## PR Template

```md
## 관련 이슈
- Close #

## 변경 요약
-
-

## 주요 변경점
-

## 테스트
- [ ] 로컬 실행 확인
- [ ] 테스트 통과
- [ ] Postman/Swagger 확인

## 리뷰 포인트
-
```

---

## 리뷰 규칙

- 리뷰는 24시간 내 진행
- 연관 모듈 작업자에게 리뷰 요청
- 연관 모듈이 없을 경우 요일병 담당자에게 리뷰 요청

---

# 5. Merge Convention

## Merge 전략

- merge commit 제목/내용은 기본값 사용

---

## Merge 흐름

```text
feature branch
    ↓
dev merge
    ↓
main merge (배포 시)
```

---

# 6. Label Convention

## Label 목록

| Label | 설명 |
|---|---|
| feature | 새로운 기능 |
| hotfix | 긴급 수정 |
| fix | 버그 수정 |
| refactor | 리팩토링 |
| deploy | 배포 |
| chore | 기타 작업 |
| test | 테스트 |

---

## Label 설정 예시

```js
const labels = [
  { name: 'feature',  color: '0e8a16', description: '새로운 기능' },
  { name: 'hotfix',   color: 'b60205', description: '긴급 수정' },
  { name: 'fix',      color: '',       description: '수정' },
  { name: 'refactor', color: 'fbca04', description: '리팩토링' },
  { name: 'deploy',   color: '0052cc', description: '배포' },
  { name: 'chore',    color: 'fef2c0', description: '기타 작업' },
  { name: 'test',     color: '1d76db', description: '테스트' },
];
```