# English Adaptation Research Report

## 핵심 요약

이 연구의 핵심 결론은 단순하다. 이 25개 한국어 코퍼스를 영어로 옮길 때 보존해야 하는 것은 “문장”보다 “사고의 순서”다. 이 코퍼스는 대체로 구체적 장면이나 사람에서 시작해, 표면 문제를 제시하고, “그런데”로 방향을 틀어 더 깊은 구조를 짚은 뒤, 일반 원리와 조용한 결론으로 닫는 방식으로 반복된다. 제목도 짧고 단정하며, 본문은 번호 매기기와 실용적 비유를 통해 논리를 천천히 전개한다. 영어화의 목표는 원문의 문장을 세련되게 재창조하는 것이 아니라, 같은 사람이 영어로 생각할 때도 같은 순서로 사고하고 같은 리듬으로 판단하는 느낌을 살리는 것이다. 

그리고 바뀌어야 하는 것도 분명하다. 한국어의 “~할 필요가 있다”, “문제는”, “중요한 것은”, “그런데”, “잘 되시길 바란다~”, “p.s. 댓글은 서로에게 도움됩니다” 같은 패턴은 영어에서 그대로 옮기면 경직되거나 어색하거나, 반대로 지나치게 설교조로 들릴 수 있다. 따라서 영어 버전은 의미를 옮기되 어조는 조금 낮추고, 단정은 유지하되 권위는 약화해야 한다. 특히 한국어 코퍼스에 자주 드러나는 멘토·상담자 화자는 영어에서는 “young student-observer” 화자로 조정해야 자연스럽다. 이것은 문체 약화가 아니라 화자 정합성 회복이다. 

실행 관점에서 가장 좋은 방법은 전면 병렬 코퍼스 구축이다. 즉, 25개 글 전체를 대상으로 각 글마다 두 개의 영어 버전을 만든다. 첫째는 구조 보존형 번역이다. 둘째는 자연스럽되 과하게 polished되지 않은 영어 적응본이다. 그리고 각 글마다 번역 손실 노트, 제목 적응 노트, 재사용 가능한 구문 매핑, 번호 구조 유지 여부를 별도로 남긴다. 이 방식이 비용은 크지만, 이후 `english-blog-style-writer`를 만들 때 가장 안정적이다. 새 글 생성에서는 이후에 Korean-first → English adaptation 흐름을 부분적으로 병행하면 된다. 이 방향은 사용자가 직접 요청한 Option E 중심 워크플로와도 맞다. 다만 현재 업로드된 자료에서는 `SKILL.md`, `data/style_analysis_report.md`, `checklists/style_match_checklist.md`, `templates/blog_generation_prompt.md`, `examples/output_olive_better_style.md`, `examples/output_olive_better_long_style.md`의 실제 내용은 확인되지 않았고, 이 보고서는 실제로 업로드된 25개 코퍼스 파일과 요구사항 프롬프트를 중심으로 작성되었다는 점은 명시해둘 필요가 있다. 

## 한국어 코퍼스에서 반드시 보존해야 하는 것

가장 먼저 보존해야 할 것은 시작 방식이다. 이 코퍼스는 추상 명제로 열지 않는다. “얼마 전 한 분을 만났다”, “최근 이런 장면을 봤다”, “예전에 이런 사례가 있었다”처럼 구체적 만남, 관찰, 사건, 대화를 먼저 놓고 독자를 그 장면 안으로 데려간 뒤 생각을 펼친다. 이 때문에 글이 조언문이면서도 설교처럼 들리지 않는다. 영어로 옮길 때도 첫 문장부터 thesis를 던지기보다, scene-first 구조를 유지해야 같은 사람처럼 느껴진다. 

두 번째는 번호 구조다. 25개 글 중 다수가 `1. 2. 3.` 형태의 번호나 번호 안의 하위 리스트를 사용하며, 특히 사례 → 해석 → 원리 → 적용의 흐름을 관리하는 장치로 기능한다. 이 번호는 보고서적 딱딱함이 아니라 생각을 정리하는 손맛에 가깝다. 영어에서도 이 번호 구조를 버리면 코퍼스의 핵심 리듬 하나가 사라진다. 다만 영어에서는 문단 길이 조정이 필요하므로, 동일한 번호 구조를 유지하되 각 번호 아래의 문단 수와 문장 길이를 약간 줄이는 쪽이 좋다. 

세 번째는 “표면 문제에서 구조 문제로 내려가는 전환”이다. 이 코퍼스의 핵심 엔진은 ‘겉으로는 A처럼 보였으나, 실제 문제는 B였다’는 구조다. 실제로 “그런데”, “그러나”, “문제는”, “결국”, “중요한 것은” 같은 연결이 자주 반복되며, 이는 글의 논리적 회전축 역할을 한다. 한국어 원문에서는 `그런데`가 적어도 수십 차례 등장하고, `그러나`, `결국`, `중요한 것은`, `문제는` 역시 반복적으로 쓰인다. 이 반복은 단조로움이 아니라 이 코퍼스의 사고 습관이다. 영어에서도 “But”, “However”, “The real issue is…”, “What matters is…” 식으로 이 회전축을 살려야 한다. 

네 번째는 실용적 비유다. 조직은 게임, 일하는 방식은 운전, 역량은 근육, 독립은 경험을 시장의 언어로 번역하는 일, 리더 역할은 축구 감독의 역할로 설명된다. 이 비유들은 문학적 장식이 아니라 구조 설명용 장치다. 영어에서도 metaphor는 살려야 하지만, 시적이거나 witty하게 바뀌면 코퍼스의 평범하고 성찰적인 분위기가 깨진다. 그러므로 “career as training”, “organization as a game”, “work style as driving”, “retail as behavior design” 같은 식으로 기능적 비유를 유지하는 것이 바람직하다. 

다섯 번째는 결론의 질감이다. 이 코퍼스는 공격적으로 결론을 몰아붙이지 않는다. 대신 “한번 생각해볼 필요가 있다”, “기억할 필요가 있다”, “이것이 더 중요하다”, “잘 되시길 바란다~”, 혹은 p.s. 한 줄로 조용히 닫는다. 영어 버전도 마지막 줄이 단단하되 과장되지 않아야 한다. 즉 “This may be worth thinking about.”, “That is what matters more.”, “It is worth remembering.”처럼 낮은 톤의 마침표가 필요하다. 

마지막으로 보존해야 하는 것은 투박함이다. 이 코퍼스에는 일부 반복, 약간의 거친 전개, 플랫폼 흔적, 긴 호흡, 자연스러운 말맛이 함께 있다. 사용자가 요청한 연구 방향 역시 “better English”가 아니라 “same-person thinking”을 우선하라고 명시한다. 따라서 영어 적응은 polished prose를 만드는 작업이 아니라, 투박함을 잃지 않으면서 읽히게 만드는 작업이어야 한다. 

## 영어에서 반드시 바꿔야 하는 것

영어화에서 가장 먼저 바꿔야 하는 것은 한국어 종결어미의 습관이다. 한국어의 `~할 필요가 있다`, `~라고 생각한다`, `~일 수 있다`, `~처럼 보인다`는 이 코퍼스의 판단 강도를 미세하게 조절하는 핵심 장치다. 그러나 이를 영어로 매번 `there is a need to`, `I think`, `it may be`, `it seems`로 옮기면 지나치게 딱딱하거나 약해질 수 있다. 따라서 영어에서는 문장 목적에 따라 `needs to`, `is worth`, `may be less about A and more about B`, `from where I stand` 등으로 다양화해야 한다. 

또 하나는 `그런데`와 `문제는`이다. 한국어에서 `그런데`는 강력한 전환이다. 반전이 아니라 초점 이동이다. 영어의 `But`가 가장 가까우나, 모든 경우를 `But`로 처리하면 유치하거나 공격적으로 들릴 수 있다. 어떤 경우에는 `But after looking more closely`, `But the real issue was`, `Still`, `And yet`, `The difficulty is…`가 더 맞다. 마찬가지로 `문제는`도 `The problem is…`만 고집하면 감정이 강해지고 매체 톤이 바뀔 수 있다. 영어에서는 `The real issue is…`, `What makes this difficult is…`, `This is less about A and more about B.`로 분산하는 편이 좋다. 

`중요한 것은` 역시 literal translation을 조심해야 한다. `The important thing is…`는 영어에서 다소 교과서 같고 말맛이 죽기 쉽다. 이 코퍼스의 `중요한 것은`은 사실상 논리의 압축 결론이므로, 영어에서는 `What matters is…`, `The point is…`, `What matters more is…`, `In the end, what mattered was…` 같은 식으로 바꾸는 것이 자연스럽다. 

`잘 되시길 바란다~`와 `p.s. 댓글은 서로에게 도움됩니다`는 특히 그대로 옮기면 안 된다. 전자는 한국어의 따뜻한 마감 인삿말인데, 영어로 `I hope it goes well for you~`라고 옮기면 어색하고 모방 티가 강해진다. 이 표현은 글의 결말이 아니라 코퍼스의 인간적 거리감 표현이므로, 영어에서는 `I hope it turns out well.` 혹은 상황에 따라 아예 생략하는 편이 낫다. 후자는 플랫폼 습관이므로 skill 설계 단계에서 artifact로 처리해야 한다. 실제로 사용자가 별도 프롬프트에서 플랫폼 흔적과 citation marker를 재현하지 말라고 강하게 지시한 방향과도 일치한다. 

제목 끝의 `--`나 `---`도 영어에서 재검토가 필요하다. 한국어에서는 여운과 블로그 질감을 주지만, 영어에서는 자칫 옛 블로그 느낌이나 formatting artifact처럼 보일 수 있다. 그렇다고 완전히 폐기할 필요는 없다. 영어 스킬에서는 기본값을 “calm declarative title”로 두고, 코퍼스 질감을 의도적으로 살리고 싶을 때만 trailing dashes를 선택적으로 허용하는 방식이 좋다. 

다음 표는 특히 영어화 시 literal translation을 피해야 하는 핵심 항목과 권장 적응을 정리한 것이다. 아래 표의 목적은 자연영어화가 아니라 코퍼스 리듬을 잃지 않는 영어화다. 

