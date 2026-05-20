# DevEx 리서치 소스 리스트

이 파일은 리서치 시 우선적으로 참조하거나 모니터링할 소스 목록을 관리합니다.

## 사용 규칙

각 소스에는 **tier**와 **RSS/Atom URL**(가능한 경우)이 함께 표기됩니다.

*   **Tier**: Discover 단계의 수집 주기를 결정합니다.
    *   **tier 1** — 매 회차 수집. DevEx에 직접적이고 신호 대 잡음비가 높은 소스.
    *   **tier 2** — 주 2회 수집. 관련성은 높지만 발행 빈도가 낮거나 일반 엔지니어링 주제가 섞인 소스.
    *   **tier 3** — 주 1회 수집. 광범위한 주제를 다루며 DevEx 관련 글이 간헐적으로 올라오는 소스.
*   **RSS/Atom**: 명시된 경우 본문 fetch 없이 메타데이터만으로 1차 필터링이 가능하므로 **반드시 RSS를 우선 사용**합니다. RSS가 없는 소스만 Google Search 스니펫으로 대체합니다.

표기 형식: `[이름](사이트 URL) — tier N — RSS: <RSS URL 또는 N/A>`

---

## 주요 블로그 및 기술 사이트
*   [The New Stack - DevEx](https://thenewstack.io/category/devops/developer-experience/) — tier 1 — RSS: https://thenewstack.io/category/devops/developer-experience/feed/
*   [InfoQ - Developer Experience](https://www.infoq.com/developer-experience/) — tier 2 — RSS: https://feed.infoq.com/developer-experience/
*   [DX.dev Blog](https://dx.dev/blog) — tier 1 — RSS: N/A (스니펫 기반)
*   [Honeycomb Blog - DevEx](https://www.honeycomb.io/blog/category/developer-experience) — tier 2 — RSS: https://www.honeycomb.io/feed

## 리서치 커뮤니티 및 컨퍼런스
*   [Platform Engineering Community](https://platformengineering.org/) — tier 1 — RSS: https://platformengineering.org/blog/rss.xml
*   [DORA (DevOps Research and Assessment)](https://dora.dev/) — tier 2 — RSS: N/A (연간 리포트 중심, 스니펫 기반)

## 뉴스레터
*   [Software Engineering Daily](https://softwareengineeringdaily.com/) — tier 3 — RSS: https://softwareengineeringdaily.com/feed/

## 벤더 공식 블로그 (Primary Source 우선순위 최상위)
*   [GitHub Blog](https://github.blog/) — tier 1 — RSS: https://github.blog/feed/
*   [GitLab Blog](https://about.gitlab.com/blog/) — tier 2 — RSS: https://about.gitlab.com/atom.xml
*   [Atlassian Engineering Blog](https://www.atlassian.com/engineering) — tier 2 — RSS: https://www.atlassian.com/engineering/feed
*   [Microsoft Developer Blogs](https://devblogs.microsoft.com/) — tier 2 — RSS: https://devblogs.microsoft.com/feed/
*   [Google Cloud Blog - DevOps & SRE](https://cloud.google.com/blog/products/devops-sre) — tier 2 — RSS: https://cloud.google.com/blog/products/devops-sre/rss
*   [AWS DevOps Blog](https://aws.amazon.com/blogs/devops/) — tier 2 — RSS: https://aws.amazon.com/blogs/devops/feed/
*   [JetBrains Blog](https://blog.jetbrains.com/) — tier 2 — RSS: https://blog.jetbrains.com/feed/
*   [HashiCorp Blog](https://www.hashicorp.com/blog) — tier 2 — RSS: https://www.hashicorp.com/blog/feed.xml
*   [Vercel Blog](https://vercel.com/blog) — tier 2 — RSS: https://vercel.com/atom
*   [Netlify Blog](https://www.netlify.com/blog/) — tier 3 — RSS: https://www.netlify.com/blog/index.xml
*   [Datadog Blog](https://www.datadoghq.com/blog/) — tier 2 — RSS: https://www.datadoghq.com/blog/feed/
*   [Sentry Blog](https://blog.sentry.io/) — tier 2 — RSS: https://blog.sentry.io/feed.xml

## AI SW Engineering 및 연구소
*   [OpenAI Research](https://openai.com/news/search/?category=research) — tier 1 — RSS: N/A (스니펫 기반)
*   [OpenAI Blog](https://openai.com/blog/) — tier 1 — RSS: https://openai.com/blog/rss.xml
*   [Anthropic News](https://www.anthropic.com/news) — tier 1 — RSS: https://www.anthropic.com/news/rss.xml
*   [DeepMind Blog](https://deepmind.google/blog/) — tier 2 — RSS: https://deepmind.google/blog/rss.xml
*   [Meta AI Blog](https://ai.meta.com/blog/) — tier 2 — RSS: https://ai.meta.com/blog/rss/
*   [Cognition (Devin) Blog](https://www.cognition.ai/blog) — tier 1 — RSS: N/A (스니펫 기반)
*   [Cursor Blog](https://www.cursor.com/blog) — tier 1 — RSS: N/A (스니펫 기반)
*   [Poolside Blog](https://poolside.ai/blog) — tier 2 — RSS: N/A (스니펫 기반)
*   [Hugging Face Blog](https://huggingface.co/blog) — tier 2 — RSS: https://huggingface.co/blog/feed.xml

## 기술 및 엔지니어링 블로그 (Core SW Engineering)
*   [Google Engineering Blog](https://engineering.googleblog.com/) — tier 3 — RSS: https://feeds.feedburner.com/GoogleEngineeringBlog
*   [Uber Engineering Blog](https://www.uber.com/blog/engineering/) — tier 3 — RSS: https://www.uber.com/blog/engineering/rss/
*   [Netflix TechBlog](https://netflixtechblog.com/) — tier 3 — RSS: https://netflixtechblog.com/feed
*   [Meta Engineering Blog](https://engineering.fb.com/) — tier 3 — RSS: https://engineering.fb.com/feed/
*   [Airbnb Engineering](https://medium.com/airbnb-engineering) — tier 3 — RSS: https://medium.com/feed/airbnb-engineering
*   [DoorDash Engineering](https://doordash.engineering/) — tier 3 — RSS: https://doordash.engineering/feed/
*   [LinkedIn Engineering](https://engineering.linkedin.com/blog) — tier 3 — RSS: https://engineering.linkedin.com/blog.rss.html

## AI SW Engineering 특화
*   [LeadDev](https://leaddev.com/) — tier 2 — RSS: https://leaddev.com/rss.xml

---

## Primary Source 도메인 우선순위

GEMINI.md의 Step 3 (Rank) 단계에서 동일 주제 클러스터가 형성될 때 다음 순위에 따라 **최상위 한 개만** 후보로 남깁니다:

1. 벤더/연구소 공식 블로그 (위의 "벤더 공식 블로그", "AI SW Engineering 및 연구소" 섹션)
2. 컨퍼런스/표준기구 ("리서치 커뮤니티 및 컨퍼런스" 섹션)
3. 대형 기술 미디어 ("주요 블로그 및 기술 사이트", "기술 및 엔지니어링 블로그" 섹션)
4. 뉴스레터/어그리게이터 (가장 낮은 우선순위)

2차 보도(재게시·요약 기사)는 원본이 위 목록에 존재하면 항상 제외합니다.

---

## 소스 추가/수정 가이드
새 소스를 추가할 때는 다음을 함께 기입합니다:
1. 사이트 URL
2. tier 판단 근거 (DevEx 직접성, 발행 빈도, 신호 대 잡음비)
3. RSS/Atom URL (없으면 `N/A`로 명시)
4. Primary Source 우선순위 카테고리
