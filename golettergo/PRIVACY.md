# 편지가 간다 개인정보 처리방침

시행일: 2026년 12월 28일

편지가 간다(일본에서는 手紙がゆく, 그 밖의 나라에서는 Go Letter Go) 앱은 Yunhyung Nam(이하 '개발자')이 만든 앱으로, 편지와 사진, 목소리, 작은 선물을 배달 친구에게 맡기면 두 사람이 오는 길을 함께 지켜볼 수 있습니다. 이 문서는 앱과 웹페이지를 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 보낸 것을 전하는 데 필요한 정보만 서울에 있는 서버에 두고, 편지의 글과 사진, 목소리는 암호화해 저장합니다. 이메일, 전화번호, 위치, 연락처는 모으지 않습니다. 앱을 고치는 데 쓰는 익명 사용 통계(앱 설정에서 끌 수 있고, 유럽에서는 켠 경우에만 보냅니다)와, 이용권을 확인하는 데 필요한 구매 정보를 보냅니다. 광고도, 추적도, 정보 판매도 없습니다. 설정에서 언제든 탈퇴하고 지울 수 있습니다.**

## 서버에 저장하는 것

| 정보 | 쓰는 곳 | 다른 사람에게 보이는지 | 지우는 때 |
|---|---|---|---|
| 로그인 확인 값(Apple이나 Google이 준 고유 번호를 되돌릴 수 없게 바꾼 것) | 같은 사람인지 확인 | 보이지 않음 | 탈퇴하면 |
| Apple 로그인을 풀 때 쓰는 증명 값(암호화) | 탈퇴할 때 Apple과의 연결 끊기 | 보이지 않음 | 탈퇴하면 |
| 이름(직접 적은 것. 실명일 필요 없음), 고른 집 그림 | 봉투와 주소록, 길의 끝에 보여 주기 | 연결된 친구와, 보낸 것을 받는 사람. 이름은 보낸 링크나 초대 링크를 연 사람에게도 | 탈퇴하면. 이미 보낸 봉투의 이름은 받은 사람에게 남음 |
| 보낸 것의 내용: 편지, 한 줄 쪽지, 질문과 답, 사진, 목소리(모두 암호화) | 배달 | 받는 사람 | 아래 '보관과 삭제' |
| 봉투의 이름, 편지지·글씨·우표, 보내고 도착하고 연 시각, 배달 친구, 뽑힌 길, 길에서 준 간식 | 배달과 목록, 오는 길 보여 주기 | 보낸 사람과 받는 사람. 언제 열었는지는 보낸 사람에게 알리지 않음 | 보낸 것과 함께 |
| 여럿이 함께 보내기에 적은 이름과 한 줄(글은 암호화) | 모아서 한꺼번에 전하기 | 이름은 초대받은 사람 모두에게, 글은 만든 사람과 받는 사람에게 | 모으던 것은 도착하고 30일 뒤. 전해진 것은 보낸 것과 함께 |
| 내 우체통에 넣은 이름과 글(글은 암호화) | 정한 날에 한꺼번에 전하기 | 우체통 주인에게만. 글은 여는 날부터 | 위와 같음 |
| 주소록(연결된 친구와 내가 붙인 별명), 차단한 사람 | 누구와 주고받을 수 있는지 | 연결된 친구에게는 연결된 것만. 별명과 차단은 보이지 않음 | 연결을 끊거나 탈퇴하면 |
| 앞마당, 받은 선물과 우표 | 꾸미기 | 앞마당은 연결된 친구에게 | 탈퇴하면 |
| 알림을 보내는 기기 주소(푸시 토큰), 운영체제와 앱의 버전, 언어, 시간대, 마지막으로 앱을 연 때 | 알림, 밤에는 알림을 미루기, 화면의 시각과 언어 | 보이지 않음 | 로그아웃하거나 탈퇴하면. 오래 열지 않은 기기는 저절로 |
| 이용권의 종류와 끝나는 날 | 이용권 확인 | 보이지 않음 | 탈퇴하면 |
| 약관에 동의한 때, 알림 설정, 오늘과 이번 달에 보낸 횟수 | 동의 확인, 지나친 전송 막기, 무료로 보낼 수 있는 수 세기 | 보이지 않음 | 탈퇴하면 |

