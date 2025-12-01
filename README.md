## 写真付き絵日記サイト（Laravel + Vue.js デモ）

このリポジトリは、Laravel をバックエンド API、Vue.js をフロントエンドとして利用した **写真付き絵日記サイト** のデモ実装です。

日々の出来事を文章と写真で記録し、カレンダー感覚で振り返ることができるシンプルな構成を目指しています。

---

## 機能概要

- **絵日記一覧表示**
  - 日付の新しい順に絵日記を一覧表示します。
  - サムネイル画像とタイトル、投稿日が一目で分かるようになっています。
- **絵日記の新規作成**
  - タイトル・本文・日付・写真（1枚）を登録できます。
- **絵日記の編集**
  - 登録済みの絵日記を編集できます（写真も差し替え可能）。
- **絵日記の削除**
  - 不要になった絵日記を削除できます。
- **レスポンシブ対応**
  - スマートフォンと PC のどちらでも閲覧・投稿しやすいレイアウトを意識しています。

---

## 技術構成

- **バックエンド**
  - Laravel（API サーバ）
  - RESTful API（`/api/diaries`）
  - 画像アップロード（`storage/app/public` 配下）
  - フォームリクエストを使ったバリデーション
  - API リソースを利用したレスポンス整形
- **フロントエンド**
  - Vue.js 3 + Vite
  - Composition API（`<script setup>` 構文）
  - Axios による API 通信
  - コンポーネント分割とシンプルなサービス層（API ラッパ）

バックエンドとフロントエンドは HTTP を通した API 連携により疎結合な構成になっており、将来的な UI の差し替えやモバイルアプリからの利用にも対応しやすい設計です。

---

## セットアップ手順（環境構築）

このリポジトリは、**Laravel アプリケーション本体がリポジトリ直下に置かれている構成**を想定しています。  
以下の手順を、上から順番に実行していただくと、ローカル環境でアプリを起動できます。

### 0. 必要なソフトウェア

あらかじめ、次のソフトウェアをインストールしておいてください。

- PHP 8.1 以上
- Composer
- Node.js / npm
- Git

WSL(Ubuntu) 環境の例（PHP と Composer の導入）:

```bash
sudo apt update
sudo apt install -y php-cli unzip git

# Composer インストール（まだ入っていない場合）
cd ~
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
rm composer-setup.php

composer --version  # バージョンが表示されればOK
```

Node.js / npm については、`nvm` などを使ってインストールしておくと便利です。

---

### 1. リポジトリのクローン

GitHub 上のリポジトリをローカルにクローンします。

```bash
cd ~/work                 # お好きな作業ディレクトリ
git clone https://github.com/あなたのアカウント名/laravel_demo.git
cd laravel_demo           # ここが Laravel アプリケーションのルートになります
```

以降は、このディレクトリ（`laravel_demo`）をカレントディレクトリとして作業します。

---

### 2. PHP 依存パッケージのインストール

`composer.json` が置かれているディレクトリで、次のコマンドを実行します。

```bash
composer install
```

初回はライブラリのダウンロードに少し時間がかかります。

---

### 3. 環境変数ファイル（.env）の作成とアプリケーションキーの生成

Laravel では、`.env` ファイルにデータベース接続情報などを記載します。

```bash
cp .env.example .env
php artisan key:generate
```

その後、エディタで `.env` を開き、次のような項目を自分の環境に合わせて設定します（例）:

- `APP_URL`
- `DB_CONNECTION` / `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD`

ローカル開発だけであれば、SQLite を使うのも簡単です（`DB_CONNECTION=sqlite` など）。

---

### 4. データベースのマイグレーション

マイグレーションを実行して、絵日記用のテーブル（`diaries`）などを作成します。

```bash
php artisan migrate
```

エラーが出る場合は、`.env` のデータベース設定を再確認してください。

---

### 5. 画像保存用ストレージの公開

アップロードした写真をブラウザから参照できるように、ストレージへのシンボリックリンクを作成します。

```bash
php artisan storage:link
```

このコマンドにより、`storage/app/public` 配下のファイルが `public/storage` から参照できるようになります。

---

### 6. Node.js 依存パッケージのインストール

フロントエンド（Vue.js + Vite）の依存パッケージをインストールします。

```bash
npm install
```

`node_modules` フォルダが生成されれば成功です。

---

### 7. 開発サーバの起動

開発中は、**Laravel のサーバ**と**Vite の開発サーバ**を同時に立ち上げておきます。

```bash
# ターミナル1: Laravel の HTTP サーバ
php artisan serve      # 通常は http://127.0.0.1:8000 で待ち受け

# ターミナル2: Vite の開発サーバ
npm run dev
```

