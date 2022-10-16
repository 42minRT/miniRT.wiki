# commit 규칙

1. commit의 기준
commit은 아래 커밋 타입에 맞게 commit들을 분리한다.

2. commit의 타입
> FEAT : 기능을 추가 또는 수정
> ENV: 개발 환경을 추가 또는 수정 (eslint 변경, dockerfile 변경 등)
> FIX : 버그를 해결
> DOCS : 문서를 수정 (README.md, swagger 변경)
> STYLE : 코드 스타일 변경 (prettier, npm run lint 등)
> REFACT : 코드를 리팩토링
> TEST : 테스트 코드를 추가 또는 수정
> MERGE: 풀 리퀘스트 머지할 경우
> CHORE: 단순오타
> RENAME: 폴더 이동, 폴더(파일)이름 변경
> WIP:  workgin in progress, 아직 진행중인 커밋