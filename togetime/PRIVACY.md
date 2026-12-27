# Togetime 개인정보 처리방침

시행일: 2026년 12월 27일

Togetime 앱은 Yunhyung Nam(이하 '개발자')이 만든 앱으로, 연결한 친구와 함께 보낸 시간을 자동으로 기록합니다. 이 문서는 앱과 초대 웹페이지를 쓸 때 정보가 어떻게 다뤄지는지 설명합니다. 아래 '위치정보'는 개인위치정보 처리방침을 겸합니다.

**요약: 함께한 시간을 계산하는 데 필요한 정보만 서울에 있는 서버에 둡니다. 위치는 암호화해 보내고 저장하며 72시간 안에 지우고, 친구를 포함한 누구에게도 보여 주지 않습니다. 친구에게는 함께한 시각과 시간만 보입니다. 앱은 이메일, 전화번호, 연락처를 저장하지 않습니다. 앱을 고치는 데 쓰는 익명 사용 통계(앱에서 끌 수 있고, 유럽에서는 켠 경우에만 보냅니다)와, 구독을 확인하는 데 필요한 구매 정보를 보냅니다. 광고도, 추적도, 정보 판매도 없습니다. 앱에서 언제든 탈퇴하고 지울 수 있습니다.**

## 위치정보

함께한 시간을 기록하려면 두 사람이 가까이 있었는지 알아야 합니다. 그래서 위치를 씁니다.

- **모으는 것:** 휴대폰의 위치(GPS, Wi-Fi, 기지국으로 잰 좌표와 정확도, 잰 때), 움직이는 빠르기, 한곳에 머문 구간, 움직임 상태(멈춤, 걷기, 뛰기, 자전거, 차로 이동), 가까이 있는 친구 휴대폰의 블루투스 신호. 움직임 상태와 블루투스는 그 권한을 허용한 휴대폰에서만 모읍니다.
- **모으는 때:** 위치 이용에 동의하고 감지를 켠 휴대폰에서, 감지를 켠 친구와 연결되어 있는 동안에만 모읍니다. 이때는 앱을 닫아 두어도 모읍니다.
- **쓰는 곳:** 연결한 친구와 함께 있었는지와 그 시간을 계산하는 데에만 씁니다. 광고나 다른 목적에는 쓰지 않습니다.
- **보는 사람:** 위치(좌표, 장소, 지금 있는 곳)는 친구를 포함한 누구에게도 보여 주거나 제공하지 않습니다. 연결한 친구에게는 함께한 시각과 시간만 알리며, 알린 사실은 앱의 알림에서 볼 수 있습니다.
- **지우는 때:** 원본 위치와 움직임 상태, 블루투스 신호는 모은 지 72시간 안에 자동으로 지웁니다. 동의를 거두거나 탈퇴하면 남아 있는 것도 바로 지웁니다. 위치를 담은 데이터베이스는 백업하지 않습니다. 계산한 결과인 만남 기록에는 좌표와 장소가 들어 있지 않습니다.
- **확인자료:** '위치정보의 보호 및 이용 등에 관한 법률' 제16조 제2항에 따라, 위치정보를 모으고 쓰고 알린 사실을 확인하는 자료(때와 방법. 좌표는 없음)를 자동으로 기록해 1년 동안 보관합니다.
- **멈추는 방법:** 앱의 **마이 > 감지**를 끄면 그때부터 위치를 모으지 않습니다. 친구마다 끌 수도 있습니다.
- 만 14세부터 쓸 수 있으므로, 8세 이하 아동 등의 보호의무자가 대신 동의하는 서비스는 제공하지 않습니다.

**누가 풀어 볼 수 있나요?** 위치는 암호화해 저장하므로 데이터베이스를 열어도 보이지 않습니다. 다만 두 사람이 함께 있었는지 계산하려면 서버가 풀 수 있어야 하므로, 서버를 관리하는 개발자는 원칙적으로 풀 수 있습니다. 개발자는 이용자의 위치를 들여다보지 않으며, 법에 따라 요청받은 때에만 예외로 합니다.

## 서버에 저장하는 것

