# 몇벌 개인정보 처리방침

시행일: 2026년 12월 30일

몇벌은 Yunhyung Nam(이하 '개발자')이 만든, 가진 옷을 찍어 옷장에 걸어 두는 아이폰 앱입니다. 이 문서는 앱을 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 옷 사진과 적어 둔 것은 이 휴대폰에만 저장되며 개발자에게 보내지 않습니다. 앱을 고치는 데 쓰는 익명 사용 통계(앱 설정에서 끌 수 있고, 유럽에서는 켠 경우에만 보냅니다)와, 이용권을 확인하는 데 필요한 구매 정보만 보냅니다. 광고도, 정보 판매도 없습니다.**

## 옷 사진과 적어 둔 것은 휴대폰에만 있습니다

앱은 찍거나 고른 옷 사진, 배경을 지운 사진, 옷에 적어 둔 것(분류, 이름, 브랜드, 가격, 사이즈, 산 날과 산 곳, 계절, 색, 메모)을 휴대폰의 앱 안에만 저장합니다. 배경을 지우고 어떤 옷인지 짐작하는 일도 모두 기기 안에서 이뤄집니다. 개발자는 이것을 받거나 볼 수 없습니다. 앱에는 계정도, 로그인도 없습니다.

- **지우기:** 옷을 지우면 그 옷의 사진과 적어 둔 것이 함께 지워집니다. 앱을 지우면 모두 지워집니다.
- **옷장 내보내기:** 직접 고를 때만 사진까지 담은 파일을 만들어 휴대폰의 공유 화면으로 넘깁니다. 그 파일을 어디에 둘지는 직접 정합니다.
- **백업:** 아이폰을 iCloud나 컴퓨터로 백업하면 앱의 사진과 기록도 본인의 백업에 포함될 수 있으며, 그 백업은 Apple이 본인의 Apple 계정으로 관리합니다.
- **위치:** 앱은 위치 권한을 쓰지 않습니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(옷을 넣은 것과 그 분류의 종류, 앱의 짐작이 맞았는지, 옷을 고치거나 정리하거나 지운 것, 카메라 권한 허용 여부, 고르거나 넣거나 내보낸 옷의 수를 '2~5벌'처럼 묶은 것, 옷을 찾지 못한 것과 그 이유, 찾기와 차례·조건 바꾸기를 쓴 것, 설정 변경, 이용권 화면을 본 것과 연 곳, 무료 수를 다 채운 것, 구매의 시작·완료·취소·실패·복원과 고른 이용권·무료 체험 여부), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 사진, 옷의 이름·브랜드·가격·산 곳·메모, 직접 만든 분류의 이름, 찾은 말, 이름·이메일·연락처, 광고 식별자(IDFA)
- IP 주소로 지역을 알아내지 않도록 설정했습니다. 다만 인터넷 연결의 특성상 PostHog가 접속할 때의 IP 주소를 받습니다.

**끄는 방법:** 앱의 설정에서 '사용 통계 보내기'를 끄면 그때부터 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

**유럽경제지역(EEA), 영국, 스위스:** 휴대폰의 지역이 이곳이면 '사용 통계 보내기'가 처음부터 꺼져 있습니다. 직접 켠 경우에만 보내며, 언제든 다시 끌 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 구매

이용권(연간·6개월·월간 구독)의 결제는 Apple(App Store)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

이용권이 있는지 확인하기 위해 앱은 RevenueCat(RevenueCat, Inc., 미국)을 씁니다.

- RevenueCat이 받는 것: App Store의 구매 기록(고른 이용권, 가격과 통화, 산 때와 끝나는 때, 체험·갱신·해지·환불 여부), RevenueCat이 만든 임의의 식별자, 기기 종류·운영체제 버전·앱 버전·언어·스토어 국가, 접속할 때의 IP 주소
- 보내지 않는 것: 사진, 옷장에 적어 둔 것, 이름·이메일·연락처, 사용 통계에 쓰는 식별자

이 정보는 이용권을 확인하고 되찾는 데, 그리고 판매 현황을 아는 데만 씁니다. 이용권을 확인하는 데 필요하므로 '사용 통계 보내기'를 꺼도 보냅니다.

## 권한

- **카메라:** 옷을 찍는 데 씁니다. 허용하지 않아도 찍어 둔 사진으로 옷을 넣을 수 있습니다.
- **사진:** 찍어 둔 사진은 아이폰의 사진 고르기 화면에서 직접 고른 것만 앱으로 가져옵니다. 나머지 사진은 앱이 볼 수 없습니다.

권한은 휴대폰의 설정에서 언제든 바꿀 수 있습니다.

## 정보를 처리하는 곳과 국외 이전

