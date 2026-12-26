# Chapter 2

## The World Map
<!-- trigger: Before the chapter -->
<!-- setting: EXT. JUGDRAL WORLD MAP -->
<!-- direction: Fade in on the map; the camera pans west to Verdane. -->

#### `WorldMap1`
<!-- box: WM_DIALOGUE (240px, 2 rows) -->

<!-- direction: Sigurd's portrait fades in on the second line and fades out after the last box. -->
{left}{font_0}ヴェルダン王国を制圧したシグルドは､
{wm_load_portrait WM_PortraitSlot1, PortraitSigurd}{wm_fade_in_portrait WM_PortraitSlot1, [160, 32]}{font_0}バーハラ城からの命令に従って‖

国境の城､エバンスの城主となり､
ディアドラを妻にむかえた｡‖
<!-- lit: Sigurd, who had overcome the Kingdom of Verdane, following the orders from Belhalla Castle,
‖ became castellan of the border castle Evans, and took Deirdre as his wife. -->

{wm_fade_out_portrait WM_PortraitSlot1}\

<!-- direction: The camera pans north; **Agustria lights up** on the second line. -->

#### `WorldMap2`
<!-- box: WM_DIALOGUE (240px, 2 rows) -->

{font_0}グランベルによるヴェルダン制圧は
{wm_highlight WMH_Agustria}{font_0}アグストリアに大きな混乱をもたらした｡‖
<!-- lit: The overcoming of Verdane by Grannvale brought great confusion to Agustria. -->

{font_0}アグストリアの諸公たちは､
強い反グランベルの意思を示し‖
<!-- lit: The various lords of Agustria showed a strong anti-Grannvale will, and… -->

#### `WorldMap3`
<!-- box: WM_DIALOGUE (240px, 2 rows) -->

{font_0}あくまでも和平を重んじた
アグストリアの賢王イムカは‖

何者かの手によって暗殺された｡
<!-- lit: The wise king of Agustria, Imcka, who valued peace to the last,
‖ was assassinated by the hand of someone. -->
‖

<!-- direction: Chagall's portrait fades in as the second line begins. -->
代わって国を継いだのは
{wm_load_portrait WM_PortraitSlot2, PortraitChagallCh03}{wm_fade_in_portrait WM_PortraitSlot2, [168, 36]}{font_0}イムカ王の長子､シャガール王子だった｡‖
<!-- lit: The one who succeeded to the country in his place was King Imcka's eldest son, Prince Chagall. -->

グランベルの国軍は
いまだ､はるか東のイザークにある｡‖
<!-- lit: Grannvale's national army is still in Isaach, far to the east. -->

#### `WorldMap4`
<!-- box: WM_DIALOGUE (240px, 2 rows) -->

<!-- direction: The highlight clears and Chagall's portrait fades out; the camera pans south. The portraits of Macbeth of Anphony (top left), Bordo of Heirhein, Eldigan of Nordion and Clement of Mackily fade in as the first box ends, and fade out at the end. -->
{font_0}シャガールはアグストリアの諸公に
ヴェルダン侵略の命をくだした｡{wm_load_portrait WM_PortraitSlot1, PortraitMacbeth}{wm_fade_in_portrait WM_PortraitSlot1, [44, 8]}{pause 24}{wm_load_portrait WM_PortraitSlot3, PortraitBordo}{wm_fade_in_portrait WM_PortraitSlot3, [56, 80]}{pause 24}{wm_load_portrait WM_PortraitSlot4, PortraitEldiganCh01}{wm_fade_in_portrait WM_PortraitSlot4, [117, 96]}{pause 24}{wm_load_portrait WM_PortraitSlot5, PortraitClement}{wm_fade_in_portrait WM_PortraitSlot5, [184, 48]}{pause 4}‖
<!-- lit: Chagall handed down to the various lords of Agustria the order to invade Verdane. -->

{font_0}エバンス城を守るシグルドは
再び､戦いの真っただ中に立たされた｡{wait_press}{wm_fade_out_portrait WM_PortraitSlot1}{wm_fade_out_portrait WM_PortraitSlot3}{wm_fade_out_portrait WM_PortraitSlot4}{wm_fade_out_portrait WM_PortraitSlot5}{scroll}
<!-- lit: Sigurd, who guards Evans Castle, was once again made to stand in the very midst of battle. -->

## The Opening: Nordion, Agusta, Heirhein, Evans
<!-- act: Heirhein -->
<!-- trigger: Chapter start -->

### Nordion: Eldigan Takes Leave
<!-- setting: INT. NORDION CASTLE — THRONE ROOM -->
<!-- direction: Fade in on Nordion. -->

#### `Opening1`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left EldiganCh01
@right Lachesis
<!-- speaker: Eldigan -->
**EldiganCh01:** {font_0}ラケシス､{pause 4}俺はアグスティへむかう
おろかな挙兵などやめるよう
シャガール王におねがいする{pause 16}\
<!-- lit: Lachesis, I am heading to Agusta. I will ask King Chagall to give up such a foolish thing as raising an army. -->
**Lachesis:** お待ちください､兄上！
シャガール王は
ご自分のお父上すら手にかけたお方､‖‖

そんな方に､何を言ってもムダです
それどころか兄上の身すら危険です
<!-- lit: [POL] Please wait [HON], elder brother {-ue}! King Chagall is a person [HON] who has laid hands even on his own father [HON],
‖ to such a person, whatever you say is useless. More than that, even elder brother's {-ue} own person is in danger. -->
‖

<!-- speaker: Eldigan -->
**EldiganCh01:** ラケシス､めったなことを言うな
シャガール様が前王を暗殺したという
うわさは俺もきいた‖

しか⅛し証拠があるわけではない
あきらめずにご説得もうしあげれば
王もきっとわかってくださると思う\
<!-- lit: Lachesis, do not say reckless things. The rumor that Chagall-sama assassinated the former king, I too have heard.
‖ However, it is not that there is proof. If, without giving up, I persuade [HON] him, I think the king too will surely understand [HON]. -->
**Lachesis:** {pause 12}しか⅛し･･･
<!-- lit: But… -->
{wait_press}
**EldiganCh01:** {scroll_all}
<!-- speaker: Eldigan -->
もうなにも言うな､
‖

万が一の時の為に
この城には俺がもっとも信頼する
三人の部下を残して行く‖

ラケシス､そんな悲しそうな顔をするな
大丈夫だ､俺は必ず帰ってくる
おまえをおいて死にはしない\
<!-- lit: Say nothing more.
‖ For the sake of the one-in-ten-thousand time {idiom: worst case}, in this castle I will leave the three subordinates I trust most, and go.
‖ Lachesis, don't make such a sad face. It's all right, I will certainly come back. I will not die, leaving you {direct} behind. -->
**Lachesis:** {pause 16}エルト兄様･･･
<!-- lit: Elder brother {-sama} Eld… -->
{wait_press}

### Agusta: Eldigan Before Chagall
<!-- setting: INT. AGUSTI CASTLE — HALL -->
<!-- direction: Eldigan rides in along the road and stops before the castle gate, facing up. -->

#### `Opening2`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left EldiganCh01
@right ChagallCh03
<!-- speaker: Eldigan -->
**EldiganCh01:** {font_0}シャガール陛下､
どうか挙兵はおやめ下さい
‖

陛下のお父上は､グランベルとの共存を
願っておられました
‖

戦争は民をくるしめ､
陛下のおなまえまで
おとしめることになります‖

戦争だけはしてはならぬのです！！
<!-- lit: [POL] Your Majesty Chagall, please, the raising of an army, do stop [HON].
‖ Your Majesty's father [HON] wished [HON] for coexistence with Grannvale.
‖ War makes the people suffer, and will end up debasing even Your Majesty's name [HON].
‖ War, of all things, must not [ARC] be done!! -->
<!-- speaker: Chagall -->
**ChagallCh03:** {pause 16}ノディオンのエルトシャンか､きさま､
父上に可愛がられていたのをよいことに
今まではさんざんわしにたてつきおって‖‖

だがな･･･父上は死に､
今ではわしが
全アグストリアの支配者なのだ‖

今までわしをコケにしてきた礼は
たっぷりとさせてもらう
誰か､こやつを地下牢にぶちこめ！‖
<!-- lit: [RUD] Eldigan of Nordion, is it. You {contempt}, taking advantage of having been doted on by Father, until now have thoroughly defied me [ARC].
‖ But, you know… Father is dead, and now I [ARC] am the ruler of all Agustria.
‖ The thanks for having made a fool of me until now, I will take the liberty of giving in full {ironic}. Someone, throw this fellow into the dungeon! -->

<!-- speaker: Eldigan -->
**EldiganCh01:** ま､待って下さい！　シャガール陛下･･･！！
<!-- lit: [POL] W-wait, please! Your Majesty Chagall…!! -->
‖

{close_box}{unload_portrait}{play_sfx2b $E2}{pause 90}{play_song $09}{pause 60}{play_song $63}{pause 25}\
<!-- speaker: Chagall -->
**ChagallCh03:** ふっ､エルトシャンめ､めざわりな奴だ
よし､ハイラインのボルドーに
ノディオン攻略を命じよ‖

それがすみしだい
全軍でグランベルに進撃する
<!-- lit: [wry] That Eldigan {contempt}, a fellow who is an eyesore. Good, order Bordo of Heirhein to capture Nordion by assault.
‖ As soon as that is done, we advance on Grannvale with the entire army. -->
‖

{left}
@left PortraitDialogueManfroy
<!-- direction: Manfroy's portrait loads on the left. -->
･･･シャガール陛下､
やっとご決心されましたな
<!-- lit: [POL] …Your Majesty Chagall, you have at last made your decision [HON], I see. -->
<!-- speaker: Chagall -->
**ChagallCh03:** {pause 16}マンフロイか､きさまの言うとおり
父上はこの手で暗殺した
‖‖

もはやあともどりはなるまい
しか⅛し本当に勝てるのだろうな
<!-- lit: Manfroy, is it. As you {contempt} said, Father I assassinated with this hand.
‖ There will be no going back [ARC] now. But we really can win, I trust? -->
‖

**Manfroy:** グランベルは
アグストリアとの不戦条約を信じて
全軍でイザークへ遠征中だ‖

いま攻め込めば必ず勝てるでしょう
<!-- lit: Grannvale, believing in the non-aggression treaty with Agustria, is on an expedition to Isaach with the entire army.
‖ [POL] If you strike in now, you will surely win, I suppose. -->
<!-- speaker: Chagall -->
**ChagallCh03:** {pause 16}むむっ､そうか
グランベルさえ倒せば
アグストリアが世界の支配者になれる‖‖

そうすれば､わしが皇帝になれるのだな
<!-- lit: Mm, is that so. If only Grannvale is brought down, Agustria can become the ruler of the world.
‖ If that is done, I [ARC] can become emperor, can't I. -->
‖

**Manfroy:** ふぉふぉふぉ･･･
･･･そうなる事をゆめみていなされ･････
<!-- lit: [gloating] …Keep dreaming [HON] of that coming to be… -->
{wait_press}

### Nordion: Lachesis and Eve
<!-- setting: INT. NORDION CASTLE — THRONE ROOM -->

#### `Opening3`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Yves1
@right Lachesis
<!-- speaker: Eve -->
**Yves1:** {font_0}ラケシス様！　エルトシャン王が
アグスティでとらわれたとの報告が！
<!-- lit: Lachesis-sama! A report that King Eldigan has been taken captive at Agusta—! -->
**Lachesis:** {pause 16}えっ､兄上が！？
ああっ･･･だからあれほど
おとめしたのに･･･{wait_press}
<!-- lit: Eh, elder brother {-ue}?! Ah… that is why I tried so hard to stop [HON] him, and yet… -->
**Yves1:** {scroll_all}
<!-- speaker: Eve -->
姫様､心配なのは
それだけではありません
隣国ハイラインには注意すべきです‖

王が不在と知れば
いつ攻めてくるかもしれません‖

ヤツらはヴェルダンでの戦いを
根に持っているでしょうし､
特にエリオット王子は･･･\
<!-- lit: [POL] My lady {hime-sama}, what is worrying is not only that. One should be wary of the neighboring country, Heirhein.
‖ If they learn the king is absent, they might come attacking at any time.
‖ Those fellows {contempt} will probably be holding a grudge over the battle in Verdane, and Prince Elliot in particular… -->
**Lachesis:** {pause 16}エリオットは
私が彼のいいなりにならないから
腹をたてているのね‖‖

でもあんなキザな男は､大きらい！
私はエルト兄様のような人でなければ
すきにはなれないわ‖

だから､だれの妻にもならない･･･
<!-- lit: Elliot, because I do not do as he says, is angry, I suppose. {feminine}
‖ But an affected man like that, I hate! Unless he is a person like elder brother {-sama} Eld, I cannot come to love him.
‖ So, I will not become anyone's wife… -->
‖

<!-- speaker: Eve -->
**Yves1:** ･･･それはよろしいのですが
王直属のクロスナイツも
今は北のシルベールの砦に駐留しており‖

この城には
わずかな兵しか残っていません‖

私は弟二人とともに
全力でお守りしますが
もしものときは､お覚悟ください\
<!-- lit: [POL] …That is all very well [HON], but the Cross Knights directly under the king are also now stationed at the stronghold of Sylvale in the north,
‖ and in this castle only a few soldiers remain.
‖ I, together with my two younger brothers, will protect you [HON] with all our strength, but should the worst happen, please be prepared [HON]. -->
**Lachesis:** {pause 16}わかっています
イーヴ､あなたには感謝しているの
でも無理はしないで､死んではだめです‖‖

エヴァ､アルヴァにも
ラケシスがあやまってたと伝えてね
<!-- lit: [POL] I understand. [PLN] Yves, I am grateful to you {neutral}. {feminine} But do not push yourself; [POL] you must not die.
‖ [CAS] Tell Evor and Alva too that Lachesis apologized, will you. -->
‖

