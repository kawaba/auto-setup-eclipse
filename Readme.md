# SPD Starter Kit for Eclipse

**Java SE・Spring Boot の授業で使う「SPD Ready」な Eclipse を、スクリプトでまとめてセットアップする学習ツールです。**

- 無償・MIT ライセンス
- 対応言語：Java SE、Spring Boot
- 対応 OS：Windows（64 ビット）

IDE（Eclipse）に加えて、SPD を書くための **SPD エディタ** と、SPD からソースコードを生成するための **コード生成ルール** を一度にセットアップします。学生の PC に配れば、全員が同じ環境で「SPD を書く → AI にコードを生成させる → 実行する」まで進められます。

> Python・C の授業には、姉妹版の SPD Starter Kit for Visual Studio Code があります（「[関連リンク](#関連リンク)」を参照）。

---

## 特徴

### 1. ポータブルな Eclipse を自動で構築

スクリプトを実行するだけで、次のものがダウンロードされ、1 つのフォルダにまとめてセットアップされます。インストーラーは使わないので、フォルダごとコピーして持ち運べます。

- Eclipse 2026-09（Java 開発者向け）
- JDK 25（Eclipse に組み込み）
- Pleiades による日本語化
- Spring Boot 開発用のプラグイン（Spring Tools、Web 開発ツールなど）
- GitHub Copilot プラグイン

### 2. SPD を書ける環境がそろう

- **SPD エディタ** の Eclipse プラグインをインストールします。Eclipse の中で SPD を作成・編集できます。
- SPD 表示用のフォント **PlemolJP HS** をインストールします。
- Eclipse のフォント・構文色・コンパイラ（Java 25）・文字コード（UTF-8）を設定済みのワークスペースを同梱しています。

### 3. SPD からソースコードへの変換ルールを同梱

同梱のプロジェクトの `.github` フォルダに、SPD からソースコードを生成するためのルールとスキルが入っています。

- **GitHub Copilot**：ルールが置いてあるので、設定しなくてもすぐ使えます。
- **Claude・Gemini**：スキルのファイルを登録すれば使えます。

ルールは [SPD2Code](https://github.com/kawaba/SPD2Code) で公開しているものと同じです。

---

## SPD とは

SPD（構造化プログラム設計図）は、処理の流れを木の形で表す設計図です。SPD を書いてから AI にソースコードを生成させることで、学生はコードの書き方よりも先に「何をどの順番で処理するか」を考えるようになります。

- [SPD と SPD エディタの解説](https://k-webs.jp/spd/documents/spd-guide.html)
- [SPD エディタの基本的な操作方法](https://k-webs.jp/spd/documents/howto-spdeditor.html)
- 言語別の SPD の書き方（入門書）
  - [Java 用の SPD の書き方](https://kawaba.github.io/SPD2Code/docs/html/Java%E7%94%A8%E3%81%AESPD%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9.html)
  - [Spring Boot 用の SPD の書き方](https://kawaba.github.io/SPD2Code/docs/html/SpringBoot%E7%94%A8%E3%81%AESPD%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9.html)
  - [SPD によるテンプレートの書き方](https://kawaba.github.io/SPD2Code/docs/html/SPD%E3%81%AB%E3%82%88%E3%82%8B%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9.html)（Spring Boot の Thymeleaf テンプレート）

---

## クイックスタート

セットアップにはインターネット接続が必要です。

1. このリポジトリをダウンロードし（［Code］→［Download ZIP］）、展開します。  
   `eclipse-2026` フォルダを、Eclipse を置きたい場所にコピーします。
2. `eclipse-2026` フォルダの **`setup.bat`** を実行します。  
   Eclipse・JDK・Pleiades・フォントがセットアップされます。
3. **`eclipse/eclipse.exe`** を起動し、ランチャーでワークスペースに **`../workspace`** を指定します。  
   Eclipse が完全に起動したら、**何もせずに終了** します。
4. **`plugins.bat`** を実行します。  
   プラグインがインストールされ、最後に不要なファイルが削除されます。

これでセットアップは完了です。使い方は「[使い方](#使い方)」を見てください。

> `setup.bat` が「PowerShell スクリプトを実行できません」と表示して止まる場合は、グループポリシーでスクリプトの実行が禁止されています。学校の PC では、PC の管理者に相談してください。

---

## セットアップされるもの

| 種類 | 内容 |
|---|---|
| IDE | Eclipse 2026-09（Java 開発者向け） |
| JDK | JDK 25（Eclipse Temurin） |
| 日本語化 | Pleiades |
| Spring Boot | Spring Tools（Spring Boot Language Server、Spring Boot Dashboard を含む） |
| Web 開発 | Eclipse Web Tools（HTML・XML・JSON エディタ）、Wild Web Developer、サーバー・アダプター |
| AI | GitHub Copilot |
| SPD | SPD エディタ（Eclipse プラグイン） |
| フォント | PlemolJP HS（SPD 表示用） |
| 設定 | フォント・構文色・コンパイラ（Java 25）・文字コード（UTF-8） |

セットアップ後の `eclipse-2026` フォルダは次のようになります。

```
eclipse-2026
├─ eclipse/            ← Eclipse 本体（JDK 込み）
│  └─ font-color-compiler-java25.epf   ← 設定ファイル（「補足」を参照）
├─ workspace/          ← Java SE 用のワークスペース
├─ workspace_spring/   ← Spring Boot 用のワークスペース
└─ css/                ← Thymeleaf テンプレート用のスタイルシート
```

---

## 同梱ワークスペース

どちらもフォント・構文色・コンパイラ・文字コードの設定が済んでいて、開くとすぐにプロジェクトが表示されます。

| ワークスペース | 用途 | 入っているプロジェクト |
|---|---|---|
| `workspace` | Java SE 用 | `basic`（Maven プロジェクト。`src` の直下にパッケージを作る学習用の構成。`.github` 入り） |
| `workspace_spring` | Spring Boot 用 | `sample`（Spring Boot 4.2.0。`.github`、`static/css/style.css`、`SPD` フォルダ入り） |

---

## 使い方

Eclipse（`eclipse/eclipse.exe`）を起動し、ランチャーで用途に合ったワークスペースを指定します。

| 用途 | ランチャーで指定するワークスペース |
|---|---|
| Java SE | `../workspace` |
| Spring Boot | `../workspace_spring` |

### Java SE の場合

`basic` プロジェクトの `src` に、パッケージとソースコードを作成して構いません。  
新しくプロジェクトを作る必要はありません。`basic` には `.github` が入っているので、そのまま SPD からコードを生成できます。

### Spring Boot の場合

**新しく Spring スターター・プロジェクトを作成** し、次の 3 つの操作を行います。  
`sample` プロジェクトはコピー元として使うので、そのまま残しておいてください。

1. **`.github` フォルダをコピーする**  
   `sample` の `.github` フォルダを、新しいプロジェクトの直下にコピーします。  
   SPD からコードを生成するためのルールとスキルが入っています。
2. **`static` 配下の `css` フォルダをコピーする**  
   `sample` の `src/main/resources/static/css` フォルダを、新しいプロジェクトの `src/main/resources/static` にコピーします。  
   （セットアップ後に残る `css` フォルダの中身も同じです。）
3. **`SPD` フォルダを作成する**  
   新しいプロジェクトの直下に `SPD` フォルダを作成し、SPD はここに保存します。

作成後のプロジェクトは次のようになります。

```
（新しいプロジェクト）
├─ .github/          ← 1. sample からコピー
├─ SPD/              ← 3. 作成して SPD を保存
└─ src/main/resources/
   ├─ static/
   │  └─ css/
   │     └─ style.css   ← 2. sample からコピー
   └─ templates/
      └─ （SPD から生成した HTML）
```

`style.css` は、SPD から生成した Thymeleaf のテンプレートが次のように読み込むスタイルシートです。

```html
<link rel="stylesheet" th:href="@{/css/style.css}">
```

デザインを変えたい場合は、プロジェクトにコピーした `style.css` を編集してください。

---

## SPD からコードを生成する

### `.github` フォルダの中身

Copilot は、**プロジェクトの直下** の `.github` フォルダにあるルールを読みます。ワークスペースの直下に置いても読まれないので、プロジェクトが複数あるときは、それぞれのプロジェクトに `.github` を置いてください。

| ファイル・フォルダ | 対象の AI | 内容 |
|---|---|---|
| `copilot-instructions.md` | GitHub Copilot | コード生成ルール（置いてあるだけで有効） |
| `instructions/`、`spd-rules/` | GitHub Copilot | Spring Boot・Thymeleaf 用の詳しいルール（Spring Boot のみ） |
| `Claude-skill/*.zip` | Claude | claude.ai に登録するスキル（zip のまま登録） |
| `Gemini-skill/` | Gemini | Gemini に登録するスキルのファイル一式 |

### AI ごとの使い方

- **GitHub Copilot**：Eclipse で Copilot にサインインし、SPD を指定して、コードの生成を頼みます。
- **Claude・Gemini**：スキルを登録してから使います。登録方法と使い方は次の資料を見てください。

| 言語 | Claude SKILL | Gemini SKILL |
|---|---|---|
| Java SE | [HowToClaude](https://kawaba.github.io/SPD2Code/Java/Claude-skill/HowToClaude.html) | [HowToGemini](https://kawaba.github.io/SPD2Code/Java/Gemini-skill/HowToGemini.html) |
| Spring Boot | [HowToClaude](https://kawaba.github.io/SPD2Code/SpringBoot/Claude-skill/HowToClaude.html) | [HowToGemini](https://kawaba.github.io/SPD2Code/SpringBoot/Gemini-skill/HowToGemini.html) |

Claude SKILL は claude.ai（ウェブ版）で使います。無料プランでも使えますが、設定の「機能」で「ファイルの作成と編集」をオンにしてください。

### ルールの更新

同梱のルールは [SPD2Code](https://github.com/kawaba/SPD2Code) と同期しています。新しいルールが公開されたら、SPD2Code から最新のファイルを取得して `.github` を置き換えてください。

---

## 補足

### 自分で作ったワークスペースに設定を適用する

同梱の `workspace` と `workspace_spring` は設定済みなので、**この操作は不要** です。  
**自分で新しく作ったワークスペースや、既存のワークスペースを使う場合だけ** 行ってください。  
設定はワークスペースごとに保存されるため、ワークスペースを変えるたびに必要です。

1. メニューから **ファイル → インポート** を選択
2. **一般 → 設定 → ［次へ］**
3. 「ソース設定ファイル」欄の **参照** ボタンを押す
4. `eclipse/font-color-compiler-java25.epf` を選択
5. **［完了］** を押す
6. 再起動を求められたら **［再開］** を押す

---

## 関連リンク

| リポジトリ・資料 | 内容 |
|---|---|
| [SPD2Code](https://github.com/kawaba/SPD2Code) | SPD からソースコードを生成するルールとスキル（全言語） |
| [SPD エディタ](https://github.com/kawaba/spd-editor) | SPD を作成するエディタ（HTML/JavaScript 製） |
| [SPD Editor for Eclipse](https://github.com/kawaba/eclipse-spd-plugin) | SPD エディタの Eclipse 用プラグイン（このキットでインストールされます） |
| [SPD Editor for VS Code](https://github.com/kawaba/vscode-spd-extension) | SPD エディタの VS Code 用拡張機能 |
| SPD Starter Kit for Visual Studio Code | Python・C 用の姉妹版：[Python](https://github.com/kawaba/autosetup-vscode-python-book)、[C](https://github.com/kawaba/portable-c-vscode) |

---

## ライセンス

[MIT License](LICENSE)