개발자는 아래 회사에 정보 처리를 맡깁니다. 모두 미국에 있으며, 앱을 쓸 때 암호화된 인터넷 연결로 보냅니다. 이 밖의 곳에는 법에 따른 요청이 있을 때가 아니면 정보를 제공하지 않습니다.

| 받는 곳(연락처) | 보내는 정보 | 쓰는 목적 | 보관 기간 |
|---|---|---|---|
| PostHog, Inc. (privacy@posthog.com) | 위의 사용 통계 | 앱을 고치는 데 필요한 통계 | PostHog의 보관 기간(요금제에 따라 1년에서 최대 7년)이 지나면 삭제 |
| RevenueCat, Inc. (compliance@revenuecat.com) | 위의 구매 정보 | 이용권 확인과 복원, 판매 현황 | 이용권을 제공하는 동안. 삭제를 요청하면 지체 없이 삭제 |

**원하지 않을 때:** 사용 통계는 앱의 설정에서 끌 수 있고, 꺼도 불이익이 없습니다. 구매 확인은 앱이 돌아가는 데 꼭 필요해 따로 끌 수 없습니다. 원하지 않으면 앱을 지우고 아래 이메일로 삭제를 요청해 주세요.

유럽경제지역·영국·스위스에서 미국으로 보내는 정보에는 각 회사가 제공하는 표준계약조항(SCC) 같은 보호 장치가 적용됩니다.

## 보관과 파기

- 앱 안에 있는 것은 앱을 지우면 함께 지워집니다.
- 위의 회사에 있는 정보는 표에 적은 기간이 지나거나 삭제 요청을 받으면 되살릴 수 없게 지웁니다.
- 개발자가 이용자의 정보를 따로 옮겨 두지 않습니다. 정보는 권한이 있는 개발자만 볼 수 있는 계정으로 관리합니다.

## 이용자의 권리

내 정보를 보거나, 고치거나, 지우거나, 처리를 멈추거나, 동의를 거두어 달라고 언제든 요청할 수 있습니다. 요청해도 불이익은 없습니다.

- **옷 사진과 적어 둔 것:** 휴대폰에만 있으므로 앱에서 직접 고치거나 지울 수 있습니다.
- **사용 통계:** 앱의 설정에서 바로 끌 수 있습니다. 이름이나 이메일과 이어져 있지 않아, 이미 보낸 통계 가운데 어느 것이 누구의 것인지는 개발자도 알 수 없습니다.
- **구매 기록:** 아래 이메일로 App Store 영수증의 주문 번호를 알려 주시면 RevenueCat에 있는 기록을 찾아 보여 드리거나 지웁니다. 기록을 지우면 '구매 복원'을 눌러 이용권을 다시 확인해야 할 수 있습니다. Apple이 가진 결제 기록은 Apple에 요청해 주세요.

유럽경제지역·영국·스위스에서 정보를 처리하는 근거는 사용 통계는 동의, 구매 정보는 계약의 이행입니다. 사는 곳의 감독 기관에 민원을 낼 수도 있습니다.

대한민국에서는 개인정보침해 신고센터(privacy.kisa.or.kr, 국번 없이 118)나 개인정보 분쟁조정위원회(kopico.go.kr, 1833-6972)에 도움을 받을 수 있습니다.

개발자는 개인정보를 판매하지 않고, 맞춤 광고를 위해 공유하지도 않습니다.

## 아동

몇벌은 아동(대한민국 만 14세 미만, 미국 만 13세 미만, 그 밖에는 그 나라의 법이 정한 나이)의 개인정보를 의도적으로 수집하지 않습니다. 아동의 정보가 모였다고 생각되면 알려 주세요. 바로 지우겠습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다.

## 개인정보 보호책임자와 문의

Yunhyung Nam · 123imyhnam123@gmail.com

---

# ClosetCount Privacy Policy

Effective date: December 30, 2026

ClosetCount is an iPhone app made by Yunhyung Nam ("the developer") for photographing the clothes you own and hanging them in a digital closet. This policy explains what happens to your information when you use it.

