# 작업 지침

- `skills/write-career-description/SKILL.md`와 변경 대상 참조자료를 먼저 읽는다.
- 한국어는 [korean-writing-skills](https://github.com/ContextualWisdomLab/korean-writing-skills)의 korean-editing을 적용해 편집한다. 수치·조건·출처의 의미를 대조하고, 직접 인용과 과거 평가의 입력·응답 원문은 보존한다.
- 공고를 추가할 때 공식 원문, 정확한 직무명, URL, 확인일, 게시·마감일 표시 여부와 열람 범위를 기록한다. 검색 스니펫을 본문 확인으로 표시하지 않는다.
- 새 직무·전문 분야는 그 직무 자체의 목적·책임·판단·산출물을 조사한다. 기존 스킬에 사례가 없다는 이유로 미확정 상태나 분류 범위 밖에 두지 않는다. 직무에 관한 지식이 부족한 경우와 후보자의 사실을 확인하지 못한 경우를 구분한다.
- 원문은 링크와 짧은 자체 요약으로 보존한다. 공개 공고를 실제 합격 사례로 표현하지 않는다.
- 후보자의 기간·공식 직함·실제 역할·학력·수치·인과·본인 기여를 유지한다. 새로운 사실을 지어내어 채용 조건에 맞추지 않는다.
- 핵심 경험을 서술할 때는 왜 그 일이 필요했고, 왜 해당 방법을 택했으며, 결과가 왜 의미 있는지 근거를 들어 설명한다. 독자가 품을 의문에 답하는지 점검하되, 외부 공고의 목적을 후보자가 실제로 판단한 이유로 옮기지 않는다.
- 수정은 필요한 스킬과 참조자료에 한정한다. 한국어 문장 수정은 의미와 조건을 보존한다.
- 실제 후보자 자료, 내부 절대경로, 인증 정보, 비공개 기록은 커밋하지 않는다.
- 구조 검증, 상대 링크 확인, 변경된 동작의 합성 사례 적용을 수행한다. 결과는 관찰한 범위에서만 보고한다. 실제 채용 효과를 검증했거나 타당성을 입증했다고 주장하지 않는다.
- 새 기능·실행 스크립트·자동화는 반복 필요가 확인될 때만 추가한다. 사용자 요청 없이 외부 지원서 전송·공개 범위 변경을 하지 않는다.
- 다른 작업자의 파일과 변경을 보존하고 강제 푸시하지 않는다. 커밋과 원격 게시 상태를 구분해 보고한다.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
