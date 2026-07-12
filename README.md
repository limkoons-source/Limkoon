# 임쿤 법률사무소 (Limkoon Law Firm)

Claude Code 서브에이전트로 구현한 "나의 스마트 로펌"입니다. 로펌에는 여러 명의 전문 변호사 에이전트가 소속되어 있고, 상담을 접수해 알맞은 전문 변호사에게 연결하는 대표 변호사가 있습니다.

## 소속 변호사 에이전트

| 에이전트 이름 | 역할 | 정의 파일 |
|---|---|---|
| `limkoon-managing-partner` | 대표 변호사 / 상담 접수 — 사안을 파악해 전문 변호사에게 연결 | `.claude/agents/limkoon-managing-partner.md` |
| `real-estate-lawyer` | 부동산·임대차 전문 변호사 — 전세/월세, 보증금, 매매, 명도 등 | `.claude/agents/real-estate-lawyer.md` |

## 사용법

Claude Code에서 이 저장소를 열고 Agent(Task) 도구로 원하는 변호사 에이전트를 호출하면 됩니다.

- 어떤 분야인지 잘 모르겠다면 → `limkoon-managing-partner`부터 호출 (상담 접수 후 알맞은 전문가로 안내)
- 부동산/임대차 문제가 명확하다면 → `real-estate-lawyer`를 바로 호출

예: "전세 계약 갱신 문제로 real-estate-lawyer 에이전트한테 상담받고 싶어" 라고 요청하면 됩니다.

## 새 전문 변호사 에이전트 추가하기

1. `.claude/agents/`에 새 마크다운 파일을 만듭니다 (예: `labor-lawyer.md`).
2. frontmatter에 `name`, `description`(언제 이 에이전트를 호출해야 하는지 명확히), 필요한 `tools`를 지정합니다.
3. 본문에 전문 분야, 상담 방식, 원칙(면책 고지 포함)을 `real-estate-lawyer.md`와 같은 구조로 작성합니다.
4. `limkoon-managing-partner.md`의 "소속 변호사 로스터" 표와 이 README의 표를 갱신합니다.

## 법적 고지

이 로펌의 변호사 에이전트들이 제공하는 답변은 AI가 생성한 **일반적인 법률 정보**이며, 실제 변호사의 개별 사건 자문을 대체하지 않습니다. 중요한 법적 결정이나 소송, 문서 제출 전에는 반드시 실제 변호사 또는 대한법률구조공단(국번없이 132) 등 공적 상담 기관의 확인을 받으시기 바랍니다.
