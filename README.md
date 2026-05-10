# KOT ShiftSync ツール

KOT（KING OF TIME）の勤怠データをAPI経由で取得し、CSVファイルに出力するWindows専用ツールです。

## ✨ 特徴

- **インストール不要** — exeファイル1つだけで動作
- **KOT API連携** — 月別勤怠データを自動取得
- **CSV出力** — 社労士ポータルにそのままインポート可能
- **設定ファイル** — `config.json` でAPI認証情報を管理

## 📥 ダウンロード

[Releases](https://github.com/Himawasa/shiftsync/releases) ページから最新版の `KOT_shift.exe` をダウンロードしてください。

## 🚀 使い方

1. `KOT_shift.exe` をダウンロード
2. 同じフォルダに `config.json` を作成（下記参照）
3. `KOT_shift.exe` を実行
4. 出力されたCSVファイルを社労士ポータルの「CSVファイルから一括インポート」でアップロード

## ⚙️ 設定ファイル（config.json）

```json
{
  "kot_token": "あなたのKOT APIトークン",
  "target_year_month": "2026-05",
  "output_dir": "./output"
}
```

## 📋 出力CSVフォーマット

### 勤怠CSV
```
社員番号,出勤日数,残業時間,遅刻回数,欠勤日数,有給日数
```

## 動作環境

- Windows 10/11（64bit）
- インターネット接続（KOT API通信用）

## ライセンス

社内利用限定
