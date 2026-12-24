# 필름카메라 개인정보 처리방침

시행일: 2026년 12월 24일

필름카메라는 Yunhyung Nam이 만든, 옛날 카메라 느낌으로 사진과 영상을 찍는 아이폰·안드로이드 앱입니다. 이 문서는 앱을 쓸 때 정보가 어떻게 다뤄지는지 설명합니다.

**요약: 찍은 사진과 영상, 영상의 소리는 개발자에게 보내지 않으며 기기에 저장됩니다. 앱을 고치는 데 쓰려고 익명 사용 통계만 보내며, 앱 설정에서 끌 수 있습니다.**

## 사진과 영상은 기기에 저장됩니다

찍은 사진과 영상, 영상에 담긴 소리, 찍은 시각, 롤과 즐겨찾기, 앱 설정은 기기 안의 앱 저장 공간에 저장됩니다. 사진과 영상에 옛날 카메라 느낌을 입히는 일도 모두 기기 안에서 이뤄집니다. 개발자는 이것을 받거나 볼 수 없습니다. 앱에는 계정도, 로그인도 없습니다.

- **원본:** 다시 만들 수 있도록 찍은 원본을 앱 안에 잠시 두었다가 지웁니다. 필름 사진의 원본은 보통 7일, 영상과 디카·즉석 사진의 원본은 보통 하루가 지난 뒤 지웁니다. 만들지 못한 것의 원본은 더 오래 남을 수 있습니다.
- **사진 앱에 저장:** 저장을 누르거나 자동 저장을 켰을 때만 사진 앱에 추가합니다. 사진 앱에서 다른 기기나 클라우드로 동기화하고 있다면 그 뒤는 해당 서비스가 처리합니다.
- **공유:** 직접 공유를 고를 때만 휴대폰의 공유 화면으로 넘깁니다.
- **위치:** 앱은 위치 권한을 쓰지 않으며, 만든 사진과 영상에 위치를 넣지 않습니다.

아이폰을 iCloud나 컴퓨터로 백업하면 사진과 영상을 포함한 앱 데이터가 본인의 백업에 포함될 수 있으며, 그 백업은 Apple이 본인의 Apple 계정으로 관리합니다. 안드로이드에서 Google 백업을 켜 두었다면 앱 설정이 본인의 Google 계정 백업에 포함될 수 있고, 새 기기로 직접 옮길 때는 사진과 영상도 함께 옮겨질 수 있습니다.

앱을 지우면 앱 안의 사진과 영상도 기기에서 지워집니다. 사진 앱에 저장한 것은 그대로 남습니다.

## 사용 통계

어떤 기능이 쓰이는지 알고 앱을 고치기 위해, 앱은 익명 사용 통계를 인터넷으로 PostHog(PostHog, Inc., 미국 서버)에 보냅니다.

- 보내는 것: 연 화면의 이름, 한 동작(시작 안내, 카메라 권한 허용 여부, 고른 카메라와 필름, 날짜 넣기 여부, 롤을 끝낸 것과 찍은 수·걸린 날의 구간, 영상을 찍은 것과 길이 구간·소리 여부, 사진을 만드는 데 걸린 시간 구간과 실패, 저장·공유·삭제와 그 수, 자동 저장과 설정 변경, 필름 가게를 본 것과 구매의 완료·실패·복원과 고른 상품), 앱 설치·업데이트·열기·닫기, 기기 종류·운영체제 버전·앱 버전·언어 같은 기기 정보, 설치마다 새로 만들어지는 임의의 식별자
- 보내지 않는 것: 사진, 영상, 소리, 찍은 시각, 이름·이메일·연락처, 광고 식별자(IDFA, Android 광고 ID)
- PostHog는 대략적인 지역을 알기 위해 IP 주소를 쓸 수 있습니다.

**끄는 방법:** 앱의 설정에서 '사용 통계 보내기'를 끄면 그때부터 보내지 않습니다. 꺼도 앱의 모든 기능을 그대로 쓸 수 있습니다.

이 통계는 광고나 다른 앱·웹사이트에 걸친 추적에 쓰이지 않으며, 판매하지 않습니다.

## 설정 파일

앱은 켤 때와 다시 열 때 GitHub(GitHub, Inc., 미국)에 올려 둔 작은 설정 파일을 받아, 업데이트 안내가 있는지와 정확한 시각을 확인합니다. 이때 사진이나 사용 기록은 보내지 않지만, 인터넷 연결의 특성상 GitHub이 IP 주소 같은 접속 정보를 받습니다.