**In short: your clothing photos and everything you write about them stay on your iPhone and are never sent to the developer. The app sends only anonymous usage statistics, which help improve it (you can turn them off in the app's settings, and in Europe they are sent only if you turn them on), and the purchase information needed to check your pass. There are no ads, and your information is not sold.**

## Your photos and notes stay on your iPhone

The app stores the photos you take or pick, the versions with the background removed, and what you write about each item (category, name, brand, price, size, purchase date and store, season, color and notes) only inside the app on your iPhone. Removing the background and guessing what kind of item it is also happen entirely on your device. The developer does not receive any of this and cannot see it. There is no account and no sign-in.

- **Deleting:** when you delete an item, its photos and details are deleted with it. Deleting the app deletes everything.
- **Export closet:** only when you choose it, the app puts everything, photos included, into one file and hands it to your iPhone's share sheet. You decide where that file goes.
- **Backups:** if you back up your iPhone to iCloud or a computer, the app's photos and records may be part of your own backup, which Apple manages under your Apple Account.
- **Location:** the app does not use the location permission.

## Usage statistics

To learn which features are used and improve the app, ClosetCount sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (adding an item and the kind of category it went into, whether the app's guess was right, editing, archiving or deleting an item, whether camera access was allowed, the number of items picked, added or exported as a range such as "2–5", failures to find an item in a photo and the reason, using search, sorting or filters, settings changes, viewing the pass screen and where it was opened from, filling all free spots, and starting, completing, canceling, failing or restoring a purchase, with the plan and whether it is a free trial); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: your photos; the names, brands, prices, stores and notes of your items; the names of categories you create; what you search for; your name, email or contacts; and the advertising identifier (IDFA).
- The app is set not to work out your region from your IP address. As with any internet connection, PostHog still receives the IP address you connect from.

**How to turn it off:** turn off "Share usage statistics" in the app's settings, and nothing more is sent from then on. Every feature keeps working.

**European Economic Area (EEA), United Kingdom and Switzerland:** if your iPhone's region is set to one of these, "Share usage statistics" is off from the start. Statistics are sent only if you turn it on yourself, and you can turn it off again at any time.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Purchases

Payments for passes (yearly, 6-month and monthly subscriptions) are handled by Apple (App Store). Payment details such as card numbers are never passed to the app.

The app uses RevenueCat (RevenueCat, Inc., United States) to check whether you have a pass.

- What RevenueCat receives: your purchase record from the App Store (the plan, price and currency, when it was bought and when it ends, and whether it is a trial, renewed, canceled or refunded); a random identifier created by RevenueCat; device model, operating system version, app version, language and store country; and the IP address you connect from.
- What is never sent: your photos, anything you wrote in your closet, your name, email or contacts, and the identifier used for usage statistics.

This information is used only to check and restore your pass and to understand sales. Because it is needed to check your pass, it is sent even when "Share usage statistics" is off.

## Permissions

- **Camera:** to photograph your clothes. Without it, you can still add items from photos you already have.
- **Photos:** the app receives only the photos you pick yourself in the iPhone's photo picker. It cannot see the rest of your library.

You can change permissions at any time in your iPhone's settings.

## Who processes the information, and transfers abroad

The developer relies on the companies below. Both are in the United States, and information is sent over an encrypted internet connection while you use the app. It is not given to anyone else unless the law requires it.

| Recipient (contact) | Information | Purpose | How long it is kept |
|---|---|---|---|
| PostHog, Inc. (privacy@posthog.com) | The usage statistics described above | Statistics for improving the app | Deleted after PostHog's retention period (from 1 year up to 7 years, depending on the plan) |
| RevenueCat, Inc. (compliance@revenuecat.com) | The purchase information described above | Checking and restoring passes, understanding sales | While passes are offered. Deleted without delay if you ask |

**If you do not want this:** you can turn off usage statistics in the app's settings without losing anything. Purchase checks are needed for the app to work and cannot be turned off separately. If you do not want them, delete the app and ask for deletion at the email address below.

For information sent from the EEA, the United Kingdom or Switzerland to the United States, safeguards offered by these companies, such as standard contractual clauses (SCCs), apply.

## Keeping and deleting information

- Anything inside the app is deleted when you delete the app.
- Information held by the companies above is permanently deleted after the period shown in the table, or when you ask for it to be deleted.
- The developer keeps no separate copies. The information can be reached only through accounts to which the developer alone has access.

## Your rights

You can ask at any time to see, correct or delete your information, to stop its processing, or to withdraw your consent. Asking has no downside for you.

- **Your photos and notes:** they exist only on your iPhone, so you can change or delete them in the app yourself.
- **Usage statistics:** turn them off in the app's settings. They are not connected to a name or email, so the developer cannot tell whose statistics are whose.
- **Purchase record:** write to the email address below with the order number from your App Store receipt, and the developer will show you or delete the record held at RevenueCat. After deletion you may need to tap "Restore purchases" to have your pass recognized again. For payment records held by Apple, please ask Apple.

In the EEA, the United Kingdom and Switzerland, the legal bases are your consent for usage statistics and performance of a contract for purchase information. You also have the right to complain to the supervisory authority where you live.

The developer does not sell personal information or share it for targeted advertising, including as those terms are defined in California law.

## Children

ClosetCount does not knowingly collect personal information from children (under 13 in the United States, under 14 in South Korea, or the age set by law where you live). If you believe a child's information has been collected, please write, and it will be deleted right away.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

Yunhyung Nam · 123imyhnam123@gmail.com
