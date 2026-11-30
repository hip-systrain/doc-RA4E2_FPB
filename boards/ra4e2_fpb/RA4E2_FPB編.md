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
| 対象ボード | |
| 開発言語 | |
| IDE・ツール | (名称とバージョン) |
| SDK・ライブラリ | (名称とバージョン) |
| 開発PCのOS | (例:Windows 11 24H2) |
| 最終検証日 | (yyyy/mm/dd) |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | (yyyy/mm/dd) | | 新規作成 |

---

## 0. 概要

### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->

### 0.2 必要な機材

| 品名 | 数量 | 備考 |
|---|---|---|
| | | |

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->

---

## 1. 開発環境構築

### 1.1 ツールのインストール
### 1.2 ドライバのインストール
### 1.3 インストールできたことの確認

## 2. シリアルターミナルの使い方

### 2.1 使用するツールと接続方法
### 2.2 通信設定(ポート、ボーレートなど)
### 2.3 動作確認

## 3. プロジェクト作成

### 3.1 新規プロジェクトの作成
### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)

## 4. コーディング・ビルド・書込み(RTOSなし)

<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->

### 4.1 題材1:LED点滅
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
    bsp_io_level_t led_state = BSP_IO_LEVEL_LOW;

    while(1)
    {
        // LED1のON,OFFを反転する
        led_state ^= 1;
        R_IOPORT_PinWrite(&g_ioport_ctrl, LED1, led_state);

        // 500ms待機する
        R_BSP_SoftwareDelay(500, BSP_DELAY_UNITS_MILLISECONDS);
    }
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
9.  エディターにて ` hal_entry.c ` ファイルに次のコードを記入することで、 ` timer_callback ` 関数を定義する。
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
    ```
10. エディターにて ` hal_entry.c ` ファイルの ` hal_entry ` 関数内に次のコードを記入する。
    ```c
    // GPTを起動する
    R_GPT_Open(&g_timer0_ctrl, &g_timer0_cfg);
    R_GPT_Start(&g_timer0_ctrl);

    while(1);
    ```
11.  上部リボンから ` プロジェクト(P) `  >  ` プロジェクトのビルド(B) ` を選択することでプロジェクトをビルドする。  
    <img src="../images/r2_build_project_01.png" width=60%>
12.  上部リボンから ` 実行(R) `  >  ` デバッグの構成(B)… ` を選択することでデバッグの構成ウィザードを開く。  
    <img src="../images/r2_write_and_debug_01.png" width=60%>
13.  デバッグの構成ウィザードのツリーから現在のプロジェクトを選択する。  
    <img src="../images/r2_write_and_debug_02.png" width=60%>
14.  デバッグの構成ウィザード下部の ` デバッグ(D) ` を押下することで、コードの書き込みとデバッグを開始する。  
    <img src="../images/r2_write_and_debug_03.png" width=60%>
 
> 確認：デバッグを続け、マイコンボードが期待通りに動作すれば成功。

## 5. コーディング・ビルド・書込み(FreeRTOS)

### 5.1 FreeRTOSの導入・設定
### 5.2 題材5:複数タスク
### 5.3 題材6:タスク間通信

## 6. デバッグ

### 6.1 デバッガの接続(配線図・写真)
### 6.2 デバッグの開始
### 6.3 ブレークポイント・ステップ実行
### 6.4 変数・メモリ・レジスタの確認

## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| | | |

## 8. 参考資料

- 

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
