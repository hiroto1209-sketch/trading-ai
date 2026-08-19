# TradingView Setup

## 1. Pine Scriptを開く

TradingViewでチャートを開き、Pine Editorを開きます。

## 2. V1コードを貼る

GitHubの以下のファイルを開いて全文をコピーします。

`pine/indicator/nwe_signal_assistant_v1.pine`

Pine Editorの既存コードをすべて消し、貼り付けて保存します。

## 3. チャートへ追加

`Add to chart` を押します。

最初のテスト候補:

- BTCUSDT
- 15分足
- 1時間足

## 4. 初期設定

まずは以下で確認します。

- Bandwidth: 8
- Envelope Multiplier: 3
- Lookback: 499
- RSI Filter: ON
- RSI Length: 14
- LONG RSI <= 35
- SHORT RSI >= 65
- EMA Trend Filter: ON
- Fast EMA: 50
- Slow EMA: 200
- Volume Filter: OFF
- NWE Trigger: Re-entry

## 5. ラベルの意味

- `L?`: NWEのLONG候補だけ成立
- `S?`: NWEのSHORT候補だけ成立
- `LONG`: NWE + フィルターを通過
- `SHORT`: NWE + フィルターを通過

V1では確定したローソク足のみを最終候補として扱います。

## 6. TradingView Alert

インジケーターをチャートに追加した後、Alertを作成します。

選べる条件:

- `NWE LONG Candidate`
- `NWE SHORT Candidate`

最初はWebhookを設定せず、TradingViewアプリ通知だけでテストしてください。

## 7. 最初に確認すること

最低でも以下を目視確認します。

1. LONG / SHORTがローソク足確定後に出ること
2. 過去シグナルが不自然に移動しないこと
3. 通知が大量発生しないこと
4. RSI / EMAフィルターON/OFFで候補数が変化すること

## 次の段階

V2で `strategy()` 版を作成し、勝率だけでなく以下を検証します。

- 総取引数
- Profit Factor
- 最大ドローダウン
- 平均損益
- ロング/ショート別成績
- 時間足別成績

実際の資金を使う前にバックテストとペーパートレードを行います。
