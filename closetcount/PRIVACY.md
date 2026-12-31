# 몇벌 개인정보 처리방침

시행일: 2027년 1월 1일

몇벌은 Yunhyung Nam(이하 '개발자')이 만든, 가진 옷을 찍어 쇼핑몰처럼 모아 보는 아이폰 앱입니다. 이 문서는 앱을 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 옷장은 이 휴대폰에만 저장됩니다. AI로 상품 사진을 만드는 데 동의한 사람만, 넣는 옷의 사진을 한 장씩 Google의 AI로 보냅니다. 사진은 개발자의 서버를 거치지만 서버에 저장하지 않습니다. AI가 만든 사진을 직접 신고한 경우에만 그 사진을 90일 동안 보관합니다. 그 밖에는 앱을 고치는 데 쓰는 익명 사용 통계(앱 설정에서 끌 수 있고, 유럽에서는 켠 경우에만 보냅니다)와, 이용권과 만든 옷의 수를 확인하는 데 필요한 정보만 보냅니다. 광고도, 정보 판매도 없습니다.**

## 옷장은 휴대폰에만 있습니다

앱은 찍거나 고른 옷 사진, 만들어진 상품 사진, 옷에 적어 둔 것(분류, 이름, 브랜드, 가격, 사이즈, 색)을 휴대폰의 앱 안에만 저장합니다. 앱에는 계정도, 로그인도 없으며, 개발자는 이 옷장을 볼 수 없습니다.

- **지우기:** 옷을 지우면 그 옷의 사진과 적어 둔 것이 함께 지워집니다. 앱을 지우면 옷장이 모두 지워집니다.
- **옷장 내보내기:** 직접 고를 때만 사진까지 담은 파일을 만들어 휴대폰의 공유 화면으로 넘깁니다. 그 파일을 어디에 둘지는 직접 정합니다.
- **백업:** 아이폰을 iCloud나 컴퓨터로 백업하면 앱의 사진과 기록도 본인의 백업에 포함될 수 있으며, 그 백업은 Apple이 본인의 Apple 계정으로 관리합니다.
- **위치:** 앱은 위치 권한을 쓰지 않습니다.

## AI로 만드는 상품 사진

처음 옷을 찍을 때 앱이 사진을 Google의 AI로 보내도 되는지 묻습니다. **만 18세 이상이고 동의한 사람의 사진만 보냅니다.** 동의하지 않아도 앱을 쓸 수 있고, 그때는 찍은 사진이 그대로 옷장에 들어갑니다. 앱의 설정에 있는 'AI로 만들기'에서 언제든 끄거나 다시 켤 수 있습니다.

- 보내는 것: 만들 옷을 찍은 사진 한 장(크기를 줄이고, 찍은 곳이나 때 같은 정보는 넣지 않습니다), 사진에서 잰 옷의 색, 분류 목록(직접 만든 분류의 이름 포함), 앱의 언어
- 보내지 않는 것: 다른 사진, 옷에 적어 둔 것(이름, 브랜드, 가격, 사이즈 등), 이름·이메일·연락처
- 가는 길: 사진은 암호화된 연결로 개발자의 서버(Google Cloud, 대한민국 서울)를 거쳐 Google의 AI(Gemini)로 갑니다. AI가 만든 상품 사진과 알아본 것(분류, 색, 이름, 브랜드)이 같은 길로 돌아와 휴대폰에 저장됩니다.
- 안전 검사: 만들기 전에는 보낸 사진을, 만든 뒤에는 만든 그림을 같은 AI(Gemini)가 자동으로 살펴봅니다. 사람이 나온 사진과 성적이거나 잔혹하거나 혐오스럽거나 위험한 것이 나온 사진으로는 만들지 않습니다.
- 보관: 개발자의 서버는 찍은 사진도, 만든 그림도, 알아본 것도 저장하지 않습니다(직접 신고한 그림은 아래에 따로 적었습니다). Google은 이 사진을 AI를 가르치는 데 쓰지 않습니다. 다만 정책을 어기는 사용을 찾아내기 위해 보낸 것과 만든 것을 정해진 기간(최대 90일) 보관할 수 있습니다.

얼굴이나 다른 사람, 주소가 적힌 종이처럼 옷이 아닌 것은 사진에 나오지 않게 찍어 주세요.

## AI가 만든 사진을 신고할 때

