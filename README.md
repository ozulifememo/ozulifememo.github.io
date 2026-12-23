# ozulifememo.github.io

`https://ozulifememo.github.io/` へのアクセスを、本体サイト
`https://ozulifememo.github.io/ozu-life-memo/` へ転送するためだけのリポジトリです。

## なぜ必要か

本体サイトはサブディレクトリ(`/ozu-life-memo/`)にあるため、ドメイン直下は404でした。
その結果、Googleの検索結果でサイト名が「GitHub Pages documentation」と表示されていました。
ここにトップページを置くことで、ドメインとしてのサイト名を「OZU LIFE MEMO」と認識させます。

`robots.txt` は、検索のロボットに本体のサイトマップの在りかを知らせるためのものです。
robots.txt はドメイン直下の1つしか読まれないため、本体の `/ozu-life-memo/robots.txt` は使われません。

記事などの中身は、すべて本体リポジトリ `ozu-life-memo` にあります。