| 정보 | 쓰는 곳 | 다른 사람에게 보이는지 | 지우는 때 |
|---|---|---|---|
| 로그인 확인 값(Apple이나 Google이 준 고유 번호를 되돌릴 수 없게 바꾼 것) | 같은 사람인지 확인 | 보이지 않음 | 탈퇴하면 |
| 닉네임, 고른 캐릭터 | 친구에게 나를 보여 주기, 닉네임으로 친구 찾기 | 연결한 친구, 친구 요청을 받은 사람, 닉네임을 정확히 적어 찾은 이용자. 닉네임은 초대 링크를 연 사람에게도 | 탈퇴하면. 쓰던 닉네임은 14일 동안 아무도 쓸 수 없게 막아 둔 뒤 지움 |
| 태어난 해(적지 않아도 됨), 성별(밝히지 않아도 됨) | 이용자에 맞게 앱을 고치기 | 보이지 않음 | 탈퇴하면. 태어난 해는 언제든 지울 수 있음 |
| 친구 연결, 친구 요청과 초대, 차단한 사람 | 누구와 함께한 시간을 기록할지 정하기 | 연결한 친구에게는 연결된 것만. 차단은 보이지 않음 | 탈퇴하면. 초대 링크는 7일 뒤 쓸 수 없게 되고 30일 뒤 지움 |
| 친구에게 붙인 별명, 친구에게 골라 준 캐릭터, 관계의 이름과 색 | 내 화면에서 친구를 알아보고 나누어 보기 | 보이지 않음 | 지우거나 탈퇴하면 |
| 만남 기록: 함께 있기 시작한 때와 끝난 때, 함께한 시간, 그렇게 판단한 근거(두 휴대폰 사이의 거리, 블루투스 신호의 횟수 같은 숫자. 좌표와 장소는 없음) | 기록과 통계 | 함께한 그 친구에게 때와 시간만 | 탈퇴하면. 친구의 화면에서도 사라짐 |
| 위치, 움직임 상태, 블루투스 신호(암호화) | 위의 '위치정보' | 누구에게도 보이지 않음 | 모은 지 72시간 안에 |
| 감지를 켜고 끈 기록 | 기록하지 않아야 할 때를 지키기 | 감지를 껐거나 감지가 되지 않으면 연결한 친구에게 그 사실만 | 1년 뒤, 또는 탈퇴하면 |
| 휴대폰의 기종, 운영체제와 앱 버전, 설치 번호, 알림을 받는 주소, 권한과 저전력 모드의 상태, 마지막으로 연결된 때 | 알림, 기록이 멈춘 까닭 알려 주기, 고장 찾기 | 보이지 않음 | 탈퇴하면 |
| 시간대, 알림과 기록 설정, 마지막으로 앱을 쓴 때 | 날짜와 알림을 시각에 맞추기 | 보이지 않음 | 탈퇴하면 |
| 앱의 알림에 쌓인 소식 | 지난 소식 보여 주기 | 보이지 않음 | 90일 뒤 |
| 구독의 종류와 상태(무료체험, 시작하고 끝나는 때, 갱신·해지·환불 여부), 구매를 확인하려고 만든 무작위 번호 | 구독 확인과 구매 복원 | 보이지 않음 | 탈퇴하면. 결제 기록은 아래 '보관과 삭제' |
| 약관과 위치 이용에 동의한 때 | 동의 확인 | 보이지 않음 | 탈퇴하면. 유료서비스 동의는 아래 '보관과 삭제' |
| 로그인한 때와 방법, 설치 번호, IP 주소 | 남이 계정을 쓰는 일 막기 | 보이지 않음 | 3개월 뒤 |

- Apple이나 Google로 로그인할 때 이메일과 이름, 프로필 사진은 저장하지 않습니다.
- 휴대폰의 연락처는 읽지 않습니다. 친구는 초대 링크나 닉네임으로만 연결합니다.
- 친구 화면에 '지금 함께 있어요'가 보이는 사람은 지금 함께 있는 그 친구뿐입니다. 다른 친구에게는 내가 누구와 있는지 보이지 않습니다.

## 초대 링크와 웹페이지

초대 링크는 그것을 가진 사람이면 누구나 열 수 있고, 열면 보낸 사람의 닉네임이 보입니다. 연결하고 싶은 사람에게만 보내 주세요. 이 웹페이지는 쿠키를 쓰지 않습니다. 앱을 설치하러 갔다는 표시 하나를 브라우저 안에만 잠깐 남기며, 서버로 보내지 않습니다.

## 신고와 이용 제한

- 이용자를 신고하면 신고한 사람, 신고당한 사람, 까닭과 적은 글을 개발자가 봅니다. 신고당한 사람에게는 알리지 않습니다.
- 신고와 이용 제한 기록은 처리한 날부터 1년 뒤에 지웁니다. 같은 일이 되풀이되는지 보고, 조치에 대한 문의에 답하는 데 씁니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(가입과 사용 안내를 어디까지 봤는지, 고른 로그인 방법, 결제 화면을 본 것과 고른 요금제, 구매의 시작·완료·취소·실패·복원, 초대 링크를 보내거나 친구와 연결된 것, 의견 보내기나 탈퇴를 누른 것 같은 것), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 위치, 닉네임, 누구와 언제 얼마나 함께 있었는지, 계정 번호, 광고 식별자(IDFA)
- IP 주소로 지역을 알아내지 않도록 설정했습니다. 다만 인터넷 연결의 특성상 PostHog가 접속할 때의 IP 주소를 받습니다.

