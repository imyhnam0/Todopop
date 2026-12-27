# 그냥 하는 거지 개인정보 처리방침

시행일: 2026년 12월 27일

그냥 하는 거지(JustDoer)는 Yunhyung Nam(이하 '개발자')이 만든 아이폰 앱으로, 현실에서 퀘스트를 해내면 도트 캐릭터가 자랍니다. 이 문서는 앱을 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 앱에 적은 글과 사진은 휴대폰과 본인의 iCloud에만 남고, 건강 기록은 휴대폰 안에만 남습니다. 개발자는 볼 수 없습니다. 앱을 고치는 데 쓰는 익명 사용 통계(앱 설정에서 끌 수 있고, 유럽에서는 켠 경우에만 보냅니다)와, 이용권을 확인하는 데 필요한 구매 정보를 보냅니다. '친구와 함께 잇기'와 '주간 리그'를 직접 켠 사람만 그 기능에 필요한 것을 서버에 올리고, 끄면 바로 지웁니다. 이메일이나 전화번호를 묻는 가입도, 광고도, 추적도, 정보 판매도 없습니다.**

## 휴대폰에 남는 것

앱은 다음을 휴대폰 안의 앱 저장 공간에 저장합니다.

- 캐릭터의 이름과 모습
- 고르거나 직접 만든 퀘스트, 하기로 한 요일, 쉬는 날
- 해낸 기록과 그 덕에 얻은 점수, 코인, 아이템, 동물, 연속 기록
- 퀘스트를 하고 적은 글과 찍은 사진
- 알림 시각, 자는 시각 같은 설정

아래에 적은 것 말고는 개발자를 비롯해 누구에게도 보내지 않습니다.

아이폰을 iCloud나 컴퓨터로 백업하면 이 데이터가 본인의 백업에 포함될 수 있으며, 그 백업은 Apple이 본인의 Apple 계정으로 관리합니다.

## 본인의 iCloud에 저장하는 것

휴대폰을 잃어버리거나 바꿔도 이어서 할 수 있게, 앱은 위의 기록을 본인의 iCloud에도 저장합니다. 아이폰에서 iCloud를 쓰고 있으면 처음부터 켜져 있습니다.

- 저장하는 것: 위에 적은 기록(적은 글과 사진 포함), 저장한 때, 친구와 리그를 쓰는 경우 그 자리를 새 휴대폰으로 옮기는 데 쓰는 무작위 열쇠
- 저장하지 않는 것: 건강 앱에서 읽은 것과 건강 앱으로 확인했다는 사실. 건강 앱으로 확인한 퀘스트는 직접 체크한 것으로 바꿔 저장하고, 걸음 수의 합은 뺍니다.
- iCloud에 남은 자리가 없을 때: 적은 글과 사진, 지어 준 이름을 빼고 캐릭터의 기록(레벨, 코인, 물건, 언제 어떤 퀘스트를 했는지)만 작게 줄여 저장합니다. 자리가 생기면 전부 저장하고 이것은 지웁니다.
- 볼 수 있는 사람: 본인뿐입니다. 본인의 Apple 계정에 딸린 비공개 공간이라 개발자는 볼 수 없습니다. 저장한 것은 Apple이 관리하며 Apple의 개인정보 처리방침이 적용됩니다.

**끄는 방법:** 앱의 설정에서 'iCloud에 저절로 저장'을 끄면 더 저장하지 않고, 이 휴대폰이 저장한 것을 iCloud에서 지웁니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(시작할 때 어디까지 갔는지, 사용 안내를 본 만큼, 이용권 화면을 본 것과 연 곳, 구매의 시작·완료·취소·대기·실패·복원과 고른 이용권·무료 체험 여부, 깬 퀘스트가 다섯 갈래 가운데 어느 것인지와 점수·단계·직접 만든 것인지·확인한 방법, 잘못 눌러 되돌린 퀘스트의 갈래, 단계가 오른 것, 산 물건의 종류, 주간 리그에 들어가거나 나간 것, 알림 허용 여부), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 이름, 적은 글과 사진, 퀘스트의 제목, 친구, 건강 앱에서 읽은 것과 건강 앱으로 확인했다는 사실, 광고 식별자(IDFA)
- IP 주소로 지역을 알아내지 않도록 설정했습니다. 다만 인터넷 연결의 특성상 PostHog가 접속할 때의 IP 주소를 받습니다.