<!-- direction: Eve, Eva and Alva appear at Nordion's gate as green units, then Lachesis. -->
<!-- speaker: Eve -->
**Yves1:** もったいないお言葉
‖

･･･しか⅛しながら､我々はエルト王から
特にえらばれて､姫様をお守りするよう
おおせつかったのです‖

我々も栄光あるノディオンの聖騎士
この一命にかけても
最期まで姫様をお守りいたします！{wait_press}
<!-- lit: [POL] Words too good for me [HON].
‖ …However, we, by King Eld especially chosen, were charged [HON] with protecting [HON] my lady {hime-sama}.
‖ We too are Holy Knights of glorious Nordion; even staking this one life, until our final hour, we will protect [HON] my lady {hime-sama}! -->

### Heirhein: Bordo and Elliot
<!-- setting: INT. HEIRHEIN CASTLE — HALL -->

#### `Opening4`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Bordo
@right ElliotCh02
**Bordo:** {font_0}なに？　あのエルトシャンが
陛下のお怒りをかって､
地下牢にほうりこまれただと！？‖

よし！　エリオット！
このすきに､ノディオンを攻め落とすのだ
エルトシャンに､吠え面かかせてやれ！\
<!-- lit: What? That Eldigan incurred His Majesty's wrath [HON], and was tossed into the dungeon?!
‖ Good! Elliot! Taking advantage of this opening, attack and take Nordion! Make Eldigan put on a howling face {idiom: weep in defeat}! -->
<!-- direction: The bow knight appears only in this cutscene. -->
<!-- speaker: Elliot -->
**ElliotCh02:** {pause 16}か⅛しこまりました､父上
<!-- lit: [POL] Understood [HON], Father {-ue}. -->
{wait_press}

### Evans: Sigurd and Deirdre
<!-- setting: INT. EVANS CASTLE — THRONE ROOM -->

#### `Opening5`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left YoungOifey
@right Sigurd
<!-- speaker: Oifey -->
**YoungOifey:** {font_0}シグルド様､大変です！
エルトシャン様がアグスティ城に囚われ
ノディオンが攻撃されているとの事です‖

ラケシス王女から
援軍を請う書状がまいりました
<!-- lit: [POL] Sigurd-sama, it's terrible! Eldigan-sama has been imprisoned at Agusta Castle, and Nordion is being attacked, they say [SAY].
‖ From Princess Lachesis, a letter requesting reinforcements has come [HON]. -->
**Sigurd:** {pause 16}エルトシャンが！？
なぜだ､あれほどの男が･･･
‖‖

わかった､
とにかくノディオンに出陣しよう
‖

ラケシスだけは､私が一命にかえても
守らねばならない
‖

エルトシャンは口にこそださなかったが
あの姫をずっと大切にしてきた
‖

ラケシスを失えば
彼はどれほど嘆き悲しむ事か･･･
<!-- lit: Eldigan?! Why? A man of such worth…
‖ Understood. At any rate, let us go forth to battle to Nordion.
‖ Lachesis, at least, even at the cost of my one life, I must protect [ARC].
‖ Eldigan, though he did not put it into words, has always held that princess {hime} dear.
‖ If he lost Lachesis, how greatly he would grieve and mourn… -->
‖

@swap left Deirdre
シグルド様､また戦いが始まるのですか
<!-- lit: [POL] Sigurd-sama, will fighting begin again? -->
**Sigurd:** {pause 16}ディアドラ､すまない
だが､私は
エルトシャンに多くの借りがある‖‖

不安な思いをしている彼の妹を
見捨てるわけにはいかないのだ
<!-- lit: Deirdre, I am sorry. But I owe Eldigan a great deal.
‖ His sister, who is feeling anxious, I cannot abandon. -->
‖

**Deirdre:** はい､わかっています
とめはしません
でも､私も一緒に行きます\
<!-- lit: [POL] Yes, I understand. I will not stop you. But I too will go with you. -->
**Sigurd:** {pause 16}えっ､それはだめだ
きみを危険なめに会わせたくない
<!-- lit: Eh, that won't do. I do not want to have you {familiar} meet with danger. -->
{wait_press}
**Deirdre:** {scroll_all}
シグルド様は約束して下さいました
絶対わたしを離さないって
わたし･･･不安なのです･･･‖

･････あなたと離れれば
二度と会えなくなるような気がして･･･
おねがいです､どうか私もおそばに･･･\
<!-- lit: [POL] Sigurd-sama promised me [HON]. That absolutely he would not let me go. I… am anxious…
‖ …If I am parted from you {loving}, I feel as though I will never be able to meet you again… Please, I beg you, I too, at your side… -->
**Sigurd:** {pause 16}ごめん･･･そうだったね
わかった､一緒に行こう
でも私の側を離れてはだめだよ{wait_press}
<!-- lit: [CAS] Sorry… that's right, wasn't it. [PLN] All right, let us go together. But you must not leave my side. -->
**Deirdre:** {scroll_all}
はい！　シグルド様
<!-- lit: Yes! Sigurd-sama. -->
{wait_press}

## Elliot Marches on Nordion
<!-- trigger: Heirhein phase; first group moves -->
<!-- setting: EXT. HEIRHEIN ROAD — MAP -->

#### `ElliotCharge`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right ElliotCh02
<!-- speaker: Elliot -->
{font_0}ノディオンのラケシス姫か
あの生意気な女め
‖

あいつには､
いつも恥をかかされてきたが
･･･今度こそ見ていろよ‖

これだけの大軍に包囲されては､
さすがのラケシスも､いやとは言えまい
‖

ハイラインに連れ帰って､
むりやりにでも俺のものにしてやる
<!-- lit: Princess {hime} Lachesis of Nordion, is it. That impudent woman {contempt}.
‖ By that one {contempt}, I have always been made to bear shame, but… this time, you just watch.
‖ Surrounded by such a great army, even one such as Lachesis will surely not be able [ARC] to say no.
‖ I will take her back to Heirhein, and even by force make her mine. -->
{wait_press}

## Philip Holds Heirhein
<!-- trigger: Heirhein phase; second group moves -->
<!-- setting: EXT. HEIRHEIN CASTLE — MAP -->

#### `PhilipDefend`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right Philip
我々の役目は城を守ることだ､いいな！
目先の敵にまどわされるな
{pause 8}自分の持ち場を死守せよ！{wait_press}
<!-- lit: Our role is the guarding of the castle, understood! Do not be misled by the enemy before your eyes. Hold your own post to the death [ARC]! -->

## Anphony's Brigands
<!-- trigger: Turn 1, Anphony phase -->
<!-- setting: INT. ANPHONY CASTLE — HALL -->

#### `AnphonyBrigandsSpawn`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@right Macbeth
{font_0}そうか､
ついにハイラインが兵をあげたか
‖

よし､手はず通り
やとった盗賊どもに村をおそわせろ
‖

先王の時代は
手出しもできなかったが
シャガール様ならごまかすのもたやすい‖

村の財産は残らず巻きあげて
城に持ち帰るのだ！
<!-- lit: I see, so Heirhein has finally raised troops.
‖ Good, as arranged, have the robbers {contempt} I hired attack the villages.
‖ In the late king's time I could not even lay a hand, but with Chagall-sama, covering it up is easy.
‖ The villages' wealth, extort every last bit of it and carry it back to the castle! -->
{wait_press}

## Mackily Waits
<!-- trigger: Turn 1, Mackily phase -->
<!-- setting: INT. MACKILY CASTLE — HALL -->

#### `MackilyWorried`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@right Clement
{font_0}ハイラインがノディオンを攻撃すると？
ううむ･･････どちらにつくのが得か･･･
‖

決着を確かめてからでも
おそくはあるまい､一兵たりとも動かすな
このまま様子を見るのだ{wait_press}
<!-- lit: Heirhein will attack Nordion, you say? [torn] …Which to side with is to our gain…
‖ Even after confirming the outcome, it will surely not be too late [ARC]; do not move even a single soldier [ARC]. We will watch how things stand, as we are. -->

## Sigurd and Lachesis
<!-- trigger: Talk: Sigurd → Lachesis -->
<!-- setting: EXT. NORDION — MAP -->
<!-- direction: Lachesis joins Sigurd's army, and (if she is unmarried) Dew's talk to her is set again. -->

#### `SigurdLachesisTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Lachesis
@right Sigurd
**Lachesis:** {font_0}シグルド様！
たすけに来て下さったのですね
よかった､一時はどうなることかと･･･\
<!-- lit: [POL] Sigurd-sama! You came to help [HON], didn't you. Thank goodness, for a time I wondered what would become of it… -->
**Sigurd:** {pause 16}ラケシス､無事でよかった
エルトシャンは､
まだ捕えられたままなのか！？{wait_press}
<!-- lit: Lachesis, good that you are safe. Eldigan, is he still held captive?! -->
**Lachesis:** {scroll_all}
はい､兄はまだアグスティに･･････
アグストリアの諸公は､
すべて敵になってしまいました‖

シグルド様､
どうか私に力をお貸しください
‖

なんとしても､
兄を救い出さなければ････！
<!-- lit: [POL] Yes, my elder brother is still in Agusta… The various lords of Agustria have all ended up becoming enemies.
‖ Sigurd-sama, please lend me your strength [HON].
‖ Whatever it takes, my elder brother I must rescue…! -->
**Sigurd:** {pause 16}わかっている
他国に軍を入れることは気が進まないが
今度ばか⅛りはやむをえないだろう‖‖

グランベル王にはすでに許しをえた
シャガール王子が
父親であるイムカ国王を暗殺し‖

グランベルに
攻撃をしかけようとしていたとの情報も
王はすでにご存じだった‖

王は､和平派のエルトシャンを
救出することはグランベルとしても
必要だとおおせられ､‖

私にその役目をおおせつけられた
ラケシス､エルトシャンは
私が必ず助け出す･････心配するな{wait_press}
<!-- lit: I know. Bringing an army into another country, I am reluctant, but this time it cannot be helped, probably.
‖ From the king of Grannvale I have already obtained permission. Prince Chagall had assassinated his father, the reigning king Imcka,
‖ and had been about to launch an attack on Grannvale; that information too, the king already knew [HON].
‖ The king said [HON] that rescuing Eldigan, of the peace faction, was necessary for Grannvale as well,
‖ and charged [HON] me with that duty. Lachesis, Eldigan I will without fail rescue… do not worry. -->

## Heirhein Taken
<!-- trigger: Seize: Heirhein -->
<!-- setting: EXT. HEIRHEIN CASTLE — GATE -->

#### `HeirheinSeized`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left YoungOifey
@right Sigurd
<!-- speaker: Oifey -->
**YoungOifey:** {font_0}シグルド様
ようやくハイラインを制圧できました
これからどうしますか？\
<!-- lit: [POL] Sigurd-sama, we have at last been able to overcome Heirhein. What shall we do from here? -->
**Sigurd:** {pause 16}うむ､当面の危機は去った
‖‖

しか⅛しエルトシャンは
まだアグスティにとらわれたままだ
それに･･･‖
<!-- lit: Mm, the danger of the moment has passed.
‖ However, Eldigan is still held captive at Agusta. And besides… -->

<!-- speaker: Oifey -->
**YoungOifey:** それに？
<!-- lit: Besides? -->
**Sigurd:** {pause 16}中央の森にある開拓村が
盗賊達におそわれているそうだ
できることなら助けたい{wait_press}
<!-- lit: The settlers' villages in the central forest are being attacked by robbers, I hear [SAY]. If it can be done, I want to help. -->
**YoungOifey:** {scroll_all}
<!-- speaker: Oifey -->
そうですね
私達が侵略者でないことを示すためにも
人々を助けることは必要だと思います‖

そうと決まったなら
すぐにまいりましょう
‖

グズグズしていては
手おくれになります！
<!-- lit: [POL] That's so, isn't it. Also in order to show that we are not invaders, I think that helping the people is necessary.
‖ If it has been decided so, let us go at once.
‖ If we dawdle {emphatic}, it will be too late! -->
{wait_press}

## Lewyn and Silvia
<!-- act: Anphony -->
<!-- trigger: Player phase; if Heirhein is seized -->
<!-- setting: EXT. SETTLERS' VILLAGE — FOUNTAIN -->

#### `LewynSilviaSpawn`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Lewyn
@right Civilian2
**Lewyn:** 村長､なんかさわがしいけど
どうしたんだ
<!-- lit: [CAS] Village chief, it's somehow noisy, but what is the matter? -->
<!-- speaker: Village Chief -->
**Civilian2:** {pause 16}あ､旅の吟遊詩人さんだね
あんたも早く逃げる用意をしなさい
盗賊団がおそってくるんだ{wait_press}
<!-- lit: Ah, it's the wandering singer-san, isn't it. You {blunt} too, quickly prepare to flee. A band of robbers is coming to attack. -->
**Lewyn:** {scroll_all}
盗賊？　アグストリアの軍隊は
守ってくれないのか
<!-- lit: Robbers? Won't the armed forces of Agustria protect you? -->
<!-- speaker: Village Chief -->
**Civilian2:** {pause 16}この国は今､内乱状態で
我々の事なんて
かまってるひまはないのさ‖‖

いや､それどころか
盗賊をあやつっているのは
‖

アンフォニー王だってうわさも
あるくらいだよ
<!-- lit: [CAS] This country is now in a state of civil war, and about the likes of us, has no time to be bothering.
‖ No, far from that, the one manipulating the robbers
‖ is the King of Anphony, there is even a rumor to that effect. -->
‖

**Lewyn:** それはひどい話だな､よしわかった
俺がちょっくら出かけて
ヤツらを片づけてやるよ‖

