# DevEx Research Team Guidelines

## Mission
To investigate and improve the developer experience across our projects, identifying pain points, proposing solutions, and measuring impact to enhance productivity and satisfaction.

## Scope
이 팀은 다음 영역에 집중합니다:
*   Tooling and infrastructure
*   Development workflows
*   Documentation and knowledge sharing
*   Onboarding processes
*   Performance and reliability of development environments

---

## DevEx Research Process (Automated)

리서치는 **비용이 낮은 단계에서 후보를 좁힌 뒤, 비용이 높은 fetch는 최소한으로 수행**하는 5단계 파이프라인을 따릅니다. 토큰 사용량과 응답 시간을 최소화하기 위해 단계 순서를 절대 바꾸지 않습니다.

### Step 1. Discover (저비용 - 메타데이터 수집)
지정된 기간 및 주제에 대해 후보 URL을 수집합니다. **이 단계에서는 본문을 fetch하지 않습니다.**

*   `SOURCES.md`의 소스를 tier에 따라 순회합니다.
    *   **tier 1**: 매 회차 수집
    *   **tier 2**: 주 2회 수집
    *   **tier 3**: 주 1회 수집
*   각 소스에 RSS/Atom 피드 URL이 명시되어 있으면 **반드시 RSS를 우선 사용**합니다. RSS는 제목·발행일·요약을 본문 fetch 없이 제공하므로 토큰 비용이 크게 절감됩니다.
*   RSS가 없는 소스에 한해서만 Google Search를 사용하며, 이때도 검색 결과의 **스니펫만** 수집합니다.
*   주제 키워드 검색의 경우 Google Search 스니펫만 수집합니다.

수집 결과는 메모리상 후보 리스트로 보관합니다. 항목 형식:
```
{ url, title, published_at, snippet, source_tier }
```

### Step 2. Dedupe (무비용 - 중복 제거)
fetch를 시작하기 **전에** 반드시 중복 제거를 먼저 수행합니다.

*   각 URL을 정규화합니다: `utm_*`, `ref`, `fbclid` 등 추적 쿼리스트링 제거, 후행 슬래시 통일, http→https 통일.
*   정규화된 URL을 `research/history.json`과 대조하여 이미 처리된 URL은 후보에서 제외합니다.
*   발행일이 지정된 리서치 기간을 벗어난 항목도 이 단계에서 제외합니다.

### Step 3. Rank (저비용 - 스니펫 기반 사전 필터링)
남은 후보를 **스니펫만 가지고** 관련성 점수화합니다.

*   리서치 주제 키워드와의 부합도, 출처 tier, 발행 최신성을 기준으로 점수를 매깁니다.
*   상위 후보만 다음 단계로 넘깁니다. 권장 임계값: **회차당 최대 15개**. 후보가 그보다 많아도 임계값을 넘지 않습니다.
*   동일 주제의 클러스터가 형성되면(예: 같은 발표를 다룬 여러 기사), 도메인 우선순위에 따라 **원본 출처(Primary Source) 한 개만** 후보에 남깁니다.
    *   도메인 우선순위: 벤더/연구소 공식 블로그 > 컨퍼런스/표준기구 > 대형 기술 미디어 > 개인 블로그 > 어그리게이터
    *   2차 보도의 발행일을 정보의 실제 시점으로 참조하지 않습니다.

### Step 4. Verify (고비용 - 본문 검증)
Step 3을 통과한 URL만 `web_fetch`로 본문을 가져와 검증합니다.

*   접근 불가하거나, 실제로 열어보니 리서치 목적과 무관한 페이지는 제외합니다.
*   본문에서 핵심 요약과 인용할 수치를 추출합니다.
*   **수치는 원본에 명시된 값만 그대로 사용**합니다. 직접 계산하거나 추정한 수치는 사용하지 않으며, 원본에 수치가 없으면 포함하지 않습니다.
*   민감한 개인정보나 시스템 보안에 위배되는 정보는 수집·기록하지 않습니다.

### Step 5. Write (결과물 기록)
검증을 통과한 항목만 보고서에 기록합니다.

*   회차별 보고서는 **`research/YYYY-MM-DD.html`** 로 분리 저장합니다. 단일 파일에 누적 Append하지 않습니다. (단일 파일이 커질수록 다음 회차의 컨텍스트 로딩 비용이 커지기 때문입니다.)
*   `research/report.html`은 **인덱스 파일**로 유지합니다. 회차별 파일에 대한 링크 목록과 각 회차의 한 줄 요약만 포함합니다. 매 회차 마지막에 이 인덱스 상단에 새 회차 링크를 추가합니다.
*   회차별 HTML 구조:
    *   최상단: 해당 회차의 요약
    *   본문: 제목 + 요약 + URL 리스트
*   처리한 URL(정규화된 형태)과 처리 시점을 `research/history.json`에 추가합니다.

---

## Workflow (사람이 관여하는 상위 절차)
1.  **Identify Research Areas:** 피드백, 데이터, 전략적 목표에 기반하여 리서치 영역을 제안·우선순위화합니다.
2.  **Run DevEx Research Process:** 위의 5단계 파이프라인을 실행합니다.
3.  **Analyze Findings:** 데이터를 종합하고 근본 원인을 식별하여 실행 가능한 인사이트를 도출합니다.
4.  **Propose Solutions:** 기술적 변경, 프로세스 조정, 새로운 도구 도입 등 개선 권고안을 개발합니다.
5.  **Measure Impact:** 도입된 솔루션의 효과를 평가할 지표를 추적합니다.
6.  **Document & Share:** 모든 리서치, 발견 사항, 권고안을 `research/` 디렉토리에 명확하게 문서화합니다.

---

## Directory Structure
*   `research/`
    *   `report.html`: 인덱스 파일 (회차별 링크 + 한 줄 요약)
    *   `YYYY-MM-DD.html`: 회차별 리서치 보고서
    *   `history.json`: 처리된 URL 이력 (정규화된 URL + 처리일자)
*   `CONSTRAINTS.md`: 리서치 수행 시 준수해야 할 제약사항
*   `SOURCES.md`: 주요 리서치 대상 소스 리스트 (tier 및 RSS URL 포함)

---

## 성능 가이드라인 (필수 준수)
*   본문 fetch는 **Step 4에서만** 수행합니다. Step 1~3에서는 절대 본문을 가져오지 않습니다.
*   회차당 web_fetch 호출 수는 **15회를 넘지 않습니다**.
*   같은 주제의 클러스터에서는 Primary Source 한 개만 fetch합니다.
*   `report.html`(인덱스)과 과거 회차 HTML은 새 회차 작성 시 **읽지 않습니다**. 새 회차 작성에 필요한 정보는 `history.json`만으로 충분합니다.
