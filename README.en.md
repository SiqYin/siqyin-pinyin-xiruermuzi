[中文](README.md) ｜ **English** ｜ [日本語](README.ja.md)

> **Xiru Ermuzi series**: **Pinyin Scheme siqyin-pinyin-xiruermuzi** ｜ [Character Lookup xiruermuzi-ziyin](https://github.com/SiqYin/xiruermuzi-ziyin) ｜ [Late-Ming Chinese Pinyin Input Method mingmohanyu-shurufa](https://github.com/SiqYin/mingmohanyu-shurufa)

# Xiru Ermuzi Pinyin Scheme

**siqyin-pinyin-xiruermuzi**

## 1. Overview

The *Xiru Ermuzi* (西儒耳目資) is a Chinese phonological work in Roman script compiled by the Jesuit missionary Nicolas Trigault in the late Ming period. It records the initials, finals and tones of the Mandarin of its time and is an important source for the historical phonology of Modern Chinese. This scheme takes the phonological system recorded in that work as its object and, following the International Phonetic Alphabet transcription in UntPhesoca (phesoca), "AWs-343 *Xiru Ermuzi* phonology", reorganizes the original spellings into a complete and explicit pinyin scheme for phonological research, textual collation and data annotation.

Scheme figures (overview and spelling rules):

![Xiru Ermuzi Pinyin Scheme overview](images/scheme-overview.en.png)

![Spelling rules](images/scheme-rules.en.png)

Main features:

1. 21 initials (including the zero initial) and 62 finals (45 open-syllable finals and 17 entering-tone finals).
2. Five tones — yin-ping, yang-ping, shang, qu and ru — numbered 1, 2, 3, 4 and 5 respectively, placed at the end of the syllable.
3. The entering tone is additionally marked with the coda `-q`, representing the glottal stop [ʔ].
4. Source `oei` is written `uei` in the pinyin column; final `ao` is written `au` (`iao` becomes `iau`, `yao` becomes `yau`, and so on).
5. Zero-initial syllables with an i- or u-medial take `y` or `w` in the same way as Hanyu Pinyin; `yi` and `wu` are retained, the exception being `yiuq` (玉, 欲), which coexists with `yuq`; `yun`, `yué` and the like are never written `iun` or `iué`. The zero-initial form of `ium` is written `yung`: here the `u` of [juŋ] does not merge with `y` (`yu`) (as with `yiuq`/`yuq`), so it would theoretically be `yiung`, but since `yiung` and `yung` do not contrast, it is abbreviated to `yung`.

## 2. Tones

| Tone | Source tone mark | Pitch value | Tone number | Example |
|---|---|---|---|---|
| Yin-ping (clear level) | ¯（ā） | 44 | 1 | 西 si1 |
| Yang-ping (muddy level) | ˆ（â） | 21 | 2 | 秦 cin2 |
| Shang (rising) | ˋ（à） | 53 | 3 | 古 gu3 |
| Qu (departing) | ´（á） | 35 | 4 | 大 da4 |
| Ru (entering) | ˘（ă） | 23 | 5 | 八 baq5 |

In the source, tone marks are placed on the final. In this scheme the tone number (1–5) is placed at the end of the syllable; entering-tone syllables also carry the final `q`.

## 3. Initials

There are 21 initials, including the zero initial. In the source, `c̹` = [ts], `c̹͑` = [tsʰ], `ch` = [tʂ], `c͑h` = [tʂʰ], `g` = [ŋ], `x` = [ʂ], `h` = [x], `v` = [ʋ], `j` = [ɻ], and `Ø` = zero initial.

| Xiru Ermuzi original | Unt transcription (IPA) | Pinyin | Examples |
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

## 4. Finals

There are 62 finals: 45 open-syllable finals and 17 entering-tone finals. In the table, the "original spelling" column gives the source *xiaoyun* spelling with tone marks removed; final `m` corresponds to [ŋ] and `n` to [n]. Where one IPA final has several source spellings depending on the initial, they are listed together.

### (a) Open-syllable finals

| Original spelling (tone marks omitted) | Unt transcription (IPA) | Pinyin (with zero-initial form) | Examples |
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
| `iao` (`eao` after l) | jaw | iau（零聲母 yau） | 蕭 siau、漂 piau、孝 hiau、廟/渺 miau、眺 tiau；腰/遙 yau；聊 liau |
| `iam` (`eam` after l) | jaŋ | iang（零聲母 yang） | 江 giang、相 siang；仰 yang；良 liang |
| `ieu` | jəw | ieu（零聲母 yeu） | 流/留 lieu、求 kieu、救 gieu、休/朽 hieu、囚 cieu、岫 sieu；悠 yeu |
| `ie` (open syllable) | jɛ | ié（零聲母 yé） | 夜 yé、野 yé；些 sié |
| `ien` | jɛn | ién（零聲母 yén） | 堅/見 gién、天 tién、年 nién、千 cién、連 lién、面 mién、賢 hién；延/言/顏/眼 yén |
| `ium` | juŋ | iung（零聲母 yung） | 窮/傾 kiung；勇/擁 yung |
| `u` | u | u（零聲母 wu） | 古 gu、扶 fu、無 vu、土 tu、路 lu；烏 wu |
| `ui` / `uei` / `oei` | uj~wəj | ui／uei（零聲母 wei） | 水 shui、眉 mui；歸 guei、回 huei、危 nguei；為 wei |
| `un` / `uen` / `en` (after v) / `oen` (after h) | un~wən | un／uen（零聲母 wen） | 存 cun、敦 dun；奔 buen、文/問 vuen、昆/困 kuen、分 fuen、門 muen；溫 wen |
| `um` | uŋ | ung | 東 dung、通 tung、中 zhung、風 fung、夢 mung、龍/隴 lung |
| `uai` / `oai` (source initials h, x) | waj | uai（零聲母 wai） | 懷 huai；乖 guai、快 kuai、外 wai |
| `uam` / `oam` | waŋ | uang（零聲母 wang） | 光 guang；汪/王 wang |
| `ua` / `oa` | wa | ua（零聲母 wa） | 花/華/化 hua、耍 shua、蛙 wa、瓜 gua、誇 kua、瓦 wa、寡 gua、卦/掛 gua、髽/撾 zhua |
| `uan` / `oan` | wan | uan（零聲母 wan） | 還/環/緩/患 huan、關/慣 guan、頑/彎/灣/碗/腕 wan |
| `uem` | wəŋ | ueng（零聲母 weng） | 肱 gueng、鞃 kueng、礦 gueng |
| `uo` | wɔ | uo（零聲母 wo） | 火 huo、過 guo；渦 wo |
| `uon` | wɔn | uon（零聲母 won） | 官/觀 guon、亂 luon、湍 tuon；剜 won |
| `uen` (after ch, c͑h, x, j) / `oan` (after x) | wɛn | uén（零聲母 wén） | 川 chuén、磚/轉 zhuén；栓 shuén |
| `iụ` | y | yu | 懼 gyu、去 kyu、漁/與/譽/雨 yu |
| `iun` | yn | yun（gyun／kyun／yun） | 君 gyun、群 kyun、雲/運 yun |
| `o` | ɔ | o | 多 do、破 po、坐 zo |
| `en` (not after ch, c͑h, x, j, v) | ən | en | 恩 ngen、根 gen、森 sen |
| `eu` | əw | eu | 喉/後 heu、浮 feu、州 zheu、走/奏 zeu、愁 ceu、口 keu、樓 leu、謀/戊/眸/畝 meu、壽/守/收/首 sheu、甌 ngeu |
| `em` | əŋ | eng | 更 geng、爭 zheng、行 heng |
| `e` (open syllable; after ch, c͑h, x, j) | ɛ | é | 者 zhé；遮/車/奢 zhé/ché/shé |
| `en` / `ien` (after ch, c͑h, x, j) | ɛn | én | 纏 chén、然 rén |
| `iue` (open syllable) | ɥɛ | yué | 靴 hyué、瘸 kyué |
| `iuen` | ɥɛn | yuén | 懸 hyuén、眷 gyuén、戀 lyuén、旋 syuén、圓/願 yuén |
| `i` (after ch, c͑h, x, j) | ɨ | î | 智/芝 zhî、齒 chî、時/詩 shî |
| `in` (after ch, c͑h, x, j) | ɨn | în | 陳 chîn、振 zhîn、身/神/森 shîn、人 rîn |
| `im` (after ch, c͑h, x, j) | ɨŋ | îng | 正 zhîng、成/盛 chîng、盛 shîng |
| `u̇` | ɯ | y | 自/紫 zy、次 cy、事 sy |
| `ul` | ɯ˞ | yl | 二 yl |
| `ụ` (after ch, c͑h, x, j) | ʉ | û | 主/燭 zhû、書 shû、如 rû |
| `un` (after ch, c͑h, x, j) | ʊn | ûn | 唇 chûn |

### (b) Entering-tone finals

| Original spelling (tone marks omitted) | Unt transcription (IPA) | Pinyin (with zero-initial form) | Examples |
|---|---|---|---|
| `a` (entering) | aʔ | aq | 八 baq、伐 faq、鍤 chaq |
| `e` (entering) | ɛʔ | éq | 白/百 béq、客 kéq、熱 réq、涉 shéq |
| `ia` (entering) | jaʔ | iaq（零聲母 yaq） | 軋 yaq；甲 giaq |
| `ie` (entering) | jɛʔ | iéq（零聲母 yéq） | 節/接 ziéq、切 ciéq、別 biéq、鐵 tiéq、列 liéq、滅 miéq；葉/咽/噎 yéq |
| `io` (entering) | jɔʔ | ioq（零聲母 yoq） | 嶽 yoq；虐 nioq、削 sioq |
| `iȯ` (entering) | jʊʔ | iuq（零聲母 yiuq，唯一例外） | 欲/玉 yiuq；曲 kiuq |
| `ue` (entering) / `uȯ` (after k) / `oe` (after h) | wɛʔ | uéq（零聲母 wéq） | 國 guéq；說/拙 shuéq；惑/獲 huéq |
| `uo` (entering) | wɔʔ | uoq（零聲母 woq） | 斡 woq；活 huoq、郭 guoq |
| `o` (entering) | ɔʔ | oq | 作 zoq、落 loq、索 soq、鶴/闔 hoq、濯 zhoq |
| `ė` (entering; after ch, c͑h, x, j) | əʔ | eq | 日/入 req、十 sheq |
| `iue` (entering) | ɥɛʔ | yuéq | 月 yuéq、決 gyuéq、血 hyuéq |
| `iė` (entering; after other initials) | ɪʔ | iq（零聲母 yiq） | 急 giq、立 liq、跡 ziq；一 yiq；「的」本音 diq |
| `iụ` (entering) | ʏʔ | yuq | 恤 syuq |
| `ụ` (entering; after ch, c͑h, x, j) | ɵʔ | ûq | 出 chûq；「入」又音 rûq |
| `ȯ` (entering) / `uȯ` (zero initial) / `u` (after c̹, c̹͑) | ʊʔ | uq（零聲母 wuq） | 不 fuq、肅 suq、六 luq、木/穆 muq、竹/築 zhuq、骨 guq、肉 ruq、矗 chuq；屋/沃 wuq |
| `oe` (after f, v) / `u̇` (after s) / `u` (after c̹, c̹͑) | ʊʔ~wəʔ | uq／ueq | 卒 zuq、促 cuq；佛 fueq、物 vueq；率/帥/蟀 sueq |
| `ua` (entering) / `oa` (after h, x) | waʔ | uaq（零聲母 waq） | 刷 shuaq、滑 huaq、刮 guaq |

## 5. Orthographic Notes

1. **Apical and central vowels**: `î` = [ɨ] (`i` after ch, c͑h, x, j), `în` = [ɨn], `îng` = [ɨŋ], `iq` = [ɪʔ]; `y` = [ɯ] (`u̇`, as in 自 zy, 次 cy, 事 sy), `yl` = [ɯ˞] (二 yl); `û` = [ʉ] (`ụ` after ch, c͑h, x, j, as in 主 zhû, 書 shû, 如 rû), `ûn` = [ʊn] (唇 chûn), `ûq` = [ɵʔ] (出 chûq).
2. **Vowel values**: `é` = [ɛ] (者 zhé, 纏 chén, 白 béq, 川 chuén), `e` = [ə] (恩 ngen, 更 geng, 喉 heu, 日 req); `o` = [ɔ]. `é` and `e` are distinct.
3. **Final `au`**: source `ao` is written `au`, `iao` is written `iau`, `yao` is written `yau`, e.g. 報 bau, 刀 dau, 蕭 siau, 腰 yau.
4. **Closed finals**: `ui` = [uj] (水 shui, 眉 mui); `uei` = [uj~wəj] (歸 guei, 回 huei, 危 nguei); source `oei` is written `uei` in the pinyin column. `un` = [un] (存 cun, 敦 dun); `uen` = [un~wən] (奔 buen, 文 vuen, 昆 kuen, 困 kuen, 分 fuen, 門 muen, 溫 wen); with zero initial it is written `wen`.
5. **Zero initial**: i-medial finals begin with `y` and u-medial finals with `w`, e.g. `iéq` → `yéq`, `uan` → `wan`, `ua` → `wa`, `ueng` → `weng`, `ueq` → `weq`. `yi` (依) and `wu` (烏) are retained. The exception is `yiuq` (玉, 欲), which coexists with `yuq`; `yun`, `yué`, `yuén`, `yuéq` are never written `iun`, `iué`. The zero-initial form of `ium` is written `yung`: here the `u` of [juŋ] does not merge with `y` (`yu`) (as with `yiuq`/`yuq`), so it would theoretically be `yiung`, but since `yiung` and `yung` do not contrast, it is abbreviated to `yung`.
6. **Labials**: 非, 肥, 費 are written `fi` (not `fei` or `fuei`); 眉 is `mui` (the source also has `moei`, written `muei`).
7. **Entering tone**: the coda `-q` marks the glottal stop [ʔ], with tone number 5: 八 baq5, 國 guéq5, 月 yuéq5, 出 chûq5, 玉 yiuq5. The original pronunciation of 的 is `diq5` (the colloquial `di` is an open-syllable word and is not counted as the character's original reading).

## 6. Phoneme Correspondences

| Class | Pinyin spelling | IPA phoneme(s) | Examples |
|---|---|---|---|
| Initials | b p m f v | p pʰ m f ʋ | 巴 b、葩 p、麻 m、法 f、物 v |
| Initials | d t n l | t tʰ n l | 德 d、忒 t、訥 n、勒 l |
| Initials | g k ng h | k kʰ ŋ x | 格 g、克 k、額 ng、黑 h |
| Initials | z c s | ts tsʰ s | 則 z、測 c、色 s |
| Initials | zh ch sh r | tʂ tʂʰ ʂ ɻ | 者 zh、撦 ch、石 sh、日 r |
| Medial / zero initial | y / w | j~ɥ / w | 零聲母記號：夜 yé [j]、月 yuéq [ɥ]、為 wei [w] |
| Medial / zero initial | i / u / yu | j / w / y~ɥ | 家 gia、光 guang、居 gyu |
| Vowels | a / o / e / é | a / ɔ / ə / ɛ | 大 da、多 do、恩 ngen、者 zhé |
| Vowels | i / î / u / û | i / ɨ / u~ʊ / ʉ~ɵ~ʊ | 西 si、智 zhî、古 gu、主 zhû、出 chûq |
| Vowels | y / yl / yu | ɯ / ɯ˞ / y | 自 zy、二 yl、漁 yu |
| Codas | q / n / ng | ʔ / n / ŋ | 八 baq、三 san、東 dung |

## 7. Data File

- `data/siqyin-pinyin-scheme.tsv`: tab-separated UTF-8 data of the initials, finals, tones and phoneme correspondences.
- `images/`: localized figures in Chinese (Traditional), English and Japanese (`scheme-overview.*.png`, `scheme-rules.*.png`).

## 8. Acknowledgements

We thank the osfans/MCPDict project for the *Xiru Ermuzi · Lieyin Yunpu* data table and UntPhesoca (phesoca) for the IPA transcription system established in "AWs-343 *Xiru Ermuzi* phonology". The former supplies the complete *xiaoyun*, *fanqie* and character data of the source; the latter provides the phonetic basis for initials, finals, vowels and tones. Their work made this scheme possible.

- osfans/MCPDict: <https://github.com/osfans/MCPDict>
- UntPhesoca, "AWs-343 *Xiru Ermuzi* phonology": <https://phesoca.com/aws/343/>
