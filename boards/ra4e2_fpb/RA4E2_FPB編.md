<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# 【ボード名】開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | FPB-RA4E2 |
| 開発言語 | C言語 |
| IDE・ツール | e² studio 2026-07 (26.7.0)|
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
| 0.9 | 2026/12/03 | 鵜飼 康太 | 1章修正 |
| 0.10 | 2026/12/03 | 鵜飼 康太 | 3章修正 |


---

## 0. 概要
本書では、FPB-RA4E2を用いた組み込み開発の手順について記載する。<br>

### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->
本書は、FPB-RA4E2を用いた組み込み開発を行う研修生向けに作られており、これを読んだ研修生が下記の要項を達成できることを目的とする。<br>
 - FPB-RA4E2 を用いる開発環境の構築
 - e² studio と Tera Term を用いた開発手順の理解

### 0.2 必要な機材

| 品名 | 数量 | 備考 |
| :- | :- | :- |
| FPB-RA4E2 | 1人1台 | - |
| microB-USB変換ケーブル | 1人1台 | データ通信対応 |
| CH340E USBシリアル変換モジュール | 1人1台 | 必要に応じて使用する |
| ジャンパワイヤ(オス-メス) | - | 必要に応じて使用する |

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->
| 用語 | 概要 |
| :- | :- |
| マイコン | CPUやメモリ、入出力を1つにまとめた小型コンピュータ |
| FPB-RA4E2 | ルネサス エレクトロニクスが開発した32ビットマイクロコントローラ（RA4シリーズ）のエントリー向け製品グループ |
| MCU | CPU・メモリ・入出力機能などを1つのチップにまとめた小型の半導体 |
| FSP(Flexible Software Package) | ルネサス製マイコン・マイクロプロセッサを用いた組み込みシステム開発向けのソフトウェアパッケージ |
| e² studio | ルネサス エレクトロニクス社提供のルネサスマイコン用統合開発環境(IDE) |
| Tera Term | Windows向けの無料・オープンソースのターミナルエミュレータ |

---

## 1. 開発環境構築
この章では、 FPB-RA4E2の開発に使用するツール・ドライバをインストールする。  

使用するツールを次に示す。
 - e² studio
 - Tera Term

使用するドライバを次に示す。  
 - FSP(Flexible Software Package)  

### 1.1 ツールのインストール
この節では、FPB-RA4E2 の開発に使用するツールである、 e² studio と Tera Term をインストールする。  