**끄는 방법:** 앱의 설정에서 '사용 통계 보내기'를 끄면 그때부터 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

**유럽경제지역(EEA), 영국, 스위스:** 휴대폰의 지역이 이곳이면 '사용 통계 보내기'가 처음부터 꺼져 있습니다. 직접 켠 경우에만 보내며, 언제든 다시 끌 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 구매

이용권(연간·월간 구독, 평생)의 결제는 Apple(App Store)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

이용권이 있는지 확인하기 위해 앱은 RevenueCat(RevenueCat, Inc., 미국)을 씁니다.

- RevenueCat이 받는 것: App Store의 구매 기록(고른 이용권, 가격과 통화, 산 때와 끝나는 때, 체험·갱신·해지·환불 여부), RevenueCat이 만든 임의의 식별자, 기기 종류·운영체제 버전·앱 버전·언어·스토어 국가, 접속할 때의 IP 주소
- 보내지 않는 것: 이름, 퀘스트와 기록, 적은 글과 사진, 건강 기록, 친구와 리그의 계정 번호, 사용 통계에 쓰는 식별자

이 정보는 이용권을 확인하고 되찾는 데, 그리고 판매 현황을 아는 데만 씁니다. 이용권을 확인하는 데 필요하므로 '사용 통계 보내기'를 꺼도 보냅니다.

## 친구와 함께 잇기, 주간 리그

두 기능은 처음에는 꺼져 있습니다. 직접 켠 사람만 쓰며, 켜지 않아도 나머지는 모두 쓸 수 있습니다. 서버에 올린 것은 두 기능을 보여 주는 데만 씁니다.

| 기능 | 서버에 올리는 것 | 볼 수 있는 사람 | 지우는 때 |
|---|---|---|---|
| 친구와 함께 잇기 | 캐릭터의 이름과 모습, 처음 시작한 날, 날마다 하나라도 했는지와 하지 않아도 이어진 날(쉬는 날, 등불이 지킨 날), 남은 수호 등불의 수, 이어진 친구, 정해진 말로 보낸 응원, 초대 코드 | 코드로 이어진 친구(다섯 명까지) | 끄면 바로. 앱을 1년 동안 열지 않으면 저절로. 초대 코드는 사흘 뒤 |
| 주간 리그 | 앱이 지어 준 이름, 캐릭터와 동물의 모습, 지금 있는 리그, 그 주에 모은 별의 수, 지난주에 모은 별의 어림수(비슷한 사람끼리 모으는 데만 쓰고 남에게 보이지 않음), 들어간 방 | 같은 방에 모인 사람(서른 명까지) | 나가면 바로. 방은 그 주가 끝나고 이레 뒤, 어느 방에 있었는지는 30일 뒤 |
| 두 기능의 로그인 | 무작위로 만든 계정 번호, 계정을 만든 때와 마지막으로 접속한 때, 휴대폰을 바꿀 때 본인인지 알아보는 값(아래에 설명) | 다른 이용자에게는 보이지 않음 | 두 기능을 모두 끄면 바로 |

- 이메일, 전화번호, 비밀번호는 묻지 않습니다. 앱이 무작위 번호로 로그인합니다.
- 휴대폰을 바꾸면 친구와 리그의 자리도 따라갑니다. 앱이 무작위로 만든 열쇠를 기록과 함께 보관하고, 서버에는 열쇠가 아니라 열쇠에서 계산한 값만 올립니다. 새 휴대폰에서 기록을 불러오면 앱이 그 열쇠를 서버에 보내고, 서버는 자리를 새 휴대폰의 계정으로 옮긴 뒤 옛 계정을 지웁니다. 받은 열쇠는 적어 두지 않습니다.
- 무슨 퀘스트를 했는지, 점수, 코인, 적은 글, 사진, 건강 기록은 올리지 않습니다.
- 때가 되어 저절로 지우는 것은 보통 하루 안에 지워집니다. 날마다 만드는 백업에는 지운 뒤에도 7일 동안 남았다가 없어집니다.
- 지나친 요청을 막으려고 IP 주소마다 요청한 횟수를 1분 동안 세지만, 적어 두지 않습니다. 서버가 고장 나 실패한 요청만 원인을 찾기 위해 IP 주소, 때, 요청한 주소, 앱과 운영체제의 종류를 30일 동안 남깁니다.