| 한국어 항목 | 그대로 옮기면 생기는 문제 | 권장 영어 적응 | 톤 경고 | 예시 |
|---|---|---|---|---|
| ~할 필요가 있다 | 관료적, 딱딱함 | needs to / is worth / it helps to | 지나친 must 금지 | `To work well here, it helps to understand what counts as a win.` |
| ~라고 생각한다 | 매번 쓰면 약함 | I think / It seems to me / From where I stand | every paragraph마다 쓰지 말 것 | `From where I stand, this was less about skill and more about positioning.` |
| 그런데 | But만 반복 시 유치함 | But / Still / And yet / But after looking more closely | aggressively argumentative tone 금지 | `But after looking more closely, the issue was not effort.` |
| 문제는 | The problem is만 반복 시 공격적 | The real issue is / What makes this difficult is | harsh critique 금지 | `The real issue was not the product itself.` |
| 중요한 것은 | textbook tone | What matters is / The point is | motivational quote처럼 만들지 말 것 | `What matters is not speed alone.` |
| 잘 되시길 바란다 | 어색한 직역 | I hope it turns out well / Wishing you well | 마지막에 남용 금지 | `I hope it turns out well.` |
| p.s. 댓글은 서로에게 도움됩니다 | 플랫폼 artifact | 대체로 삭제 | unless platform-specific, 보존하지 말 것 | 생략 |
| 존댓말 멘토 화자 | 가짜 권위 | student-observer voice | fake mentor voice 금지 | `I may be wrong, but this made me think about…` |
| 긴 한국어 문장 | 영어에서 늘어짐 | 2문장으로 분할 | 너무 clipped하게도 하지 말 것 | `At first it looked small. But it changed the whole structure.` |
| 구조/관점/문제 반복 | 영어에서 무거움 | structure / frame / issue / way of looking / what matters | 같은 명사 반복 과다 주의 | `The issue was structural, not personal.` |

## 글별 번역 및 적응 분석

아래 섹션은 25개 글 전체를 대상으로, 각 글의 주제, 구조 보존형 영어 번역 방향, 자연스럽되 비-polished한 영어 적응 방향, 그리고 번역 손실 포인트를 정리한 것이다. 실제 영어 자산 구축 시에는 이 섹션을 바탕으로 각 글마다 `structure-preserving version`과 `adapted version` 파일을 따로 두는 것이 좋다. 전체 원문은 단일 코퍼스 파일 안에 묶여 있으며, 개별 per-post 파일명은 현재 업로드 기준으로는 지정되어 있지 않다. 

**글 1 — 조직의 게임의 룰을 이해하라**  
- 주제: 조직 적응, 게임 룰, 회사별 맥락, 승진과 인정의 비공식 구조  
- 구조 보존형 영어 번역  
  1. The professionals who come to me are usually smart, capable, and strong on paper. But their difficulty is often not skill itself.  
  2. General answers in books do not always apply as they are, because every company has a different context.  
  3. What matters most in organizational life is understanding the rules of the game in that company, team, and boss.  
  4. Many sincere high performers dismiss this as politics and just do what they believe is right. But that often limits their influence.  
  5. If someone does not want to play by such rules, they should either join a company that can accept them or build their own company.  
  6. Otherwise, they need to understand the rules where they are and grow within them.  
  7. That means understanding what counts as scoring, who the referee is, what counts as a foul, whether it is an individual or team game, and how fast the game moves.  
- 자연 적응형 영어 버전  
  `Many capable workers do not struggle because they are weak. They struggle because they read performance as a technical problem when it is often a contextual one. In one company, visibility matters. In another, restraint matters. In one team, individual firepower is rewarded. In another, it is treated as a threat. So the question is not whether one general rule is right. The question is what game is actually being played where you are.`  
- 번역 손실 노트  
  - `정치력`은 politics로 직역 가능하지만 부정적 뉘앙스가 강해질 수 있다.  
  - `무경계인`은 borderless person / boundary-crossing person 중 하나를 따로 설계해야 한다.  
  - 스포츠 비유는 영어로도 강하지만 한국어의 생활 조언 톤은 살짝 약해진다. 

**글 2 — 좋은 상사는 성장시키고, 나쁜 상사는 움직이게 한다**  
- 주제: 상사, 우연한 커리어 전환, 부정적 경험의 기능  
- 구조 보존형 영어 번역  
  1. I read someone’s post saying that one of the benefactors in his life was a boss who had made his life difficult.  
  2. At first, that sounded strange.  
  3. But his explanation made sense: that boss became the final trigger that pushed him out of a stagnant place.  
  4. Careers do not unfold only through plans. Chance events and chance people matter.  
  5. Interestingly, in working life, that chance person is often a boss.  
  6. When people ask what workers worry about most, the answers are career, boss, and relationships.  
  7. If the company is fine and only the boss is difficult, it is worth first trying to stabilize yourself and find a way to work around it.  
  8. But if there is no hope even after time passes, then quietly look for alternatives.  
  9. I have also had such experiences.  
  10. A good boss helps us grow. A bad boss may still make us move.  
- 자연 적응형 영어 버전  
  `A bad boss does not need to be romanticized. But careers are not opened only by good people. Sometimes the person who supports you teaches you one lesson. Sometimes the person who exhausts you forces a decision you would not have made on your own. The experience itself may still have been unfair. But unfair does not mean useless.`  
- 번역 손실 노트  
  - `은인`은 benefactor, life teacher, unlikely benefactor 중 문맥별 선택이 필요하다.  
  - 마지막 결론의 담담함이 영어에서는 명언처럼 보일 위험이 있다.  
  - “움직이게 한다”는 physical motion이 아니라 career movement다. `pushes us to move`가 적절하다. 

**글 3 — 좋은 커리어만으로는 사업이 되지 않는다**  
- 주제: 독립, 지식 사업, need vs want, 상품화, 신뢰 형성  
- 구조 보존형 영어 번역  
  1. I met two people who had left their companies to build independent businesses.  
  2. One turned deep cosmetics industry experience into education packages and then consulting.  
  3. The other had strong HR experience but entered low-paid time-based coaching without a scalable structure.  
  4. These two cases suggest three things: the market pays for need before desire, experience must be productized, and expertise must be made visible to become trust.  
  5. To build an independent knowledge business, you need a program that solves pain, a marketable structure, and visible credibility.  
  6. The second person needs sharper positioning and trust-building content.  
  7. Independence does not begin when you leave a company.  
  8. It begins when your experience is translated into a language the market will buy.  
- 자연 적응형 영어 버전  
  `A strong career does not turn into a business by itself. In a company, experience is already validated by titles, systems, and employers. Outside, it is not. Outside, the market asks different questions: What pain do you solve? What can I buy? Why should I trust you? The first independent professional had begun answering those questions. The second had not yet turned experience into structure.`  
- 번역 손실 노트  
  - `상품화`는 productize가 가장 가깝지만 너무 startup jargon처럼 들릴 수 있다.  
  - `시장이 사는 언어로 번역`은 이 코퍼스의 핵심 메타포이므로 그대로 살릴 가치가 크다.  
  - 마지막의 “잘 되시길 바란다~”는 영어에서는 약하게 조정해야 한다. 

**글 4 — 감사는 표현할수록 커진다**  
- 주제: 감사 표현, 실명 언급, 뜻밖의 파급효과  
- 구조 보존형 영어 번역  
  1. I usually do not use real names when mentioning people on SNS or on my blog, but sometimes I do when I want to express gratitude.  
  2. A post about a former teacher reached the teacher’s family after his death.  
  3. A post about a former boss later affected a CEO hiring decision.  
  4. A post about a former colleague reached that colleague through his son.  
  5. Gratitude is beautiful even when kept in the heart, but when expressed it can reach someone and sometimes return in unexpected ways.  
- 자연 적응형 영어 버전  
  `Gratitude does not always stay where it starts. Sometimes it travels farther than you think. You write a note to remember someone, and it reaches a family, a son, or even a future employer. That is why gratitude is not only a private feeling. It can also be a quiet social force.`  
- 번역 손실 노트  
  - 이 글은 조언문보다 에세이 성격이 강해 영어에서도 숫자를 줄여도 된다.  
  - 한국어의 담백한 정서가 너무 sentimental English로 번역되면 톤이 무너진다.  
  - “감사는 나눌수록 커진다”는 cliché처럼 들리지 않게 앞선 사례와 붙여야 한다. 

**글 5 — 중요한 것은 다음 행동이다**  
- 주제: 전직 직원의 우연한 선택, 후회 이후의 행동, 투자, 경제적 자유  
- 구조 보존형 영어 번역  
  1. A former employee visited me almost twenty years later.  
  2. He had left not for another company, but to run a franchise in a regional city.  
  3. That decision came from seeing long lines and imagining quick money.  
  4. The business went well, but housing prices in Seoul rose much faster than his savings, which shocked him.  
  5. Instead of collapsing, he began studying U.S. stocks while continuing his main work.  
  6. He also wrote an anonymous investment blog to keep himself disciplined.  
  7. Years later, he had reached financial freedom.  
  8. Listening to him, I thought life is a chain of accidental decisions.  
  9. What matters more than regret is what one does after regret.  
  10. Financial freedom may be less about a more expensive house and more about time lived on one’s own terms.  
- 자연 적응형 영어 버전  
  `The story was not about a perfect decision. It was about a wrong turn that did not end there. He felt regret, saw what he had lost, and still kept building from where he was. That is what changed the arc. Not the first choice, but the next one.`  
- 번역 손실 노트  
  - 제목의 `다음 수다`는 실제 의도상 `다음 행동` 혹은 `what comes next`로 재해석하는 편이 정확하다.  
  - `축적과발산` reference는 artifact/내부 세계관으로 분리 관리해야 한다.  
  - 영어에서는 투자 서사가 self-help처럼 보일 위험이 있어 낮은 톤을 유지해야 한다. 

**글 6 — 파는 능력**  
- 주제: 독립/제2커리어에서 판매 능력의 핵심성  
- 구조 보존형 영어 번역  
  1. Some people succeed quietly with one or two partners rather than through large-scale startup growth.  
  2. For many second-career workers, this model is more realistic.  
  3. Their common feature is the ability to sell.  
  4. People who have sold even one thing often sell other things better too.  
  5. Many long-time corporate workers lack this skill even if their experience is strong.  
  6. So they often jump to grand business plans instead of starting with selling.  
  7. What such people need may be less another credential and more actual training in marketing and sales.  
  8. Business begins when a customer pays their own money.  
- 자연 적응형 영어 버전  
  `The missing skill is often not expertise. It is the ability to propose, market, and sell. Many people leaving organizations still think in terms of credentials, plans, and structures. But quiet independent income often begins with something much simpler. Someone sold something small, learned what moved a customer, and built from there.`  
- 번역 손실 노트  
  - `파는 능력`은 selling ability / ability to sell / commercial ability 중 맥락별 조정 필요.  
  - `장사와 사업의 중간`은 between trading and business 혹은 between commerce and scaled business 정도가 적절하다.  
  - 번호가 없는 원문이므로 영어에서도 짧은 essay형이 가능하다. 

**글 7 — 정체성은 주어지는 것이 아니라 설계하는 것이다**  
- 주제: 커리어 정체성, 무경계인, 자신의 게임 설계  
- 구조 보존형 영어 번역  
  1. I met a worker who had crossed many countries and fields.  
  2. He felt he was not accepted as core in any one domain.  
  3. But I thought he was not someone who belonged nowhere. He was someone who could connect worlds.  
  4. Careers have at least three paths: deep specialization, expansion from a core, and building a new field by connecting domains.  
  5. If you enter an organization, you are pulled into its rules.  
  6. So wherever you are, you need to build a little of your own game as well.  
  7. Identity is not something granted by others. It is something you design out of meaning and direction.  
