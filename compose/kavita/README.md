# kavita

Kavita 0.9.1 系。電子書籍 (epub / pdf) と漫画 (cbz / cbr / zip / 画像フォルダ) の
リーダーサーバー。構成の意図は `compose.yaml` と `backup.conf` のコメントに書いてある。

## 初期セットアップ

```sh
mkdir -p ~/books        # 本の置き場所。docker に作らせると root 所有になる
cd /selfhost/compose/kavita
docker compose up -d
docker compose logs -f kavita
```

`data/config` はリポジトリに `.gitkeep` 入りで含めてあるので作る手順はいらない。
`.env` は無い。

### 最初のユーザー (管理者)

起動したらすぐに `http://server26.mullet-tiyanki.ts.net:10108` を開き、管理者
アカウントを登録すること。**登録を済ませるまでは、この URL を開けた人が誰でも
管理者を作れる** (済んだかどうかは `curl -s localhost:10108/api/admin/exists` が
`true` を返すかで分かる)。

2 人目以降は管理画面 > ユーザー から招待する。メール送信 (SMTP) は設定して
いないので、招待すると表示される招待リンクを本人に渡す。

初期設定では匿名の利用統計が Kavita の開発元に送られる。送りたくなければ
管理画面 > 一般 で止める。

### ライブラリの作り方

本は `~/books` に置く。filebrowser (`:10104`) からなら、ホームの下の `books`
にアップロードすればよい。Kavita は種類ごとにフォルダを分ける前提なので、たとえば

```
~/books/
├── books/   # epub / pdf
├── comics/
└── manga/   # シリーズごとにフォルダを切る
```

のように分けて、管理画面 > ライブラリ でライブラリを作るときに、コンテナ側の
パス `/books/manga` などを指定する。読み取り専用でマウントしているので、Kavita
から本を消したり書き換えたりはできない。

## バックアップ

`backup.conf` があるので `restic-backup.timer` (毎日 02:00) が自動で拾う。
コンテナを止めてから `./data` を取る。展開キャッシュ・ログと、Kavita 自身の
zip バックアップ (`data/config/backups`) は外している。

**本そのもの (`~/books`) はバックアップしていない**。消えたら入れ直すこと。
戻した DB はライブラリのパスを覚えているので、同じ場所に入れ直してスキャンすれば
既読位置もつながる。

復元は `scripts/README.md` の「リストア手順」どおり。

## アップグレード

`compose.yaml` でイメージを `0.9.1` に固定してある。0.9.1.x のパッチ版は
`docker compose pull && docker compose up -d` で入る。マイナー版を上げるときは

1. <https://github.com/Kareadita/Kavita/releases> のリリースノートを読む
2. バックアップを取ってからタグを書き換え、`docker compose pull && docker compose up -d`
3. `docker compose logs -f kavita` でマイグレーションが終わるのを待つ。
   移行のログは `[Fatal] ... This is not an error` という形で出るが、エラーではない

`nightly` タグは開発版なので使わない。戻すにはバックアップから戻すしかない。
