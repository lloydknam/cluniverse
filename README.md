# 클유니버스 · 클사무관의 AI Lab

세종정부청사 캠퍼스를 모티브로 만든 정책·재정·법령·통계 AI 워크스페이스입니다.

## 현재 구현

- 세종정부청사 형태의 인터랙티브 캠퍼스 메인 화면
- 중앙동 AI 비서, 재정·예산, 법령·국회, 국가통계, 정책연구, 문서지원, AI 데이터센터 등 7개 연구동
- 건물 선택 시 연구실 설명과 관련 도구·서비스 링크를 표시
- 국가법령 MCP, 국가통계 MCP, kordoc 오픈소스 프로젝트 안내
- 모바일 반응형 레이아웃
- 외부 서비스 링크 및 MCP 엔드포인트 안내

## 공개 사이트

GitHub Pages 활성화 후 아래 주소에서 확인할 수 있습니다.

https://lloydknam.github.io/cluniverse/

## 배포 설정

GitHub 저장소 Settings → Pages → Build and deployment에서:
- Source: Deploy from a branch
- Branch: main
- Folder: / (root)

저장하면 GitHub Pages가 배포합니다.

## 다음 개발 단계

1. MCP 연결을 처리할 백엔드 또는 안전한 원격 MCP 게이트웨이 구성
2. 중앙 AI 비서의 실제 질의·응답 기능 연결
3. 법령·통계·문서 도구의 통합 검색 UI 구현
4. 사용자 인증과 개인 API 키의 서버 측 보관
5. 정책자료 라이브러리 및 대화별 근거 출처 표시

> 현재 공개 사이트는 캠퍼스 UI와 외부 도구 탐색 기능을 제공하는 첫 버전입니다. 실제 AI 호출과 MCP 도구 실행은 아직 연결되지 않았습니다.

## 참고 오픈소스

- [korean-law-mcp](https://github.com/chrisryugj/korean-law-mcp)
- [korean-stats-mcp](https://github.com/chrisryugj/korean-stats-mcp)
- [kordoc](https://github.com/chrisryugj/kordoc)

각 프로젝트의 소스코드와 라이선스 조건은 원본 저장소를 확인하세요. 본 저장소는 해당 프로젝트의 소스코드를 복제하지 않고 링크와 도구 설명만 제공합니다.
