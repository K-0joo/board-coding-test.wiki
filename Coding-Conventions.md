## Welcome to the Coding Conventions Info Docs

### 👩‍🌾 Branch Convention
| git-flow 브렌치 종류 | 내용 |
|----------------------|------|
| main | 제품으로 출시될 수 있는 브랜치 |
| dev | 다음 출시 버전을 개발하는 브랜치 |
| feat | 새로운 기능을 개발하는 브랜치 |
| fix | 버그를 수정하는 브랜치 |
| docs | 문서를 수정하는 브랜치 |
| style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우에 사용하는 브랜치 |
| refactor | 코드 리팩토링 시 사용하는 브랜치 |
| chore | 패키지 매니저 수정, 그 외 기타 수정하는 브랜치 ex) .gitignore |

- 예시 : `feat/기능` => `feat/login` 
- 한 커밋에는 한 가지 문제만!

</br>
</br>
</br>

### 📟 Commit Convention
| 커밋 종류 | 내용 |
|----------|------|
| feat | 새로운 기능을 추가 |
| fix | 버그 수정 |
| design | 버그 수정 |
| !hotfix | 급하게 치명적인 버그를 고쳐야 하는 경우 |
| style | 코드 포맷 변경, 세미콜론 누락, 코드 수정이 없는 경우 |
| refactor | 프로덕션 코드(실제로 사용하는 코드) 리팩토링 | 
| comment |  필요한 주석 추가 및 변경 |
| docs | 문서 수정 |
| test | 테스트 코드, 리펙토링 테스트 코드 추가. 프로덕션 코드 변경 없음 |
| chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트. 프로덕션 코드 변경 없음 |

</br>
</br>
</br>

### 🐱‍💻 Issue Convention

<details>
  <summary>이슈 컨벤션</summary>


  ---
  name: issue template 

</br>

  about: Suggest an idea for this project 

</br>

  title: '' 

</br>

  labels: '' 

</br>

  assignees: '' 

</br>

  ---

### Issue 타입(하나 이상의 Issue 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 기능 수정
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 상세 내용


</details>

</br>
</br>
</br>

### 🐱‍💻 Pull Request Convention

<details>
  <summary>PR 컨벤션</summary>

## Issue
- #

## PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 기능 수정
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

## 반영 브랜치
ex) feat/login -> dev

## 변경 사항

## 테스트 결과

### Request
```java
HTTP : 
URL: 
```

### Response : 성공시

### Response : 실패시


</details>