**끄는 방법:** 앱의 **마이**에서 '앱 이용 분석 보내기'를 끄면 그때부터 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

**유럽경제지역(EEA), 영국, 스위스:** 휴대폰의 지역이 이곳이면 '앱 이용 분석 보내기'가 처음부터 꺼져 있습니다. 직접 켠 경우에만 보내며, 언제든 다시 끌 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 구매

구독(연간, 6개월, 월간)의 결제는 Apple(App Store)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

구독 중인지 확인하기 위해 앱과 서버는 RevenueCat(RevenueCat, Inc., 미국)을 씁니다.

- RevenueCat이 받는 것: App Store의 구매 기록(고른 요금제, 가격과 통화, 시작한 때와 끝나는 때, 무료체험·갱신·해지·환불 여부), 구독을 확인하려고 서버가 만든 무작위 번호, 기기 종류·운영체제 버전·앱 버전·언어·스토어 국가, 접속할 때의 IP 주소
- 보내지 않는 것: 닉네임, 로그인 정보, 위치, 친구와 만남 기록, 사용 통계에 쓰는 식별자

이 정보는 구독을 확인하고 되찾는 데, 그리고 판매 현황을 아는 데만 씁니다. 구독을 확인하는 데 필요하므로 '앱 이용 분석 보내기'를 꺼도 보냅니다.

## 알림

알림은 Google의 Firebase Cloud Messaging과 Apple의 알림 서비스를 거쳐 휴대폰에 옵니다. 알림에는 친구의 이름과 함께한 시간이 나올 수 있고, 위치와 장소는 넣지 않습니다. 잠금 화면에 보이는 것이 걱정되면 휴대폰의 설정에서 이 앱의 알림 미리보기를 끌 수 있습니다. 광고성 알림은 따로 동의한 사람에게만 보내며, 동의는 언제든 아래 이메일로 거둘 수 있습니다.

## 정보를 맡기는 곳과 국외 이전

개발자는 아래 회사에 정보 처리를 맡깁니다. 정보는 앱이나 웹페이지를 쓸 때 암호화된 인터넷 연결로 보냅니다. 이 밖의 곳에는 법에 따른 요청이 있을 때가 아니면 정보를 제공하지 않습니다.

| 받는 곳(연락처) | 나라 | 보내는 정보 | 쓰는 목적 | 보관 기간 |
|---|---|---|---|---|
| Google LLC (googlekrsupport@google.com)의 Google Cloud(서버와 데이터베이스) | 대한민국(서울). 서버의 접속 기록은 Google의 다른 나라 시설에 남을 수 있음 | 위의 '위치정보'와 '서버에 저장하는 것', 접속 기록 | 서비스 제공, 고장과 공격 막기 | 이 문서에 적은 기간 |
| Google LLC의 Firebase Authentication(로그인) | 미국 | 계정 번호, 계정을 만든 때와 로그인한 때, IP 주소, 앱과 운영체제의 종류 | 로그인과 부정한 사용 막기 | 탈퇴할 때까지. IP 주소는 몇 주. 지운 계정은 Google의 백업에서도 180일 안에 없어짐 |
| Google LLC의 Firebase Cloud Messaging, Apple Inc.의 알림 서비스 | 미국 | 알림을 보내는 기기 주소, 알림의 글 | 알림 | 전달할 때까지 |
| PostHog, Inc. (privacy@posthog.com) | 미국 | 위의 사용 통계 | 앱을 고치는 데 필요한 통계 | PostHog의 보관 기간(요금제에 따라 1년에서 최대 7년)이 지나면 삭제 |
| RevenueCat, Inc. (compliance@revenuecat.com) | 미국 | 위의 구매 정보 | 구독 확인과 구매 복원, 판매 현황 | 구독을 제공하는 동안. 삭제를 요청하면 지체 없이 삭제 |

위치는 서울에 있는 서버에만 두며, 거기서 다른 나라로 보내지 않습니다.

서버는 고장의 원인을 찾고 공격을 막으려고 요청마다 때, 요청한 주소, IP 주소, 앱이나 브라우저의 종류를 길어도 30일 동안 남깁니다. 지나친 요청을 막는 데 쓰는 횟수는 IP 주소를 되돌릴 수 없게 바꾼 값으로 세고 하루 남짓 뒤 지웁니다. 위치 좌표와 닉네임은 이 기록에 남기지 않습니다.