## 구매

필름 구매의 결제는 Apple(App Store)이나 Google(Google Play)이 처리합니다. 카드 번호 같은 결제 수단 정보는 앱에 전달되지 않으며, 앱은 어떤 상품을 샀는지만 확인합니다.

## 권한

- **카메라:** 사진과 영상을 찍는 데 씁니다.
- **마이크(선택):** 영상에 소리를 담는 데 씁니다. 영상을 찍는 동안에만 녹음합니다. 허용하지 않아도 소리 없이 영상을 찍을 수 있습니다.
- **사진(선택):** 만든 사진과 영상을 사진 앱에 추가하는 데만 씁니다. 이미 있는 사진은 읽지 않습니다.

권한은 휴대폰의 설정에서 언제든 바꿀 수 있습니다.

## 아동

필름카메라는 아동의 개인정보를 의도적으로 수집하지 않습니다.

## 변경

이 방침이 바뀌면 새 시행일과 함께 이 페이지에 올립니다.

## 문의

123imyhnam123@gmail.com

---

# Film Camera Privacy Policy

Effective date: December 24, 2026

Film Camera is an iPhone and Android app made by Yunhyung Nam for taking photos and videos with the look of old cameras. This policy explains what happens to your information when you use it.

**In short: your photos, videos and their sound are stored on your device and are never sent to the developer. The app sends only anonymous usage statistics, to help improve it, and you can turn them off in the app's settings.**

## Your photos and videos are stored on your device

The photos and videos you take, the sound in your videos, the time they were taken, your rolls and favorites, and your settings are stored in the app's storage on your device. The old-camera look is also applied entirely on your device. The developer does not receive them and cannot see them. There is no account and no sign-in.

- **Originals:** the app keeps the original shot for a short time so it can be made again, then deletes it: usually after 7 days for film photos, and after one day for videos and for digital and instant camera photos. Originals of shots that could not be made may be kept longer.
- **Saving to your photo library:** photos and videos are added to your photo library only when you tap Save or turn on auto-save. If your photo library syncs to other devices or a cloud service, that service handles them from there.
- **Sharing:** items are handed to your phone's share sheet only when you choose to share them.
- **Location:** the app does not use the location permission and does not add a location to the photos and videos it makes.

If you back up your iPhone to iCloud or a computer, the app's data, including photos and videos, may be part of your own backup, which Apple manages under your Apple Account. On Android, if Google backup is turned on, the app's settings may be part of your Google Account backup, and photos and videos may be moved along when you transfer directly to a new device.

Deleting the app deletes the photos and videos inside it from your device. Anything saved to your photo library stays.

## Usage statistics

To learn which features are used and improve the app, Film Camera sends anonymous usage statistics over the internet to PostHog (PostHog, Inc., servers in the United States).

- What is sent: the names of screens you open; actions you take (the introduction, whether camera access was allowed, the camera and film you choose, whether the date stamp is on, finishing a roll with the number of shots and a range of days, recording a video with a range of its length and whether it has sound, a range of the time taken to make photos and any failure, saving, sharing and deleting and how many, auto-save and settings changes, viewing the film shop, and completing, failing or restoring a purchase and which product); app install, update, open and close; device information such as model, operating system version, app version and language; and a random identifier created for each install.
- What is never sent: your photos, videos or sound, the time they were taken, your name, email or contacts, and advertising identifiers (IDFA or the Android advertising ID).
- PostHog may use your IP address to estimate your approximate region.

**How to turn it off:** turn off "Share usage statistics" in the app's settings, and nothing more is sent from then on. Every feature keeps working.

These statistics are not used for advertising or for tracking you across other apps or websites, and they are not sold.

## Settings file

When you open or return to the app, it downloads a small settings file hosted on GitHub (GitHub, Inc., United States) to check for update notices and the correct time. No photos or usage records are sent, but as with any internet connection, GitHub receives connection information such as your IP address.

## Purchases

Payments for films are handled by Apple (App Store) or Google (Google Play). Payment details such as card numbers are never passed to the app; it only checks which products you bought.

## Permissions

- **Camera:** to take photos and videos.
- **Microphone (optional):** to record sound with your videos, only while you are filming. Without it, you can still record videos without sound.
- **Photos (optional):** only to add the photos and videos you made to your photo library. The app does not read the photos you already have.

You can change permissions at any time in your phone's settings.

## Children

Film Camera does not knowingly collect personal information from children.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

123imyhnam123@gmail.com

---

# フィルムカメラ プライバシーポリシー

