[中文](README.md) ｜ [English](README.en.md) ｜ **日本語**

> **西儒耳目資シリーズ**：**拼音方案 siqyin-pinyin-xiruermuzi** ｜ [字音検索 xiruermuzi-ziyin](https://github.com/SiqYin/xiruermuzi-ziyin) ｜ [明末漢語拼音入力方式 mingmohanyu-shurufa](https://github.com/SiqYin/mingmohanyu-shurufa)

# 西儒耳目資拼音方案

**siqyin-pinyin-xiruermuzi**

## 1. 概要

『西儒耳目資』は、明末に来華した宣教師ニコラ・トリゴー（Nicolas Trigault、金尼閣）が編纂した、漢字音をローマ字で表記する音韻資料である。当時の官話の声母・韻母・声調を記録しており、近代漢語音韻の研究における重要な文献である。本方案は、この書に記された音韻体系を対象とし、UntPhesoca（phesoca）「AWs-343『西儒耳目資』音系」による国際音標文字（IPA）の転写に基づいて、原書の表記を体系的で対応関係の明示された拼音方案として整理したものであり、音韻研究、文献整理および資料への注記に資することを目的とする。

方案例図（概要と表記規則）：

![西儒耳目資拼音方案の概要](images/scheme-overview.ja.png)

![表記規則](images/scheme-rules.ja.png)

本方案の主な特徴は次のとおりである。

1. 声母は21（ゼロ声母を含む）、韻母は62（舒声45、入声17）である。
2. 声調は陰平・陽平・上声・去声・入声の五声で、それぞれ 1、2、3、4、5 の数字を音節の末尾に付して表す。
3. 入声はさらに韻尾 `-q` によって声門閉鎖音 [ʔ] を示す。
4. 原書の `oei` は拼音列で `uei` とし、韻母 `ao` は `au` とする（`iao` は `iau`、`yao` は `yau`、以下同様）。
5. ゼロ声母の斉歯韻・合口韻は普通話漢語拼音と同様の原理で `y`、`w` で始める。`yi`、`wu` は保持し、例外は `yiuq`（玉・欲）で、`yuq` と並存する。`yun`、`yué` などは `iun`、`iué` と書かない。`ium` のゼロ声母形は `yung` と書く：ここでは [juŋ] の `u` が `y`（`yu`）と混同されない（`yiuq`／`yuq` と同様）ため、理論上は `yiung` となるが、`yiung`／`yung` は対立しないので `yung` と簡略化する。

## 2. 声調

西儒耳目資の声調は陰平・陽平・上声・去声・入声の五声であり、原書では韻母の上に声調記号を付す。本方案では順に 1 から 5 までの数字を音節末に付す。入声は声調番号 5 に加え、韻母の後に `q` を付して声門閉鎖尾を示す。

| 声調 | 原書の声調記号 | 調値 | 声調番号 | 例 |
|---|---|---|---|---|
| 陰平（清平） | ¯（ā） | 44 | 1 | 西 si1 |
| 陽平（濁平） | ˆ（â） | 21 | 2 | 秦 cin2 |
| 上声 | ˋ（à） | 53 | 3 | 古 gu3 |
| 去声 | ´（á） | 35 | 4 | 大 da4 |
| 入声 | ˘（ă） | 23 | 5 | 八 baq5 |

## 3. 声母

ゼロ声母を含め21個である。原書では `c̹` が [ts]、`c̹͑` が [tsʰ]、`ch` が [tʂ]、`c͑h` が [tʂʰ]、`g` が [ŋ]、`x` が [ʂ]、`h` が [x]、`v` が [ʋ]、`j` が [ɻ]、`Ø` がゼロ声母を表す。

| 西儒耳目資原表記 | Unt 転写（IPA） | 拼音 | 例 |
|---|---|---|---|
| p | p | b | 八 baq、白 béq、報 bau、奔 buen |
| p͑ | pʰ | p | 破 po、漂 piau、平 ping |
| t | t | d | 東 dung、大 da、多 do、當 dang、刀 dau |
| t͑ | tʰ | t | 通 tung、天 tién、土 tu、抬 tai、堂 tang、湍 tuon |
| k | k | g | 古 gu、襟 gin、更 geng、國 guéq、江 giang、光 guang |
| k͑ | kʰ | k | 空 kung、開 kai、客 kéq、去 kyu、群 kyun、口 keu |
| m | m | m | 謀 meu、名 ming、廟 miau、夢 mung、木 muq |
| n | n | n | 難 nan、年 nién、念 nién |
| g | ŋ | ng | 甌 ngeu、恩 ngen、危 nguei |
| c̹ | ts | z | 自/紫 zy、在 zai、走 zeu、坐 zo、作 zoq、盡 zin |
| c̹͑ | tsʰ | c | 秦 cin、千 cién、清 cing、次 cy、存 cun、愁 ceu |
| ch | tʂ | zh | 中 zhung、州 zheu、主 zhû、竹 zhuq、正 zhîng、磚 zhuén |
| c͑h | tʂʰ | ch | 長 chang、川 chuén、齒 chî、出 chûq、陳 chîn、成 chîng、唇 chûn |
| f | f | f | 方 fang、浮 feu、扶 fu、風 fung、非 fi、肥 fi、費 fi |
| s | s | s | 西 si、三 san、掃 sau、索 soq、心 sin、肅 suq |
| x | ʂ | sh | 書 shû、誰 shui、少 shau、山 shan、身 shîn、十 sheq |
| h | x | h | 喉 heu、下 hia、賢 hién、休 hieu、回 huei、懷 huai、火 huo、懸 hyuén |
| l | l | l | 流 lieu、龍 lung、蘭 lan、落 loq、立 liq、連 lién |
| v | ʋ | v | 微 vi、無 vu、文/問 vuen、望 vang |
| j | ɻ | r | 人 rîn、如 rû、入/日 req、熱 réq、然 rén、肉 ruq |
| Ø | ∅ | 零聲母 y-/w-/∅ | 依 yi、延 yén、欲/玉 yiuq、月 yuéq、圓 yuén、雲 yun、二 yl、為 wei、斡 woq、勇 yung |

## 4. 韻母

韻母は62個で、舒声45個、入声17個である。「原表記」欄は原書の小韻から声調記号を除いた表記である。韻尾 `m` は [ŋ]、`n` は [n] に対応する。同一の IPA 韻母に対して声母の条件により複数の原表記がある場合は、同じ欄に併記した。

### （1）舒声

| 原表記（声調記号を除く） | Unt 転写（IPA） | 拼音表記（ゼロ声母形を含む） | 例 |
|---|---|---|---|
| `a` | a | a | 大 da |
| `ai` | aj | ai | 再 zai、開 kai、抬 tai |
| `an` | an | an | 三 san、山 shan、蘭 lan、難 nan |
| `ao` | aw | au | 報 bau、刀 dau、考 kau、掃 sau、少 shau |
| `am` | aŋ | ang | 當 dang、常 chang、方 fang、望 vang、堂 tang |
| `i` | i | i（零聲母 yi） | 西 si、幾 gi、旗 ki、微 vi；依 yi；非/肥/費 fi |
| `in` | in | in（零聲母 yin） | 秦 cin、心 sin、今 gin、盡 zin、鱗 lin；吟 yin |
| `im` | iŋ | ing（零聲母 ying） | 情 cing、清 cing、名/明 ming、平 ping、旌 zing；盈 ying |
| `ia` | ja | ia（零聲母 ya） | 下 hia、架 gia |
| `iai` | jaj | iai（零聲母 yai） | 皆 giai |
| `iao`（l の後は `eao`） | jaw | iau（零聲母 yau） | 蕭 siau、漂 piau、孝 hiau、廟/渺 miau、眺 tiau；腰/遙 yau；聊 liau |
| `iam`（l の後は `eam`） | jaŋ | iang（零聲母 yang） | 江 giang、相 siang；仰 yang；良 liang |
| `ieu` | jəw | ieu（零聲母 yeu） | 流/留 lieu、求 kieu、救 gieu、休/朽 hieu、囚 cieu、岫 sieu；悠 yeu |
| `ie`（舒声） | jɛ | ié（零聲母 yé） | 夜 yé、野 yé；些 sié |
| `ien` | jɛn | ién（零聲母 yén） | 堅/見 gién、天 tién、年 nién、千 cién、連 lién、面 mién、賢 hién；延/言/顏/眼 yén |
| `ium` | juŋ | iung（零聲母 yung） | 窮/傾 kiung；勇/擁 yung |
| `u` | u | u（零聲母 wu） | 古 gu、扶 fu、無 vu、土 tu、路 lu；烏 wu |
| `ui`／`uei`／`oei` | uj~wəj | ui／uei（零聲母 wei） | 水 shui、眉 mui；歸 guei、回 huei、危 nguei；為 wei |
| `un`／`uen`／`en`（v の後）／`oen`（h の後） | un~wən | un／uen（零聲母 wen） | 存 cun、敦 dun；奔 buen、文/問 vuen、昆/困 kuen、分 fuen、門 muen；溫 wen |
| `um` | uŋ | ung | 東 dung、通 tung、中 zhung、風 fung、夢 mung、龍/隴 lung |
| `uai`／`oai`（原表記の声母 h・x） | waj | uai（零聲母 wai） | 懷 huai；乖 guai、快 kuai、外 wai |
| `uam`／`oam` | waŋ | uang（零聲母 wang） | 光 guang；汪/王 wang |
| `ua`／`oa` | wa | ua（零聲母 wa） | 花/華/化 hua、耍 shua、蛙 wa、瓜 gua、誇 kua、瓦 wa、寡 gua、卦/掛 gua、髽/撾 zhua |
| `uan`／`oan` | wan | uan（零聲母 wan） | 還/環/緩/患 huan、關/慣 guan、頑/彎/灣/碗/腕 wan |
| `uem` | wəŋ | ueng（零聲母 weng） | 肱 gueng、鞃 kueng、礦 gueng |
| `uo` | wɔ | uo（零聲母 wo） | 火 huo、過 guo；渦 wo |
| `uon` | wɔn | uon（零聲母 won） | 官/觀 guon、亂 luon、湍 tuon；剜 won |
| `uen`（ch・c͑h・x・j の後）／`oan`（x の後） | wɛn | uén（零聲母 wén） | 川 chuén、磚/轉 zhuén；栓 shuén |
| `iụ` | y | yu | 懼 gyu、去 kyu、漁/與/譽/雨 yu |
| `iun` | yn | yun（gyun／kyun／yun） | 君 gyun、群 kyun、雲/運 yun |
| `o` | ɔ | o | 多 do、破 po、坐 zo |
| `en`（ch・c͑h・x・j・v 以外） | ən | en | 恩 ngen、根 gen、森 sen |
| `eu` | əw | eu | 喉/後 heu、浮 feu、州 zheu、走/奏 zeu、愁 ceu、口 keu、樓 leu、謀/戊/眸/畝 meu、壽/守/收/首 sheu、甌 ngeu |
| `em` | əŋ | eng | 更 geng、爭 zheng、行 heng |
| `e`（舒声；ch・c͑h・x・j の後） | ɛ | é | 者 zhé；遮/車/奢 zhé/ché/shé |
| `en`／`ien`（ch・c͑h・x・j の後） | ɛn | én | 纏 chén、然 rén |
| `iue`（舒声） | ɥɛ | yué | 靴 hyué、瘸 kyué |
| `iuen` | ɥɛn | yuén | 懸 hyuén、眷 gyuén、戀 lyuén、旋 syuén、圓/願 yuén |
| `i`（ch・c͑h・x・j の後） | ɨ | î | 智/芝 zhî、齒 chî、時/詩 shî |
| `in`（ch・c͑h・x・j の後） | ɨn | în | 陳 chîn、振 zhîn、身/神/森 shîn、人 rîn |
| `im`（ch・c͑h・x・j の後） | ɨŋ | îng | 正 zhîng、成/盛 chîng、盛 shîng |
| `u̇` | ɯ | y | 自/紫 zy、次 cy、事 sy |
| `ul` | ɯ˞ | yl | 二 yl |
| `ụ`（ch・c͑h・x・j の後） | ʉ | û | 主/燭 zhû、書 shû、如 rû |
| `un`（ch・c͑h・x・j の後） | ʊn | ûn | 唇 chûn |

### （2）入声

| 原表記（声調記号を除く） | Unt 転写（IPA） | 拼音表記（ゼロ声母形を含む） | 例 |
|---|---|---|---|
| `a`（入声） | aʔ | aq | 八 baq、伐 faq、鍤 chaq |
| `e`（入声） | ɛʔ | éq | 白/百 béq、客 kéq、熱 réq、涉 shéq |
| `ia`（入声） | jaʔ | iaq（零聲母 yaq） | 軋 yaq；甲 giaq |
| `ie`（入声） | jɛʔ | iéq（零聲母 yéq） | 節/接 ziéq、切 ciéq、別 biéq、鐵 tiéq、列 liéq、滅 miéq；葉/咽/噎 yéq |
| `io`（入声） | jɔʔ | ioq（零聲母 yoq） | 嶽 yoq；虐 nioq、削 sioq |
| `iȯ`（入声） | jʊʔ | iuq（零聲母 yiuq，唯一例外） | 欲/玉 yiuq；曲 kiuq |
| `ue`（入声）／`uȯ`（k の後）／`oe`（h の後） | wɛʔ | uéq（零聲母 wéq） | 國 guéq；說/拙 shuéq；惑/獲 huéq |
| `uo`（入声） | wɔʔ | uoq（零聲母 woq） | 斡 woq；活 huoq、郭 guoq |
| `o`（入声） | ɔʔ | oq | 作 zoq、落 loq、索 soq、鶴/闔 hoq、濯 zhoq |
| `ė`（入声；ch・c͑h・x・j の後） | əʔ | eq | 日/入 req、十 sheq |
| `iue`（入声） | ɥɛʔ | yuéq | 月 yuéq、決 gyuéq、血 hyuéq |
| `iė`（入声；ch・c͑h・x・j・v 以外） | ɪʔ | iq（零聲母 yiq） | 急 giq、立 liq、跡 ziq；一 yiq；「的」本音 diq |
| `iụ`（入声） | ʏʔ | yuq | 恤 syuq |
| `ụ`（入声；ch・c͑h・x・j の後） | ɵʔ | ûq | 出 chûq；「入」又音 rûq |
| `ȯ`（入声）／`uȯ`（ゼロ声母）／`u`（c̹・c̹͑ の後） | ʊʔ | uq（零聲母 wuq） | 不 fuq、肅 suq、六 luq、木/穆 muq、竹/築 zhuq、骨 guq、肉 ruq、矗 chuq；屋/沃 wuq |
| `oe`（f・v の入声）／`u̇`（s の後）／`u`（c̹・c̹͑ の後） | ʊʔ~wəʔ | uq／ueq | 卒 zuq、促 cuq；佛 fueq、物 vueq；率/帥/蟀 sueq |
| `ua`（入声）／`oa`（h・x の後） | waʔ | uaq（零聲母 waq） | 刷 shuaq、滑 huaq、刮 guaq |

## 5. 表記規則

1. **舌尖元音・央母音**：`î` は [ɨ]（ch・c͑h・x・j の後の `i`）、`în` は [ɨn]、`îng` は [ɨŋ]、`iq` は [ɪʔ] を表す。`y` は [ɯ]（`u̇`、自 zy・次 cy・事 sy）、`yl` は [ɯ˞]（二 yl）を表す。`û` は [ʉ]（ch・c͑h・x・j の後の `ụ`、主 zhû・書 shû・如 rû）、`ûn` は [ʊn]（唇 chûn）、`ûq` は [ɵʔ]（出 chûq）を表す。
2. **母音の音価**：`é` は [ɛ]（者 zhé・纏 chén・白 béq・川 chuén）、`e` は [ə]（恩 ngen・更 geng・喉 heu・日 req）、`o` は [ɔ] を表す。`é` と `e` は区別する。
3. **韻母 `au`**：原書の `ao` 韻は一律に `au` とし、`iao` は `iau`、`yao` は `yau` とする（報 bau・刀 dau・蕭 siau・腰 yau）。
4. **合口韻**：`ui` は [uj]（水 shui・眉 mui）、`uei` は [uj~wəj]（歸 guei・回 huei・危 nguei）を表す。原書の `oei` は拼音列で `uei` と書く。`un` は [un]（存 cun・敦 dun）、`uen` は [un~wən]（奔 buen・文 vuen・昆 kuen・困 kuen・分 fuen・門 muen・溫 wen）を表し、ゼロ声母では `wen` とする。
5. **ゼロ声母**：斉歯韻は `y`、合口韻は `w` で始める（`iéq`→`yéq`、`uan`→`wan`、`ua`→`wa`、`ueng`→`weng`、`ueq`→`weq`）。`yi`（依）と `wu`（烏）は保持する。例外は `yiuq`（玉・欲）で、`yuq` と並存する。`yun`、`yué`、`yuén`、`yuéq` は `iun`、`iué` と書かない。`ium` のゼロ声母形は `yung` と書く：ここでは [juŋ] の `u` が `y`（`yu`）と混同されない（`yiuq`／`yuq` と同様）ため、理論上は `yiung` となるが、`yiung`／`yung` は対立しないので `yung` と簡略化する。
6. **唇音**：非・肥・費は `fi` とする（`fei`、`fuei` としない）。眉は `mui` とする（原書には `moei` の読みもあり、`muei` となる）。
7. **入声**：韻尾 `-q` は声門閉鎖音 [ʔ] を表し、声調番号は 5 とする（八 baq5・國 guéq5・月 yuéq5・出 chûq5・玉 yiuq5）。「的」の本音は `diq5` である（口語の `di` は舒声の語であり、本字の本音には含めない）。

## 6. 音素対応表

| 種類 | 拼音表記 | IPA 音素 | 例 |
|---|---|---|---|
| 声母 | b p m f v | p pʰ m f ʋ | 巴 b、葩 p、麻 m、法 f、物 v |
| 声母 | d t n l | t tʰ n l | 德 d、忒 t、訥 n、勒 l |
| 声母 | g k ng h | k kʰ ŋ x | 格 g、克 k、額 ng、黑 h |
| 声母 | z c s | ts tsʰ s | 則 z、測 c、色 s |
| 声母 | zh ch sh r | tʂ tʂʰ ʂ ɻ | 者 zh、撦 ch、石 sh、日 r |
| 介音／ゼロ声母 | y / w | j~ɥ / w | 零聲母記號：夜 yé [j]、月 yuéq [ɥ]、為 wei [w] |
| 介音／ゼロ声母 | i / u / yu | j / w / y~ɥ | 家 gia、光 guang、居 gyu |
| 韻母母音 | a / o / e / é | a / ɔ / ə / ɛ | 大 da、多 do、恩 ngen、者 zhé |
| 韻母母音 | i / î / u / û | i / ɨ / u~ʊ / ʉ~ɵ~ʊ | 西 si、智 zhî、古 gu、主 zhû、出 chûq |
| 韻母母音 | y / yl / yu | ɯ / ɯ˞ / y | 自 zy、二 yl、漁 yu |
| 韻尾 | q / n / ng | ʔ / n / ŋ | 八 baq、三 san、東 dung |

## 7. データファイル

- `data/siqyin-pinyin-scheme.tsv`：本方案の声母・韻母・声調・音素対応を収めた UTF-8 のタブ区切りデータ。
- `images/`：中文（繁体）・English・日本語の例図（`scheme-overview.*.png`、`scheme-rules.*.png`）。

## 8. 謝辞

本方案の作成にあたり、osfans/MCPDict プロジェクトに収録された『西儒耳目資·列音韻譜』の資料、および UntPhesoca（phesoca）「AWs-343『西儒耳目資』音系」が確立した国際音標文字転写体系に感謝する。前者は原書の小韻・反切・用字の完全な資料を提供し、後者は声母・韻母・母音・声調の対音の根拠を与えている。

- osfans/MCPDict：<https://github.com/osfans/MCPDict>
- UntPhesoca「AWs-343『西儒耳目資』音系」：<https://phesoca.com/aws/343/>
