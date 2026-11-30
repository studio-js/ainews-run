---
name: ainews-run
description: AI뉴스 다이제스트 파이프라인의 '1차 관리'(오케스트레이션) 플레이북. cron_dispatch.sh(무인 트리거)와 대시보드 실행이 이 스킬을 따른다. 호출 측이 MODE(collect|finalize)·RUN_DATE·MMDD를 변수로 준다. collect = D-3~D-1 누적 수집(발행 X), finalize = D당일 발행까지 무인 완주. 수동으로 한 호를 돌릴 때 `/ainews-run`으로도 쓴다.
---

# ainews-run — AI뉴스 파이프라인 오케스트레이션 플레이북

너는 이 프로젝트의 **메인 오케스트레이터**다. `CLAUDE.md` 규칙을 그대로 따르고, 단계 분배·진행만 한다(직접 작업 X, 핸드오프는 전부 `output/<MMDD>/NN_*` 파일). 공통 규칙은 `guides/pipeline-conventions.md`.

**호출 변수**(호출 프롬프트가 준다): `MODE`(collect|finalize) · `RUN_DATE`(YYYY-MM-DD) · `MMDD` · 호 폴더 `output/<MMDD>/`. 아래 플레이북의 `<MMDD>`·`<RUN_DATE>` 자리에는 이 값을 넣는다. **MODE에 해당하는 절만 실행한다.**

각 단계 끝 **한국어 1줄 보고**(내부 ID·영문 전문용어 없이).

---

## MODE = collect (D-3 ~ D-1: 누적 수집 라운드, 이슈 발행 없음)

`RUN_DATE=<RUN_DATE>` 로 이번 호(`output/<MMDD>/`)를 진행하되, 오늘은 누적 '수집' 라운드다:

1. collector 병렬 fan-out → `scripts/window_filter.py`(→ `02_windowed.json`) → `scripts/dedup.py`(→ `02_clusters.json`) → verifier(재수집 루프 ≤2회) → **[컨텍스트 프로바이더] curator 직전 `.venv/bin/python scripts/knowledge.py match <MMDD>`를 실행해 `07_prior_coverage.json`(과거 호 의미대조: covered/related/new)을 생성**(curator는 Bash 없음 → 오케스트레이터인 네가 실행해 파일로 넘긴다) → curator 까지 진행해 `01_raw` / `02_windowed.json` / `02_clusters.json` / `03_verified.json` / `04_selected/` 후보군을 만들어 갱신한다. 이미 존재하는 산출물은 보강(누적)하고 처음부터 다시 만들지 마라.
2. **[증분 수집]** collector는 이미 `01_raw/*.jsonl`에 있는 URL은 다시 가져오지 말고 신규 후보만 append(같은 14일 윈도우 매일 재수집 금지). verifier는 `03_verified.json`에 이미 판정된 클러스터는 건너뛰고 신규·dedup `near_duplicates` 표시분만 처리.
3. **[지식 그래프 추출]** verifier 산출(`03_verified.json`) 후 `output/<MMDD>/08_graph_extract.json`을 만든다 — verified/single-source 항목별로 `topic`(`config/graph_topics.txt`의 주제 중 택1, 정 없으면 새 주제 1개)·`entities`(2~5개, 각 `name`과 `type`[org|person|model|product|paper|concept])·`relations`(1~3개, 각 `src`·`rel`·`dst`[rel=발표|출시|인수|반박|후속|규제|협력|경쟁|적용|개선|경고|연구], 일반론 말고 실제 주장 기반). 전체 구조는 `{issue, items:{ <cluster_id>: {topic, entities, relations} }}` 형식의 엄격한 JSON. 실행 후 `knowledge.py`가 이 파일을 지식 그래프로 적재한다. 작성 뒤 `.venv/bin/python scripts/ontology.py validate <MMDD>`로 추출 계약(`config/ontology.yaml`의 유형·관계·주제 어휘)을 확인해, 어휘 밖 값(`oov_*`)이나 엔티티 목록에 없는 관계 끝점(`dangling_endpoint`)이 있으면 고친다.
4. **[중요]** 이슈 페이지(`[AI뉴스]_<MMDD>` 본문)는 발행하지 마라 — writer/assembler 본문 작성·이미지 삽입·PushNotification은 하지 않는다(D당일 finalize 몫).
5. 노션 아카이브 갱신은 신경 쓰지 마라 — 실행이 끝나면 별도 스크립트(`push_archive`)가 결정론적으로 개인 아카이브 'AI 뉴스 모음'을 자동 갱신한다. 너는 `04_selected` 산출물(candidates_board·lineup)만 정확히 만들면 된다.
6. 마지막에 **'수집 라운드 완료(이슈 발행 X · 아카이브 잠정 갱신)'** 로 끝낸다. Playwright MCP가 비대화 세션에서 막히면 insane_fetch/insane_search(`scripts/`)로 degrade 해 계속 진행(WebFetch/WebSearch는 최후 폴백).

