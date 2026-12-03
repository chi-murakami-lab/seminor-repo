# 第7回：データセットの中身確認

## 課題

授業内で行ったデータセットの中身（what、how）やそれぞれのバージョンなどを研究ノート（Markdown）にまとめて提出する。

## 作業手順

以下のコマンドは、作業用PCのWSL2（Ubuntu）ターミナルで実行する。**`4017` は自分の学生番号4桁に置き換える。**

### 1. リポジトリの取得とブランチの切り替え

まだリポジトリを取得していない場合：

```bash
mkdir -p ~/projects
cd ~/projects
git clone git@github.com:chi-murakami-lab/seminor-repo.git
cd seminor-repo
```

すでに取得済みの場合は、リポジトリのフォルダへ移動する。

```bash
cd ~/projects/seminor-repo
```

自分の学生番号ブランチに切り替える（未作成の場合は `git switch -c 4017` で作成する）。

```bash
git fetch origin
git switch 4017
git pull --ff-only origin 4017
```

現在のブランチを確認し、自分の学生番号が表示されることを確認する。

```bash
git branch --show-current
```

作業ディレクトリを作成して移動する。

```bash
mkdir -p session07/4017
cd session07/4017
```

### 2. 研究ノートの作成

`session07/4017/notebook.md` を作成し、授業内で行ったデータセットの中身（what、how）やそれぞれのバージョン、確認結果・気付いたことなどをMarkdown形式でまとめる。

画像を研究ノートから参照する場合は、自分の学生番号フォルダ内に `images` フォルダを作って画像も配置し、`![実行結果](images/result.png)` のような相対パスで記載する。

## 提出するファイル

保存先は `session07/自分の学生番号/` とする。以下は学生番号 `4017` の例である。

```text
session07/4017/
├── notebook.md    # データセットの中身（what、how）やバージョンなどをまとめた研究ノート
└── images/        # 研究ノートから参照する画像（※画像がある場合のみ）
```

## 提出手順

以下のコマンドは、Ubuntuのターミナルでリポジトリのルートディレクトリ（`~/projects/seminor-repo`）に移動して実行する。**`4017` は自分の学生番号4桁に置き換える。**

### 1. ブランチと変更ファイルを確認する

```bash
cd ~/projects/seminor-repo
git branch --show-current
git status
```

自分の学生番号ブランチにいること、および不要なファイルや巨大なファイルが含まれていないことを必ず確認する。

### 2. commitする

```bash
git add session07/4017/
git status
```

`Changes to be committed` に、自分の学生番号フォルダ内の提出ファイルだけが表示されていることを確認する。

```bash
git commit -m "第7回課題提出：4017"
```

### 3. GitHubへpushする

```bash
git push -u origin 4017
```

### 4. GitHubで確認し、Slackへ提出する

次のURLの `4017` を自分の学生番号に置き換えて開く。

```text
[https://github.com/chi-murakami-lab/seminor-repo/tree/4017/session07/4017](https://github.com/chi-murakami-lab/seminor-repo/tree/4017/session07/4017)
```

研究ノートや画像が正しく表示されることを確認し、Slackのゼミナールチャンネルに次の形式で投稿する。2人目以降は、最初の提出メッセージのスレッドへ返信する。

```text
第7回課題を提出します。
学生番号：4017
氏名：○○ ○○
提出先：[https://github.com/chi-murakami-lab/seminor-repo/tree/4017/session07/4017](https://github.com/chi-murakami-lab/seminor-repo/tree/4017/session07/4017)
```

SlackへのURL投稿で提出完了とする。Pull Requestの作成は不要。

## 提出後に修正する場合

提出に使用したUbuntuのリポジトリで実行する。

```bash
cd ~/projects/seminor-repo
git switch 4017
git pull --ff-only origin 4017
```

その後、同じ学生番号フォルダ内の提出物を修正し、次を実行する。

```bash
git add session07/4017/
git status
git commit -m "第7回課題修正：4017"
git push
```

GitHubで修正後の内容を確認し、Slackの自分の提出メッセージに返信して修正したことを知らせる。
