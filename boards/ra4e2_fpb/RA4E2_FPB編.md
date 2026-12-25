<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# RA4E2 FPB 開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | RA4E2 FPB |
| 開発言語 | C言語 |
| IDE・ツール | e² studio 2026-07 (26.7.0) <br> Tera Term (5.7.1) |
| SDK・ライブラリ | FSP 6.6.0 |
| 開発PCのOS | Windows 11 26H2 |
| 最終検証日 | 2026/12/03 |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | 2026/11/19 | 中西 要 | 新規作成 |
| 0.2 | 2026/11/30 | 中西 要 | 4章作成 |
| 0.3 | 2026/11/30 | 鵜飼 康太 | 0章作成 |
| 0.4 | 2026/11/30 | 鵜飼 康太 | 1章作成 |
| 0.5 | 2026/11/30 | 中西 要 | 5章作成 |
| 0.6 | 2026/11/30 | 鵜飼 康太 | 3章作成 |
| 0.7 | 2026/12/02 | 中西 要 | 6章作成 |
| 0.8 | 2026/12/03 | 鵜飼 康太 | 2章作成 |
| 0.9 | 2026/12/04 | 鵜飼 康太 | 3章修正 |
| 0.10 | 2026/12/04 | 鵜飼 康太 | 0章修正 |
| 0.11 | 2026/12/07 | 中西 要 | 4章修正 |
| 0.12 | 2026/12/07 | 中西 要 | 5章修正 |
| 0.13 | 2026/12/07 | 鵜飼 康太 | 2章修正 |
| 0.14 | 2026/12/07 | 鵜飼 康太 | 7章作成 |
| 0.15 | 2026/12/07 | 中西 要 | 8章作成 |
| 0.16 | 2026/12/07 | 鵜飼 康太 | 1章修正 |
| 0.17 | 2026/12/07 | 鵜飼 康太 | 0章修正 |
| 0.18 | 2026/12/08 | 鵜飼 康太 | 1章修正 |
| 0.19 | 2026/12/08 | 鵜飼 康太 | 3章修正 |
| 0.20 | 2026/12/08 | 中西 要 | 6章修正 |
| 0.21 | 2026/12/09 | 鵜飼 康太 | 2章修正 |
| 0.22 | 2026/12/09 | 中西 要 | 4章修正 |
| 0.23 | 2026/12/09 | 中西 要 | 5章修正 |
| 0.24 | 2026/12/10 | 鵜飼 康太 | 0章修正 |
| 0.25 | 2026/12/10 | 鵜飼 康太 | 2章修正 |
| 0.26 | 2026/12/11 | 鵜飼 康太 | 0章修正 |
| 0.27 | 2026/12/11 | 鵜飼 康太 | 1章修正 |
| 0.28 | 2026/12/11 | 鵜飼 康太 | 2章修正 |
| 0.29 | 2026/12/11 | 鵜飼 康太 | 3章修正 |
| 0.30 | 2026/12/14 | 中西 要 | 4章修正 |
| 0.31 | 2026/12/14 | 中西 要 | 5章修正 |
| 0.32 | 2026/12/14 | 中西 要 | 6章修正 |
| 0.33 | 2026/12/15 | 鵜飼 康太 | 1章修正 |
| 0.34 | 2026/12/15 | 鵜飼 康太 | 3章修正 |
| 0.35 | 2026/12/15 | 鵜飼 康太 | 7章修正 |
| 0.36 | 2026/12/16 | 鵜飼 康太 | 0章修正 |
| 0.37 | 2026/12/16 | 鵜飼 康太 | 1章修正 |
| 0.38 | 2026/12/16 | 鵜飼 康太 | 3章修正 |
| 0.39 | 2026/12/16 | 鵜飼 康太 | 7章修正 |
| 0.40 | 2026/12/17 | 中西 要 | 4章修正 |
| 0.41 | 2026/12/17 | 中西 要 | 5章修正 |
| 0.42 | 2026/12/17 | 中西 要 | 6章修正 |
| 0.43 | 2026/12/18 | 鵜飼 康太 | 0章修正 |
| 0.44 | 2026/12/18 | 鵜飼 康太 | 1章修正 |
| 0.45 | 2026/12/18 | 中西 要 | 4章修正 |
| 0.46 | 2026/12/18 | 中西 要 | 5章修正 |
| 0.47 | 2026/12/18 | 中西 要 | 6章修正 |
| 1.0 | 2026/12/25 | 中西 要 | 初版作成 |

---

## 0. 概要
この手順書では、 RA4E2 FPB を用いた組み込み開発の手順について記載する。  

### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->
この手順書は、 RA4E2 FPB を用いた組み込み開発を始める際に利用することを想定しており、次ができることを目的としている。  
 -  RA4E2 FPB を用いる開発環境の構築  
 -  PC - RA4E2 FPB 間の通信  
 -  プログラムの実装とデバッグの実行  

### 0.2 必要な機材
この手順書で使用する機材を次に示す。  

| 品名 | 数量 | 備考 |
| :- | :- | :- |
| RA4E2 FPB | 1台 | - |
| USB変換ケーブル (micro-B to type-A) | 1本 | データ通信対応 |

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->
この手順書を利用するにあたり、必要な前提知識および事前に準備することについて記載する。  

#### 0.3.1 前提知識
この手順書を利用するにあたり、必要となる前提知識を次に示す。  
 -  C 言語  
    - 関数のプロトタイプ宣言
    - ヘッダファイルのインクルード
 - ツール、ドライバ等の概要  

    | ツール名 | 概要 |
    | :- | :- |
    | RA4E2 FPB | RA4E2(マイコン) を搭載したプロトタイピング用ボード |
    | FSP(Flexible Software Package) | ルネサス製マイコンを用いた組み込みシステム開発向けのソフトウェアパッケージ |
    | e² studio | ルネサスマイコン用統合開発環境 (IDE) |
    | Tera Term | Windows向けのターミナルエミュレータ |
    | J-link | フラッシュメモリへの書き込みやデバッグを行う組み込みマイコン向けデバッガの一種 |

 - 用語の概要

    | 用語 | 概要 |
    | :- | :- |
    | RTOS | 決められた時間内に処理を確実に終えることを重視して設計された OS |
    | UART | 非同期シリアル通信を行う通信方式の一種 |

#### 0.3.2 事前準備
この手順書を読み進める上で、事前に準備することはない。  

---

## 1. 開発環境構築
この章では RA4E2 FPB の開発環境構築について記載する。  
開発環境として使用するツールとドライバを次に示す。  
 - ツール  
   - e² studio  
   - Tera Term  
 - ドライバ  
   - FSP  

### 1.1 ツールのインストール
この節では e² studio と Tera Term をインストールする。  
各ツールのインストール手順を以下の項で示す。  

