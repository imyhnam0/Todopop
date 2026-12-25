# 필름카메라 개인정보 처리방침

시행일: 2026년 12월 25일

필름카메라는 Yunhyung Nam(이하 '개발자')이 만든, 옛날 카메라 느낌으로 사진과 영상을 찍는 아이폰 앱입니다. 이 문서는 앱을 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 찍은 사진과 영상, 영상의 소리는 휴대폰의 사진 앱에 저장되며 개발자에게 보내지 않습니다. 앱을 고치는 데 쓰는 익명 사용 통계(앱 설정에서 끌 수 있고, 유럽에서는 켠 경우에만 보냅니다)와, 이용권을 확인하는 데 필요한 구매 정보만 보냅니다. 광고도, 정보 판매도 없습니다.**

## 사진과 영상은 휴대폰의 사진 앱에 저장됩니다

사진과 영상을 찍으면 앱이 바로 휴대폰의 사진 앱에 하나씩 저장합니다. 앱 안에는 방금 찍은 것 하나와 앱 설정만 남습니다. 사진과 영상에 옛날 카메라 느낌을 입히는 일도 모두 기기 안에서 이뤄집니다. 개발자는 이것을 받거나 볼 수 없습니다. 앱에는 계정도, 로그인도 없습니다.

- **앱 안에 남는 것:** 찍은 원본은 만드는 동안만 앱 안에 두고, 사진 앱에 저장하면 바로 지웁니다. 방금 찍은 것 하나는 크게 보고 공유할 수 있도록 남겨 두었다가 다음 것을 저장한 뒤 지웁니다.
- **저장하지 못했을 때:** 사진 추가를 허용하지 않았거나 저장 공간이 모자라면 지우지 않고 앱 안에 둡니다. 저장할 수 있게 되면 사진 앱에 저장하고 앱에서 지웁니다.
- **사진 앱의 동기화:** 사진 앱을 다른 기기나 클라우드로 동기화하고 있다면 그 뒤는 해당 서비스가 처리합니다.
- **공유:** 직접 공유를 고를 때만 휴대폰의 공유 화면으로 넘깁니다.
- **위치:** 앱은 위치 권한을 쓰지 않으며, 만든 사진과 영상에 위치를 넣지 않습니다.

아이폰을 iCloud나 컴퓨터로 백업하면 앱 안에 남아 있는 사진과 영상을 포함한 앱 데이터가 본인의 백업에 포함될 수 있으며, 그 백업은 Apple이 본인의 Apple 계정으로 관리합니다.

앱을 지우면 앱 안에 남아 있던 것도 지워집니다. 사진 앱에 저장한 것은 그대로 남습니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(시작 안내, 카메라 권한 허용 여부, 고른 카메라와 필름, 처음 찍은 것, 카메라마다 찍은 사진과 영상의 수, 영상의 길이 구간·소리 여부, 만들거나 저장하지 못한 것과 그 이유, 공유한 것, 설정 변경, 이용권 화면을 본 것과 연 곳, 이용권 없이 셔터를 누른 것, 구매의 시작·완료·취소·실패·복원과 고른 이용권·무료 체험 여부, 앱 평가 창을 부르거나 '앱 평가하기'를 누른 것), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 사진, 영상, 소리, 찍은 시각, 이름·이메일·연락처, 광고 식별자(IDFA)
- IP 주소로 지역을 알아내지 않도록 설정했습니다. 다만 인터넷 연결의 특성상 PostHog가 접속할 때의 IP 주소를 받습니다.

**끄는 방법:** 앱의 설정에서 '사용 통계 보내기'를 끄면 그때부터 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

**유럽경제지역(EEA), 영국, 스위스:** 휴대폰의 지역이 이곳이면 '사용 통계 보내기'가 처음부터 꺼져 있습니다. 직접 켠 경우에만 보내며, 언제든 다시 끌 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 설정 파일

앱은 켤 때와 다시 열 때 GitHub(GitHub, Inc., 미국)에 올려 둔 작은 설정 파일을 받아, 업데이트 안내가 있는지와 정확한 시각을 확인합니다. 이때 사진이나 사용 기록은 보내지 않지만, 인터넷 연결의 특성상 GitHub이 IP 주소 같은 접속 정보를 받습니다.

