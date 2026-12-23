# MIOQ 개인정보 처리방침

시행일: 2026년 12월 23일

MIOQ는 Yunhyung Nam이 만든 아이폰·안드로이드 앱입니다. 이 문서는 앱을 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 적은 문장과 고른 사진은 휴대폰 안에만 저장되고 누구에게도 전송되지 않습니다. 앱을 고치는 데 쓰려고 익명 사용 통계를 보내고, 산 것을 확인하려고 구매 내역을 보냅니다.**

## 기기에만 남는 것

적은 원칙과 문장, 배경화면에 쓰려고 고른 사진, 스타일·글꼴·글자 크기 설정, 아침 알림 시간은 휴대폰 안의 앱 저장 공간에만 저장됩니다. 개발자나 다른 누구에게도 전송되지 않습니다. 앱에는 계정도, 로그인도 없습니다.

앱 잠금 암호는 원문이 아닌 해시로 이 기기에만 저장됩니다. Face ID와 안드로이드의 지문·얼굴 인식은 기기 운영체제가 처리하며, 앱은 얼굴이나 지문 정보에 접근하지 않습니다.

아이폰을 iCloud나 컴퓨터로 백업하면 이 데이터가 본인의 백업에 포함될 수 있으며, 그 백업은 Apple이 본인의 Apple 계정으로 관리합니다. 안드로이드에서 Google 백업을 켜 두었다면 이 데이터가 본인의 Google 계정 백업에 포함될 수 있으며, 그 백업은 Google이 관리합니다. 앱을 지우면 이 데이터도 휴대폰에서 지워집니다.

## 앱 밖에 보이는 문장

위젯, 잠금화면 배경화면, 아침 알림을 쓰면 적은 문장이 앱 밖에도 보입니다. 여기에 쓰는 글과 그림은 모두 휴대폰 안에서 만들어지며 서버로 보내지 않습니다. 잠금화면에 띄운 문장은 휴대폰을 보는 사람이면 누구나 읽을 수 있습니다. 앱 잠금을 켰다면 '앱 밖에서도 문장 보이기'를 켜기 전에는 어디에도 보이지 않습니다.

아이폰의 단축어 앱에서 MIOQ의 '오늘의 배경화면'을 쓰면 그날의 그림이 단축어로 전달되고, 그 뒤는 Apple의 단축어가 처리합니다. '오늘의 배경화면을 사진에 저장'을 누르면 사진 앱에 그림을 넣기 위한 권한만 요청하며, 가지고 있는 사진은 읽지 않습니다.

배경화면에 내 사진을 쓰면, 고른 사진 한 장만 앱 안에 복사해 두고 그 위에 글귀를 얹습니다. 사진은 기기의 사진 고르기 창으로 고르므로 앱은 다른 사진을 볼 수 없습니다. 다른 사진으로 바꾸면 전에 복사한 사진은 지워집니다. 카메라는 쓰지 않습니다.

## 구독과 평생 이용권

구독과 평생 이용권의 결제는 Apple(App Store)이나 Google(Google Play)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

산 것을 확인하기 위해 앱은 RevenueCat(RevenueCat, Inc., 미국)을 씁니다. 앱을 열거나, 이용권을 사거나, 복원할 때 다음 정보가 RevenueCat으로 전송됩니다.

- 구매 내역: 산 상품, 가격과 통화, 산 날짜, 끝나는 날짜와 갱신 여부(구독일 때)
- 설치마다 새로 만들어지는 임의의 식별자
- 운영체제와 앱의 버전, 언어, 국가 같은 기기 정보. RevenueCat은 IP 주소로 국가를 추정할 수 있습니다.

이 정보는 산 기능을 켜고 판매 현황을 집계하는 데만 쓰이며, 광고나 추적에 쓰이지 않습니다. 이름이나 이메일과 연결되지 않습니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 PostHog(PostHog, Inc., 미국 서버)로 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(처음 스타일 고르기, 예시 문장 고르기, 문장 추가, 하나씩 보기 시작, 스타일 변경과 고른 스타일 이름, 알림을 받을지 고른 것, 구독 화면을 본 것과 구매의 시작·완료·실패·복원과 고른 상품, 배경화면 켜기와 저장, 내 사진을 골랐다는 것, 앱 평가와 의견 보내기), 앱 설치·열기·닫기, 기기 종류·운영체제(iOS·Android) 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 적은 문장의 내용, 고른 사진, 이름·이메일·연락처 같은 개인 정보, 광고 식별자(IDFA, Android 광고 ID)
- PostHog는 대략적인 지역을 알기 위해 IP 주소를 쓸 수 있습니다. 안드로이드 앱은 PostHog가 이렇게 추정하지 않도록 설정되어 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하거나 다른 곳과 공유하지 않습니다.

