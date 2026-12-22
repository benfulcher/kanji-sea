# かんじの うみ (Kanji Sea)

A sea-creature kanji writing app for a Grade 1 learner, made for the iPad.
It covers the kanji in 光文書院 くりかえし かんじドリル 1年 上, in the book's order.

- **Practice:** watch the stroke order (みる), trace it (なぞる), then write it from memory (かく), with every stroke checked for shape, direction and order.
- **Host (タカアシガニ):** a Japanese spider crab walks sideways along the sand in the home-screen tank.
  It says hello when the app opens, or when she comes back after 20 minutes or more away, with how many reviews are waiting.
  When she comes back to the home screen after doing something good (a level up, a new sea friend, a perfect test, a new fossil, a good reading game) it hops and says what she did and よく できたね！; after other practice it says よく がんばったね！.
  Its words are read aloud when the sound is on, and tapping it gets a fact or a cheer.
  She can drag it up the tank (its legs dangle and it squeals わあっ！); let go and it falls back to the sand with a bounce and a puff of sand, then walks on.
  The octopus stays as the writing coach.
- **Reviews (ふくしゅう):** WaniKani-style spaced repetition, where every review is writing from memory and each level is a sea creature.
  A session goes through each kanji that is due once and then ends.
  A missed kanji is never asked again in the same session; its level is settled straight away instead.
  Writing it with no misses or hints levels it up.
  Small slips (missed strokes where no stroke was shown, or the picture hint) keep its level and restart its wait.
  Any stroke shown (after two misses on it, or one drawn backwards), ちょっと みる or わからない drops it a level (two from じょうず up).
  Each set's ▶ れんしゅう button gives free practice on that set instead, which picks low-level kanji most often and never changes levels.
  Half the prompts put the word in a short book-style sentence, with the reading over the box to write in.
  A word that more than one kanji reads (ひ for 日 or 火, き for 木 or 気, じゅう for 十 or 中) always shows its picture as well, free, even in a test, so she knows which one is meant.
- **Writing in sentences (ぶんで かく):** practice where every prompt is one of those sentences.
- **Writing readings (よみを かく):** the kanji sits in a sentence and you write its reading in hiragana, one kana at a time, each checked stroke by stroke.
- **Voices:** everything spoken goes through `say(text, who)` in `app.html`, using the device's own Japanese speech voices (no audio files).
  The タカアシガニ host speaks low and slow (and prefers a male voice such as Otoya or Hattori where the iPad has one), the race starter high and quick (O-ren), and readings and test words stay at the plain pitch and speed for clarity but come from a different installed Japanese voice each time.
  On a device with only one Japanese voice the pitch and speed still differ per character and the voice name is left to the system.
  More voices can be added on the iPad under Settings → Accessibility → Spoken Content → Voices → Japanese.
- **This week's kanji (こんしゅうの かんじ):** a card at the top of the home screen, under the tank, with the book set she is doing at school this week, so there's no scrolling to find it.
  It has the set's ▶ れんしゅう and 🐳 テスト, and the same set is outlined in gold with a こんしゅう badge in the book list below.
  Japanese school is on Saturday mornings from 9, where she is tested on the week's set before the next one begins, so the app moves to a new set every **Saturday at 12 pm Sydney time**, one `SECTIONS` entry at a time in book order (anchored so the week from Saturday 2026-10-24 is ふかい うみ).
  When school doesn't move on to a new set on a Saturday (no test, or no new kanji that week), add that date to `NO_TEST` in `app.html` and the set stays for another week (2026-11-07 had no test, and the week from 2026-11-21 had no new kanji, so こおりの うみ stayed a second week).
  **School is on break from 2026-12-19 until further notice**, so `HOLD` in `app.html` keeps ちんぼつせん as this week's set and the week doesn't move on by itself; set `HOLD` to `null` when new kanji start again.
  If school gets ahead or behind, a grown-up can move it with the ◀ ▶ next to こんしゅう at the bottom of the home screen; from then on it counts Saturdays from that setting.
  **ぼうけん, レース and がったい are locked (🔒) until she passes the week's test**, which means every kanji in the set written with no misses (the same perfect test that digs up the set's fossil).
  Tapping a locked game points her to the week's card and the crab tells her what to do.
  A new week locks them again until its set's test is passed.