AI가 만든 사진이 부적절하면 옷 화면의 '⋯'에서 신고할 수 있습니다. 신고할 때만 아래 것을 개발자의 서버(Google Cloud, 대한민국 서울)에 저장하고, 개발자가 보고 안전 검사를 고치는 데 씁니다.

- 저장하는 것: AI가 만든 그림(작은 크기), 고른 까닭, 신고한 때, 그 그림을 다시 자동으로 검사한 결과
- 저장하지 않는 것: 직접 찍은 사진, 옷에 적어 둔 것, 누가 신고했는지

신고는 90일이 지나면 저절로 지워집니다.

## 만든 옷의 수를 세는 기록

무료 2벌과 이용권마다 정해진 수를 세고 부정한 사용을 막기 위해, 개발자의 서버(Google Cloud, 대한민국 서울)에 아래 것을 저장합니다. 이름이나 이메일은 없습니다. AI를 쓰는 데 동의하거나 이용권 화면을 열기 전에는 아무것도 보내지 않습니다.

- 앱이 만든 임의의 번호. 아이폰의 키체인에 두며, iCloud 키체인을 켜 두었으면 본인의 다른 Apple 기기에도 놓입니다. 앱을 지워도 키체인에 남아 있어, 다시 깔았을 때 이용권과 남은 수를 이어서 씁니다
- AI로 만든 옷의 수, 최근에 만든 때, 처음과 마지막으로 쓴 때
- 이용권의 종류, 시작하고 끝나는 때, 갱신되는지 여부
- 추가로 산 벌 수와 그 가운데 쓴 수
- 성적이거나 잔혹하거나 혐오스럽거나 위험한 사진이라서 거절된 때. 30일 안에 세 번이면 30일 동안 AI로 만들 수 없으며, 그 끝나는 때도 저장합니다. 이 기록에는 사진도, 무엇이 찍혔는지도 넣지 않습니다
- 진짜 앱이 보낸 요청인지 확인하는 공개 키(Apple의 App Attest)

IP 주소는 짧은 시간에 요청이 지나치게 많은지 보는 데만 쓰고 저장하지 않습니다. 다만 서버에 오류가 났을 때의 접속 기록에는 IP 주소가 남을 수 있으며, 30일이 지나면 지워집니다.

이 기록은 마지막으로 쓴 지 2년(이용권이 있으면 이용권이 끝난 지 2년)이 지나면 저절로 지워집니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(AI를 쓰는 데 동의했는지, 상품 사진을 만든 것과 걸린 시간의 어림, 만들지 못한 이유, AI가 만든 사진을 신고한 것과 고른 까닭, 옷을 넣은 것과 그 분류의 종류, 분류를 AI가 맞혔는지, 옷이나 분류를 고치거나 지운 것, 분류를 만든 것과 그때 고른 가까운 기본 분류, 카메라 권한 허용 여부, 고르거나 넣거나 내보낸 옷의 수를 '2~5벌'처럼 묶은 것, 찾기와 차례·조건 바꾸기를 쓴 것, 설정 변경, 이용권 화면을 본 것과 연 곳, 무료 수를 다 채운 것, 구매의 시작·완료·취소·실패·복원과 고른 이용권이나 추가 벌 수), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 사진, 옷의 이름·브랜드·가격·사이즈, 직접 만든 분류의 이름, 찾은 말, 이름·이메일·연락처, 광고 식별자(IDFA), 위의 임의의 번호
- IP 주소로 지역을 알아내지 않도록 설정했습니다. 다만 인터넷 연결의 특성상 PostHog가 접속할 때의 IP 주소를 받습니다.

**끄는 방법:** 앱의 설정에서 '사용 통계 보내기'를 끄면 그때부터 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

**유럽경제지역(EEA), 영국, 스위스:** 휴대폰의 지역이 이곳이면 '사용 통계 보내기'가 처음부터 꺼져 있습니다. 직접 켠 경우에만 보내며, 언제든 다시 끌 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 구매

이용권(연간·6개월·월간 구독)과 벌 수 추가(한 번만 결제)의 결제는 Apple(App Store)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

이용권과 추가로 산 벌 수를 확인하기 위해 앱과 개발자의 서버는 RevenueCat(RevenueCat, Inc., 미국)을 씁니다.

