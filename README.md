# 온누리 (ONNURI) — 오늘의 한반도

적설과 구름, 노을과 밤불빛. 한반도의 오늘을 공중에서 내려다보는 3D 웹 지도입니다.

**라이브**: https://dxstudiobiz-oss.github.io/hanbando-sky/

## 기능

- **3D 지형 + 위성영상** — Mapterhorn/Re:Earth Terrain 고도(DEM)로 실제 산맥을 세우고, Esri World Imagery 위성영상을 입혔습니다. (MapLibre GL JS 4.7)
- **3D 건물** — OpenStreetMap 건물 데이터(VersaTiles · Shortbread)를 MapLibre `fill-extrusion`으로 세웠습니다. 도심 구역(줌 14 이상)으로 들어가면 높이 0에서 실제 높이까지 솟아오르고, 시각(낮/노을/밤)에 따라 벽 색·명암이 바뀝니다. '시간·표시' 패널의 **건물** 슬라이더로 켜고 끌 수 있습니다.
- **시각 슬라이더 (00:00–24:00)** — 태양 위치를 계산해 하늘색·대기·그림자 방향이 시각에 맞춰 바뀝니다. 일출·일몰 표시, 일몰 무렵 태양 광휘.
- **적설/구름/도시 불빛/별빛 슬라이더** — 적설은 고도 데이터(DEM)로 산줄기부터 덮이고, 구름·불빛·별은 연출 레이어입니다. 도시 불빛은 한국·동북아·유럽·미주·오세아니아 주요 도시를 포함합니다(70여 곳).
- **장소 프리셋** — 국내: 서울·한강(잠실), 설악산, 제주 한라산, 백두산, 독도. 세계: 후지산·도쿄, 스위스 알프스, 뉴욕 맨하탄, 도쿄·신주쿠, 파리·센강, 그랜드캐니언. 높이 프리셋(산 가까이 / 비행기 / 우주). 도심 프리셋은 3D 건물이 보이는 줌(14.4)으로 맞춰져 있습니다.
- **항로 비행** — 김포→제주, 서울→설악산, 김포→부산, 서울→독도, 인천→도쿄, 인천→파리, 인천→뉴욕 경로를 따라가는 카메라 비행과 HUD(고도·속도·위경도·방위·경과).
- **자동 감상** — 장면을 자동으로 넘기는 모드.
- **공유** — 현재 위치·각도·시각이 담긴 URL.
- **앱 임베드(WebView)** — `?embed=1` 로 열면 UI 없이 3D 뷰만 뜨고, `window.ONNURI` 로 앱에서 카메라·시각·항로를 제어할 수 있습니다.

## 앱 임베드 API

```
https://dxstudiobiz-oss.github.io/hanbando-sky/?embed=1
```

`?embed=1` 또는 `?ui=minimal` — 헤더·독·패널·HUD 를 모두 숨기고 3D 뷰만 표시합니다.

```js
// 특정 좌표로 이동 (경도/위도 순서 아님!)
ONNURI.flyTo(lat, lng, zoom, pitch, bearing);

// 시각(자정 기준 분) 설정 — 0~1439
ONNURI.setTime(minutes);

// 두 좌표 사이 항로 비행
ONNURI.flyRoute(fromLat, fromLng, toLat, toLng, { from:'인천', to:'파리', name:'인천 → 파리' });

ONNURI.stop();      // 비행/자동감상 정지
ONNURI.getState();  // { lat, lng, zoom, pitch, bearing, minutes, flying }
ONNURI.ready;       // 지도 로드 여부 (boolean)
```

웹페이지(WebView) 쪽에서 `window.ONNURI.ready` 를 폴링하거나, `load` 이후 바로 호출하면 됩니다.

## 데이터

| 용도 | 출처 |
|---|---|
| 지형(고도) | Mapterhorn (Re:Earth Terrain) raster-dem |
| 위성 영상 | Esri World Imagery |
| 3D 건물 | OpenStreetMap 건물 데이터 (VersaTiles · Shortbread) — 줌 14 이상 |
| 현재 기상 | Open-Meteo (기온·운량·적설깊이·풍속) |
| 지도 엔진 | MapLibre GL JS 4.7 |

구름·도시 불빛·별, 비행 고도·속도는 보기 위한 **연출**이며 관측값 재현이 아닙니다. 적설은 고도 기반 표현으로 실제 적설 관측과 다를 수 있습니다.

© DX Studio