## 구매

이용권(연간·월간 구독, 평생)의 결제는 Apple(App Store)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않습니다.

이용권이 있는지 확인하기 위해 앱은 RevenueCat(RevenueCat, Inc., 미국)을 씁니다.

- RevenueCat이 받는 것: App Store의 구매 기록(고른 이용권, 가격과 통화, 산 때와 끝나는 때, 체험·갱신·해지·환불 여부), RevenueCat이 만든 임의의 식별자, 기기 종류·운영체제 버전·앱 버전·언어·스토어 국가, 접속할 때의 IP 주소
- 보내지 않는 것: 사진, 영상, 소리, 이름·이메일·연락처, 사용 통계에 쓰는 식별자

이 정보는 이용권을 확인하고 되찾는 데, 그리고 판매 현황을 아는 데만 씁니다. 이용권을 확인하는 데 필요하므로 '사용 통계 보내기'를 꺼도 보냅니다.

## 권한

- **카메라:** 사진과 영상을 찍는 데 씁니다.
- **마이크(선택):** 영상에 소리를 담는 데 씁니다. 영상을 찍는 동안에만 녹음합니다. 허용하지 않아도 소리 없이 영상을 찍을 수 있습니다.
- **사진:** 찍은 사진과 영상을 사진 앱에 추가하는 데만 씁니다. 이미 있는 사진은 읽지 않습니다. 허용하지 않아도 찍을 수 있지만, 허용할 때까지 찍은 것이 앱 안에만 남습니다.

권한은 휴대폰의 설정에서 언제든 바꿀 수 있습니다.

## 정보를 처리하는 곳과 국외 이전

개발자는 아래 회사에 정보 처리를 맡깁니다. 모두 미국에 있으며, 앱을 쓸 때 암호화된 인터넷 연결로 보냅니다. 이 밖의 곳에는 법에 따른 요청이 있을 때가 아니면 정보를 제공하지 않습니다.

| 받는 곳(연락처) | 보내는 정보 | 쓰는 목적 | 보관 기간 |
|---|---|---|---|
| PostHog, Inc. (privacy@posthog.com) | 위의 사용 통계 | 앱을 고치는 데 필요한 통계 | PostHog의 보관 기간(요금제에 따라 1년에서 최대 7년)이 지나면 삭제 |
| RevenueCat, Inc. (compliance@revenuecat.com) | 위의 구매 정보 | 이용권 확인과 복원, 판매 현황 | 이용권을 제공하는 동안. 삭제를 요청하면 지체 없이 삭제 |
| GitHub, Inc. (privacy@github.com) | IP 주소 같은 접속 정보 | 설정 파일 내려받기 | GitHub의 방침에 따름 |

**원하지 않을 때:** 사용 통계는 앱의 설정에서 끌 수 있고, 꺼도 불이익이 없습니다. 구매 확인과 설정 파일은 앱이 돌아가는 데 꼭 필요해 따로 끌 수 없습니다. 원하지 않으면 앱을 지우고 아래 이메일로 삭제를 요청해 주세요.

유럽경제지역·영국·스위스에서 미국으로 보내는 정보에는 각 회사가 제공하는 표준계약조항(SCC) 같은 보호 장치가 적용됩니다.

## 보관과 파기

- 앱 안에 있는 것은 앱을 지우면 함께 지워집니다.
- 위의 회사에 있는 정보는 표에 적은 기간이 지나거나 삭제 요청을 받으면 되살릴 수 없게 지웁니다.
- 개발자가 이용자의 정보를 따로 옮겨 두지 않습니다. 정보는 권한이 있는 개발자만 볼 수 있는 계정으로 관리합니다.

## 이용자의 권리

내 정보를 보거나, 고치거나, 지우거나, 처리를 멈추거나, 동의를 거두어 달라고 언제든 요청할 수 있습니다. 요청해도 불이익은 없습니다.