- 자연 적응형 영어 버전  
  `Some people are weak because they never went deep enough. Others are weak because they have no frame for what they already are. This case was closer to the second. He was trying to enter someone else’s core, when his real strength was in translation, combination, and design across fields.`  
- 번역 손실 노트  
  - `무경계인`은 borderless builder / someone who works across boundaries 등 별도 브랜딩이 필요하다.  
  - 원문의 영어 한 줄 `Play your own.`은 영어판에서는 오히려 유지 가치가 있다.  
  - `카르텔`은 cartel보다 gatekeeping structure가 더 자연스럽다. 

**글 8 — 극단의 경험이 주는 뜻밖의 선물**  
- 주제: 극단적 경험, 수용 범위 확장, 트라우마 관리  
- 구조 보존형 영어 번역  
  1. A worker was suffering because of a rude and micromanaging boss.  
  2. I told him that in one sense it was fortunate to encounter an extreme case at least once.  
  3. Another executive who went through absurd ownership culture later found ordinary startup difficulty easier to handle.  
  4. Extreme family experience also widened my own capacity to understand younger people.  
  5. Extreme experiences can damage people, but if they are processed well they also widen one’s tolerance.  
  6. I too had a period of extreme overload that later made ordinary work feel easier.  
  7. Even current hardship can become an expansion point.  
  8. What matters is not letting the experience become trauma.  
- 자연 적응형 영어 버전  
  `An extreme case is painful while you are inside it. But sometimes it changes your scale. After a truly unreasonable environment, many ordinary frictions look smaller. After one overwhelming stretch of work, you stop panicking at workloads that used to shake you. The gift is not the pain itself. It is the widened range, if you do not let the pain settle as trauma.`  
- 번역 손실 노트  
  - `뜻밖의 선물`은 unexpected gift가 가능하나 너무 sentimental하면 안 된다.  
  - 가족 관련 사례의 말맛은 영어에서 설명이 늘어지기 쉽다.  
  - `통제할 수 있는 것에 집중하자`는 자기계발 문구처럼 들리지 않게 문맥에 묶어야 한다. 

**글 9 — 잃어버린 근육을 쓰는 법**  
- 주제: 회사 밖 역량, 문제정의·기회탐색 근육, 회사를 훈련장으로 쓰는 법  
- 구조 보존형 영어 번역  
  1. Many capable workers in their forties and fifties say they are good at assigned work but not at creating new things.  
  2. The fear is not strange. It is natural.  
  3. If you use only one hand, the other hand weakens. It is not gone. It is simply untrained.  
  4. Corporate life also strengthens some muscles and weakens others.  
  5. Many people misread this lack of training as lack of ability.  
  6. So the answer is not to neglect company work, but to use company work as a way to train the other muscles.  
  7. The accountant example shows this well.  
  8. Her future independence did not damage the company.  
  9. This case shows that company and personal future do not have to conflict.  
  10. The same job can become either wage labor or training, depending on the frame.  
  11. I do not agree with advice that tells ordinary workers to neglect company work and just build a side brand.  
  12. A more realistic path is to make company work itself a training ground.  
  13. Muscles can be trained again.  
- 자연 적응형 영어 버전  
  `The missing thing is often not talent but disuse. Corporate life trains execution, coordination, and reading expectations. It trains some muscles very well. But it weakens others: defining a problem, spotting a market opening, starting under uncertainty. So the practical question is not how to escape the company. It is how to use the company as a better training ground.`  
- 번역 손실 노트  
  - 근육 메타포는 영어에서도 매우 잘 작동한다.  
  - `일잘러`는 high performer 정도로 평탄화해야 한다.  
  - `현실적인 길`의 담담함은 영어에서 preachy해지지 않게 조심해야 한다. 

**글 10 — 묵묵히 일하면 누가 알아줄까**  
- 주제: 침묵과 인정의 오해, 명확한 표현의 필요성  
- 구조 보존형 영어 번역  
  1. I often hear kind workers say they feel betrayed when silent hard work is not recognized.  
  2. One major misunderstanding is believing others will understand even if we say nothing.  
  3. This happens both at home and at work.  
  4. People are less attentive to others than we think, underestimate invisible effort, and judge mainly from visible results.  
  5. So expecting recognition without communication is close to an illusion.  
  6. If you need understanding, you must speak concretely.  
  7. I also used to think stating what I wanted was embarrassing.  
  8. But observation taught me that unspoken expectations make relationships unstable.  
  9. Quiet work is a good attitude. But the belief that quiet work will automatically be seen is dangerous.  
- 자연 적응형 영어 버전  
  `Silence may be a virtue in some moments. But silence is not a communication system. In many relationships, what hurts people is not bad intent but missing information. The boss may not know. The spouse may not know. The partner may not know. So contribution and expectation both need to be expressed.`  
- 번역 손실 노트  
  - `묵묵히`는 quietly, silently, without complaint 중 맥락 조정 필요.  
  - 한국어의 가정 사례는 영어에서 slightly moralizing하게 들릴 수 있다.  
  - `알아서 알아줄 것`은 “they will just know” 정도로 구어체화해야 살아난다. 

**글 11 — 일이 나를 쫓아오는가, 내가 일을 부르는가**  
- 주제: 과로, 일하는 스타일, 운전 메타포, 지속가능한 방식  
- 구조 보존형 영어 번역  
  1. Many hardworking people in their forties feel endless work comes only to them.  
  2. At first, this looks like responsibility.  
  3. But if the situation never changes, the better question is whether one’s way of working keeps pulling in more work.  
  4. So the question changes from “Why does work come only to me?” to “Am I attracting this pattern?”  
  5. Driving offers a useful analogy.  
  6. Work can be similar.  
  7. One leader treated every instruction with equal weight and made the whole team exhausted.  
  8. Another responded lightly where possible and preserved energy for what really needed depth.  
  9. At first the first leader looked more sincere.  
  10. Later it became clear the second was more sustainable.  
  11. Perfectionism helps at some stages.  
  12. But when it becomes the default, both person and team wear out.  
  13. Good work, like good driving, is less about constant tension and more about judgment.  
  14. Most workers are not race-car drivers.  
  15. Before adding endlessly, think about what to subtract and what to do roughly.  
- 자연 적응형 영어 버전  
  `Some people do not simply receive work. They shape the way work arrives. They handle every request at maximum weight, pass the same anxiety down the chain, and then wonder why the whole system becomes heavy. The point is not laziness. The point is calibration.`  
- 번역 손실 노트  
  - 운전 비유는 영어화에 매우 적합하다.  
  - `대충할지`는 sloppy가 아니라 `what can be done lightly` 정도로 옮겨야 한다.  
  - 마지막 AI 언급은 영어 버전에서도 넣되 덧붙인 팁처럼 낮게 처리하는 것이 좋다. 

**글 12 — 좋은 뜻과 뛰어난 업무능력만으로는 부족하다**  
- 주제: 창업, 선한 뜻, 고객별 가치 조정, 이익 구조  
- 구조 보존형 영어 번역  
  1. A former senior manager from a major marketing firm came to me because his business was struggling.  
  2. The problem was twofold: his good intentions were too strong, and although he could work well, he had not learned how to do business.  
  3. His customers had changed, but his way of working had not.  
  4. He was still delivering large-corporate-level quality to small-budget clients.  
  5. I told him value is defined relative to the customer, not by his absolute standard.  
  6. I also told him that good intentions without profit are not sustainable.  
  7. Many strong professionals treat interest in money as vulgar, but that often leaves them financially unprepared.  
  8. Business is not enduring with good intent alone. It is building a sustainable structure.  
  9. If good intent is to last, profit needs to come first structurally.  
- 자연 적응형 영어 버전  
  `He was still working like an excellent corporate department head inside a business that required a founder’s logic. That gap mattered more than his effort. In business, good work is not defined by how much of yourself you give. It is defined by whether the value, the customer, and the profit structure fit each other.`  
- 번역 손실 노트  
  - 한국어 대화체가 강한 글이라 영어에서는 quote를 줄이고 요지 위주로 정리하는 편이 읽히기 좋다.  
  - `속물` 같은 맥락은 vulgar rather than materialistic.  
  - 마지막 응원 문장은 조용히 축소하는 편이 낫다. 

**글 13 — 편안할 때보다 어려울 때 더 강해진다**  
- 주제: 위기, 환경의 단련 기능, 절망하지 않기  
- 구조 보존형 영어 번역  
  1. Many people who come to me are in painful situations.  
  2. In such cases I first help them stabilize their mind and build alternatives.  
  3. I keep feeling that people learn and change more in crisis than in comfort.  
  4. A story about monkeys and tools illustrates this.  
  5. Monkeys had less need to develop tools further.  
  6. Humans had stronger need, and need changed them.  
  7. This suggests environment has visible power in shaping people.  
  8. Comfortable environments often keep people where they are. Harsh environments force new thought and new tools.  
  9. Many lives are not driven by an original grand calling but by unexpected circumstances.  
  10. Conflict, dismissal, failure, or business stagnation can stop a person.  
  11. But what matters most is not collapsing.  
  12. Difficulty comes not only to break you but also to make you into someone else.  
- 자연 적응형 영어 버전  
  `Hardship is not pleasant, and it should not be romanticized. But it often does force a different level of thought. A person in comfort may not change. A person under pressure looks for exits, tools, allies, and interpretations that did not exist before. The task, then, is not to love hardship. It is to survive it without collapsing.`  
- 번역 손실 노트  
  - 종교·철학 인용은 영어에서 별도 맥락 설명 없이 나열하면 과밀해질 수 있다.  
  - `새옹지마`는 proverb로 풀어써야 한다.  
  - 자기위로형 영어로 흐르지 않게 구조적 관찰을 유지해야 한다. 

**글 14 — 관리자는 어디까지 실무를 해야 하나**  
- 주제: 관리자 역할, stage-fit, 축구 비유, AI 시대 관리자상  
- 구조 보존형 영어 번역  
  1. Some leaders complain managers only coordinate and do no real work.  
  2. Some team leads ask the reverse: should they focus on the team or on their own expertise?  
  3. The core question is how far a manager should stay hands-on.  
  4. Soccer offers a good analogy: neighborhood coach, amateur coach, professional manager.  
  5. The real problem is mismatch between stage and management style.  
  6. There is no single answer; it depends on organizational stage and scale.  
  7. A super-hands-on manager may produce visible short-term results while failing to grow the team.  
  8. But a manager who leaves the field entirely also loses judgment.  
  9. In the AI era, the role changes more fundamentally.  
  10. What used to be rewarded was empire-building.  
  11. What may be rewarded next is redesigning work to get more output from a slimmer system.  
  12. Future managers need field understanding, system design, tech fluency, and people leadership together.  
  13. The most difficult generation may be today’s forties.  
- 자연 적응형 영어 버전  
  `The question is not whether managers should do “hands-on work” or not. The question is what kind of hands-on involvement fits the stage of the team. A small, immature team cannot support a pure coordinator. A large, capable team can be damaged by a manager who still plays like the star player. In the AI era, this becomes even sharper.`  
