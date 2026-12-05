# Google Verifiable QCC 技術ガイド

「Google Verifiable Quantum Circuit Compilation — KickMixの3課題を理解する」のPDFと紹介ページを公開する専用リポジトリです。

- 紹介ページ: https://forest1040.github.io/google-verifiable-qcc-guide/
- PDF: https://forest1040.github.io/google-verifiable-qcc-guide/Google_Verifiable_QCC_Technical_Guide.pdf
- 日本語・112ページ・2026年12月5日改訂
- 公開回路の取得日: 2026年10月30日・11月4日・11月13日・12月5日

invsqrt・dqi・dfthcsos の数学的背景、KickMix回路の構造、回路最適化、費用分析、再現と検証を解説します。詳細な出典・比較条件はPDF本文と付録を参照してください。

## 2026年12月5日改訂

- invsqrtの36量子ビット版と遅延位相補正、DQIの加法FFTと古典制御、dfthcsosで振幅ゼロの状態を利用するローダー合成を追補。
- 12月5日取得の順位表と公開回路33.62344の比較、公式Verifierの再実行結果、付録Fの改訂履歴を追加。

## 公開・更新

GitHub Pagesで `main` ブランチのルートを配信します。外部依存やビルドは不要です。

PDFを更新する場合は `Google_Verifiable_QCC_Technical_Guide.pdf` を差し替え、紹介ページの改訂日・ページ数・ファイルサイズも更新して `main` にpushしてください。

PDFの元ファイル: `Q-FORGE/docs/book/Google_Verifiable_QCC_Technical_Guide.pdf`。この公開用リポジトリにはPDFと紹介ページのみを収録しています。