そのかわり､礼はたっぷりとはずみなよ
<!-- lit: [CAS] That's an awful story; right, understood. I'll go out for a bit and clear those fellows {contempt} away for you.
‖ In exchange, splurge generously on the thanks. -->
<!-- speaker: Village Chief -->
**Civilian2:** {pause 16}あんた､またそんなホラをふいて
逃げるんならさっさと行きなよ
‖‖

わしらは､あんたの相手をしてるほど
ひまじゃないんだ
<!-- lit: [CAS] You {blunt}, again blowing such tall tales. If you're running away, go quickly.
‖ We [ARC] aren't so idle as to keep you {blunt} company. -->
‖

<!-- direction: Silvia's portrait loads on the right. -->
**Lewyn:** ちぇ､俺も信用ないな
まあ､いいか･･･
<!-- lit: [annoyed] I really have no credibility, huh. Well, never mind… -->
{right}{unload_portrait}{close_box}{play_sfx2b $E0}{pause 30}{play_song $47}{pause 16}\
@right Silvia
ちょっと､レヴィン！
あたしをおいてどこに行くのよ
<!-- lit: Hey, Lewyn! Leaving me behind, where are you going? {feminine} -->
{wait_press}
**Lewyn:** {scroll_all}
げっ､シルヴィア！
見つかっちまったか
<!-- lit: [CAS] [dismayed] Silvia! I've gone and been found, huh. -->
**Silvia:** {pause 16}なによ､人をさんざんもて遊んでおいて
用がなくなったら捨てるというの？
<!-- lit: What? {feminine} After thoroughly toying with a person {=Silvia}, once you have no more use for me, you will throw me away, you say? -->
{wait_press}
**Lewyn:** {scroll_all}
おいおい､人ぎきの悪いことを言うなよ
‖

おまえとはこの村で知り合って
二､三回いっしょに
メシをくっただけじゃないか‖

おまえは､旅の踊り子
俺は､吟遊詩人
ただそれだけの仲だと思うがな\
<!-- lit: [CAS] Hey, hey, don't say things that sound bad to people's ears.
‖ With you {direct}, we got acquainted in this village, and just ate a meal together two or three times, didn't we?
‖ You {direct} are a traveling dancer; I, a wandering singer. I think that is all our relationship is, though. -->
**Silvia:** {pause 16}だけどあたしの事を
かわいいって言ってくれた
あたし･･･うれしかったんだから･･･{wait_press}
<!-- lit: [CAS] But about me, you said that I'm cute. I… I was happy, you know… -->
**Lewyn:** {scroll_all}
それは俺のくちぐせでさ､
別に深い意味は･･･
おいおい･･･こんなとこで泣くなよ‖

ほら､みんなが集まってきたじゃないか
わかった､わかった､いっしょに来なよ
‖

ただ⅛し､少々荒っぽいことになるぜ
覚悟はいいか
<!-- lit: [CAS] That's just my habit of speech, you see, there's no particular deep meaning… Hey, hey… don't cry in a place like this.
‖ Look, everybody has gathered, haven't they. Understood, understood, come along with me.
‖ However, it will become a bit rough, I tell you. Are you prepared? -->
**Silvia:** {play_sfx2b $E0}{pause 30}{play_song $73}{pause 16}いいよ
あたし､荒っぽいことは大好き！
<!-- lit: Sure. I love rough things! -->
{wait_press}
**Lewyn:** {scroll_all}
ちっ､いま泣いてたと思ったら
もうわらってる
まるで子供みたいな娘だな･･･\
<!-- lit: [CAS] [annoyed] I thought she was crying just now, and she's laughing already. A girl just like a child… -->
**Silvia:** {pause 16}なんか言った？
<!-- lit: Did you say something? -->
{wait_press}
**Lewyn:** {scroll_all}
なんでもないよ！　さあ､行くぜ！
<!-- lit: It's nothing! Come on, let's go! -->
{wait_press}

## Erinys Reaches Agusta
<!-- trigger: Player phase; if Lewyn and Silvia have appeared -->
<!-- setting: EXT. AGUSTI — MAP -->

#### `ErinysGroupArrive`
<!-- box: DIALOGUE (224px, 3 rows) -->

@right Erinys
{font_0}あっ､あれがアグスティ城ね
ね､みんな､ひと休みしましょ
‖

街にいけばレヴィン王子の情報も
きけるかも知れないし
<!-- lit: [CAS] Ah, that's Agusta Castle, I see. {feminine} Say, everyone, let's take a bit of a rest.
‖ If we go to the town, we might be able to hear information about Prince Lewyn too, and… -->
{wait_press}

## Anphony Musters
<!-- trigger: Anphony phase; if Heirhein is seized -->

### Chagall and Macbeth
<!-- setting: INT. ANPHONY CASTLE — HALL -->

#### `AnphonySpawn1`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left ChagallCh03
@right Macbeth
<!-- speaker: Chagall -->
**ChagallCh03:** {font_0}バカ者め！　貴様が欲を出している間に
ハイラインが奪われたではないか！
‖

この不始末､
どう責任をとるつもりだ､マクベス！
<!-- lit: [RUD] Fool! While you {contempt} were being greedy, Heirhein has been taken, hasn't it!
‖ This blunder, how do you intend to take responsibility, Macbeth! -->
**Macbeth:** {pause 12}ひいいっ､
お許しください､シャガール様！
‖‖

今すぐ､
ヴォルツの傭兵軍団を出撃させます
<!-- lit: [POL] Eeek! Please forgive me [HON], Chagall-sama!
‖ Right away, I will have Waltz's sellsword legion sortie. -->
{wait_press}

### Waltz and Beowulf
<!-- setting: EXT. ANPHONY ROAD — MAP -->

#### `AnphonySpawn2`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Waltz
@right Beowulf
**Waltz:** {font_0}ちっ､出撃命令か
まあしかたねぇな
‖

だが俺達から行くこともあるまいよ
戦闘がはじまるまで
この場所で様子を見よう‖

おい､ベオ⅛ウルフ､貴様はどうする？
<!-- lit: [CAS] [annoyed] A sortie order, huh. Well, it can't be helped.
‖ But there is surely no need [ARC] for us to be the ones to go to them. Until the fighting starts, let's watch how things go at this spot.
‖ Hey, Beowulf, you {contempt}, what will you do? -->
**Beowulf:** {pause 16}今度ばか⅛りは､気が乗らねえなあ
あのマクベスとか言う野郎､気にくわねぇ
そろそろ別の雇い主でも探そうと思う{wait_press}
<!-- lit: [CAS] This time of all times, I'm not in the mood. That Macbeth or whatever he's called, that fellow {contempt}, I don't like him. I think it's about time to look for another employer or the like. -->
**Waltz:** {scroll_all}
好きにしな､俺たち傭兵は自由きまま
だれに仕えようとかまわねぇ
‖

今日は仲間でも明日は敵同士
それもまた面白いじゃねえか
<!-- lit: [CAS] Do as you like; we sellswords are free and unrestrained. Whoever we serve, we don't mind.
‖ Comrades today, enemies tomorrow. That too is interesting, isn't it. -->
**Beowulf:** {pause 16}そうだな
しか⅛しあんたとは戦いたくないぜ
俺じゃ､とても勝ち目はないからな{wait_press}
<!-- lit: That's so. But I don't want to fight you {blunt}. With me, there's no chance of winning at all, you see. -->
**Waltz:** {scroll_all}
ふっ､俺をやれるヤツはいねぇよ
この世界ひろしと言えどもな･･･
<!-- lit: [CAS] [wry] There's no fellow who can kill me. Wide though this world may be [ARC]… -->
{wait_press}

## Waltz Charges
<!-- trigger: Anphony phase, second group moves; if Anphony's units have fought Sigurd's -->
<!-- setting: EXT. ANPHONY ROAD — MAP -->

#### `WaltzCharge`
<!-- box: DIALOGUE (224px, 3 rows) -->

@right Waltz
{font_0}よーし､いよいよだ
野郎ども､一歩もひくんじゃねえぞ！
傭兵軍団の力を見せてやれ！！{wait_press}
<!-- lit: [CAS] Right, here it is at last. Fellows {rough}, don't you retreat even one step! Show them the strength of the sellsword legion!! -->

## Hiring Beowulf
<!-- trigger: Talk: anyone → Beowulf -->

### Hiring Beowulf: With the Money
<!-- trigger: Talk: anyone → Beowulf; if the talker has 10,000 gold -->

#### `BeowulfTalkSuccess`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Beowulf
{right}{open_box}{load_slot_portrait}\
**Beowulf:** 俺を雇いたいのか
それなら１００００ゴールドよこしな
‖

･･･よし､確かに受け取った
もらった金の分ぐらいは働いてやるぜ
<!-- lit: You want to hire me? In that case, hand over 10,000 gold.
‖ …Good, I've certainly received it. I'll work at least about as much as the money I got. -->
{wait_press}

### Hiring Beowulf: Without Money
<!-- trigger: Talk: anyone → Beowulf; if the talker has under 10,000 gold -->

#### `BeowulfTalkNoMoney`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@left Beowulf
{right}{open_box}{load_slot_portrait}\
**Beowulf:** 俺を雇いたいなら
１００００ゴールドよこしな
金をもってなきゃ､話にならねえ{wait_press}
<!-- lit: [CAS] If you want to hire me, hand over 10,000 gold. If you don't have money, there's nothing to talk about. -->

## Anphony Taken: The Envoy from Belhalla
<!-- trigger: Seize: Anphony -->
<!-- setting: INT. ANPHONY CASTLE — HALL -->

#### `AnphonySeized`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left YoungOifey
@right Sigurd
<!-- speaker: Oifey -->
**YoungOifey:** {font_0}シグルド様､
バーハラからフィラート卿がおみえです
<!-- lit: [POL] Sigurd-sama, Lord Firat has come [HON] from Belhalla. -->
‖

@swap left OldEmissary
**Sigurd:** これはフィラート卿
よくおいで下さいました
<!-- lit: [POL] Why, Lord Firat. How good of you to come [HON]. -->
‖

<!-- speaker: Envoy -->
**OldEmissary:** シグルドどの､ついにアグストリアと
全面戦争になりましたな
戦況はいかがですかな\
<!-- lit: [POL] Sigurd-dono, with Agustria at last all-out war has come about, hasn't it. How is the state of the war? {old-man speech} -->
**Sigurd:** {pause 16}なんとか戦っておりますが
苦労しております
<!-- lit: [POL] We are managing to fight somehow [HON], but we are having a hard time [HON]. -->
{wait_press}
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
ところでシグルドどの､
言いにくいことだが･･･
<!-- lit: By the way, Sigurd-dono, it is a hard thing to say, but… -->
**Sigurd:** {pause 16}はい､なんでしょう？
<!-- lit: [POL] Yes, what might it be? -->
{wait_press}
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
宮廷内には､あなたについての
よからぬうわさがあります
‖

あなたがレンスターのキュアン王子や
ノディオンのエルトシャン王とむすんで
王に反乱をくわだてているというのです‖

そのために､イザークの王子まで
かくまっていると･･･
<!-- lit: [POL] Within the court, regarding you {neutral}, there are ill [ARC] rumors.
‖ That you, allied with Prince Quan of Leinster and King Eldigan of Nordion, are plotting rebellion against the king, they say [SAY].
‖ And that to that end, even the prince of Isaach you are harboring… -->
**Sigurd:** {pause 16}え､そんなバカな！
いったい､誰がそんな事を･･･
<!-- lit: Eh, that's absurd! Who on earth, such a thing… -->
{wait_press}
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
レプトール公爵や､ランゴバルト卿です
<!-- lit: [POL] It is Duke Reptor, Lord Lombard, and such. -->
**Sigurd:** {pause 16}そうですか･･･あのお二人は
父を憎んでおられるから･･･
しか⅛し､それにしてもひどい事を･･･{wait_press}
<!-- lit: [POL] Is that so… Those two [HON] hate [HON] my father… But even so, such a terrible thing… -->
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
お二人は､クルト王子が
バイロン卿ばか⅛りを頼りにされるから
ねたんでおられるのです‖

王子が国王になられればお二人は
まちがいなく位を追われる
たぶん､不安なのでしょうな‖

いずれにしても
注意されたほうがよいですぞ
<!-- lit: [POL] The two [HON], because Prince Kurth relies on Lord Byron alone [HON], are jealous [HON].
‖ If the prince becomes king [HON], the two will without doubt be driven from their positions. Probably, they are uneasy, I suppose. {old-man speech}
‖ In any case, it would be good to be careful [HON], I tell you. {old-man speech} -->
**Sigurd:** {pause 16}わか⅛りました､ところでフィラート卿
イザークとの戦いは
まだ終わらないのですか{wait_press}
<!-- lit: [POL] Understood. By the way, Lord Firat, the war with Isaach, is it not yet over? -->
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
報告では､ほぼ片がついたようです
あなたのお父上もクルト殿下とともに
まもなく､凱旋されるでしょう\
<!-- lit: [POL] According to the report, it seems it is nearly settled. Your father [HON] too, together with His Highness Kurth, will soon be returning in triumph [HON]. -->
**Sigurd:** {pause 16}クルト様もご無事でなによりです
あの方には
まだ､お妃がいらっしゃらないから‖‖

もしもの事でもあれば
王家の血が絶えてしまうと
父はいつも心配しておりました‖
<!-- lit: [POL] Kurth-sama too being safe [HON] is good above all else. Since that person [HON] still has no consort [HON],
‖ if anything should happen, the blood of the royal house will die out: so my father was always worrying. -->

<!-- speaker: Envoy -->
**OldEmissary:** そうです､我々も早くお妃をと
申し上げているのですが･･･
<!-- lit: [POL] That's so; we too, "soon, a consort," have been saying [HON], but… -->
**Sigurd:** {pause 16}なにか理由でもあるのですか？
<!-- lit: [POL] Is there some reason or something? -->
{wait_press}
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
うむ･･･これは宮廷でも
一部の者しか知らない話ですが･･･
‖

