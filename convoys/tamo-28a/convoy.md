---
convoy: TAMO-28A
name_ja: タモ28A
plain: "a one-ship Takao–Moji passage, Gokoku Maru escorted by the destroyer Hibiki, sunk by BARB off Kyushu, November 1944"   # what it was, in a line, ours
from: Takao (高雄)
to: Moji (門司)
via: []
sailed: 1944-11-07
arrived: ""
size: 1
cargo: ""
attacked_by: [ss-220-barb/10]
sources:
  - jacar:C08030141700 p51   # November chart 船団護衛状況 臺灣航路: タモ28A, escort 響, 1 ship, from 高雄 on the 7th; the line ends at the 護國丸 mark on the 10th
  - jacar:C08030141700 p48   # November loss table: 護國丸 10438 沈没, タモ28A
route: [takao, w-strait, w-strait-n, w-nwtip, w-ntw, w-ecs, w-goto, w-genkai, moji]   # through reference/lanes/lanes.yml; assumed waypoints are drawn dotted. The chart draws no track between the ports
voyage:                     # stops and known points, Tokyo time (I), each cited
  - {at: 1944-11-07, place: takao, event: sailed, words: "タモ28A written over the 7th, from 高雄, 1 ship, escort 響", source: jacar:C08030141700 p51, basis: reported}
  - {at: 1944-11-10 0345 I, event: passed, words: "10日0345 古志岐燈台10°7浬 護國丸(沈没): Gokoku Maru sunk, Koshiki light 10°, 7 miles", source: jacar:C08030141700 p51, basis: reported}
ships:
  - {ship: Hibiki, role: escort, from: 1944-11-07, source: jacar:C08030141700, page: p51, basis: reported, note: "Destroyer. Written 響 in the escort cell of タモ28A", sil: destroyer}
  - {ship: Gokoku Maru, role: merchant, from: 1944-11-07, to: 1944-11-10, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-10 0345 I, Koshiki light 10° 7 miles (BARB patrol 10 J01, J02)", note: "Written 護國丸 10438 沈没 1?日03??分 古志岐灯台 ?0度 7浬 タモ28A in the loss table; the chart (p51) gives 10日0345 and 10°", sil: cargo}
---

A single ship, Gokoku Maru (10,438 tons), with the destroyer Hibiki, from Takao on 7 November 1944 for Moji
(the 1st Surface Escort Division's November Formosa-route chart, `jacar:C08030141700` p51; the ship count is the
chart's, 1). The chart's line ends at its Moji edge on the 10th at the mark of her loss, 0345, Koshiki light 10°,
7 miles; the loss table (p48) has her in TAMO-28A. BARB's attack is paired with both entries in her patrol's
`claims.yml`.

The route is the lanes' assumed run up the Formosa Strait and across the East China Sea; the chart gives only
the ports and the loss.
