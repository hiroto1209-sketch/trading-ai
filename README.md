# Trading AI

TradingViewで相場を監視し、条件成立時だけ候補を通知し、将来的にChatGPTで二次分析するためのトレード支援システムです。

## 目的

本業中にチャートを見続けなくても、ルールに合う場面だけを絞り込んで確認できる状態を作ります。

## 開発方針

1. TradingViewでシグナル検出
2. 非リペイント・確定足で判定
3. RSI / EMA / Volumeで一次フィルター
4. TradingView Alertで通知
5. WebhookへJSON送信
6. ChatGPT APIで二次分析・スコアリング
7. iPhoneへ重要シグナルのみ通知
8. シグナル履歴を保存し週次で改善

## 現在のV1

`pine/indicator/nwe_signal_assistant_v1.pine`

V1では以下を実装します。

- Endpoint Nadaraya-Watson Envelope
- 確定足のみでシグナル判定
- RSIフィルター
- EMA50 / EMA200トレンドフィルター
- 任意の出来高フィルター
- LONG / SHORT候補表示
- TradingView Alert条件
- Webhook連携を見据えたJSONメッセージ

## 注意

このリポジトリは売買利益を保証するものではありません。V1は自動注文を行わず、シグナル監視と検証を目的とします。実運用前にバックテスト、ペーパートレード、損失上限などのリスク管理を追加します。

## Roadmap

- [x] V1: NWE Signal Assistant
- [ ] V2: Strategy / Backtest
- [ ] V3: Webhook Receiver
- [ ] V4: ChatGPT Structured Analysis
- [ ] V5: iPhone Notification
- [ ] V6: Trade Journal
- [ ] V7: Weekly AI Review
