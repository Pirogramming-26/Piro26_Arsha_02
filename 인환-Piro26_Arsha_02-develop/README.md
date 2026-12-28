# Piro26_Arsha_02
반응형 웹 디자인 협업 실습1

[Arsha](https://bootstrapmade.com/demo/Arsha/) 페이지를 HTML과 CSS만으로 만드는 팀 과제입니다. JS와 외부 라이브러리는 쓰지 않습니다.

## 폴더 구조

```
index.html        모든 섹션이 들어가는 페이지
css/reset.css     브라우저 기본 스타일 초기화
css/common.css    색, 글꼴, 가운데 정렬 상자, 섹션 제목
css/섹션이름.css   섹션별 스타일
fonts/            글꼴 파일
images/섹션이름/   섹션별 이미지
```

## 작업 규칙

- 브랜치: `develop`에서 `feat/#이슈번호-섹션이름`을 만들어 작업
- 커밋: `type(scope): 설명` (예: `feat(about): 섹션 HTML 구조 추가`)
- PR: `develop`으로 올리고 Approve 1개 이상 받은 뒤 작성자가 머지
- `index.html`에서는 자기 섹션의 시작과 끝 주석 사이만 수정
- class 이름은 섹션 이름으로 시작 (예: `.about-list`)
- `reset.css`와 `common.css`는 팀원에게 말한 뒤 별도 PR로 수정