## 정보를 맡기는 곳과 국외 이전

개발자는 아래 회사에 정보 처리를 맡깁니다. 사용 통계와 구매 정보는 앱을 쓸 때, 친구와 리그의 정보는 두 기능을 켜거나 쓸 때 암호화된 인터넷 연결로 보냅니다. 이 밖의 곳에는 법에 따른 요청이 있을 때가 아니면 정보를 제공하지 않습니다.

| 받는 곳(연락처) | 나라 | 보내는 정보 | 쓰는 목적 | 보관 기간 |
|---|---|---|---|---|
| PostHog, Inc. (privacy@posthog.com) | 미국 | 위의 사용 통계 | 앱을 고치는 데 필요한 통계 | PostHog의 보관 기간(요금제에 따라 1년에서 최대 7년)이 지나면 삭제 |
| RevenueCat, Inc. (compliance@revenuecat.com) | 미국 | 위의 구매 정보 | 이용권 확인과 복원, 판매 현황 | 이용권을 제공하는 동안. 삭제를 요청하면 지체 없이 삭제 |
| Google LLC (googlekrsupport@google.com)의 Google Cloud(서버와 데이터베이스) | 대한민국(서울). 실패한 요청의 기록은 Google의 다른 나라 시설에 남을 수 있음 | 위 표의 정보, 실패한 요청의 기록 | 두 기능의 제공, 고장의 원인 찾기 | 위에 적은 기간 |
| Google LLC의 Firebase Authentication(로그인) | 미국 | 계정 번호, 만든 때와 접속한 때, IP 주소, 앱과 운영체제의 종류 | 로그인과 부정한 사용 막기 | 두 기능을 모두 끌 때까지. IP 주소는 몇 주. 지운 계정은 Google의 백업에서도 180일 안에 없어짐 |

**원하지 않을 때:** 사용 통계는 앱의 설정에서 끌 수 있고, 친구와 리그는 켜지 않거나, 켰다면 끄면 됩니다. 앱의 다른 기능은 그대로 쓸 수 있습니다. 구매 확인은 앱이 돌아가는 데 꼭 필요해 따로 끌 수 없습니다. 원하지 않으면 앱을 지우고 아래 이메일로 삭제를 요청해 주세요.

## 권한

권한은 모두 선택입니다. 허용하지 않아도 모든 퀘스트를 할 수 있습니다.

- **카메라:** 퀘스트를 했다는 사진을 찍을 때 씁니다. 찍은 사진은 앱 안에만 두고 사진 보관함에 넣지 않습니다. 사진 속 물건(책, 컵 등)은 아이폰에 들어 있는 사진 인식 기능으로 휴대폰 안에서 찾습니다.
- **건강(읽기만):** 건강 앱을 연결하면 걷기나 제시간에 자기 같은 퀘스트를 확인하려고 걸음 수, 오른 층수, 운동, 수면 기록을 읽습니다. 모두 휴대폰 안에서 이뤄집니다. 앱에는 퀘스트의 목표를 채웠는지와 이번 주 걸음 수의 합만 남기고, 이것은 iCloud에 저장하지 않습니다. 건강 앱에는 아무것도 쓰지 않습니다. 건강 기록은 광고에 쓰지 않으며 누구와도 공유하지 않습니다.
- **알림:** 직접 켠 알림에만 씁니다. 서버가 아니라 휴대폰 안에서 예약합니다.
- **사진 추가:** 성장 카드를 사진 앱에 저장하기로 했을 때만 씁니다.

권한은 아이폰의 설정 앱에서 언제든 바꿀 수 있습니다. 건강 기록 접근은 건강 앱에서도 바꿀 수 있습니다.

## 위젯과 잠금 화면

홈 화면 위젯과 잠금 화면 타이머는 휴대폰에 저장된 데이터로 캐릭터와 퀘스트를 보여 줍니다.

## 직접 내보내는 것

직접 보내기로 했을 때만 나갑니다.