## 알림

아침 알림은 휴대폰 안에서 예약되며, 알림을 위해 정보를 서버로 보내지 않습니다.

## 아동

MIOQ는 아동의 개인정보를 의도적으로 수집하지 않습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다.

## 문의

123imyhnam123@gmail.com

---

# MIOQ Privacy Policy

Effective date: December 23, 2026

MIOQ is an iPhone and Android app made by Yunhyung Nam. This policy explains what happens to your information when you use it.

**In short: what you write and the photo you choose stay on your phone and are never sent anywhere. The app sends anonymous usage statistics, to help improve it, and purchase history, to check what you bought.**

## What stays on your device

Your principles and notes, the photo you choose for your wallpaper, your style, font and text-size settings, and your morning reminder time are stored only in the app's storage on your phone. They are not sent to the developer or anyone else. There is no account and no sign-in.

The app lock passcode is stored only on this device, as a hash rather than the code itself. Face ID, and fingerprint or face unlock on Android, are handled by your phone's operating system; the app never accesses your face or fingerprint data.

If you back up your iPhone to iCloud or a computer, this data may be part of your own backup, which Apple manages under your Apple Account. On Android, if Google backup is turned on, this data may be part of your Google Account backup, which Google manages. Deleting the app deletes this data from your phone.

## Your words outside the app

If you use the widgets, the Lock Screen wallpaper or the morning reminder, what you write is also shown outside the app. The text and pictures for these are made on your phone and are never sent to a server. Anyone who can see your phone can read what is on its Lock Screen. If app lock is on, nothing is shown outside the app until you turn on "Show Outside the App".

If you use MIOQ's "Today's Wallpaper" action in the Shortcuts app on iPhone, that day's picture is handed to Shortcuts, and Apple's Shortcuts app takes it from there. If you tap "Save Today's Wallpaper to Photos", the app asks only for permission to add a picture; it cannot read the photos you already have.

If you use your own photo for the wallpaper, only the one photo you choose is copied into the app, and your words are placed on top of it. You pick it with your phone's own photo picker, so the app cannot see your other photos. Choosing a different photo deletes the earlier copy. The app does not use the camera.

## Subscriptions and lifetime access

Payments are handled by Apple (App Store) or Google (Google Play). Payment details such as card numbers are never passed to the app.

To check what you bought, the app uses RevenueCat (RevenueCat, Inc., United States). The following is sent to RevenueCat when you open the app, make a purchase or restore one.

- Purchase history: the product, its price and currency, the purchase date and, for a subscription, the expiry date and whether it renews
- A random identifier created for each install
- Device information such as operating system and app version, language and country. RevenueCat may use your IP address to estimate your country.

This is used only to unlock what you bought and to count purchases. It is not used for advertising or tracking, and it is not linked to your name or email.

## Usage statistics

To learn which features are used and improve the app, MIOQ sends anonymous usage statistics to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (choosing a first style, using an example sentence, adding a note, starting a review, changing the style and which style, whether you want reminders, viewing the subscription page, starting, completing, failing or restoring a purchase and which plan, turning on or saving a wallpaper, the fact that you chose your own photo, rating the app or sending feedback); app install, open and close; device information such as model, operating system (iOS or Android) version, app version and language; and a random identifier created for each install.
- What is never sent: the text you write, the photo you choose, personal details such as your name, email or contacts, and advertising identifiers (IDFA or the Android advertising ID).
- PostHog may use your IP address to estimate your approximate region. The Android app asks PostHog not to do this.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold or shared.

## Notifications

Morning reminders are scheduled on your phone. No information is sent to a server for them.

## Children

MIOQ does not knowingly collect personal information from children.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

123imyhnam123@gmail.com
