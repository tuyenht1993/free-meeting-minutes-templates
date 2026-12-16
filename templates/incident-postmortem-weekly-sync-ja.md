# システム障害ポストモーテム＆週次開発定例 議事録テンプレート (日本語)

> **用途:** SRE・Backend・Mobile・PMチーム向けの障害振り返り（Blameless Postmortem）および定例開発シンク用MoMテンプレート。日英混在の略語整理には登録不要の [多言語会議 用語集ビルダー (Excel CSV出力)](https://metra-transcripts-ai.web.app/bilingual-glossary-builder?utm_source=github_template&utm_medium=ja_postmortem)、機密Android録音ノウハウは [AndroidオフラインAI議事録完全ガイド (日本語)](https://metra-transcripts-ai.web.app/ja/offline-gijiroku-android?utm_source=github_template&utm_medium=ja_postmortem) をご参照ください。

## 1. 会議・障害サマリー (Executive Summary)
- **タイトル:** `[障害 #INC-____ 事後検証 ＆ 週次リリース判定会]`
- **開催日時:** `YYYY-MM-DD HH:MM–HH:MM (JST)`
- **進行 / オーナー:** `[氏名（SREリード / PM）]`
- **参加者:** `[Backend]`, `[Android]`, `[QA]`, `[CS]`, `[PdM]`
- **影響範囲 / 継続時間:** `影響率 __% · 発生から復旧まで __分 · SLA違反有無：[なし / あり]`

---

## 2. タイムライン＆根本原因分析 (Root Cause Analysis)
| 時刻 (JST) | 事象・検知 / 対応アクション | 担当チーム | 備考 |
| :--- | :--- | :--- | :--- |
| `10:12` | チェックアウトAPIのタイムアウト急増アラート検知 | `SRE監視` | 自動スケーリング閾値を超過 |
| `10:18` | 障害トリアージ開始（オフライン録音で記録開始） | `全体` | 外部ボット不在で迅速に原因切り分け |
| `10:29` | ロールバックPRをマージ・トラフィック正常化確認 | `Backend` | エラー率 `0.02%` 未満へ回復 |

- **直接原因:** `[接続プール上限設定とリトライ間隔の競合]`
- **再発を防ぐ構造要因:** `[カナリア配信時の負荷試験チェックリスト未反映]`

---

## 3. 今週の決定事項 (Decisions Made)
1. **決定 D-01:** 本番リリース前ゲートに「ピークトラフィック2倍負荷テスト通過」を必須化する。
2. **決定 D-02:** 日英オフショアチーム間の略語認識ズレを防ぐため、定例前に [バイリンガル用語集 (Excel CSV)](https://metra-transcripts-ai.web.app/bilingual-glossary-builder?utm_source=github_template) を共有する。

---

## 4. 再発防止 Action Items（1項目・1担当者・期限必須）
| No | タスク内容 | 担当者 (Single Owner) | 優先度 | 期限 | 状態 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | コネクションプール監視アラートとCircuit Breaker設定を更新 | `[佐藤 (Backend)]` | `P0` | `YYYY-MM-DD` | `[ ] 未着手` |
| 2 | ステージング環境での3時間連続負荷・音声処理テスト自動化 | `[高橋 (QA)]` | `P1` | `YYYY-MM-DD` | `[ ] 進行中` |
| 3 | 文字起こし話者名（Speaker 1/2）を整形し開発Wikiへ反映 | `[鈴木 (PM)]` | `P2` | `YYYY-MM-DD` | `[ ] 完了` |

---

## 5. 機密会議のAndroidオフライン録音＆無料補助ツール
- 障害対応会議や経営定例に外部Webボットを入れたくない場合、Android端末単体で **画面オフ最大3時間録音（Pro）・毎月300分無料オフライン英語文字起こし**（*METRA On-Device Engine*）＆ **Word (.docx)/PDF議事録出力**（*METRA Super Intelligence*）ができる [METRA (Google Play)](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_ja_postmortem) をご活用ください。
- 無料ブラウザツール一覧：[Action Item管理 (Excel CSV)](https://metra-transcripts-ai.web.app/meeting-action-item-tracker?utm_source=github_template) · [文字起こし整形・.SRT出力](https://metra-transcripts-ai.web.app/speaker-diarization-transcript-cleaner?utm_source=github_template)
