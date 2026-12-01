# 電波法

昭和二十五年法律第百三十一号の制定時の記録。昭和25年5月2日公布、同年6月1日施行。原典は同年5月2日付官報号外第39号1～8頁。

- [本則・目次](versions/6w3k9q2p/main.md)
- [附則](versions/6w3k9q2p/supplement.md)
- [履歴・施行日の根拠](history.yaml)
- [原典の照合範囲と旧履歴との対応](rebuild.yaml)
- [官報画像と検証用ハッシュ](docs/sources/checksums.json)

制定後の改正は収録対象外。全字体の照合と官報正誤の調査は未了。

## 旧履歴

このリポジトリは、以前の形式の記録を原典から作り直したものです。正本は `main` ブランチです。以前の形式の `master`（`3fcc2b5`）と `19500502_131` は凍結して残しています。旧コミットとこの記録の版との対応は [rebuild.yaml](rebuild.yaml) の `mappings` にあります。

## 検証

PR、正本ブランチ（main）へのpush、手動実行で[共通CI](.github/workflows/validate.yml)を起動する。版パッケージ・履歴・再構築報告に加え、旧masterの凍結コミット以降の変更を検査する。検査結果は各Actions実行の成果物 `law-validation` から取得できる。

共通CIを更新するときは、呼び出すワークフローの入力と変更履歴を確認し、`uses` と `validator-ref` を同じ40桁のコミットSHAに更新する。