- **보관 파일:** '기록 보관하기'는 휴대폰에 남은 기록을 파일 하나로 만듭니다. 적은 글과 사진, 건강 앱으로 확인한 퀘스트 결과와 한 주 걸음 수의 합, 친구와 리그의 자리를 옮기는 열쇠도 들어갑니다. 파일은 직접 보낸 곳으로만 갑니다. 암호로 잠겨 있지 않아서, 파일을 가진 사람은 기록을 보고 친구와 리그의 자리를 자기 휴대폰으로 옮길 수 있습니다. 나만 보는 곳에 두세요.
- **성장 카드:** 캐릭터의 모습, 칭호, 레벨, 점수, 지난 날수, 해낸 퀘스트 수가 담긴 그림입니다. 이름과 적은 글, 사진은 들어가지 않습니다.
- **문의하기와 개인정보처리방침:** 누르면 브라우저에서 GitHub 페이지가 열리며, 그 방문에는 GitHub의 개인정보 처리방침이 적용됩니다.

## 앱이 하지 않는 것

- 광고 없음, 다른 앱이나 웹사이트에 걸친 추적 없음, 정보 판매 없음
- 연락처, 위치, 마이크, 사진 보관함에 이미 있는 사진 접근 없음

## 보관과 삭제

- **휴대폰의 기록:** 직접 지우거나 앱을 지울 때까지 남습니다. 적은 글과 찍은 사진은 기록 탭의 '내가 남긴 것'에서 하나씩 지울 수 있고, 앱을 지우면 모든 기록이 휴대폰에서 지워집니다.
- **iCloud의 기록:** 앱의 설정에서 'iCloud에 저절로 저장'을 끄면 지워집니다. 앱만 지우면 다시 설치했을 때 이어서 할 수 있게 iCloud에 남습니다. 이미 앱을 지웠으면 아이폰의 설정에서 맨 위의 내 이름과 iCloud를 차례로 누르고, 저장 공간을 관리하는 화면에서 이 앱의 데이터를 지울 수 있습니다. 자리가 없어서 캐릭터의 기록만 저장한 경우에는 그 화면에 보이지 않을 수 있습니다. 그때는 앱을 다시 설치해 그 기록으로 이어서 한 뒤 'iCloud에 저절로 저장'을 꺼 주세요.
- **친구와 함께 잇기:** 친구 화면 맨 아래의 '친구 기능 끄기'를 누르면 서버에 있는 것을 바로 지웁니다. 친구 한 명과만 그만 이을 수도 있습니다.
- **주간 리그:** 설정의 '주간 리그'를 끄면 서버에 있는 내 자리를 바로 지웁니다.
- **계정:** 두 기능을 모두 끄면 계정 번호까지 지웁니다.

**앱을 그만 쓰려면 지우기 전에 iCloud 저장과 두 기능을 먼저 꺼 주세요.** 두 기능을 끄지 않고 앱을 지우면 서버의 정보는 위 표의 기간이 지난 뒤에 저절로 지워지고, 그다음에는 누구의 것인지 알 수 없는 무작위 번호와 그 번호가 접속한 때만 남습니다. 더 빨리 지우고 싶으면 아래 이메일로 캐릭터의 이름과 이어진 친구의 캐릭터 이름을 알려 주세요. 찾아서 지우겠습니다.

## 이용자의 권리

내 정보를 보거나, 고치거나, 지우거나, 처리를 멈추거나, 동의를 거두어 달라고 언제든 요청할 수 있습니다. 요청해도 불이익은 없습니다.

- 휴대폰의 기록은 앱에서 바로 보고, 고치고, 파일로 내보낼 수 있습니다.
- **사용 통계**는 앱의 설정에서 바로 끌 수 있습니다. 이름이나 이메일과 이어져 있지 않아, 이미 보낸 통계 가운데 어느 것이 누구의 것인지는 개발자도 알 수 없습니다.
- **구매 기록**은 아래 이메일로 App Store 영수증의 주문 번호를 알려 주시면 RevenueCat에 있는 것을 찾아 보여 드리거나 지웁니다. 지우면 '구매 복원'을 눌러 이용권을 다시 확인해야 할 수 있습니다. Apple이 가진 결제 기록은 Apple에 요청해 주세요.
- 서버의 정보는 앱에서 이름과 모습을 바꾸면 함께 바뀌고, 위에 적은 방법으로 바로 지울 수 있습니다. 앱으로 하기 어려우면 아래 이메일로 알려 주세요.

대한민국에서는 개인정보침해 신고센터(privacy.kisa.or.kr, 국번 없이 118)나 개인정보 분쟁조정위원회(kopico.go.kr, 1833-6972)에 도움을 받을 수 있습니다.

