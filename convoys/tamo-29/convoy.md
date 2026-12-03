---
convoy: TAMO-29
name_ja: タモ29
plain: "a five-ship convoy from Keelung for Moji with three escorts, two ships sunk by PICUDA in the approaches to the Tsushima Strait, November 1944"   # what it was, in a line, ours
from: Keelung (基隆)
to: Moji (門司)
via: []
sailed: 1944-11-16
arrived: 1944-11-24
size: 5
cargo: ""
attacked_by: [ss-382-picuda/4]
sources:
  - jacar:C08030141700 p51   # November chart 船団護衛状況 臺灣航路: タモ29(基隆發), 5 ships, escorts 海20 海39 駆61, from Keelung on the 16th; held mid-route about the 19th to 21st; the 23rd's two losses; 門司 on the 24th
  - jacar:C08030141700 p48   # November loss table: 修洋丸 and 福壽丸 sunk on the 23rd, タモ29
route: [keelung, w-ntw, w-ecs, w-goto, w-genkai, moji]   # through reference/lanes/lanes.yml; assumed waypoints are drawn dotted. The losses at 34-10N 128-58E and 34-26N 128-20E lie north of this line, toward the Korean side of the Tsushima Strait: the convoy came round by the west, which the lanes do not trace
voyage:                     # stops and known points, Tokyo time (I), each cited
  - {at: 1944-11-16, place: keelung, event: sailed, words: "タモ29(基隆發) written over the 16th: from Keelung, 5 ships", source: jacar:C08030141700 p51, basis: reported}
  - {at: 1944-11-19, event: passed, words: "the line is held mid-chart about the 19th to 21st; no port written", source: jacar:C08030141700 p51, basis: reported, approx: true}
  - {at: 1944-11-24, place: moji, event: arrived, words: "the line reaches 門司 on the 24th", source: jacar:C08030141700 p51, basis: reported, approx: true}
ships:
  - {ship: CD-20, role: escort, from: 1944-11-16, source: jacar:C08030141700, page: p51, basis: reported, note: "Kaibokan. Written 海20 in the escort cell of タモ29: 海20 海39 駆61", sil: escort}
  - {ship: CD-39, role: escort, from: 1944-11-16, source: jacar:C08030141700, page: p51, basis: reported, note: "Kaibokan. Written 海39 in the escort cell", sil: escort}
  - {ship: CH-61, role: escort, from: 1944-11-16, source: jacar:C08030141700, page: p51, basis: reported, note: "Subchaser. Written 駆61 (駆潜艇, subchaser, read from the abbreviation) in the escort cell", sil: escort}
  - {ship: Shuyo Maru, role: merchant, from: 1944-11-16, to: 1944-11-23, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-23 (PICUDA patrol 4 J04, J05)", note: "Written 修洋丸 6600 〃 23日0845 N34-10 E12?-58 タモ29 in the loss table; the chart (p51) puts 修洋丸 at 0348 and 福壽丸 at 0845, the other way round", sil: cargo}
  - {ship: Fukuju Maru, role: merchant, from: 1944-11-16, to: 1944-11-23, source: jacar:C08030141700, page: p48, basis: reported, fate: "sunk 1944-11-23 (PICUDA patrol 4 J03, J06)", note: "Written 福壽丸 5291 〃 23日0348 N34-26 E12?-20 〃 in the loss table; see Shuyo Maru for the chart's reversed times", sil: cargo}
---

Keelung for Moji: the chart writes タモ29(基隆發), "TAMO-29, sailing from Keelung", over the 16th of November 1944,
with five ships and three escorts (the 1st Surface Escort Division's November Formosa-route chart,
`jacar:C08030141700` p51). The line is held mid-chart from about the 19th to the 21st, with no port written, and
reaches Moji on the 24th.

Two ships were sunk on the 23rd, Shūyō Maru and Fukuju Maru. The loss table (p48) and the chart (p51) give the
same two times, 0348 and 0845, but pair them with the ships the other way round; both readings are in PICUDA's
patrol 4 `japanese.yml`, and which ship went first is not settled here.