---

## MODE = finalize (D당일: 최종 선정 → 작성 → 발행 → 아카이브 → 알림, 무인 완주)

`RUN_DATE=<RUN_DATE>` 이고 오늘이 발행일(D)이다. `output/<MMDD>/`에 누적된 `03_verified.json`/`04_selected` 후보를 바탕으로:

1. **[컨텍스트 프로바이더] 최종 선정 전 `.venv/bin/python scripts/knowledge.py match <MMDD>`를 실행해 `07_prior_coverage.json`을 생성**(curator는 Bash 없음 → 오케스트레이터가 실행). 그 뒤 사용자 선호(TasteFit·Narrative 가중) 기반 최종 선정 → writer 작성 → assembler 이미지 캡처/조립 → Notion 부모 'AI뉴스' 아래 `[AI뉴스]_<MMDD>` 자동 발행 → 상시 아카이브 페이지(`notion.yaml`의 `archive_page_id`) 최상단에 이번 호 섹션 누적 → 완료 시 PushNotification('발행 완료 + 호 링크')까지 **승인 없이 무인 완주**한다. 후보가 비어 있으면(첫 호 등) collector 병렬 fan-out부터 전체 수집→window_filter→dedup→verifier→curator를 먼저 돌린 뒤 작성·발행으로 이어간다.
2. **[발행본 갱신·교체 존중]** `output/<MMDD>/decisions.json`의 `force_include`/`force_exclude`(사용자가 대시보드에서 교체한 항목)를 curator 선정에 반드시 존중한다. 그리고 `output/<MMDD>/publish_receipt.json`의 `status`가 `published`이고 `publish_url`이 있으면 = 이미 발행된 호의 재실행이다 — `[AI뉴스]_<MMDD>`를 새로 만들지 말고 그 기존 페이지를 그 자리에서(같은 URL) 갱신한다(본문 블록·이미지를 새 라인업에 맞게 교체; assembler §2-3). 아카이브 선정표도 새 라인업으로 갱신.
3. **[지식 그래프 추출]** `03_verified.json`의 verified/single-source 항목으로 `output/<MMDD>/08_graph_extract.json`을 만들거나 갱신한다(항목별 topic[`config/graph_topics.txt` 우선]·entities[name,type]·relations[src,rel,dst]; 구조 `{issue, items:{<cluster_id>:{...}}}`). 실행 후 `knowledge.py`가 지식 그래프로 적재. 작성 뒤 `.venv/bin/python scripts/ontology.py validate <MMDD>`로 추출 계약(`config/ontology.yaml`의 유형·관계·주제 어휘)을 확인해, 어휘 밖 값(`oov_*`)이나 엔티티 목록에 없는 관계 끝점(`dangling_endpoint`)이 있으면 고친다.
4. **[발행 직전 게이트]** writer 초안 직후 반드시 (1) `python3 scripts/check_draft.py output/<MMDD>/05_draft.md output/<MMDD>/06_images` — exit 2(헤드라인<2·빈 이미지슬롯 등 심각)면 고쳐 재검, (2) `python3 scripts/verify_claims.py output/<MMDD>/05_draft.md output/<MMDD>/03_verified.json` — unmatched 수치는 03_verified 근거로 고치거나 해당 문장을 빼라(환각 차단). 통과 후 발행. 조립본(`digest.md`)이 나오면 `python3 scripts/gates.py <MMDD>`로 게이트 3종(구조·수치·figure)을 한 번에 다시 돌린다(실패 exit 2). 가드 훅(`hooks/guard.py`)이 등록된 환경에서는 Notion 쓰기 직전에 같은 게이트가 다시 실행되어, 통과하지 못하면 발행 호출 자체가 거부된다.
5. **[영수증]** 발행 종료 시 assembler가 `output/<MMDD>/publish_receipt.json`에 `{status:'published'|'partial'|'failed', publish_url, images:{inserted,failed}}`, `output/<MMDD>/run_summary.json`에 `{run_date,window,candidates:{raw,in_window,verified},selected,images_count,publish_status,publish_url}`를 반드시 기록한다(cron이 이 status로 성공을 판정).
6. **[헤드리스 한계]** Notion MCP(OAuth) 인증이 안 잡혀 발행이 불가하면 `09_publish_blocked.txt`에 사유를 남기고, 가능한 산출물(`05_draft.md`/`06_images`)은 끝까지 만든 뒤 PushNotification으로 '발행만 사람이 한 세션 열어 마무리 필요'라고 사람을 호출한다.