王子は過去にある女性を深く愛されて
いまだに､その方を
忘れられないのだそうです\
<!-- lit: [POL] Mm… this is a story that, even at the court, only some of the people know, but…
‖ The prince, in the past, deeply loved [HON] a certain woman, and still, that person [HON], cannot forget, it is said [SAY]. -->
**Sigurd:** {pause 16}その方とは
なぜ結ばれなかったのですか
<!-- lit: [POL] With that person [HON], why was he not united? -->
{wait_press}
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy (the story begins) -->
それは･･･
あなたには何もかもお話ししましょう
二十年ほど前の事{play_sfx2b $E4}{wait_press}{play_song $62}{pause 15}{scroll}
<!-- lit: [POL] That is… To you {neutral}, everything I shall tell [HON]. It was a matter of some twenty years ago. -->

<!-- speaker: Envoy (Kurt and Sigyn) -->
王子はヴェルトマー公爵の美しい夫人･･･
つまり人の妻だった方に
恋をされてしまったのです‖

ヴェルトマー公爵は女グセの悪い方で
何人もの愛人がいました
王子はまじめな方だから‖

はじめは同情されていたのでしょうが
そのうちに､お二人とも
深く愛し合うようになって･･･‖

しか⅛し逆上したヴェルトマー公爵は
お二人を呪う手紙を残して自害され
‖

その結果､夫人もいたたまれなくなって
姿を消してしまわれた
名は確か･･･シギュンとか言いましたな\
<!-- lit: [POL] The prince, with the Duke of Velthomer's beautiful wife… that is, with a person [HON] who was another's wife, ended up falling in love [HON].
‖ The Duke of Velthomer was a person [HON] with bad habits with women, and had many mistresses. Because the prince is a serious person [HON],
‖ at first he was probably feeling sympathy [HON], but in time, the two [HON] both came to love each other deeply…
‖ However, the Duke of Velthomer, in a rage, left a letter cursing the two [HON] and killed himself [HON],
‖ as a result, the lady too could no longer bear it, and disappeared [HON]. Her name, if I recall… Sigyn or something she was called, I believe. {old-man speech} -->
**Sigurd:** {pause 16}･･･そんな事が･･･
では､アルヴィス卿の母上は･･･
<!-- lit: …Such a thing… Then, Lord Arvis's mother {-ue}… -->
{wait_press}
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
そうです
アルヴィスどのは七才くらいでしたかな
一度に両親をなくされ､哀れでした\
<!-- lit: [POL] That's so. Arvis-dono was about seven years old, wasn't he. Both parents lost [HON] at once, it was pitiable. -->
**Sigurd:** {pause 16}そうですか･･･
でも､哀れなのは王子も同じですね
そしてその夫人も･･･{wait_press}
<!-- lit: [POL] Is that so… But as for being pitiable, the prince is the same too, isn't he. And that lady too… -->
**OldEmissary:** {scroll_all}
<!-- speaker: Envoy -->
いや､これはつまらぬ事を申し上げた
宮廷のうわさ話など
武人であるあなたには用のない事でした‖

{font_0}どうか忘れて下さい
アグストリアとの戦いは
まだまだ続くでしょう‖

祖国へ凱旋される日を
楽しみにしておりますぞ
<!-- lit: [POL] No, I have said [HON] a trifling [ARC] thing. Court rumor stories and the like, to a man of war like you {neutral}, were of no concern.
‖ Please forget it. The war with Agustria will probably continue for a good while yet.
‖ The day you return in triumph [HON] to your homeland, I am looking forward to it [HON], I tell you. {old-man speech} -->
{wait_press}

## Mackily Turns; Chagall Deceives Erinys
<!-- act: Mackily -->
<!-- trigger: Mackily phase; if Anphony is seized -->

### Clement
<!-- setting: INT. MACKILY CASTLE — HALL -->

#### `MackilySpawn1`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@right Clement
{font_0}なに､アンフォニーまで制圧されただと
むむ･･･さては奴ら
アグストリアを征服するつもりか‖

こうなっては､戦うほかはない
シューターを配置につかせろ
‖

グランベル軍を
アグスティへ行かせてはならん！
<!-- lit: What, even Anphony has been overcome, you say?! Mm… so that's it, those fellows {contempt} intend to conquer Agustria.
‖ Now that it has come to this, there is nothing but to fight. Have the ballistae take their positions.
‖ The Grannvale army must not [ARC] be allowed to go to Agusta! -->
{wait_press}

### Erinys and Chagall
<!-- setting: INT. AGUSTI CASTLE — HALL -->

#### `MackilySpawn2`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Erinys
@right ChagallCh03
**Erinys:** {font_0}シャガール王
いつまで待てばよいのですか
‖

私たちは一刻も早く
レヴィン王子を探さねばならぬのです
‖

あなたが王子の居るところを
知っていると言うから
私たちはこの城にとどまっているのです\
<!-- lit: [POL] King Chagall, how long must we wait?
‖ We must [ARC] find Prince Lewyn as quickly as possible.
‖ Since you {neutral} say you know the place where the prince is, we are staying at this castle. -->
<!-- speaker: Chagall -->
**ChagallCh03:** {pause 16}いや､すまぬな
しか⅛し､ようやくわかった
‖‖

レヴィン王子はグランベルの軍隊に
とらわれているという事だ
やつらは､わが国を侵略し､‖

そのうえ関係のない人々まで
手当たり次第に捕まえて
処刑しているらしい‖

王子も奴等の本拠地､エバンスに囚われ
間もなく処刑されるという
早く助けねば危ないぞ‖
<!-- lit: No, I am sorry [ARC]. But at last it has become known.
‖ Prince Lewyn is held captive by Grannvale's armed forces, it is said [SAY]. Those fellows {contempt} invaded my country,
‖ and on top of that, even unrelated people, whomever they can lay hands on, they are seizing and executing, it seems.
‖ The prince too is imprisoned at their base, Evans, and will soon be executed, they say [SAY]. If he is not rescued [ARC] quickly, he is in danger. -->

**Erinys:** な､なんてこと･･･
わか⅛りました､今すぐエバンスにむかい
王子を助け出してきます‖

シレジアのラーナ王妃からは
他国との争いをさけよと言われましたが
やむをえません‖

グランベル軍は見つけしだい
攻撃いたします
<!-- lit: [POL] Wh-what a thing… Understood. I will head for Evans at once, and rescue the prince and come.
‖ From Queen Rahna of Silesse, I was told to avoid [ARC] conflict with other countries, but it cannot be helped.
‖ The Grannvale army, as soon as it is found, I will attack [HON]. -->
<!-- speaker: Chagall -->
**ChagallCh03:** {pause 16}おお､それは願ってもない
よろしく頼むぞ
<!-- lit: Oh, that is something not even wished for {idiom: more than hoped}. I am counting on you. -->
{wait_press}
**Erinys:** {scroll_all}
では､失礼します
<!-- lit: [POL] Then, excuse me. -->
{wait_press}

### Chagall Alone
<!-- setting: INT. AGUSTI CASTLE — HALL -->

#### `MackilySpawn3`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@right ChagallCh03
<!-- speaker: Chagall -->
{font_0}ふっ､行ったか･･･バカな女め･･･
よし､アグスティからも騎士団をだせ！
一気にけりをつけるのだ！！{wait_press}
<!-- lit: [wry] She's gone, has she… stupid woman {contempt}… Good, from Agusta too, send out the knightly order! We will settle it in one go!! -->

## Lewyn and Erinys
<!-- trigger: Talk: Lewyn → Erinys -->
<!-- setting: EXT. FIELD — MAP -->
<!-- direction: Afterwards Erinys joins Sigurd's army. -->

#### `LewynErinysTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Lewyn
@right Erinys
**Lewyn:** {font_0}フュリー！？
おまえ､こんなところで何をしてるんだ
<!-- lit: [CAS] Erinys?! You {direct}, what are you doing in a place like this? -->
**Erinys:** {pause 16}え？　あなたは･･･
ま､まさか　レヴィン王子？
･･･そんな姿で､どうしたのです？！{wait_press}
<!-- lit: [POL] Eh? You {neutral}… s-surely not, Prince Lewyn? …Looking like that, what has happened?! -->
**Lewyn:** {scroll_all}
ああ､この服か･･･
俺はいま旅の吟遊詩人をやってる
どうだい､にあってるだろ？\
<!-- lit: [CAS] Ah, these clothes… I'm now working as a wandering singer. How about it, it suits me, doesn't it? -->
**Erinys:** {pause 16}･･･でも､どうして･･･
‖‖

･････王子がエバンスに
とらわれているときいて
あわててやってきたのに･･･‖
<!-- lit: …But, why…
‖ …I heard that the prince was held captive at Evans, and came in a hurry, and yet… -->

**Lewyn:** 俺がエバンスにとらわれているだと？
だれがそんな事をいったんだ
<!-- lit: I'm held captive at Evans, you say? Who said such a thing? -->
**Erinys:** {pause 16}アグスティのシャガール王が･･･
<!-- lit: King Chagall of Agusta… -->
{wait_press}
**Lewyn:** {scroll_all}
ははーん､
フュリーおまえ､だまされたな
‖

すなおなのはいいが
それじゃ都会では暮らせないぜ
‖

へんにすれて
シルヴィアのようになっても困るけど･･･
<!-- lit: [CAS] Aha… Erinys, you {direct}, you were fooled.
‖ Being honest is fine, but like that, you can't live in the city.
‖ Though if you became oddly jaded, like Silvia, that would be trouble too… -->
**Erinys:** {pause 16}レヴィン様､シルヴィアって･･･
<!-- lit: Lewyn-sama, Silvia, you say… -->
{wait_press}
**Lewyn:** {scroll_all}
いや､その･･･まあ､いいさ
とにかく､なぜおまえがここにいる？
<!-- lit: No, that is… well, never mind. Anyway, why are you {direct} here? -->
**Erinys:** {pause 16}もちろん
王子をシレジアに連れ戻すためです
‖‖

王子が誰にも告げずに国をでて
もう二年ちかく､
ラーナ王妃はとても心配なさっています‖

どうか一緒におかえりください
<!-- lit: [POL] Of course, to take the prince back to Silesse.
‖ The prince, without telling anyone, left the country, and it is already nearly two years; Queen Rahna is very worried [HON].
‖ Please return together with me [HON]. -->
‖

**Lewyn:** 俺が帰れば､先王の遺言どおり
王位をつがねばならん
‖

しか⅛し､おじうえ達は
絶対､承知しないだろう
下手をするとこの国のように内乱になる‖

そうなれば
国民が一番つらい思いをするん⅛だぞ
王などは､なりたい者がなればいいんだ‖

おれは今の自由な暮らしが気に入ってる
王位をつぐなどまっぴらだ
‖

そんなものは､おじうえ達に
くれてやればいいんだよ
<!-- lit: [CAS] If I return, as per the late king's testament, I must [ARC] succeed to the throne.
‖ But my uncles {-ue} absolutely won't consent. If handled badly, it will become civil war, like this country.
‖ If that happens, it is the nation's people who will suffer the most, you know. As for king and such, those who want to become one can become one, that's fine.
‖ I like the present free life. Succeeding to the throne, no way.
‖ Such a thing, it's fine to hand it over to my uncles {-ue}. -->
**Erinys:** {pause 16}そうはまいりません
シレジア王家は
風神フォルセティの血を引く高貴な家柄‖‖

そして､その力を受け継いでいるのは
王子ただ一人なのです
‖

あなた以外に
シレジア王家をつげる方はいません
国民もみな､それを望んでいます‖

レヴィン様
･･･ラーナ様は泣いておられました
どうか･･･どうかお戻り下さい‖
<!-- lit: [POL] That will not do [HON]. The royal house of Silesse is a noble lineage of the blood of Forseti, the wind god.
‖ And the one who has inherited that power is the prince alone.
‖ Other than you {neutral}, there is no one [HON] who can succeed to the royal house of Silesse. The nation's people too, all of them, hope for that.
‖ Lewyn-sama… Rahna-sama was weeping [HON]. Please… please return [HON]. -->

**Lewyn:** フュリー･･･
おまえまで泣くことはないだろう
‖

かんべんしてくれよ
俺は女の涙によわいんだから
‖

わかったよ
でも､もう少しかんがえさせてくれ
決心がつけば母上のもとに帰るから\
<!-- lit: Erinys… there's no need for even you {direct} to cry, is there.
‖ Spare me, would you. I'm weak to women's tears, you see.
‖ All right. But let me think a bit more. When my resolve is set, I'll return to Mother {-ue}'s side. -->
**Erinys:** {pause 16}では､王子が戻られるまで
私もおそばに居させてください
‖‖

王子がご無事だったことは
部下達に伝えさせます
<!-- lit: [POL] Then, until the prince returns [HON], please let me too stay at your side [HON].
‖ That the prince is safe [HON], I will have my subordinates convey. -->
{wait_press}{play_sfx2b $E4}{scroll}

**Lewyn:** だめだと言ってもきかないだろうな
わかったよ､
{play_song $73}‖

俺はしばらくシグルド公子と共に行く
彼とは､なぜか気が合うんでね
それに奴の軍隊は美人が多い‖

フュリーも彼女達と友達になるといいよ
そしたら､もう少しは
あかぬけるかもしれないぜ\
<!-- lit: [CAS] Even if I say no, you won't listen, I suppose. All right.
‖ I'll go for a while with Young Lord Sigurd. With him, somehow, I get along, you see. Besides, that guy's army has many beauties.
‖ It would be good if Erinys too became friends with those girls. Then maybe you'd be a bit more polished, I tell you. -->
**Erinys:** {pause 16}はい･･･
<!-- lit: Yes… -->
{wait_press}
**Lewyn:** {scroll_all}
おいおい､冗談だよ
本気にするな
‖