- RevenueCat이 받는 것: App Store의 구매 기록(고른 이용권이나 추가 벌 수, 가격과 통화, 산 때와 끝나는 때, 갱신·해지·환불 여부), 위에서 말한 앱이 만든 임의의 번호, 기기 종류·운영체제 버전·앱 버전·언어·스토어 국가, 접속할 때의 IP 주소
- 보내지 않는 것: 사진, 옷장에 적어 둔 것, 이름·이메일·연락처, 사용 통계에 쓰는 식별자

이 정보는 이용권을 확인하고 되찾는 데, 그리고 판매 현황을 아는 데만 씁니다. 이용권을 확인하는 데 필요하므로 '사용 통계 보내기'를 꺼도 보냅니다.

## 권한

- **카메라:** 옷을 찍는 데 씁니다. 허용하지 않아도 찍어 둔 사진으로 옷을 넣을 수 있습니다.
- **사진:** 찍어 둔 사진은 아이폰의 사진 고르기 화면에서 직접 고른 것만 앱으로 가져옵니다. 나머지 사진은 앱이 볼 수 없습니다.

권한은 휴대폰의 설정에서 언제든 바꿀 수 있습니다.

## 정보를 처리하는 곳과 국외 이전

개발자는 아래 회사에 정보 처리를 맡깁니다. 앱을 쓸 때 암호화된 인터넷 연결로 보냅니다. 이 밖의 곳에는 법에 따른 요청이 있을 때가 아니면 정보를 제공하지 않습니다.

| 받는 곳(연락처) | 나라 | 보내는 정보 | 쓰는 목적 | 보관 기간 |
|---|---|---|---|---|
| Google LLC, Gemini (support.google.com/policies) | 미국 등 Google의 데이터 센터가 있는 나라 | 위의 옷 사진과 함께 보내는 것(동의한 경우) | 상품 사진 만들기, 분류 알아보기 | 만드는 동안. 정책을 어기는 사용을 찾기 위해 최대 90일 |
| Google LLC, Google Cloud (support.google.com/policies) | 대한민국(서울) | 위의 만든 옷의 수를 세는 기록 | 무료 수와 이용권의 수 확인, 부정한 사용 막기 | 마지막으로 쓴 지 2년 |
| Google LLC, Google Cloud (support.google.com/policies) | 대한민국(서울) | 직접 신고한 AI 그림과 고른 까닭(신고한 경우) | 신고 확인, 안전 검사 고치기 | 90일 |
| PostHog, Inc. (privacy@posthog.com) | 미국 | 위의 사용 통계 | 앱을 고치는 데 필요한 통계 | PostHog의 보관 기간(요금제에 따라 1년에서 최대 7년)이 지나면 삭제 |
| RevenueCat, Inc. (compliance@revenuecat.com) | 미국 | 위의 구매 정보 | 이용권 확인과 복원, 판매 현황 | 이용권을 제공하는 동안. 삭제를 요청하면 지체 없이 삭제 |

**원하지 않을 때:** AI와 사용 통계는 앱의 설정에서 끌 수 있고, 꺼도 불이익이 없습니다. 만든 수를 세는 기록과 구매 확인은 AI와 이용권을 쓰는 데 꼭 필요해 따로 끌 수 없습니다. 원하지 않으면 AI에 동의하지 않고 쓰거나, 앱을 지우고 아래 이메일로 삭제를 요청해 주세요.

유럽경제지역·영국·스위스에서 미국으로 보내는 정보에는 각 회사가 제공하는 표준계약조항(SCC) 같은 보호 장치가 적용됩니다. 대한민국은 유럽연합과 영국이 개인정보를 충분히 보호한다고 인정한 나라입니다.

## 보관과 파기

- 앱 안에 있는 것은 앱을 지우면 함께 지워집니다. 키체인의 임의의 번호는 남습니다.
- 개발자의 서버에 있는 기록은 위에 적은 기간이 지나면 저절로 지워지고, 서버의 백업에서도 7일 안에 지워집니다.
- 위의 회사에 있는 정보는 표에 적은 기간이 지나거나 삭제 요청을 받으면 되살릴 수 없게 지웁니다.
- 정보는 권한이 있는 개발자만 볼 수 있는 계정으로 관리합니다.

## 이용자의 권리

내 정보를 보거나, 고치거나, 지우거나, 처리를 멈추거나, 동의를 거두어 달라고 언제든 요청할 수 있습니다. 요청해도 불이익은 없습니다.