- **Christmas (until midnight on 1 January 2027, Sydney time):** snow drifts down over every screen, fairy lights twinkle along the top of the tank, a little Christmas tree with a face stands in the sand (tap it for Jingle Bells), the タカアシガニ wears a Santa hat everywhere, and the race has candy-cane road edges and Christmas trees among the kelp.
  Once a race a reindeer (トナカイ) waits in one lane, glowing; driving into it she rides it for 7 seconds, invincible (むてき！) and faster, to sleigh bells.
  The home screen plays Christmas music (an original music-box arrangement of Jingle Bells and Deck the Halls, both public domain) while the sound is on; it goes quiet under speech and song previews and stops on every other screen.
  It all switches off by itself at `XMAS_END` in `app.html`, even if the app is left open over midnight.
- **Tests (🐳 テスト):** each set has a test that goes through its kanji once each, with no hints, inside a whale's mouth.
  A set's test is locked (🔒) until every kanji in it has been written on its own (the green star); tapping it then has the crab name the kanji still to write.
  Strokes stay as she wrote them rather than snapping to the model, but each still has to fit to count.
  Once a stroke fits, the model stroke appears in light grey underneath hers, so she can see where it should have gone.
  A kanji written with no misses grows a tooth on the whale's jaws, so the teeth are the score.
  Two misses on one stroke mark that kanji wrong and draw the rest of it in.
  A right answer on a kanji that is due for review counts as that review and levels it up; nothing else in a test changes levels.
  The best full-test score for each set shows on its button.
  A perfect test sets off a chicken dance by a line of sea animals, to Kids Sing's "Chicken Dance" (tap to skip).
  The moves follow the song: one move per bar, two rounds of the four moves through the verse, then they swing round when the chorus comes in.
- **Songs:** the big moments play 30-second Apple Music previews, streamed from Apple's servers (no key or account, and the music isn't stored in this repo).
  Passing the week's test (ごうかく！) plays 里咲りさ's NIGI NIGI ONIGIRI, any other test with at most one wrong plays Peter Combe's Mr Clicketty Cane (Wash Your Face In Orange Juice), and the chicken dance has its own song.
  They're in `SONGS` in `app.html`, each with its iTunes track id; if Apple moves a preview, the app looks up its new address by that id.
  The previews download after the first tap, and with no internet (or the sound off) the synthesised fanfare and polka play instead.
  Each one shows a small credit with a link to the song on Apple Music, as Apple asks.
  The claude.ai artifact version probably can't fetch them, so it uses the synthesised tunes.
- **Fossil dig (かせき):** after the chicken dance, a perfect test digs up that set's fossil of an ancient sea animal.
  The fossil is small and hidden at a random spot, so most of the slab is empty and she has to hunt for it.
  She rubs away loose sand and then harder rock with a fingertip-sized scraper, and once most of the fossil is uncovered the rest crumbles away and the fossil is named.
  Each set has its own fossil (しおだまり an アンモナイト, さんごしょう a サンヨウチュウ, くじらの うみ a クビナガリュウ, ふかい うみ a シーラカンス, こんぶの もり a ウミユリ, こおりの うみ an アノマロカリス, りゅうひょうの うみ a カブトガニ, ちんぼつせん a モササウルス), shown next to the set's manta: a ？ until it's dug up, then the fossil, which she can tap to see bigger with a line about it.
  Another perfect test on the same set digs up the same fossil again, just for fun.
  Five more fossils are drawn and ready for sets added later.