- **사용 통계:** 앱의 설정에서 바로 끌 수 있습니다. 이름이나 이메일과 이어져 있지 않아, 이미 보낸 통계 가운데 어느 것이 누구의 것인지는 개발자도 알 수 없습니다.
- **구매 기록:** 아래 이메일로 App Store 영수증의 주문 번호를 알려 주시면 RevenueCat에 있는 기록을 찾아 보여 드리거나 지웁니다. 기록을 지우면 '구매 복원'을 눌러 이용권을 다시 확인해야 할 수 있습니다. Apple이 가진 결제 기록은 Apple에 요청해 주세요.

유럽경제지역·영국·스위스에서 정보를 처리하는 근거는 사용 통계는 동의, 구매 정보는 계약의 이행, 설정 파일은 앱을 안전하게 제공할 정당한 이익입니다. 사는 곳의 감독 기관에 민원을 낼 수도 있습니다.

대한민국에서는 개인정보침해 신고센터(privacy.kisa.or.kr, 국번 없이 118)나 개인정보 분쟁조정위원회(kopico.go.kr, 1833-6972)에 도움을 받을 수 있습니다.

개발자는 개인정보를 판매하지 않고, 맞춤 광고를 위해 공유하지도 않습니다.

## 아동

필름카메라는 아동(대한민국 만 14세 미만, 미국 만 13세 미만, 그 밖에는 그 나라의 법이 정한 나이)의 개인정보를 의도적으로 수집하지 않습니다. 아동의 정보가 모였다고 생각되면 알려 주세요. 바로 지우겠습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다.

## 개인정보 보호책임자와 문의

Yunhyung Nam · 123imyhnam123@gmail.com

---

# Film Camera Privacy Policy

Effective date: December 25, 2026

Film Camera is an iPhone app made by Yunhyung Nam ("the developer") for taking photos and videos with the look of old cameras. This policy explains what happens to your information when you use it.

**In short: your photos, videos and their sound are saved to your iPhone's Photos app and are never sent to the developer. The app sends only anonymous usage statistics, which help improve it (you can turn them off in the app's settings, and in Europe they are sent only if you turn them on), and the purchase information needed to check your pass. There are no ads, and your information is not sold.**

## Your photos and videos are saved to your Photos app

As soon as you take a photo or video, the app saves it to your iPhone's Photos app, one item per shot. Only the latest shot and your settings stay in the app. The old-camera look is also applied entirely on your device. The developer does not receive your photos and videos and cannot see them. There is no account and no sign-in.

- **What stays in the app:** the original shot is kept only while the photo or video is being made, and is deleted once it is saved to your Photos app. The latest shot is kept so you can view and share it, and is deleted after the next one is saved.
- **If saving is not possible:** if you have not allowed adding photos, or storage is full, the shot is kept in the app instead of being deleted. Once it can be saved, it is saved to your Photos app and removed from the app.
- **Photos sync:** if your photo library syncs to other devices or a cloud service, that service handles your items from there.
- **Sharing:** items are handed to your iPhone's share sheet only when you choose to share them.
- **Location:** the app does not use the location permission and does not add a location to the photos and videos it makes.

If you back up your iPhone to iCloud or a computer, the app's data, including any photos and videos still in the app, may be part of your own backup, which Apple manages under your Apple Account.

Deleting the app also deletes anything still inside it. Anything saved to your Photos app stays.

## Usage statistics

