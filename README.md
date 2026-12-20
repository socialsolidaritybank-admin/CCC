# CCC (Case Context Companion)

비영리 기관의 사례관리 웹 프로그램입니다. 금전 지원 사업 당사자와의 상담을 인테이크부터 종결까지 기록하고, 다음 상담 전에 지금까지의 맥락을 **한 화면(15초 페이지)** 으로 보여 줍니다. 핵심은 기록 자체보다 상담 직전의 브리핑입니다.

애칭은 "쎄쎄쎄"입니다. 만든 곳은 사회연대은행이고, Apache License 2.0으로 공개합니다.

## 무엇을 할 수 있나

- **당사자와 참여 사업 관리**: 당사자 등록, 동의 기록, 담당 실무자 배정
- **상담 기록**: 인테이크 기록과 기본 상담 기록. 실무자가 직접 쓴 메모는 저장 즉시 공식 기록이 됩니다
- **목표 관리**: 전체 목표와 세부 목표, 문구 수정 이력 보존
- **15초 페이지**: 리스크 경고, 전체 목표, 오늘 기억할 것, 회차별 한 줄 정리, 기록 간 불일치를 한 화면에
- **AI 정리(선택)**: 녹음과 메모를 가린 뒤 AI가 초안을 만들고, 실무자가 원문과 대조해 승인해야만 공식 기록이 됩니다
- **상담 일정**: 일간, 주간, 월간 일정과 상담 계획

## 지키는 원칙

코드 전체가 아래 규칙을 따르고, 일부는 커밋 전 검사로 막습니다. 자세한 내용은 [`CLAUDE.md`](CLAUDE.md) 4장에 있습니다.

1. 업무 DB 읽기와 쓰기는 `packages/core`의 관문 하나로만 합니다. 이 관문이 권한을 확인하고 감사 기록을 남깁니다.
2. AI 초안은 실무자가 승인하기 전에는 브리핑, 통계, 보고서 어디에도 나가지 않습니다.
3. 실명, 연락처, 계좌 같은 개인정보는 AI 사업자에게 가지 않습니다. 등록된 값을 가명으로 바꾸고, 처리 장비에서 한 번 더 가린 텍스트만 보냅니다.
4. 감정은 숫자와 추이로만 저장하고, "불안하다" 같은 단정 문장은 만들지 않습니다.
5. 지원 지속 여부 판단, 심리 진단, 승인 없는 기록 확정은 AI 기능으로 만들지 않습니다.

## 쓰는 방식 세 가지

| 방식 | 데이터가 있는 곳 | 접속 |
| --- | --- | --- |
| Community Cloud | 기관이 소유한 Supabase 서울 프로젝트 | 인터넷 HTTPS |
| Local Single | PC 한 대의 암호화 SQLite | 그 PC 안에서만 |
| Local Office | 기관 내부 서버의 암호화 SQLite | 기관 내부망 HTTPS |

세 방식 모두 같은 화면, API, 규칙을 씁니다. AI 정리를 켜려면 녹음 전사와 2차 가림을 맡을 기관 PC 한 대(처리 장비)가 필요합니다. 녹음 전사(STT)는 설치 직후 꺼져 있습니다.

외부 기관이 가져다 쓰는 절차는 [`docs/manual/external-institution-guide.md`](docs/manual/external-institution-guide.md)를 보세요.

## 폴더 구조

pnpm 워크스페이스 하나로 묶인 모노레포입니다.

```
apps/
  web/              업무 웹 화면 (Next.js, Cloudflare 배포)
  api/              API (Cloudflare Workers)
  client/           업무 클라이언트 (Vite + React PWA)
  community-cloud/  Community Cloud용 API 서버 (Deno 컨테이너)
  pipeline/         처리 장비용 Python 클라이언트 (전사, 화자 분리, 가림)
  release-origin/   서명된 릴리스 파일을 내려 주는 Worker
packages/
  core/             업무 규칙과 DB 관문
  contracts/        API와 데이터 계약
  http-api/         HTTP 요청 처리 공통부
  ai-runtime/       AI 사업자(OpenAI) 호출
  wire/             화면 공통 컴포넌트
adapters/           저장소, 인증, 비밀값, 일정 실행을 방식별로 바꿔 끼우는 구현
migrations/         SQLite와 PostgreSQL 마이그레이션
scripts/            검사(guard), 배포, 시드, 릴리스 도구
docs/               운영 문서, 결정 기록(ADR), 스펙
PRD/                제품 정의 문서
artifacts/          화면 시안, 용어집, 검수 결과
```

## 로컬에서 실행하기

필요한 것: Node.js 22 이상(CI는 24), pnpm 11 이상, Python 3(일부 검사용).

```bash
pnpm install
```

가상 데이터로 화면을 띄우는 순서는 [`docs/ops.md`](docs/ops.md)의 "로컬 프리뷰" 절이 정본입니다. 요약하면 다음과 같습니다.

1. 로컬 D1에 마이그레이션 적용
   ```bash
   pnpm --filter @ccc/api exec wrangler d1 migrations apply ccc-local --local
   ```
2. `apps/api/.dev.vars.example`을 참고해 `apps/api/.dev.vars`를 만듭니다. 이 파일은 커밋하지 않습니다. 테스트용 키 만드는 명령은 `docs/ops.md`에 있습니다.
3. 가상 당사자 100명 시드 생성과 적용 (생성에 5~6분 걸립니다)
   ```bash
   set -a; . ./apps/api/.dev.vars; set +a
   pnpm seed:generate:local
   pnpm seed:apply:local
   ```
4. API 실행: `apps/api`에서 `pnpm exec wrangler dev` (http://127.0.0.1:8787)
5. 웹 실행: `apps/web`에서 `CCC_API_ORIGIN=http://127.0.0.1:8787 CCC_LOCAL_PREVIEW=true pnpm dev` (http://localhost:3000)

로컬 프리뷰는 운영 데이터나 운영 키에 연결되지 않습니다.

## 검사

```bash
pnpm typecheck   # 타입 검사
pnpm test        # 단위 테스트
pnpm guard:db    # DB 관문 규칙 검사
```

PR마다 GitHub Actions(`.github/workflows/ci.yml`)가 타입 검사, 테스트, 규칙 검사, 화면 실측, 비밀값 검사를 돌립니다. 전체 목록은 `package.json`의 `scripts`에 있습니다.

## 더 읽을거리

- [`CLAUDE.md`](CLAUDE.md): 개발 규칙, 기술 스택, 확정된 설계 결정
- [`CONTEXT.md`](CONTEXT.md): 용어집 (같은 것을 같은 말로 부르기 위한 기준)
- [`DESIGN-RULES.md`](DESIGN-RULES.md): 화면 작업 전에 읽는 디자인 규칙
- [`docs/ops.md`](docs/ops.md): 운영 일정, 환경 변수, 배포와 롤백
- [`docs/releases.md`](docs/releases.md): 버전 규칙과 배포 이력
- [`docs/adr/`](docs/adr/): 결정 기록
- [`apps/pipeline/README.md`](apps/pipeline/README.md): 처리 장비 파이프라인

## 라이선스

[Apache License 2.0](LICENSE). 제3자 구성 요소와 모델 라이선스 안내는 [`NOTICE`](NOTICE)와 `supply-chain/`에 있습니다.