- **Adventure (ぼうけん):** a Prince of Persia–style maze in a sunken temple, where she is the タカアシガニ and has to find the kanji for a short sentence in treasure chests.
  Each sentence has two kanji to find (やまの うえに かにが いる。), and she has to open their chests in the order the words come in the sentence.
  The mazes grow as the game goes on: the first two rounds are two screens side by side, and the last two are four screens in a 2 × 2 grid.
  Each screen has four storeys of stone corridors, and there are six or seven chests around the maze, two of them right.
  Openings in the wall down the middle (marked with faint arrows) are doorways between screens side by side, kelp and holes cross the thick floor between the top and bottom screens, and the view slides to whichever screen she is on.
  The mazes are built and checked by `tools/bmaze.py` (every chest reachable, the locked one only with the key, and nowhere she can get stuck); it prints `BMAPS` and `BMAPS4` for `app.html`.
  To get there she climbs kelp up through the floors, drops through holes, jumps over stinging jellyfish (crackling with lightning) and clambers over steps.
  Hidden trap doors look almost like ordinary floor (a shade paler, with a hairline crack), but tremble and drop open under her, landing her safely on the storey below, and shut again a few seconds later.
  ウミヘビ (sea snakes) hide in the roof or in a wall, given away by a forked tongue flicking from a crack in the ceiling or a hole in the bricks.
  When she comes near, one hisses (its eyes turn red) and a moment later strikes, dropping from the ceiling or lunging along the floor; if it catches her she is stunned for a few seconds, then it slips back into its hole.
  Setting it off and running straight back gets her clear; carrying on past it gets her caught.
  In two of the four rounds the way to the second kanji's chest is shut by a locked door, and she has to find its key somewhere else in the maze first; she carries it on her back, and walking into the door with it opens it.
  Four rounds, each in a different maze.
  It's about finding the way rather than quick fingers: ◀ ▶ walk, ▲ climbs kelp or jumps, ▼ climbs down, and the curved-arrow buttons above ◀ and ▶ call a sea turtle that carries her on its back up and about three cells left or right (over jellyfish, gaps and steps), so she never has to press two buttons at once.
  A step one block high is climbed just by walking into it, and every room has a way back up.
  A sting sends her back to where she last stood, and a second sting sends her back to the start.
  A wrong chest greys out and shows the picture hint, and the second kanji's chest stays shut (まだだよ！) until the first has been found.
  A right one opens with a pearl, and its kanji is written into the sentence in place of the reading.
  Each kanji found with no wrong chest on the way counts as a reading of it.