- Apple이나 Google로 로그인할 때 이메일과 프로필 사진은 저장하지 않습니다. 그때 알려 주는 이름은 이름 칸에 미리 적어 두는 데만 쓰고, 직접 고칠 수 있습니다.
- 사진은 찍은 곳과 때, 기종 정보를 휴대폰과 서버에서 두 번 지운 뒤 저장합니다.
- 배달 친구가 가는 길과 풍경은 앱이 지어낸 것입니다. 사는 곳을 묻지 않고, 휴대폰의 위치를 읽지 않으며, 접속한 주소로 위치를 짐작하지도 않습니다.
- 아직 부치지 않은 초안과 거기 담은 사진, 목소리는 휴대폰 안에만 있습니다. 부치기를 눌렀다가 끝내지 못해 서버에 올라간 사진과 목소리는 하루 뒤에 지웁니다.

**누가 읽을 수 있나요?** 편지의 글과 사진, 목소리는 암호화해 저장하므로 데이터베이스를 열어도 내용이 보이지 않습니다. 다만 받는 사람에게 보여 주려면 서버가 풀 수 있어야 하므로, 서버를 관리하는 개발자는 원칙적으로 풀 수 있습니다. 개발자는 이용자가 신고한 것과 법에 따라 요청받은 것만 보며, 신고된 것을 보면 누가 언제 봤는지 기록이 남습니다.

## 링크와 웹페이지

앱이 없는 사람도 링크를 열어 오는 모습을 보거나 글을 적을 수 있습니다. 링크는 그것을 가진 사람이면 누구나 열 수 있으니, 전하려는 사람에게만 보내 주세요.

- **보낸 링크:** 보낸 사람의 이름, 배달 친구와 지금 있는 풍경, 도착할 때가 보입니다. 무엇이 들어 있는지는 보이지 않고, 앱에서 가장 먼저 받은 사람만 열 수 있습니다.
- **함께 보내기와 내 우체통:** 로그인하지 않고도 이름과 글을 적을 수 있습니다. 한 사람이 쓸 수 있는 장수를 세고, 괴롭힘으로 막은 사람이 다시 쓰지 못하게 하려고 다음을 씁니다.
  - 쿠키(`__session`): 웹에서 글을 넣었을 때만 심는 무작위 값입니다. 1년 뒤 없어집니다. 앱은 쿠키 대신 설치마다 다른 무작위 값을 씁니다. 브라우저에서 쿠키를 막거나 지울 수 있고, 그래도 오는 모습을 볼 수 있습니다.
  - 접속 주소(IP): 내 우체통에 넣은 글에만 함께 두며, 그대로 저장하지 않고 우체통 주인마다 다르고 되돌릴 수 없는 값으로 바꿔 둡니다. 주인이 그 사람을 막으면 접속 주소를 바꾼 값은 하루, 브라우저나 계정을 바꾼 값은 1년 동안 두었다가 지웁니다.
- 앱 없이 적은 글을 지우고 싶으면, 링크를 보낸 사람에게 부탁하거나 아래 이메일로 알려 주세요.

## 신고와 이용 제한

