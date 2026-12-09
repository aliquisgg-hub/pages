---
title: Sc387(1) 小テスト：パーセプトロン 解説
last_modified: 2026-12-09 20:02:35 +09:00

html:
  embed_local_images: false
  embed_svg: true
  offline: false
  toc: true

puppeteer:
  format: "A4"

export_on_save:
  html: true
---
## 小テスト：パーセプトロン 解説

下左の表のような関数（OR関数）を実現するように，下右のニューロセルのしきい値 $θ$ を定めるという問題であった．

![n-cell_or-table](n-cell_or-table.svg)

<img src="glaph1.svg" alt="glaph1" style="float:right;size:110%;" />このとき，活性値は $x_1+x_2-θ$ で表されるので，$z$ が $1$ になるのは，$x_1+x_2-θ≧0$ のとき，すなわち，$x_1$-$x_2$ 座標平面上で，直線 $x_2=-x_1+θ$ （傾き $-1$，切片 $θ$）から上の領域（直線を含む）となる．従って，点 $(0,0)$ がこの直線より下になり，点 $(0,1)$，$(1,0)$，$(1,1)$ がこの直線より上（または直線上）になるように $θ$ を定めればよい．右図より，$θ$ の範囲は $0<θ≦1$ となり，この範囲の値であればなんでもよい．（中央は $0.5$ となる）

