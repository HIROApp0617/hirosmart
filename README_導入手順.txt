HIROsmart（スマ足 v3.0 3D施工シミュレータ）導入・公開ガイド
============================================================

【同梱ファイル一覧】
  1. index.html          : HIROsmart 本体（PC・スマホ縦画面両対応＋承認制ゲート＋3D）
  2. firebase-config.js  : Firebase Realtime Database 設定ファイル（1回設定すればOK）
  3. manifest.json       : PWA（ホーム画面アプリ化）設定ファイル
  4. icon-192.png        : アプリアイコン（Android / ブラウザ用）
  5. icon-512.png        : アプリアイコン（高解像度用）
  6. apple-touch-icon.png: iPhone ホーム画面用アイコン
  7. firebase-rules.json : Firebase Realtime Database ルール設定例

【公開・スマホ導入の手順】
  1. GitHub（HIROApp0617 等）に新しいリポジトリ（例: hirosmart）を作成し、
     このフォルダの中身をすべてアップロードします。
  2. firebase-config.js を開き、ご自身の Firebase Realtime Database の設定値を貼り付けます。
     （Firebaseコンソールの「ルール」タブには firebase-rules.json の内容を反映）
  3. Settings → Pages → Branch: main で公開URLを発行します。
  4. iPhone（Safari）または Android（Chrome）でURLを開き、「ホーム画面に追加」を実行すると、
     HIROApp0617 フォルダと同じネイビー×ゴールド枠の「HIROsmart」アイコンで全画面起動します。

【運用・セキュリティ仕様】
  ・初期管理者PIN: 1900（ログイン後、右上「👑 承認管理」から変更可・全デバイス即時同期）
  ・一般ユーザー: 「新規承認申請」→ 管理者承認後にログイン可能（未承認時は3Dを起動しません）
  ・データ完全分離:
      - 管理者（admin_owner）の保存データ → 管理者のiPhone/iPad/PC間でのみ同期
      - ユーザーA の保存データ → ユーザーA自身の複数デバイス間でのみ同期
      - 管理者と一般ユーザー間、ユーザー同士で現場設定は共有されません。
  ・設計機密保護の補足:
      GitHubのPublicリポジトリに置くとHTMLソース自体は閲覧可能なため、特許出願前・NDA前の
      完全非公開運用を行う場合は、GitHubの「Privateリポジトリ」＋ Cloudflare Pages / Vercel
      （無料枠）経由でのデプロイを推奨します。