- **옷장:** 휴대폰에만 있으므로 앱에서 직접 고치거나 지울 수 있습니다.
- **AI로 보낸 사진:** 앱의 설정에서 'AI로 만들기'를 끄면 그때부터 보내지 않습니다. 이미 보낸 사진은 개발자에게 남아 있지 않습니다.
- **신고한 AI 그림:** 90일이 지나면 저절로 지워집니다. 누가 신고했는지 적지 않으므로, 먼저 지우고 싶으면 신고한 날짜와 시각을 아래 이메일로 알려 주세요.
- **사용 통계:** 앱의 설정에서 바로 끌 수 있습니다. 이름이나 이메일과 이어져 있지 않아, 이미 보낸 통계 가운데 어느 것이 누구의 것인지는 개발자도 알 수 없습니다.
- **구매 기록과 만든 수의 기록:** 아래 이메일로 App Store 영수증의 주문 번호를 알려 주시면 RevenueCat과 개발자의 서버에 있는 기록을 찾아 보여 드리거나 지웁니다. 기록을 지우면 '구매 복원'을 눌러 이용권을 다시 확인해야 할 수 있습니다. 이용권을 산 적이 없으면 어느 기록이 누구의 것인지 개발자도 알 수 없어, 위에 적은 기간이 지나 저절로 지워집니다. Apple이 가진 결제 기록은 Apple에 요청해 주세요.

유럽경제지역·영국·스위스에서 정보를 처리하는 근거는 AI로 보내는 사진과 사용 통계는 동의, 구매 정보와 만든 수의 기록은 계약의 이행, 진짜 앱인지 확인하고 지나친 요청과 부적절한 사진을 막고 신고를 확인하는 것은 부정한 사용을 막고 서비스를 안전하게 지킬 정당한 이익입니다. 사는 곳의 감독 기관에 민원을 낼 수도 있습니다.

대한민국에서는 개인정보침해 신고센터(privacy.kisa.or.kr, 국번 없이 118)나 개인정보 분쟁조정위원회(kopico.go.kr, 1833-6972)에 도움을 받을 수 있습니다.

개발자는 개인정보를 판매하지 않고, 맞춤 광고를 위해 공유하지도 않습니다.

## 아동과 청소년

AI로 상품 사진을 만드는 기능은 만 18세 이상만 쓸 수 있습니다. 만 18세가 안 된 사람은 찍은 사진 그대로 옷장을 쓸 수 있고, 사진은 휴대폰 밖으로 나가지 않습니다.

몇벌은 아동(대한민국 만 14세 미만, 미국 만 13세 미만, 그 밖에는 그 나라의 법이 정한 나이)의 개인정보를 의도적으로 수집하지 않습니다. 아동의 정보가 모였다고 생각되면 알려 주세요. 바로 지우겠습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다.

## 개인정보 보호책임자와 문의

Yunhyung Nam · 123imyhnam123@gmail.com

---

# ClosetCount Privacy Policy

Effective date: January 1, 2027

ClosetCount is an iPhone app made by Yunhyung Nam ("the developer") for photographing the clothes you own and browsing them like a store. This policy explains what happens to your information when you use it.