유럽경제지역·영국·스위스에서 정보를 처리하는 근거는, 사용 통계는 동의, 구매 정보와 친구·리그는 계약의 이행, 접속 기록은 서버를 안전하게 지킬 정당한 이익입니다. 이곳에서 다른 나라로 보내는 정보에는 각 회사가 제공하는 표준계약조항(SCC) 같은 보호 장치가 적용됩니다. 사는 곳의 감독 기관에 민원을 낼 수도 있습니다.

## 안전하게 지키는 방법

서버와 주고받는 것은 모두 암호화합니다. 데이터베이스는 앱이 직접 읽을 수 없고, 서버가 로그인을 확인한 뒤 그 사람에게 보여 줄 것만 돌려줍니다. 서버는 권한이 있는 개발자만 관리합니다.

## 아동

친구와 함께 잇기와 주간 리그는 만 14세부터 쓸 수 있습니다. 개발자는 아동(대한민국 만 14세 미만, 미국 만 13세 미만, 그 밖에는 그 나라의 법이 정한 나이)의 개인정보를 의도적으로 수집하지 않습니다. 아동의 정보가 모였다고 생각되면 알려 주세요. 바로 지우겠습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다.

## 개인정보 보호책임자와 문의

Yunhyung Nam · 123imyhnam123@gmail.com

---

# JustDoer Privacy Policy

Effective date: December 27, 2026

JustDoer (그냥 하는 거지) is an iPhone app made by Yunhyung Nam ("the developer") in which a pixel character grows as you complete real-life quests. This policy explains what happens to your information when you use it.

