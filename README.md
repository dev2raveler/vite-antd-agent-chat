# vite-antd-agent-chat

React + TypeScript + Vite 기반 프런트엔드 프로젝트입니다.

## 로컬 실행

권장 버전:

- Node.js `22`
- pnpm `10.30.2`

주요 스크립트:

- `pnpm dev`: 개발 서버 실행
- `pnpm lint`: ESLint 검사
- `pnpm test`: Vitest 단위 테스트 실행
- `pnpm build`: TypeScript 검사 후 프로덕션 빌드 생성

## GitHub Actions CI/CD

저장소에는 최소 구성의 GitHub Actions 워크플로가 포함되어 있습니다.

### CI

파일: `.github/workflows/ci.yml`

- 트리거: `pull_request`, `push` to `main`
- 단계: `pnpm install --frozen-lockfile` -> `pnpm lint` -> `pnpm test` -> `pnpm build`
- 목적: PR 머지 전 품질 게이트 강제

### CD

파일: `.github/workflows/cd-vercel.yml`

- 트리거: `CI` 워크플로 성공 후 `main` 브랜치 커밋
- 방식: Vercel CLI로 production 배포
- 목적: `main`에 반영된 커밋만 자동 배포

## GitHub Secrets

다음 secrets를 GitHub 저장소에 등록해야 합니다.

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

값은 Vercel 프로젝트 연결 후 확인할 수 있습니다. 배포 워크플로는 이 값이 없으면 즉시 실패하도록 설정되어 있습니다.

## 저장소 및 Vercel 설정

최소 운영 기준:

1. `main` 브랜치 보호 규칙을 켭니다.
2. `CI` 워크플로를 필수 상태 체크로 지정합니다.
3. Vercel Git Integration을 같이 쓰고 있다면 중복 배포가 발생하지 않도록 정리합니다.

## 장애 확인 순서

- CI 실패: `lint`, `test`, `build` 로그를 먼저 확인합니다.
- CD 실패: `VERCEL_*` secrets 값과 Vercel 프로젝트 연결 상태를 확인합니다.
- 배포 누락: `main` 브랜치에 머지된 커밋인지, 그리고 해당 커밋의 `CI`가 성공했는지 확인합니다.
