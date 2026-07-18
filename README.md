# Keyquack

![Keyquack typing](./previews/running.gif)

明るい黄色の小さなラバーダック型Codexペットです。首から黒いキーボードを掛け、作業中はタイピング、入力待ちでは首かしげ、完了時は小さな羽上げ、エラー時は控えめにしょんぼりします。

- Pet ID: `keyquack`
- Sprite contract: v2 (`spriteVersionNumber: 2`)
- Atlas: 1536 × 2288 WebP（8列 × 11行、192 × 208セル）
- Installed at: `~/.codex/pets/keyquack`
- Deterministic validation: pass, errors 0, warnings 0
- Visual QA: pass

`pet.json` と `spritesheet.webp` がCodex用パッケージです。`qa/` にはコンタクトシート、16方向確認シート、検証JSON、各標準モーションのGIFがあります。

## Preview gallery

| Idle | Typing | Waiting |
|:---:|:---:|:---:|
| ![Keyquack idle](./previews/idle.gif) | ![Keyquack typing](./previews/running.gif) | ![Keyquack waiting](./previews/waiting.gif) |
| **Complete** | **Failed** | **Review** |
| ![Keyquack complete](./previews/waving.gif) | ![Keyquack failed](./previews/failed.gif) | ![Keyquack reviewing](./previews/review.gif) |
| **Move left** | **Move right** | **Jump** |
| ![Keyquack moving left](./previews/running-left.gif) | ![Keyquack moving right](./previews/running-right.gif) | ![Keyquack jumping](./previews/jumping.gif) |

## License

Keyquack © 2026 [okmtis3](https://github.com/okmtis3)

Keyquackのオリジナル画像素材とドキュメントは、権利者が著作権・関連権を保有する範囲で[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)（CC BY 4.0）の下で提供されます。再配布・改変時の推奨表記は次のとおりです。

> Keyquack by okmtis3 — licensed under CC BY 4.0.

詳細は[`LICENSE`](./LICENSE)を参照してください。

## AI-assisted creation

KeyquackはOpenAI CodexおよびOpenAIの画像生成ツールを使用し、人による創作的な方向付け、キャラクターデザイン、出力選択、編集、アニメーション設計、品質確認を経て制作されました。OpenAIおよびCodexは制作に使用したツールであり、本作品の作者またはライセンサーとして表示するものではありません。