**원하지 않을 때:** 사용 통계는 앱의 마이에서 끌 수 있고, 알림은 휴대폰의 설정에서 끌 수 있습니다. 나머지는 함께한 시간을 기록하고 구독을 확인하는 데 꼭 필요해 따로 끌 수 없습니다. 원하지 않으면 마이의 '회원탈퇴'로 계정을 지워 주세요.

## 권한

- **위치:** 함께한 시간을 자동으로 기록하는 데 씁니다. 앱을 닫아 두어도 기록하려면 '항상'과 '정확한 위치'를 허용해야 합니다. 허용하지 않아도 앱을 열 수 있지만 시간은 기록되지 않습니다.
- **동작 및 피트니스(선택):** 움직이는 중인지 알아내 배터리를 아끼고 잘못된 기록을 줄이는 데 씁니다. 걸음 수나 건강 기록은 읽지 않습니다.
- **블루투스(선택):** 가까이 있는 친구의 휴대폰을 알아보아 기록을 더 정확하게 합니다.
- **알림(선택):** 친구와 함께 있을 때와 기록이 남았을 때 알리는 데 씁니다.

연락처와 사진, 카메라, 마이크 권한은 묻지 않습니다. 권한은 휴대폰의 설정 앱에서 언제든 바꿀 수 있습니다.

## 휴대폰에 남는 것

아직 서버로 보내지 못한 위치 기록은 앱만 읽을 수 있는 곳에 암호화해 두었다가 인터넷에 연결되면 보내고, 48시간이 지나면 버립니다. iCloud 백업에는 넣지 않습니다. 앱 설정과 로그인 상태도 휴대폰에 저장합니다. 로그아웃하거나 탈퇴하면 위치 기록과 로그인 상태를 지웁니다.

## 보관과 삭제

- **계정과 만남 기록:** 탈퇴할 때까지 보관합니다. 구독이 끝나도 지우지 않으며, 다시 구독하면 이어서 볼 수 있습니다. 닉네임을 정하지 않은 채 가입을 마치지 않은 계정은 90일 뒤에 지웁니다.
- **연결 해제와 차단:** 연결을 해제하거나 차단하면 서로의 목록에서 사라지고 더 기록하지 않습니다. 그때까지의 만남 기록은 두 사람 가운데 한 명이 탈퇴할 때까지 서버에 남습니다. 먼저 지우고 싶으면 아래 이메일로 알려 주세요.
- **탈퇴:** 앱의 **마이 > 회원탈퇴**를 누르면 계정을 바로 쓸 수 없게 되고 지우기 시작합니다. 구독하지 않아 결제 화면이 먼저 보이면, 화면 위의 계정 아이콘에서 탈퇴할 수 있습니다. 계정과 프로필, 친구 연결과 별명, 만남 기록과 통계, 위치와 그 암호화 열쇠, 휴대폰과 알림 정보가 지워집니다.
- **앱을 쓸 수 없을 때:** 아래 이메일로 요청하면 본인의 계정인지 확인한 뒤 10일 안에 지웁니다. 확인하기 위해 닉네임과 로그인 방법을 여쭐 수 있습니다.
- **구독:** 탈퇴하거나 앱을 지워도 저절로 해지되지 않습니다. 휴대폰의 설정에서 따로 해지해 주세요.
- **백업:** 고장에 대비해 날마다 만드는 백업에는 지운 뒤에도 7일, 아래 표의 기록은 길어도 14일 동안 남았다가 없어집니다.

탈퇴한 뒤에도 아래 기록은 프로필과 떼어 따로 보관하고, 기간이 지나면 지웁니다.

| 기록 | 기간 | 까닭 |
|---|---|---|
| 위치정보를 모으고 쓰고 알린 사실의 확인자료(좌표 없음) | 1년 | 위치정보의 보호 및 이용 등에 관한 법률 |
| 계약과 결제 기록(구독 결제와 환불, 유료서비스 이용 동의) | 5년 | 전자상거래 등에서의 소비자보호에 관한 법률 |
| 소비자 불만과 분쟁을 처리한 기록(문의 메일 포함) | 3년 | 전자상거래 등에서의 소비자보호에 관한 법률 |
| 로그인 기록(때와 방법, 설치 번호, IP 주소) | 3개월 | 통신비밀보호법 |
| 신고와 이용 제한 기록 | 처리한 뒤 1년 | 되풀이되는 괴롭힘 막기 |
| 탈퇴를 처리한 기록(날짜와 단계) | 1년 | 빠짐없이 지웠는지 확인 |
| 쓰던 닉네임 | 14일 | 다른 사람이 바로 가져가 사칭하는 일 막기 |

