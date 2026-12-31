# API・CLI連携調査

- 目的: 指定された7系列とローカル推論の接続候補を整理します。
- 状態: 調査・提案（接続未検証）
- 最終確認日: 2026-12-31
- 関連: [モデル連携・品質設計](model-runtime.md)、[Issue #209](https://github.com/tomiya7688/character_chat_local/issues/209)

## クラウド

| 系列 | API候補 | CLI候補 | 参照 |
|---|---|---|---|
| DeepSeek | Chat Completions、Responses、Anthropic互換 | DeepSeek Harness（preview）、Codex、OpenCode | [公式API](https://api-docs.deepseek.com/)、[Codex連携](https://api-docs.deepseek.com/quick_start/agent_integrations/codex/) |
| GLM | Z.ai REST / SDK | OpenCode等の対応CLI（詳細未確認） | [公式](https://docs.z.ai/) |
| Kimi | Moonshot OpenAI互換 | Kimi Code CLI | [公式CLI・Provider](https://moonshotai.github.io/kimi-code/en/configuration/providers) |
| Gemini | Gemini API / Google GenAI SDK | Gemini CLI headless、Gemini API CLI候補 | [API](https://ai.google.dev/gemini-api/docs)、[CLI](https://geminicli.com/docs/cli/headless/) |
| OpenAI | Responses、Chat Completions | Codex exec | [CLI](https://developers.openai.com/codex/noninteractive/)、[API](https://platform.openai.com/docs/api-reference) |
| Grok | Grok API / Responses | Grok Build headless / ACP | [API](https://docs.grok.com/overview)、[CLI](https://docs.grok.com/build/overview) |
| Mistral | La Plateforme API | Vibe Code CLI programmatic | [CLI](https://docs.mistral.ai/vibe/code/cli/work-with-cli)、[認証](https://docs.mistral.ai/vibe/code/cli/api-keys-profiles) |

CLIの存在と接続可能性は利用許諾を意味しません。Coding Plan、購読枠、APIキーの用途・課金・自動化条件を個別確認します。OpenAI API詳細、GLMのCLI詳細、Mistral API詳細は追加調査対象です。

## ローカル・自己管理推論

| 候補 | 接続方式 |
|---|---|
| Ollama | ネイティブHTTP API、OpenAI互換、CLI |
| llama.cpp | llama-server、llama-cli |
| LM Studio | ローカルHTTP API、lms CLI |
| vLLM | OpenAI互換サーバー、serve CLI |
| SGLang | OpenAI互換サーバー |
| Hugging Face Transformers | Python推論アダプター候補 |

上記ローカル候補の最新仕様、対応OS、モデル形式、画像対応は実装前に公式資料で確認します。モデル重みの利用条件も別途確認します。

## アダプター設計

Provider（推論先）、Transport（HTTP/CLI/ACP等）、AuthProfile、ModelCapabilityを分離します。OpenAI互換、Responses、Anthropic互換、Gemini native、Ollama nativeの共通実装を優先し、Provider固有差分を合成します。モデルID、コンテキスト長、画像、JSON、stream、cancel、usage、費用を能力として管理し、未対応を明示します。

CLIは非対話モード・構造化出力を優先します。シェル文字列連結を禁止し、引数配列とstdinを使用します。隔離作業ディレクトリ、最小権限、環境変数の許可リスト、外部ツール・MCP・ファイル操作の無効化、タイムアウト、子プロセス停止を必須とします。安全な隔離が確認できないCLIは無効化します。CLI独自履歴を正本にせず、ランタイムがコンテキストと状態を管理します。認証情報の抜き取りや利用制限回避は行いません。

## 実装順序と受入条件

1. 共通APIアダプターとOllamaを実装し、7系列の直接API接続を目指します。
2. llama.cpp、LM Studio、vLLM等の自己管理サーバーを検証します。
3. CLI共通実行基盤を作り、各CLIの認証・用途許諾・非対話実行・権限隔離を検証します。
4. 各経路で同じ作品を実行し、設定遵守、自然さ、記憶、ユーザー役保護、イベント、速度・費用を比較します。

接続成功、ストリーム、取消、障害、使用量、画像、構造化出力、権限隔離を能力別に試験します。未対応機能はUIで明示します。実際のAPI/CLI呼出、契約確認、文書CIは未実施です。


## ロールプレイ特化モデルの接続候補

| Provider | 接続・用途 | 参照 |
|---|---|---|
| OpenRouter | OpenAI互換、ロールプレイモデルのカタログ | https://openrouter.ai/collections/roleplay |
| Featherless AI | OpenAI互換、オープンウェイトの創作系モデル | https://docs.sillytavern.app/usage/api-connections/ |
| ArliAI | RpR等、OpenRouter経由を先行検証 | https://openrouter.ai/arliai |
| Infermatic | 創作系クラウド推論候補、現行API未確認 | https://infermatic.ai/ |
| Hugging Face | モデル配布・Inference Providers候補、個別配信未確認 | https://huggingface.co/ |
| KoboldCpp | ローカルGGUF、OpenAI互換・Kobold API | https://github.com/LostRuins/koboldcpp |
| TabbyAPI | ローカルExLlama、OpenAI互換 | https://github.com/theroyallab/tabbyAPI |
| text-generation-webui | ローカル推論候補、現行API未確認 | https://github.com/oobabooga/text-generation-webui |

モデル評価候補: Stheno 8B、Celeste 12B、MythoMax 13B、Magnum Diamond 24B、Euryale 70B、Magnum 70B、ArliAI RpR 32B。現行配信、ライセンス、モデル版、量子化、チャットテンプレートは個別確認します。特定Providerでの配信を保証しません。

モデルカタログは動的取得（対応する場合は /models）と手動ID入力を併用します。Providerとモデルの識別子を分離し、モデル版・量子化・テンプレート・生成設定を記録します。Chat CompletionとText Completionを区別し、後者はランタイムが適切なテンプレートを適用します。二重適用を防ぎ、stop、sampler、コンテキスト上限を能力別に扱います。GGUF等の取得は明示承認、容量・ハッシュ・ライセンス確認を行います。

日本語の一人称・敬語・語尾、複数人物の区別、関係進行、ユーザー役保護、長期記憶、自然な描写を評価します。汎用モデル単独、特化モデル単独、汎用分析・特化生成・Guardianの混合構成を比較します。クラウドとローカルの切替時も作品・状態はランタイムに保持し、同一モデルでも量子化等による品質差を許容します。API接続と日本語品質は未検証です。
