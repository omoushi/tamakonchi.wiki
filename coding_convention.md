# コーディング規約
基本的に[`eslint`のルール](https://github.com/omoushi/tamakonchi/blob/husky-eslint/.eslintrc.json)に従う。

# ディレクトリ構成

`ドメイン名(ページ名) > 機能(reducerなど)` という構造にすること。

例
```
src/
  main/
    reducer.ts
    actions.ts
  collection/
    reducer.ts
    actions.ts
...    
```