지울 때는 되살릴 수 없게 데이터베이스에서 삭제합니다.

## 이용자의 권리

내 정보를 보거나, 고치거나, 지우거나, 처리를 멈추거나, 동의를 거두어 달라고 언제든 요청할 수 있습니다. 요청해도 불이익은 없습니다.

- 프로필과 친구, 별명과 관계는 앱에서 바로 보고 고칠 수 있고, 만남 기록은 앱에서 볼 수 있습니다.
- **위치 이용에 대한 동의**를 거두고 싶거나 위치정보 확인자료를 보고 싶으면 아래 이메일로 알려 주세요. 동의를 거두면 남아 있는 원본 위치를 바로 지우고, 그때부터 함께한 시간을 기록하지 않습니다.
- **사용 통계**는 앱의 마이에서 바로 끌 수 있습니다. 이름이나 계정과 이어져 있지 않아, 이미 보낸 통계 가운데 어느 것이 누구의 것인지는 개발자도 알 수 없습니다.
- **구매 기록**은 아래 이메일로 App Store 영수증의 주문 번호를 알려 주시면 RevenueCat에 있는 것을 찾아 보여 드리거나 지웁니다. 지우면 '구매 복원'을 눌러 구독을 다시 확인해야 할 수 있습니다. Apple이 가진 결제 기록은 Apple에 요청해 주세요.
- 앱으로 하기 어려운 것은 아래 이메일로 알려 주세요.

대한민국에서는 개인정보침해 신고센터(privacy.kisa.or.kr, 국번 없이 118)나 개인정보 분쟁조정위원회(kopico.go.kr, 1833-6972)에 도움을 받을 수 있습니다.

유럽경제지역·영국·스위스에서 정보를 처리하는 근거는, 친구와 연결해 기록을 보여 주고 구독을 확인하는 데 필요한 정보는 계약의 이행, 위치와 태어난 해·성별, 사용 통계, 광고성 알림은 동의, 접속 기록과 신고는 이용자와 서버를 안전하게 지킬 정당한 이익입니다. 이곳에서 다른 나라로 보내는 정보에는 각 회사가 제공하는 표준계약조항(SCC) 같은 보호 장치가 적용됩니다. 사는 곳의 감독 기관에 민원을 낼 수도 있습니다.

## 안전하게 지키는 방법

서버와 주고받는 것은 모두 암호화합니다. 위치는 휴대폰에서 한 번 더 암호화해 보내고 암호화한 채 저장하며, 그 열쇠는 데이터베이스와 다른 곳에서 관리합니다. 위치는 다른 정보와 떼어 따로 둔 데이터베이스에 저장합니다. 데이터베이스는 앱이 직접 읽을 수 없고, 서버가 로그인을 확인한 뒤 그 사람에게 보여 줄 것만 돌려줍니다. 서버는 권한이 있는 개발자만 관리합니다.

## 아동

이 앱은 만 14세부터 쓸 수 있습니다. 사는 나라의 법이 더 높은 나이를 정했으면 그 나이부터입니다. 개발자는 그보다 어린 아동의 개인정보를 의도적으로 모으지 않습니다. 아동의 정보가 모였다고 생각되면 알려 주세요. 바로 지우겠습니다.

## 변경

이 방침을 바꾸면 시행일과 함께 이 페이지에 올리고, 시행 7일 전에 앱에서 알립니다. 모으는 정보나 쓰는 목적이 크게 바뀌면 필요한 경우 다시 동의를 받습니다.

## 책임자와 문의

개인정보 보호책임자 겸 위치정보관리책임자: Yunhyung Nam · 123imyhnam123@gmail.com

---

# Togetime Privacy Policy

Effective date: December 27, 2026

Togetime is an app made by Yunhyung Nam ("the developer"). It automatically records the time you spend with the friends you connect with. This policy explains what happens to your information when you use the app and its invite page. The section "Location" also serves as the location information policy required in South Korea.

**In short: only what is needed to work out your time together is kept, on a server in Seoul. Your location is sent and stored encrypted, deleted within 72 hours, and never shown to anyone, including your friends. Friends see only when and how long you were together. The app does not store your email address, phone number or contacts. It sends anonymous usage statistics, which help improve it (you can turn them off in the app, and in Europe they are sent only if you turn them on), and the purchase information needed to check your subscription. There are no ads and no tracking, and your information is not sold. You can delete your account in the app at any time.**

