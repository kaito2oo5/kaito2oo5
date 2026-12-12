# 海斗（Kaito）

「止められないシステム」を一人で作り、運用し続けているエンジニアです。
2016年に手作業で始めた災害情報の配信を2018年に自動化、2022年に本格的な配信システムとして構築。現在はLINE・Discordなど複数チャネルへ24時間自動配信しており、2023年からは複数のコミュニティ運営者からの依頼で対象を拡大し、運用を任されています。
Python（FastAPI）／TypeScript・React／PostgreSQLを中心に、Claude Codeを日常的に使って業務自動化・Webアプリ・Bot開発に対応しています。

## 実績ギャラリー

### 防災情報配信システム（本番運用中）

![防災情報配信システム](images/disaster-system.png)

- 防災・気象の情報を取得し、LINE・Discord等へ自動配信するシステムを一人で設計・開発・運用
- 配信は2016年に手作業で開始し、2018年に自動化、2022年に本格的なシステムとして構築。数万人規模へ24時間体制で配信中
- 2023年からは複数のコミュニティ運営者からの依頼で対象を拡大し、現在も運用を任されています
- 手作業で配信していた担当者 十数名分の作業を自動化。重複配信の防止、送信失敗の検知と再送まで含めた設計
- 使用技術：Python（FastAPI／discord.py）、PostgreSQL、Linux
- 簡易再現サンプル：[disaster-alert-sample](https://github.com/kaito2oo5/disaster-alert-sample)（実コードは非公開のため、構成を再現したサンプルです）

### 業務用キオスクアプリ（納品済み）

<img src="images/kiosk-app.png" width="49%" alt="業務用キオスクアプリ トップ画面"> <img src="images/kiosk-pin.png" width="49%" alt="業務用キオスクアプリ 管理者PIN画面">

※画面はイメージです（納品先の情報を含まない形で再現したもの）

- 業務用Android端末（POSレジ・業務用スマートフォン）向けのキオスク型アプリを開発し、企業へ納品（2023〜2024年）
- 表示できるページを制限し、業務以外の操作を防ぐ端末専用UI
- 使用技術：Python、Android
- 簡易再現サンプル：[kiosk-app-sample](https://github.com/kaito2oo5/kiosk-app-sample)

### LinkCare（個人開発中）

<img src="images/linkcare.png" width="49%" alt="LinkCare 地図と相手の情報カード"> <img src="images/linkcare-link.png" width="49%" alt="LinkCare 連携リクエストと共有設定">

※画面はイメージです（個人情報を含まない形で再現したもの）

- アカウント同士で位置情報・端末状態・セキュリティ情報を共有する、iPhone／Androidアプリを個人開発中
- 使用技術：Flutter、FastAPI、PostgreSQL、WebRTC
- 簡易再現サンプル：[linkcare-sample](https://github.com/kaito2oo5/linkcare-sample)

### 業務自動化（Python／GAS）

![業務自動化](images/automation.png)

※画面はイメージです（数値はすべて架空のサンプル）

- 月次レポートの自動生成、スプレッドシート集計の自動化など、繰り返し作業のツール化
- サンプル：[automation-samples](https://github.com/kaito2oo5/automation-samples)（Pythonの月次レポート自動生成＋GASの月次集計）

## スキル

- 言語：Python、TypeScript、JavaScript
- フレームワーク等：FastAPI、React、Node.js、discord.py、Flutter、Google Apps Script
- DB・基盤：PostgreSQL、Linux（Ubuntu）、GitHub Actions

## ご依頼について

副業で業務自動化・Webアプリ・Bot開発のご依頼を受けています。稼働は夜間中心・週20〜30時間、連絡はチャット中心、定例は火曜15:30〜17:00に対応しています。

- 夜のうちに進めた内容は、翌朝までにチャットで報告します
- ご相談への返信は原則当日中。日中もチャットであればある程度リアルタイムに返信できます
- Claude Code／Claude APIを日常的に使い、実装・実行・動作確認までを自分の環境で完結させてから納品します。生成コードの安全チェックまで含めて責任を持ちます