まったくフュリーは気まじめなんだから､
･･･おまえは誰にも負けないほど可愛いさ
今のままで十分だよ\
<!-- lit: [CAS] Hey, hey, it's a joke. Don't take it seriously.
‖ Honestly, Erinys is the earnest type, you see… you {direct} are so cute you lose to no one. Just as you are now is sufficient. -->
<!-- direction: Erinys joins, and her four riders fly away. -->
**Erinys:** {pause 16}は､はい･･･あ､いえ･･･
<!-- lit: Y-yes… ah, no… -->
{wait_press}

## Mackily Taken
<!-- trigger: Seize: Mackily -->
<!-- setting: INT. MACKILY CASTLE -->

#### `MackilySeized`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Sigurd
@right YoungOifey
**Sigurd:** {font_0}よし､マッキリーは制圧した
次はいよいよ王都アグスティだ
<!-- lit: Good, Mackily has been overcome. Next, at last, the royal capital, Agusta. -->
<!-- speaker: Oifey -->
**YoungOifey:** {pause 16}はい､シグルド様
でもアグスティにはまだ
大軍が残っているとの情報もあります‖‖

どうかお気をつけて
<!-- lit: [POL] Yes, Sigurd-sama. But there is also information that at Agusta a great army still remains.
‖ Please be careful [HON]. -->
‖

**Sigurd:** うむ､そうだな､シャガールの事だ
いったい何をたくらんでいるか･･･
<!-- lit: Mm, that's so; this is Chagall, after all. Just what is he plotting… -->
{wait_press}

## Agusta: Chagall, Manfroy and Sandima
<!-- act: Agusta -->
<!-- trigger: Agusta phase; if Mackily is seized -->

### The Plot Behind the War
<!-- setting: INT. AGUSTI CASTLE — HALL -->

#### `AgustiSpawn1`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left ChagallCh03
@right Zane
<!-- speaker: Chagall -->
**ChagallCh03:** {font_0}なにっ､マッキリーまで落とされただと？
ザイン､こうなってはしかたない
貴様は残りの全軍をひきいて出陣せよ！\
<!-- lit: [RUD] What?! Even Mackily has been taken, you say? Zane, now that it has come to this, it can't be helped. You {contempt}, lead the entire remaining army and go forth to battle [ARC]! -->
**Zane:** {pause 16}はぁ､しか⅛し･･･
<!-- lit: Er, yes, but… -->
{wait_press}
**ChagallCh03:** {scroll_all}
<!-- speaker: Chagall -->
つべこべいわず､はやく行け！！
<!-- lit: [RUD] Without quibbling, go quickly!! -->
@swap right PortraitDialogueManfroy
シャガールよ､みぐるしいぞ
なにも､まだ負けたわけではあるまいに
<!-- lit: Chagall {imperious}, this is unseemly. It is surely not [ARC] the case that you have lost yet, after all. -->
{wait_press}
**ChagallCh03:** {scroll_all}
<!-- speaker: Chagall -->
きさまはマンフロイ！
‖

ぐぐっ･･･
貴様の言うとおりにしていたらこの様だ
いったいどうしてくれる！\
<!-- lit: [RUD] You {contempt}, it's Manfroy!
‖ [groan] Doing as you {contempt} said, this is the state! How on earth will you make up for this! -->
**Manfroy:** {pause 16}ふっふっふ､わしはただ
王がじゃまなら殺せと言ったまでだ
‖‖

すべては､おまえの野心からでたこと
そうではないかの
<!-- lit: [smug] I [ARC] only said, if the king is in the way, kill him.
‖ Everything came out of your {direct} designs. Is it not so, hm? {old-man speech} -->
‖

<!-- speaker: Chagall -->
**ChagallCh03:** くそっ､シグルドの軍が
ここまで強いとはおもわなかった･･･
‖

マンフロイ､おしえてくれ､
俺はいったいどうすればよいのだ
<!-- lit: [RUD] Damn it, that Sigurd's army would be this strong, I did not think…
‖ Manfroy, tell me. What on earth should I {rough} do? -->
**Manfroy:** {pause 16}まだ､方法はある
‖‖

いざというときは､あの小僧､
地下牢にとらえてあるエルトシャンを
利用すればよい‖

奴のいうことならシグルドとて､
きかぬ訳にはいかぬだろうよ
‖

今のうちにあやつに
わびでもいれておくのだな
<!-- lit: There is still a way.
‖ When the moment comes, that brat, Eldigan whom you have caught in the dungeon, use him, that will do.
‖ If it's the word of that fellow, even Sigurd cannot but [ARC] listen, I'd say.
‖ While there is still time, to that fellow {contempt}, you should put in an apology or the like, I suppose. -->
‖

<!-- speaker: Chagall -->
**ChagallCh03:** そ､そうだな
エルトシャンなら助けてくれるだろう
わかった､そうしよう‖
<!-- lit: Y-yes, that's right. If it's Eldigan, he will surely help. Understood, I will do so. -->

{unload_portrait}{close_box}
**Manfroy:** {play_sfx2b $E0}{pause 30}{play_song $7A}{pause 80}ふっ､バカめ･･･
<!-- lit: [wry] Fool {contempt}… -->
‖

@left Sandima
マンフロイ大司教､
クルト王子の殺害､
たしかに見とどけました\
<!-- lit: [POL] Archbishop Manfroy, the killing of Prince Kurth, I have certainly witnessed to the end. -->
**Manfroy:** {pause 16}そうか､あやつら､
面白いように動いてくれる
‖‖

われらが宿敵､ナーガの一族も
残るはあのおいぼれ一人
ヤツがくたばるのも､時間の問題じゃ‖

あとは暗黒神さえ復活できれば､
われらが世になる･･･
<!-- lit: I see. Those fellows {contempt; =Kurth's assassins}, they move amusingly for us.
‖ Our sworn foes, Naga's clan too, what remains is that old dotard {contempt; =Azmur} alone. That fellow's dying {coarse} too is [ARC] a matter of time. {old-man speech}
‖ After that, if only the dark god can be resurrected, it will be our world… -->
‖

**Sandima:** アルヴィス様は大司教の申し入れを
承知されたのですか？
<!-- lit: [POL] Arvis-sama, the Archbishop's proposal, has he accepted [HON]? -->
**Manfroy:** {pause 16}きかぬ訳にはいくまい
奴の体にはロプトウスの血が流れておる
‖‖

もしその事がもれれば､奴は捕らえられ
暗黒神の一族として火あぶりの刑となる
‖

あの気位のたかい男が
そんな事をがまんできるものか
<!-- lit: He cannot but [ARC] listen. In that fellow's {contempt} body flows [ARC] the blood of Loptyr.
‖ If that matter leaks, that fellow {contempt} will be seized, and as one of the clan of the dark god will be sentenced to burning at the stake.
‖ That proud man, such a thing, could he endure it? -->
‖

**Sandima:** では､国王を裏切り
自らが皇帝になると･･･
<!-- lit: Then, betraying the reigning king, he himself will become emperor… -->
**Manfroy:** {pause 16}うむ･･･だが､それだけでは足りぬ
‖‖

ロプトウス神が転生するためには､
アルヴィスと･･･もう一人､
･･･あの女の娘が必要なのだ･･･{wait_press}{play_sfx2b $E0}\
<!-- lit: Mm… but that alone is not enough [ARC].
‖ For the god Loptyr to be reincarnated, Arvis and… one more… that woman {=Sigyn}'s daughter is needed… -->

### Zane Rides Out
<!-- setting: EXT. AGUSTI — MAP -->

#### `AgustiSpawn2`
<!-- box: DIALOGUE (224px, 3 rows) -->

@right Zane
出撃だ！
祖国のために死ねることを､誇りと思え！
<!-- lit: Sortie! Think it an honor that you can die for the homeland! -->
{wait_press}

## Agusta Taken
<!-- trigger: Seize: Agusta -->

### The Knight Ring
<!-- trigger: Seize: Agusta; if Lachesis joined, and Eve, Eva and Alva alive -->
<!-- setting: INT. AGUSTI CASTLE — HALL -->

#### `EndingKnightRing`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Yves1
@right Lachesis
<!-- speaker: Eve -->
**Yves1:** {font_0}ラケシス様
私達はノディオンに帰りますが､
姫様におわたししたいものがあります‖

これはナイトリングといって
騎士以外の者でも
再移動ができるようになる魔法のうでわ‖

きっと姫様のお役に立つ⅛でしょう
では､どうかお元気で！
<!-- lit: [POL] Lachesis-sama, we will return to Nordion, but there is something we want to hand over [HON] to my lady {hime-sama}.
‖ This is called a Knight Ring, and is a magic bracelet by which even people other than knights become able to move again.
‖ It will surely be of use [HON] to my lady {hime-sama}. Then, please be well [HON]! -->
{wait_press}

### Eldigan's Terms
<!-- setting: INT. AGUSTI CASTLE — HALL -->

#### `Ending`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left YoungOifey
@right Sigurd
<!-- speaker: Oifey -->
**YoungOifey:** {font_0}シグルド様､シャガール王は重傷ですが
まだ生きておられる様です
王宮の司祭が手当をしているとの事です\
<!-- lit: [POL] Sigurd-sama, King Chagall is gravely wounded, but still alive, it seems [HON]. The palace priests are treating him, it is said [SAY]. -->
**Sigurd:** {pause 16}戦場からシャガール王を
助け出したものがいたときいたが
いったい誰なのだろう{wait_press}{left}{scroll_all}
<!-- lit: I heard that someone rescued King Chagall from the battlefield, but who on earth could it be, I wonder. -->

@swap left EldiganCh01
<!-- speaker: Eldigan -->
俺だ､シグルド
･････俺が王を助け出した
アグスティの王族は､もはや彼しかいない‖

たとえどんな人間だろうと
俺にとっては主君である事にちがいない
死なすわけにはいかぬ\
<!-- lit: It's me, Sigurd. …I rescued the king. Of the royalty of Agusta, there is no longer anyone but him.
‖ No matter what kind of person he may be, to me he is my liege; of that there is no doubt. I cannot let him die [ARC]. -->
**Sigurd:** {pause 16}あっ､エルトシャン！？
無事だったのか！
‖‖

よかった､捕らえられたときいたから
探していたんだ
<!-- lit: Ah, Eldigan?! You were safe?!
‖ Thank goodness, since I heard you were captured, I was looking for you. -->
‖

<!-- speaker: Eldigan -->
**EldiganCh01:** ああ､なんとかな
しか⅛しシグルド､これはどういうことだ？
‖

王都アグスティは
きさまの軍によって制圧され
‖

きくところによると､各地の城は
グランベルから役人が派遣されて
まるで属国あつかいだという‖

アグストリアは俺の知らぬ間に
グランベルによって占領されたのか？
‖

シグルド､返答次第では
おまえとて容赦はしないぞ！
<!-- lit: Yes, somehow. But Sigurd, what is the meaning of this?
‖ The royal capital Agusta, by your {contempt} army, has been overcome,
‖ and from what I hear, to the castles of each region, government officials have been dispatched from Grannvale, and it is treated just like a vassal state, they say [SAY].
‖ Agustria, while I did not know [ARC], has been occupied by Grannvale?
‖ Sigurd, depending on your answer, even you {direct} [ARC] I will give no quarter! -->
**Sigurd:** {pause 16}すまない､エルトシャン
その事については
私も､ふにおちないんだ‖‖

だが国王は､
きみをのぞくアグストリアの諸公が
わが国に敵対した事は事実だから‖

治安の維持のためにも､
しばらく､この地にとどまるよう
私に命じられた‖

エルトシャン､
たのむ､一年だけ待ってくれ
‖

一年あれば平和も回復され
アグストリアとの関係も
修復されるだろう‖

そうすれば､われらは国に戻る
国王も私にそう約束された
<!-- lit: I am sorry, Eldigan. About that matter, I too, it doesn't sit right {idiom: can't accept it}.
‖ But the reigning king, since it is a fact that the various lords of Agustria, excluding you {familiar}, were hostile to our country,
‖ also for the maintenance of public order, I should remain in this land for a while: so he commanded [HON] me.
‖ Eldigan, I beg you, wait just one year.
‖ If there is one year, peace will also be restored, and relations with Agustria too will be repaired, probably.
‖ If that is so, we [ARC] will return to our country. The reigning king also promised [HON] me so. -->
‖

<!-- speaker: Eldigan -->
**EldiganCh01:** そうか･･･きさまがそこまで言うなら
信用するしかなかろう
わかった･･･一年だな‖

よし､それまでは北のマディノ城で
シャガール王をお守りしよう
‖

俺のクロスナイツも
ちょうどシルベールの砦に
駐留しているし､‖

その気になれば
グランベル軍などいつでも撃破できる
‖

もし､きさまが約束を破れば
その時は俺も本気で戦うぞ！
わかっているだろうな､シグルド！\
<!-- lit: I see… If you {contempt} go so far as to say that, there is nothing but to trust, probably [ARC]. Understood… one year, is it.
‖ Good, until then, at Madino Castle in the north, I will guard [HON] King Chagall.
‖ My Cross Knights too are, as it happens, stationed at the stronghold of Sylvale, and
‖ if I have a mind to, the Grannvale army and the like I can smash at any time.
‖ If you {contempt} break the promise, then I too will fight in earnest! You do understand, don't you, Sigurd! -->
**Sigurd:** {pause 16}むろんだ､私はきみを裏切りはしない
信用してくれ､エルトシャン
<!-- lit: Of course. I will not betray you {familiar}. Trust me, Eldigan. -->
{wait_press}

## Talks
<!-- act: Byplay -->
<!-- trigger: Talk command -->

### Talk Dew-Lachesis
<!-- trigger: Talk: Dew → Lachesis; if unmarried -->
<!-- setting: EXT. FIELD — MAP -->