## Location

To record time together, the app has to know whether two people were near each other. That is what location is used for.

- **What is collected:** your phone's location (coordinates and accuracy from GPS, Wi-Fi and cell towers, and the time), speed, how long you stayed in one place, motion state (still, walking, running, cycling, in a vehicle), and Bluetooth signals from connected friends' phones nearby. Motion state and Bluetooth are collected only on phones where you allowed them.
- **When:** only on a phone where you agreed to the use of your location and turned detection on, and only while you are connected with a friend who also has detection on. During that time it is collected even when the app is closed.
- **What it is used for:** only to work out whether you were with a connected friend, and for how long. It is not used for ads or anything else.
- **Who can see it:** your location (coordinates, places, where you are now) is not shown or given to anyone, including friends. Connected friends are told only when and how long you were together, and you can see in the app's notifications when they were told.
- **When it is deleted:** raw location, motion state and Bluetooth signals are deleted automatically within 72 hours of being collected. If you withdraw your consent or delete your account, whatever is left is deleted right away. The database that holds location is not backed up. The result, your record of time together, contains no coordinates or places.
- **Proof of use:** as Article 16(2) of South Korea's Act on the Protection and Use of Location Information requires, records showing that location information was collected, used or provided (when and how, without coordinates) are made automatically and kept for one year.
- **How to stop it:** turn off **Me > Detection** in the app and your location is no longer collected. You can also turn it off for a single friend.
- The app is for people aged 14 and over, so it does not offer a service in which a guardian consents on behalf of a child aged 8 or under.

**Who could decrypt it?** Location is stored encrypted, so it cannot be read by opening the database. To work out whether two people were together, though, the server has to be able to decrypt it, which means the developer, who runs the server, could in principle do so. The developer does not look at anyone's location, except where the law requires it.

## What is kept on the server

| Information | What it is for | Who else can see it | When it is deleted |
|---|---|---|---|
| Sign-in check value (the unique number Apple or Google gives, changed in a way that cannot be reversed) | recognizing that it is you | no one | when you delete your account |
| Your nickname and the character you chose | showing you to friends, finding friends by nickname | connected friends, people you send a friend request to, and users who type your exact nickname; your nickname is also shown to anyone who opens your invite link | when you delete your account; the nickname is first held for 14 days so that no one can use it, then deleted |
| Birth year (optional) and gender (you can choose not to say) | improving the app for the people who use it | no one | when you delete your account; you can remove your birth year at any time |
| Friend connections, friend requests and invites, people you blocked | knowing whose time together to record | friends see only that you are connected; blocks are not shown | when you delete your account; invite links stop working after 7 days and are deleted after 30 |
| Custom names and characters you gave to friends, names and colors of relationships | recognizing and grouping friends on your own screen | no one | when you remove them or delete your account |
| Records of time together: when it started and ended, how long it was, and what the result was based on (numbers such as the distance between the two phones or how many Bluetooth signals were received; no coordinates or places) | records and stats | the friend you were with sees only the times and duration | when you delete your account; they also disappear from your friend's screen |
| Location, motion state and Bluetooth signals (encrypted) | see "Location" | no one | within 72 hours of being collected |
| When detection was turned on and off | not recording when you don't want it to | if detection is off or not working, connected friends see only that fact | after one year, or when you delete your account |
| Phone model, system and app version, install number, address for notifications, the state of permissions and Low Power Mode, when it last connected | notifications, telling you why recording stopped, finding faults | no one | when you delete your account |
| Time zone, notification and recording settings, when you last used the app | getting dates and notification times right | no one | when you delete your account |
| News listed in the app's notifications | showing you past news | no one | after 90 days |
| Your subscription plan and status (free trial, start and end, whether it was renewed, canceled or refunded) and a random number made to check purchases | checking your subscription and restoring purchases | no one | when you delete your account; for payment records see "Keeping and deleting information" |
| When you agreed to the terms and to the use of your location | confirming consent | no one | when you delete your account; for consent to paid services see "Keeping and deleting information" |
| When and how you signed in, install number, IP address | keeping others out of your account | no one | after 3 months |

- When you sign in with Apple or Google, your email address, name and profile picture are not stored.
- The app does not read your phone's contacts. You connect with friends only by invite link or nickname.
- "Together now" is shown only to the friend you are with at that moment. Other friends cannot see who you are with.

## Invite links and the web page

Anyone who has an invite link can open it, and it shows the nickname of the person who sent it. Please send it only to people you want to connect with. The page uses no cookies. It briefly leaves one mark inside your browser to remember that you went to install the app; the mark is not sent to the server.

