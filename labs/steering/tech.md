---
inclusion: always
---
# 기술 규칙

- 런타임: **Node.js 18+ 표준 라이브러리만** 사용한다. npm 패키지를 추가하지 않는다. (수업 PC에서 `npm install` 없이 실행)
- 화면: 순수 HTML + CSS + 바닐라 JS. 프레임워크·빌드 도구 금지. 차트는 인라인 SVG로 그린다.
- 공통 로직은 `lib/core.js` 한 곳에만 둔다. 서버(`server.js`)와 MCP 서버(`mcp/maeum-mcp.js`)는 이 파일을 import 한다.
- 데이터 저장: `data/entries.json` (배열). 날짜는 `YYYY-MM-DD`(KST).
- Amazon Quick 연동용 CSV는 `scripts/export-csv.js` 로만 만든다 (UTF-8 BOM, 컬럼명 영문 snake_case).
- 실행: `node server.js` → http://localhost:3000
