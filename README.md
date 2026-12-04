# PoE Cache Clear

**Path of Exile 1 & 2 (카카오게임즈 클라이언트)** 신규 리그 오픈 대비 구버전 캐시 및 셰이더 일괄 정리 유틸리티 배포 저장소입니다.

---

## 📥 다운로드 및 실행 방법

1. 우측 **[Releases](https://github.com/Hinori/PoE_CacheClear/releases/latest)** 페이지에서 최신 버전의 **`PoE_CacheClear.exe`** 단일 파일을 다운로드합니다.
2. 별도 설치 과정 없이 `PoE_CacheClear.exe`를 실행합니다.
   - *(Windows SmartScreen 안내 창이 표시될 경우 `추가 정보` → `실행`을 선택하세요.)*

---

## ✨ 주요 기능

- **실행 중 클라이언트 자동 차단**: PoE 1 / PoE 2 게임 및 런처가 실행 중일 때는 파일 손상을 막기 위해 삭제를 원천 차단합니다.
- **PoE 1 / PoE 2 개별 탭 분리**: 원하는 게임의 캐시와 셰이더만 독립적으로 선택해 정리할 수 있습니다.
- **설치 및 캐시 경로 자동 인식**: 카카오게임즈(`SOFTWARE\KakaoGames` / `C:\Kakaogames\...`) 및 구버전 다음게임즈(`SOFTWARE\DaumGames` / `C:\Daum Games\...`), Windows 설치 제거 레지스트리를 모두 자동 탐색하며, `%LOCALAPPDATA%\Path of Exile [2]` 기본 경로 및 `production_Config.ini`의 커스텀 `cache_directory`를 자동 인식합니다 (`Minimap`, `MOTDCache`, `ShopImages`, `DailyDealCache`, `Countdown`, `Shaders`, `Pipelines` 등).
- **필수 파일 4중 보호 가드**: 사전 패키징 셰이더(`*.packed`), 게임 리소스(`Content.ggpk`, `Bundles2`), 설정 파일(`*.ini`), 아이템 필터(`*.filter`, `*.mp3`) 등은 코드 레벨에서 절대 삭제되지 않도록 보호됩니다.
- **선택적 로그 관리**: `KakaoClient.txt` 초기화는 기본 미체크 상태이며, 사용자가 직접 선택했을 때만 동작합니다(`.bak` 백업 보관 옵션 지원).
- **자동 업데이트 안내 및 실시간 규칙 동기화**: 프로그램 실행 시(또는 우측 상단 `[업데이트 확인]` 클릭 시) 최신 릴리즈 버전과 본 저장소의 최신 `rules.json` 캐시 규칙을 CDN 지연 없이 실시간으로 확인하여 안내·반영합니다.