## Reports and restrictions

- If you report someone, the developer sees who reported, who was reported, the reason and what you wrote. The person you report is not told.
- Records of reports and restrictions are deleted one year after the report is closed. They are used to see whether the same thing keeps happening and to answer questions about the action taken.

## Usage statistics

To learn which features are used and improve the app, it sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (such as how far you got in signing up and the guide, the sign-in method you chose, viewing the subscription screen and the plan you chose, starting, completing, canceling, failing or restoring a purchase, sharing an invite link or connecting with a friend, and tapping Send feedback or Delete account); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: your location, nickname, who you were with, when or for how long, your account number, and the advertising identifier (IDFA).
- The app is set not to work out your region from your IP address. As with any internet connection, PostHog still receives the IP address you connect from.

**How to turn it off:** turn off "Share usage analytics" under **Me** in the app, and nothing more is sent from then on. Every feature keeps working.

**European Economic Area (EEA), United Kingdom and Switzerland:** if your phone's region is set to one of these, "Share usage analytics" is off from the start. Statistics are sent only if you turn it on yourself, and you can turn it off again at any time.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Purchases

Payments for subscriptions (yearly, 6-month and monthly) are handled by Apple (App Store). Payment details such as card numbers are never passed to the app.

To check whether you are subscribed, the app and the server use RevenueCat (RevenueCat, Inc., United States).

- What RevenueCat receives: your App Store purchase history for this app (the plan you chose, price and currency, when it started and when it ends, whether it is a free trial, and whether it was renewed, canceled or refunded), a random number the server creates to check your subscription, device model, operating system version, app version, language and store country, and the IP address you connect from.
- What is never sent: your nickname, sign-in details, location, friends and records of time together, and the identifier used for usage statistics.

This information is used only to check and restore your subscription and to understand sales. Because it is needed to check your subscription, it is sent even if you turn off "Share usage analytics".

## Notifications

Notifications reach your phone through Google's Firebase Cloud Messaging and Apple's notification service. Notifications may show a friend's name and how long you have been together, but never a location or place. If you would rather not have them readable on the Lock Screen, you can turn off notification previews for the app in your phone's settings. Promotional notifications are sent only to people who agreed to them, and you can withdraw that consent at any time by emailing the address below.

## Who processes the information, and where

The developer uses the companies below to process information. It is sent over an encrypted internet connection when you use the app or the web page. It is not given to anyone else unless the law requires it.

| Company (contact) | Country | What is sent | Purpose | How long it is kept |
|---|---|---|---|---|
| Google Cloud, Google LLC (googlekrsupport@google.com) (server and database) | South Korea (Seoul). The server's connection records may be kept at Google facilities in other countries | what is listed under "Location" and "What is kept on the server", and connection records | running the service, preventing failures and attacks | the periods given in this policy |
| Firebase Authentication, Google LLC (sign-in) | United States | account number, when the account was made and signed in, IP address, app and system type | sign-in and preventing abuse | until you delete your account; IP addresses for a few weeks; deleted accounts are gone from Google's backups within 180 days |
| Firebase Cloud Messaging, Google LLC, and Apple Inc.'s notification service | United States | device address for notifications, the text of the notification | notifications | until delivered |
| PostHog, Inc. (privacy@posthog.com) | United States | the usage statistics above | statistics for improving the app | deleted after PostHog's retention period (one to seven years, depending on the plan) |
| RevenueCat, Inc. (compliance@revenuecat.com) | United States | the purchase information above | checking subscriptions, restoring purchases, understanding sales | while subscriptions are offered; deleted without delay on request |

Location is kept only on the server in Seoul and is not sent to other countries from there.

To find the cause of failures and stop attacks, the server keeps the time, the address requested, the IP address and the app or browser type of each request for up to 30 days. Counts used to stop excessive requests are kept under a value made from the IP address that cannot be reversed, and are deleted after about a day. Coordinates and nicknames are never put in these records.

**If you do not want this:** you can turn off usage statistics under Me in the app, and notifications in your phone's settings. The rest is necessary to record your time together and to check your subscription, so it cannot be turned off separately. If you do not want it, delete your account under Me.

## Permissions

- **Location:** used to record time together automatically. To record while the app is closed, it needs "Always" and "Precise Location". You can open the app without it, but no time will be recorded.
- **Motion & Fitness (optional):** to tell whether you are on the move, which saves battery and prevents wrong records. Step counts and health data are not read.
- **Bluetooth (optional):** to recognize a connected friend's phone nearby, which makes records more accurate.
- **Notifications (optional):** to tell you when you are with a friend and when time has been recorded.

