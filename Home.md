## ✔️ 실행 가이드 
- node version(docker): `18.12.1`  
- nuxt: `^3.6.5`

| 명령어 | 내용 |
| - | - |
| `yarn local` | API(dev), Front(local)로 실행 |
| `yarn dev` | API(dev), Front(dev)로 실행 |
| `yarn prod` | API(prod), Front(prod)로 실행 | 
| `yarn build:dev` | API(dev), Front(dev)로 빌드 | 
| `yarn build` | API(prod), Front(prod)로 빌드 | 

*SSR 배포하므로 `yarn generate` 명령어 사용하지 않음 

## ✔️ 작업 규칙 

### 커밋 메시지 규칙
type(branch): 작업 내용 _(ex. feat(feature/mypage): API 연결_
```
feat : 새로운 기능에 대한 커밋
fix : 버그 수정, 간단한 부분 수정에 대한 커밋 
style : CSS styling 수정에 관한 커밋

build : 빌드 관련 파일 수정에 대한 커밋
chore : 그 외 자잘한 수정에 대한 커밋(rlxk qusrud)
ci : CI 관련 설정 수정에 대한 커밋
docs : 문서 수정에 대한 커밋

refac : 코드 리팩토링에 대한 커밋
test : 테스트 코드 수정에 대한 커밋
```

### 브랜치 및 PR 규칙
<image src="https://github.com/Docent-Inc/Docent-Android/assets/87323603/e1443c7a-18d8-439c-b94c-c4c26bf2a86e" width="50%" />

| 브랜치 | 내용 |
| - | - | 
| main | 배포 브랜치 |
| develop | 개발 단계에서 합치는 브랜치 |
| feature/… | 각 작업 브랜치 (develop에서 따서 시작) |
| hotfix | 급한 버그 수정 브랜치 (main에서 따서 main으로 머지) | 

- **feature → develop** : 개인 작업 내용 PR
   - 상대방의 review(comment) 확인 후, 본인이 Merge
- **develop → main** : 배포 시 PR
   - 날짜 - 내용 (ex. 231010 - 툴팁 수정) 