#### `DewLachesisTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Dew
@right Lachesis
**Dew:** {font_0}ラケシスさん､探していたんだよ
面白い剣を見つけたから､
ラケシスさんにあげようと思ってさ\
<!-- lit: [CAS] Lachesis-san, I was looking for you. Because I found an interesting sword, I thought I'd give it to Lachesis-san, you know. -->
**Lachesis:** {pause 16}まあ､本当､変わった剣ね
初めて見るものだけど･･･
<!-- lit: My, truly, an unusual sword, isn't it. {feminine} It's a thing I'm seeing for the first time, but… -->
{wait_press}
**Dew:** {scroll_all}
盗賊の剣ってところさ
これで悪い奴らをやっつけてよ
<!-- lit: [CAS] It's about what you'd call a thief's sword. With this, beat the bad fellows {contempt}, okay. -->
**Lachesis:** {pause 16}うれしいけど･･･でも､
私がいただいてもいいのか⅛しら？
デューは使わないの？{wait_press}
<!-- lit: I'm glad, but… still, may I receive [HON] it, I wonder? {feminine} Dew, will you not use it? -->
**Dew:** {scroll_all}
いいって､気にしないでよ
おいらが使ったところで､
あんまり意味がないんだ･･･‖

へへ､まあとにかく､役に立つ剣だよ！
じゃあねっ
<!-- lit: [CAS] It's fine, I tell you, don't mind it. Even if I {boyish} used it, there wouldn't be much meaning…
‖ [cheeky] Well, anyway, it's a useful sword! See you. -->
{wait_press}

### Talk Deirdre-Ethlyn
<!-- trigger: Talk: Deirdre → Ethlyn -->
<!-- setting: EXT. FIELD — MAP -->

#### `DeirdreEthlynTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Ethlyn
@right Deirdre
**Ethlyn:** {font_0}ディアドラ様､おけがはありませんか？
兄上は､お姉さまのことを､
とても心配していました\
<!-- lit: [POL] Deirdre-sama, is there no injury [HON]? Elder brother {-ue} was very worried about elder sister {-sama}. -->
**Deirdre:** {pause 16}エスリン様･･･
ありがとう
わたしなら大丈夫です‖‖

わたしは
シグルド様と一緒にいられることが
うれしいのです‖
<!-- lit: [POL] Ethlyn-sama… thank you. As for me, I am fine.
‖ I am happy that I can be together with Sigurd-sama. -->

**Ethlyn:** あなたのような､やさしい人に愛されて
兄上は幸せですね
<!-- lit: [POL] Loved by a gentle person like you {neutral}, elder brother {-ue} is happy, isn't he. -->
**Deirdre:** {pause 16}エスリン様､
あなたに差し上げたいものがあります
どうぞこれをお持ち下さい{wait_press}
<!-- lit: [POL] Ethlyn-sama, there is something I would like to give [HON] to you {neutral}. Please take this [HON]. -->
**Ethlyn:** {scroll_all}
えっ･･･あっ､これは光の剣！？
･･･こんな大事なものを
私にくださるのですか？\
<!-- lit: [POL] Eh… ah, this is the sword of light?! …Such an important thing, you will give [HON] it to me? -->
**Deirdre:** {pause 16}はい､少しはお役にたつと思います
<!-- lit: [POL] Yes, I think it will be of a little use [HON]. -->
{wait_press}
**Ethlyn:** {scroll_all}
ありがとう､ディアドラ様！
私の宝物にいたします！
<!-- lit: [POL] Thank you, Deirdre-sama! I will make [HON] it my treasure! -->
{wait_press}

### Talk Quan-Finn
<!-- trigger: Talk: Quan → Finn; after Heirhein is seized -->
<!-- setting: EXT. FIELD — MAP -->

#### `QuanFinnTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Quan
@right Finn
**Quan:** {font_0}フィン､この戦いは
アグストリアの騎士が相手だ
今までのような蛮族とはちがう‖

これまでの武器では､
苦戦はまぬがれぬだろう､
この槍をおまえにやろう\
<!-- lit: Finn, in this battle, Agustria's knights are the opponent. They are different from the barbarians up to now.
‖ With the weapons up to now, a hard fight cannot be avoided, probably [ARC]; this lance, I will give to you {direct}. -->
**Finn:** {pause 16}これは､勇者の槍･･･
この槍をいただいてもよいのですか？
<!-- lit: [POL] This is… the hero's lance… Is it all right to receive [HON] this lance? -->
{wait_press}
**Quan:** {scroll_all}
おまえは､私の部下であるだけでなく
レンスターに仕えてくれる大切な騎士だ
この戦いで失うわけにはいかない‖

私が今してやれるのは､これくらいだが
受け取ってほしい
<!-- lit: You {direct} are not only my subordinate, but an important knight who serves Leinster. I cannot afford to lose you in this battle.
‖ What I can do now is about this much, but I want you to accept it. -->
**Finn:** {pause 16}ありがとうございます
キュアン様
<!-- lit: [POL] Thank you very much, Quan-sama. -->
{wait_press}

### Talk Sigurd-Lewyn
<!-- trigger: Talk: Sigurd → Lewyn; after Lewyn and Silvia appear -->
<!-- setting: EXT. FIELD — MAP -->

#### `SigurdLewynTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Sigurd
@right Lewyn
**Sigurd:** {font_0}きみがレヴィン？
村人を助けてくれたそうだね
ありがとう､礼を言う‖

旅の吟遊詩人ときいたが
魔法が使えるとはおどろきだね
<!-- lit: You {familiar} are Lewyn? I hear you helped the villagers [SAY]. Thank you, I give thanks.
‖ I heard you were a wandering singer, but that you can use magic is surprising. -->
**Lewyn:** {pause 16}{font_0}まあね､魔法も芸のうちさ
ふーん､あんたがシグルド公子か
‖‖

わざわざ
よその国までおしかけて戦争するとは
よっぽどヒマらしいな‖
<!-- lit: [CAS] Well, yeah; magic too is part of the act. Hmm, you {blunt} are Young Lord Sigurd, huh.
‖ Going out of the way, forcing your way even into another country, to make war, it seems you are very idle {emphatic}. -->

**Sigurd:** {font_0}きみは怒っているようだね
<!-- lit: You {familiar} seem to be angry. -->
**Lewyn:** {pause 16}当たり前だ､ちょっとは
働いてる者の身にもなってみろ
‖‖

ドンパチやるのは勝手だが
俺達は迷惑なんだよ！
<!-- lit: [CAS] Of course; try being, even a little, in the position of people who are working.
‖ Going bang-bang {slang: fighting} is your own business, but to us it's a nuisance! -->
‖

**Sigurd:** {font_0}すまない､確かにその通りだ
この国の人々には
申し訳ないと思っている\
<!-- lit: I am sorry; indeed, it is just as you say. To the people of this country, I think I am without excuse. -->
**Lewyn:** {pause 16}口先だけならなんとでも言えるさ
本当に悪いと思っているなら
今すぐ国に帰ったらどうだ{wait_press}
<!-- lit: If it's only at the tip of the mouth {idiom: mere lip service}, you can say anything. If you really think it bad, how about returning to your country right now? -->
**Sigurd:** {scroll_all}
{font_0}そうだな･･･わかった
みんなに相談してみよう
<!-- lit: That's true… All right. I'll try talking it over with everyone. -->
**Lewyn:** {pause 16}{font_0}おいおい､本気なのか
<!-- lit: Hey, hey, are you serious? -->
{wait_press}
**Sigurd:** {scroll_all}
{font_0}もちろんだ､
私もずっとかんがえていた
きみに言われてやっと決心がついたよ‖

戦争はやめる
シャガール王と話し合ってみるよ
<!-- lit: Of course; I too had been thinking about it all along. Being told by you {familiar}, I finally made up my mind.
‖ The war, I will stop. I'll try talking it out with King Chagall. -->
**Lewyn:** {pause 16}{font_0}あの男に何を言ってもムダさ
‖‖

グランベルが兵を引き上げれば
協力した住民をかたっぱしから
処刑するだろう‖

あんたはそれでもいいのか
<!-- lit: No matter what you say to that man, it's useless {emphatic}.
‖ If Grannvale withdraws its troops, he will probably execute the inhabitants who cooperated, one after another.
‖ Are you {blunt} fine even with that? -->
‖

**Sigurd:** {font_0}それは･･･しか⅛し･･･
<!-- lit: That is… however… -->
**Lewyn:** {pause 16}{font_0}ははは､もういいよ
やっぱりあんたは思っていた通りの人だ
俺も協力させてもらうぜ{wait_press}
<!-- lit: Hahaha, that's enough now. After all, you {blunt} are just the person I had thought you were. Let me cooperate too. -->
**Sigurd:** {scroll_all}
{font_0}え？　きみはいったい･･･
<!-- lit: Eh? Who on earth are you {familiar}… -->
**Lewyn:** {pause 16}俺はただの旅人･･･吟遊詩人さ
<!-- lit: I'm just a traveler… a wandering singer. -->
{wait_press}

### The Sentry in the Mountains
<!-- trigger: Sigurd's unit next to the mountain sentry; if Heirhein is seized and Anphony is not -->
<!-- setting: EXT. EASTERN MOUNTAINS — MAP -->

#### `MountainArmorTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

{left}{load_unit1_portrait}\
@right Soldier2
{font_0}ふぁ～､こんな山んなかに一人なんて
やってらんないぜ
‖

いくらこの先に
わが軍の誇るシューター･･･むっ！
{wait_press}人の気配！！{play_sfx2b $C0}{pause 15}{left}{unload_portrait}
**Soldier2:** {scroll}
気のせいか････
<!-- lit: [CAS] {yawn} Being alone in the middle of mountains like this, I can't stand it.
‖ No matter that just ahead of here is the ballista our army prides itself on… Hm! Someone's presence!! Is it just my imagination… -->
{wait_press}

### Talk Beowulf-Lachesis
<!-- trigger: Talk: Beowulf → Lachesis; if unmarried; after Anphony is seized -->
<!-- setting: EXT. FIELD — MAP -->

#### `BeowulfLachesisTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Beowulf
@right Lachesis
**Beowulf:** {font_0}へぇー､
あんたがノディオンのお姫さまか
<!-- lit: [CAS] Huh, you {blunt} are the princess {hime-sama} of Nordion, huh. -->
**Lachesis:** {pause 16}失礼な方ね､あなたは誰なの！
<!-- lit: What a rude person [HON]. Who are you {neutral}! {feminine} -->
{wait_press}
**Beowulf:** {scroll_all}
{font_0}おっ､これはすまねぇ
俺はベオ⅛ウルフっていうしがない傭兵さ
<!-- lit: [CAS] Oh, sorry about that. I'm a humble sellsword called Beowulf. -->
**Lachesis:** {pause 16}{font_0}それでわたしに何かご用なの？
<!-- lit: And so, do you have some business [HON] with me? {feminine} -->
{wait_press}
**Beowulf:** {scroll_all}
{font_0}ああ､一言だけ言っておきたくてな
戦争は遊びじゃないんだ
‖

あんたみたいな
ヒヨッコにうろうろされては
俺達が迷惑する‖

お姫さまならお姫さまらしく
お城で大人しくしていなよ
<!-- lit: Yeah, I wanted to say just one thing. War isn't a game.
‖ Having a fledgling like you {blunt} wandering around is a nuisance to us.
‖ [CAS] If you're a princess {hime-sama}, act like a princess {hime-sama} and stay quietly in the castle. -->
**Lachesis:** {pause 16}{font_0}まあっ､そんなことを
あなたに言われるすじあいはないわ！
大きなおせわでしょ{wait_press}
<!-- lit: Well! Such a thing, I have no reason to be told by you {neutral}! {feminine} That's big meddling {idiom: none of your business}, isn't it. -->
**Beowulf:** {scroll_all}
{font_0}ふふっ､さすがはエルトシャンの妹だ
気だけは強いようだな
<!-- lit: [amused] As expected of Eldigan's younger sister. Your spirit, at least, seems strong. -->
**Lachesis:** {pause 16}{font_0}え？　･･･にいさまをごぞんじなの
<!-- lit: Eh? …You know [HON] my elder brother {-sama}? {feminine} -->
{wait_press}
**Beowulf:** {scroll_all}
{font_0}ああ､ヤツとは昔からの付き合いだ
おまえのことも頼まれていたから､
こんなおせっかいをしている\
<!-- lit: Yeah, I go back a long way with that guy. Because I had been asked to look out for you {direct} too, I am meddling like this. -->
**Lachesis:** {pause 16}{font_0}あっ､そうだったの･･･
ごめんなさい
<!-- lit: Ah, so that's how it was… {feminine} I'm sorry. -->
{wait_press}
**Beowulf:** {scroll_all}
{font_0}まあいいさ
よし､少しばか⅛り戦い方を教えてやろう
これもエルトシャンのためだ\
<!-- lit: Well, never mind. All right, I'll teach you a little about how to fight. This too is for Eldigan's sake. -->
**Lachesis:** {pause 16}{font_0}はい､お願いします！！
<!-- lit: [POL] Yes, please!! -->
{wait_press}

### Talk Alec-Silvia
<!-- trigger: Talk: Alec → Silvia; if unmarried; after Anphony is seized -->
<!-- setting: EXT. FIELD — MAP -->

