# Scratch作品を動画に

Scratch作品（.sb3ファイルまたは作品URL）をブラウザで再生しながら録画し、
mp4/webm動画としてダウンロードする静的Webツールです。
処理はすべてブラウザの中で行われます。

- 解像度は480×360 / 960×720 / 1440×1080
- ターボモード対応
- 録画中はタブを切り替えても構いません（Chromeで確認済み。
  5分を超える録画や最小化は未検証）
- 変数・リストのモニターと「聞いて待つ」の入力欄は映りません
- 読み上げ拡張の音声は録れません

非公式ツールです。ScratchはMITメディアラボの商標です。
他人の作品を動画化する場合はクレジットへの配慮をお願いします。

実行には [TurboWarp scaffolding](https://github.com/TurboWarp/scaffolding)
（MPL-2.0、無改変）と mp4-muxer（MIT）を使っています。
ライセンス全文は SCAFFOLDING-LICENSE.txt と MP4-MUXER-LICENSE.txt を
参照してください。