- 번역 손실 노트  
  - 축구 비유는 영어권에서도 강하게 살아난다.  
  - `동네축구`는 neighborhood soccer / pickup soccer 중 선택 가능.  
  - 본문 길이가 길어 영어에서는 번호 안 문단 분할이 특히 중요하다. 

**글 15 — 늑대로 살기로 했다**  
- 주제: solo entrepreneur, wolf metaphor, AI 활용, 신뢰 관계  
- 구조 보존형 영어 번역  
  1. A person working in Singapore visits me whenever he comes to Korea.  
  2. He said he wanted to become a wolf-like businessperson.  
  3. In large companies he had looked like part of a tiger, but alone he had only been a toe.  
  4. Now he wants to be smaller but able to stand in the wild on his own.  
  5. His business is now structured enough that a few hours a day are enough.  
  6. He does not want employees. For bigger hunts, he gathers other wolves.  
  7. In the AI era, he says trust-based relationships are still the main asset in B2B and B2G work.  
  8. I root for him.  
- 자연 적응형 영어 버전  
  `His metaphor was vivid. Inside a giant company, he had seemed part of something powerful. But outside that body, he realized he had not yet learned to survive on his own. Now his goal is not to become a smaller tiger. It is to become a wolf: able to hunt alone, and able to gather a pack only when the prey is too large for one person.`  
- 번역 손실 노트  
  - 동물 비유는 영어에서 오히려 더 강할 수 있어 과도한 dramatization을 조심해야 한다.  
  - `신용과 의리`는 trust and loyalty 정도로 완곡화가 필요하다.  
  - 영어판에서는 macho entrepreneurial tone으로 흐르지 않게 해야 한다. 

**글 16 — 회사에서 경쟁력을 갖추려면**  
- 주제: 해고 위험 역산, 회사 내 경쟁력 체크리스트  
- 구조 보존형 영어 번역  
  1. One article listed five traits of people most at risk in difficult times: poor skill growth, weak results, low visibility, roles easy to automate or offshore, and pure supervisory roles with no execution.  
  2. The reverse of these provides a basic competitiveness checklist.  
  3. So improve skills, create results, make contributions visible, move toward roles harder to automate, and keep a hand in execution if you are a leader.  
- 자연 적응형 영어 버전  
  `This is one of the shorter pieces in the corpus, but even here the logic is the same: take a warning list, invert it, and turn it into a practical rule. In English, this should stay short. The point is not elegance. It is clarity.`  
- 번역 손실 노트  
  - 짧은 체크리스트형 글은 영어에서도 짧게 유지하는 편이 낫다.  
  - 외부 기사 reference는 primary claim보다 framing tool로 낮춰야 한다.  
  - 제목 역시 short utility title로 가면 된다. 

**글 17 — 평가를 판단이 아니라 성장 도구로 활용하라**  
- 주제: 평가, 낮은 평가에 대한 반응, 피드백 문화  
- 구조 보존형 영어 번역  
  1. I lectured to corporate leaders, and many questions came up about evaluation.  
  2. The common question was how to judge correctly and communicate without hurting people.  
  3. I wanted to change the frame from judgment to growth.  
  4. A person who missed a promotion came to ask what to fix.  
  5. I told him honestly that he was seen as cold and too department-centered.  
  6. He changed and was promoted the following year.  
  7. The problem is that many bosses know the growth ceiling issue but do not say it clearly.  
  8. So evaluation should be used as a tool of growth.  
  9. If you are the one evaluated poorly, do not waste the moment only on anger.  
  10. I learned the same lesson through losing proposals.  
  11. Asking for feedback turned some lost clients into supporters.  
  12. Treat failure as a chance to upgrade yourself.  
  13. Over a long career, it also becomes clear that what looks bad now may later turn good.  
- 자연 적응형 영어 버전  
  `A smooth evaluation conversation is not enough. A fair score is not enough either. If the person walks away without seeing the one thing that is blocking the next level of growth, the conversation has failed in a deeper sense.`  
- 번역 손실 노트  
  - `상무 승진` 등 직급 맥락은 영어에서 generalize하는 편이 좋다.  
  - `새옹지마`의 함축은 영어에서 separate sentence로 풀어야 한다.  
  - 이 글의 힘은 사례의 전환이므로 영어에서도 anecdote를 지워선 안 된다. 

**글 18 — 50:50이면 어떤 결정은 하고 어떤 결정은 멈춰야 하나**  
- 주제: 의사결정, two-way door vs one-way door  
- 구조 보존형 영어 번역  
  1. Someone asked whether to take a short educational program or not.  
  2. If cost is low and the decision is reversible, I usually recommend trying it quickly.  
  3. But irreversible decisions are different.  
  4. If the heart is 50:50 on marriage, a job change, or founding a company, I usually recommend not doing it yet.  
  5. Rational decision-making is not about perfect certainty. It is about raising the probability of success.  
  6. Investment looks similar.  
  7. Amazon’s one-way door and two-way door frame is useful here.  
  8. Reversible decisions should often be made with speed. Irreversible decisions need evidence and direction.  
- 자연 적응형 영어 버전  
  `Not all hesitation should be treated equally. Small, reversible experiments become more expensive the longer you think about them. Large, hard-to-reverse choices become more dangerous when you move without conviction. The real skill is not choosing well in every case. It is knowing which decision belongs to which category.`  
- 번역 손실 노트  
  - 한국어의 반반 표현은 fifty-fifty로 바로 옮길 수 있으나 title에서는 cadence를 조정해야 한다.  
  - 베조스 reference는 secondary support 정도로 처리.  
  - p.s.의 “결정을 옳게 만들어라”는 별도 closing sentence로 매우 좋다. 

**글 19 — 공부 안 하던 아이를 움직인 뜻밖의 방법**  
- 주제: 동기 요인, incentive design, 개별 맞춤 동기부여  
- 구조 보존형 영어 번역  
  1. Someone told me they had a method that moved a child who had not studied.  
  2. The child had been near the middle-lower range and little had changed despite repeated nagging.  
  3. A strength test revealed an unusually high sensitivity to incentives.  
  4. The parent, experienced in sales compensation design, then built a performance-based incentive plan.  
  5. The response was immediate.  
  6. Grades rose sharply and the child entered a good university.  
  7. This confirms that general moral pressure is not what moves people most.  
  8. What matters is identifying the dominant motive in that specific person.  
  9. Many leaders and parents try to move others with their own way instead.  
  10. Try to identify the one factor that stands out in yourself and in others.  
- 자연 적응형 영어 버전  
  `The point is not that money motivates everyone. The point is that people are moved by different levers, and most adults keep pulling the wrong one. Once the parent saw the child’s strongest response pattern, the intervention became specific rather than moralistic.`  
- 번역 손실 노트  
  - 교육석차 및 대학 맥락은 영어에서 competitive Asian education stereotype으로 읽히지 않게 주의.  
  - `인센티브 반응도`는 responsiveness to incentives가 적절하다.  
  - 마지막 주의문은 English adaptation에서도 꼭 보존할 가치가 있다. 

**글 20 — 퇴임 이후 가장 중요한 질문**  
- 주제: 퇴임한 임원, 감정 해석, victim frame 탈출  
- 구조 보존형 영어 번역  
  1. A large share of the people who come to me are retired executives from big companies.  
  2. Right after retirement they usually feel resentment, self-blame, emptiness, and reputational anxiety.  
  3. These feelings are natural.  
  4. But they can trap people in self-pity and blame.  
  5. That frame may make the mind feel better for a moment, but it does not create the next action.  
  6. In many cases the separation is less about good and evil than timing, situation, and luck.  
  7. So the better view is: your company lost someone like you; now use the freedom to do what the organization constrained.  
  8. The real question is not who made me like this, but where I will invest my time and energy now.  
  9. A position can end. A vocation does not have to.  
- 자연 적응형 영어 버전  
  `Retirement is often not just a career event. It is a sudden collapse of schedule, identity, audience, and status. That is why the emotional aftershock is so similar across people. But the line that matters is interpretation. One person turns it into a permanent injury. Another turns it into recovered time.`  
- 번역 손실 노트  
  - 제목이 명시되지 않은 형태라 영어 에디션에서는 새 제목을 부여해야 한다.  
  - `업`은 vocation / life’s work / one’s work 전체 중 맥락 맞춤 선택 필요.  
  - 짧은 선언문들이 영어에서는 더 hard-edged해질 수 있어 톤을 낮춰야 한다. 

**글 21 — 자유롭게 사는 구조와 그 비결**  
- 주제: post-corporate life design, work-life structure, free, 대충대충  
- 구조 보존형 영어 번역  
  1. Some people tell me they envy how freely I seem to live.  
  2. After leaving the organization, I tried to build life around three things: work, meeting people, and hobbies/learning/travel.  
  3. Roughly ten hours a week go to work and ten to people.  
  4. The rest is used for the third part.  
  5. This is not universally better; it reflects circumstance, philosophy, and choice.  
  6. I still publish books and run programs, but I prefer this structure because I value being free.  
  7. The secret to appearing to do many things with relative ease is doing many things roughly, except for the few things I choose to focus on carefully.  
- 자연 적응형 영어 버전  
  `This piece matters because it shows another side of the authorial world: not only pressure and structure, but chosen looseness. The secret is not hyper-optimization. It is selective seriousness. A few things are held tightly. Most others are handled lightly so they do not drain energy.`  
- 번역 손실 노트  
  - `대충대충`은 roughly, lightly, without overinvesting, good-enough 등으로 상황별 분화 필요.  
  - `free`는 freedom보다 `free` 자체를 살려도 코퍼스 질감상 가능하다.  
  - 목록과 자전적 톤을 영어에서 너무 polished lifestyle essay로 만들면 안 된다. 

**글 22 — 착한 사람은 왜 더 힘들까**  
- 주제: kindness, boundaries, strength, self-protection  
- 구조 보존형 영어 번역  
  1. Many people who come to me are kind, and because they are kind they are often hurt more deeply.  
  2. That led me to ask why kind people often live more painfully.  
  3. Kind people often read others first and lose contact with their own criteria.  
  4. The problem is that reality does not reward kindness as cleanly as they were taught.  
  5. Power is not maintained by good intentions alone.  
  6. This does not mean one should stop being kind.  
  7. But kindness alone cannot protect you or change the world.  
  8. The best performers I have seen carry toughness inside kindness.  
  9. So gentler people need to train a stronger mental boundary.  
- 자연 적응형 영어 버전  
  `The argument is not against kindness. It is against unguarded kindness. Kindness without boundaries becomes easy to exploit. Kindness with boundaries becomes sustainable. That distinction is what many gentle people never learned clearly enough.`  
- 번역 손실 노트  
  - `호구`는 pushover가 가장 가깝다.  
  - 종교 비유는 영어에서도 가능하지만 설명 과잉을 줄여야 한다.  
  - 이 글은 비판이 강하므로 영어에서 공격성 관리가 특히 중요하다. 