#### e² studio
e² studio をインストールする手順を示す。  
1. [Renesas 公式 GitHub](https://github.com/renesas/fsp/releases) にアクセスする。  

1. GitHubページ内の `here` から e² studio のインストーラをダウンロードする。  
<img alt="e² studio ダウンロードの画面" src="../images/R1_e2install_01.png" width=60%>  

1. ダウンロードした `setup_fsp_v6_6_0_e2s_v2026-07.exe` を起動する。  
<img alt="e² studio ダウンロード選択の画面" src="../images/R1_e2install_02.png" width=60%>  

1.  `Current user` を押下する。  
<img alt="インストールモードの選択の画面" src="../images/R1_e2install_03.png" width=60%>  

1.  `Quick Install` を押下する。  
<img alt="インストール形式選択の画面" src="../images/R1_e2install_04.png" width=60%>  

1.  `Next>` を押下する。  
<img alt="インストール形式選択次への画面" src="../images/R1_e2install_05.png" width=60%>  

1.  `Next>` を押下する。  
<img alt="インストール条件精査の画面" src="../images/R1_e2install_06.png" width=60%>  

1.  `ソフトウェア契約の条件に同意します` を押下する。    
<img alt="使用許諾契約書の同意の画面" src="../images/R1_e2install_07.png" width=60%>  

1.  `インストール` を押下する。  
<img alt="インストール開始の画面" src="../images/R1_e2install_08.png" width=60%>  
    >確認：次の画面が表示されればインストール成功   
    <img alt="インストール完了の画面" src="../images/R1_e2install_09.png" width=60%>  

#### Tera Term
Tera Term をインストールする手順を示す。  
1. [TerTerm 公式 GitHub](https://github.com/TeraTermProject/teraterm/releases) にアクセスする。  

1. GitHubページ下部の **Assets** から `Tera Term-5.7.1-x64.exe` をダウンロードする。  
<img alt="Tera Term ダウンロードの画面" src="../images/R1_ttinstall_01.png" width=60%>  

1. ダウンロードした `Tera Term-5.7.1-x64.exe` を起動する。  
<img alt="Tera Term ダウンロード選択の画面" src="../images/R1_ttinstall_02.png" width=60%>  

1.  `現在のユーザー用にインストール(M)(推奨)` を押下する。  
<img alt="インストールモードの選択の画面" src="../images/R1_ttinstall_03.png" width=60%>  

1.  `OK` を押下する。  
<img alt="セットアップ言語選択の画面" src="../images/R1_ttinstall_04.png" width=60%>  

1.  `同意する(A)` を押下する。  
<img alt="使用許諾契約書の画面" src="../images/R1_ttinstall_05.png" width=60%>  

1.  `次へ(N)` を押下する。  
<img alt="使用許諾契約書次への画面" src="../images/R1_ttinstall_06.png" width=60%>  

1.  `次へ(N)` を押下する。  
<img alt="インストール先指定の画面" src="../images/R1_ttinstall_07.png" width=60%>  

1.  `次へ(N)` を押下する。  
<img alt="コンポーネントの選択の画面" src="../images/R1_ttinstall_08.png" width=60%>  

1.  `日本語(J)` を押下する。    
<img alt="言語の選択の画面" src="../images/R1_ttinstall_09.png" width=60%>  

1.  `次へ(N)` を押下する。  
<img alt="言語の選択次への画面" src="../images/R1_ttinstall_10.png" width=60%>  

1.  `次へ(N)` を押下する。  
<img alt="スタートメニューフォルダーの指定画面" src="../images/R1_ttinstall_11.png" width=60%>  

1.  `次へ(N)` を押下する。  
<img alt="追加タスクの選択の画面" src="../images/R1_ttinstall_12.png" width=60%>  

1.  `インストール(I)`を押下する。  
<img alt="インストール準備完了の画面" src="../images/R1_ttinstall_13.png" width=60%>  
    >確認：次の画像が表示されればインストール成功  
    <img alt="インストール完了の画面" src="../images/R1_ttinstall_14.png" width=60%>  

### 1.2 ドライバのインストール
[1.1 ツールのインストール](#11-ツールのインストール)にて FSP が同梱された e² studio をインストールするため、本節で FSP のインストールはしない。 

### 1.3 インストールできたことの確認
本節では、 ツール・ドライバがインストールできたことの確認として、e² studio と Tera Term を起動する。  

#### e² studio の起動
e² studio を起動する手順を示す。
1. 下記に示すパスから、 `e2studio.exe` を起動する。  
    >パス： C:\Users\\<user_name>\\AppData\\Local\\Programs\\Renesas\\RA\\e2studio_v2026-07_fsp_v6.6.0\\eclipse  

    <img alt="e² studio 選択の画面" src="../images/R1_e2check_01.png" width=60%>  

1.  `この選択をデフォルトとして使用し、今後この質問を表示しない(U)` を押下する。  
<img alt="ワークスペース作成の画面" src="../images/R1_e2check_02.png" width=60%>  

1.  `起動` を押下する。  
<img alt="e² studio 起動の画面" src="../images/R1_e2check_03.png" width=60%>  
    >確認： e² studio のウィンドウが表示されれば成功
    <img alt="e² studio 起動後の画面" src="../images/R1_e2check_04.png" width=60%>  

#### Tera Term の起動
Tera Term を起動する手順を示す。  
1. 下記に示すパスから、 `ttermpro.exe` を起動する。  
    >パス： C:\\Users\\<user_name\\AppData\\Local\\Programs\\teraterm5  

    <img alt="Tera Term 選択の画面" src="../images/R1_ttcheck_01.png" width=60%>  
>確認： Tera Term のウィンドウが表示されれば成功  
<img alt="Tera Term 起動後の画面" src="../images/R1_ttcheck_02.png" width=60%>  

## 2. シリアルターミナルの使い方
この章では、シリアル通信によって FPB-RA4E2 を動作させる手順について記載する。  

### 2.1 使用するツールと接続方法
この節では、 FPB-RA4E2 を PC に接続する。  

#### 2.1.1 使用ツール一覧
この項では、シリアル通信、および動作確認に使用するツールを示す。  
 - Tera Term  
 - e² studio  

#### 2.1.2 接続方法
この項では、FPB-RA4E2 を PC に接続する。  

1. 変換ケーブルの microB 端子を FPB-RA4E2 に接続する。  
    <img alt="マイコン接続の画面" src="../images/r1_mcconnect_01.jpg" width=30%>  
2. 変換ケーブルの USB 端子を PC に接続する。  
    <img alt="PC 接続の画面" src="../images/r1_mcconnect_02.jpg" width=30%>  
> 確認：デバイスマネージャーの `ポート(COM と LPT)` 下に `USB シリアルデバイス (COM4)` があれば成功  
<img alt="PC 接続後の画面" src="../images/r1_mccheck_01.png" width=60%>  

### 2.2 通信設定(ポート、ボーレートなど)
この節では、 Tera Term にて FPB-RA4E2 のシリアル通信の設定をする。   

1. Tera Term を起動する。  
2.  `シリアル通信` を選択する。  
    <img alt="通信形式指定の画面" src="..\images\r1_ttsetserial_01.png" width=30%>  
3.  `COM4: USB シリアル デバイス (COM4)` を選択する。  
    <img alt="通信形式指定完了の画面" src="..\images\r1_ttsetserial_02.png" width=30%>  
4.  `OK` を押下する。  
    <img alt="通信形式指定完了の画面" src="..\images\r1_ttsetserial_03.png" width=30%>  
5.  メニューから `設定(S)` > `シリアルポート(E)...` を選択することでシリアルポートのオプションを開く。  
    <img alt="設定欄を開くの画面" src="..\images\r1_ttsetserial_04.png" width=50%>  
6.  `スピード(E)` を `115200` に設定する。  
    <img alt="数値変更の画面" src="..\images\r1_ttsetserial_05.png" width=50%>  
7.  `OK` を押下する。  
    <img alt="通信設定完了の画面" src="..\images\r1_ttsetserial_06.png" width=50%>  
> 確認：[2.3 動作確認](#23-動作確認)にてテストコードが実行できれば成功

### 2.3 動作確認
この節では、動作確認として e² studio を用いてテストコードを実行する。   

1.  [GitHub](https://github.com/hip-systrain/doc-RA4E2_FPB) から `test_uart.zip` をダウンロードする。  
    <img alt="プロジェクトダウンロードの画面" src="..\images\r1_testuart_01.png" width=50%>  
2.  e² studio を起動する。  
3. メニューから `ファイル(F)` > `インポート(I)` を選択することでインポートウィザードを開く。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_02.png" width=50%>  
4.  `一般` > `既存プロジェクトをワークスペースへ` を選択する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_03.png" width=30%>  
5.   `次へ(N)` を押下する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_04.png" width=30%>  
6.   `アーカイブ・ファイルの選択` を選択する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_05.png" width=30%>  
7.   `参照(R)` を押下する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_06.png" width=30%>  
8.  ダウンロードフォルダ内の `test.zip` を選択する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_07.png" width=50%>  
9.   `開く(O)` を押下する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_08.png" width=50%>  
10.  `終了(F)` を押下する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_09.png" width=30%>  
11. プロジェクト・エクスプローラーから `test_uert` を選択する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_10.png" width=50%>  
12. メニューから `プロジェクト(P)` > `プロジェクトのビルド(B)` を選択することでプロジェクトをビルドする。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_11.png" width=50%>  
13. メニューから `実行(R)` > `デバッグの構成(B)...` を選択することでデバッグの構成ウィザードを開く。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_12.png" width=50%>  
14.  デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_13.png" width=50%>  
15.  デバッグの構成ウィザード下部の `デバッグ(D)` を押下することで、コードの書き込みとデバッグを開始する。  
    <img alt="通信設定完了の画面" src="..\images\r1_testuart_14.png" width=50%>  
16.  `切り替え` を押下する。  
    <img alt="パースペクティブの画面" src="..\images\r1_testuart_15.png" width=50%>  
17.  `ステップオーバー(F6)` を押下し `entry 関数` の処理に入る。  
    <img alt="デバッグ中の画面" src="..\images\r1_testuart_16.png" width=50%>  
> 確認：デバッグ後、 Tera Term の画面に `Hello World` の文字が 1s ごとに表示されていれば成功  
<img alt="通信設定完了の画面" src="..\images\r1_testuartcheck_01.png" width=50%>  

## 3. プロジェクト作成
この章では、e² studio にて新規にFPB-RA4E2用のプロジェクトを作成する手順と、プロジェクトの構成について記載する。  

### 3.1 新規プロジェクトの作成
この節では、RTOSなしの新規プロジェクトを作成する。  
1. タスクバーから `ファイル` > `新規` > `Renesas C/C++ Project` > `Renesas RA` を選択する。  
<img alt="ファイル作成開始の画面" src="../images/R1_e2newproject_01.png" width=60%>  

1.  `Renesas RA C/C++ Project` を押下する。  
<img alt="テンプレ選択の画面" src="../images/R1_e2newproject_02.png" width=60%>  

1.  `次へ` を押下する。  
<img alt="テンプレ選択次への画面" src="../images/R1_e2newproject_03.png" width=60%>  

1.  `Project name`を記入する。  
<img alt="プロジェクト名入力の画面" src="../images/R1_e2newproject_04.png" width=60%>  

1.  `次へ` を押下する。  
<img alt="プロジェクト名入力次への画面" src="../images/R1_e2newproject_05.png" width=60%>  

1.  `Device Selection` の `Board` を `FPB-RA4E2` に設定する。  
<img alt="ボード選択の画面" src="../images/R1_e2newproject_06.png" width=60%>  

1.  `次へ` を押下する。  
<img alt="ボード選択次への画面" src="../images/R1_e2newproject_07.png" width=60%>  

1.  `次へ` を押下する。  
<img alt="バンドル選択次への画面" src="../images/R1_e2newproject_08.png" width=60%>  

1.  `次へ` を押下する。  
<img alt="プロジェクトタイプ選択次への画面" src="../images/R1_e2newproject_09.png" width=60%>  

1.  `次へ` を押下する。  
<img alt="RTOS選択の画面" src="../images/R1_e2newproject_10.png" width=60%>  

1.  `Bare Metal - minimal` を選択する。  
<img alt="Minimal選択の画面" src="../images/R1_e2newproject_11.png" width=60%>  

1.  `終了` を押下する。  
<img alt="プロジェクト作成設定完了の画面" src="../images/R1_e2newproject_12.png" width=60%>  
    >確認： `プロジェクト・ワークスペース` 内に作成したプロジェクトが作成されていれば成功  
    <img alt="プロジェクト作成後の画面" src="../images/R1_e2newproject_13.png" width=60%>  

### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)
この節ではプロジェクトの構成とフォルダ・ファイルの役割について記載する。  

プロジェクト直下のフォルダとファイルの概要、およびユーザーによる編集の可・不可を表〇に示す。  
**表〇：**  
| フォルダ / ファイル名 | 概要 | ユーザーによる編集 |
| :- | :- | :-: |  
| ra | FSP のドライバ本体や CMSIS 関連ファイルを格納するフォルダ | × |  
| ra_gen | ピン設定やドライバ初期化コードなど FSP が自動生成するソース・ヘッダファイルを格納するフォルダ | × |  
| src | ユーザーが記述するアプリケーションコードを格納するフォルダ | ○ |  
| Debug | ビルド成果物を格納するフォルダ | × |  
| ra_cfg | スマート・コンフィグレータの設定をもとに自動生成されるヘッダを格納するフォルダ | × |  
| script | リンカスクリプトやビルド・配置制御用のスクリプトを格納するフォルダ | 〇 |  
| configuration.xml | ピン配置・クロック・ドライバ構成を保存するFSPの設定ファイル<br>ソースコードの自動生成を行う | 〇 |  

#### コンフィグレーションエディタ (configration.xml)
ソースコードの自動生成およびFSPの設定は、プロジェクト直下にある `configuration.xml` を押下することで表示される `コンフィグレーションエディタ` から行う。  
コンフィグレーションエディタの構成を図〇に示す。  
図〇：<!--(生成ボタン、タブの中身、タブ一覧、を示す)-->  
<img alt="コンフィグレーションエディタ構成の画面" src="../images/R1_e2config.png" width=60%>   
①：押下することでソースコードが自動生成される  
②：FSPの設定を行う  
③：FSPの設定するタブを切り替える  

コンフィグレーションエディタのタブについて、各タブの概要を表〇に示す。タブの詳細は[Renesas公式資料](https://www.renesas.com/ja/document/qsg/renesas-ra-family-e2-studio-2023-10-or-higher-quick-start-guide?queryID=741640390418727f4c23eb0aa50d46ce)を参照すること。  
表：  
| タブ名 | 概要 |
|:-|:-|
| Summary | プロジェクトの概要が記載されている |
| BSP | FSPのバージョン、ボード、デバイスの設定を変更する |
| Clocks | アプリケーションの初期クロックの設定を変更する |
| Pins | プロジェクトの端子構成の設定を変更する |
| Interrupts | 割り込みのイベントをせっていする |
| Event Links | イベントリンクコントローラ(ELC)の設定を変更する |
| Stacks | モジュールおよびモジュール間の設定を変更する |
| Components | モジュールを追加・削除する |


## 4. コーディング・ビルド・書込み(RTOSなし)

<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->

### 4.1 題材1:LED点滅
この節では、LEDを500msごとに点滅させるプログラムを作成する。  
なお、本ボードでは配線の必要はない。  
1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで選択する。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにてLED1が接続されているピン(P207)の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>
4.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで選択する。  
    <img src="../images/r2_cording_01.png" width=60%>
5.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数内に次のコードを記入する。
    ```c
    void hal_entry(void)
    {
        bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

        while(1)
        {
            // LED1のON,OFFを反転する
            led_state = (led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);
            R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);

            // 500ms待機する
            R_BSP_SoftwareDelay(500, BSP_DELAY_UNITS_MILLISECONDS);
        }

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
6.  上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
7.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r2_write_and_debug_01.png" width=60%>
8.  デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r2_write_and_debug_02.png" width=60%>
9.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r2_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

### 4.2 題材2:ボタン入力
この節では、スイッチを押している間LEDを点灯させるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  
1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで選択する。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにてLED1が接続されているピン(P207)の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>
4.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで選択する。  
    <img src="../images/r2_cording_01.png" width=60%>
5.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数内に次のコードを記入する。
    ```c
    void hal_entry(void)
    {
        bsp_io_level_t sw_level;
        bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

        while(1)
        {
            // SW1のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // SW1が押下されているときにled_stateを点灯状態にする。
            led_state = (sw_level == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);

            // LED1の状態を更新する
            R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);
        }

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
6.  上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
7.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r2_write_and_debug_01.png" width=60%>
8.  デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r2_write_and_debug_02.png" width=60%>
9.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r2_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

### 4.3 題材3:UART出力

この節では、スイッチを押した回数を数えるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  
1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで選択する。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにてLED1が接続されているピン(P207)の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Stacks ` タブにて ` Stacks ` ペインの ` New Stack ` ボタンを押下する。  
    <img src="../images/r2_fsp_config_05.png" width=60%>
4.   ` Connectivity `  >  ` UART(r_sci_uart) ` を選択することで、スレッドに UART モジュールを追加する。  
    <img src="../images/r2_fsp_config_06.png" width=60%>
5.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>
6.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで選択する。  
    <img src="../images/r2_cording_01.png" width=60%>
7.  エディターにて ` hal_entry.c ` ファイルの冒頭に次のコードを記入する。
    ```c
    #include <stdio.h>
    ```
8.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数内に次のコードを記入する。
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
            // SW1のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // SW1のピン状態が「押されていない」状態から「押されている」状態に変わったときにスイッチが押された回数を出力する
            if (sw_level == BSP_IO_LEVEL_LOW)
            {
                if (previous_sw1_level == BSP_IO_LEVEL_HIGH)
                {
                    snprintf(sw1_press_count_str, sizeof(sw1_press_count_str), "%d\r\n", ++sw1_press_count);
                    R_SCI_UART_Write(&g_uart0_ctrl, (const uint8_t *)sw1_press_count_str, strlen(sw1_press_count_str));
                }
            }

            // SW1のピン状態を直前の状態として保存
            previous_sw1_level = sw_level;
        }

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
9.  上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
10.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r2_write_and_debug_01.png" width=60%>
11.  デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r2_write_and_debug_02.png" width=60%>
12.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r2_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

### 4.4 題材4:タイマ割込み

この節では、スイッチを押した回数を数えるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  
1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで選択する。  
    <img src="../images/r2_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにてLED1が接続されているピン(P207)の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r2_fsp_config_02.png" width=60%>
3.   ` Stacks ` タブにて ` Stacks ` ペインの ` New Stack ` ボタンを押下する。  
    <img src="../images/r2_fsp_config_05.png" width=60%>
4.   ` Timers `  >  ` Timer, General PWM(r_gpt) ` を選択することで、スレッドに GPT モジュールを追加する。  
    <img src="../images/r2_fsp_config_06.png" width=60%>
5.   ` プロパティー ` タブにて ` General ` 内の項目を次のように設定する。
        | 項目 | 内容 |
        |--|--|
        | Period | 500 |
        | Period Unit | Miliseconds |

        <img src="../images/r2_fsp_config_07.png" width=60%>
6.   ` プロパティー ` タブにて ` Interrupts ` 内の項目を次のように設定する。
        | 項目 | 内容 |
        |--|--|
        | Callback | timer_callback |
        | Overflow/Crest Interrupt Priority | Priority 2 |

        <img src="../images/r2_fsp_config_08.png" width=60%>
7.   ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r2_fsp_config_03.png" width=60%>
8.   ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の  ` hal_entry.c ` をダブルクリックすることで選択する。  
    <img src="../images/r2_cording_01.png" width=60%>
9.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry` 関数より以前に次のコードを記入することで、 ` timer_callback ` 関数を定義する。
    ```c
    void timer_callback(timer_callback_args_t * p_args)
    {
        FSP_PARAMETER_NOT_USED(p_args);

        // LED1の状態を読み取る
        bsp_io_level_t led_state;
        R_IOPORT_PinRead(&g_ioport_ctrl, LED1, &led_state);

        // LED1のON,OFFを反転する
        R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state^1);

        return;
    }

    /*******************************************************************************************************************//**
     * main() is generated by the RA Configuration editor and is used to generate threads if an RTOS is used.  This function
     * is called by main() when no RTOS is used.
     **********************************************************************************************************************/
    ```
10.  エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数内に次のコードを記入する。
    ```c
    void hal_entry(void)
    {
        // GPTを起動する
        R_GPT_Open(&g_timer0_ctrl, &g_timer0_cfg);
        R_GPT_Start(&g_timer0_ctrl);

        while(1);

        /* Wake up 2nd core if this is first core and we are inside a multicore project. */
    ```
11.   上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
12.   上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r2_write_and_debug_01.png" width=60%>
13.   デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r2_write_and_debug_02.png" width=60%>
14.   デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r2_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

## 5. コーディング・ビルド・書込み(FreeRTOS)
この章では、 FreeRTOS を導入した題材を実装する。
### 5.1 FreeRTOSの導入・設定
この節では、 FreeRTOS を導入したプロジェクトを作成する。
1. プロジェクト作成ウィザードの ` Build Artifact and RTOS Selection ` ページにて、 ` RTOS Selection ` の項目を ` FreeRTOS ` に設定する。
2. その他の項目を新規プロジェクトの作成と同じに設定する。
3. プロジェクト作成ウィザードを終了する。
> 確認：生成された configuration.xml ファイルをクリックし、 ` Stacks ` タブに ` FreeRTOS Port ` の Stack を確認できれば成功。

### 5.2 題材5:複数タスク
この節では、 LED を点滅させるタスクとボタンを押した回数を数えるタスクを同時に動かすプログラムを FreeRTOS で実装する。  
なお、本ボードでは配線の必要はない。  
1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで選択する。  
    <img src="../images/r3_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにてLED1が接続されているピン(P207)の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r3_fsp_config_02.png" width=60%>
3.   ` Stacks ` タブにて ` Threads ` ペインのツリーから ` New Thread ` を選択する。  
    <img src="../images/r3_fsp_config_05.png" width=60%>
4.   ` Treads ` ペインの ` Remove ` ボタンを押下することで ` New Thread ` を削除する。  
    <img src="../images/r3_fsp_config_06.png" width=60%>
5.   ` Treads ` ペインの ` New Thread ` ボタンを押下することでスレッドを生成する。  
    <img src="../images/r3_fsp_config_08.png" width=60%>
6.   ` プロパティー ` タブにて ` Tread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | sw_thread |
        | Name | SW Thread |

        <img src="../images/r3_fsp_config_09.png" width=60%>
7.   ` Treads ` ペインの ` New Thread ` ボタンを押下することでスレッドを生成する。
8.   ` プロパティー ` タブにて ` Tread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | led_thread |
        | Name | LED Thread |

        <img src="../images/r3_fsp_config_10.png" width=60%>
9.  ` Stacks ` タブにて ` Threads ` ペインのツリーから ` SW Thread ` を選択する。  
    <img src="../images/r3_fsp_config_11.png" width=60%>
10. ` Stacks ` タブにて ` Stacks ` ペインの ` New Stack ` ボタンを押下する。  
    <img src="../images/r3_fsp_config_12.png" width=60%>
11. ` Connectivity `  >  ` UART(r_sci_uart) ` を選択することで、スレッドに UART モジュールを追加する。  
    <img src="../images/r3_fsp_config_13.png" width=60%>
12. ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r3_fsp_config_14.png" width=60%>
13. ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` sw_thread_entry.c ` をダブルクリックすることで選択する。
14. エディターにて ` sw_thread_entry.c ` ファイルの冒頭に次のコードを記入する。
    ```c
    #include "sw_thread.h"
    #include <stdio.h>
    ```
15. エディターにて ` sw_thread_entry.c ` ファイルの ` sw_thread_entry ` 関数内に次のコードを記入する。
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
            // SW1のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // SW1のピン状態が「押されていない」状態から「押されている」状態に変わったときにスイッチが押された回数を出力する
            if (sw_level == BSP_IO_LEVEL_LOW)
            {
                if (previous_sw1_level == BSP_IO_LEVEL_HIGH)
                {
                    snprintf(sw1_press_count_str, sizeof(sw1_press_count_str), "%d\r\n", ++sw1_press_count);
                    R_SCI_UART_Write(&g_uart0_ctrl, (const uint8_t *)sw1_press_count_str, strlen(sw1_press_count_str));
                }
            }

            // SW1のピン状態を直前の状態として保存
            previous_sw1_level = sw_level;

            // 10msタスクを待ち状態にする
            vTaskDelay(pdMS_TO_TICKS(10));
        }
    }
    ```
16.  ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` led_thread_entry.c ` をダブルクリックすることで選択する。
17. エディターにて ` led_thread.entry.c ` ファイルに次のコードを記入する。
    ```c
    /* LED Thread entry function */
    /* pvParameters contains TaskHandle_t */
    void led_thread_entry(void *pvParameters)
    {
        FSP_PARAMETER_NOT_USED (pvParameters);

        bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

        while (1)
        {
            // LEDのON,OFFを切り替える
            led_state = (led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);
            R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);

            // 500msタスクを待ち状態にする
            vTaskDelay (pdMS_TO_TICKS(500));
        }
    }
    ```
18.  上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r3_build_project_01.png" width=60%>
19.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r3_write_and_debug_01.png" width=60%>
20.  デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r3_write_and_debug_02.png" width=60%>
21.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r3_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

### 5.3 題材6:タスク間通信
この節では、LEDの点滅速度をボタンを押して切り替えるプログラムを実装する。  
なお、本ボードでは配線の必要はない。  
1.   ` プロジェクトエクスプローラー ` ビューから ` configuration.xml ` をダブルクリックすることで選択する。  
    <img src="../images/r3_fsp_config_01.png" width=60%>
2.   ` Pins ` タブにてLED1が接続されているピン(P207)の ` Mode ` 項目を ` Output Mode (Initial Low) ` に設定する。  
    <img src="../images/r3_fsp_config_02.png" width=60%>
3.   ` Stacks ` タブにて ` Threads ` ペインのツリーから ` New Thread ` を選択する。  
    <img src="../images/r3_fsp_config_05.png" width=60%>
4.   ` Treads ` ペインの ` Remove ` ボタンを押下することで ` New Thread ` を削除する。  
    <img src="../images/r3_fsp_config_06.png" width=60%>
5.   ` Treads ` ペインの ` New Thread ` ボタンを押下することでスレッドを生成する。  
    <img src="../images/r3_fsp_config_08.png" width=60%>
6.   ` プロパティー ` タブにて ` Tread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | sw_thread |
        | Name | SW Thread |

        <img src="../images/r3_fsp_config_09.png" width=60%>
7.   ` Treads ` ペインの ` New Thread ` ボタンを押下することでスレッドを生成する。
8.   ` プロパティー ` タブにて ` Tread ` の ` Symbol ` と ` Name ` を次のように設定する。  
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | led_thread |
        | Name | LED Thread |

        <img src="../images/r3_fsp_config_10.png" width=60%>
9.   ` Stacks ` タブにて ` Objects ` ペインの ` New Object ` ボタンを押下する。  
    <img src="../images/r3_fsp_config_15.png" width=60%>
10.  ` Queue ` を選択することでキューオブジェクトを追加する。  
    <img src="../images/r3_fsp_config_16.png" width=60%>
11.  ` プロパティー ` タブにて ` Symbol ` 、 ` Item Size (Bytes) ` および ` Queue Length (Items) ` を次のように設定する。
        | 項目 | 内容 |
        | -- | -- |
        | Symbol | g_blink_mode_queue |
        | Item Size (Bytes) | 1 |
        | Queue Length (Items) | 1 |

        <img src="../images/r3_fsp_config_17.png" width=60%>
12.  ` Generate Project Content ` ボタンを押下することでファイルを生成する。  
    <img src="../images/r3_fsp_config_18.png" width=60%>
13.  ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` sw_thread_entry.c ` をダブルクリックすることで選択する。
14. エディターにて ` sw_thread.entry.c ` ファイルの ` sw_thread_entry ` 関数内に次のコードを記入する。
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
            // SW1のピン状態を取得する
            R_IOPORT_PinRead(&g_ioport_ctrl, SW1, &sw_level);

            // SW1のピン状態が「押されていない」状態から「押されている」状態に変わったときに点滅モードを切り替える
            if (sw_level == BSP_IO_LEVEL_LOW)
            {
                if (previous_sw1_level == BSP_IO_LEVEL_HIGH)
                {
                    blink_mode = (blink_mode == 0 ? 1 : 0);
                }
            }

            // キューに点滅モード状態を渡す
            xQueueOverwrite(g_blink_mode_queue, &blink_mode);

            // SW1のピン状態を直前の状態として保存
            previous_sw1_level = sw_level;

            // 10msタスクを待ち状態にする
            vTaskDelay (pdMS_TO_TICKS(10));
        }
    }
    ```
15.  ` プロジェクトエクスプローラー ` ビューから ` src\ ` 下の ` led_thread_entry.c ` をダブルクリックすることで選択する。
16. エディターにて ` led_thread.entry.c ` ファイルの ` led_thread_entry ` 関数内に次のコードを記入する。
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

            // loop_countが0になるたびにLEDのON,OFFを切り替える
            if (--loop_count <= 0)
            {
                led_state = (led_state == BSP_IO_LEVEL_LOW ? BSP_IO_LEVEL_HIGH : BSP_IO_LEVEL_LOW);
                R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);
                loop_count = wait_time;
            }
        }
    }
    ```
17.  上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r3_build_project_01.png" width=60%>
18.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r3_write_and_debug_01.png" width=60%>
19. デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r3_write_and_debug_02.png" width=60%>
20.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r3_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

## 6. デバッグ
この章では、 JLink を使ってデバッグを行う方法について記載する。

### 6.1 デバッガの接続(配線図・写真)
本ボードにはデバッガが内蔵されているため、追加で接続する必要はない。

### 6.2 デバッグの開始
この節では、e² studio から JLink を使って、ビルド済みプロジェクトのデバッグを開始する。  

1.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r3_write_and_debug_01.png" width=60%>
2. デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r3_write_and_debug_02.png" width=60%>
3.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、デバッグを開始する。  
    <img src="../images/r3_write_and_debug_03.png" width=60%>
4.  ` パースペクティブ切り替えの確認 ` ダイアログにて ` 切り替え ` ボタンを押下することで ` デバッグ・パースペクティブ ` に切り替える。  
    <img src="../images/r3_write_and_debug_04.png" width=40%>
5.  エントリポイント(ResetHandler 関数)でデバッグが一時停止したのち、ツールバーから ` 再開 ` ボタンを押下、または ` F8 ` キーを押下することで次のエントリポイント(main 関数)までのデバッグを行う。  
    <img src="../images/r3_write_and_debug_05.png" width=60%>
6.  エントリポイント(main 関数)でデバッグが一時停止したのち、ツールバーから ` 再開 ` ボタンを押下、または ` F8 ` キーを押下することで main 関数開始以降のデバッグを行う。  
    <img src="../images/r3_write_and_debug_06.png" width=60%>

> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。  
> また、デバッグビューにて各スレッドで実行された関数を確認できる。  
> <img src="../images/r3_write_and_debug_07.png" width=60%>

### 6.3 ブレークポイント・ステップ実行
この節では、 e² studio から JLink を使って、デバッグ実行中のプログラムを任意の行でブレークし、各種ステップ実行を行う。  

#### 6.3.1 ステップイン実行
この項では、ブレークポイントを設定し、ステップイン実行を行う。  

1.  エディターにて、ブレークしたい行の行番号の左列をダブルクリックすることで、ブレークポイントを設定する。  
    <img src="../images/r3_break_step_01.png" width=60%>
2.  ツールバーから ` ステップイン ` ボタンを押下、または ` F5 ` キーを押下することでステップイン実行を行う。  
    <img src="../images/r3_break_step_02.png" width=60%>

> 確認：関数呼び出し行で手順を行ったときに、現在の命令ポインターがその関数の内部を示していたら成功  
> <img src="../images/r3_break_step_03.png" width=60%>

#### 6.3.2 ステップオーバー実行
この項では、デバッグ実行中のプログラムを任意の行でブレークし、ステップオーバー実行を行う。

1.  エディターにて、ブレークしたい行の行番号の左列をダブルクリックすることで、ブレークポイントを設定する。  
    <img src="../images/r3_break_step_01.png" width=60%>
2.  ツールバーから ` ステップオーバー ` ボタンを押下、または ` F6 ` キーを押下することでステップイン実行を行う。  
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

> 確認：題材6の ` led_thread_entry ` 関数内の変数 ` blink_mode ` 宣言箇所でブレークしている状態で ` メモリービュー ` にて変数 ` &blink_mode ` を追加したときに、そのアドレスのメモリ状態が ` 00 ` であることを確認できれば成功

#### 6.4.3 レジスタの確認
この項では、デバッグ実行中のレジスタの状態を確認する。

1.  ` レジスタービュー ` にて ` 汎用レジスタ ` 項目をオープンすることでレジスタの状態を確認する。  
    <img src="../images/r3_check_register_01.png" width=60%>

> 確認：任意の行でブレークしている状態で、 ` レジスタービュー ` にて ` 汎用レジスタ ` 内の ` pc ` 項目の値が現在の命令ポインターのアドレスと一致していれば成功  
> <img src="../images/r3_check_register_02.png" width=60%>


## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| | | |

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