- 받은 것이나 사람을 신고하면 신고한 사람, 신고당한 사람, 까닭과 적은 말, 신고된 것을 개발자가 봅니다. 신고된 것은 처리가 끝날 때까지 양쪽이 지워도 남겨 둡니다.
- 신고 기록은 처리한 날부터 1년 뒤에 지웁니다. 같은 일이 되풀이되는지 보고, 조치에 대한 문의에 답하는 데 씁니다.
- 이용이 제한된 채로 탈퇴하면, 다시 가입해 제한을 푸는 일을 막으려고 로그인 확인 값과 제한이 끝나는 때만 남깁니다. 제한이 끝나면, 길어도 1년 뒤에는 지웁니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(가입을 어디까지 했는지, 보낸 것의 종류와 장수, 고른 배달 친구와 꾸밈, 뽑힌 길의 이름, 간식을 준 것, 이번 달에 무료로 보낼 수 있는 남은 수, 이용권 화면을 본 것과 구매의 시작·완료·취소·실패·복원, 신고나 차단을 한 것 같은 것), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 이름, 편지와 쪽지의 글, 사진, 목소리, 누구에게 보냈는지, 계정 번호, 광고 식별자(IDFA)
- IP 주소로 지역을 알아내지 않도록 설정했습니다. 다만 인터넷 연결의 특성상 PostHog가 접속할 때의 IP 주소를 받습니다.
- 서버도 도착한 수, 웹에서 오는 모습을 본 수 같은 것을 셉니다. 한 번마다 새로 만든 값으로 보내므로 누구의 것인지 알 수 없습니다.

**끄는 방법:** 앱의 설정에서 '사용 통계 보내기'를 끄면 그때부터 앱이 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

**유럽경제지역(EEA), 영국, 스위스:** 휴대폰의 지역이 이곳이면 '사용 통계 보내기'가 처음부터 꺼져 있습니다. 직접 켠 경우에만 보내며, 언제든 다시 끌 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 구매

이용권(연간·월간 구독, 평생)의 결제는 Apple(App Store)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

이용권이 있는지 확인하기 위해 앱과 서버는 RevenueCat(RevenueCat, Inc., 미국)을 씁니다.

- RevenueCat이 받는 것: App Store의 구매 기록(고른 이용권, 가격과 통화, 산 때와 끝나는 때, 갱신·해지·환불 여부), 이용권을 확인하려고 서버가 만든 무작위 번호, 기기 종류·운영체제 버전·앱 버전·언어·스토어 국가, 접속할 때의 IP 주소
- 보내지 않는 것: 이름, 보낸 것과 받은 것, 주소록, 계정 번호, 사용 통계에 쓰는 식별자

이 정보는 이용권을 확인하고 되찾는 데, 그리고 판매 현황을 아는 데만 씁니다. 이용권을 확인하는 데 필요하므로 '사용 통계 보내기'를 꺼도 보냅니다.

## 알림

알림은 Google의 Firebase Cloud Messaging과 Apple의 알림 서비스를 거쳐 휴대폰에 옵니다. 알림의 글에는 보낸 사람의 이름이 들어갈 수 있고, 무엇이 왔는지와 편지의 내용은 넣지 않습니다. 설정에서 '알림에 이름 숨기기'를 켜면 이름도 빼고 보냅니다. 이달의 우표 소식 같은 광고성 알림은 따로 동의한 사람에게만 보내고, 설정에서 언제든 끌 수 있습니다.

## 정보를 맡기는 곳과 국외 이전

개발자는 아래 회사에 정보 처리를 맡깁니다. 정보는 앱이나 웹페이지를 쓸 때 암호화된 인터넷 연결로 보냅니다. 이 밖의 곳에는 법에 따른 요청이 있을 때가 아니면 정보를 제공하지 않습니다.

| 받는 곳(연락처) | 나라 | 보내는 정보 | 쓰는 목적 | 보관 기간 |
|---|---|---|---|---|
| Google LLC (googlekrsupport@google.com)의 Google Cloud(서버와 데이터베이스) | 대한민국(서울). 서버의 접속 기록은 Google의 다른 나라 시설에 남을 수 있음 | 위의 '서버에 저장하는 것', 접속 기록 | 서비스 제공, 고장과 공격 막기 | 이 문서에 적은 기간 |
| Google LLC의 Firebase Authentication(로그인) | 미국 | 계정 번호, 계정을 만든 때와 로그인한 때, IP 주소, 앱과 운영체제의 종류 | 로그인과 부정한 사용 막기 | 탈퇴할 때까지. IP 주소는 몇 주. 지운 계정은 Google의 백업에서도 180일 안에 없어짐 |
| Google LLC의 Firebase Cloud Messaging, Apple Inc.의 알림 서비스 | 미국 | 알림을 보내는 기기 주소, 알림의 글 | 알림 | 전달할 때까지 |
| PostHog, Inc. (privacy@posthog.com) | 미국 | 위의 사용 통계 | 앱을 고치는 데 필요한 통계 | PostHog의 보관 기간(요금제에 따라 1년에서 최대 7년)이 지나면 삭제 |
| RevenueCat, Inc. (compliance@revenuecat.com) | 미국 | 위의 구매 정보 | 이용권 확인과 복원, 판매 현황 | 이용권을 제공하는 동안. 삭제를 요청하면 지체 없이 삭제 |