**글 23 — AI 시대 커리어 강화를 위한 1순위**  
- 주제: AI 도구 숙련, 세대별 위기감, career readiness  
- 구조 보존형 영어 번역  
  1. I gave a lecture on AI-era leadership to older business leaders.  
  2. After the lecture, someone asked what advice mattered most for a university student in the AI era.  
  3. I answered with one line I had read from a recent conversation: become unbelievably proficient with AI tools.  
  4. The direction of the technology is clear, even if the speed differs by industry.  
  5. Older workers may finish one career without fully facing the wave, but not necessarily a second career.  
  6. Younger people, and especially those in their forties with a long runway left, need stronger urgency.  
  7. Even outside tech, AI needs to become a working companion rather than a casual chatbot.  
- 자연 적응형 영어 버전  
  `The core advice is not to major in one magic field. It is to become far more fluent with the tools than most people around you. In this wave, generic familiarity will not be enough. Casual prompting will not be enough.`  
- 번역 손실 노트  
  - 외부 인물명은 가능하면 각주형 자산에 두고 본문 영어 적응에서는 핵심 의미를 살리는 편이 낫다.  
  - `AI 퍼스트`는 AI-first 그대로 유지 가능하다.  
  - 글이 짧아 English note형으로도 활용 가능하다. 

**글 24 — AI가 답을 주는데 왜 성장 격차는 커질까**  
- 주제: deliberate practice, AI feedback device, opportunity vs outcome gap  
- 구조 보존형 영어 번역  
  1. A book on mental models drew my attention to one idea: growth is deliberate practice.  
  2. Deliberate practice is not repetition alone; it involves harder tasks, specific goals, execution, feedback, and revision.  
  3. Beginners do not improve much through easy tasks, solitary work, and mere repetition.  
  4. Growth requires harder problems, action, expert feedback, and executing again after revision.  
  5. If human mentors are unavailable, AI can be designed as a feedback device.  
  6. The Go documentary gives a useful example.  
  7. Many ask whether equal access to AI makes outcomes equal.  
  8. It does not, because people differ in how well they can understand and interpret the answer.  
  9. So AI widens access to opportunity, but not equality of results.  
  10. Still, AI is a blessing because it opens at least the starting point of practice and feedback to more people.  
  11. Success now depends on whether AI is placed inside a deliberate-practice loop.  
- 자연 적응형 영어 버전  
  `AI does not erase differences. It changes where the differences show up. Before, the gap was partly in access to teachers or institutions. Now, more of the gap shows up in interpretation, absorption, and how well someone can place AI inside a real loop of practice.`  
- 번역 손실 노트  
  - `사부`는 master, teacher, mentor 중 문맥 맞춤 필요.  
  - 반복 리스트 구조는 영어에서도 유지 가치가 크다.  
  - AI praise essay로 흐르지 않게 core claim을 “feedback loop”에 묶어야 한다. 

**글 25 — 잘못된 문으로 들어가도 그 방에서 춤출 수 있다**  
- 주제: planned happenstance, 잘못된 선택 이후의 몰입  
- 구조 보존형 영어 번역  
  1. I watched a short-track race and heard a story about how Kim Gilli originally entered the rink wanting to learn figure skating.  
  2. By contingency, she entered short track instead.  
  3. This brought to mind Planned Happenstance.  
  4. The real issue is often not what we chose at the start, but how deeply we entered after the choice.  
  5. I once read a sentence saying what matters is not only making the right choice, but making the chosen path right.  
  6. So even if we enter the wrong door, we may still dance best in that room.  
- 자연 적응형 영어 버전  
  `Some paths begin as accidents. But the accident is not the whole story. Curiosity opens the door, and depth of commitment gives the door meaning afterward. That is why a wrong entrance does not always mean a wrong life.`  
- 번역 손실 노트  
  - 이 글은 제목과 부제가 함께 하나의 정서 구조를 이룬다. 영어 제목 설계가 매우 중요하다.  
  - `최고의 춤`은 metaphorically strong하므로 오히려 영어에서 강점이 있다.  
  - 스포츠 사례는 English sample corpus에서 좋은 gold example이 될 수 있다. 

## 한영 구문 매핑표

이 코퍼스의 영어화에서 가장 중요한 자산 중 하나는 단어사전이 아니라 “구문 사전”이다. 아래 표는 반복적으로 등장하는 핵심 패턴을 literal translation에서 구조 translation으로 옮기기 위한 매핑이다. 대부분의 항목은 사례 → 구조 → 원리 흐름을 움직이는 연결 장치들이다. 

| 한국어 패턴 | 나쁜 직역 | 권장 영어 | 톤 노트 | 예문 |
|---|---|---|---|---|
| 처음에는 A처럼 보였다. | At first it seemed like A. | At first, it looked like A. | 가장 무난한 기본형 | `At first, it looked like a branding problem.` |
| 그런데 조금 더 들여다보니 B였다. | But if I looked more, it was B. | But after looking more closely, it was really B. | `really`는 과용 금지 | `But after looking more closely, it was really a trust problem.` |
| 문제는 A가 아니라 B다. | The problem is not A but B. | The real issue is not A. It is B. | 가장 코퍼스에 가까운 영어형 | `The real issue is not price. It is repeat behavior.` |
| 이것은 단순히 A의 문제가 아니다. | This is not simply A’s problem. | This is not simply a problem of A. | 약간 한국식이지만 코퍼스에 잘 맞음 | `This is not simply a problem of effort.` |
| 오히려 B에 가깝다. | Rather it is close to B. | It is closer to B. | 짧게 끝내는 것이 좋음 | `It is closer to positioning than marketing.` |
| 이 사례는 중요한 사실을 보여준다. | This case shows an important fact. | This case shows something important. | 영어에서 softer하고 자연스러움 | `This case shows something important about trust.` |
| 결국 중요한 것은 A가 아니라 B다. | In the end the important thing is not A but B. | In the end, what matters is not A but B. | 결론 압축문 | `In the end, what matters is not speed but fit.` |
| A만으로는 부족하다. | A alone is insufficient. | A alone is not enough. | 가장 직선적이고 좋음 | `Experience alone is not enough.` |
| B를 이해할 필요가 있다. | There is a need to understand B. | You need to understand B. / It helps to understand B. | preachy tone 피하려면 `It helps to` | `It helps to understand what the team rewards.` |
| 한번 생각해볼 필요가 있다. | It is necessary to think once. | This may be worth thinking about. | 낮은 톤으로 닫기 좋음 | `This may be worth thinking about.` |
| 잘 되시길 바란다. | I hope you do well. | I hope it turns out well. | 따뜻하되 과하지 않게 | `I hope it turns out well.` |
| 다만 주의할 점이 있다. | However there is a point to be careful. | There is one thing to be careful about. | English corpus용 좋은 bridge | `There is one thing to be careful about here.` |
| 흥미롭게도 | Interestingly | Interestingly | 그대로 사용 가능 | `Interestingly, the trigger was his boss.` |
| 사실 | In fact | In fact / The truth is | `The truth is`는 과용 금지 | `In fact, many people do not know the real rules.` |
| 그러므로 | Therefore | So / For that reason | `Therefore`는 너무 formal | `So the better question is different.` |
| 반면 | On the other hand | By contrast / On the other hand | 길이 조절용 | `By contrast, the second case failed to build structure.` |
| 다시 말해 | In other words | Put differently / In other words | analytic tone 유지 | `Put differently, the issue was structural.` |
| 이 지점에서 | At this point | At this point / Here | 짧게 축약 가능 | `Here, the question changes.` |
| 아쉬움도 있었다. | There was regret too. | There was also a limitation. / There was something disappointing too. | 공격성 낮춤 | `There was also a limitation in the offline logic.` |
| 쉽지 않을 수 있다. | It may not be easy. | This may not be easy. / It may be harder than it looks. | 후자가 더 자연 | `It may be harder than it looks.` |
| 아직 인식이 충분하지 않다. | Recognition is not sufficient yet. | The awareness is not fully there yet. | market/consumer 문맥에 좋음 | `The awareness is not fully there yet.` |
| 나는 그리 동의하지 않는다. | I do not agree very much. | I do not fully agree. | 부드러운 반대 | `I do not fully agree with that advice.` |
| 내가 핵심 고객이 아닐 수도 있다. | I may not be the core customer. | I may not be the core customer here. | student-observer 화자에 적합 | `I may not be the core customer here, but the structure still stood out.` |

## 제목 번역 체계

이 코퍼스의 제목은 내용 요약이라기보다 “조용한 판단”에 가깝다. 길이가 짧거나, 짧지 않더라도 판단구조가 선명하다. 질문형 제목도 있지만 clickbait가 아니라 사고 질문이다. 영어 제목은 이 질감을 살려야 하며, 절대 “3 lessons I learned from…”류로 drift하면 안 된다. 

| 한국어 공식 | literal issue | 더 나은 영어 패턴 | 예시 1 | 예시 2 | 예시 3 |
|---|---|---|---|---|---|
| A만으로는 B가 되지 않는다 | too literal하면 교훈집 느낌 | A alone does not become B / A alone is not enough for B | `A Good Career Alone Does Not Become a Business` | `Skill Alone Does Not Become Independence` | `Intent Alone Does Not Become Structure` |
| 좋은 A는 B하고, 나쁜 A는 C한다 | 직역 가능하지만 길어짐 | A good A does B. A bad A makes C. | `A Good Boss Helps You Grow. A Bad Boss Makes You Move.` | `Good Feedback Helps You Grow. Bad Feedback Makes You Hide.` | `A Good System Sharpens People. A Bad One Only Uses Them.` |
| 중요한 것은 X다 | The important thing is X is stiff | What matters is X | `What Matters Is the Next Move` | `What Matters Is Not Speed but Fit` | `What Matters Is the Loop` |
| A는 주어지는 것이 아니라 설계하는 것이다 | formal if literal | A is not given. It is designed. | `Identity Is Not Given. It Is Designed.` | `Career Freedom Is Not Given. It Is Designed.` | `A Second Career Is Not Given. It Is Designed.` |
| A의 뜻밖의 선물 | works but can be sentimental | The Unexpected Gift of A | `The Unexpected Gift of Extremes` | `The Unexpected Gift of a Bad Boss` | `The Unexpected Gift of Delay` |
| A를 이해하라 | direct imperative can sound harsh | Understand A / Learn the logic of A | `Understand the Rules of the Game` | `Understand What Your Team Rewards` | `Understand the Door You Are Choosing` |
| A는 B가 아니다 | good but stark | A Is Not B | `Retirement Is Not the End of Work` | `Kindness Is Not Weakness` | `Output Is Not the Same as Growth` |
| 묵묵히 일하면 누가 알아줄까 | literal question slightly awkward | Who Notices Quiet Work? | `Who Notices Quiet Work?` | `Will Quiet Work Be Seen?` | `When Quiet Work Stays Invisible` |
| 일이 나를 쫓아오는가, 내가 일을 부르는가 | literal question long but usable | Is Work Chasing Me, or Am I Inviting It? | `Is Work Chasing Me, or Am I Inviting It?` | `Am I Receiving Work, or Creating Its Shape?` | `Why Work Keeps Finding Some People` |
| 50:50이라면, 어떤 결정은 하고 어떤 결정은 멈춰야 할까? | literal too long | When It Feels Fifty-Fifty, Some Decisions Should Move and Others Should Wait | `When It Feels Fifty-Fifty, Move on Small Things` | `Some Fifty-Fifty Decisions Should Wait` | `Reversible Decisions Need Speed. Irreversible Ones Need Proof.` |