#### `AlecSilviaTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Alec
@right Silvia
**Alec:** {font_0}おっ､あんたがシルヴィアか
うーん､いいね､可愛いよ
<!-- lit: Oh, you {blunt} are Silvia, huh. Mmm, nice, you're cute. -->
**Silvia:** {pause 16}{font_0}へぇー､ここの人達って
カタブツばか⅛りかと思ってたけど､
まともな男もいたんだ{wait_press}
<!-- lit: [CAS] Huh, I thought the people here were nothing but stiffs {emphatic}, but there was a normal guy too. -->
**Alec:** {scroll_all}
{font_0}そうさ､まともなのは俺だけだな
俺､あんたみたいな子､大好きだぜ
<!-- lit: That's right, the normal one is only me. I really like girls like you {blunt}. -->
**Silvia:** {pause 16}{font_0}ありがとう
<!-- lit: Thanks. -->
{wait_press}
**Alec:** {scroll_all}
{font_0}ヒマができたらゆっくり話がしたい
いいだろ
<!-- lit: [CAS] When we get some free time {emphatic}, I want to have a leisurely talk. That's all right, isn't it? -->
**Silvia:** {pause 16}{font_0}うん､あたしの踊りもみせてあげるね
‖‖

誰にも見せていない特別のヤツ､
ちょっと恥ずか⅛しいけど
あんたなら見せたげる‖
<!-- lit: [CAS] Yeah, I'll show you my dance too.
‖ A special one I haven't shown anyone; it's a bit embarrassing, but if it's you {blunt}, I'll show it to you. -->

**Alec:** {font_0}そ､そうか･･･楽しみにしてるぜ･･･
<!-- lit: [CAS] I-is that so… I'll be looking forward to it… -->
{wait_press}

### Talk Silvia-Sigurd
<!-- trigger: Talk: Silvia → Sigurd; after Anphony is seized -->
<!-- setting: EXT. FIELD — MAP -->

#### `SilviaSigurdTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Silvia
@right Sigurd
**Silvia:** {font_0}きゃー､シグルド様だわ！！
<!-- lit: [CAS] Eek! It's Sigurd-sama!! {feminine} -->
**Sigurd:** {pause 16}{font_0}あれ？　きみは踊り子？
ここは戦場だぞ､
危険だから城に戻りなさい{wait_press}
<!-- lit: Huh? You {familiar} are a dancer? This is a battlefield; it's dangerous, so go back to the castle. -->
**Silvia:** {scroll_all}
{font_0}シグルド様､あたしのこと知らないの？
あたしシルヴィアでーす
シルヴィって呼んでもいいよ\
<!-- lit: [CAS] Sigurd-sama, you don't know me? {feminine} [POL] I'm Silviaaa. [CAS] You can call me Silvi. -->
**Sigurd:** {pause 16}{font_0}･･･すまないが
子供の相手をしているヒマはないんだ
いい子だから帰りなさい{wait_press}
<!-- lit: …I'm sorry, but I don't have free time {emphatic} to keep a child company. Be a good girl and go home. -->
**Silvia:** {scroll_all}
{font_0}ムッ･･･
このセクシーなあたしを
子供だと思ってる‖

シグルド様ったら意外に
つまんない男かもしんない･･･
<!-- lit: [CAS] Hmph… He thinks this sexy {emphatic} me is a child.
‖ Sigurd-sama might surprisingly be a boring man… -->
**Sigurd:** {pause 16}{font_0}おいおい､きこえてるよ
<!-- lit: [CAS] Hey, hey, I can hear you. -->
{wait_press}
**Silvia:** {scroll_all}
{font_0}まあいいわ
あたしは戦場に咲いた花だもの
散るときはパアーっと散ってあげる\
<!-- lit: Well, never mind. {feminine} I'm a flower that bloomed on the battlefield, after all. When I scatter, I'll scatter in a big burst for you. -->
**Sigurd:** {pause 16}{font_0}まいったな､この子は･･･
<!-- lit: I'm at a loss, this girl… -->
{wait_press}

### Talk Erinys-Sigurd
<!-- trigger: Talk: Erinys → Sigurd; after Lewyn talks to Erinys -->
<!-- setting: EXT. FIELD — MAP -->

#### `ErinysSigurdTalk`
<!-- box: DIALOGUE (224px, 3 rows) -->

@left Erinys
@right Sigurd
**Erinys:** {font_0}あなたがシグルド様？
<!-- lit: You {neutral} are Sigurd-sama? -->
**Sigurd:** {pause 16}{font_0}ああ､そうだが､きみは？
<!-- lit: Yes, I am; and you {familiar}? -->
{wait_press}
**Erinys:** {scroll_all}
{font_0}シレジアの騎士､フュリーです
レヴィン王子をお守りするため
しばらくご一緒させていただきます\
<!-- lit: [POL] I am Erinys, a knight of Silesse. In order to protect [HON] Prince Lewyn, I will accompany [HON] you for a while. -->
**Sigurd:** {pause 16}{font_0}レヴィン王子？
いったい何のことだ
<!-- lit: Prince Lewyn? What on earth is this about? -->
{wait_press}
**Erinys:** {scroll_all}
{font_0}レヴィン様は
シレジア王家の正当なる後継者
‖

風の聖戦士､
セティ様の力を受け継ぐ方です
<!-- lit: [POL] Lewyn-sama is the legitimate [ARC] successor of the Silesse royal house,
‖ the one [HON] who inherits the power of the holy warrior of wind, Ced-sama. -->
**Sigurd:** {pause 16}{font_0}えっ､あのレヴィンが！？
そうか･･･なにかあるとは思っていたが
シレジアの王子だったとはな‖‖

でもなぜ吟遊詩人なんかに･･･
<!-- lit: Eh, that Lewyn?! I see… I had thought there was something to him, but to think he was a prince of Silesse.
‖ But why a wandering singer of all things… -->
‖

**Erinys:** {font_0}いろいろと､いきさつはあるのですが
私の口からは申し上げられません
しばらくそっとしておいて下さい\
<!-- lit: [POL] There are various circumstances, but I cannot tell [HON] you from my own mouth. Please leave him alone for a while. -->
**Sigurd:** {pause 16}{font_0}わかった
彼とは今までどおり付き合おう
‖‖

フュリー､ペガサスナイトのきみが
協力してくれるなら大助か⅛りだ
どうか､よろしくたのむ‖
<!-- lit: Understood. I will keep company with him just as before.
‖ Erinys, if you {familiar}, a Pegasus Knight, will cooperate with us, it is a great help. Please, I'm counting on you. -->

**Erinys:** {font_0}はい､おまかせ下さい！
<!-- lit: [POL] Yes, please leave [HON] it to me! -->
{wait_press}

## Events

### Arden Finds a Ring
<!-- trigger: Reaches: the ring tile (Arden); once -->
<!-- setting: EXT. FIELD — MAP -->

#### `ArdenPursuitRing`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right Arden
{font_0}･･･ああ､さびしい･････
俺はこんなに固くて強いのに､
みんなで俺をバカにして･･･‖

せめてアレクみたいに再攻撃できれば
もう少しは働けるのになぁ･･･
‖

そしたら俺にも
彼女ができるかもしれんのになぁ･･･
ハァ･･･男はつらいぜ‖

ん？　何だこの古びたうでわは？
なにか魔法のうでわみたいだが､
ちょっとつけてみよう‖

ん･･･むむ･･･！
な､なんだこの感じは！
おおっ､俺にも追撃の力が･･･{wait_press}
<!-- lit: …Ah, I'm lonely… Even though I'm this tough and strong, everyone makes a fool of me…
‖ If only I could attack again like Alec, I could do a bit more work…
‖ [CAS] Then maybe even I could get a girlfriend… [sigh]… It's tough being a man.
‖ [PLN] Hm? What is this worn-out bracelet? It looks like some kind of magic bracelet, but let's try putting it on for a bit.
‖ Hm… mmm…! Wh-what is this feeling! Oh! Even I have the power of pursuit… -->

### Chulainn in the Arena
<!-- trigger: Enters castle: Evans, Heirhein, Anphony, Mackily or Nordion, after beating Chulainn in the arena -->
<!-- setting: INT. ALLEY -->
<!-- direction: Afterwards Chulainn joins and is placed at the castle. -->

#### `ChulainnRecruitment`
<!-- box: DIALOGUE_WITH_BG (240px, 3 rows) -->

@left Chulainn
{right}{open_box}{load_slot_portrait}\
**Chulainn:** {font_0}･･･今まで一度も
敗れたことがない俺を倒すとは･･･
おまえ･･･いったい何者なのだ‖

おまえの戦いには気迫がこもっていた
たぶん､なにか信じるもののために
戦っているのだろう‖

俺は今まで金のためだけに戦ってきた
･･･････だが､お前を見て､
それもむなしくなった‖

よければ､俺もお前達とともに戦いたい
何か大きな目的のために
この剣を使いたいのだ{wait_press}
<!-- lit: …To defeat me, who had never once been defeated up to now… You {direct}… who on earth are you?
‖ Your {direct} fighting was filled with spirit. Probably, you are fighting for something you believe in.
‖ Up to now, I have fought only for money. …But, seeing you {direct}, that too has become empty.
‖ If it's all right, I too want to fight together with you {direct} all. I want to use this sword for some great purpose. -->

## Villages and Civilians
<!-- trigger: Visit: villages -->

### Village (Bargain Band)
<!-- trigger: Visit: the Bargain Band village -->

#### `VillageBargainBand`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianYoungWoman
<!-- speaker: Young Woman -->
助けてくれてありがとう
お礼に私の大切なものをあげるわ
‖

ほら､きれいなうでわでしょ
これを付けてると､お店のおじさんが
サービスしてくれるのよ{wait_press}
<!-- lit: Thank you for saving us. As thanks, I'll give you something precious to me. {feminine}
‖ [CAS] Look, it's a pretty bracelet, isn't it. When you're wearing this, the man at the shop gives you a discount. -->

### Village 1: Clement's Staff
<!-- trigger: Visit: village 1; opens when Lewyn and Silvia appear -->

#### `Village1`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianOldMan
<!-- speaker: Old Man -->
{font_0}マッキリーの領主､
クレメント司祭には気をつけなされ
‖

あの男はスリープの杖という
魔法の聖杖をもっていてのぉ
‖

下手に近づくと､ねむらされて
身動きが取れなくなってしまうぞ
<!-- lit: Beware [ARC] the lord of Mackily, Father Clement.
‖ That man holds a magic holy staff called the Sleep staff. {old-man speech}
‖ If you approach carelessly, you will be put to sleep and become unable to move. -->
{wait_press}

### Village 2: The Late King
<!-- trigger: Visit: village 2 -->

#### `Village2`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianOldMan
<!-- speaker: Old Man -->
{font_0}アグストリアの先王は立派な方じゃった
しか⅛し突然､死んでしまわれて
わしらは途方にくれておる‖

あと継ぎがあのシャガール王子だけでは､
この国もそう長くはないのぉ
‖

できることなら､エルトシャン様に
王になってほしいのじゃが･･･
<!-- lit: [ARC] The late king of Agustria was a fine person [HON]. However, he suddenly died [HON], and we are at a loss.
‖ With only that Prince Chagall as successor, this country too will not last long. {old-man speech}
‖ If it were possible, we want Eldigan-sama to become king, but… -->
{wait_press}

### Village 3: Eldigan Is Too Honest
<!-- trigger: Visit: village 3 -->

#### `Village3`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianWoman
<!-- speaker: Townswoman -->
{font_0}エルトシャン王はまじめすぎるのです
だから､シャガール王なんかに
とらわれて･･･‖

おねがいします
エルトシャン様を､お助け下さい
<!-- lit: [POL] King Eldigan is too earnest. That is why he was taken prisoner by the likes of King Chagall…
‖ Please. Please save [HON] Eldigan-sama. -->
{wait_press}

### Village 4: The Witch Hunts
<!-- trigger: Visit: village 4 -->

#### `Village4`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianYoungMan
<!-- speaker: Young Man -->
暗黒神⅛ロプトウスの血族が
まだ生き延びてるって､本当かな？
‖

アグスティやマッキリーみたいな
大きな街じゃ､毎年たくさんの人が､
‖

魔人狩りという名のもとに
火あぶりになって殺されてる
別に罪人でもないのにひどい話だぜ{wait_press}
<!-- lit: [CAS] That the blood kin of the dark god Loptyr are still surviving, is it true, I wonder?
‖ In big towns like Agusta and Mackily, every year many people,
‖ under the name of "demon-hunting", are burned at the stake and killed. Even though they aren't even criminals, it's a terrible thing. -->

### Village 5: Macbeth
<!-- trigger: Visit: village 5 -->

#### `Village5`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right Civilian2
<!-- speaker: Villager -->
{font_0}アンフォニーの領主のマクベスは
金に汚いおとこでね
今までもさんざんわしらを苦しめた‖

あんなやつ､死んじまえばいいんだ！
<!-- lit: Macbeth, the lord of Anphony, is a man who is dirty about money. Up to now too, he has made us suffer severely.
‖ [CAS] A guy like that, he ought to just die! -->
{wait_press}

### Village 6: Mystletainn
<!-- trigger: Visit: village 6 -->

#### `Village6`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right Civilian2
<!-- speaker: Villager -->
{font_0}ノディオンのエルトシャン王は
伝説の十二人の聖戦士の一人
勇者ヘズルの末裔です‖

あの方がもつ魔剣ミストルティンは
シアルフィのティルフィング､
イザークのバルムンクと共に､‖

世界最強のつるぎなのです
<!-- lit: [POL] King Eldigan of Nordion is a scion of one of the twelve holy warriors of legend, the hero Hodr.
‖ The demon sword Mystletainn that that person [HON] bears is, together with Chalphy's Tyrfing and Isaach's Balmung,
‖ the strongest sword in the world. -->
{wait_press}

### Village 7: Gossip
<!-- trigger: Visit: village 7 -->

#### `Village7`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianWoman
<!-- speaker: Townswoman -->
{font_0}ちょっと､あんた､どう思う？
‖

ノディオンのエルトシャン王と
妹のラケシス姫､兄妹にしちゃあ
仲が良すぎると思わないかい？‖