The app never asks for your contacts, photos, camera or microphone. You can change permissions at any time in your phone's Settings app.

## What stays on your phone

Location records that have not reached the server yet are kept encrypted in a place only the app can read, sent when you are back online, and thrown away after 48 hours. They are left out of iCloud backups. App settings and your sign-in state are also stored on your phone. When you sign out or delete your account, the location records and sign-in state are removed.

## Keeping and deleting information

- **Your account and records of time together** are kept until you delete your account. They are not deleted when your subscription ends; subscribe again and you can pick up where you left off. Accounts that never finished signing up by choosing a nickname are deleted after 90 days.
- **Disconnecting and blocking:** if you disconnect from or block a friend, you disappear from each other's lists and nothing more is recorded. Records up to then stay on the server until one of you deletes their account. If you want them deleted sooner, email the address below.
- **Deleting your account:** tap **Me > Delete account** in the app. Your account stops working at once and deletion starts. If you are not subscribed and the subscription screen appears first, you can delete your account from the account icon at the top. Your account and profile, friend connections and custom names, records and stats, location and its encryption keys, and phone and notification information are deleted.
- **If you cannot use the app:** ask by email and your account will be deleted within 10 days, after confirming that it is yours. You may be asked for your nickname and how you signed in.
- **Subscriptions** are not canceled when you delete your account or the app. Please cancel in your phone's settings.
- **Backups:** daily backups, made in case of failure, keep deleted data for seven more days, and the records in the table below for up to 14 more days, before it is gone.

After you delete your account, the records below are kept separately from your profile and deleted when the period ends.

| Record | How long | Why |
|---|---|---|
| Proof that location information was collected, used or provided (no coordinates) | 1 year | Act on the Protection and Use of Location Information (South Korea) |
| Contract and payment records (subscription payments and refunds, consent to paid services) | 5 years | Act on the Consumer Protection in Electronic Commerce (South Korea) |
| Records of complaints and disputes (including support emails) | 3 years | Act on the Consumer Protection in Electronic Commerce (South Korea) |
| Sign-in records (when and how, install number, IP address) | 3 months | Protection of Communications Secrets Act (South Korea) |
| Reports and restrictions | 1 year after the report is closed | preventing repeated harassment |
| Record of the deletion itself (dates and steps) | 1 year | checking that everything was deleted |
| Your former nickname | 14 days | keeping others from taking it right away and posing as you |

Deleted information is erased from the database and cannot be restored.

## Your rights

You can ask at any time to see, correct or delete your information, to stop its use, or to withdraw your consent. Asking never puts you at a disadvantage.

- You can see and change your profile, friends, custom names and relationships in the app, and see your records there.
- **Consent to the use of your location:** to withdraw it, or to see the proof that your location information was used, email the address below. If you withdraw it, any raw location that is left is deleted right away and no more time together is recorded.
- **Usage statistics** can be turned off under Me in the app at any time. They are not linked to a name or account, so even the developer cannot tell which of the statistics already sent are yours.
- **Purchase records:** email the order number from your App Store receipt to the address below, and what RevenueCat has will be shown to you or deleted. After deletion you may need to tap "Restore purchases" to have your subscription checked again. For payment records held by Apple, please ask Apple.
- For anything you cannot do in the app, email the address below.

In the European Economic Area, the United Kingdom and Switzerland, the legal basis is performance of a contract for what is needed to connect you with friends, show your records and check your subscription; consent for location, birth year and gender, usage statistics and promotional notifications; and the legitimate interest of keeping users and the server safe for connection records and reports. Safeguards such as the standard contractual clauses (SCCs) offered by each company apply to information sent from there to other countries. You can also complain to your local data protection authority.

The developer does not sell personal information or share it for targeted advertising.

## Keeping it safe

Everything sent to and from the server is encrypted. Location is encrypted once more on your phone before it is sent and stays encrypted when stored, and the key is managed separately from the database. Location is kept in its own database, apart from other information. The app cannot read the database directly: the server checks the sign-in and returns only what that person may see. Only the developer manages the server.

## Children

The app is for people aged 14 and over, or older if the law where you live says so. The developer does not knowingly collect personal information from anyone younger. If you believe a child's information was collected, please get in touch and it will be deleted right away.

## Changes

If this policy changes, the new version will be posted on this page with its effective date, and you will be told in the app seven days before it takes effect. If the information collected or the reasons for using it change significantly, you will be asked to agree again where needed.

## Contact

Privacy officer and location information manager: Yunhyung Nam · 123imyhnam123@gmail.com
