---
inclusion: always
---
# 폴더 구조

```
public/            화면 (index.html 학생, teacher.html 교사, friend.html 상담친구, assets/style.css)
lib/core.js        감정 정의 · 저장 · 분석(추이, 주의 학생) · CSV 변환
lib/friend.js      규칙 기반 상담친구 (로컬 연습용)
mcp/maeum-mcp.js   Kiro용 MCP 서버 (stdio)
scripts/           샘플 데이터 생성, CSV 내보내기, 개인정보 점검
data/              entries.json, students.json
quick/             Amazon Quick 업로드용 CSV
.kiro/             steering, hooks, specs, settings/mcp.json
```
새 화면은 `public/` 에, 새 분석 함수는 `lib/core.js` 에 추가한다.
