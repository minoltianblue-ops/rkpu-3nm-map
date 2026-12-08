# Ulsan Airport (RKPU) — 3 NM Micro-Voxel Map

울산공항(ICAO: `RKPU`, IATA: `USN`)과 반경 3 NM 영역을 고해상도 단일 판형 마이크로복셀로 구현한 인터랙티브 3D 웹 지도입니다.

- **라이브 보기**: https://minoltianblue-ops.github.io/rkpu-3nm-map/
- **주의**: 시각화 전용 산출물이며 실제 항공기 운항, 측량 또는 항법 판단에 사용할 수 없습니다.

## 주요 구성
- **범위 및 해상도**: ARP(`35°35′36″N 129°21′08″E`) 중심 반경 3 NM(`±5,556 m`), 6 m 네이티브 / 12 m 모션 LOD, 1 m 수직 해상도 (`×1` 기본 / `×2` 전환)
- **공항 배치**: 대한민국 eAIP AIRAC 2026-11-25 (`RKPU AD 2.2–2.19`, `AD CHART 2-1`) 기준 활주로 18/36(`2,000 × 45 m`), 유도로 A/B, 계류장 Spot 1–4, 항행안전시설(`VOR/DME USN`, `ILS 36 IULS`, `GP 36`), 접근등·PAPI·비행장등대
- **청사 단지**: V-World 건물통합정보·연속지적도·항공사진 및 건축물대장 기반 여객청사·팔각 관제탑·탑승교 2기·북측동·운영 부속동·신검문소·소방대·주차장·소방차 마이크로복셀 모델
- **반경 2 NM 실측 시가지**: V-World 건물통합정보 기반 반경 2 NM 주변 건물 25,970동(1 NM + 1~2 NM 고리: 송정지구·화봉동·진장유통단지·효문공단·남외/학성·호계/농소 등) 및 0.5 m 정밀 랜드마크 10곳(울산북구청·농수산물종합유통센터·세영이노세븐 지식산업센터·한국폴리텍대학 울산캠퍼스·울산북부경찰서·북구문화예술회관·울산종합운동장·진장유통단지몰·코스트코 울산점·홈플러스 울산점)
- **주변 지형**: 동천강·태화강 수계 및 교량, 무룡산·동대산맥 지형, 울산 북구·중구 시가지 및 산업단지

## 출처 및 라이선스
- 대한민국 항공정보포털시스템(KOCA AIM) eAIP RKPU (AIRAC 2026-11-25)
- 지형 표고: Mapzen / AWS Terrain Tiles (Skadi SRTM 1″)
- 토지피복: ESA WorldCover 2021 v200 (© ESA WorldCover project 2021 / Copernicus Sentinel data, CC BY 4.0)
- 도로·수계: © OpenStreetMap contributors (ODbL 1.0)
- 건축물 외곽선·지적·항공사진: 국토교통부 V-World / 건축물대장 표제부 (공공데이터포털)
- 3D 렌더링: Three.js (MIT License, HTML 번들 내 전문 포함)
