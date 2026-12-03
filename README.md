# 雀卓スコア

麻雀の点数・チップを卓上に表示し、成績を記録するウェブアプリです。

- 公開URL: https://quato-9646.github.io/jantaku-score/
- 4人麻雀・3人麻雀、音声での点数入力、成績データ、部屋コードによる共有に対応
- 部屋のデータは部屋コードから作った鍵で暗号化して Firebase（Firestore）に保存します
- `firestore.rules` は Firestore のセキュリティルールです（Firebaseコンソールに貼り付けて使います）
