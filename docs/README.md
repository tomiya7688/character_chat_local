# 設計書目次

## このページの使い方
機能別設計と判断記録への入口です。

## 正本と更新ルール
日本語の設計書を正本とします。[設計書ルール](../.claude/cloud-rules/DESIGN_DOCS_RULES.md)に従います。

## 全体設計
[プロジェクト概要・既存アーキテクチャ](../README.md)

## 機能別設計

| 機能 | 何が分かるか | 設計書 | 状態 | 最終確認日 |
|---|---|---|---|---|
| Character Package | GPT定義の取り込み、作品・役柄・イベント管理 | [機能設計](character-package.md) | 提案 | 2026-12-31 |
| モデル連携 | Provider共通化、役割別モデル、品質評価 | [モデル連携・品質設計](model-runtime.md) | 提案 | 2026-12-31 |
| セルフホスト | 複数ユーザー運営・商用相談方針 | [サーバー設計](self-hosted-server.md) | 提案 | 2026-12-31 |

## 判断記録

- [開発言語](adr/0001-development-languages.md)
- [Local WebUIとDesktop Wrapper](adr/0002-local-webui-desktop-wrapper.md)
- [CI方針](adr/0003-ci-policy.md)

## 検証
機能設計の受入条件を実装時に検証します。文書検査はリポジトリのCIに従います。