제목 운용 원칙은 네 가지로 요약된다. 첫째, calm declarative를 기본으로 한다. 둘째, title 자체가 판단이 되게 한다. 셋째, 질문형 제목을 쓰더라도 viral hook이 아니라 사고 질문이어야 한다. 넷째, `--`는 원문 질감 보존용으로 선택적으로만 쓴다. 영어 스킬의 기본값은 dash 없는 제목으로 두고, 코퍼스에 더 깊게 귀속시키고 싶을 때만 trailing dashes를 허용하는 것이 좋다. 

## 영어에서의 숫자 구조 규칙

이 코퍼스에서 숫자는 장식이 아니라 사고의 골격이다. 그러나 영어 장문에서는 숫자를 그대로 들고 가면 corporate memo처럼 보일 위험이 있다. 따라서 핵심은 “숫자는 유지하되, 숫자 아래 문단의 호흡을 에세이처럼 유지하는 것”이다. 즉, `1. 2. 3.`은 남겨두고, 각 숫자 아래에 한 줄짜리 memo bullet만 두지 말고 2~4문장 단락을 배치하는 편이 좋다. 

숫자를 유지해야 하는 경우는 세 가지다. 첫째, 원문이 사례 → 구조 → 적용으로 분명히 분절될 때. 둘째, 번호 자체가 독자의 사고 전환 장치로 기능할 때. 셋째, 원문이 중간에 `첫째, 둘째, 셋째` 혹은 하위 리스트를 통해 규칙을 제시할 때다. 반면 짧은 에세이형 글, 감사 글, 자전적 관찰 글처럼 정서 흐름이 더 중요한 글은 번호를 줄이거나 단락형으로 바꾸는 것도 가능하다. 글 4, 6, 15, 20, 21은 그런 예외 설계가 가능하다. 

영어에서 섹션 길이는 한국어보다 조금 짧게 잡는 편이 좋다. 한국어 원문은 한 문장 안에 맥락과 판단이 함께 실리지만, 영어는 두 문장으로 쪼개야 자연스러운 경우가 많다. 따라서 번호 하나당 2~5문장 정도를 기본으로 하고, 가장 긴 글도 각 번호 아래 6문장을 넘기지 않는 것이 좋다. 다만 짧은 standalone sentence를 전략적으로 섞으면 코퍼스 특유의 “조용한 단정”을 살릴 수 있다. 예를 들어 `But that was not the real issue.` 같은 문장이 여기에 해당한다. 

추천 영어 번호 구조는 아래와 같다. 이는 원문의 전형적 흐름을 영어 장문에서 과도하게 딱딱하지 않게 유지하기 위한 기본 프레임이다. 

```mermaid
flowchart TD
    A[Concrete scene] --> B[Surface observation]
    B --> C[But the real question is...]
    C --> D[Deeper structure]
    D --> E[Comparison or metaphor]
    E --> F[General principle]
    F --> G[Practical implication]
    G --> H[Quiet ending]
```

숫자 구조를 memo tone으로 만들지 않으려면 세 가지를 피해야 한다. 첫째, 각 번호에서 문장을 너무 짧게 끊어 bullet처럼 보이게 하는 것. 둘째, 번호마다 mini-conclusion을 강하게 박는 것. 셋째, 병렬성을 지나치게 강조해 newsletter처럼 만드는 것이다. 대신 숫자 안에서 scene, thought, contrast를 자연스럽게 흘려보내야 한다. 영어판의 숫자는 정리 장치이지 corporate structure가 아니다. 

## 학생 관찰자 화자 규칙

원문 코퍼스에는 분명히 senior advisor / mentor voice가 강하게 존재한다. “나를 찾아오는 분들”, “나는 그에게 이렇게 말했다”, “이런 분들이 많다”라는 표현이 많고, 이는 글의 신뢰를 지탱하는 한 축이다. 그러나 사용자가 향후 영어판에서 원하는 화자는 “a Korean student thinking carefully in English”에 가깝다. 따라서 영어판에서는 권위를 복제하는 것이 아니라 권위의 리듬을 관찰자의 리듬으로 변환해야 한다. 

핵심 원칙은 두 가지다. 첫째, 판단 구조는 유지한다. 둘째, 조언자의 지위를 빼고 관찰자의 위치를 넣는다. 즉, `people who come to me`는 `people I have met recently`, `a conversation stayed with me`, `I noticed something`, `from where I stand`로 바꾼다. `I advised him`은 `it made me think that`, `what seemed important was`, `if I had to phrase the lesson simply` 정도로 낮춘다. 이 조정이 없으면 영어판은 가짜 자기계발 멘토처럼 들릴 수 있다. 

아래의 치환 규칙은 영어 스킬 설계 시 거의 그대로 `narrator adjustment rulebook`으로 들어갈 수 있다. 

| 원문 화자 패턴 | 학생 관찰자 영어 패턴 |
|---|---|
| 나를 찾아오는 분들 | People I have met recently / Conversations I have had recently |
| 나는 그에게 조언했다 | It made me think that / What seemed important was |
| 내게 물었다 | Someone asked me recently / A question I heard recently was |
| 나는 이런 분들을 많이 본다 | I keep noticing this pattern / I have started noticing this more often |
| 나는 이렇게 말한다 | If I had to put it simply / The way I now think about it is this |
| 대표님은 어떻게… | A question that stayed with me was… |
| 저는 그리 동의하지 않는다 | I do not fully agree / I am not sure that is the most realistic path |
| 잘 되시길 바란다 | I hope it turns out well / I hope the structure becomes clearer |

student-observer 화자는 또 하나의 장점을 갖는다. 소비자·리테일·대학·네트워킹·프로젝트 글에서 오히려 더 정직해진다. 예를 들어 `I may not be the core customer here, but the behavior the store was trying to create stood out to me.` 같은 문장은 원문의 구조 비판 톤을 유지하면서도 나이와 위치의 불일치를 제거한다. 이것은 특히 영어 리테일/VC/대학생활 포스트에서 매우 중요하다. 

## 영어 리듬 가이드

이 코퍼스의 한국어 리듬은 크게 네 층으로 이루어진다. 평문형 문장, 짧은 전환문, 중간 길이 설명문, 짧고 단정한 마감문이다. 문학적 수사나 punchline보다 “생각해보니”, “그런데”, “결국”, “문제는”, “중요한 것은” 같은 구조 전환어가 리듬을 만든다. 실제 코퍼스에서도 `그러나`, `그런데`, `결국`, `사실`, `중요한 것은`, `문제는`이 반복적으로 출현한다. 영어 버전도 이를 문체 결함으로 보지 말고 리듬 자산으로 보존해야 한다. 

영어 문장 길이는 평균적으로 짧아져야 한다. 한국어 원문 한 문장은 영어에서 1.3~1.7문장 정도로 분할되는 경우가 많다. 그러나 너무 clipped하게 나누면 미국식 LinkedIn cadence로 drift한다. 따라서 가장 좋은 기본은 “한 문단에 3~5문장, 그중 1문장은 짧고 전환적인 문장”이다. 예컨대 `At first, it looked like a marketing issue.` 다음에 `But that was not the real issue.`처럼 짧은 문장을 하나 두면 코퍼스의 회전감을 살릴 수 있다. 

`But`와 `However`는 용도가 달라야 한다. `But`는 scene에서 structure로 전환할 때, 혹은 기대와 현실이 어긋날 때 사용한다. `However`는 이미 일반론을 제시한 뒤 예외나 제한을 붙일 때 사용한다. 원문의 `그런데`는 대부분 `But`가, `다만`은 `However`나 `There is one limitation here`가 더 자연스럽다. `The problem is…`와 `What matters is…`는 모두 유효하지만, 한 글에서 각각 1~3회 내외가 좋다. 너무 많으면 formula가 겉으로 보인다. 

반복은 남겨야 한다. 다만 반복의 종류를 바꿔야 한다. 한국어에서는 동일 명사를 반복해도 비교적 자연스럽지만, 영어에서는 같은 단어를 세 번 이상 반복하면 무거워진다. 그래서 영어에서는 `issue`, `difficulty`, `structure`, `frame`, `what matters`, `the point`, `the real question`처럼 같은 기능을 하는 표현군을 순환시켜야 한다. 즉, 반복의 기능은 유지하되 표면 단어는 분산하는 방식이다. 이 구분이 잘 되어야 “same-person thinking”이 “same-sentence copying”으로 오해되지 않는다. 

아래는 추천 영어 리듬 규칙이다. 

- 기본 문장: 12~24단어  
- 전환 문장: 4~10단어  
- 문단 길이: 3~5문장  
- 번호 섹션: 2~5문장, longest 6문장  
- `But`: 반전/깊이 전환  
- `However`: 제한/예외/주의  
- `What matters is`: 결론 압축  
- `The real issue is`: 구조 전환  
- `In this sense`: 일반화 브리지  
- 금지: punchy one-liner의 연속, 과도한 line break, 자기과시적 clarity  

## 영어 비판 스타일 가이드

이 코퍼스의 비판은 공격이 아니라 구조화다. 사람을 꼬집는 대신 구조를 짚고, 완전 부정을 피하면서 한계를 드러내고, 마지막에는 대안을 준다. 이 질감은 영어에서 특히 중요하다. 그렇지 않으면 글이 consulting memo이거나 hot-take가 되기 쉽다. 

따라서 영어 비판은 “냉정하지만 낮은 톤”이어야 한다. 예를 들어 `아쉬움도 있었다`는 `There was also a limitation.`이나 `There was also something missing.`가 좋다. `이 방식만으로는 부족하다`는 `This approach alone is not enough.`가 적절하다. `쉽지 않을 수 있다`는 `It may be harder than it looks.`가 더 자연스럽고, `위험하다`는 `That can be risky.` 정도로 낮춰 쓴다. `나는 그리 동의하지 않는다`는 `I do not fully agree.`가 딱 맞는다. 

비판 직후에는 구조 대안을 제시하는 것이 좋다. 이것은 코퍼스의 중요한 습관이다. 예를 들어 `This approach alone is not enough. The stronger move may be to…` 혹은 `The awareness is not fully there yet. That is why the brand may need…`처럼 바로 다음 문장에 해법의 방향을 붙인다. 이 방식이 영어 비판을 judgment가 아니라 analysis처럼 보이게 만든다. 

아래 표는 자주 쓰일 비판 패턴을 정리한 것이다. 