ブラウザで `http://localhost:8000` にアクセスすると、Vue.js で構築された写真付き絵日記の画面が表示されます。

---

### 8. テストの実行

バックエンドの振る舞いを確認するためのフィーチャテストを用意しています（`tests/Feature/DiaryApiTest.php`）。  
以下を実行すると、自動テストが走ります。

```bash
php artisan test
```

テストでは、絵日記 API の以下のユースケースをカバーしています。

- 絵日記一覧の取得
- 絵日記の新規作成（画像アップロード含む）
- 絵日記の更新
- 絵日記の削除

テストがすべて成功することで、主要な機能が正しく動作していることを確認できます。

---

## 主なディレクトリ／ファイル構成

バックエンド（Laravel 側）の主な追加ファイル:

- `app/Models/Diary.php`  
  絵日記を表す Eloquent モデルです。
- `app/Http/Controllers/Api/DiaryController.php`  
  絵日記に関する API エンドポイントを提供するコントローラです。
- `app/Http/Requests/StoreDiaryRequest.php`  
  絵日記の新規作成時のバリデーションロジックをまとめたフォームリクエストです。
- `app/Http/Requests/UpdateDiaryRequest.php`  
  絵日記の更新時のバリデーションロジックをまとめたフォームリクエストです。
- `app/Http/Resources/DiaryResource.php`  
  API レスポンスの形を定義するリソースクラスです。
- `database/migrations/2025_12_01_000000_create_diaries_table.php`  
  絵日記テーブルを作成するマイグレーションです。
- `routes/api.php`  
  `/api/diaries` 向けの REST API ルートを定義します。
- `routes/web.php`  
  シングルページアプリケーション用のトップページルートを定義します。

フロントエンド（Vue.js 側）の主なファイル:

- `resources/views/app.blade.php`  
  Vue アプリケーションをマウントするためのシンプルな Blade テンプレートです。
- `resources/js/app.js`  
  Vue アプリケーションのエントリポイントです。
- `resources/js/App.vue`  
  全体レイアウトと画面構成を担うルートコンポーネントです。
- `resources/js/components/DiaryList.vue`  
  絵日記の一覧表示コンポーネントです。
- `resources/js/components/DiaryForm.vue`  
  新規作成・編集で使用するフォームコンポーネントです。
- `resources/js/components/DiaryDetail.vue`  
  絵日記 1 件分の詳細表示コンポーネントです。
- `resources/js/services/diaryApi.js`  
  絵日記 API への通信処理をまとめたサービスモジュールです。
- `vite.config.js`  
  Vue.js を利用するための Vite 設定です。

---

## 設計上のポイント

- **疎結合な構成**
  - バックエンドは REST API として絵日記データの入出力のみに責務を限定しています。
  - フロントエンドは API を叩くサービス層（`services/diaryApi.js`）を介してデータ取得・更新を行い、UI コンポーネントは描画とユーザー操作にのみ集中するようにしています。
- **可読性の重視**
  - メソッド名・変数名はできるだけ用途が伝わるような名前を付けています。
  - コントローラクラスやフォームリクエスト、Vue コンポーネント内には、日本語による簡潔で丁寧なコメントを付与し、意図が分かりやすいようにしています。
- **拡張性**
  - 将来的にタグ機能やユーザー認証機能を追加しやすいよう、モデル・コントローラ・リソースなどの責務を分けて実装しています。

---

## セキュリティと認証について

- このデモでは、学習用に絵日記 API をオープンなエンドポイントとして実装しています。
- 本番運用を想定する場合は、以下のような点を検討してください。
  - 認証機構（例：Laravel Sanctum や Passport）を導入し、ユーザーごとに絵日記を紐付ける。
  - 更新・削除操作に対するアクセス制御（ポリシー・ゲート）を設定する。
  - 画像アップロード先の容量・拡張子・サイズ上限など、より詳細な制限を加える。

Laravel の `api` ルートグループは、標準では CSRF トークン検証が無効化された stateless API 向けの設定となっているため、
このサンプルのように同一オリジンのフロントエンドから REST API を叩く構成でも、そのまま利用することができます。

---

## 今後の拡張例

- カレンダー表示機能（カレンダー UI 上から日付を選択して絵日記を閲覧）
- タグやカテゴリ機能（旅行・日常・仕事など）
- 認証機能の追加（自分だけの絵日記、または家族で共有する絵日記）
- 画像のリサイズやサムネイル自動生成処理

これらを追加する際も、既存の API と Vue コンポーネントを拡張しやすいようにシンプルな構成を心がけています。


