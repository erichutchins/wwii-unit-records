---
convoy: MOMA-07
name_ja: モマ07
plain: "a twelve-ship Moji–Manila convoy with five escorts, attacked by BARB and SPADEFISH in the East China Sea, November 1944"   # what it was, in a line, ours
from: Moji (門司)
to: Manila
via: [泗礁山 (Sishan anchorage, Zhoushan islands)]
sailed: 1944-11-10
arrived: ""
size: 12
cargo: ""
attacked_by: [ss-220-barb/10, ss-411-spadefish/2]
sources:
  - jacar:C08030141700 p51   # November chart 船団護衛状況 臺灣航路: モマ07 leaves 門司 on the 10th, 12 ships, team 〈五〉, escorts; held at 泗礁山?; the 11th and 12th attacks; reaches 高雄 on the 19th
  - jacar:C08030141700 p48   # November loss table: 鳴尾丸, 辰羽丸, 玉洋丸 sunk, with times and positions
  - jacar:C08030141700 p49   # November damage table: 美保丸 slightly damaged on the 11th
route: [moji, w-genkai, w-goto, w-ecs-n, sishan, w-zhoushan, w-chekiang, w-strait-n, w-strait, takao]   # through reference/lanes/lanes.yml; assumed waypoints are drawn dotted. The chart holds the convoy at 泗礁山 and ends at 高雄 (Takao); the leg on to Manila is not drawn
voyage:                     # stops and known points, Tokyo time (I), each cited
  - {at: 1944-11-10, place: moji, event: sailed, words: "モマ07 written over the 10th, leaving 門司 with 12 ships", source: jacar:C08030141700 p51, basis: reported}
  - {at: 1944-11-13, event: passed, words: "the line is held at a stop written 泗礁山? (Sishan anchorage) about the 13th to 15th", source: jacar:C08030141700 p51, basis: reported, approx: true}
  - {at: 1944-11-19, place: takao, event: passed, words: "the line reaches 高雄 (Takao) on the 19th, the chart's lower edge", source: jacar:C08030141700 p51, basis: reported, approx: true}
ships:
  - {ship: CD-9, role: escort, from: 1944-11-10, source: jacar:C08030141700, page: p51, basis: reported, note: "Kaibokan. Written 海9 in the escort cell of モマ07 on the November Formosa-route chart, first of five: 海9 海8 海28 海54 特駆24?. HI-81's escort cell on p52, four days later, also begins 海9: one of the two may be misread", sil: escort}
  - {ship: CD-8, role: escort, from: 1944-11-10, source: jacar:C08030141700, page: p51, basis: reported, note: "Kaibokan. Written 海8, second in the escort cell", sil: escort}
  - {ship: CD-28, role: escort, from: 1944-11-10, source: jacar:C08030141700, page: p51, basis: reported, note: "Kaibokan. Written 海28, third in the escort cell", sil: escort}
  - {ship: CD-54, role: escort, from: 1944-11-10, source: jacar:C08030141700, page: p51, basis: reported, note: "Kaibokan. Written 海54, fourth in the escort cell", sil: escort}
  - {ship: Special Subchaser No. 24, role: escort, from: 1944-11-10, source: jacar:C08030141700, page: p51, basis: reported, note: "Written 特 over 駆? and 24, fifth in the escort cell; read as a special (auxiliary) subchaser, low confidence", sil: escort}
  - {ship: Miho Maru, role: merchant, source: jacar:C08030141700, page: p49, basis: reported, fate: "slightly damaged (小破) 1944-11-11 at 30-24N 127-58E (BARB patrol 10 J07)", note: "Written 美保丸 小破 11日 03?6 N30-24 E127-58 モマ07 in the damage table; the chart (p51) writes the time 0906 or 0?06", sil: cargo}
  - {ship: Naruo Maru, role: merchant, to: 1944-11-12, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-12 0402 I at 31-30N 125-57E (BARB patrol 10 J03)", note: "Written 鳴尾丸 4823 沈没 12日0402 N31-30 E125-57 モマ07", sil: cargo}
  - {ship: Tatsuwa Maru, role: merchant, to: 1944-11-12, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-12 0609 I at 31-37N 125-36E (BARB patrol 10 J04)", note: "Written 辰羽丸 2900 〃 12日0609 N31-37 E125-36 〃", sil: cargo}
  - {ship: Gyokuyo Maru, role: merchant, to: 1944-11-12, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-12 (BARB patrol 10 J05; SPADEFISH patrol 2 J03)", note: "Written 玉洋丸 5300 〃 1?日0402 N31-3? E125-57 〃; the chart (p51) has her among the three sunk 自12日0402 至12日0609", sil: cargo}
---

Moji for Manila, leaving Moji on 10 November 1944 with twelve ships and five escorts (the 1st Surface Escort
Division's November Formosa-route chart, `jacar:C08030141700` p51). The chart holds the line at a stop written
泗礁山? (Sishan anchorage, in the Zhoushan islands) about the 13th to the 15th and brings it to Takao on the 19th,
where the chart ends; Manila is the convoy's name (モ Moji, マ Manila), not an arrival read on the page.

Miho Maru was damaged on the 11th; Naruo, Tatsuwa and Gyokuyō Maru were sunk between 0402 and 0609 on the 12th,
which the chart writes as one attack from N31-30 E125-57 to N31-37 E125-36. BARB and SPADEFISH both attacked
the convoy those hours; the pairings are in their patrols' `claims.yml`.

The size (12) is the chart's ship count; the ships' names here are only those the loss and damage tables give.
The escorts are read from one cramped cell and are reported, but CD-9 also opens HI-81's escort cell (p52).