- **Race (レース):** a Mario Kart–style race along the sea floor, with the タカアシガニ in a kart against an octopus, a jellyfish and a pufferfish.
  It's two laps, and the karts drive themselves, so ◀ ▶ (or the arrow keys) only steer.
  A few seconds before each row of three kanji bubbles across the road, a seahorse swims in across the top of the road towing a flag with the word in big letters (「やま」), and the word is spoken twice, so she can listen rather than read while steering.
  Once she has passed the row, the seahorse swims off to the right.
  The same three kanji are pressed into the sand in their lanes a little before the bubbles, so she can line up early.
  The race starts with a spoken よーい… どん！, which also lets the iPad speak the words that come later.
  Driving into the right bubble pops it and fires the two rockets on the back of her kart (flames, sparks, speed lines and a roar) for a speed boost, and counts as a reading; the wrong one spins her round and shows which kanji it was.
  Three times a race, between rows of bubbles, an octopus pops up beside the road and squirts ink.
  Half the time it's the friendly purple one, which inks one lane (usually hers); otherwise it's a bigger, mean-looking plum one (いじわるダコ) that inks two of the three lanes, leaving one clear (rarely hers).
  Every race has at least one of each.
  Driving through ink puts it on her wheels: for a couple of seconds she slows down and the steering goes slippery.
  Each lap a glowing starfish (ひかる ヒトデ) floats over one lane, just after one of the rows of bubbles; driving into it plays a magic power-up sound, fires her rockets for 4 seconds and makes her invincible (むてき！) for 6, so ink, wrong bubbles and the sand don't slow her or spin her.
  While she's invincible a rainbow glow surrounds her kart and the タカアシガニ's legs grow long and shine gold.
  The other racers get a catch-up boost: a racer in last place fires its rockets for a couple of seconds, at most once a lap each, and never within 8 seconds of another's.
  She can bump the other karts (ゴツン！, with a cartoon spring boing): driving into one knocks it sideways, wobbling and slower for a second, and costs her a little speed.
  Rammed while she's boosting or invincible, a kart spins right round (ドカーン！) and she doesn't slow at all.
  A kart that runs into her from behind just shoves her aside.
  A kart close to her (just behind, or a little ahead) sprays a stream of little bubbles at her kart for as long as it stays close (あわシャワー！), slowing her by 8%.
  Sprays stack: two karts spraying her at once is 16%, three is 24%.
  A kart spinning round after she rams it can't spray, and while she's invincible the bubbles don't slow her.
  Six times a lap a チンアナゴ lives in one lane: a faint little hole in the sand, with a bubble now and then, gives away where it is if she looks carefully.
  It pops up as she gets close, and if she runs into it she's stunned for a second or so (くらくら〜), with chicks and stars circling her head, and can't steer; invincible, she knocks it back down its hole.
  It never sits where a word is being called, or close to the ink, the starfish, the reindeer or another チンアナゴ.
  There are eight words in a race, and her place at the finish depends mostly on how many she found.
  The words (and ぼうけん's sentences) come from the kanji she has practised, picked more often the lower their level and the newer they are: this week's set 3x, last week's 1.5x, so this week's kanji are about half of them.
  An original racing tune (synthesised, 150 bpm, pitched up so the iPad's speakers carry it) plays underneath from どん！ to the finish, and dips whenever a word is called.
  The opening of さかなのおにいさん かわちゃん's おさかなしりとりずかん plays for 4 seconds at the start, at the new lap and at the finish, and the next 1.5 seconds of it with the rockets for each right bubble.
- **Joining kanji (がったい):** she is a メンダコ in the middle of the board with part of a kanji on its back, and has to swim to the corner with the rest of it (亻 on its back, 木 in a corner: 休).
  A tap or a mouse click sends it straight to that point (marked with a ring), and holding and dragging steers it as it goes; the arrow keys work too.
  A hungry crab hides under one of the corners (never one close to her): the corner rattles, and it leaps out in a somersault and lands with a thud, then chases in wobbly bursts, stopping to snip its claws and now and then scuttling sideways.
  If the crab catches it (ぱくっ！) that counts as wrong too, and the board starts again from the middle, and the crab leaps out all over again.
  A wrong corner greys out and puts her streak (れんぞく) back to zero; the right one joins the two parts into the whole kanji, with its picture and reading spoken.
  There are eight boards, or levels, the crab a little faster on each (`GTV` in `app.html`), and the score is how many she got with no wrong corner and without being caught.
  Her longest streak is kept as a record.
  The kanji come from the ones she has practised, leaning towards this week's and low-level ones, as in レース; ones too simple to cut in two (一, 山, 女...) are left out.
  Where each kanji is cut is in `SPLIT` in `app.html`, so new kanji need a line there to join in.
  `GT_CLASH` lists the parts that would make some other real kanji together (木 and 目: 相), so they are never offered as a wrong corner.
- **Practice squares:** after a mistake writing a kanji from memory (in a test, a review, practice or a lesson's かく), four squares open for optional free practice, as in the drill book.
  Trace the first two over a faint outline, then write it in the other two; the ink isn't checked.
- **Reading game (よめるかな？):** a stingray brings a kanji, and you find its reading in a fish tank and tap it.
  Each reading rides on a creature's back: a fish cruising or dashing about near the top, a turtle, sea snake or jellyfish in the middle, and on the sand a ワニ plodding along, a scuttling crab, a チンアナゴ popping in and out of its holes, or an octopus peeking out from behind a rock.

## Build

After adding kanji to `SECTIONS` or sentences to `SENT` in `app.html`, run `python3 tools/strokes.py` to fetch their KanjiVG strokes (kanji, plus the kana in sentence readings) into `data/strokes.json`.

`python3 build.py` inlines the stroke data into `app.html` and writes:

- `dist/web/`: the standalone site, deployed to GitHub Pages by `.github/workflows/pages.yml` on every push to `main`.
- `dist/kanji-sea.html`: the version published as a claude.ai artifact.

`app.html` itself has no stroke data, so opened directly it only shows a link to the site.
To try がったい while the games are locked, add `?play=gattai` to the site's address.

Open the Pages site in Safari on the iPad and choose Share → Add to Home Screen.
Progress is saved in the browser on that device.
To guard against a wipe, the バックアップ button at the bottom of the home screen saves it as a small `.json` file (on the iPad: Share → Save to Files, e.g. into iCloud Drive), and もどす loads one back.
A reminder appears on the home screen when the last backup is more than 30 days old.

## Credits

Stroke-order data comes from [KanjiVG](https://kanjivg.tagaini.net) by Ulrich Apel, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
The files in `data/kanjivg/` are unmodified, and `data/strokes.json` is derived from them under the same licence.