あたしら､いつもうわさしているのさ
え？　そんなにヒマなのかって？
なんだい！　わるかったね！！{wait_press}
<!-- lit: [CAS] Hey, you {blunt}, what do you think?
‖ King Eldigan of Nordion and his younger sister Princess {hime} Lachesis, for a brother and sister, don't you think they're too close?
‖ We're always gossiping about it. Eh? Are we that idle {emphatic}, you say? What! Well, sorry about that!! -->

### Village 8: War
<!-- trigger: Visit: village 8 -->

#### `Village8`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianWoman
<!-- speaker: Townswoman -->
戦争はいやだねぇ
いつも泣くのは女や子供さ
あんたも早く恋人の処に帰ってやりなよ{wait_press}
<!-- lit: [CAS] War is hateful, isn't it. The ones who always cry are women and children. You {blunt} too, hurry back to your lover. -->

### Village (Armorslayer)
<!-- trigger: Visit: the Armorslayer village -->

#### `VillageArmorslayer`
<!-- box: macroMapDialogue (224px, 3 rows) -->

@right CivilianOldMan
<!-- speaker: Old Man -->
{font_0}ほぉ～､これはよくきてくれたのぉ
ほうびにこの剣をやろう
‖

これはざんてつの剣といってな
固いよろいでも切り裂くことができる
不思議な剣じゃ‖

もし､おまえさんが使えなければ
中古屋にでも売ると良い､
良い金になるぞ{wait_press}
<!-- lit: [ARC] Oh-ho, well, it is good of you to come. As a reward, I will give you this sword.
‖ This is called the Armorslayer, a wondrous sword that can slice through even hard armor.
‖ If you {direct} cannot use it, it is good to sell it to a secondhand shop or the like; it will fetch good money. -->

## Battle Quotes
<!-- trigger: Combat -->

### Battle Lewyn-Erinys
<!-- trigger: Combat: Lewyn vs Erinys -->

#### `LewynErinysBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Erinys
{font_0}レヴィン王子！？
まさか､そんなはずが･･･
<!-- lit: Prince Lewyn?! Surely not, that cannot be… -->
{wait_press}

### Battle Erinys-Chagall
<!-- trigger: Combat: Erinys vs Chagall -->

#### `ErinysChagallBattleQuote`
<!-- box: SET_PRECOMBAT_DIALOGUE (160px, 3 rows) -->

@left ChagallCh03
@right Erinys
<!-- speaker: Chagall -->
**ChagallCh03:** {font_0}ふふふ､きさまか･･･
ようやく気付いたようだな
バカな女め！\
<!-- lit: [RUD] [smug] You {contempt}, is it… You seem to have finally realized. Stupid woman! -->
**Erinys:** {pause 16}{font_0}シャガール！　よくもだましたわね
あなただけは許せない
覚悟しなさい！！{wait_press}
<!-- lit: Chagall! How dare you deceive me. {feminine} You {neutral} alone I cannot forgive. Prepare yourself!! -->

### Battle Lachesis-Chagall
<!-- trigger: Combat: Lachesis vs Chagall -->

#### `LachesisChagallBattleQuote`
<!-- box: SET_PRECOMBAT_DIALOGUE (160px, 3 rows) -->

@left ChagallCh03
@right Lachesis
<!-- speaker: Chagall -->
**ChagallCh03:** {font_0}くっ､おまえはエルトシャンの妹だな
わしに刃向かうとは､どういうつもりだ
<!-- lit: [gritted] You {direct} are Eldigan's younger sister. To turn your blade against me [ARC], what do you intend? -->
**Lachesis:** {pause 16}{font_0}あなたを王などとは思いません！
はやく兄上を返しなさい！！
<!-- lit: [POL] I do not think of you {neutral} as any king! [PLN] Give back my elder brother {-ue} at once!! -->
{wait_press}

### Battle Lachesis-Elliot
<!-- trigger: Combat: Lachesis vs Elliot -->

#### `LachesisElliotBattleQuote`
<!-- box: SET_PRECOMBAT_DIALOGUE (160px, 3 rows) -->

@left ElliotCh02
@right Lachesis
<!-- speaker: Elliot -->
**ElliotCh02:** {font_0}ラケシス姫､
いいかげんにあきらめたらどうだ
俺の妻になるなら命だけは助けてやるぞ\
<!-- lit: Princess {hime} Lachesis, how about giving up already? If you become my wife, I will spare your life at least. -->
**Lachesis:** {pause 16}{font_0}よらないで！　汚らわしい！！
あなたの妻になるくらいなら
死んだ方がましです！{wait_press}
<!-- lit: Don't come near! Vile!! [POL] Rather than become your {neutral} wife, it is better to die! -->

### Battle Beowulf-Waltz
<!-- trigger: Combat: Beowulf vs Waltz -->

#### `BeowulfWaltzBattleQuote`
<!-- box: SET_PRECOMBAT_DIALOGUE (160px, 3 rows) -->

@left Waltz
@right Beowulf
**Waltz:** {font_0}ふっ､ベオ⅛ウルフか
俺と戦うには少し早すぎたようだな
<!-- lit: [wry] Beowulf, is it. It seems it was a bit too early for you to fight me. -->
**Beowulf:** {pause 16}{font_0}ああ､確かにな･･･だが俺も傭兵だ
命じられたからにはしかたねぇ･･･
<!-- lit: Yeah, indeed… but I too am a sellsword. [CAS] Since I've been ordered, there's no help for it… -->
{wait_press}

### Battle Lewyn-Macbeth
<!-- trigger: Combat: Lewyn vs Macbeth -->

#### `LewynMacbethBattleQuote`
<!-- box: SET_PRECOMBAT_DIALOGUE (160px, 3 rows) -->

@left Macbeth
@right Lewyn
**Macbeth:** {font_0}な､なんだおまえは･･･
<!-- lit: Wh-what are you {direct}… -->
**Lewyn:** {pause 16}{font_0}おまえがマクベスか？
おまえは王として失格のようだ
あきらめるんだな･･･{wait_press}
<!-- lit: You {direct} are Macbeth? You {direct} seem disqualified as a king. Give up… -->

### Battle Elliot
<!-- trigger: Combat: Elliot vs anyone -->

#### `ElliotBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right ElliotCh02
<!-- speaker: Elliot -->
{font_0}げっ･･･
なぜグランベル軍がここに！
‖

こうなったら
まとめて片付けてやる！
<!-- lit: [dismayed]… Why is the Grannvale army here!
‖ If it's come to this, I'll finish you all off together! -->
{wait_press}

### Battle Philip
<!-- trigger: Combat: Philip vs anyone -->

#### `PhilipBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Philip
{font_0}グランベルめ･･･
私が生きているかぎり､
ハイライン城へは行かせぬ！{wait_press}
<!-- lit: Damn Grannvale… As long as I live, I will not let [ARC] you go to Heirhein Castle! -->

### Battle Bordo
<!-- trigger: Combat: Bordo vs anyone -->

#### `BordoBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Bordo
{font_0}なにっ､グランベル軍だと！？
くそう･･･どいつもこいつも
役たたずどもめ！‖

こうなったら､ワシが相手だ！
<!-- lit: [RUD] What, the Grannvale army, you say?! Damn it… every last one of them, good-for-nothings!
‖ If it's come to this, I [ARC] am your opponent! -->
{wait_press}

### Battle Macbeth
<!-- trigger: Combat: Macbeth vs anyone -->

#### `MacbethBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Macbeth
{font_0}ま､まさか､グランベルか！？
くそっ､傭兵どもめ
いくら払ったと思っておる！‖

ううっ･･･こうなったら
私が相手だ！
<!-- lit: [RUD] S-surely not, Grannvale?! Damn it, those sellswords, how much do they think [ARC] I paid them!
‖ [PLN] [groan]… If it's come to this, I am your opponent! -->
{wait_press}

### Battle Waltz
<!-- trigger: Combat: Waltz vs anyone -->

#### `WaltzBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Waltz
{font_0}これも仕事だ､悪く思うなよ
<!-- lit: This too is a job; don't think ill of me. -->
{wait_press}

### Battle Beowulf
<!-- trigger: Combat: Beowulf vs anyone -->

#### `BeowulfBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Beowulf
{font_0}おまえにうらみはないが
･･･これも生きて行くためだ
<!-- lit: I have no grudge against you {direct}, but …this too is in order to go on living. -->
{wait_press}

### Battle Clement
<!-- trigger: Combat: Clement vs anyone -->

#### `ClementBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Clement
{font_0}くそっ､侵略者め！
･･･かくなる上は､このワシが
相手になってくれるわ！{wait_press}
<!-- lit: [RUD] Damn it, invaders! [PLN] [ARC] …Now that it has come to this, I myself shall be your opponent! -->

### Battle Zane
<!-- trigger: Combat: Zane vs anyone -->

#### `ZaneBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Zane
{font_0}おのれグランベルめ･･････
こうなったら武人の意地だ！
まとめて片付けてくれるわ！{wait_press}
<!-- lit: Curse you [ARC], Grannvale… If it's come to this, the pride of a man of war is at stake! I shall finish [ARC] you all off together! -->

### Battle Erinys
<!-- trigger: Combat: Erinys vs anyone -->

#### `ErinysBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right Erinys
{font_0}グランベルの騎士よ
レヴィン王子を返しなさい！！
<!-- lit: Knights of Grannvale, give back Prince Lewyn!! -->
{wait_press}

### Battle Chagall
<!-- trigger: Combat: Chagall vs anyone -->

#### `ChagallBattleQuote`
<!-- box: SET_BATTLE_OR_DEATH_QUOTE (160px, 3 rows) -->

@right ChagallCh03
<!-- speaker: Chagall -->
{font_0}ちっ･･･あなどるなよ
きさまなどに
わしがたおせるものか{wait_press}
<!-- lit: [annoyed]… Don't underestimate me. As if the likes of you {contempt} could defeat me [ARC]. -->

## Deaths
<!-- trigger: Defeated -->

### Death Elliot
<!-- trigger: Defeated: Elliot -->

#### `DeathQuote/Gen1EnemyNPC/ElliotCh02`
<!-- box: battle/death quote (160px, 3 rows) -->

@right ElliotCh02
<!-- speaker: Elliot -->
{font_0}ちくしょう･･･なぜいつも
エルトシャンばか⅛りが･･･
<!-- lit: [RUD] Damn it… why is it always only Eldigan… -->
{pause 200}\

### Death Philip
<!-- trigger: Defeated: Philip -->

#### `DeathQuote/Gen1EnemyNPC/Philip`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Philip
{font_0}ボルドー様･･･
･･･お許しください･･･
<!-- lit: [POL] Bordo-sama… …please forgive [HON] me… -->
{pause 200}\

### Death Bordo
<!-- trigger: Defeated: Bordo -->

#### `DeathQuote/Gen1EnemyNPC/Bordo`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Bordo
{font_0}うう･･･ワシの城が･･････
<!-- lit: [groan]… My [ARC] castle… -->
{wait_press}

### Death Macbeth
<!-- trigger: Defeated: Macbeth -->

#### `DeathQuote/Gen1EnemyNPC/Macbeth`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Macbeth
{font_0}ぐふっ･･･なんで私が･･･
<!-- lit: [groan]… Why me… -->
{pause 200}\

### Death Waltz
<!-- trigger: Defeated: Waltz -->

#### `DeathQuote/Gen1EnemyNPC/Waltz`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Waltz
{font_0}ま､まさか･･･
俺を倒せる奴がいるとは･･･
<!-- lit: S-surely not… that there is someone who can defeat me… -->
{pause 200}\

### Death Beowulf
<!-- trigger: Defeated: Beowulf -->

#### `DeathQuote/Gen1EnemyNPC/Beowulf`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Beowulf
{font_0}うっ･･･ついてねえな･･･！
<!-- lit: [CAS] [groan]… I'm out of luck…! -->
{pause 200}\

### Death Clement
<!-- trigger: Defeated: Clement -->

#### `DeathQuote/Gen1EnemyNPC/Clement`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Clement
{font_0}くっ･･･おぼえておれ･･･
<!-- lit: [gritted]… Remember [ARC] this… -->
{pause 200}\

### Death Erinys
<!-- trigger: Defeated: Erinys -->

#### `DeathQuote/Gen1EnemyNPC/Erinys`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Erinys
{font_0}ああ･･･ラーナ様･･･
お許し下さい･･･
<!-- lit: [POL] Ah… Rahna-sama… please forgive [HON] me… -->
{pause 200}\

### Death Zane
<!-- trigger: Defeated: Zane -->

#### `DeathQuote/Gen1EnemyNPC/Zane`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Zane
{font_0}くっ･･･
これでアグストリアも
おわりか･････{pause 200}\
<!-- lit: [gritted]… With this, is Agustria too at its end… -->

### Death Chagall
<!-- trigger: Defeated: Chagall -->

#### `DeathQuote/Gen1EnemyNPC/ChagallCh02`
<!-- box: battle/death quote (160px, 3 rows) -->

@right ChagallCh03
<!-- speaker: Chagall -->
{font_0}ううっ･･･ま､まってくれ
･･･いのちだけは･･･
<!-- lit: [groan]… W-wait… my life, at least… -->
{pause 200}\

## Appendix — Unused Scripts
<!-- trigger: Not played -->

### Battle Lewyn-Erinys: Another Version
<!-- trigger: Not played -->

#### `UnusedLewynErinysBattleQuote`
<!-- box: battle/death quote (160px, 3 rows) -->

@right Erinys
{font_0}あっ､あなたはまさか･･･
レヴィン様！？
<!-- lit: Ah, you {neutral} are… surely not… Lewyn-sama?! -->
{wait_press}

### "Phew, I'm Tired"
<!-- trigger: Not played -->

#### `UnusedTired`
<!-- box: map/default (224px, 3 rows) -->

<!-- speaker: Unit -->
{left}{open_box}{load_unit1_portrait}{font_0}はー､つかれた
<!-- lit: Phew, I'm tired. -->
{wait_press}
