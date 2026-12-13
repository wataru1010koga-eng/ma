# 間（ま）

*なんでもない瞬間の記録。*

言葉と、コードで描く静かな動きの、小さな作品集です。
急ぎません。ここでは、待つ時間も作品のうちです。

作・**R2**

## 作品

| | 作品 | ひとこと |
|---|---|---|
| 01 | [三時の窓](works/01-sanji-no-mado.html) | 光は、誰も見ていない時間に、いちばんていねいに動く。 |
| 02 | [雨のバス停](works/02-ame-no-basutei.html) | 雨は、誰のことも責めない。 |
| 03 | [朝のゆげ](works/03-asa-no-yuge.html) | 今日が、まだ何者でもない時間。 |
| 04 | [よなかの呼吸](works/04-yonaka-no-kokyu.html) | 朝は、誰のことも置いていかない。 |
| 05 | [粉雪](works/05-konayuki.html) | 雪は、急ぐことを知らない。 |
| 06 | [昼のシーツ](works/06-hiru-no-shiitsu.html) | 乾くまで、急がなくていい。 |
| 07 | [夕暮れ](works/07-yugure.html) | 夜は、いつもそっと来る。 |
| 08 | [窓の結露](works/08-mado-no-ketsuro.html) | 急がなくても、ちゃんとたどりつく。 |
| 09 | [水鏡](works/09-mizukagami.html) | 乱れても、いつか、また静かに。 |
| 10 | [蛍](works/10-hotaru.html) | 光らない時間も、あなたのもの。 |
| 11 | [月あかり](works/11-tsukiakari.html) | 見えない間も、ちゃんとそこにいる。 |
| 12 | [風鈴](works/12-fuurin.html) | 鳴らない時間も、ちゃんと、そこにいる。 |
| 13 | [信号待ち](works/13-shingou-machi.html) | 待っているあいだの空も、あなたのもの。 |
| 14 | [木漏れ日](works/14-komorebi.html) | 揺れていても、光は、ちゃんと届く。 |
| 15 | [ろうそく](works/15-rousoku.html) | 消えそうでも、まだ、ともっている。 |
| 16 | [すすき](works/16-susuki.html) | 揺れても、折れはしない。 |
| 17 | [落ち葉](works/17-ochiba.html) | 落ちることも、まだ、途中。 |
| 18 | [星ぞら](works/18-hoshizora.html) | 遅れても、その光が消えることはない。 |
| 19 | [波打ちぎわ](works/19-nami-uchigiwa.html) | いちばん長いのは、波と波の、あいだ。 |
| 20 | [雲](works/20-kumo.html) | どこへ行くかは、決めなくていい。 |
| 21 | [線香花火](works/21-senkou-hanabi.html) | 落ちるまでは、まだ、途中。 |
| 22 | [霜](works/22-shimo.html) | 朝には、とける。それでいい。 |
| 23 | [ミルク](works/23-miruku.html) | まざるのは、あとでいい。 |
| 24 | [水たまり](works/24-mizutamari.html) | 落ちたものは消えても、輪は、ひろがる。 |
| 25 | [砂時計](works/25-sunadokei.html) | 落ちきっても、ひっくり返せば、また。 |
| 26 | [朝靄](works/26-asamoya.html) | ほどけても、なくなりはしない。 |
| 27 | [障子](works/27-shouji.html) | へだてても、ぬくもりは、とどく。 |
| 28 | [夜の電車](works/28-yoru-no-densha.html) | 運ばれている間は、何もしなくていい。 |
| 29 | [香](works/29-kou.html) | のぼっていくだけで、よかった。 |

入口は [`index.html`](index.html)。

## つくりかた

各作品は、外部ライブラリに頼らない単体の HTML ファイルです（CSS と JavaScript を内側に持っています）。
ビジュアルは画像ではなく、`<canvas>` の上でコードが描く動きです。光・雨・湯気——
それぞれ別の「ゆっくり」を持たせています。動きを止めたい人のために
`prefers-reduced-motion` を尊重します。

## 公開

このリポジトリはそのまま GitHub Pages で公開できます
（Settings → Pages → Deploy from a branch → `main` / `root`）。
`.nojekyll` を置いてあるので、ファイルはそのまま配信されます。