**In short: your closet is stored only on your iPhone. Only if you agree to have AI make product pictures does the app send the photos of the items you add, one at a time, to Google's AI. They pass through the developer's server but are not stored there. Only if you report a picture made by AI is that picture kept, for 90 days. Apart from that, the app sends only anonymous usage statistics, which help improve it (you can turn them off in the app's settings, and in Europe they are sent only if you turn them on), and the information needed to check your pass and count the items made. There are no ads, and your information is not sold.**

## Your closet stays on your iPhone

The app stores the photos you take or pick, the product pictures made from them, and what you write about each item (category, name, brand, price, size and color) only inside the app on your iPhone. There is no account and no sign-in, and the developer cannot see your closet.

- **Deleting:** when you delete an item, its photos and details are deleted with it. Deleting the app deletes your whole closet.
- **Export closet:** only when you choose it, the app puts everything, photos included, into one file and hands it to your iPhone's share sheet. You decide where that file goes.
- **Backups:** if you back up your iPhone to iCloud or a computer, the app's photos and records may be part of your own backup, which Apple manages under your Apple Account.
- **Location:** the app does not use the location permission.

## Product pictures made by AI

The first time you photograph an item, the app asks whether it may send your photos to Google's AI. **Photos are sent only for people who are 18 or older and have agreed.** You can use the app without agreeing; your photos then go into your closet as taken. You can turn this off or on again at any time with "Make with AI" in the app's settings.

- What is sent: one photo of the item to be made (reduced in size, and without details such as where or when it was taken), the colors measured in the photo, the list of categories (including the names of categories you created), and the app's language.
- What is never sent: your other photos; what you wrote about your items, such as names, brands, prices and sizes; and your name, email or contacts.
- The route: the photo travels over an encrypted connection through the developer's server (Google Cloud, in Seoul, South Korea) to Google's AI (Gemini). The product picture and what the AI recognized (category, color, name and brand) come back the same way and are stored on your iPhone.
- Safety check: the same AI (Gemini) automatically checks the photo you send before anything is made, and the picture after it is made. Nothing is made from photos that show a person, or anything sexual, gory, hateful or dangerous.
- How long it is kept: the developer's server stores neither the photo, nor the picture, nor what was recognized (pictures you report are described below). Google does not use the photo to train AI. To detect use that breaks its policies, Google may keep what was sent and what was made for a limited period (up to 90 days).

Please keep anything that is not clothing out of the photo, such as faces, other people or papers with an address on them.

## When you report a picture made by AI

If a picture made by AI is inappropriate, you can report it from "⋯" on the item. Only when you report one does the developer's server (Google Cloud, in Seoul, South Korea) store the following, which the developer looks at to correct the safety check.

- What is stored: the picture made by AI (in a small size), the reason you chose, the time of the report, and the result of an automatic second check of that picture.
- What is not stored: the photo you took, what you wrote about the item, and who sent the report.

Reports are deleted automatically after 90 days.

## Records that count the items made

To count your 2 free items and the number included in each pass, and to prevent abuse, the developer's server (Google Cloud, in Seoul, South Korea) stores the following. It holds no name and no email. Nothing is sent before you agree to use AI or open the pass screen.

- A random number created by the app. It is kept in your iPhone's keychain and, if you use iCloud Keychain, on your other Apple devices too. It stays in the keychain when you delete the app, so that your pass and the number you have left continue if you install the app again.
- How many items AI has made for you, when recent ones were made, and when you first and last used the service.
- The kind of pass you have, when it starts and ends, and whether it renews.
- How many extra items you bought and how many of them you have used.
- When a photo was refused because it was sexual, gory, hateful or dangerous. After three within 30 days, AI is unavailable for 30 days, and the time that ends is stored too. This record includes neither the photo nor what it showed.
- A public key that shows a request comes from the genuine app (Apple's App Attest).

IP addresses are used only to notice too many requests in a short time and are not stored. If the server fails, however, the access log of that request may contain the IP address. It is deleted after 30 days.

These records are deleted automatically 2 years after you last used the service, or 2 years after your pass ended if you had one.

## Usage statistics

To learn which features are used and improve the app, ClosetCount sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (whether you agreed to use AI, making a product picture and roughly how long it took, why one could not be made, reporting a picture made by AI and the reason chosen, adding an item and the kind of category it went into, whether the AI's category was right, editing or deleting an item or a category, creating a category and the built-in category it is closest to, whether camera access was allowed, the number of items picked, added or exported as a range such as "2–5", using search, sorting or filters, settings changes, viewing the pass screen and where it was opened from, filling all free spots, and starting, completing, canceling, failing or restoring a purchase, with the plan or extra items); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: your photos; the names, brands, prices and sizes of your items; the names of categories you create; what you search for; your name, email or contacts; the advertising identifier (IDFA); and the random number described above.
- The app is set not to work out your region from your IP address. As with any internet connection, PostHog still receives the IP address you connect from.

**How to turn it off:** turn off "Share usage statistics" in the app's settings, and nothing more is sent from then on. Every feature keeps working.

**European Economic Area (EEA), United Kingdom and Switzerland:** if your iPhone's region is set to one of these, "Share usage statistics" is off from the start. Statistics are sent only if you turn it on yourself, and you can turn it off again at any time.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Purchases

Payments for passes (yearly, 6-month and monthly subscriptions) and extra items (one-time purchases) are handled by Apple (App Store). Payment details such as card numbers are never passed to the app.

The app and the developer's server use RevenueCat (RevenueCat, Inc., United States) to check whether you have a pass and how many extra items you bought.

- What RevenueCat receives: your purchase record from the App Store (the plan or extra items, price and currency, when it was bought and when it ends, and whether it was renewed, canceled or refunded); the random number created by the app, described above; device model, operating system version, app version, language and store country; and the IP address you connect from.
- What is never sent: your photos, anything you wrote in your closet, your name, email or contacts, and the identifier used for usage statistics.

This information is used only to check and restore your pass and to understand sales. Because it is needed to check your pass, it is sent even when "Share usage statistics" is off.

## Permissions

- **Camera:** to photograph your clothes. Without it, you can still add items from photos you already have.
- **Photos:** the app receives only the photos you pick yourself in the iPhone's photo picker. It cannot see the rest of your library.

You can change permissions at any time in your iPhone's settings.

## Who processes the information, and transfers abroad

The developer relies on the companies below. Information is sent over an encrypted internet connection while you use the app. It is not given to anyone else unless the law requires it.

| Recipient (contact) | Country | Information | Purpose | How long it is kept |
|---|---|---|---|---|
| Google LLC, Gemini (support.google.com/policies) | The United States and other countries where Google has data centers | The photo of your item and what is sent with it, if you agreed | Making the product picture, recognizing the category | While it is being made. Up to 90 days to detect use that breaks Google's policies |
| Google LLC, Google Cloud (support.google.com/policies) | South Korea (Seoul) | The records that count the items made | Checking free items and the number in your pass, preventing abuse | 2 years after last use |
| Google LLC, Google Cloud (support.google.com/policies) | South Korea (Seoul) | A picture made by AI that you reported and the reason you chose, if you reported one | Looking into the report, correcting the safety check | 90 days |
| PostHog, Inc. (privacy@posthog.com) | United States | The usage statistics described above | Statistics for improving the app | Deleted after PostHog's retention period (from 1 year up to 7 years, depending on the plan) |
| RevenueCat, Inc. (compliance@revenuecat.com) | United States | The purchase information described above | Checking and restoring passes, understanding sales | While passes are offered. Deleted without delay if you ask |

**If you do not want this:** you can turn off AI and usage statistics in the app's settings without any disadvantage. The records that count items and the purchase checks are needed for AI and passes to work and cannot be turned off separately. If you do not want them, use the app without agreeing to AI, or delete the app and ask for deletion at the email address below.

For information sent from the EEA, the United Kingdom or Switzerland to the United States, safeguards offered by these companies, such as standard contractual clauses (SCCs), apply. The European Union and the United Kingdom recognize South Korea as providing adequate protection for personal information.

## Keeping and deleting information

- Anything inside the app is deleted when you delete the app. The random number in your keychain stays.
- Records on the developer's server are deleted automatically after the period shown above, and within 7 days from the server's backups.
- Information held by the companies above is permanently deleted after the period shown in the table, or when you ask for it to be deleted.
- The information can be reached only through accounts to which the developer alone has access.

## Your rights

You can ask at any time to see, correct or delete your information, to stop its processing, or to withdraw your consent. Asking has no downside for you.

- **Your closet:** it exists only on your iPhone, so you can change or delete it in the app yourself.
- **Photos sent to AI:** turn off "Make with AI" in the app's settings, and no more photos are sent. The developer has no copy of photos already sent.
- **Pictures you reported:** they are deleted automatically after 90 days. Reports do not say who sent them, so to have one deleted sooner, write to the email address below with the date and time you reported it.
- **Usage statistics:** turn them off in the app's settings. They are not connected to a name or email, so the developer cannot tell whose statistics are whose.
- **Purchase record and count of items made:** write to the email address below with the order number from your App Store receipt, and the developer will show you or delete the records held at RevenueCat and on the server. After deletion you may need to tap "Restore purchases" to have your pass recognized again. If you never bought a pass, the developer cannot tell which record is yours; it is deleted automatically after the period above. For payment records held by Apple, please ask Apple.

In the EEA, the United Kingdom and Switzerland, the legal bases are your consent for photos sent to AI and for usage statistics, performance of a contract for purchase information and the count of items made, and the legitimate interest in preventing abuse and keeping the service safe for checking that a request comes from the genuine app, limiting excessive requests, refusing inappropriate photos and looking into reports. You also have the right to complain to the supervisory authority where you live.

The developer does not sell personal information or share it for targeted advertising, including as those terms are defined in California law.

## Children and teenagers

Only people aged 18 or older can use the AI feature. If you are under 18, you can use your closet with your photos as taken, and they never leave your iPhone.

ClosetCount does not knowingly collect personal information from children (under 13 in the United States, under 14 in South Korea, or the age set by law where you live). If you believe a child's information has been collected, please write, and it will be deleted right away.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

Yunhyung Nam · 123imyhnam123@gmail.com