#### 1.1.1 e² studio のインストール
この項では FSP 同梱版の e² studio をインストールする。  
> 2026/11/12時点での最新のバージョンである `2026-07` をインストールしている  
1.  [e² studio - GitHub](https://github.com/renesas/fsp/releases) のページ下部にある `Assets` から Windows 用 e² studio(最新バージョン) のインストーラをダウンロードする。  
    > インストーラ名： `setup_fsp_vX_X_X_e2s_v20XX-XX.X.exe`  
    > <img alt="e² studio インストーラ選択の画面" src="../images/r1_e2install_01.png" width=60%>  
2. ダウンロードしたインストーラを起動する。  
    > 注意：クリックの連打などで2回以上起動させた場合、インストールが正常に行われない場合がある  

    > 注意：インストーラの起動後、セキュリティの警告が表示される場合があるが、その場合はインストールを続行する  

    <img alt="e² studio ダウンロード選択の画面" src="../images/r1_e2install_02.png" width=60%>  
3.  `Current user` を選択する。  
    <img alt="インストールモードの選択の画面" src="../images/r1_e2install_03.png" width=40%>  
4.  `Quick Install` を選択する。  
    <img alt="インストール形式選択の画面" src="../images/r1_e2install_04.png" width=60%>  
5.  `Next>` を押下する。  
    <img alt="インストール形式選択次への画面" src="../images/r1_e2install_05.png" width=60%>  
6.  `Next>` を押下する。  
    <img alt="インストール条件精査の画面" src="../images/r1_e2install_06.png" width=60%>  
7.  `ソフトウェア契約の条件に同意します` にチェックを入れる。  
    <img alt="使用許諾契約書の同意の画面" src="../images/r1_e2install_07.png" width=60%>  
8.  `インストール` を押下する。  
    > 備考：インストール時間： 15 ～ 30 分  
    > 注意：インストール押下後、セキュリティの警告が表示される場合があるが、その場合はインストールを続行する  

    <img alt="インストール開始の画面" src="../images/r1_e2install_08.png" width=60%>  
9.  「この不明な発行元からのアプリがデバイスに変更を加えることを許可しますか？」と表示されたら、管理者の ID と パスワードを入力する。  
> 確認：次の画面が表示されればインストール成功  
> 備考：インストールの完了後、ブラウザ上に表示されるページは閉じて良い  
> <img alt="インストール完了の画面" src="../images/r1_e2installcheck_01.png" width=60%>  

#### 1.1.2 Tera Term のインストール
この項では Tera Term をインストールする。  
> 2026/11/12時点での最新のバージョンである `5.7.1` をインストールしている  
1.  [Tera Term - GitHub](https://github.com/TeraTermProject/teraterm/releases) のページ下部にある `Assets` から x64 版 Tera Term (最新バージョン) のインストーラをダウンロードする。  
    > インストーラ名： `teraterm-X.X.X-x64.exe`  
    > <img alt="Tera Term インストーラ選択の画面" src="../images/r1_ttinstall_01.png" width=60%>  
2. ダウンロードしたインストーラを起動する。  
    <img alt="Tera Term ダウンロード選択の画面" src="../images/r1_ttinstall_02.png" width=60%>  
3.  `現在のユーザー用にインストール(M)(推奨)` を選択する。  
    <img alt="インストールモードの選択の画面" src="../images/r1_ttinstall_03.png" width=40%>  
4.  `OK` を押下する。  
    <img alt="セットアップ言語選択の画面" src="../images/r1_ttinstall_04.png" width=30%>  
5.  `同意する(A)` を選択する。  
    <img alt="使用許諾契約書の画面" src="../images/r1_ttinstall_05.png" width=60%>  
6.  `次へ(N)` を押下する。  
    <img alt="使用許諾契約書次への画面" src="../images/r1_ttinstall_06.png" width=60%>  
7.  `次へ(N)` を押下する。  
    <img alt="インストール先指定の画面" src="../images/r1_ttinstall_07.png" width=60%>  
8.  `次へ(N)` を押下する。  
    <img alt="コンポーネントの選択の画面" src="../images/r1_ttinstall_08.png" width=60%>  
9.   `日本語(J)` を選択する。  
    <img alt="言語の選択の画面" src="../images/r1_ttinstall_09.png" width=60%>  
10.  `次へ(N)` を押下する。  
    <img alt="言語の選択次への画面" src="../images/r1_ttinstall_10.png" width=60%>  
11.  `次へ(N)` を押下する。  
    <img alt="スタートメニューフォルダーの指定画面" src="../images/r1_ttinstall_11.png" width=60%>  
12.  `次へ(N)` を押下する。  
    <img alt="追加タスクの選択の画面" src="../images/r1_ttinstall_12.png" width=60%>  
13.  `インストール(I)`を押下する。  
    <img alt="インストール準備完了の画面" src="../images/r1_ttinstall_13.png" width=60%>  
> 確認：次の画像が表示されればインストール成功  
> <img alt="インストール完了の画面" src="../images/r1_ttinstallcheck_01.png" width=60%>  

### 1.2 ドライバのインストール
[1.1 ツールのインストール](#11-ツールのインストール)にて FSP が同梱されたツールをインストールしているため、この節では追加でドライバをインストールする必要はない。  

### 1.3 インストールできたことの確認
この節ではツールとドライバがインストールできたことの確認を行う。  
インストールできたことの確認として、各ツール、ドライバのバージョンを確認する手順を以下の項で示す。  

#### 1.3.1 e² studio のバージョン確認
この項では e² studio のバージョンを確認する。  
1.  e² studio を起動する。  
2.  `この選択をデフォルトとして使用し、今後この質問を表示しない(U)` にチェックを入れる。  
    <img alt="ワークスペース作成の画面" src="../images/r1_e2boot_04.png" width=40%>  
3.  `起動` を押下する。  
    <img alt="e² studio 起動の画面" src="../images/r1_e2boot_05.png" width=40%>  
4.  `キャンセル` を押下する。  
    <img alt="Renesas ログインの画面" src="../images/r1_e2boot_06.png" width=40%>  
5. メニューの `ヘルプ(H)` > `e² studio について(A)` を選択し、e² studio についてのウィンドウを開く。  
    <img alt="e² studio のヘルプを開くの画面" src="../images/r1_e2vercheck_01.png" width=60%>  
> 確認： `Version:` にあるバージョンがインストールしたバージョンと一致していれば成功  
> <img alt="e² studio のバージョンを確認するの画面" src="../images/r1_e2vercheck_02.png" width=40%>  


#### 1.3.2 Tera Term のバージョン確認
この項では Tera Term のバージョンを確認する。  
1.  Tera Term を起動する。  
2.  `Tera Term:新しい接続` のウィンドウを閉じる。  
    <img alt="Tera Term の設定画面を閉じるの画面" src="../images/r1_ttvercheck_01.png" width=40%>  
3.  `ヘルプ(H)` > `Tera Term について(A)...` を選択し、Tera Term についてのウィンドウを開く。  
    <img alt="Tera Term のヘルプを開く画面" src="../images/r1_ttvercheck_02.png" width=40%>  
> 確認： `Version` にあるバージョンがインストールしたバージョンと一致していれば成功  
> <img alt="Tera Term のバージョンを確認するの画面" src="../images/r1_ttvercheck_03.png" width=40%>  

#### 1.3.3 FSP のバージョン確認
この項では FSP のバージョンを確認する。  
1.  e² studio を起動する。  
2. メニューの `ヘルプ(H)` > `CMSIS Packs Management` > `Renesas RA` を選択し、`CMSIS Packs Management - Renesas RA` のウィンドウを開く。  
    <img alt="e² studio の pack location を開くの画面" src="../images/r1_fspvercheck_01.png" width=60%>  
> 確認： `FSP` 内にあるバージョンがインストールしたバージョンと一致していれば成功  
> <img alt="fsp のバージョン情報を開くの画面" src="../images/r1_fspvercheck_02.png" width=40%>  

## 2. シリアルターミナルの使い方
この章では、シリアルターミナルの使い方について記載する。  
シリアルターミナルは PC - RA4E2 FPB 間のシリアル通信において、送受信されるデータの確認に使用する。  
また、この手順書ではシリアル通信の方式として UART を使用する。  

### 2.1 使用するツールと接続方法
この節では、 PC - RA4E2 FPB 間でシリアル通信の接続をする。  
また、この手順書ではシリアルターミナルに Tera Term を使用する。  

1.  USB変換ケーブルで PC と RA4E2 FPB とを接続する。  
    > 確認：デバイスマネージャーの `ポート(COM と LPT)` 下に `USB シリアルデバイス (<接続したポート名>)` があれば成功  
    > <img alt="PC 接続後の画面" src="../images/r1_mccheck_01.png" width=60%>  
2. Tera Term を起動する。  
3.  `シリアル` を選択する。  
    <img alt="通信形式指定の画面" src="..\images\r1_ttsetserial_01.png" width=30%>  
4. ボードに接続したシリアルデバイスを選択する。  
    <img alt="通信形式指定完了の画面" src="..\images\r1_ttsetserial_02.png" width=30%>  
5.  `OK` を押下する。  
    <img alt="通信形式指定完了の画面" src="..\images\r1_ttsetserial_03.png" width=30%>  
> 確認： Tera Term ウィンドウの左上に接続したポート名が表示されていれば成功  
> <img alt="PC-ボード間シリアル通信接続完了の画面" src="..\images\r1_mccheck_05.png" width=40%>  

### 2.2 通信設定(ポート、ボーレートなど)
この節では、 Tera Term にて PC - RA4E2 FPB 間のシリアル通信の設定をする。  

1.  メニューから `設定(S)` > `シリアルポート(E)...` を選択することでシリアルポートのオプションを開く。  
    <img alt="設定欄を開くの画面" src="..\images\r1_ttsetserial_04.png" width=50%>  
2.  `スピード(E)` を `115200` に設定する。  
    <img alt="数値変更の画面" src="..\images\r1_ttsetserial_05.png" width=50%>  
3.  `OK` を押下する。  
    <img alt="通信設定完了の画面" src="..\images\r1_ttsetserial_06.png" width=50%>  
> 確認： [4.3 題材 3 : UART 出力](#43-題材3uart出力) が完了できれば成功  

### 2.3 動作確認
[4.3 題材 3 : UART 出力](#43-題材3uart出力)の実施をもってシリアル通信の動作確認とするため、この節では動作確認を行う必要はない。  

## 3. プロジェクト作成
この章では、e² studio にて新規にRA4E2 FPB用のプロジェクトを作成する手順と、プロジェクトの構成について記載する。  

### 3.1 新規プロジェクトの作成
この節では、RTOSなしの新規プロジェクトを作成する。  
e² studio の起動からプロジェクト作成までの手順を示す。  

1.  e² studio を起動する。  
2. メニューから `ファイル` > `新規` > `Renesas C/C++ Project` > `Renesas RA` を選択する。  
    <img alt="ファイル作成開始の画面" src="../images/r1_e2newproject_01.png" width=50%>  
3.  `Renesas RA C/C++ Project` を選択する。  
    <img alt="テンプレ選択の画面" src="../images/r1_e2newproject_02.png" width=50%>  
4.  `次へ` を押下する。  
    <img alt="テンプレ選択次への画面" src="../images/r1_e2newproject_03.png" width=50%>  
5.  `Project name` に新規プロジェクト名を記入する。  
    > 注意： `Project name` は半角英数字、_(アンダーバー)のみで構成することを推奨する。  
    <img alt="プロジェクト名入力の画面" src="../images/r1_e2newproject_04.png" width=50%>  
6.  `次へ` を押下する。  
    <img alt="プロジェクト名入力次への画面" src="../images/r1_e2newproject_05.png" width=50%>  
7.  `Device Selection` の `Board` を `FPB-RA4E2` に設定する。  
    <img alt="ボード選択の画面" src="../images/r1_e2newproject_06.png" width=50%>  
8. `次へ` を押下する。  
    <img alt="ボード選択次への画面" src="../images/r1_e2newproject_07.png" width=50%>  
9. `次へ` を押下する。  
    <img alt="プロジェクトタイプ選択次への画面" src="../images/r1_e2newproject_09.png" width=50%>  
10. `次へ` を押下する。  
    <img alt="バンドル選択次への画面" src="../images/r1_e2newproject_08.png" width=50%>  
11.  `次へ` を押下する。  
    <img alt="RTOS選択の画面" src="../images/r1_e2newproject_10.png" width=50%>  
12.  `Bare Metal - minimal` を選択する。  
    <img alt="Minimal選択の画面" src="../images/r1_e2newproject_11.png" width=50%>  
13.  `終了` を押下する。  
    <img alt="プロジェクト作成設定完了の画面" src="../images/r1_e2newproject_12.png" width=50%>  
14.  `常にこの設定を使用する(R)` にチェックを入れる。  
    <img alt="プロジェクト作成設定完了の画面" src="../images/r1_e2newproject_14.png" width=50%>  
15.  `パースペクティブを開く(O)` を押下する。  
    <img alt="プロジェクト作成設定完了の画面" src="../images/r1_e2newproject_15.png" width=50%>  
16. メニューから `ウィンドウ(W)` > `ビューの表示(V)` > `プロジェクト・エクスプローラー` を押下することで `プロジェクト・エクスプローラー` を表示する。  
    <img alt="プロジェクトエクスプローラー表示の画面" src="../images/r1_e2newproject_16.png" width=50%>  
> 確認： `プロジェクト・エクスプローラー` 内に作成したプロジェクトが作成されていれば成功  
> 注意： `ようこそ` のウィンドウが表示されている間、`プロジェクト・エクスプローラー` は表示されない  
> <img alt="プロジェクト作成後の画面" src="../images/r1_e2newproject_13.png" width=60%>  

### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)
この節ではプロジェクトの構成とフォルダ・ファイルの役割について記載する。  
また、 e² studio にはソースコードの自動生成、 FSP の設定を行う機能として **コンフィグレーションエディタ** があり、コンフィグレーションエディタの構成についてもこの節に記載する。  

#### 3.2.1 プロジェクト構成
この項ではプロジェクトの構成、およびフォルダ・ファイルの役割について記載する。  
プロジェクト直下のフォルダとファイルの概要、およびユーザーによる編集の推奨 / 非推奨を次に示す。  
ユーザーは推奨となっているフォルダ、ファイルを編集することで開発を行う。また、編集が非推奨となっているフォルダについては、コンフィグレーションエディタを用いて編集を行う。  
| フォルダ / ファイル名 | 概要 | ユーザーによる編集の推奨 / 非推奨 |
| :- | :- | :-: |  
| ra | FSP のドライバ本体や CMSIS 関連ファイルを格納するフォルダ | 非推奨 |  
| ra_gen | ピン設定やドライバ初期化コードなど FSP が自動生成するソース・ヘッダファイルを格納するフォルダ | 非推奨 |  
| src | ユーザーが記述するアプリケーションコードを格納するフォルダ | 推奨 |  
| Debug | ビルド成果物を格納するフォルダ | 非推奨 |  
| ra_cfg | スマート・コンフィグレータの設定をもとに自動生成されるヘッダを格納するフォルダ | 非推奨 |  
| script | リンカスクリプトやビルド・配置制御用のスクリプトを格納するフォルダ | 推奨 |  
| hal_entry.c | ユーザーによるメインのアプリケーション処理を記述するファイル <br> プロジェクト作成時に src フォルダ内で生成される | 推奨 |
| configuration.xml | ピン配置・クロック・ドライバ構成を保存するFSPの設定ファイル<br>ソースコードの自動生成を行うファイル | 推奨 |  


#### 3.2.2 コンフィグレーションエディタ
この項ではコンフィグレーションエディタの概要と画面構成について記載する。  
ソースコードの自動生成およびFSPの設定は、プロジェクト直下にある `configuration.xml` を開くことで表示される `コンフィグレーションエディタ` から行う。  
コンフィグレーションエディタの構成を次に示す。  
<img alt="コンフィグレーションエディタ構成の画面" src="../images/r1_e2config.png" width=60%>  
①：押下することでソースコードが自動生成される  
②： FSP の設定を行う  
③： FSP の設定するタブを切り替える  

コンフィグレーションエディタのタブについて、各タブの概要を次に示す。タブの詳細は[Renesas公式資料](https://www.renesas.com/ja/document/qsg/renesas-ra-family-e2-studio-2023-10-or-higher-quick-start-guide?queryID=741640390418727f4c23eb0aa50d46ce)を参照すること。  
| タブ名 | 概要 |
|:-|:-|
| Summary | プロジェクトの概要が記載されている |
| BSP | FSPのバージョン、ボード、デバイスの設定を変更する |
| Clocks | アプリケーションの初期クロックの設定を変更する |
| Pins | 端子構成の設定を変更する |
| Interrupts | 割り込みのイベントの設定を変更する |
| Event Links | イベントリンクコントローラ(ELC)の設定を変更する |
| Stacks | スレッド内へのモジュールの追加、スレッドやモジュールの設定を変更する |
| Components | Stacks で追加したドライバに必要なモジュール以外のモジュールを追加・削除する |


## 4. コーディング・ビルド・書込み(RTOSなし)
この章では、 RTOS を導入しない題材を実装する。  
題材1から題材4について、プロジェクトの FSP の設定、コーディング、書き込みの手順を以下で示す。  

題材ごとに、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)が終了した直後の状態からの手順を記載している。  
また、 e² studio ではデバッグを開始することでボードへのプログラムの書き込みが行えるので、デバッグの開始までを手順として記載している。  
<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->

### 4.1 題材1:LED点滅
この節では、500ms ごとに LED を点滅させるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  

1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで開く。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにて LED が接続されているピン (P2 > P207) の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>  
        > 注意： ` configuration.xml ` ファイルを保存せずに ` Generate Project Content ` ボタンを押下すると次の画面が出る。  
        >  ` 続行 ` ボタンを押下することでファイルを保存して続けることができる。
        > <img src="../images/r3_generate_content.png" width=60%>  
4.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで開く。  
    <img src="../images/r2_cording_01.png" width=60%>
5.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成された ` hal_entry ` 関数の定義行から、自動生成されたコメント ` Wake up 2nd core ... ` までを記載している。)
    ```c
    void hal_entry(void)
    {
        bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

        while(1)
        {
            // LED(LED1)のON,OFFを反転する
            led_state = (led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);
            R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);

            // 500ms待機する
            R_BSP_SoftwareDelay(500, BSP_DELAY_UNITS_MILLISECONDS);
        }

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
6.  上部メニューから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
7.  [6.2 デバッグの開始](#62-デバッグの開始)に従い、手順1から手順6を行うことでプログラムの書き込みとデバッグを行う。
 
> 確認：マイコンボード上の LED が 500ms ごとに点滅していれば成功  
> <img src="../images/r2_led_01.png" width=40%>

### 4.2 題材2:ボタン入力
この節では、スイッチを押している間 LED を点灯させるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  

1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで開く。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにて LED が接続されているピン (P2 > P207) の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Pins ` タブにてスイッチが接続されているピン (P3 > P304) の ` Pull up/down ` 項目を ` Input pull-up ` に設定する。  
    <img src="../images/r3_fsp_config_19.png" width=60%>
4.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>  
        > 注意： ` configuration.xml ` ファイルを保存せずに ` Generate Project Content ` ボタンを押下すると次の画面が出る。  
        >  ` 続行 ` ボタンを押下することでファイルを保存して続けることができる。
        > <img src="../images/r3_generate_content.png" width=60%>  
5.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで開く。  
    <img src="../images/r2_cording_01.png" width=60%>
6.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成された ` hal_entry ` 関数の定義行から、自動生成されたコメント ` Wake up 2nd core ... ` までを記載している。)
    ```c
    void hal_entry(void)
    {
        bsp_io_level_t sw_level;
        bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

        while(1)
        {
            // スイッチ(SW1)のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // スイッチ(SW1)が押下されているときにled_stateを点灯状態にする
            led_state = (sw_level == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);

            // LED(LED1)の状態を更新する
            R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);
        }

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
7.  上部メニューから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
8.  [6.2 デバッグの開始](#62-デバッグの開始)に従い、手順1から手順6を行うことでプログラムの書き込みとデバッグを行う。
 
> 確認：マイコンボード上のスイッチを押している間、 LED が点灯していれば成功  
> <img src="../images/r2_press_sw_01.png" width=40%>

> 注意：もう一方のスイッチを押すとボードがリセットされるため、デバッグが中断される。

### 4.3 題材3:UART出力

この節では、スイッチを押した回数を数え、シリアル通信で送信するプログラムを実装する。  
なお、本ボードでは配線の必要はない。  

1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで開く。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにて LED が接続されているピン (P2 > P207) の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Pins ` タブにてスイッチが接続されているピン (P3 > P304) の ` Pull up/down ` 項目を ` Input pull-up ` に設定する。  
    <img src="../images/r3_fsp_config_19.png" width=60%>
4.   ` Stacks ` タブにて ` Stacks ` ペインの ` New Stack ` ボタンを押下する。  
    <img src="../images/r2_fsp_config_05.png" width=60%>
5.   ` Connectivity `  >  ` UART(r_sci_uart) ` を選択することで、スレッドに UART モジュールを追加する。  
    <img src="../images/r2_fsp_config_06.png" width=60%>
6.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>  
        > 注意： ` configuration.xml ` ファイルを保存せずに ` Generate Project Content ` ボタンを押下すると次の画面が出る。  
        >  ` 続行 ` ボタンを押下することでファイルを保存して続けることができる。
        > <img src="../images/r3_generate_content.png" width=60%>  
7.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで開く。  
    <img src="../images/r2_cording_01.png" width=60%>
8.  エディターにて ` hal_entry.c ` ファイルの冒頭に次のコードを記入する。  
    (コマンドブロックは、自動生成された ` hal_data.h ` のインクルード行からを記載している。)
    ```c
    #include "hal_data.h"
    #include <stdio.h>
    ```
9.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成された ` hal_entry ` 関数の定義行から、自動生成されたコメント ` Wake up 2nd core ... ` までを記載している。)
    ```c
    void hal_entry(void)
    {
        bsp_io_level_t sw_level;
        bsp_io_level_t previous_sw1_level = BSP_IO_LEVEL_HIGH;
        uint16_t sw1_press_count = 0;
        char sw1_press_count_str[8];

        R_SCI_UART_Open(&g_uart0_ctrl, &g_uart0_cfg);

        while(1)
        {
            // スイッチ(SW1)のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // スイッチ(SW1)のピン状態が「押されていない」状態から「押されている」状態に変わったときにスイッチが押された回数を出力する
            if (sw_level == BSP_IO_LEVEL_LOW)
            {
                if (previous_sw1_level == BSP_IO_LEVEL_HIGH)
                {
                    snprintf(sw1_press_count_str, sizeof(sw1_press_count_str), "%d\r\n", ++sw1_press_count);
                    R_SCI_UART_Write(&g_uart0_ctrl, (const uint8_t *)sw1_press_count_str, strlen(sw1_press_count_str));
                }
            }

            // スイッチ(SW1)のピン状態を直前の状態として保存
            previous_sw1_level = sw_level;
        }

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
10. 上部メニューから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
11.  [6.2 デバッグの開始](#62-デバッグの開始)に従い、手順1から手順6を行うことでプログラムの書き込みとデバッグを行う。
 
> 確認：スイッチを押した回数が、シリアルターミナルで受信され表示されれば成功  
> <img src="../images/r2_press_sw_02.png" width=40%><img src="../images/r2_check_teraterm_01.png" width=30%>  
> 備考：シリアルターミナルの通信設定は[2.2 通信設定(ポート、ボーレートなど)](#22-通信設定ポートボーレートなど)を参照する。

> 注意：もう一方のスイッチを押すとボードがリセットされるため、デバッグが中断される。

### 4.4 題材4:タイマ割込み

この節では、タイマ割り込みを使用して 500ms ごとに LED を点滅させるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  

1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで開く。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにて LED が接続されているピン (P2 > P207) の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Pins ` タブにてスイッチが接続されているピン (P3 > P304) の ` Pull up/down ` 項目を ` Input pull-up ` に設定する。  
    <img src="../images/r3_fsp_config_19.png" width=60%>
4.   ` Stacks ` タブにて ` Stacks ` ペインの ` New Stack ` ボタンを押下する。  
    <img src="../images/r2_fsp_config_05.png" width=60%>
5.   ` Timers `  >  ` Timer, General PWM(r_gpt) ` を選択することで、スレッドに GPT モジュールを追加する。  
    <img src="../images/r2_fsp_config_07.png" width=60%>
6.   ` プロパティー ` タブにて ` General ` 内の項目を次のように設定する。
        | 項目 | 内容 |
        |--|--|
        | Period | 500 |
        | Period Unit | Milliseconds |

        <img src="../images/r2_fsp_config_08.png" width=60%>

        > 備考：` プロパティー ` タブが表示されていないときは、上部メニューから ` ウィンドウ(W) ` > ` ビューの表示(V) ` > ` プロパティー ` を選択することでプロパティータブを表示する。  
        > <img src="../images/r2_propaty.png" width=60%>
7.   ` プロパティー ` タブにて ` Interrupts ` 内の項目を次のように設定する。
        | 項目 | 内容 |
        |--|--|
        | Callback | timer_callback |
        | Overflow/Crest Interrupt Priority | Priority 2 |

        <img src="../images/r2_fsp_config_09.png" width=60%>
8.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>  
        > 注意： ` configuration.xml ` ファイルを保存せずに ` Generate Project Content ` ボタンを押下すると次の画面が出る。  
        >  ` 続行 ` ボタンを押下することでファイルを保存して続けることができる。
        > <img src="../images/r3_generate_content.png" width=60%>  
9.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで開く。  
    <img src="../images/r2_cording_01.png" width=60%>
10. エディターにて ` hal_entry.c ` ファイルの ` hal_entry` 関数より以前に次のコードを記入することで、 ` timer_callback ` 関数を定義する。  
    なお、 ` timer_callback ` 関数は自動生成されたコードから呼び出されるので、呼び出し部分を記述する必要はない。    
    (コマンドブロックは、自動生成されたコメント ` main() is generated by ... ` までを記載している。このコメントの上行に `timer_callback ` 関数を定義する。)
    ```c
    void timer_callback(timer_callback_args_t * p_args)
    {
        FSP_PARAMETER_NOT_USED(p_args);

        // LED(LED1)の状態を読み取る
        bsp_io_level_t led_state;
        R_IOPORT_PinRead(&g_ioport_ctrl, LED1, &led_state);

        // LED(LED1)のON,OFFを反転する
        R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);

        return;
    }

    /*******************************************************************************************************************//**
     * main() is generated by the RA Configuration editor and is used to generate threads if an RTOS is used.  This function
     * is called by main() when no RTOS is used.
     **********************************************************************************************************************/
    ```
11.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成された ` hal_entry ` 関数の定義行から、自動生成されたコメント ` Wake up 2nd core ... ` までを記載している。)
        ```c
        void hal_entry(void)
        {
            // GPTを起動する
            R_GPT_Open(&g_timer0_ctrl, &g_timer0_cfg);
            R_GPT_Start(&g_timer0_ctrl);

            // 割り込みがあるまで何もせず待機する
            while(1);

            /* Wake up 2nd core if this is first core and we are inside a multicore project. */
        ```
12.   上部メニューから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
13.   [6.2 デバッグの開始](#62-デバッグの開始)に従い、手順1から手順6を行うことでプログラムの書き込みとデバッグを行う。
 
> 確認：マイコンボード上の LED が 500ms ごとに点滅していれば成功  
> <img src="../images/r2_led_01.png" width=40%>

## 5. コーディング・ビルド・書込み(FreeRTOS)
この章では、 FreeRTOS を導入した題材を実装する。  

FreeRTOS の導入するプロジェクトの作成方法と、題材5から題材6について、プロジェクトの FSP の設定、コーディング、書き込みの手順を以下で示す。  

題材ごとに、[5.1 FreeRTOSの導入・設定](#51-freertosの導入設定)が終了した直後の状態からの手順を記載している。  
また、 e² studio ではデバッグを開始することでボードへのプログラムの書き込みが行えるので、デバッグの開始までを手順として記載している。  
### 5.1 FreeRTOSの導入・設定
この節では、 FreeRTOS を導入したプロジェクトを作成する。
1. [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の手順1から手順10に従い、新規プロジェクト作成を進める。
2. RTOS 選択の画面にて、 ` FreeRTOS ` を選択する。  
    <img src="../images/r3_FreeRTOS_project_01.png" width=60%>
3.  ` 次へ ` を押下する。  
    <img src="../images/r3_FreeRTOS_project_02.png" width=60%>
4.  ` FreeRTOS - Minimal - Static Allocation ` を選択する。  
    <img src="../images/r3_new_project_rtos_01.png" width=60%>
5.  ` 終了 ` を押下する。  
    <img src="../images/r3_new_project_rtos_02.png" width=60%>
> 確認：生成された configuration.xml ファイルを開き、 ` Stacks ` タブに ` FreeRTOS Port ` の Stack を確認できれば成功。  
    <img src="../images/r3_fsp_config_20.png" width=60%>

### 5.2 題材5:複数タスク
この節では、 LED を点滅させるタスクとボタンを押した回数を数えるタスクを同時に動かすプログラムを FreeRTOS で実装する。  
なお、本ボードでは配線の必要はない。  

1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで開く。  
    <img src="../images/r3_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにて LED が接続されているピン (P2 > P207) の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r3_fsp_config_02.png" width=60%>
3.   ` Pins ` タブにてスイッチが接続されているピン (P3 > P304) の ` Pull up/down ` 項目を ` Input pull-up ` に設定する。  
    <img src="../images/r3_fsp_config_19.png" width=60%>
4.   ` Stacks ` タブにて ` Threads ` ペインのツリーから ` New Thread ` を選択する。  
    <img src="../images/r3_fsp_config_05.png" width=60%>
5.   ` Threads ` ペインの ` Remove ` ボタンを押下することで ` New Thread ` を削除する。  
    <img src="../images/r3_fsp_config_06.png" width=60%>
6.   ` Threads ` ペインの ` New Thread ` ボタンを押下することでスレッドを生成する。  
    <img src="../images/r3_fsp_config_08.png" width=60%>
7.   ` プロパティー ` タブにて ` Thread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | sw_thread |
        | Name | SW Thread |

        <img src="../images/r3_fsp_config_09.png" width=60%>
8.   ` Threads ` ペインの ` New Thread ` ボタンを押下することでもう一つスレッドを生成する。  
9.   ` プロパティー ` タブにて ` Thread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | led_thread |
        | Name | LED Thread |

        <img src="../images/r3_fsp_config_10.png" width=60%>
10. ` Stacks ` タブにて ` Threads ` ペインのツリーから ` SW Thread ` を選択する。  
    <img src="../images/r3_fsp_config_11.png" width=60%>
11. ` Stacks ` タブにて ` Stacks ` ペインの ` New Stack ` ボタンを押下する。  
    <img src="../images/r3_fsp_config_12.png" width=60%>
12. ` Connectivity `  >  ` UART(r_sci_uart) ` を選択することで、スレッドに UART モジュールを追加する。  
    <img src="../images/r3_fsp_config_13.png" width=60%>
13. ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r3_fsp_config_14.png" width=60%>  
    > 注意： ` configuration.xml ` ファイルを保存せずに ` Generate Project Content ` ボタンを押下すると次の画面が出る。  
    >  ` 続行 ` ボタンを押下することでファイルを保存して続けることができる。
    > <img src="../images/r3_generate_content.png" width=60%>  
14. ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` sw_thread_entry.c ` をダブルクリックすることで開く。  
    このファイルはスイッチについてのスレッドを扱うファイルである。  
15. エディターにて ` sw_thread_entry.c ` ファイルの冒頭に次のコードを記入する。  
    (コマンドブロックは、自動生成された ` sw_thread.h ` のインクルード行からを記載している。)
    ```c
    #include "sw_thread.h"
    #include <stdio.h>
    ```
16. エディターにて ` sw_thread_entry.c ` ファイルの ` sw_thread_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成されたコメント ` SW Thread entry function ` から、自動生成された ` sw_thread_entry ` 関数の終わりまでを記載している。)
    ```c
    /* SW Thread entry function */
    /* pvParameters contains TaskHandle_t */
    void sw_thread_entry(void *pvParameters)
    {
        FSP_PARAMETER_NOT_USED (pvParameters);

        bsp_io_level_t sw_level;
        bsp_io_level_t previous_sw1_level = BSP_IO_LEVEL_HIGH;
        uint16_t sw1_press_count = 0;
        char sw1_press_count_str [8];

        R_SCI_UART_Open(&g_uart0_ctrl, &g_uart0_cfg);

        while(1)
        {
            // スイッチ(SW1)のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // スイッチ(SW1)のピン状態が「押されていない」状態から「押されている」状態に変わったときにスイッチが押された回数を出力する
            if (sw_level == BSP_IO_LEVEL_LOW)
            {
                if (previous_sw1_level == BSP_IO_LEVEL_HIGH)
                {
                    snprintf(sw1_press_count_str, sizeof(sw1_press_count_str), "%d\r\n", ++sw1_press_count);
                    R_SCI_UART_Write(&g_uart0_ctrl, (const uint8_t *)sw1_press_count_str, strlen(sw1_press_count_str));
                }
            }

            // スイッチ(SW1)のピン状態を直前の状態として保存
            previous_sw1_level = sw_level;

            // 10msタスクを待ち状態にする
            vTaskDelay(pdMS_TO_TICKS(10));
        }
    }
    ```
17.  ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` led_thread_entry.c ` をダブルクリックすることで開く。  
    このファイルは LED についてのスレッドを扱うファイルである。  
18. エディターにて ` led_thread.entry.c ` ファイルの ` led_thread_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成されたコメント ` LED Thread entry function ` から、自動生成された ` led_thread_entry ` 関数の終わりまでを記載している。)
    ```c
    /* LED Thread entry function */
    /* pvParameters contains TaskHandle_t */
    void led_thread_entry(void *pvParameters)
    {
        FSP_PARAMETER_NOT_USED (pvParameters);

        bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

        while (1)
        {
            // LED(LED1)のON,OFFを切り替える
            led_state = (led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);
            R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);

            // 500msタスクを待ち状態にする
            vTaskDelay (pdMS_TO_TICKS(500));
        }
    }
    ```
19.  上部メニューから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r3_build_project_01.png" width=60%>
20.  [6.2 デバッグの開始](#62-デバッグの開始)に従い、手順1から手順6を行うことでプログラムの書き込みとデバッグを行う。
 
> 確認：マイコンボード上の LED が 500ms ごとに点滅していて、スイッチを押した回数がシリアルターミナルで受信され表示されれば成功  
> <img src="../images/r2_press_sw_01.png" width=40%><img src="../images/r2_check_teraterm_01.png" width=30%>  
> 備考：シリアルターミナルの通信設定は[2.2 通信設定(ポート、ボーレートなど)](#22-通信設定ポートボーレートなど)を参照する。

> 注意：もう一方のスイッチを押すとボードがリセットされるため、デバッグが中断される。

### 5.3 題材6:タスク間通信
この節では、 LED の点滅速度をボタンを押して切り替えるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  

1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで開く。  
    <img src="../images/r3_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにて LED が接続されているピン (P2 > P207) の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r3_fsp_config_02.png" width=60%>
3.   ` Pins ` タブにてスイッチが接続されているピン (P3 > P304) の ` Pull up/down ` 項目を ` Input pull-up ` に設定する。  
    <img src="../images/r3_fsp_config_19.png" width=60%>
4.   ` Stacks ` タブにて ` Threads ` ペインのツリーから ` New Thread ` を選択する。  
    <img src="../images/r3_fsp_config_05.png" width=60%>
5.   ` Threads ` ペインの ` Remove ` ボタンを押下することで ` New Thread ` を削除する。  
    <img src="../images/r3_fsp_config_06.png" width=60%>
6.   ` Threads ` ペインの ` New Thread ` ボタンを押下することでスレッドを生成する。  
    <img src="../images/r3_fsp_config_08.png" width=60%>
7.   ` プロパティー ` タブにて ` Thread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | sw_thread |
        | Name | SW Thread |

        <img src="../images/r3_fsp_config_09.png" width=60%>
8.   ` Threads ` ペインの ` New Thread ` ボタンを押下することでもう一つスレッドを生成する。  
9.   ` プロパティー ` タブにて ` Thread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | led_thread |
        | Name | LED Thread |

        <img src="../images/r3_fsp_config_10.png" width=60%>
10.  ` Stacks ` タブにて ` Objects ` ペインの ` New Object ` ボタンを押下する。  
    <img src="../images/r3_fsp_config_15.png" width=60%>
11.  ` Queue ` を選択することでキューオブジェクトを追加する。  
    <img src="../images/r3_fsp_config_16.png" width=60%>
12.  ` プロパティー ` タブにて ` Symbol ` 、 ` Item Size (Bytes) ` および ` Queue Length (Items) ` を次のように設定する。
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | g_blink_mode_queue |
        | Item Size (Bytes) | 1 |
        | Queue Length (Items) | 1 |

        <img src="../images/r3_fsp_config_17.png" width=60%>
13.  ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r3_fsp_config_18.png" width=60%>  
        > 注意： ` configuration.xml ` ファイルを保存せずに ` Generate Project Content ` ボタンを押下すると次の画面が出る。  
        >  ` 続行 ` ボタンを押下することでファイルを保存して続けることができる。
        > <img src="../images/r3_generate_content.png" width=60%>  
14.  ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` sw_thread_entry.c ` をダブルクリックすることで開く。
15. エディターにて ` sw_thread.entry.c ` ファイルの ` sw_thread_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成されたコメント ` SW Thread entry function ` から、自動生成された ` sw_thread_entry ` 関数の終わりまでを記載している。)
    ```c
    /* SW Thread entry function */
    /* pvParameters contains TaskHandle_t */
    void sw_thread_entry(void *pvParameters)
    {
        FSP_PARAMETER_NOT_USED (pvParameters);

        bsp_io_level_t sw_level;
        bsp_io_level_t previous_sw1_level = BSP_IO_LEVEL_HIGH;
        uint8_t blink_mode = 0;

        while (1)
        {
            // スイッチ(SW1)のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // スイッチ(SW1)のピン状態が「押されていない」状態から「押されている」状態に変わったときに点滅モードを切り替える
            if (sw_level == BSP_IO_LEVEL_LOW)
            {
                if (previous_sw1_level == BSP_IO_LEVEL_HIGH)
                {
                    blink_mode = (blink_mode == 0 ? 1 : 0);
                }
            }

            // キューに点滅モード状態を渡す
            xQueueOverwrite(g_blink_mode_queue, &blink_mode);

            // スイッチ(SW1)のピン状態を直前の状態として保存する
            previous_sw1_level = sw_level;

            // 10msタスクを待ち状態にする
            vTaskDelay (pdMS_TO_TICKS(10));
        }
    }
    ```
16.  ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` led_thread_entry.c ` をダブルクリックすることで開く。
17. エディターにて ` led_thread.entry.c ` ファイルの ` led_thread_entry ` 関数を次のように書き換える。  
    (コマンドブロックは、自動生成されたコメント ` LED Thread entry function ` から、自動生成された ` led_thread_entry ` 関数の終わりまでを記載している。)
    ```c
    /* LED Thread entry function */
    /* pvParameters contains TaskHandle_t */
    void led_thread_entry(void *pvParameters)
    {
        FSP_PARAMETER_NOT_USED (pvParameters);

        uint8_t led_state = BSP_IO_LEVEL_LOW;
        uint8_t blink_mode = 0;
        uint16_t wait_time = 50;
        uint16_t loop_count = wait_time;

        while (1)
        {
            // キューから取得した点滅モード状態によってwait_timeを変更する
            if (xQueueReceive(g_blink_mode_queue, &blink_mode, portMAX_DELAY)
                == pdPASS)
            {
                wait_time = (blink_mode == 1 ? 10 : 50);
            }

            // loop_countが0になるたびにLED(LED1)のON,OFFを切り替える
            if (--loop_count <= 0)
            {
                led_state = (led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);
                R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);
                loop_count = wait_time;
            }
        }
    }
    ```
18.  上部メニューから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r3_build_project_01.png" width=60%>
19.  [6.2 デバッグの開始](#62-デバッグの開始)に従い、手順1から手順6を行うことでプログラムの書き込みとデバッグを行う。
 
> 確認：スイッチを押すたびにマイコンボード上の LED の点滅速度が 500ms と 100ms で切り替われば成功  
> <img src="../images/r2_press_sw_01.png" width=40%>

> 注意：もう一方のスイッチを押すとボードがリセットされるため、デバッグが中断される。

## 6. デバッグ
この章では、 e² studio からデバッグを行う方法について記載する。

### 6.1 デバッガの接続(配線図・写真)
本ボードには JLink というデバッガが内蔵されているため、追加でデバッガを接続する必要はない。

### 6.2 デバッグの開始
この節では、 e² studio から JLink を使って、ビルド済みプロジェクトのデバッグを開始する。  

1.  上部メニューから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r3_write_and_debug_01.png" width=60%>
2. デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r3_write_and_debug_02.png" width=60%>
3.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、デバッグを開始する。  
    <img src="../images/r3_write_and_debug_03.png" width=60%>
4.  ` パースペクティブ切り替えの確認 ` ダイアログにて ` 切り替え ` ボタンを押下することで ` デバッグ・パースペクティブ ` に切り替える。  
    <img src="../images/r3_write_and_debug_04.png" width=40%>
5.  エントリポイント(ResetHandler 関数)でデバッグが一時停止した(デバッグタブのツリーに ` Reset_Handler() ` が表示された)のち、ツールバーから ` 再開 (F8キー) ` を押下することで次のエントリポイント(main 関数)までのデバッグを行う。  
    <img src="../images/r3_write_and_debug_05.png" width=60%>
6.  エントリポイント(main 関数)でデバッグが一時停止した(デバッグタブのツリーに ` main() ` が表示された)のち、ツールバーから ` 再開 (F8キー) ` を押下することで main 関数開始以降のデバッグを行う。  
    <img src="../images/r3_write_and_debug_06.png" width=60%>

> 確認：マイコンボードが期待通りに動作すれば成功。  
> 備考：ツールバーから ` 中断 ` を押下する、またはブレークすることで、デバッグビューにて各スレッドで実行された関数を確認できる。  
> <img src="../images/r3_write_and_debug_07.png" width=60%>

### 6.3 ブレークポイント・ステップ実行
この節では、 e² studio から JLink を使って、デバッグ実行中のプログラムを任意の行でブレークし、各種ステップ実行を行う。  

#### 6.3.1 ステップイン実行
この項では、デバッグ実行中のプログラムを任意の行でブレークし、ステップイン実行を行う。  

1.  エディターにて、ブレークしたい行の行番号の左列をダブルクリックすることで、ブレークポイントを設定する。  
    <img src="../images/r3_break_step_01.png" width=60%>
2.  ツールバーから ` ステップイン  (F5キー) ` を押下することでステップイン実行を行う。  
    <img src="../images/r3_break_step_02.png" width=60%>

> 確認：関数呼び出し行で手順を行ったときに、現在の命令ポインターがその関数の内部を示していたら成功  
> <img src="../images/r3_break_step_03.png" width=60%>

#### 6.3.2 ステップオーバー実行
この項では、デバッグ実行中のプログラムを任意の行でブレークし、ステップオーバー実行を行う。

1.  エディターにて、ブレークしたい行の行番号の左列をダブルクリックすることで、ブレークポイントを設定する。  
    <img src="../images/r3_break_step_01.png" width=60%>
2.  ツールバーから ` ステップオーバー  (F6キー) ` を押下することでステップイン実行を行う。  
    <img src="../images/r3_break_step_04.png" width=60%>

> 確認：関数呼び出し行で手順を行ったときに、現在の命令ポインターが呼び出し行の次の行を示していたら成功  
> <img src="../images/r3_break_step_05.png" width=60%>

### 6.4 変数・メモリ・レジスタの確認
この節では、デバッグ実行中の変数・メモリ・レジスタの状態を確認する。

#### 6.4.1 変数の確認
この項では、デバッグ実行中の変数の状態を確認する。

1.  ` 変数ビュー ` を確認することで変数名と値を確認する。  
    <img src="../images/r3_check_variable_01.png" width=60%>

> 確認：題材6の ` led_thread_entry ` 関数内の変数 ` blink_mode ` 宣言箇所でブレークしたとき、変数ビューにて変数 ` blink_mode ` の値が ` 0 ` であることを確認できれば成功  
> <img src="../images/r3_check_variable_02.png" width=60%>

#### 6.4.2 メモリの確認
この項では、デバッグ実行中のメモリの状態を確認する。

1.  ` メモリービュー ` にて ` メモリー・モニターの追加 ` ボタンを押下する。  
    <img src="../images/r3_check_memory_01.png" width=60%>
2.  ` モニター・メモリー ` ダイアログに確認したい変数などのアドレスを入力する。  
    <img src="../images/r3_check_memory_02.png" width=30%>
3.  ` OK ` ボタンを押下することで ` モニター・メモリー ` ダイアログを閉じる。  
    <img src="../images/r3_check_memory_03.png" width=30%>
4.  ` メモリービュー ` にて、モニターしているアドレスのメモリ状態を確認する。  
    <img src="../images/r3_check_memory_04.png" width=60%>

> 確認：題材6の ` led_thread_entry ` 関数内の変数 ` blink_mode ` 宣言箇所でブレークしている状態で ` メモリービュー ` にて変数アドレス ` &blink_mode ` を追加したときに、そのアドレスのメモリ状態が ` 00 ` であることを確認できれば成功

#### 6.4.3 レジスタの確認
この項では、デバッグ実行中のレジスタの状態を確認する。

1.  ` レジスタービュー ` にて ` 汎用レジスタ ` 項目をオープンすることでレジスタの状態を確認する。  
    <img src="../images/r3_check_register_01.png" width=60%>

> 確認：任意の行でブレークしている状態で、 ` レジスタービュー ` にて ` 汎用レジスタ ` 内の ` pc ` 項目の値が現在の命令ポインターのアドレスと一致していれば成功  
> <img src="../images/r3_check_register_02.png" width=60%>

## 7. トラブルシューティング
この章では、本書の手順を進める際に発生する不具合、トラブルの原因と対処方法を記載する。  
| 症状 | 原因 | 対処 |
| :-- | :-- | :-- |
| 画像の画面が表示され `Next>` が押下できない <br> <img src="..\images\r1_trouble_01.png" width=50%> | `インストールフォルダ` 内に想定外のファイルが含まれている | `インストールフォルダ` を削除しインストールを再度実施する |
| ボードを接続してもデバイスマネージャーにシリアルデバイスが表示されない | USB ケーブルの断線 <br> ボードの故障 | 必要に応じ機材を交換する |

## 8. 参考資料

- [ルネサスRAファミリビギナーズガイド](https://www.renesas.com/ja/document/gde/1520091)
- [統合開発環境 e² studio 2023-10 以上 ユーザーズマニュアル クイックスタートガイド](https://www.renesas.com/ja/document/qsg/renesas-ra-family-e2-studio-2023-10-or-higher-quick-start-guide?queryID=741640390418727f4c23eb0aa50d46ce)
- [RA FSP ドキュメント](https://renesas.github.io/fsp/index.html)


<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->

<!--
  記述ルール(書きぶりを全章でそろえる)
  1. 見出し:章は「## 1. 開発環境構築」、節は「### 1.1 ツールのインストール」の形にする。
  2. 手順:番号付きリストで書き、1つの番号に1つの操作。文末は「〜する。」にそろえる。
  3. 確認:手順のあとに「> 確認:〜れば成功」と、成功したかどうかの判断方法を書く。
  4. 注意:まちがえやすい所は「> 注意:〜」と書く。
  5. 画像:画面操作にはスクリーンショットを付ける。images/ に置き、名前は担当番号から始める(例:p1_ext.png)。
  6. 図:処理の流れやタスクの関係は Mermaid で書く。配線は図か写真で、ピン番号と信号名を書く。
  7. プログラム:手順書の中にコードブロックで書き、日本語のコメントを付ける。
  8. バージョン:ツールと SDK のバージョンを書く。
  9. 用語:同じものは同じことばで書く。英数字は半角で、日本語との間に半角スペースを入れる。
  10. つまずいた点:第7章に必ず記録する。
-->
