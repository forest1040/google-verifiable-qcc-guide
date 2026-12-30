# Google Verifiable QCC 技術ガイド

「Google Verifiable Quantum Circuit Compilation — KickMixの3課題を理解する」のPDFと紹介ページを公開する専用リポジトリです。

- 紹介ページ: https://forest1040.github.io/google-verifiable-qcc-guide/
- PDF: https://forest1040.github.io/google-verifiable-qcc-guide/Google_Verifiable_QCC_Technical_Guide.pdf
- 日本語・127ページ・2026年12月30日改訂
- 公開回路の取得日: 2026年10月30日・11月4日・11月13日・12月5日・12月12日・12月19日・12月26日・12月30日

invsqrt・dqi・dfthcsos の数学的背景、KickMix回路の構造、回路最適化、費用分析、再現と検証を解説します。詳細な出典・比較条件はPDF本文と付録を参照してください。

## 2026年12月30日改訂

- 12月19日・26日・30日の比較を追加。invsqrtの位相と桁上がり、DQIの積再利用、dfthcsosの係数再推定とローダー短縮を追補。
- 配布者のPublicスコア34.02963と既定saltの計算値34.02966を区別。付録Fに改訂履歴、付録Gに18ファイルのSHA-256と検証条件を収録。

## 公開・更新

GitHub Pagesで `main` ブランチのルートを配信します。外部依存やビルドは不要です。

PDFを更新する場合は `Google_Verifiable_QCC_Technical_Guide.pdf` を差し替え、紹介ページの改訂日・ページ数・ファイルサイズも更新して `main` にpushしてください。

PDFの元ファイル: `Q-FORGE/docs/book/Google_Verifiable_QCC_Technical_Guide.pdf`。この公開用リポジトリにはPDFと紹介ページのみを収録しています。
