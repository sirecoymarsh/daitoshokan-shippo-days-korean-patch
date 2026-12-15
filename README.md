# 대도서관의 양치기 ~방과 후 싯포 데이즈~ 한국어 패치

AUGUST 《大図書館の羊飼い ～放課後しっぽデイズ～》 2013년 일본어 Windows DVD판(BGI 1.580.1)용 한국어 패치입니다. 시나리오 3,217줄과 선택지, 시스템 문구, 그래픽을 한국어로 옮겼습니다. 실행하려면 원본 게임이 필요합니다.

**[패치 ZIP 다운로드](https://github.com/sirecoymarsh/daitoshokan-shippo-days-korean-patch/releases/download/dvd-ko-20261215/ShippoDays-KO-DVD-20261215.zip)** · [Transfer.it 미러](https://transfer.it/t/lMGveO4DgQrS) · [릴리스 기록](https://github.com/sirecoymarsh/daitoshokan-shippo-days-korean-patch/releases)

## 설치와 실행

1. ZIP을 풉니다. 일본어 원본 게임 폴더를 `패치 적용.cmd` 위로 끌어다 놓습니다. 더블클릭한 뒤 그 폴더의 `BGI.exe`를 골라도 됩니다. 압축을 푼 폴더 안에 `패치 결과` 폴더가 생깁니다.
2. 게임 설치 폴더를 복사해 두고, `패치 결과` 안의 파일을 모두 그 사본에 덮어씁니다.
3. 사본의 `ShippoDaysKR.exe`로 게임을 시작합니다.

게임 폴더에 `HoukagoShippoDays`라는 16바이트 파일이 있으면 원본 게임도 창이 뜬 직후 종료합니다. DVD 내용을 그대로 복사한 폴더가 이런 경우입니다. `ShippoDaysKR.exe`가 이 경우를 알려 주며, 그 파일을 다른 곳으로 옮기면 실행됩니다.

일본어 로캘이 필요합니다. 시스템 로캘이 일본어가 아니면 [Locale Emulator](https://github.com/xupefei/Locale-Emulator)를 준비하세요. 처음 실행할 때 `LEProc.exe`의 위치를 묻고, 한 번 고르면 기억합니다.

요즘 그래픽 카드에서 원본 엔진이 시작하지 못하는 문제 때문에 DXVK 1.9.4의 `d3d9.dll`을 함께 넣었습니다. Vulkan을 지원하지 않는 PC에서 게임이 뜨지 않으면 게임 폴더의 `d3d9.dll`을 지우고 다시 실행해 보세요.

자세한 안내는 ZIP 안의 `사용법.txt`에 있습니다.

## 패치 내용

- 공통·노조미·사쿠야 시나리오 15편의 본문 3,217줄과 분기 선택지 2개를 한국어화했습니다.
- 메뉴, 설정, 확인창 등 시스템 문구와 그래픽을 한국어화했습니다.
- 설정의 글꼴에서 ‘고딕’은 Noto Sans CJK KR, ‘명조’는 Noto Serif KR로 표시됩니다. 명조는 Windows 10 버전 1709 이상에서 나옵니다.
- 설정의 초기화 탭에 ‘모든 콘텐츠 개방’, ‘개방 취소’, ‘기록 초기화’, ‘초기화 취소’가 있습니다. 저장 슬롯과 환경 설정은 보존합니다.
- 외부 환경 설정, 첫 화면 설정, PC 정보, 업데이트·삭제 도구의 표시 문구도 한국어화했습니다.

엔진에 들어 있는 일부 오류 문구는 일본어로 남아 있습니다.

## 파일 확인

`ShippoDays-KO-DVD-20261215.zip` · 105,900,597바이트  
SHA-256 `453a16fd4772c7157094f844db5b3466ea408a63fce86eeba8b7582c1de9476f`

번역과 그래픽 한국어화, 패치 통합은 Codex가 맡았습니다. VNTranslationTools, Noto Sans CJK, Noto Serif KR, DXVK의 라이선스 문서는 패치 결과에 함께 들어 있습니다.
