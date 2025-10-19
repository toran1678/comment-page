# 🚀 Giscus 댓글 시스템 테스트 페이지

GitHub Pages용 Giscus 댓글 시스템을 테스트하기 위한 간단한 페이지입니다.

## 📋 기능

- Giscus 댓글 시스템 통합
- 반응형 디자인
- 한국어 지원
- 깔끔한 UI/UX

## ⚙️ 설정 방법

### 1. GitHub 저장소 설정

1. **Discussions 활성화**
   - GitHub 저장소에서 `Settings` → `Features` → `Discussions` 체크박스 활성화

2. **Giscus 앱 설치**
   - [Giscus GitHub App](https://github.com/apps/giscus) 방문
   - `Install` 버튼 클릭하여 저장소에 설치

### 2. Giscus 설정

1. [Giscus 설정 페이지](https://giscus.app/ko) 방문

2. 다음 정보를 입력:
   - **Repository**: `YOUR_USERNAME/YOUR_REPO`
   - **Category**: `General` (또는 원하는 카테고리)
   - **Mapping**: `pathname`
   - **Theme**: `preferred_color_scheme`
   - **Language**: `ko`

3. 생성된 스크립트에서 다음 값들을 복사:
   - `data-repo-id`
   - `data-category-id`

### 3. 코드 수정

`index.html` 파일에서 다음 부분을 수정:

```html
<script src="https://giscus.app/client.js"
        data-repo="YOUR_USERNAME/YOUR_REPO"          <!-- 실제 저장소명으로 변경 -->
        data-repo-id="YOUR_REPO_ID"                  <!-- Giscus에서 제공하는 ID로 변경 -->
        data-category="General"
        data-category-id="YOUR_CATEGORY_ID"          <!-- Giscus에서 제공하는 ID로 변경 -->
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="ko"
        crossorigin="anonymous"
        async>
</script>
```

### 4. GitHub Pages 배포

1. 변경사항을 GitHub에 푸시
2. 저장소 설정에서 GitHub Pages 활성화
3. `main` 브랜치에서 배포

## 🎨 커스터마이징

### 테마 변경
`data-theme` 속성을 다음 중 하나로 변경:
- `light` - 라이트 테마
- `dark` - 다크 테마
- `preferred_color_scheme` - 시스템 설정에 따라 자동 변경

### 언어 변경
`data-lang` 속성을 다음 중 하나로 변경:
- `ko` - 한국어
- `en` - 영어
- `ja` - 일본어
- 기타 지원 언어

## 📁 파일 구조

```
chat-page/
├── index.html          # 메인 페이지
└── README.md          # 설정 가이드
```

## 🔧 문제 해결

### 댓글이 표시되지 않는 경우
1. GitHub Discussions가 활성화되어 있는지 확인
2. Giscus 앱이 설치되어 있는지 확인
3. `data-repo-id`와 `data-category-id`가 올바른지 확인
4. 브라우저 개발자 도구에서 콘솔 오류 확인

### 스타일링 문제
- CSS는 `index.html` 파일 내부에 포함되어 있습니다
- 필요에 따라 별도 CSS 파일로 분리 가능

## 📚 참고 자료

- [Giscus 공식 문서](https://giscus.app/ko)
- [GitHub Discussions 가이드](https://docs.github.com/en/discussions)
- [GitHub Pages 가이드](https://pages.github.com/)

## 📄 라이선스

MIT License
