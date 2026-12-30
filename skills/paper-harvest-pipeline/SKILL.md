---
name: paper-harvest-pipeline
description: "논문 PDF 확보·풀텍스트 변환·다중 축적처 편입. DOI 목록, 받은 PDF, 단일 논문, ILL 목록을 처리한다. 검색은 paper-lookup/research-lookup, 체계적 문헌조사는 literature-review 소관."
---

# paper-harvest-pipeline

입력 3모드: (A) DOI/서지 목록(리서치 런 산출물), (B) 받은 PDF(카톡 받은 파일·이메일 첨부), (C) 단일 논문.
모드 B는 PDF에서 서지를 추출해 1단계 검증을 수행하고, 확보된 파일은 2단계 다운로드만 건너뛴다. DOI가 없는 자료는 제목·저자·연도·출처로 확인하고 DOI를 만들어 넣지 않는다.

## 1. DOI 전건 재검증

서치 에이전트 자가보고 불신. 편입 전 Crossref로 전건 재조회 — title 대조, `title_mismatch` 잡기.
수기 전사 DOI는 환각 전과 있음(lessons/2026-08-12-hand-transcribed-dois-hallucinate).

## 2. 수확 사다리 (위에서부터, 실패 시 다음 단)

1. **OA 직수확** — repository 우선(lessons/2026-08-12-oa-pdf-harvest-repository-first), Unpaywall/출판사 OA.
2. **로욜라(교내 프록시) 크롬 탭** — 사용자가 로그인해 둔 탭 경유.
   - 로그인 탭 절대 닫지 말 것. 논문 탭만 닫는다.
   - 쿨다운 걸리면 대기열로 빼고 나중에 재시도(즉시 실패 처리 금지).
   - 다운로드 폴더 기준선 잡고, 매 건 `%PDF` 매직 + 파일 크기 실확인.
   - Alt-click·다운로드 차단 함정: lessons/2026-08-19-chrome-session-pdf-harvest-altclick-and-download-blocks.
3. **사용자 1클릭 몫** — CAPTCHA·결제 장벽은 우회 금지, "이 링크는 직접 받아달라"로 명시적 핸드오프.
4. **ILL 신청목록** — 최종 폴백. 저널·권호·페이지·DOI 완비 md로 정리, 현재 연구에서의 필요 시점·우선순위 표기.

미확보 논문은 침묵 누락 금지 — DOI 목록을 명시적 산출물로 남긴다.

## 3. 풀텍스트 변환

- 티어링: 핵심 논문 = marker-pdf/fitz 풀변환, 나머지 = 구조화 노트.
- `papers_md/` frontmatter 필수 키: citekey · doi · type · `pdf:` (실보유 여부 — 문서의 "보유" 서술 신뢰 금지).
- 초록만 확인 = 미편입. 원문 아니면 검증 주장 금지.
- 병렬화는 독립적인 대량 배치이고 현재 도구·자원이 지원할 때만 사용한다. 단일 논문에 고정 모델·에이전트 수를 요구하지 않는다.

## 4. 편입 체크리스트

해당 프로젝트에서 사용하는 축적처와 요청 범위를 먼저 확인한다. 대상마다 완료·미완·범위 밖을 기록한다. 아래 대상 중 승인된 편입 범위의 누락이 있으면 전체 완료를 주장하지 않는다. 이 절차는 여러 서비스의 원자적 트랜잭션을 보장하지 않는다.

- [ ] `papers/` PDF 리네임·배치
- [ ] `.bib` 갱신
- [ ] `논문목록.csv` / `sources.jsonl` 갱신
- [ ] Zotero — 이 파이프라인의 기존 로컬 쓰기는 커넥터(127.0.0.1:23119)를 사용하며 해당 커넥터에는 항목 수정 엔드포인트가 없다. 이는 Zotero Web API 전체의 제한이 아니다. pyzotero 쓰기로 전환하려면 요청 범위와 실제 인증·대상 라이브러리를 확인한다. 메타데이터는 넣기 전 `html.unescape`(RDF 임포터가 `&amp;` 등 엔티티 미복원 — 41건 오염 전례). 수리 필요 시 JS 파일 생성 → 사용자가 Zotero Run JavaScript로 실행 → 건수 회신 받는 핸드셰이크.
- [ ] Obsidian 연구 brain — 중앙 인덱스만 걸지 말고 카테고리 MOC로 상호 연결
- [ ] 리뷰/연구 문서 인용 동기 — 루트뿐 아니라 **분할본까지** (사용자가 따로 지시해야 했던 전례)

## 5. 커버리지 불변식

편입 후 대조: PDF ↔ md 1:1. md 없는 PDF = 결함. 야간/루프 중 추가된 파일이 변환·대조에서 빠지는 사고 2회 전례 — 매 라운드 종료 시 숫자로 보고(예: "PDF 37 / md 37 / bib 37").

## 환경 노트

- 대형 팬아웃은 데스크탑에서(노트북 Claude Desktop 크래시 전례 2회).
- papers_md는 Obsidian 03_papers와 정션 관계 — 자기복사 금지(lessons/2026-08-27-obsidian-03papers-is-junction).
- Notion 게시가 따라오면 `../_shared/notion-conventions.md` 적용.