서버는 고장의 원인을 찾고 공격을 막으려고 요청마다 때, 요청한 주소, IP 주소, 앱이나 브라우저의 종류를 30일 동안 남깁니다. 지나친 요청을 막는 데 쓰는 횟수는 IP 주소를 되돌릴 수 없게 바꾼 값으로 세고 하루 남짓 뒤 지웁니다. 편지의 내용과 이름은 이 기록에 남기지 않습니다.

**원하지 않을 때:** 사용 통계는 앱의 설정에서 끌 수 있고, 알림은 휴대폰이나 앱의 설정에서 끌 수 있습니다. 나머지는 보낸 것을 전하고 이용권을 확인하는 데 꼭 필요해 따로 끌 수 없습니다. 원하지 않으면 설정의 '탈퇴하기'로 계정을 지워 주세요.

## 권한

권한은 모두 선택입니다. 허용하지 않아도 편지를 보내고 받을 수 있습니다.

- **카메라:** 보낼 사진을 찍을 때만 씁니다.
- **마이크:** 보낼 목소리를 담을 때만 씁니다.
- **사진에 추가:** 받은 사진이나 자랑할 그림과 영상을 사진 앱에 저장하기로 했을 때만 씁니다. 보낼 사진은 고른 것만 앱에 전해지며, 나머지 사진은 볼 수 없습니다.
- **알림:** 무언가 출발하거나 도착했을 때 알리는 데 씁니다.

위치와 연락처 권한은 묻지 않습니다. 권한은 휴대폰의 설정 앱에서 언제든 바꿀 수 있습니다.

## 휴대폰에 남는 것

초안, 마지막으로 본 목록(인터넷이 없을 때 보여 주려고), 설정, 홈 화면 위젯에 보여 줄 길과 이름은 휴대폰 안에 저장합니다. 로그아웃하거나 탈퇴하면 목록과 위젯에 쓰던 것을 지우고, 탈퇴하면 초안도 지웁니다. 자랑하기의 그림과 영상은 휴대폰 안에서 만들며 서버에 올리지 않고, 직접 공유한 곳으로만 갑니다. 거기에는 누가 무엇을 보냈는지 나오지 않습니다.

## 보관과 삭제

- **보낸 것과 받은 것:** 보낸 사람과 받은 사람이 모두 지울 때까지 남습니다. 한쪽이 지우면 그 사람에게만 보이지 않습니다. 휴지통에 버린 것은 30일 뒤 지운 것이 됩니다. 아무도 받지 않은 링크는 도착하고 30일 뒤 보낸 사람에게 돌아옵니다.
- **탈퇴:** 앱의 **설정 > 탈퇴하기**를 누르면 바로 지우기 시작합니다. 계정과 이름, 주소록, 받은 것, 앞마당과 우표, 가는 중이던 것, 모으고 있던 함께 보내기와 내 우체통이 지워집니다. 이미 도착한 것은 봉투의 이름과 함께 받은 사람의 편지함에 남습니다. 남은 것도 지우고 싶으면 탈퇴하기 전에 아래 이메일로 알려 주세요.
- **앱을 쓸 수 없을 때:** 아래 이메일로 요청해도 지웁니다. 본인의 계정인지 확인하기 위해 앱에 적은 이름 등을 여쭐 수 있습니다.
- **백업:** 고장에 대비해 날마다 만드는 백업에는 지운 뒤에도 7일 동안 남았다가 없어집니다.
- **구독:** 탈퇴하거나 앱을 지워도 저절로 해지되지 않습니다. 휴대폰의 설정에서 따로 해지해 주세요.

