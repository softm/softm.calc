## 한눈·해요 공통 개발 기준 (작업 전 필수 참조)

- 모든 신규 개발·수정·검토 작업을 시작하기 전에 [중앙 AGENTS.md](https://github.com/softm/hannun-development-standards/blob/main/AGENTS.md), [COMMON-LIBRARIES.md](https://github.com/softm/hannun-development-standards/blob/main/COMMON-LIBRARIES.md), [library-inventory.json](https://github.com/softm/hannun-development-standards/blob/main/library-inventory.json), [WEB-MAP.md](https://github.com/softm/hannun-development-standards/blob/main/WEB-MAP.md) 및 해당 분야의 세부 지침을 우선 확인한다.
- 대상 서비스 최신 main과 현재 적용된 공통 라이브러리의 실제 버전/commit, 공개 API, 호환성 및 중복 구현을 먼저 확인한다. 재사용 기능은 독립 공통 모듈을 우선 사용하며 전체 앱 템플릿이나 공통 소스를 복제하지 않는다.
- 중앙 기준을 접근할 수 없으면 해당 사실을 기록하고 기존 pin과 서비스 동작을 유지한다. 사용자 최신 지시 및 서비스별 승인된 예외를 우선하며 고유 기능·데이터·테마·운영 설정은 보존한다.
- 공통 라이브러리 변경은 호환성, 고정 버전, 검증 및 롤백을 기록한다. main 병합·운영 배포·릴리스·앱 게시·광고/인증 변경은 별도 요청 범위에서만 수행한다.

# calc project instructions

## Stitch design source

When implementing or reviewing the visual design of this project, use the Google Stitch MCP server named `stitch` as the primary design source.

The current calculator redesign project is:

- Stitch project ID: `14138619381293668352`
- Stitch project URL: https://stitch.withgoogle.com/projects/14138619381293668352

Before changing the UI:
1. Read the Stitch project and relevant screens through the `stitch` MCP tools.
2. Treat Stitch as the visual specification for layout, spacing, colors, typography, component shape, and responsive composition.
3. Preserve existing calculator behavior unless the design explicitly requires a presentation change.
4. Do not replace working calculation, history, notes, storage, PWA, sharing, or accessibility behavior with static mockups.
5. Reuse the existing HTML/CSS/JavaScript structure where practical; do not add a large framework only to reproduce the design.
6. Run `npm test` and `npm run check` after implementation.
7. Verify desktop and mobile layouts before considering the design implementation complete.

## Secrets

Never print, commit, write to logs, or place `STITCH_API_KEY` in source files, HTML, JavaScript, README examples, screenshots, issues, or commits. The key must remain in the local environment only.
