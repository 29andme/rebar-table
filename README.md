# 철근 길이표 (rebar-table)

DXF 도면의 철근 길이를 자동으로 측정해 **철근 길이표**를 만들어 주는 웹 페이지입니다. (`표양식.dxf` 양식 그대로)

- 라이브: https://29andme.github.io/rebar-table/
- 입력: DXF 파일의 `ENTITIES` 섹션 — `LINE`, `LWPOLYLINE`(bulge 포함), `POLYLINE`(+`VERTEX`), `ARC`의 길이를 레이어별로 계산
- 출력 1: 캐드에 붙여넣기용 **DXF** (AC1021 / R2007, UTF-8 · 레이어 `0`, `0. TEX`, `BOM-REINFORCEMENT` · 원점 (0,0))
- 출력 2: 엑셀용 **CSV** (UTF-8 BOM)
- 모든 계산은 브라우저 안에서만 동작합니다(서버·외부 요청 없음).
