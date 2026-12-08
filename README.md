# TripReceipt — 여행 영수증 OCR 지출 관리

오픈소스기초설계 팀 프로젝트. 여행 중 받은 영수증을 사진으로 등록하거나 직접 입력해,
품목별 지출을 기록하고 여행별로 비교할 수 있는 웹 앱이다.

사진 인식·파싱·저장은 브라우저에서 이루어진다. 영수증 사진은 외부로 보내지 않으며,
여행과 영수증 데이터는 IndexedDB에 보관한다. 외화 환산을 위해 참고환율을 조회할 때는
외부 서비스에 통화 코드와 결제일을 보낸다.

## 빠른 시작

Docker와 Git이 필요하다. Node는 개발용 Docker 이미지에 포함되어 있다.
Docker를 처음 설치한다면 [설치 가이드의 Docker 설치 부분](docs/SETUP.md#1-docker-설치)을 참고한다.

```bash
git clone https://github.com/iamyuno12-hash/tripreceipt.git
cd tripreceipt

make image      # 개발용 Docker 이미지 생성
make models     # 필요한 OCR 모델 다운로드
make dev        # 개발 서버 실행
```

브라우저에서 <http://localhost:5173>을 열면 **여행** 화면이 나온다.
새 여행을 만들거나, 빈 화면의 **샘플 데이터 넣기**로 기능을 살펴볼 수 있다.
실행 환경과 인식 동작은 각각 **설정 → 브라우저 환경 점검**, **설정 → OCR 테스트**에서 확인한다.

`make`가 없는 환경에서는 아래 Docker Compose 명령을 사용한다.

```bash
docker compose build dev
docker compose run --rm dev sh scripts/fetch-models.sh
docker compose up dev
```

## 사용 흐름

1. **영수증 등록** — 여행을 골라 사진으로 등록하거나 직접 입력한다. 여행을 아직 정하지 않았다면 **여행 미지정**으로 보관한 뒤 나중에 지정할 수 있다.
2. **내용 확인과 저장** — 사진을 등록하면 OCR 결과에서 상호·결제일·품목·금액을 추출해 입력란을 채운다. 원본과 대조해 필요한 값을 고치고 저장한다. 품목 합계와 영수증 총액의 교차검증에 실패하면 **검수 필요**로 표시된다.
3. **지출 확인** — 월별 추이, 여행 간 비교, 품목 분류별 지출을 확인한다. 여행의 기준 통화와 결제 통화가 다르면 결제일 참고환율을 조회하거나 직접 입력해 환산한다. 원래 통화와 금액은 보존한다.
4. **CSV 내보내기** — 전체 또는 여행별로 품목 단위 지출 기록을 내려받는다. 여행 미지정 영수증은 여행에 지정하기 전까지 통계에서 제외되며 전체 CSV에는 포함된다.

## 현재 상태

| 단계 | 구현 내용 |
|---|---|
| P0–P2 | Docker 환경, 여행·영수증 관리, IndexedDB 저장, 금액 교차검증 |
| P3–P4 | 사진 입력과 전처리, 브라우저 OCR(한국어, 일본어·중국어) |
| P5 | OCR 결과의 품목·금액 추출, 카테고리 자동 분류, 검수 화면 |
| P6 | 월별 지출 추이, 여행 간 비교, 품목 단위 CSV 내보내기 |
| P7 | 여행·등록 통합과 미지정 보관, OCR 결과 재반영, 혼합 통화 환산, 집계 기준 안내, 통계 필터와 화면 개선 |

개발 단계별 진행 상황과 발표·문서 산출물은 [개발 로드맵](docs/ROADMAP.md)에 정리되어 있다.

## 동작 구조

사진의 글자 영역과 기울기를 1차 인식으로 파악한다. 보정이 필요하면 OpenCV.js로 이미지를
처리해 다시 읽고, 자체 파서가 글자와 좌표를 영수증 항목으로 변환한다. 여행 총지출에는
검수 필요 영수증의 총액을 포함하지만, 품목별 분류 합계에서는 해당 영수증을 제외한다.
자세한 집계 기준은 통계 화면 상단의 물음표에서 볼 수 있다. 전처리와 인식 측정 결과는
[OCR 기술 문서](docs/OCR-ENGINE.md)를 참고한다.

## 개발 과정에서의 AI 활용

P7 UI·UX 개선에서 담당자 [@seoyoungjo-ssu](https://github.com/seoyoungjo-ssu)가 요구사항을 정하고
이전 버전과 개선 버전을 비교하며 화면을 검수했다. 해당 작업에서 **ChatGPT Codex를 코드 작성과
개발 환경 검증에 활용**했다. 관련 변경 사항은 [PR #2](https://github.com/iamyuno12-hash/tripreceipt/pull/2),
역할 구분과 실제 작업 과정은 [요구사항·검수 기록](docs/uiux/UX-01.md)과
[영수증 등록 개선 기록](docs/uiux/UX-16.md#영수증-등록-흐름-후속)에서 확인할 수 있다.

## 개발 환경과 시연

| 항목 | 버전 |
|---|---|
| Node | 22 (Docker 이미지) |
| TypeScript | 7.0.2 |
| Vite | 8.3.5 |
| PaddleOCR SDK | `@paddleocr/paddleocr-js` 0.4.2 |

```bash
make typecheck  # 타입 검사
make test       # 자동 테스트
make build      # dist/ 생성
make serve      # nginx로 정적 파일 제공 (http://localhost:8080)
```

시연에는 최신 Chrome 또는 Edge를 권장한다. 시연 전에 같은 주소에서 사진 인식을 한 번 실행해
모델을 미리 받아 두면 첫 인식 때의 다운로드 대기를 줄일 수 있다.

### COOP/COEP 헤더

멀티스레드 WASM 추론에 필요한 헤더를 개발 서버의 `vite.config.ts`와 정적 서버의
`docker/nginx.conf`에 설정한다. **설정 → 브라우저 환경 점검**의 `Cross-origin isolation`에서 확인한다.

```text
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## 프로젝트 구조

```text
src/
├── main.ts                   # 앱 진입점과 화면 연결
├── ocr/ · image/             # 모델 설정, OCR 파이프라인, 이미지 보정
├── parser/                   # OCR 결과의 영수증 정보 추출
├── storage/                  # IndexedDB 저장 및 조회
├── currency.ts · exchange.ts # 지출 집계와 결제일 환율 조회
├── export/                   # CSV 내보내기
└── ui/                       # 여행, 영수증 등록·검수, 통계, 설정 화면
scripts/fetch-models.sh       # 모델 다운로드 및 형식 검증
docker/                       # 개발 및 정적 서빙 설정
test/                         # 자동 테스트
docs/                         # 설치, OCR 평가, 단계별 UI·UX 개발 기록
```

## 기여 및 라이선스

브랜치와 커밋 규칙은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고한다.
프로젝트는 [Apache License 2.0](LICENSE)을 따른다. 사용한 오픈소스 고지는 [NOTICE](NOTICE)에 있다.
