# JohnEdit (Beta)

**macOS · Windows 100% 오프라인 초경량 텍스트 편집기 · 오프라인 마크다운 회의록 · 5초 한 줄 업무 로그 허브**

인터넷이나 계정 로그인 없이 순수 로컬 파일(`.txt`, `.md`)로 빠르게 편집·기록하고, 노션(Notion)으로 매끄럽게 옮길 수 있는 데스크톱 에디터입니다.

## 다운로드

우측 **Releases** 탭에서 최신 설치 파일을 내려받을 수 있습니다.

- **macOS (Apple Silicon):** `JohnEdit Beta_x.x.x-beta_aarch64.dmg`
- **Windows:** 베타 2차 빌드 예정

> **macOS 최초 실행 안내 (Beta 미서명 빌드)**
> Apple 공증 전 베타 버전은 최초 실행 시 보안 안내가 표시될 수 있습니다. 이 경우 `시스템 설정 > 개인정보 보호 및 보안` 하단의 **확인 없이 열기**를 선택해 실행하세요.

## 주요 기능

- **EditPlus 감성의 고속 편집 (CodeMirror 6):** 줄 번호, 11개 언어 구문 강조, 정규식 찾기/바꾸기, 다중 커서, **열 선택(`Alt + Drag`)**, 키보드 매크로 녹화/재생
- **인코딩 & 한글 완벽 처리:** `UTF-8`, `UTF-8 BOM`, `EUC-KR` 자동 감지 및 전환, `LF`/`CRLF` 전환, macOS 한글 자모 분리(`NFD → NFC`) 원클릭 복구
- **폴더 병렬 검색·치환:** Rust(`walkdir` + `rayon` + `regex`) 기반 초고속 다중 파일 검색 및 일괄 치환
- **오프라인 마크다운 회의록 & 노션 연동:** 실시간 분할 미리보기, 클립보드 이미지 자동 저장(`notes/assets/`), 서식 유지 **노션용 복사**
- **5초 한 줄 업무 로그:** 전역 단축키(`Cmd/Ctrl + Shift + L`) 또는 앱 내(`Cmd/Ctrl + J`)로 즉시 기록 후 주간·월간 마크다운 보고서 자동 집계
- **100% 로컬 저장 (Hot Exit):** 모든 데이터는 `~/Documents/JohnEdit/`에 순수 텍스트로 저장되며, 저장하지 않은 탭도 재실행 시 자동 복구됩니다.

## 버전 정책

- **베타 개발판:** `0.5.x-beta` (버그 수정·보정), `0.6.0-beta` ~ `0.9.0-beta` (주요 기능 추가)
- **정식 배포판:** `1.0.0` (macOS · Windows 통합 검증 완료 시)

## John 시리즈

- `WinM-John` · `JohnView` · `JohnShot` · `JohnEdit`
- 소스 저장소: `https://github.com/johnkaiser119/texteditor`
