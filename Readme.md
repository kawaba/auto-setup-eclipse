# Eclipse 自動セットアップ手順（Markdown版）

これらのスクリプトと設定ファイルは、次のことを行います。

1. **Eclipse 2026-09 をダウンロードして展開する**  
2. **JDK 25 をダウンロードして Eclipse に組み込む**  
3. **Pleiades をダウンロードして展開し、Eclipse を日本語化する**  
4. **Spring Boot 開発に必要なプラグインをインストールする**  
5. **GitHub Copilot プラグインをインストールし、AI を利用可能にする**  
6. **SPD Editor プラグインをインストールし、SPD を作成・編集できるようにする**  
7. **SPD 表示用のフォント PlemolJP HS をインストールする**  
8. **Eclipse のフォントや構文色を設定する**

また、次の 2 つのワークスペースを同梱しています。どちらもフォント・構文色・コンパイラ（Java 25）・文字コード（UTF-8）の設定が済んでいて、開くとすぐにプロジェクトが表示されます。

| ワークスペース | 用途 | 入っているプロジェクト |
|---|---|---|
| `workspace` | Java SE 用 | `basic`（Maven プロジェクト。`src` の直下にパッケージを作る学習用の構成） |
| `workspace_spring` | Spring Boot 用 | `sample`（Spring Boot 4.2.0。`.github`、`static/css/style.css`、`SPD` フォルダ入り） |

SPD から生成した Thymeleaf のテンプレートで使うスタイルシート（`css/style.css`）も同梱しています（「(5) 使い方」を参照）。

---

## 実行手順

### (1) setup.bat を実行する
まず最初に `setup.bat` を実行します。

---

### (2) セットアップ済み Eclipse の初回起動
`setup.bat` によりセットアップされた Eclipse を起動します。

- 起動方法：  
  `eclipse/eclipse.exe` をダブルクリック  
- ランチャーで **ワークスペースに `../workspace` を指定**  
- Eclipse が完全に起動したら **何もせず終了**

---

### (3) plugins.bat を実行する
- `plugins.bat` を実行すると、内部で `plugins.ps1` が動きます。
- このスクリプトは Eclipse に必要なプラグインをインストールします。
- 処理の最後で、不要なファイル・ディレクトリのクリーンアップを行います。

最終的に残るフォルダ：

- `eclipse`  
- `workspace`（Java SE 用のワークスペース）  
- `workspace_spring`（Spring Boot 用のワークスペース）  
- `css`（Thymeleaf 用のスタイルシート。使い方は (5) を参照）  

また、`eclipse` フォルダにはフォント設定用の  
**`font-color-compiler-java25.epf`** がコピーされます。

---

### (4) Eclipse のフォント・構文色の設定

同梱の `workspace` と `workspace_spring` は設定済みなので、**この操作は不要**です。  
**自分で新しく作ったワークスペースや、既存のワークスペースを使う場合だけ**行ってください。  
設定はワークスペースごとに保存されるため、ワークスペースを変えるたびに必要です。

#### 設定インポート手順

1. メニューから **ファイル → インポート** を選択  
2. **一般 → 設定 → ［次へ］**  
3. 「ソース設定ファイル」欄の **参照** ボタンを押す  
4. `eclipse/font-color-compiler-java25.epf` を選択  
5. **［完了］** を押す  
6. 再起動を求められたら **［再開］** を押す

---

### (5) 使い方

Eclipse を起動し、ランチャーで用途に合ったワークスペースを指定します。

| 用途 | ランチャーで指定するワークスペース |
|---|---|
| Java SE | `../workspace` |
| Spring Boot | `../workspace_spring` |

#### Java SE の場合

`basic` プロジェクトの `src` にパッケージとソースコードを作成して構いません。  
新しくプロジェクトを作る必要はありません。

#### Spring Boot の場合

**新しく Spring スターター・プロジェクトを作成**し、次の 3 つの操作を行います。  
`sample` プロジェクトはコピー元として使うので、そのまま残しておいてください。

1. **`.github` フォルダをコピーする**  
   `sample` の `.github` フォルダを、新しいプロジェクトの直下にコピーします。  
   GitHub Copilot や Claude・Gemini に SPD からコードを生成させるための指示が入っています。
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
