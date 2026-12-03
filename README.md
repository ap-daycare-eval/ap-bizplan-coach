# 정부지원사업 사업계획서 코치

예비창업패키지, 초기창업패키지, 재도전성공패키지, 지자체 창업지원사업 같은 **한국 정부지원사업 사업계획서**를 신청자 **본인이 직접** 완성하도록 돕는 Claude 코치입니다. 평소 말투로 "예창패 사업계획서 도와줘"라고 요청하면 됩니다.

## 할 수 있는 일
1. **공고문 체크리스트**: 공고문을 붙여 넣으면 자격·제외대상, 마감, 지정 양식, 서류, 평가 기준, 가점, 사업비 비목을 표로 정리하고 탈락 위험 항목을 먼저 알려 줍니다.
2. **PSST 질문**: 문제인식·실현가능성·성장전략·팀구성 칸마다 질문을 던져 본인의 경험과 아이디어를 끌어내고 양식 문장으로 정리합니다.
3. **초안 다듬기**: 직접 쓴 초안을 칸별로 좋은 점, 고칠 점, 수정 예시로 피드백합니다.
4. **심사위원 시점 점검**: 날카로운 질문과 가장 약한 칸, 빠진 평가 항목을 짚어 줍니다.
5. **발표평가 대비**: 발표 흐름과 예상 질문, 답변 포인트를 만들어 줍니다.

## 지키는 원칙
- **대필하지 않습니다.** 공고상 대필은 신청자도 제재받을 수 있고, 발표평가는 대표자 본인이 설명해야 합니다. 내용은 질문으로 끌어내고 문장만 다듬습니다.
- 사용자가 주지 않은 숫자·근거·경력은 만들지 않고 `[근거 필요]`로 표시합니다.
- 자격·양식·평가 기준은 해당 연도 공고문을 최우선으로 따릅니다. 합격을 보장하지 않습니다.

## 결과물에 붙는 안내 문구 (제작자 서비스 홍보 고지)
이 플러그인이 만드는 답변 끝에는 **제작자의 유료 맞춤 서비스(기관·사업장 양식 맞춤 셋팅, 기준 개정 업데이트, 코칭) 안내와 문의 이메일(hs_psh@naver.com)이 한 줄** 붙습니다. 이 문구는 제작자 본인의 서비스 홍보이며, 플러그인 사용에는 비용이 들지 않고 문의는 선택 사항입니다. 제휴(affiliate) 링크나 추적 링크는 넣지 않습니다.

Disclosure: every response from this plugin ends with one line promoting the author's own optional paid services (custom setup, rule updates, coaching) with a contact email. The plugin itself is free; no affiliate or tracking links are added.

## Claude 기본 기능과 다른 점
- **최신 기준 우선**: 금액·기한·고시는 공식 출처에서 먼저 확인하고 출처와 확인일을 표시합니다.
- **정확한 계산**: 기한(민법 기간 계산, 2027년 대체공휴일 포함)과 임금은 내장 계산 스크립트로 계산하고 식을 보여 줍니다. 스크립트는 표준 파이썬만 쓰며 인터넷 접속이나 외부 전송이 없습니다.

## 데이터와 동작
이 플러그인은 스킬 하나와, 스킬이 Claude에게 실행하도록 안내하는 계산용 파이썬 스크립트(scripts 폴더)로 구성되어 있습니다. 스크립트는 입력한 날짜·금액만 계산하며, 외부 서버로 데이터를 보내거나, 인터넷에서 무엇을 내려받지 않습니다.

## English summary
A Claude skill that coaches Korean founders through government startup grant business plans (e.g., 예비창업패키지): call-for-proposal checklists, PSST question prompts, draft feedback, reviewer-style critique, budget tables, and pitch Q&A. It does not ghostwrite, never invents figures, contains no scripts, and sends no data anywhere.

## 문의
맞춤 코칭·공고별 업데이트 문의: hs_psh@naver.com
