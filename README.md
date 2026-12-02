# 신청주의 극복: Gemma로 읽은 법령과 ‘먼저 챙김’ 후보

국민이 신청서를 내야 비로소 시작되는 일 가운데, 행정이 이미 가진 정보로 먼저 처리하거나 동의만 받아 시작할 수 있는 일은 무엇일까? 이 저장소는 그 질문으로 맥미니에서 진행한 2026년 11월 법령 분석의 결과를 공개한다. **처음 볼 자료는 [서류 제출 면제 후보 1,160건](original/gemma/document-exemption-candidates.csv)과 [먼저 챙김 후보 104건](original/first-serve/candidates.csv)**이다.

예컨대 보험료 과납액 반환의 경우 연구진의 모델 판독은 공단에 이미 충당·반환결정 기록이 있다는 점을 들었다. 두 판독은 ‘먼저 줄 수 있음’과 ‘알리고 동의만 받으면 됨’으로 갈렸다. 공개표는 더 신중한 후자로 분류하고, 법률·조문과 양쪽 판단을 함께 남긴다. **실제로 신청이 폐지됐다는 뜻이 아니며, 법 개정 가능성을 포함한 연구용 후보다.**

## 어떤 자료를 보면 되나

| 질문 | 결과 | 파일 |
|---|---:|---|
| 최초 Gemma 실험에서 어떤 규범을 읽었나? | 2026-11-04 파일럿, 첫 판독 규범 8,741행 | [판독표](original/gemma/initial-pilot.csv) · [표본 검증](original/gemma/pilot-metrics.json) |
| 신청할 때 무엇을 내야 하나? | Gemma가 판독한 조문 12,223개 | [조문별 표](original/gemma/articles.csv) · [Gemma 직접 판독 JSONL](original/gemma/readings.jsonl) |
| 직접 내는 서류인가, 행정이 확인하는 자료인가? | 검토 후 조문·서류 연결 32,097건 | [서류와 근거 조문](original/gemma/documents.csv) · [집계](original/gemma/summary.json) |
| 어떤 신청을 유지·간소화하거나 없앨 수 있나? | 신청 사건 12,093건의 후속 판정 | [사건별 판정](original/first-serve/event-assessment.csv) · [법령·조문과 연결](original/first-serve/event-structure.csv) |
| 행정이 먼저 챙길 후보는 무엇인가? | 먼저 줄 수 있음 29건, 먼저 알리고 동의 75건 | [후보 CSV](original/first-serve/candidates.csv) · [읽기용 HTML 파일](index.html) · [분석 요약](original/metadata/graph-summary.md) |

## 모델과 숫자를 읽는 법

- **초기 파일럿:** Gemma 4 26B가 신청요건·신고·제출의무 등을 판독했다. 초기 모델은 위촉 자격 등을 신청요건으로 과다 분류하고 신고·제출의무를 놓치기도 했다. 전체 규범의 최종 판독에는 Terra가 사용됐다. 전체를 Gemma 단독 결과로 보지 않는다.
- **후속 서류 분석:** 맥미니의 `locals/gemma-4-26b-a4b-it`가 신청·청구·신고 조문에서 서식, 제출서류, 제출 방식, 기한·실권 표현을 읽었다. 입력 12,225개 중 성공 12,223개. JSONL은 성공 응답의 판독 필드만 보존했다. `readings.jsonl`의 `id`와 두 CSV의 `hash`가 같은 조문이다. 모델이 뽑은 서류 표현 32,127건 중 30,729건은 원문 표현 그대로였고, 나머지 1,398건은 추가 검토해 30건을 제외했다. **32,097건은 서로 다른 서류 종류 수가 아니다.**
- **먼저 챙김 판단:** 신청 사건의 요건·계기·행정 보유 자료를 연결한 후속 작업이다. 후보 104건의 마지막 판단에는 Sonnet과 Gemini Argon을 썼다. `judges`에는 각각의 결론, `why`에는 근거가 있다. 같은 `event`로 전체 사건표의 법령·조문과 대조할 수 있다. 모델의 의견 일치와 법률상 확정은 다르다.

공개 법령에 기초한 개인 연구이며, 정부 공식 결정이나 현재의 수급자 안내가 아니다. 실제 적용 전에는 [국가법령정보센터](https://www.law.go.kr/)의 현행 조문을 확인해야 한다. [신청·지급 기한 추출 실험](supplementary/deadlines/README.md)은 12월에 만든 별개 부록이다.