| 한국어 | 권장 영어 | 피해야 할 영어 |
|---|---|---|
| 아쉬움도 있었다 | There was also a limitation. | It was disappointing. |
| 이 방식만으로는 부족하다 | This approach alone is not enough. | This is wrong. |
| 쉽지 않을 수 있다 | It may be harder than it looks. | This will fail. |
| 위험하다 | That can be risky. | This is dangerous. |
| 나는 그리 동의하지 않는다 | I do not fully agree. | I disagree. |
| 내가 핵심 고객이 아닐 수도 있다 | I may not be the core customer here. | Maybe I am not the target. |
| 아직 인식이 충분하지 않다 | The awareness is not fully there yet. | People do not get it. |
| 이 질문은 아직 남는다 | That question still remains. | This remains unresolved. |
| 그렇다고 이것이 틀렸다는 뜻은 아니다 | That does not mean it is wrong. | But that is not true. |

## 메타포 적응 가이드

이 코퍼스의 메타포는 화려하지 않지만 구조를 드러내는 데 매우 효율적이다. 그리고 영어로도 상당 부분 이식 가능하다. 문제는 영어에서 비유가 오히려 더 눈에 띄기 쉽다는 점이다. 따라서 metaphor는 “설명 장치”로만 써야 하고, witty flourish가 되면 안 된다. 

| 코퍼스 메타포 | 한국어에서의 기능 | 영어 적응 | 주의점 | 예문 |
|---|---|---|---|---|
| 조직 = 게임 | 룰·심판·득점·반칙 설명 | organization as a game | gamification 느낌 과다 금지 | `Every organization has its own game.` |
| 일하는 방식 = 운전 | 긴장 vs 판단, 흐름 읽기 | work style as driving | 너무 extended analogy 금지 | `Good work, like good driving, is less about tension than judgment.` |
| 역량 = 근육 | 훈련/비사용 설명 | capability as muscle | self-help tone 주의 | `The muscle is weak, not absent.` |
| 커리어 = 훈련의 누적 | 성장의 장기성 | career as accumulated training | motivational speech 느낌 금지 | `A company can still be a training ground.` |
| 사업 = 구조 | 뜻이 아니라 시스템이라는 주장 | business as structure | MBA memo처럼 하면 안 됨 | `Business is less about good intent than structure.` |
| 리테일 = 행동 설계 | 소비 반복성 설명 | retail as behavior design | too clever하게 말하지 말 것 | `The store was trying to design a certain behavior.` |
| 독립 = 경험의 시장 번역 | 지식사업 설명 | independence as translating experience into market language | 핵심 메타포로 보존 가치 높음 | `Real independence begins when experience is translated into language the market will buy.` |
| 위기 = 훈련 | 어려움의 단련 기능 | crisis as training | 낭만화 금지 | `The crisis should not be romanticized, but it can still train you.` |
| AI = 피드백 장치 | deliberate practice 구조 설명 | AI as a feedback device | tool worship 금지 | `AI works best as a feedback device, not a magic answer machine.` |
| 회사 = 훈련장 | 회사 활용 관점 | company as a training ground | anti-corporate tone과 충돌 주의 | `Used well, a company can still be a training ground.` |

메타포 운용의 기본 규칙은 세 가지다. 첫째, 한 글에 1~2개만 쓴다. 둘째, 비유는 문제를 풀기 위한 것이지 글맛을 내기 위한 것이 아니다. 셋째, 비유를 던진 뒤 최소 한 문장 안에서 그 비유가 실제 논리로 연결되어야 한다. 한국어 원문이 바로 이렇게 작동한다. 

## 드리프트 방지 규칙

영어화의 가장 큰 위험은 문체 손실이 아니라 문체 오염이다. 특히 다음 네 방향은 강하게 차단해야 한다. 첫째, Justin Welsh 류의 짧고 punchy한 creator cadence. 둘째, startup newsletter식 지나친 clarity와 optimization. 셋째, consulting memo같은 건조한 구조어 남발. 넷째, self-help나 motivational writing의 고양된 음성이다. 사용자의 요청도 일관되게 이것을 경계하고 있다. 

따라서 영어 스킬의 anti-drift rules는 아래처럼 명문화하는 것이 좋다. 

- Do not optimize for virality, hooks, or engagement.  
- Do not open with abstract thesis statements.  
- Do not write “Here are 3 lessons…” unless the source itself is list-based.  
- Do not over-polish. Keep the plainness.  
- Do not turn reflection into brand signaling.  
- Do not convert numbered essays into short viral fragments.  
- Do not write like a native-English marketing copywriter.  
- Preserve repetition when it serves thought rhythm.  
- Keep criticism calm and structural, not sharp and social.  
- Prefer same-person thinking over native-speaker smoothness.  

어떤 영어가 허용되는가를 한 문장으로 말하면 이렇다. “영어 잘하는 미국인이 쓴 글”이 아니라 “한국어로 사고하던 사람이 영어로도 같은 방식으로 생각하는 글”이어야 한다. accent가 아니라 cognition을 보존하는 것이다. 

## 번역 및 적응 워크플로 권고안

사용자가 직접 제시한 Options A–E 중, 시간과 토큰이 충분하다는 전제에서는 Option E가 가장 강하다. 즉, 25개 글 전체를 대상으로 각 글마다 `structure-preserving translation`과 `natural non-polished adaptation`을 모두 만들고, 그 위에 스타일 가이드·구문 맵·손실 노트를 쌓는 방식이다. 이 접근은 비용이 크지만 향후 영어 스킬 품질을 가장 안정적으로 만들 수 있다. 

아래는 각 옵션의 비교다. 

| 옵션 | 장점 | 단점 | 추천도 |
|---|---|---|---|
| A 전체 번역 후 영어 코퍼스 참조 | 자산 규모 큼 | 자연번역만 하면 문체 손실 큼 | 중 |
| B 구문 맵만 만들고 한국어 참조 | 저비용, 빠름 | 실제 영어 예시 부족 | 중하 |
| C 대표 5개만 깊게 번역 | 효율 좋음 | 25개 전체 다양성 손실 | 중 |
| D 새 글마다 한국어 먼저 쓰고 영어 적응 | 실전 생성에는 강함 | 영어 자체 코퍼스 축적이 늦음 | 중상 |
| E 전체 25개를 구조 번역 + 적응 번역 2종으로 구축 | 가장 안정적인 bilingual corpus 형성 | 시간·토큰·정리 비용 큼 | 최상 |

실행 순서는 아래처럼 잡는 것이 가장 현실적이다. 먼저 25개 전체에 대해 구조 보존형 영어 번역을 만든다. 이 단계의 목적은 문체 DNA를 보존하는 것이다. 다음으로 같은 25개 전체에 대해 자연 적응형 영어 버전을 만든다. 이 단계의 목적은 읽히는 영어를 얻는 것이다. 그다음 각 글마다 손실 노트, 제목 적응 노트, 번호 구조 노트, phrase pair를 기록한다. 마지막으로 이 자료를 묶어 영어 스킬 데이터로 재편한다. 이후 새 글 생성에서는 Option D, 즉 Korean-first 생성 후 English adaptation 흐름을 병행하면 된다. 

```mermaid
flowchart LR
    A[25개 한국어 원문] --> B[구조 보존형 영어 번역 25개]
    B --> C[자연 적응형 영어 번역 25개]
    C --> D[글별 손실 노트]
    D --> E[한영 구문 맵]
    E --> F[English Style Guide]
    F --> G[english-blog-style-writer]
    G --> H[Korean-first → English adaptation for new posts]
```

리소스 추정도 가능하다. 현재 업로드된 코퍼스는 대략 4.5만 자, 약 1.07만 단어 규모다. 구조 보존형 영어 번역을 만들면 대략 1.4만~1.7만 영어 단어, 자연 적응형 버전도 비슷하거나 약간 긴 1.5만~1.8만 영어 단어가 될 가능성이 높다. 여기에 손실 노트·타이틀 노트·구문 맵을 더하면 영어 자산만 4만~5만 단어 이상이 된다. 그러므로 이 작업은 “번역”이 아니라 실질적으로 “bilingual corpus engineering”에 가깝다. 하지만 이후 스킬 안정성은 가장 높다. 

## 권장 영어 Skill 아키텍처

가장 좋은 설계는 기존 `korean-blog-style-writer` 안에 영어 모드를 억지로 넣는 것이 아니라, 별도의 `english-blog-style-writer`를 만드는 것이다. 이유는 간단하다. 한국어 스킬은 원문 문체 귀속감을 최우선으로 하고, 영어 스킬은 “same-person thinking in English”라는 다른 최적화 문제를 풀어야 하기 때문이다. 하나의 스킬에 두 모드를 억지로 넣으면 prompt drift가 생길 가능성이 높다. 

또한 현재 요청 프롬프트에는 참고해야 할 repo 파일명이 나열되어 있지만, 실제 업로드에서는 그 파일들의 내용이 모두 제공되지 않았다. 따라서 새 스킬 설계는 단일 `corpus_25_posts.md`를 기준으로 하되, 이후 실제 repository 안에서는 bilingual data assets를 별도로 확장하는 방식이 가장 좋다. 개별 글 파일명은 현재 unspecified이므로, 당분간은 monolithic corpus 파일과 gold example 파일을 병행하는 구조가 적절하다. 

```text
english-blog-style-writer/
  SKILL.md
  data/
    korean_corpus_25_posts.md
    english_structure_translation_25_posts.md
    english_adapted_corpus_25_posts.md
    post_by_post_translation_notes.md
    bilingual_phrase_map.md
    english_translation_style_guide.md
    title_translation_system.md
    narrator_adjustment_rules.md
  templates/
    english_generation_prompt.md
    korean_to_english_adaptation_prompt.md
    revision_prompt.md
  examples/
    input_olive_better.md
    output_olive_better_english_style.md
    gold_example_01_org_game.md
    gold_example_02_bad_boss.md
    gold_example_03_independence_business.md
    gold_example_04_lost_muscles.md
    gold_example_05_manager_hands_on.md
    gold_example_06_ai_tools.md
    gold_example_07_wrong_door.md
  checklists/
    english_style_match_checklist.md
  agents/
    openai.yaml
```

각 파일의 목적은 짧게 정리할 수 있다. `english_structure_translation_25_posts.md`는 원문 사고 순서 보존용, `english_adapted_corpus_25_posts.md`는 실전 영어 참조용, `post_by_post_translation_notes.md`는 손실 관리용, `bilingual_phrase_map.md`는 생성 시점 재사용용, `narrator_adjustment_rules.md`는 학생 화자 일관성 유지용이다. 영어 스킬은 “문장 생성기”가 아니라 “영어 사고 이식기”가 되어야 하므로, prompt보다 data asset이 두텁게 깔려 있어야 한다. 

## 이중언어 코퍼스 생성 계획

25개 전부를 번역하더라도 중요도는 다르다. 영어 스킬 입장에서 가장 먼저 완성해야 할 것은 코퍼스 전체의 “대표 패턴”을 잡아주는 gold examples다. 아래 표는 각 글의 번역 우선순위, 왜 중요한지, 어떤 패턴을 가르치는지 정리한 것이다. 