To learn which features are used and improve the app, Film Camera sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (the introduction, whether camera access was allowed, the camera and film you choose, your first shot, the number of photos and videos taken with each camera, a range of each video's length and whether it has sound, failures to make or save a shot and the reason, sharing, settings changes, viewing the pass screen and where it was opened from, pressing the shutter without a pass, starting, completing, canceling, failing or restoring a purchase, with the plan and whether it is a free trial, and asking for or tapping the app rating); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: your photos, videos or sound, the time they were taken, your name, email or contacts, and the advertising identifier (IDFA).
- The app is set not to work out your region from your IP address. As with any internet connection, PostHog still receives the IP address you connect from.

**How to turn it off:** turn off "Share usage statistics" in the app's settings, and nothing more is sent from then on. Every feature keeps working.

**European Economic Area (EEA), United Kingdom and Switzerland:** if your iPhone's region is set to one of these, "Share usage statistics" is off from the start. Statistics are sent only if you turn it on yourself, and you can turn it off again at any time.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Settings file

When you open or return to the app, it downloads a small settings file hosted on GitHub (GitHub, Inc., United States) to check for update notices and the correct time. No photos or usage records are sent, but as with any internet connection, GitHub receives connection information such as your IP address.

## Purchases

Payments for passes (yearly and monthly subscriptions, and lifetime) are handled by Apple (App Store). Payment details such as card numbers are never passed to the app.

The app uses RevenueCat (RevenueCat, Inc., United States) to check whether you have a pass.

- What RevenueCat receives: your purchase record from the App Store (the plan, price and currency, when it was bought and when it ends, and whether it is a trial, renewed, canceled or refunded); a random identifier created by RevenueCat; device model, operating system version, app version, language and store country; and the IP address you connect from.
- What is never sent: your photos, videos or sound, your name, email or contacts, and the identifier used for usage statistics.

This information is used only to check and restore your pass and to understand sales. Because it is needed to check your pass, it is sent even when "Share usage statistics" is off.

## Permissions

- **Camera:** to take photos and videos.
- **Microphone (optional):** to record sound with your videos, only while you are filming. Without it, you can still record videos without sound.
- **Photos:** only to add the photos and videos you take to your Photos app. The app does not read the photos you already have. You can shoot without it, but your shots stay only in the app until you allow it.

You can change permissions at any time in your iPhone's settings.

## Who processes the information, and transfers abroad

The developer relies on the companies below. All are in the United States, and information is sent over an encrypted internet connection while you use the app. It is not given to anyone else unless the law requires it.

| Recipient (contact) | Information | Purpose | How long it is kept |
|---|---|---|---|
| PostHog, Inc. (privacy@posthog.com) | The usage statistics described above | Statistics for improving the app | Deleted after PostHog's retention period (from 1 year up to 7 years, depending on the plan) |
| RevenueCat, Inc. (compliance@revenuecat.com) | The purchase information described above | Checking and restoring passes, understanding sales | While passes are offered. Deleted without delay if you ask |
| GitHub, Inc. (privacy@github.com) | Connection information such as your IP address | Downloading the settings file | Under GitHub's own policy |

**If you do not want this:** you can turn off usage statistics in the app's settings without losing anything. Purchase checks and the settings file are needed for the app to work and cannot be turned off separately. If you do not want them, delete the app and ask for deletion at the email address below.

For information sent from the EEA, the United Kingdom or Switzerland to the United States, safeguards offered by these companies, such as standard contractual clauses (SCCs), apply.

## Keeping and deleting information

- Anything inside the app is deleted when you delete the app.
- Information held by the companies above is permanently deleted after the period shown in the table, or when you ask for it to be deleted.
- The developer keeps no separate copies. The information can be reached only through accounts to which the developer alone has access.

## Your rights

You can ask at any time to see, correct or delete your information, to stop its processing, or to withdraw your consent. Asking has no downside for you.

- **Usage statistics:** turn them off in the app's settings. They are not connected to a name or email, so the developer cannot tell whose statistics are whose.
- **Purchase record:** write to the email address below with the order number from your App Store receipt, and the developer will show you or delete the record held at RevenueCat. After deletion you may need to tap "Restore purchases" to have your pass recognized again. For payment records held by Apple, please ask Apple.

In the EEA, the United Kingdom and Switzerland, the legal bases are your consent for usage statistics, performance of a contract for purchase information, and the legitimate interest of providing a safe, working app for the settings file. You also have the right to complain to the supervisory authority where you live.

The developer does not sell personal information or share it for targeted advertising, including as those terms are defined in California law.

## Children

Film Camera does not knowingly collect personal information from children (under 13 in the United States, under 14 in South Korea, or the age set by law where you live). If you believe a child's information has been collected, please write, and it will be deleted right away.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

Yunhyung Nam · 123imyhnam123@gmail.com

---

# フィルムカメラ プライバシーポリシー

施行日:2026年12月25日

フィルムカメラは、Yunhyung Nam(以下「開発者」)が制作した、昔のカメラの雰囲気で写真と動画を撮る iPhone アプリです。この文書は、アプリの利用時に情報がどのように扱われるかを説明します。

**要約:撮った写真と動画、動画の音声は iPhone の写真アプリに保存され、開発者に送信されることはありません。送信するのは、アプリの改善に使う匿名の利用統計(アプリの設定でオフにできます。ヨーロッパでは、ご自身でオンにした場合だけ送信します)と、利用券の確認に必要な購入情報だけです。広告はなく、情報の販売もしません。**

## 写真と動画は写真アプリに保存されます

写真や動画を撮ると、アプリはすぐに iPhone の写真アプリへひとつずつ保存します。アプリの中に残るのは、直前に撮ったものひとつとアプリの設定だけです。昔のカメラの雰囲気をつける処理も、すべて端末の中で行います。開発者が写真や動画を受け取ったり、見たりすることはできません。アカウントもログインもありません。

- **アプリの中に残るもの:** 撮った原本は、仕上げる間だけアプリの中に置き、写真アプリに保存したらすぐに削除します。直前に撮ったものひとつは、大きく見たり共有したりできるように残し、次のものを保存した後に削除します。
- **保存できなかったとき:** 写真の追加を許可していない場合や空き容量が足りない場合は、削除せずにアプリの中に置きます。保存できるようになったら、写真アプリに保存してアプリから削除します。
- **写真アプリの同期:** 写真アプリをほかの端末やクラウドと同期している場合、その後の扱いは各サービスによります。
- **共有:** ご自身で共有を選んだときだけ、iPhone の共有画面に渡します。
- **位置情報:** 位置情報の権限は使わず、作った写真や動画に位置情報を入れません。

iPhone を iCloud やパソコンにバックアップすると、アプリの中に残っている写真や動画を含むアプリのデータが、ご自身のバックアップに含まれることがあります。そのバックアップは、Apple がご自身の Apple Account で管理します。

アプリを削除すると、アプリの中に残っていたものも削除されます。写真アプリに保存したものはそのまま残ります。

## 利用統計

どの機能が使われているかを知り、アプリを改善するために、アプリは匿名の利用統計をインターネット経由で PostHog(PostHog, Inc.、米国のサーバー)に送信します。

- 送信するもの:開いた画面の名前、行った操作(はじめの案内、カメラの許可の有無、選んだカメラとフィルム、はじめて撮ったこと、カメラごとに撮った写真と動画の数、動画の長さの区分と音声の有無、仕上げや保存に失敗したこととその理由、共有、設定の変更、利用券の画面を見たことと開いた場所、利用券なしでシャッターを押したこと、購入の開始・完了・キャンセル・失敗・復元と、選んだ利用券・無料体験の有無、アプリの評価画面を呼び出したこと・「アプリを評価」を押したこと)、アプリのインストール・更新・起動・終了、機種・OS のバージョン・アプリのバージョン・言語などの端末情報、インストールごとに新しく作られるランダムな識別子
- 送信しないもの:写真、動画、音声、撮影時刻、名前・メールアドレス・連絡先、広告識別子(IDFA)
- IP アドレスから地域を割り出さないように設定しています。ただし、インターネット接続の性質上、PostHog は接続時の IP アドレスを受け取ります。

**オフにする方法:** アプリの設定で「利用状況を送信」をオフにすると、その時点から送信しません。オフにしても、すべての機能をそのまま使えます。

**欧州経済領域(EEA)・英国・スイス:** iPhone の地域がこれらの国の場合、「利用状況を送信」は最初からオフになっています。ご自身でオンにした場合だけ送信し、いつでもオフに戻せます。

この統計は、広告や、ほかのアプリ・ウェブサイトをまたぐ追跡には使わず、販売もしません。

## 設定ファイル

アプリは、起動したときと再び開いたときに、GitHub(GitHub, Inc.、米国)に置いた小さな設定ファイルを受け取り、更新のお知らせの有無と正しい時刻を確認します。写真や利用の記録は送信しませんが、インターネット接続の性質上、GitHub は IP アドレスなどの接続情報を受け取ります。

## 購入

利用券(年間・月間の定期購入、買い切り)の決済は、Apple(App Store)が処理します。カード番号などの支払い情報がアプリに渡されることはありません。

利用券の有無を確認するために、アプリは RevenueCat(RevenueCat, Inc.、米国)を使います。

- RevenueCat が受け取るもの:App Store の購入記録(選んだ利用券、価格と通貨、購入日時と終了日時、体験・更新・解約・返金の状態)、RevenueCat が作るランダムな識別子、機種・OS のバージョン・アプリのバージョン・言語・ストアの国、接続時の IP アドレス
- 送信しないもの:写真、動画、音声、名前・メールアドレス・連絡先、利用統計に使う識別子

この情報は、利用券の確認と復元、販売状況の把握にだけ使います。利用券の確認に必要なため、「利用状況を送信」をオフにしても送信します。

## 権限

- **カメラ:** 写真と動画を撮るために使います。
- **マイク(任意):** 動画に音声を入れるために使います。録音するのは動画の撮影中だけです。許可しなくても、音声なしで動画を撮れます。
- **写真:** 撮った写真と動画を写真アプリに追加するためだけに使います。すでにある写真は読み取りません。許可しなくても撮れますが、許可するまで撮ったものはアプリの中にだけ残ります。

権限は、iPhone の設定でいつでも変更できます。

## 情報を取り扱う会社と国外への移転

開発者は、次の会社に情報の取り扱いを委託しています。いずれも米国にあり、アプリの利用時に暗号化された通信で送信します。法令に基づく求めがある場合を除き、これ以外に情報を提供しません。

| 受け取る会社(連絡先) | 送信する情報 | 目的 | 保存期間 |
|---|---|---|---|
| PostHog, Inc.(privacy@posthog.com) | 上記の利用統計 | アプリ改善のための統計 | PostHog の保存期間(プランにより1年から最長7年)が過ぎると削除 |
| RevenueCat, Inc.(compliance@revenuecat.com) | 上記の購入情報 | 利用券の確認と復元、販売状況の把握 | 利用券を提供している間。削除の求めがあれば速やかに削除 |
| GitHub, Inc.(privacy@github.com) | IP アドレスなどの接続情報 | 設定ファイルの受け取り | GitHub の方針による |

**希望しない場合:** 利用統計はアプリの設定でオフにでき、オフにしても不利益はありません。購入の確認と設定ファイルはアプリの動作に必要なため、個別にオフにすることはできません。希望しない場合は、アプリを削除し、下記のメールアドレスに削除をご依頼ください。

EEA・英国・スイスから米国に送信する情報には、各社が提供する標準契約条項(SCC)などの保護措置が適用されます。

## 保存と削除

- アプリの中にあるものは、アプリを削除すると一緒に削除されます。
- 上記の会社にある情報は、表の期間が過ぎるか、削除のご依頼を受けると、復元できない形で削除します。
- 開発者が情報を別に保管することはありません。情報は、開発者だけがアクセスできるアカウントで管理しています。

## ご自身の権利

ご自身の情報の確認、訂正、削除、取り扱いの停止、同意の撤回を、いつでも求めることができます。それによる不利益はありません。

- **利用統計:** アプリの設定ですぐにオフにできます。名前やメールアドレスと結びついていないため、送信済みの統計が誰のものかは開発者にも分かりません。
- **購入記録:** App Store の領収書にある注文番号を下記のメールアドレスにお知らせいただければ、RevenueCat にある記録をお見せするか、削除します。削除した後は、「購入を復元」を押して利用券を確認し直す必要がある場合があります。Apple が保有する決済記録については、Apple にお問い合わせください。

EEA・英国・スイスでの取り扱いの根拠は、利用統計は同意、購入情報は契約の履行、設定ファイルはアプリを安全に提供するという正当な利益です。お住まいの国の監督機関に申し立てることもできます。

開発者は個人情報を販売せず、ターゲティング広告のために共有することもありません。

## お子様について

フィルムカメラは、お子様(米国では13歳未満、韓国では14歳未満、その他の国では法令で定める年齢)の個人情報を意図的に収集しません。お子様の情報が集められたと思われる場合は、ご連絡ください。すぐに削除します。

## 変更

このポリシーを変更する場合は、新しい施行日とともにこのページに掲載します。

## お問い合わせ

Yunhyung Nam · 123imyhnam123@gmail.com