지울 때는 되살릴 수 없게 데이터베이스에서 삭제합니다.

## 이용자의 권리

내 정보를 보거나, 고치거나, 지우거나, 처리를 멈추거나, 동의를 거두어 달라고 언제든 요청할 수 있습니다. 요청해도 불이익은 없습니다.

- 이름과 집, 알림, 받은 것은 앱에서 바로 보고 고치고 지울 수 있습니다.
- **사용 통계**는 앱의 설정에서 바로 끌 수 있습니다. 이름이나 계정과 이어져 있지 않아, 이미 보낸 통계 가운데 어느 것이 누구의 것인지는 개발자도 알 수 없습니다.
- **구매 기록**은 아래 이메일로 App Store 영수증의 주문 번호를 알려 주시면 RevenueCat에 있는 것을 찾아 보여 드리거나 지웁니다. 지우면 '구매 복원'을 눌러 이용권을 다시 확인해야 할 수 있습니다. Apple이 가진 결제 기록은 Apple에 요청해 주세요.
- 앱으로 하기 어려운 것은 아래 이메일로 알려 주세요.

대한민국에서는 개인정보침해 신고센터(privacy.kisa.or.kr, 국번 없이 118)나 개인정보 분쟁조정위원회(kopico.go.kr, 1833-6972)에 도움을 받을 수 있습니다.

유럽경제지역·영국·스위스에서 정보를 처리하는 근거는, 보낸 것을 전하고 이용권을 확인하는 데 필요한 정보는 계약의 이행, 사용 통계와 광고성 알림은 동의, 접속 기록과 신고, 괴롭힘을 막는 데 쓰는 정보는 이용자와 서버를 안전하게 지킬 정당한 이익입니다. 이곳에서 다른 나라로 보내는 정보에는 각 회사가 제공하는 표준계약조항(SCC) 같은 보호 장치가 적용됩니다. 사는 곳의 감독 기관에 민원을 낼 수도 있습니다.

## 안전하게 지키는 방법

서버와 주고받는 것은 모두 암호화합니다. 편지의 글과 사진, 목소리는 따로 한 번 더 암호화해 저장하고, 그 열쇠는 데이터베이스와 다른 곳에서 관리합니다. 데이터베이스는 앱이 직접 읽을 수 없고, 서버가 로그인을 확인한 뒤 그 사람에게 보여 줄 것만 돌려줍니다. 도착하기 전에는 받는 사람의 앱에도 내용을 보내지 않습니다. 서버는 권한이 있는 개발자만 관리합니다.

## 아동

이 앱은 만 14세부터 쓸 수 있습니다. 사는 나라의 법이 더 높은 나이를 정했으면 그 나이부터입니다. 개발자는 그보다 어린 아동의 개인정보를 의도적으로 모으지 않습니다. 아동의 정보가 모였다고 생각되면 알려 주세요. 바로 지우겠습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다. 모으는 정보나 쓰는 목적이 크게 바뀌면 앱에서 먼저 알리고, 필요하면 다시 동의를 받습니다.

## 개인정보 보호책임자와 문의

Yunhyung Nam · 123imyhnam123@gmail.com

---

# Go Letter Go Privacy Policy

Effective date: December 28, 2026

Go Letter Go (편지가 간다 in Korea, 手紙がゆく in Japan) is an app made by Yunhyung Nam ("the developer"). You hand a letter, a photo, your voice or a little gift to a courier, and both of you can watch it travel. This policy explains what happens to your information when you use the app and its web pages.