施行日:2026年12月24日

フィルムカメラは、Yunhyung Nam が制作した、昔のカメラの雰囲気で写真と動画を撮る iPhone・Android アプリです。この文書は、アプリの利用時に情報がどのように扱われるかを説明します。

**要約:撮った写真と動画、動画の音声は端末に保存され、開発者に送信されることはありません。アプリの改善のために匿名の利用統計だけを送信し、アプリの設定でオフにできます。**

## 写真と動画は端末に保存されます

撮った写真と動画、動画の音声、撮影時刻、ロールとお気に入り、アプリの設定は、端末内のアプリの保存領域に保存されます。昔のカメラの雰囲気に仕上げる処理も、すべて端末内で行います。開発者が受け取ったり見たりすることはできません。アカウントもログインもありません。

- **元のデータ:** 作り直せるように、撮影した元のデータをアプリ内にしばらく残してから削除します。フィルム写真は通常7日後、動画とデジカメ・インスタントの写真は通常1日後に削除します。作れなかったものの元のデータは、より長く残ることがあります。
- **写真アプリへの保存:** 保存を押したとき、または自動保存をオンにしたときだけ、写真アプリに追加します。写真アプリをほかの端末やクラウドと同期している場合、その後の扱いは各サービスによります。
- **共有:** 自分で共有を選んだときだけ、端末の共有画面に渡します。
- **位置情報:** 位置情報の権限は使わず、作った写真と動画に位置情報を入れません。

iPhone を iCloud やコンピュータにバックアップすると、写真と動画を含むアプリのデータがご自身のバックアップに含まれることがあり、そのバックアップは Apple がご自身の Apple アカウントで管理します。Android で Google のバックアップをオンにしている場合、アプリの設定がご自身の Google アカウントのバックアップに含まれることがあり、新しい端末へ直接移すときは写真と動画も一緒に移ることがあります。

アプリを削除すると、アプリ内の写真と動画も端末から削除されます。写真アプリに保存したものは残ります。

## 利用統計

どの機能が使われているかを知り、アプリを改善するために、匿名の利用統計をインターネット経由で PostHog(PostHog, Inc.、米国のサーバー)に送信します。

- 送信するもの:開いた画面の名前、行った操作(はじめの案内、カメラの許可の有無、選んだカメラとフィルム、日付を入れるかどうか、ロールを終えたことと撮影枚数・かかった日数の区分、動画の撮影と長さの区分・音声の有無、写真を作るのにかかった時間の区分と失敗、保存・共有・削除とその数、自動保存と設定の変更、フィルムショップの表示、購入の完了・失敗・復元と選んだ商品)、アプリのインストール・更新・起動・終了、機種・OS のバージョン・アプリのバージョン・言語などの端末情報、インストールごとに新しく作られるランダムな識別子
- 送信しないもの:写真、動画、音声、撮影時刻、名前・メールアドレス・連絡先、広告識別子(IDFA、Android 広告 ID)
- PostHog は、おおよその地域を知るために IP アドレスを使うことがあります。

**オフにする方法:** アプリの設定で「利用状況を送信」をオフにすると、それ以降は送信しません。オフにしても、すべての機能をそのまま使えます。

この統計は、広告や、ほかのアプリ・ウェブサイトをまたぐ追跡には使わず、販売もしません。

## 設定ファイル

アプリは、起動したときと再び開いたときに、GitHub(GitHub, Inc.、米国)に置いた小さな設定ファイルを受け取り、更新のお知らせの有無と正しい時刻を確認します。写真や利用の記録は送信しませんが、インターネット接続の性質上、GitHub は IP アドレスなどの接続情報を受け取ります。

## 購入

フィルムの購入の決済は、Apple(App Store)または Google(Google Play)が処理します。カード番号などの支払い情報がアプリに渡されることはなく、アプリはどの商品を購入したかだけを確認します。

## 権限

- **カメラ:** 写真と動画を撮るために使います。
- **マイク(任意):** 動画に音声を入れるために使います。録音するのは動画の撮影中だけです。許可しなくても、音声なしで動画を撮れます。
- **写真(任意):** 作った写真と動画を写真アプリに追加するためだけに使います。すでにある写真は読み取りません。

権限は、端末の設定でいつでも変更できます。

## お子様について

フィルムカメラは、お子様の個人情報を意図的に収集しません。

## 変更

このポリシーを変更する場合は、新しい施行日とともにこのページに掲載します。

## お問い合わせ

123imyhnam123@gmail.com
