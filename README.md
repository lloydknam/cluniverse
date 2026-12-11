# 클유니버스 · 클사무관의 AI Lab

세종정부청사 캠퍼스를 모티브로 만든 정책·재정·법령·통계 AI 워크스페이스입니다.

## 현재 구현

- 세종정부청사 형태의 인터랙티브 캠퍼스 메인 화면
- 중앙동 AI 비서, 재정·예산, 법령·국회, 국가통계, 정책연구, 문서지원, AI 데이터센터 등 7개 연구동
- 건물 선택 시 연구실 설명과 관련 도구·서비스 링크를 표시
- 국가법령 MCP, 국가통계 MCP, kordoc 오픈소스 프로젝트 안내
- 모바일 반응형 레이아웃
- 외부 서비스 링크 및 MCP 엔드포인트 안내

## 쇼케이스 통합

기존 `lloydknam/showcase`의 프로젝트 목록과 카드 설명을 클유니버스 안에 통합했습니다.

- 전체 프로젝트 아카이브: https://lloydknam.github.io/cluniverse/portfolio/
- 20개 프로젝트 카드 및 바로가기·GitHub 링크
- 썸네일·로고·아이콘 등 31개 이미지 자산
- PWA 매니페스트와 서비스 워커
- 원본 `showcase` 저장소는 보존하며 수정하지 않습니다.

## 공개 사이트

GitHub Pages 활성화 후 아래 주소에서 확인할 수 있습니다.

https://lloydknam.github.io/cluniverse/

## 배포 설정

GitHub 저장소 Settings → Pages → Build and deployment에서:
- Source: Deploy from a branch
- Branch: main
- Folder: / (root)

저장하면 GitHub Pages가 배포합니다.

## MCP 연결 안내

캠퍼스의 각 연구동에서 MCP 설정 예시를 확인하고 복사할 수 있습니다.

- 법령 MCP 원격 주소: `https://mcp.gomdori.app/law`
- 통계 MCP 원격 주소: `https://mcp.gomdori.app/stats`
- kordoc: Node.js 20 이상 환경에서 `npx -y kordoc setup` 또는 `npx -y kordoc mcp`

법령 MCP의 개인 법제처 OC 키는 본인이 발급받아 로컬 MCP 클라이언트 설정에 입력해야 합니다. API 키를 이 저장소나 브라우저 코드에 넣지 마세요. 통계 MCP의 인증·공개 서버 이용 조건은 원본 README를 확인하세요. kordoc은 현재 확인한 문서 기준으로 공개 원격 엔드포인트가 아닌 로컬 MCP 실행 방식으로 안내합니다.

## 다음 개발 단계

1. MCP 호출을 안전하게 중계할 서버리스 백엔드 구성
2. 서버 측 비밀키 관리와 사용자 인증
3. 중앙 AI 비서의 실제 질의·응답 및 도구 선택 연결
4. 법령·통계·문서 결과의 통합 검색과 출처·기준일 표시
5. 정책자료 라이브러리와 사용자별 작업공간

> 현재 공개 사이트는 캠퍼스 UI와 외부 도구 탐색 기능을 제공하는 첫 버전입니다. 실제 AI 호출과 MCP 도구 실행은 아직 연결되지 않았습니다.

## 참고 오픈소스

- [korean-law-mcp](https://github.com/chrisryugj/korean-law-mcp)
- [korean-stats-mcp](https://github.com/chrisryugj/korean-stats-mcp)
- [kordoc](https://github.com/chrisryugj/kordoc)

각 프로젝트의 소스코드와 라이선스 조건은 원본 저장소를 확인하세요. 본 저장소는 해당 프로젝트의 소스코드를 복제하지 않고 링크와 도구 설명만 제공합니다.