| 글 | 주제 유형 | 우선순위 | 영어 스킬에서 중요한 이유 | 난이도 | 가르치는 패턴 |
|---|---|---:|---|---|---|
| 1 | 조직/커리어 | 최상 | 게임 메타포, 번호 구조, 일반론→맥락 | 중 | 조직=게임 |
| 2 | 커리어/상사 | 최상 | 사례→원리 전환, 조용한 결론 | 중 | 나쁜 경험의 기능 |
| 3 | 독립/사업 | 최상 | need vs want, 상품화, 신뢰 | 중상 | 경험→시장 번역 |
| 4 | 감사/관계 | 중 | 에세이형 정서글 예외 패턴 | 중 | 감사의 파급 |
| 5 | 선택/투자 | 상 | 우연한 선택 이후 행동 | 중상 | regret 이후 next move |
| 6 | 사업/세일즈 | 상 | 짧은 관찰형 글 | 하 | 파는 능력 |
| 7 | 정체성/커리어 | 최상 | identity 설계, 자신의 게임 | 중 | self-designed identity |
| 8 | 경험/회복탄력성 | 상 | 극단 경험의 역설 | 중 | unexpected gift |
| 9 | 회사/훈련 | 최상 | muscle metaphor, 현실적 조언 | 중 | capability as muscle |
| 10 | 커뮤니케이션 | 상 | 침묵과 표현의 오해 | 중 | quiet work vs visibility |
| 11 | 일하는 방식 | 최상 | driving metaphor, calibration | 상 | work as driving |
| 12 | 창업/수익구조 | 최상 | good intent vs profit structure | 상 | business as structure |
| 13 | 위기/성장 | 상 | 환경이 사람을 바꾼다 | 상 | crisis as training |
| 14 | 관리/AI | 최상 | stage-fit manager, soccer metaphor | 상 | manager by stage |
| 15 | solo business | 상 | wolf metaphor, trust asset | 중상 | independent pack logic |
| 16 | 체크리스트 | 중 | 짧은 utility note | 하 | inverse checklist |
| 17 | 평가/성장 | 상 | feedback as growth | 중 | evaluation reframed |
| 18 | 의사결정 | 최상 | one-way/two-way door | 하 | reversible vs irreversible |
| 19 | 동기부여 | 상 | dominant motive 발견 | 중 | personalize motive |
| 20 | 퇴임/전환 | 상 | 해석 프레임 바꾸기 | 중 | interpretation after exit |
| 21 | 라이프 디자인 | 중 | 자전적 여유 구조 | 중 | selective seriousness |
| 22 | 멘탈/경계 | 상 | kindness + toughness | 상 | boundary within kindness |
| 23 | AI/커리어 | 상 | tool fluency imperative | 하 | unbelievably proficient |
| 24 | AI/학습 | 최상 | AI as feedback device | 중 | deliberate practice loop |
| 25 | 우연/선택 | 최상 | 잘못된 문 메타포, planned happenstance | 하 | make the choice right |

이 표를 기준으로 gold examples는 1, 2, 3, 7, 9, 11, 12, 14, 18, 24, 25를 우선 추천한다. 이 조합이면 조직, 커리어, 사업, 정체성, 학습, AI, 의사결정, 비유, 조용한 결론까지 거의 모든 핵심 DNA가 포함된다. 4, 6, 15, 20, 21은 supporting examples로 두고, 16은 short-form utility example, 22는 criticism-tone example로 쓰면 좋다. 

실제 글별 deliverable은 모두 동일하게 가져가는 것이 좋다. 즉, 각 글마다 다음 6개 산출물을 만든다.  
`(1) 원문 정리본 (2) 구조 번역본 (3) 자연 적응본 (4) 손실 노트 (5) 제목 적응안 3개 (6) 재사용 구문 5~10개`  
이 표준화가 되어야 25개를 번역해도 나중에 스킬 생성에 쓰기 쉬운 자산으로 남는다. 

## Olive Better 영어 샘플

현재 업로드된 자료 안에는 `examples/output_olive_better_style.md`와 `examples/output_olive_better_long_style.md`의 실제 파일 내용이 포함되어 있지 않다. 따라서 아래 샘플은 사용자가 프롬프트에서 직접 지정한 Olive Better 제약 조건을 바탕으로 작성한 “adapted-style sample”이다. 즉, 원본 예시 파일에 대한 직접적 교차 검증은 불가능했고, 보고서의 다른 섹션에서 정리한 영어 적응 원칙을 적용해 생성했다. 

**Why Olive Better Still Feels Unsettled --**

1. A while ago, I visited Olive Better offline. The store was clean, calm, and clearly trying to create a different mood from Olive Young. It looked slower, softer, and a little more curated.

2. At first, it seemed like a simple brand extension. Olive Young already has traffic, recognition, and distribution. So it was easy to think Olive Better was just a more premium wellness version of the same logic.

3. But the real question is different. If Olive Young already exists, why create a separate brand at all? What new behavior is this store trying to make possible that Olive Young could not?

4. This is where I felt both interest and hesitation. The space was pleasant. But the offline reason did not yet feel strong enough. The awareness may still be low, and the difference may not yet be clear enough for many customers to ask, on their own, why they should visit this store instead of simply buying similar items elsewhere.

5. There is also a consumption-logic issue. Many wellness products are personal, repeated, and functional. When that is the case, cheaper and simpler online options may often be more rational. If I already know what I want, and if the product is something I will repurchase regularly, the store experience by itself may not be enough.

6. In that sense, the problem may be less about product quality and more about role clarity. A pure functional wellness store may be hard to defend offline. But a tasteful wellness edit shop, or even a gifting-oriented wellness space, may be easier to understand. Gifting changes the logic. Discovery matters more. Atmosphere matters more. Curation matters more.

7. Olive Young is already strong where convenience, habit, and everyday purchase matter. Olive Better may need to be stronger where mood, selection, and gifting matter. That is not a small distinction. It changes what the store is for.

8. So I came away with mixed thoughts. The brand direction itself did not feel wrong. But the structure still seemed unfinished. As a functional wellness store, it may not yet be strong enough offline. As a calm and tasteful wellness gifting space, it may have more room. For now, it still feels like an experiment. 

## 영어 Skill 구축용 Codex 프롬프트 초안

아래 프롬프트는 구현 코드가 아니라, 이후 `english-blog-style-writer` 스킬을 만들기 위한 Codex 지시문의 초안이다. 핵심은 한국어 코퍼스를 직접 참조하되, 영어 결과물이 generic native polish 쪽으로 drift하지 않게 하는 것이다. 

```text
You are Codex. Build a private Skill named `english-blog-style-writer`.

Use only these bundled assets:
- data/korean_corpus_25_posts.md
- data/english_structure_translation_25_posts.md
- data/english_adapted_corpus_25_posts.md
- data/post_by_post_translation_notes.md
- data/bilingual_phrase_map.md
- data/english_translation_style_guide.md
- data/title_translation_system.md
- data/narrator_adjustment_rules.md

Goal:
Generate English essays that preserve the Korean corpus’s thinking order, numbered structure, reflective rhythm, practical metaphors, and quiet ending.

Important:
- Do not browse or use external examples.
- Do not make the prose more polished than the adapted English corpus.
- Do not sound like generic LinkedIn, startup newsletter, consulting memo, or motivational self-help.
- Preserve same-person thinking over native-speaker polish.
- Use student-observer narrator mode by default unless the raw material clearly matches mentor-case mode.
- Ignore citation markers, pasted metadata, raw platform links, hashtag URLs, and source artifacts.

Default workflow:
1. Read the bilingual assets.
2. Identify the concrete scene in the raw material.
3. Draft in this order:
   concrete scene → surface observation → “but the real issue is...” turn → deeper structure → practical metaphor if needed → general principle → quiet ending
4. Keep numbered sections when the material supports them.
5. Output only the final English post unless the user asks for explanation.
6. If raw material is missing or lacks a concrete scene, ask for it instead of inventing facts.
```

이 프롬프트는 intentionally short해야 한다. 긴 설명을 SKILL prompt 안에 다 넣기보다, 데이터 자산이 prompt를 떠받치게 하는 구조가 더 좋다. 바로 그 때문에 bilingual assets를 먼저 만드는 것이 중요하다. 

## 테스트 계획

테스트는 세 층으로 나누는 것이 좋다. 첫째는 자산 검증이다. 병렬 코퍼스 파일 수, UTF-8 가독성, artifact 제거 여부, prompt와 checklist 간 일관성을 확인한다. 둘째는 스타일 매칭 검증이다. 같은 raw material을 넣었을 때 한국어와 영어가 동일한 사고 순서를 보존하는지 점검한다. 셋째는 drift 검증이다. 영어 결과물이 generic LinkedIn이나 polished newsletter로 밀려가지 않는지 확인한다. 

구체적인 validation steps는 다음과 같다.  
- `english-blog-style-writer` 폴더 구조 점검  
- `english_structure_translation_25_posts.md`와 `english_adapted_corpus_25_posts.md`의 25개 글 대응 관계 점검  
- artifact strings(``, ``, raw hashtag links, UI remnants) 검색  
- UTF-8 readability check  
- gold examples 존재 확인  
- bilingual phrase map, narrator rules, title system 문서 존재 확인  
- generation prompt가 raw material 없으면 멈추는지 확인  
- revision prompt가 polish drift를 낮추는지 확인 

스타일 매치 체크리스트에는 아래 항목이 반드시 들어가야 한다.  
- concrete scene으로 시작하는가  
- abstract thesis로 시작하지 않는가  
- 번호 구조가 필요한 경우 유지되는가  
- case → structure → principle 흐름이 살아있는가  
- `But / However / What matters is / The real issue is`가 과하지 않게 자연스럽게 쓰였는가  
- English가 너무 polished하지 않은가  
- student-observer narrator가 유지되는가  
- critique가 공격적으로 변하지 않았는가  
- 결론이 조용하지만 기억에 남는가  
- same-person thinking이 느껴지는가 

드리프트 테스트는 특히 중요하다. 다음 네 종류를 따로 돌리는 것을 권한다.  
1. **Generic business topic test**: 추상적 비즈니스 주제를 넣고도 concrete scene으로 강제되는지 본다.  
2. **Over-polish rejection test**: polished LinkedIn으로 쓰기 쉬운 주제를 넣어도 hook형 opening을 피하는지 본다.  
3. **Narrator mismatch test**: 학생 관찰 재료를 넣었을 때 가짜 멘토 화자가 튀어나오지 않는지 본다.  
4. **Bilingual resemblance test**: 같은 재료로 한국어 버전과 영어 버전을 만들었을 때, 주장보다 구조와 리듬이 서로 대응되는지 본다. 

마지막으로 운영 테스트의 기준은 “영어가 얼마나 자연스러운가” 하나가 아니어야 한다. 더 중요한 기준은 “이 영어 글이 원래 한국어 코퍼스를 쓰던 사람이 영어로 생각하면 이렇게 쓸 것 같은가”다. 이 기준을 놓치면 자연스러운 대신 아무나 쓴 영어가 된다. 반대로 이 기준을 지키면 약간의 non-native texture가 남더라도 문체 귀속감은 훨씬 높아진다. 이 프로젝트의 목표는 바로 후자다. 