**In short: your notes and photos stay on your phone and in your own iCloud, and Health data stays on your phone. The developer cannot see any of it. The app sends anonymous usage statistics, which help improve it (you can turn them off in the app's settings, and in Europe they are sent only if you turn them on), and the purchase information needed to check your pass. Only if you turn on Streaks with friends or the Weekly league does the app upload what that feature needs, and it is deleted right away when you turn it off. There is no sign-up asking for an email or phone number, no ads, no tracking, and your information is not sold.**

## What stays on your phone

The app keeps the following in its own storage on your phone:

- the name and look you give your character
- the quests you choose or make, the days you plan them for, and your rest days
- what you completed, and the points, coins, items, pets and streaks you earned
- what you write and the photos you take when you complete a quest
- your settings, such as reminder time and bedtime

Apart from what is listed below, none of this is sent to the developer or anyone else.

If you back up your iPhone with iCloud or a computer, this data may be part of that backup, which Apple manages under your Apple Account.

## What is saved to your own iCloud

So that you can continue after losing or changing your phone, the app also saves the records above to your own iCloud. If you use iCloud on your iPhone, this is on from the start.

- What is saved: the records above (including your notes and photos), when they were saved, and, if you use friends or the league, a random key that moves your place to a new phone.
- What is not saved: anything read from the Health app, or the fact that a quest was checked with it. Quests checked with Health are saved as if you had checked them off yourself, and your step total is left out.
- When your iCloud is full: only your character's record (level, coins, items, and which quests you did and when) is saved, in a much smaller form and without your notes, photos or the names you gave. Once there is space, everything is saved again and this copy is deleted.
- Who can see it: only you. It is kept in a private space that belongs to your Apple Account, and the developer cannot see it. Apple manages what is saved there, under Apple's privacy policy.

**How to turn it off:** turn off "Auto-save to iCloud" in the app's settings. Nothing more is saved, and what this phone saved is deleted from iCloud. Every feature keeps working.

## Usage statistics

To learn which features are used and improve the app, JustDoer sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (how far you got in the introduction and the guide, viewing the pass screen and where it was opened from, starting, completing, canceling, waiting for, failing or restoring a purchase, with the plan and whether it is a free trial, which of the five areas a completed quest belongs to, with its points, stage, whether you made it yourself and how it was checked, the area of a quest you undo, reaching a new stage, the kind of item you buy with coins, joining or leaving the Weekly league, and whether notifications were allowed); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: names, your notes and photos, quest titles, your friends, anything read from the Health app or the fact that a quest was checked with it, and the advertising identifier (IDFA).
- The app is set not to work out your region from your IP address. As with any internet connection, PostHog still receives the IP address you connect from.

**How to turn it off:** turn off "Share usage stats" in the app's settings, and nothing more is sent from then on. Every feature keeps working.

**European Economic Area (EEA), United Kingdom and Switzerland:** if your iPhone's region is set to one of these, "Share usage stats" is off from the start. Statistics are sent only if you turn it on yourself, and you can turn it off again at any time.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Purchases

Payments for passes (yearly and monthly subscriptions, and lifetime) are handled by Apple (App Store). Payment details such as card numbers are never passed to the app.

To check whether you have a pass, the app uses RevenueCat (RevenueCat, Inc., United States).

- What RevenueCat receives: your App Store purchase history for this app (the pass you chose, price and currency, when it was bought and when it ends, and whether it is a trial, renewed, canceled or refunded), a random identifier made by RevenueCat, device model, operating system version, app version, language and store country, and the IP address you connect from.
- What is never sent: names, your quests and records, notes and photos, Health data, the account number used for friends and the league, and the identifier used for usage statistics.

This information is used only to check and restore your pass and to understand sales. Because it is needed to check your pass, it is sent even if you turn off "Share usage stats".

## Streaks with friends and Weekly league

Both features are off at first. Only people who turn them on use them, and everything else in the app works without them. What is uploaded is used only to run these two features.

| Feature | What is uploaded | Who can see it | When it is deleted |
|---|---|---|---|
| Streaks with friends | your character's name and look, the day you started, whether you completed at least one quest each day, the days your streak was kept without one (rest days and days saved by a lantern), how many guardian lanterns you have left, your connected friends, cheers chosen from set phrases, and invite codes | friends connected by a code (up to five) | right away when you turn it off; by itself after a year without opening the app; invite codes after three days |
| Weekly league | a name made up by the app, your character's and pet's look, the league you are in, the number of stars you earned that week, a rough range of last week's stars (used only to group similar people and never shown), and the room you are in | people in the same room (up to thirty) | right away when you leave; rooms seven days after the week ends, and the note of which room you were in 30 days after |
| Sign-in for both | a random account number, when the account was made and when it last connected, and a value that recognizes you when you change phones (explained below) | not shown to other users | right away when both features are off |

- The app never asks for an email address, phone number or password. It signs in with a random number.
- Your friends and your place in the league follow you to a new phone. The app makes a random key and keeps it with your records, and uploads only a value calculated from that key, not the key itself. When you load your records on a new phone, the app sends the key to the server, which moves your place to the new phone's account and deletes the old account. The server does not write down the key it receives.
- Which quests you did, your points, coins, notes, photos and Health data are never uploaded.
- Things that expire are usually removed within a day. Daily backups keep deleted data for seven more days before it is gone.
- To stop excessive requests, the server counts requests per IP address for one minute without writing them down. Only when the server fails to handle a request does it keep that request's IP address, time, address, and app and system type for 30 days, to find the cause.

## Who processes the information, and where

The developer uses the companies below to process information. Usage statistics and purchase information are sent when you use the app, and friends and league information when you turn on or use those features, always over an encrypted internet connection. It is not given to anyone else unless the law requires it.

| Company (contact) | Country | What is sent | Purpose | How long it is kept |
|---|---|---|---|---|
| PostHog, Inc. (privacy@posthog.com) | United States | the usage statistics above | statistics for improving the app | deleted after PostHog's retention period (one to seven years, depending on the plan) |
| RevenueCat, Inc. (compliance@revenuecat.com) | United States | the purchase information above | checking and restoring passes, understanding sales | while passes are offered; deleted without delay on request |
| Google Cloud, Google LLC (googlekrsupport@google.com) (server and database) | South Korea (Seoul). Records of failed requests may be kept at Google facilities in other countries | the information in the table above, and records of failed requests | running the two features and finding the cause of failures | the periods given above |
| Firebase Authentication, Google LLC (sign-in) | United States | account number, when it was made and last connected, IP address, app and system type | sign-in and preventing abuse | until both features are off; IP addresses for a few weeks; deleted accounts are gone from Google's backups within 180 days |

**If you do not want this:** turn off usage statistics in the app's settings, and leave friends and the league off, or turn them off. The rest of the app keeps working. Checking purchases is necessary for the app to work and cannot be turned off separately. If you do not want it, delete the app and email the address below to ask for deletion.

## Permissions

Every permission is optional, and you can complete every quest without it.

- **Camera:** to take a photo for a quest. The photo stays in the app and is not added to your photo library. To find the object in it, such as a book or a cup, the app uses the image recognition built into the iPhone, on your phone.
- **Health (read only):** if you connect the Health app, JustDoer reads steps, flights climbed, workouts and sleep to check quests such as walking or going to bed on time. This happens on your phone. The app keeps only whether a quest's goal was reached and your step total for the week, and does not save these to iCloud. It writes nothing to the Health app. Health data is never used for advertising and never shared with anyone.
- **Notifications:** for the reminders you turn on. They are scheduled on your phone, not by a server.
- **Adding to Photos:** only when you choose to save a growth card to the Photos app.

You can change these at any time in the iPhone's Settings app. Health access can also be changed in the Health app.

## Widget and Lock Screen

The Home Screen widget and the Lock Screen timer show your character and your quests from data kept on your phone.

## What you send yourself

These leave your phone only when you choose to send them:

- **Backup file:** "Back up my progress" puts the records on your phone into one file, including what you wrote, your photos, the quest results and weekly step total taken from Health, and the key that moves your friends and league place. The file goes only where you send it. It is not protected by a password, so anyone who has it can see your records and move your friends and league place to their own phone. Keep it somewhere only you can see.
- **Growth card:** a picture with your character's look, title, level, points, day count and number of completed quests. It does not contain your name, your notes or your photos.
- **Support and privacy pages:** these links open GitHub in your browser, where GitHub's own privacy policy applies.

## What the app does not do

- No advertising, no tracking across apps or websites, and no selling of information
- No access to your contacts, location, microphone or the photos already in your photo library

## Keeping and deleting information

- **Records on your phone** stay until you delete them or the app. You can delete a note or photo in the Records tab, under "My keepsakes". Deleting the app deletes everything from your phone.
- **Records in iCloud** are deleted when you turn off "Auto-save to iCloud" in the app's settings. If you only delete the app, they stay in iCloud so that you can continue after installing it again. If you have already deleted the app, open the iPhone's Settings, tap your name and then iCloud, and delete this app's data on the screen where you manage storage. If only your character's record was saved because iCloud was full, it may not be listed there. In that case, install the app again, continue with that record, and then turn off "Auto-save to iCloud".
- **Streaks with friends:** tap "Turn off friends" at the bottom of the friends screen, and what is on the server is deleted right away. You can also stop with a single friend.
- **Weekly league:** turn off "Weekly league" in Settings, and your place on the server is deleted right away.
- **Account:** when both are off, the account number is deleted too.

**If you are leaving the app for good, please turn off iCloud saving and both features before you delete it.** If you delete the app without turning off the two features, the information on the server is deleted by itself after the periods in the table above. What remains then is a random number that cannot be traced to you, and when it connected. To have it deleted sooner, email the address below with your character's name and the character names of your connected friends, and it will be found and deleted.

## Your rights

You can ask at any time to see, correct or delete your information, to stop its use, or to withdraw your consent. Asking never puts you at a disadvantage.

- You can see, change and export the records on your phone in the app yourself.
- **Usage statistics** can be turned off in the app's settings at any time. They are not linked to a name or email, so even the developer cannot tell which of the statistics already sent are yours.
- **Purchase records:** email the order number from your App Store receipt to the address below, and what RevenueCat has will be shown to you or deleted. After deletion you may need to tap "Restore purchase" to have your pass checked again. For payment records held by Apple, please ask Apple.
- Changing your name or look in the app also changes it on the server, and you can delete what is there as described above. If you cannot do it in the app, email the address below.

In the European Economic Area, the United Kingdom and Switzerland, the legal basis is consent for usage statistics, performance of a contract for purchase information and for the friends and league features you turn on, and the legitimate interest of keeping the server safe for connection records. Safeguards such as the standard contractual clauses (SCCs) offered by each company apply to information sent from there to other countries. You can also complain to your local data protection authority.

The developer does not sell personal information or share it for targeted advertising.

## Keeping it safe

Everything sent to and from the server is encrypted. The app cannot read the database directly: the server checks the sign-in and returns only what that person may see. Only the developer manages the server.

## Children

Streaks with friends and the Weekly league are for people aged 14 and over. The developer does not knowingly collect personal information from children (under 13 in the United States, under 14 in South Korea, or the age set by law where you live). If you believe a child's information was collected, please get in touch and it will be deleted right away.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

Yunhyung Nam · 123imyhnam123@gmail.com
