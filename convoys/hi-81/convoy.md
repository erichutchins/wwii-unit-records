---
convoy: HI-81
name_ja: ヒ81
plain: "a Moji–Singapore convoy with the escort carrier Shinyo and eight other escorts, attacked by QUEENFISH, PICUDA and SPADEFISH in the East China and Yellow Seas, November 1944"   # what it was, in a line, ours
from: Moji (門司)
to: Singapore (昭南)
via: [泗礁山 (Sishan anchorage, Zhoushan islands), Mako (馬公)]
sailed: 1944-11-14
arrived: ""
size: ""
cargo: ""
attacked_by: [ss-393-queenfish/2, ss-382-picuda/4, ss-411-spadefish/2]
sources:
  - jacar:C08030141700 p52   # November chart 船団護衛状況 (馬來直航航路): ヒ81 from 門司 on the 14th, escorts; held at 泗礁山 and re-headed (ヒ81) 11-2 ships; at 馬公, re-headed 9-5 ships; the losses and the air attack
  - jacar:C08030141700 p48   # November loss table: あきつ丸, 摩耶山丸 (ヒ81); the claims of 昭南, 對馬, 大東
  - jacar:C08030141700 p49   # November warship-loss table: 神鷹 sunk, ヒ81
route: [moji, w-genkai, w-jeju-s, w-yangtze, sishan, w-zhoushan, w-chekiang, w-strait-n, mako, w-s91, w-hainan, w-annam, w-scs2, w-scs3, singapore]   # through reference/lanes/lanes.yml; assumed waypoints are drawn dotted. The chart holds the convoy at 泗礁山 and 馬公 and draws no track between them
voyage:                     # stops and known points, Tokyo time (I), each cited
  - {at: 1944-11-14, place: moji, event: sailed, words: "ヒ81 written over the 14th, from 門司; the ships' cell is lost in the binding", source: jacar:C08030141700 p52, basis: reported}
  - {at: 1944-11-15 1200 I, event: passed, words: "15日1200 白瀬灯台 280° 3?浬 あきつ丸(沈没): Akitsu Maru sunk, Shirase light 280°, 3? miles", source: jacar:C08030141700 p52, basis: reported}
  - {at: 1944-11-20, event: sailed, words: "re-headed (ヒ81) from 泗礁山 (Sishan anchorage) over the 20th–21st, ships 11-2, after a stop from about the 18th", source: jacar:C08030141700 p52, basis: reported, approx: true}
  - {at: 1944-11-27, event: sailed, words: "re-headed (ヒ81) from 馬公 (Mako) over the 27th, ships 9-5, after a stop from about the 24th", source: jacar:C08030141700 p52, basis: reported, approx: true}
  - {at: 1944-11-30 1530 I, event: passed, words: "30日1530 N16-00 E109-55, an aircraft mark on the (ヒ81) line", source: jacar:C08030141700 p52, basis: reported}
ships:
  - {ship: CD-9, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 海/9 in the first escort cell of ヒ81 (海9 海61 對馬 擇捉? 昭南 久米 大東 神鷹 樫?) and in the leg from 馬公. MOMA-07's escort cell (p51) also opens 海9", sil: escort}
  - {ship: CD-61, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 海/61 in the first escort cell and in the leg from 馬公", sil: escort}
  - {ship: Tsushima, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 對/馬 in the first cell and the leg from 泗礁山; claimed a submarine sunk 18th 0313 (p48: 7. 對馬 18日0313 N32-5? E12?-38 確実)", sil: escort}
  - {ship: Etorofu, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 擇?/捉 in the first cell, 擇/捉 in the legs from 泗礁山 and 馬公", sil: escort}
  - {ship: Shonan, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 昭/南 in all three cells; claimed a submarine sunk 17th 1815 (p48: 5. 昭南 17日1815 N33-10 E124-20 確実)", sil: escort}
  - {ship: Kume, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 久/米 in all three cells", sil: escort}
  - {ship: Daito, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Kaibokan. Written 大/東 (大?/東 in the leg from 泗礁山); not in the leg from 馬公; claimed a submarine sunk 18th 0105 (p48: 8. 大東 18日0105 N33-2? E124-40 確実)", sil: escort}
  - {ship: Shinyo, role: escort, from: 1944-11-14, to: 1944-11-17, source: jacar:C08030141700, page: p49, basis: reported, fate: "sunk 1944-11-17 2307 I at 32-59N 123-38E (SPADEFISH patrol 2 J01, J02)", note: "Escort carrier. Written 神/鷹 in the first escort cell (p52); 神鷹 沈没 17日2307 N32-59 E123-38 ヒ81 in the warship-loss table (p49)"}
  - {ship: Kashi, role: escort, from: 1944-11-14, source: jacar:C08030141700, page: p52, basis: reported, note: "Destroyer. Written 樫 (one character, 樫? in the first cell) in all three cells", sil: destroyer}
  - {ship: Akitsu Maru, role: merchant, from: 1944-11-14, to: 1944-11-15, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-15 1200 I, Shirase light 280° 38 miles (QUEENFISH patrol 2 J01, J02)", note: "Written あきつ丸 9186 沈没 15日1200 白瀬灯台 280度 38浬 ヒ81; the light's first character read with doubt", sil: cargo}
  - {ship: Mayasan Maru, role: merchant, from: 1944-11-14, to: 1944-11-17, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-17 1812 I at 33-17N 124-45E (PICUDA patrol 4 J01, J02)", note: "Written 摩耶山丸 9433 〃 17日1812 N33-17 E124-45 〃 (ヒ81)", sil: cargo}
---

Moji for Singapore (ヒ, the Moji–Singapore direct series), leaving Moji on 14 November 1944 with nine escorts
written in the first cell: CD-9, CD-61, Tsushima, Etorofu, Shōnan, Kume, Daitō, the escort carrier Shinyō and Kashi
(the 1st Surface Escort Division's November chart of the Malay direct route, `jacar:C08030141700` p52). The ships'
count and the commodore's team are lost in the binding gutter, so `size` is left empty.

The chart re-heads the convoy twice, as later legs of the same convoy: (ヒ81) from 泗礁山 (Sishan anchorage) over
the 20th with ships 11-2, and (ヒ81) from 馬公 (Mako) over the 27th with ships 9-5. What the pairs of figures
count is not written; they are kept as written.

Akitsu Maru was sunk off the Goto Islands on the 15th, Mayasan Maru at 1812 on the 17th and Shinyō at 2307 the
same night in the Yellow Sea; three escorts each claimed a submarine sunk on the 17th and 18th (loss table, p48).
On the 30th an aircraft mark sits on the line off Indochina, at N16-00 E109-55. The engagement of 17–18 November,
[[engagement:shinyo-1944-11-17|Shinyō and HI-81]], weighs the night's attacks.
