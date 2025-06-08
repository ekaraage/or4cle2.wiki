## 運用
- local では git pull したあと bundle install をし、適宜 sudo apt install libvipsなどすると動くと思います

## 開発するうえで
- リリース時は release/YYYYMMDD って名前のブランチを作ってそっちにコミットをいろいろくっつけようと思います。←これなし！mainでいいでしょう
- feature/hogehoge で書いて、 main に merge が普通の流れにしましょう
- CIこけててもpushできるのですが、rubocopとhaml-lintをかけてくれるとめっちゃうれしい
