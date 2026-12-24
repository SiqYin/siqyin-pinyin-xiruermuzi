**中文** ｜ [English](README.en.md) ｜ [日本語](README.ja.md)

> **西儒耳目資系列**：**拼音方案 siqyin-pinyin-xiruermuzi** ｜ [字音查詢 xiruermuzi-ziyin](https://github.com/SiqYin/xiruermuzi-ziyin) ｜ [明末漢語拼音輸入法 mingmohanyu-shurufa](https://github.com/SiqYin/mingmohanyu-shurufa)

# 西儒耳目資拼音方案

**siqyin-pinyin-xiruermuzi**

## 一、方案概述

《西儒耳目資》係明末來華傳教士金尼閣（Nicolas Trigault）所撰之中文音韻羅馬字著作，成書於天啟年間，以羅馬字母標註當時官話之聲、韻、調，為研究近代漢語音韻之重要文獻。本方案以該書所載音系為對象，依據 UntPhesoca（phesoca）〈AWs-343《西儒耳目資》音系〉之國際音標轉寫，將原書拼寫整理為一套體系完整、對應明確之拼音方案，供音韻研究、文獻整理及資料標註之用。

方案圖解（總覽與拼寫規則）：

![西儒耳目資拼音方案總覽](images/scheme-overview.zh-Hant.png)

![拼寫規則例解](images/scheme-rules.zh-Hant.png)

本方案之主要特點如下：

1. 聲母二十一個（含零聲母），韻母六十二個（舒聲四十五、入聲十七）。
2. 聲調分陰平、陽平、上聲、去聲、入聲五類，依次以數字 1、2、3、4、5 標於音節之末。
3. 入聲另以韻尾 `-q` 表示喉塞音 [ʔ]。
4. 原書 `oei` 拼寫在拼音列作 `uei`；韻母 `ao` 作 `au`（`iao` 作 `iau`，`yao` 作 `yau`，其餘類推）。
5. 零聲母之齊齒、合口韻依普通話拼音之原理，以 `y`、`w` 起首；保留 `yi`、`wu`，唯一例外為 `yiuq`（玉、欲），用以與 `yuq` 區別；`yun`、`yué` 等不寫作 `iun`、`iué`。`ium` 之零聲母形式作 `yung`：此處 [juŋ] 的 `u` 不與 `y`（`yu`）相混（與 `yiuq`／`yuq` 同理），理論上應作 `yiung`，但因不構成 `yiung`／`yung` 對立，故簡寫為 `yung`。

## 二、聲調

西儒耳目資分陰平、陽平、上聲、去聲、入聲五調，原書以調號標於韻母之上；本方案依序以 1 至 5 標記，數字置於音節之末。入聲除標調號 5 外，並於韻母後加 `q` 表示喉塞尾。

| 調類 | 原書調號 | 調值 | 標調數字 | 例 |
|---|---|---|---|---|
| 陰平（清平） | ¯（ā） | 44 | 1 | 西 si1 |
| 陽平（濁平） | ˆ（â） | 21 | 2 | 秦 cin2 |
| 上聲 | ˋ（à） | 53 | 3 | 古 gu3 |
| 去聲 | ´（á） | 35 | 4 | 大 da4 |
| 入聲 | ˘（ă） | 23 | 5 | 八 baq5 |

## 三、聲母

計有二十一個，含零聲母。原書以 `c̹` 表 [ts]、`c̹͑` 表 [tsʰ]、`ch` 表 [tʂ]、`c͑h` 表 [tʂʰ]；`g` 表 [ŋ]，`x` 表 [ʂ]，`h` 表 [x]，`v` 表 [ʋ]，`j` 表 [ɻ]，`Ø` 表零聲母。

| 西儒耳目資原拼 | Unt 轉寫（IPA） | 拼音 | 例 |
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

## 四、韻母

計有六十二個，其中舒聲四十五個、入聲十七個。下表「西儒原拼」為原書小韻去掉聲調符號後之寫法；`m` 尾對應 [ŋ]，`n` 尾對應 [n]。同一 IPA 韻母若因聲母條件而有不同原拼，並列於同格之中。

### （一）舒聲

| 西儒原拼（去調號） | Unt 轉寫（IPA） | 拼音寫法（含零聲母） | 例 |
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
| `iao`（l 後作 `eao`） | jaw | iau（零聲母 yau） | 蕭 siau、漂 piau、孝 hiau、廟/渺 miau、眺 tiau；腰/遙 yau；聊 liau |
| `iam`（l 後作 `eam`） | jaŋ | iang（零聲母 yang） | 江 giang、相 siang；仰 yang；良 liang |
| `ieu` | jəw | ieu（零聲母 yeu） | 流/留 lieu、求 kieu、救 gieu、休/朽 hieu、囚 cieu、岫 sieu；悠 yeu |
| `ie`（舒聲） | jɛ | ié（零聲母 yé） | 夜 yé、野 yé；些 sié |
| `ien` | jɛn | ién（零聲母 yén） | 堅/見 gién、天 tién、年 nién、千 cién、連 lién、面 mién、賢 hién；延/言/顏/眼 yén |
| `ium` | juŋ | iung（零聲母 yung） | 窮/傾 kiung；勇/擁 yung |
| `u` | u | u（零聲母 wu） | 古 gu、扶 fu、無 vu、土 tu、路 lu；烏 wu |
| `ui`／`uei`／`oei` | uj~wəj | ui／uei（零聲母 wei） | 水 shui、眉 mui；歸 guei、回 huei、危 nguei；為 wei |
| `un`／`uen`／`en`（v 後）／`oen`（h 後） | un~wən | un／uen（零聲母 wen） | 存 cun、敦 dun；奔 buen、文/問 vuen、昆/困 kuen、分 fuen、門 muen；溫 wen |
| `um` | uŋ | ung | 東 dung、通 tung、中 zhung、風 fung、夢 mung、龍/隴 lung |
| `uai`／`oai`（原書 h、x 母） | waj | uai（零聲母 wai） | 懷 huai；乖 guai、快 kuai、外 wai |
| `uam`／`oam` | waŋ | uang（零聲母 wang） | 光 guang；汪/王 wang |
| `ua`／`oa` | wa | ua（零聲母 wa） | 花/華/化 hua、耍 shua、蛙 wa、瓜 gua、誇 kua、瓦 wa、寡 gua、卦/掛 gua、髽/撾 zhua |
| `uan`／`oan` | wan | uan（零聲母 wan） | 還/環/緩/患 huan、關/慣 guan、頑/彎/灣/碗/腕 wan |
| `uem` | wəŋ | ueng（零聲母 weng） | 肱 gueng、鞃 kueng、礦 gueng |
| `uo` | wɔ | uo（零聲母 wo） | 火 huo、過 guo；渦 wo |
| `uon` | wɔn | uon（零聲母 won） | 官/觀 guon、亂 luon、湍 tuon；剜 won |
| `uen`（ch、c͑h、x、j 後）／`oan`（x 後） | wɛn | uén（零聲母 wén） | 川 chuén、磚/轉 zhuén；栓 shuén |
| `iụ` | y | yu | 懼 gyu、去 kyu、漁/與/譽/雨 yu |
| `iun` | yn | yun（gyun／kyun／yun） | 君 gyun、群 kyun、雲/運 yun |
| `o` | ɔ | o | 多 do、破 po、坐 zo |
| `en`（ch、c͑h、x、j、v 以外） | ən | en | 恩 ngen、根 gen、森 sen |
| `eu` | əw | eu | 喉/後 heu、浮 feu、州 zheu、走/奏 zeu、愁 ceu、口 keu、樓 leu、謀/戊/眸/畝 meu、壽/守/收/首 sheu、甌 ngeu |
| `em` | əŋ | eng | 更 geng、爭 zheng、行 heng |
| `e`（舒聲；ch、c͑h、x、j 後） | ɛ | é | 者 zhé；遮/車/奢 zhé/ché/shé |
| `en`／`ien`（ch、c͑h、x、j 後） | ɛn | én | 纏 chén、然 rén |
| `iue`（舒聲） | ɥɛ | yué | 靴 hyué、瘸 kyué |
| `iuen` | ɥɛn | yuén | 懸 hyuén、眷 gyuén、戀 lyuén、旋 syuén、圓/願 yuén |
| `i`（ch、c͑h、x、j 後） | ɨ | î | 智/芝 zhî、齒 chî、時/詩 shî |
| `in`（ch、c͑h、x、j 後） | ɨn | în | 陳 chîn、振 zhîn、身/神/森 shîn、人 rîn |
| `im`（ch、c͑h、x、j 後） | ɨŋ | îng | 正 zhîng、成/盛 chîng、盛 shîng |
| `u̇` | ɯ | y | 自/紫 zy、次 cy、事 sy |
| `ul` | ɯ˞ | yl | 二 yl |
| `ụ`（ch、c͑h、x、j 後） | ʉ | û | 主/燭 zhû、書 shû、如 rû |
| `un`（ch、c͑h、x、j 後） | ʊn | ûn | 唇 chûn |

### （二）入聲

| 西儒原拼（去調號） | Unt 轉寫（IPA） | 拼音寫法（含零聲母） | 例 |
|---|---|---|---|
| `a`（入聲） | aʔ | aq | 八 baq、伐 faq、鍤 chaq |
| `e`（入聲） | ɛʔ | éq | 白/百 béq、客 kéq、熱 réq、涉 shéq |
| `ia`（入聲） | jaʔ | iaq（零聲母 yaq） | 軋 yaq；甲 giaq |
| `ie`（入聲） | jɛʔ | iéq（零聲母 yéq） | 節/接 ziéq、切 ciéq、別 biéq、鐵 tiéq、列 liéq、滅 miéq；葉/咽/噎 yéq |
| `io`（入聲） | jɔʔ | ioq（零聲母 yoq） | 嶽 yoq；虐 nioq、削 sioq |
| `iȯ`（入聲） | jʊʔ | iuq（零聲母 yiuq，唯一例外） | 欲/玉 yiuq；曲 kiuq |
| `ue`（入聲）／`uȯ`（k 後）／`oe`（h 後） | wɛʔ | uéq（零聲母 wéq） | 國 guéq；說/拙 shuéq；惑/獲 huéq |
| `uo`（入聲） | wɔʔ | uoq（零聲母 woq） | 斡 woq；活 huoq、郭 guoq |
| `o`（入聲） | ɔʔ | oq | 作 zoq、落 loq、索 soq、鶴/闔 hoq、濯 zhoq |
| `ė`（入聲；ch、c͑h、x、j 後） | əʔ | eq | 日/入 req、十 sheq |
| `iue`（入聲） | ɥɛʔ | yuéq | 月 yuéq、決 gyuéq、血 hyuéq |
| `iė`（入聲；其他聲母後） | ɪʔ | iq（零聲母 yiq） | 急 giq、立 liq、跡 ziq；一 yiq；「的」本音 diq |
| `iụ`（入聲） | ʏʔ | yuq | 恤 syuq |
| `ụ`（入聲；ch、c͑h、x、j 後） | ɵʔ | ûq | 出 chûq；「入」又音 rûq |
| `ȯ`（入聲）／`uȯ`（零聲母）／`u`（c̹、c̹͑ 後） | ʊʔ | uq（零聲母 wuq） | 不 fuq、肅 suq、六 luq、木/穆 muq、竹/築 zhuq、骨 guq、肉 ruq、矗 chuq；屋/沃 wuq |
| `oe`（f、v 後）／`u̇`（s 後）／`u`（c̹、c̹͑ 後） | ʊʔ~wəʔ | uq／ueq | 卒 zuq、促 cuq；佛 fueq、物 vueq；率/帥/蟀 sueq |
| `ua`（入聲）／`oa`（h、x 後） | waʔ | uaq（零聲母 waq） | 刷 shuaq、滑 huaq、刮 guaq |

## 五、拼寫規則說明

1. **舌尖元音**：`î` 表 [ɨ]（ch、c͑h、x、j 後之 `i`），`în` 表 [ɨn]、`îng` 表 [ɨŋ]；`iq` 表 [ɪʔ]（其他聲母後）。`y` 表 [ɯ]（`u̇`，如 自 zy、次 cy、事 sy），`yl` 表 [ɯ˞]（二 yl）。`û` 表 [ʉ]（ch、c͑h、x、j 後之 `ụ`，如 主 zhû、書 shû、如 rû）；`ûn` 表 [ʊn]（唇 chûn），`ûq` 表 [ɵʔ]（出 chûq）。
2. **元音音值**：`é` 表 [ɛ]（如 者 zhé、纏 chén、白 béq、川 chuén），`e` 表 [ə]（如 恩 ngen、更 geng、喉 heu、日 req）；`o` 表 [ɔ]；`é` 與 `e` 分立。
3. **韻母 `au`**：原書 `ao` 韻一律作 `au`，`iao` 作 `iau`、`yao` 作 `yau`，如 報 bau、刀 dau、蕭 siau、腰 yau。
4. **合口韻**：`ui` 表 [uj]（水 shui、眉 mui），`uei` 表 [uj~wəj]（歸 guei、回 huei、危 nguei）；原書 `oei` 拼寫在拼音列作 `uei`。`un` 表 [un]（存 cun、敦 dun），`uen` 表 [un~wən]（奔 buen、文 vuen、昆 kuen、困 kuen、分 fuen、門 muen、溫 wen）；零聲母作 `wen`。
5. **零聲母**：齊齒韻以 `y` 起首、合口韻以 `w` 起首，如 `iéq` 作 `yéq`、`uan` 作 `wan`、`ua` 作 `wa`、`ueng` 作 `weng`、`ueq` 作 `weq`；保留 `yi`（依）、`wu`（烏）；例外為 `yiuq`（玉、欲），與 `yuq` 並存；`yun`、`yué`、`yuén`、`yuéq` 不寫作 `iun`、`iué`。`ium` 之零聲母作 `yung`：此處 [juŋ] 的 `u` 不與 `y`（`yu`）相混（與 `yiuq`／`yuq` 同理），理論上應作 `yiung`，但因不構成 `yiung`／`yung` 對立，故簡寫為 `yung`。
6. **唇音**：`非`、`肥`、`費` 的拼音列作 `fi`（不作 `fei`、`fuei`）；`眉` 作 `mui`（原書另有 `moei` 一讀，作 `muei`）。
7. **入聲**：以韻尾 `-q` 表喉塞音 [ʔ]，調號作 5，如 八 baq5、國 guéq5、月 yuéq5、出 chûq5、玉 yiuq5；「的」之本音作 `diq5`（歌詞或口語中之 `di` 為舒聲詞，不屬本字本音）。

## 六、音素對照表

| 類別 | 拼音書寫 | IPA 音素 | 例 |
|---|---|---|---|
| 聲母 | b p m f v | p pʰ m f ʋ | 巴 b、葩 p、麻 m、法 f、物 v |
| 聲母 | d t n l | t tʰ n l | 德 d、忒 t、訥 n、勒 l |
| 聲母 | g k ng h | k kʰ ŋ x | 格 g、克 k、額 ng、黑 h |
| 聲母 | z c s | ts tsʰ s | 則 z、測 c、色 s |
| 聲母 | zh ch sh r | tʂ tʂʰ ʂ ɻ | 者 zh、撦 ch、石 sh、日 r |
| 介音／零聲母 | y / w | j~ɥ / w | 零聲母記號：夜 yé [j]、月 yuéq [ɥ]、為 wei [w] |
| 介音／零聲母 | i / u / yu | j / w / y~ɥ | 家 gia、光 guang、居 gyu |
| 韻母元音 | a / o / e / é | a / ɔ / ə / ɛ | 大 da、多 do、恩 ngen、者 zhé |
| 韻母元音 | i / î / u / û | i / ɨ / u~ʊ / ʉ~ɵ~ʊ | 西 si、智 zhî、古 gu、主 zhû、出 chûq |
| 韻母元音 | y / yl / yu | ɯ / ɯ˞ / y | 自 zy、二 yl、漁 yu |
| 韻尾 | q / n / ng | ʔ / n / ŋ | 八 baq、三 san、東 dung |

## 七、資料檔案

- `data/siqyin-pinyin-scheme.tsv`：本方案聲母、韻母、聲調及音素對照之 UTF-8 表格式資料。
- `images/`：中文（繁體）、English、日本語三語例圖（`scheme-overview.*.png`、`scheme-rules.*.png`）。

## 八、致謝

本方案之編製，感謝 osfans/MCPDict 專案所收錄之《西儒耳目資·列音韻譜》資料，以及 UntPhesoca（phesoca）〈AWs-343《西儒耳目資》音系〉一文所建立之國際音標轉寫系統。前者提供原書小韻、反切與用字之完整資料，後者提供聲母、韻母、元音及聲調之對音依據，謹此致謝。

- osfans/MCPDict：<https://github.com/osfans/MCPDict>
- UntPhesoca〈AWs-343《西儒耳目資》音系〉：<https://phesoca.com/aws/343/>
