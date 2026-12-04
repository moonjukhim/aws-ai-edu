---
inclusion: fileMatch
fileMatchPattern: "public/**/*.{html,css}"
---
# 화면 스타일 가이드 (public/ 파일을 편집할 때만 적용)

- 반드시 `public/assets/style.css` 의 토큰을 쓴다. 새 색상을 하드코딩하지 않는다.
  - 배경 `--bg #FFF8EF`, 카드 `--surface #FFFFFF`, 글자 `--ink #2D2A32`
  - 주요 버튼 `--primary #FF7A4D`, 보조/포커스 `--teal #1F9E8F`, 위험 `--urgent #D6453D`
- 글꼴: Pretendard, 기본 18px. 학생 화면 버튼은 높이 48px 이상(손가락 터치).
- 모서리 20px 카드, 부드러운 그림자. 이모지는 감정 표현에만 쓴다.
- 접근성: 모든 버튼에 텍스트 또는 aria-label, 선택 상태는 `aria-pressed`, 결과 영역은 `aria-live="polite"`. 명도 대비 4.5:1 이상.
- 반별 색: 5-1 `#FF7A4D`, 5-2 `#1F9E8F`, 5-3 `#6C63D9`.
