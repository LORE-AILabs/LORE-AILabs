# LORE

気になったら、とりあえず自分で動かしてみる。

はじめまして。LOREと名乗って、XとThreadsでAIの話を書いている者です。本業はITのプロジェクトマネージャーで、子育てをしながら、仕事と家庭の合間に発信を続けています。

好きなのは、フロンティアAIとローカルLLMの両方です。新しいモデルやツールが出ると、発表資料を読むだけでは気が済まなくて、まず自分の環境で動かしてみたくなります。面白そうだと思ったら、測るし、比べるし、時には自分で作ります。作業はいつもAIエージェントと一緒で、Muse、Codex、Gemini・Antigravity、Grok Build を日常的に使っています。

- X: [@LOREbeginning](https://x.com/LOREbeginning)
- Threads: [@lorebeginning](https://www.threads.com/@lorebeginning)

## 個人開発

### koemoji（Private）

AIエージェントへの音声入力ツールです。きっかけは、Codexの音声入力で句読点が多く入り、話した文章が細切れになってしまうことでした。代わりを探して「自分で作ればいい」と行き着きました。

Rust製でタスクトレイに常駐し、話すだけでそのままエージェントへ文章が渡ります。音声認識モデルは Cohere Transcribe Nano／Parakeet JA／Haas JA の3つを切り替え可能（自分の声で実測して比べました）。固有名詞を直す置換辞書、漢数字の自動変換、入力欄のフォーカスロックなど、自分の使い方に合わせた細部を詰めています。今も毎日使いながら改善を続けていて、正直いちばん手放せない道具になりました。

現在は個人利用のため非公開ですが、使ってみたいという方がいれば、一般公開も検討しています。興味のある方は、[X](https://x.com/LOREbeginning)で気軽に声をかけてください。

制作経緯と3モデルの実測比較は、Xの記事にまとめています。
[音声入力ツールを自作して、他の2モデルとも実測比較した](https://x.com/LOREbeginning/status/2131351878319386796)

### GProTray（Public）

Windows 11向けの超軽量・Rust製タスクトレイ設定ツール。Logicool G HUB を常駐させずに、G PRO Wireless の DPI やポーリングレートをタスクトレイから管理できます（アイドル時 Working Set 約 9 MB）。

https://github.com/LORE-AILabs/GProTray

## 実測シリーズ（Xポストへのリンク）

**Qwen4-35B-A3B**
- [16GB の Radeon で Qwen4-35B-A3B を実測（llama.cpp）](https://x.com/LOREbeginning/status/2128781354854920225)
- [QUASAR版GGUF公開：「2ビットが6ビットを上回る」という申告](https://x.com/LOREbeginning/status/2132262343585526116)
- [QUASAR Q2_K_XL を実測：判定は誤差の範囲](https://x.com/LOREbeginning/status/2132370001562857973)

**Inkling 2 Mini（Thinking Machines Lab）ループ構造の検証**
- [GGUFごとの速度と精度（初回）](https://x.com/LOREbeginning/status/2124086650640957610)
- [ループ回数を変えると速度と精度はどう変わるか](https://x.com/LOREbeginning/status/2124269125933334935)
- [難問で差が出た（第4弾）](https://x.com/LOREbeginning/status/2124480113349939487)

**Strata 実行エンジンの実測**
- [生成速度320 tok/s、llama.cpp比 約8.7倍（A100）](https://x.com/LOREbeginning/status/2124643968906637747)
- [文脈を伸ばすと生成速度はどこまで落ちるか、13点で実測](https://x.com/LOREbeginning/status/2124786280013942857)
- [本家Strata 0.2.30 Qwen4 Compact v3 実測](https://x.com/LOREbeginning/status/2132037834680750467)

**MemT-1.0**
- [記憶の中身を分解した：混ざる原因は「同じ形の文」という共通成分だった](https://x.com/LOREbeginning/status/2125514844245778482)

## 解説記事

- [今話題のT3 Code徹底解説](https://x.com/LOREbeginning/status/2123742828195193238)
- [59通りの試行から爆誕（rS氏の無検閲モデル作り直し版）](https://x.com/LOREbeginning/status/2124371188466295093)

## 検証環境

- ローカル: RX 9070 XT（16GB）/ Windows
- 推論エンジン: Strata / llama.cpp / TensorFold / SmallTide
- クラウド: Google Colab（A100 / L4）
- エージェント: Muse / Codex / Gemini・Antigravity / Grok Build
