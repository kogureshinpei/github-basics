# GitHub 講座① 実践リポジトリ

Git・GitHub・ターミナルの基礎を、実際に手を動かして体験しよう。

## このリポジトリでやること

- **実践①**：GitHub 上でリポジトリを作成し、SSH URL をコピーして VSCode のターミナルで `git clone` する
- **実践②**：GitHub 上でブランチを作成し、VSCode のターミナルで `git pull` → `git checkout` してブランチに切り替える

---

## 事前確認

実践を始める前に、以下を確認してください。

### Git がインストールされているか

**操作場所：VSCode のターミナル**

```bash
git --version
```

`git version 2.xx.x` のように表示されれば OK。

### SSH 鍵が設定済みか

**操作場所：VSCode のターミナル**

```bash
ssh -T git@github.com
```

`Hi ユーザー名!` と表示されれば OK。  
表示されない場合はメンターに声をかけてください。

### VSCode のターミナルの開き方

| OS      | ショートカット |
| ------- | -------------- |
| Mac     | `Cmd + J`      |
| Windows | `Ctrl + J`     |

---

## 実践① — リポジトリを作成して clone する

### Step 1：GitHub 上でリポジトリを作成する

**操作場所：ブラウザ（GitHub）**

1. [github.com](https://github.com) にログインする
2. 右上の「**+**」→「**New repository**」をクリック
3. 以下の設定で作成する

   | 項目                  | 設定値                   |
   | --------------------- | ------------------------ |
   | Repository name       | `practice-github-basics` |
   | Visibility            | **Public**               |
   | Add a README file     | **チェックを入れる**     |

4. 「**Create repository**」をクリック

---

### Step 2：SSH の URL をコピーする

**操作場所：ブラウザ（GitHub）**

1. 作成したリポジトリのページを開く
2. 緑色の「**Code**」ボタンをクリック
3. 「**SSH**」タブを選ぶ（「HTTPS」ではなく必ず「SSH」）
4. 表示された URL をコピーする

> URL の形式：`git@github.com:ユーザー名/practice-github-basics.git`

---

### Step 3：VSCode を開いてターミナルを起動する

**操作場所：VSCode**

1. VSCode を起動する
2. ターミナルを開く

   | OS      | ショートカット |
   | ------- | -------------- |
   | Mac     | `Cmd + J`      |
   | Windows | `Ctrl + J`     |

---

### Step 4：git clone を実行する

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
git clone git@github.com:自分のユーザー名/practice-github-basics.git
```

> Step 2 でコピーした URL をそのまま貼り付けてください。

---

### Step 5：クローンしたフォルダに入る

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
cd practice-github-basics
```

> `cd` はフォルダの中に移動するコマンドです。

---

### Step 6：VSCode でフォルダを開く

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
code .
```

> VSCode に `practice-github-basics` フォルダが表示されたら成功！  
> `code .` が使えない場合：VSCode の「ファイル」→「フォルダを開く」から手動で選択してください。

---

## 実践② — GitHub でブランチを作って checkout する

実践①で clone したリポジトリを使って進めます。  
ブラウザ（GitHub）と VSCode のターミナルを交互に使います。

---

### Step 1：GitHub 上でブランチを作成する

**操作場所：ブラウザ（GitHub）**

1. 実践①で作成したリポジトリのページを開く
2. リポジトリページ上部にある「**main**」と書かれたブランチ切り替えボタンをクリック
3. テキストボックスに `feature/my-first-branch` と入力する
4. 「**Create branch: feature/my-first-branch from main**」をクリック
5. ページが切り替わり、現在のブランチが `feature/my-first-branch` になっていることを確認する

---

### Step 2：VSCode のターミナルを開く

**操作場所：VSCode**

| OS      | ショートカット |
| ------- | -------------- |
| Mac     | `Cmd + J`      |
| Windows | `Ctrl + J`     |

---

### Step 3：git pull を実行する

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
git pull
```

> GitHub 上で作成したブランチ情報をローカルに取得します。  
> `Already up to date.` または新しいブランチ情報が表示されれば OK。

---

### Step 4：git checkout でブランチに切り替える

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
git checkout feature/my-first-branch
```

---

### Step 5：ブランチが切り替わったか確認する

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
git branch
```

> `* feature/my-first-branch` と表示されれば成功！  
> `*` がついているブランチが現在いる場所です。

---

### Step 6：main に戻って切り替えを確認する

**操作場所：VSCode のターミナル（Mac / Windows 共通）**

```bash
git checkout main
git branch
```

> `* main` に戻っていることを確認しましょう。  
> ブランチを切り替えると `*` の位置が変わります。これがブランチ操作の基本！

---

## よくある質問 / トラブルシューティング

**Q. `git clone` で「Permission denied (publickey)」と表示された**  
→ SSH 鍵が設定されていない可能性があります。`ssh -T git@github.com` を実行して確認し、エラーが出たらメンターに声をかけてください。

---

**Q. `code .` を実行しても VSCode が開かない**  
→ VSCode の「コマンドパレット」（`Cmd+Shift+P` / `Ctrl+Shift+P`）で「**Shell Command: Install 'code' command in PATH**」を実行してから再試行してください。

---

**Q. GitHub でブランチを作ったのに `git checkout feature/my-first-branch` でエラーが出た**  
→ `git pull` を先に実行していないと、ローカルにブランチ情報が届いていません。Step 3 の `git pull` を先に実行してください。

---

**Q. `git branch` を実行しても `feature/my-first-branch` が表示されない**  
→ `git pull` を実行してからもう一度試してください。それでも出ない場合は `git fetch` を試してください。

---

**Q. `git checkout` コマンドが使えない**  
→ Git のバージョンが古い可能性があります。`git --version` で確認し、バージョンが古ければメンターに相談してください。

---

**Q. 詰まったら**  
→ Discord の質問チャンネルに以下の3点を貼り付けて投稿してください。

1. やろうとしたこと
2. 実行したコマンド
3. 表示されたエラーメッセージのスクリーンショット