**In short: only what is needed to deliver what you send is kept, on a server in Seoul, and the words, photos and voice recordings you send are stored encrypted. The app does not collect your email address, phone number, location or contacts. It sends anonymous usage statistics, which help improve it (you can turn them off in the app's settings, and in Europe they are sent only if you turn them on), and the purchase information needed to check your pass. There are no ads and no tracking, and your information is not sold. You can delete your account in Settings at any time.**

## What is kept on the server

| Information | What it is for | Who else can see it | When it is deleted |
|---|---|---|---|
| Sign-in check value (the unique number Apple or Google gives, changed in a way that cannot be reversed) | recognizing that it is you | no one | when you delete your account |
| Apple sign-in token (encrypted) | ending the link with Apple when you delete your account | no one | when you delete your account |
| Your name (as you type it; it need not be your real name) and the house you chose | envelopes, contacts and the end of the road | connected friends and the people you send to; your name is also shown to anyone who opens a link you sent | when you delete your account; the name on envelopes already delivered stays with the recipient |
| What you send: letters, short notes, questions and answers, photos, voice recordings (all encrypted) | delivery | the recipient | see "Keeping and deleting information" |
| Names on the envelope, paper, handwriting and stamp, when it was sent, arrived and was opened, the courier, the road that was drawn, snacks given on the way | delivery, lists, and showing the journey | the sender and the recipient; the sender is not told when it was opened | together with what was sent |
| Names and lines written for a group letter (the words are encrypted) | gathering them and delivering them all at once | names: everyone invited; words: the person who set it up and the recipient | what was gathered: 30 days after it arrives; what was delivered: together with what was sent |
| Names and words left in a mailbox (the words are encrypted) | delivering them all at once on the chosen day | only the owner of the mailbox; the words only from opening day | same as above |
| Contacts (connected friends and the nicknames you give them) and people you blocked | who can send to whom | friends see only that you are connected; nicknames and blocks are not shown | when you disconnect or delete your account |
| Your yard, the gifts and stamps you received | decorating | connected friends can see your yard | when you delete your account |
| Device address for notifications (push token), system and app version, language, time zone, when you last opened the app | notifications, holding them back at night, dates and language | no one | when you sign out or delete your account; devices not used for a long time are removed automatically |
| The kind of pass you have and when it ends | checking your pass | no one | when you delete your account |
| When you agreed to the terms, notification settings, how many you sent today and this month | recording consent, preventing excessive sending, and counting what you can send for free | no one | when you delete your account |

- When you sign in with Apple or Google, your email address and profile picture are not stored. The name they provide is only used to fill in the name field, and you can change it.
- Where and when a photo was taken and the camera model are removed twice, on your phone and on the server, before the photo is stored.
- The roads and places your courier passes are made up by the app. It does not ask where you live, does not read your phone's location and does not guess it from your IP address.
- Drafts you have not posted, with their photos and voice recordings, stay on your phone. If posting was started but not finished, any photo or recording that reached the server is deleted after a day.

**Who can read it?** The words, photos and voice recordings you send are stored encrypted, so they cannot be read by opening the database. To show them to the recipient, though, the server has to be able to decrypt them, which means the developer, who runs the server, could in principle do so. The developer looks only at what a user has reported or what the law requires, and each time a report is opened, a record is kept of who opened it and when.

## Links and web pages

People without the app can open a link to watch something on its way or to write a few words. Anyone who has a link can open it, so please send it only to the person it is meant for.

- **Links to something you sent** show the sender's name, the courier, the scenery it is passing and when it will arrive. They do not show what is inside, and only the first person to claim it in the app can open it.
- **Group letters and mailboxes** let people write a name and a few words without signing in. To count how many each person has written, and to keep out people who were blocked for bullying, these are used:
  - A cookie (`__session`): a random value set only when something is submitted on the web. It expires after a year. The app uses a random value that differs for each install instead. You can block or delete cookies in your browser and still watch the journey.
  - IP address: used only for words left in a mailbox. It is not stored as it is, but changed into a value that cannot be reversed and is different for each mailbox owner. If the owner blocks that person, the value made from the IP address is kept for one day and the one made from the browser or account for one year, and then deleted.
- To have something you wrote without the app deleted, ask the person who sent you the link, or email the address below.

## Reports and restrictions

- If you report something or someone, the developer sees who reported, who was reported, the reason and any note, and what was reported. A reported item is kept until the report is closed, even if both sides delete it.
- Report records are deleted one year after the report is closed. They are used to see whether the same thing keeps happening and to answer questions about the action taken.
- If someone deletes their account while it is restricted, only the sign-in check value and the end date of the restriction are kept, so that signing up again does not lift it. They are deleted when the restriction ends, or after one year at the latest.

## Usage statistics

To learn which features are used and improve the app, it sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (such as how far you got in signing up, the kind of thing you sent and its number of pages, the courier and decorations you chose, the name of the road, giving a snack, how many you can still send for free this month, viewing the pass screen and starting, completing, canceling, failing or restoring a purchase, and the fact that you reported or blocked someone); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: names, the words of letters and notes, photos, voice recordings, who you sent something to, your account number, and the advertising identifier (IDFA).
- The app is set not to work out your region from your IP address. As with any internet connection, PostHog still receives the IP address you connect from.
- The server also counts things such as how many items arrived and how often a journey was watched on the web. Each count uses a new random value, so it cannot be linked to anyone.

**How to turn it off:** turn off "Send usage statistics" in the app's settings, and the app sends nothing more from then on. Every feature keeps working.

**European Economic Area (EEA), United Kingdom and Switzerland:** if your phone's region is set to one of these, "Send usage statistics" is off from the start. Statistics are sent only if you turn it on yourself, and you can turn it off again at any time.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Purchases

Payments for passes (yearly and monthly subscriptions, and lifetime) are handled by Apple (App Store). Payment details such as card numbers are never passed to the app.

To check whether you have a pass, the app and the server use RevenueCat (RevenueCat, Inc., United States).

- What RevenueCat receives: your App Store purchase history for this app (the pass you chose, price and currency, when it was bought and when it ends, and whether it was renewed, canceled or refunded), a random number the server creates to check your pass, device model, operating system version, app version, language and store country, and the IP address you connect from.
- What is never sent: names, what you send or receive, your contacts, your account number, and the identifier used for usage statistics.

This information is used only to check and restore your pass and to understand sales. Because it is needed to check your pass, it is sent even if you turn off "Send usage statistics".

## Notifications

Notifications reach your phone through Google's Firebase Cloud Messaging and Apple's notification service. Their text may include the sender's name, but never what was sent or what it says. If you turn on "Hide names in notifications" in Settings, names are left out too. Promotional notifications, such as the stamp of the month, are sent only to people who agreed to them, and you can turn them off in Settings at any time.

## Who processes the information, and where

The developer uses the companies below to process information. It is sent over an encrypted internet connection when you use the app or the web pages. It is not given to anyone else unless the law requires it.

| Company (contact) | Country | What is sent | Purpose | How long it is kept |
|---|---|---|---|---|
| Google Cloud, Google LLC (googlekrsupport@google.com) (server and database) | South Korea (Seoul). The server's connection records may be kept at Google facilities in other countries | what is listed under "What is kept on the server", and connection records | running the service, preventing failures and attacks | the periods given in this policy |
| Firebase Authentication, Google LLC (sign-in) | United States | account number, when the account was made and signed in, IP address, app and system type | sign-in and preventing abuse | until you delete your account; IP addresses for a few weeks; deleted accounts are gone from Google's backups within 180 days |
| Firebase Cloud Messaging, Google LLC, and Apple Inc.'s notification service | United States | device address for notifications, the text of the notification | notifications | until delivered |
| PostHog, Inc. (privacy@posthog.com) | United States | the usage statistics above | statistics for improving the app | deleted after PostHog's retention period (one to seven years, depending on the plan) |
| RevenueCat, Inc. (compliance@revenuecat.com) | United States | the purchase information above | checking and restoring passes, understanding sales | while passes are offered; deleted without delay on request |

To find the cause of failures and stop attacks, the server keeps the time, the address requested, the IP address and the app or browser type of each request for 30 days. Counts used to stop excessive requests are kept under a value made from the IP address that cannot be reversed, and are deleted after about a day. What you write and names are never put in these records.

**If you do not want this:** you can turn off usage statistics in the app's settings, and notifications in the app or in your phone's settings. The rest is necessary to deliver what you send and to check your pass, so it cannot be turned off separately. If you do not want it, delete your account in Settings.

## Permissions

Every permission is optional. You can send and receive letters without any of them.

- **Camera:** only to take a photo you want to send.
- **Microphone:** only to record your voice to send.
- **Adding to Photos:** only when you choose to save a photo you received, or a picture or video to show off. For photos you send, the app receives only the ones you pick and cannot see the rest.
- **Notifications:** to tell you when something sets off or arrives.

The app never asks for your location or contacts. You can change permissions at any time in your phone's Settings app.

## What stays on your phone

Drafts, the last lists you viewed (to show them without an internet connection), settings, and the journeys and names shown in the Home Screen widget are stored on your phone. When you sign out or delete your account, the lists and widget data are removed, and deleting your account also removes your drafts. Pictures and videos made with "Show it off" are created on your phone, are not uploaded to the server, and go only where you share them. They do not show who sent what.

## Keeping and deleting information

- **What you send and receive** is kept until both the sender and the recipient delete it. If one side deletes it, it disappears only for that person. Anything in the trash counts as deleted after 30 days. A link that nobody claims goes back to the sender 30 days after it arrives.
- **Deleting your account:** tap **Settings > Delete account** in the app and deletion starts right away. Your account and name, contacts, what you received, your yard and stamps, anything on its way, and any group letter or mailbox still collecting are deleted. What has already arrived stays in the recipient's mailbox with the name on the envelope. If you want that deleted too, email the address below before you delete your account.
- **If you cannot use the app:** you can also ask by email. You may be asked for details such as the name you use in the app, to confirm that the account is yours.
- **Backups:** daily backups, made in case of failure, keep deleted data for seven more days before it is gone.
- **Subscriptions** are not canceled when you delete your account or the app. Please cancel in your phone's settings.

Deleted information is erased from the database and cannot be restored.

## Your rights

You can ask at any time to see, correct or delete your information, to stop its use, or to withdraw your consent. Asking never puts you at a disadvantage.

- You can see, change and delete your name and house, notifications and what you received in the app yourself.
- **Usage statistics** can be turned off in the app's settings at any time. They are not linked to a name or account, so even the developer cannot tell which of the statistics already sent are yours.
- **Purchase records:** email the order number from your App Store receipt to the address below, and what RevenueCat has will be shown to you or deleted. After deletion you may need to tap "Restore purchases" to have your pass checked again. For payment records held by Apple, please ask Apple.
- For anything you cannot do in the app, email the address below.

In the European Economic Area, the United Kingdom and Switzerland, the legal basis is performance of a contract for what is needed to deliver what you send and to check your pass, consent for usage statistics and promotional notifications, and the legitimate interest of keeping users and the server safe for connection records, reports and the measures against bullying. Safeguards such as the standard contractual clauses (SCCs) offered by each company apply to information sent from there to other countries. You can also complain to your local data protection authority.

The developer does not sell personal information or share it for targeted advertising.

## Keeping it safe

Everything sent to and from the server is encrypted. Words, photos and voice recordings are encrypted once more before they are stored, and the key is managed separately from the database. The app cannot read the database directly: the server checks the sign-in and returns only what that person may see. Until something arrives, its contents are not sent even to the recipient's app. Only the developer manages the server.

## Children

The app is for people aged 14 and over, or older if the law where you live says so. The developer does not knowingly collect personal information from anyone younger. If you believe a child's information was collected, please get in touch and it will be deleted right away.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date. If the information collected or the reasons for using it change significantly, you will be told in the app first and asked to agree again where needed.

## Contact

Yunhyung Nam · 123imyhnam123@gmail.com
