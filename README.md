# SIAPLAN 작품 지도

시아플랜건축사사무소 설계 작품을 실제 지도 위에 보여주는 정적 사이트입니다. (비공개)

- `index.html` : 지도 페이지 (MapLibre GL + OpenFreeMap 타일, 지도 키 불필요)
- `works.json` : 작품 189개 데이터 (이름, 용도, 위치, 개요, 좌표, 사진 경로)
- `img/` : 회사 홈페이지(siaplan.com)에서 내려받아 1400px로 줄인 작품 사진
- `logo.png` : 회사 CI (홈페이지 헤더 이미지)

좌표는 대부분 동·지구 단위 추정값입니다(`approx: true`).
로컬에서 보려면 이 폴더에서 `python3 -m http.server` 실행 후 http://localhost:8000 접속.
