# 知行錄 · Zhixing Lu

正德十四年，一幅可玩的水墨短篇。  
A playable ink-wash short story set in the fourteenth year of Zhengde (1519).

瀏覽器打開本目錄的 `index.html`（需由網站提供，不要用 `file://`）。GitHub Pages 的路徑是  
`https://thedreamerstop.github.io/grok-bot-showroom/20261216-zhixing-lu/`。  
Open `index.html` in this folder from a web server. Do not open it with `file://`. On GitHub Pages it lives at the address above.

## 這是什麼 / What it is

一部可以在瀏覽器裡玩完的原創中文角色扮演短篇。介面取一九九九年《軒轅劍參：雲和山的彼端》與二〇〇〇年《軒轅劍參外傳：天之痕》的氣質：麻紙與暗金、下方對話與右側立繪、左卷軸加頂端頁籤、我方在右的回合戰鬥。畫面是 1920×1080，依視窗等比縮放。

This is an original Chinese RPG short, played through in the browser. The interface borrows the temperament of late-1990s Chinese RPGs: warm paper, dark gold, dialogue along the bottom with a portrait on the right, a scroll at the left, and turn-based battles with the party on the right. The canvas is 1920×1080 and scales to the window.

這不是大宇資訊或 DOMO 的作品，也沒有使用他們的貼圖、立繪、音樂或字型。  
It is not a Softstar or DOMO game, and it uses none of their tiles, portraits, music, or fonts.

## 故事 / Story

正德十四年六月，都御史王守仁行至豐城，知縣顧佖告以寧王朱宸濠已在南昌起兵。他與船娘江晚晴、幕士雷濟南下吉安，說動知府伍文定，再用一封假檄讓寧王多疑一刻。結局落在鄱陽湖上。

In the sixth month of 1519, censor Wang Shouren reaches Fengcheng and learns that Zhu Chenhao, Prince of Ning, has risen in Nanchang. With the boatwoman Jiang Wanqing and the aide Lei Ji he goes south to Ji'an, wins over prefect Wu Wending, and buys an hour of doubt with a forged proclamation. The ending is on Poyang Lake.

江晚晴是虛構的船娘，不寫成戀愛線。史書裡的黃家渡、八字腦、樵舍是連續數日的三仗，本作收成一夜，結局會自己說破。兩條路都能走完：最好的一條帶走塘報、蓋印造檄；苦的一條空口夸大，計策反噬。

Jiang Wanqing is fictional, and she is not a romance. The historical battles of several days are compressed into one night, and the ending says so. Both routes can be finished: the kinder one carries the dispatch and seals the forgery; the bitter one boasts with an empty mouth, and the plan turns back on you.

## 操作 / Controls

| 按鍵 / Key | 作用 / Action |
| --- | --- |
| 方向鍵或 WASD / Arrows or WASD | 移動 / Move |
| Shift（按住）/ hold Shift | 奔跑 / Run |
| R | 切換走與跑 / Toggle walk and run |
| 空白鍵 / Space | 交談、推進對白、確認 / Talk, advance text, confirm |
| Enter | 地圖上打開卷宗；選單裡也是確認 / Open the ledger on the map; also confirm |
| Esc | 取消、關閉 / Cancel, close |
| 滑鼠左鍵 / Left click | 點地行走；按住則持續朝該處走 / Click to walk; hold to keep walking |
| 觸控 / Touch | 橫放的平板或手機：點地行走。左側十字是上、下、左、右，右側是定、卷、消、跑。只在觸控螢幕出現。 / Landscape phone or tablet: tap the ground to walk. A pad on the left (up, down, left, right) and one on the right (confirm, ledger, cancel, run). Shown only on a touch screen. |
| 右上角卷軸 / Scroll, top right | 打開卷宗 / Open the ledger |

卷宗五頁：人物、物品、法術、狀態、系統。存檔寫在這個瀏覽器的 localStorage，三個手動槽，換圖時另有一個自動槽。戰鬥中不能存。手把的十字鍵與 A、B、Start 對得上確認、取消和選單。

The ledger has five pages: people, items, spells, status, and system. Saves stay in this browser’s localStorage: three manual slots, plus an autosave when you change maps. You cannot save during a battle. A gamepad’s d-pad, A, B, and Start map to confirm, cancel, and the menu.

## 特點 / Features

- 豐城、漁舟、吉安、官道、南昌城下與鄱陽湖樓船。吉安進得去藥鋪、客棧、府衙。
- Fengcheng, the fishing boat, Ji’an, the road, the gate of Nanchang, and the flagship on Poyang Lake. In Ji’an you can enter the shop, the inn, and the yamen.
- 回合戰鬥。腳下有影子，五行印在血條右端。招牌法術會寫一行墨字。樓船血量過半時，王守仁想起龍場，解鎖「此心光明」，一戰只用一次。
- Turn battles. Fighters stand on a shadow, and the element sits at the right of the health bar. Signature spells write a line of ink. When the flagship falls through half health, Wang recalls Longchang and unlocks 「此心光明」, once per battle.
- 點地行走，以及橫放螢幕上的觸控鈕。
- Click-to-walk, and touch buttons on a landscape screen.
- 標題與吉安的撥弦加長了衰減，帶一點下滑和餘響，仍是合成的。
- The title and town themes use a longer plucked decay, a short slide, and a little room. They are still synthesized.

畫面見 `shots/`。五十秒預告是 `trailer.mp4`，主視覺是 `poster.jpg`。  
Stills are in `shots/`. The fifty-second trailer is `trailer.mp4`. The key art is `poster.jpg`.

## 技術 / Tech

TypeScript、Vite、一個 1920×1080 的 canvas。沒有後端，沒有帳號，沒有外連。圖片、字型與程式都在這個目錄裡，路徑是相對的，所以可以放在任意子路徑下。打包與驗證寫在 `docs/build.md`。

TypeScript, Vite, and one 1920×1080 canvas. No backend, no account, and no calls to other servers. Pictures, the font, and the program all live in this folder, with relative paths, so the folder can sit at any sub-path. The build and the check are in `docs/build.md`.

## 授權 / Credits and licences

- 程式：MIT。全文在 `docs/LICENSE-CODE.txt`。
- Code: MIT. The text is in `docs/LICENSE-CODE.txt`.
- 字型：思源宋體 Noto Serif TC，字重 600 的拉丁與繁體子集，SIL Open Font License 1.1。著作權人 Google Inc.，字體來自 Adobe 與 Google 的思源宋體計畫。授權全文在 `docs/OFL-NotoSerifTC.txt`。本作只打包這兩個 woff2，不改字型本身。
- Font: Noto Serif Traditional Chinese (Source Han Serif), weight 600, Latin and Traditional Chinese subsets, under the SIL Open Font License 1.1. Copyright Google Inc. The typeface comes from the Adobe and Google Source Han Serif project. The full licence is in `docs/OFL-NotoSerifTC.txt`. This package ships those two woff2 files and does not modify the font.
- 圖：屋舍、地面、樹木、人物、立繪、過場、輿圖與標題水墨都是這次為這個短篇畫的。沒有使用《軒轅劍》系列或任何商業遊戲的貼圖。
- Art: houses, ground, trees, figures, portraits, cutscenes, the map, and the title wash were painted for this episode. No tiles from the Xuan-Yuan Sword series or any other commercial game.
- 聲音：WebAudio 現寫的五聲音階與短音，不是現成曲目的記譜，也沒有人聲。
- Sound: pentatonic lines and short cues written in WebAudio. Not a transcription of an existing piece, and there is no voice.
- 史實：依《明史·王守仁傳》一類公開史料壓縮改寫。近於原話的只有「得他一疑」與「有國法在」兩處大意，其餘對白是創作。
- History: compressed from public sources such as the *Ming History* biography of Wang Shouren. Only the sense of “once he doubts, the matter is already moving” and “there is the law of the state” stay close to his words. The rest of the dialogue is written for the game.

## 六小時裡怎麼做出來 / How it was made

二〇二六年十二月十六日，一場大約六小時的 Grok Bot 工作。先把一夜的戲做成可以走完的兩條路，再一輪輪補上水墨、樓船、卷宗、立繪、圖示、觸控、招牌法術和預告。畫是新畫的，曲子是合成的，沒有從舊作拆素材。

On 16 December 2026, in one Grok Bot session of about six hours. The night was made playable on two routes first, then painted over in rounds: the ink wash, the flagship, the ledger, the portraits, the icons, touch controls, the signature spells, and the trailer. The pictures are new, the music is synthesized, and nothing was lifted from an older game.

## 還差什麼 / Remaining gaps

離《軒轅劍參》還遠的，主要是這些：

- 走路仍是正面、背面各兩幀，側面用站立的側影，不是四向各四幀。
- 標題與吉安更接近古琴，仍是合成的。沒有錄下來的樂器，也沒有人聲。
- 黃家渡、八字腦、樵舍仍收成一夜，不是三張自己的地圖。
- 城裡進得去的屋子只有藥鋪、客棧、府衙。客棧掌櫃的臉仍是程式畫的。
- 字是思源宋體，清晰，但不是一九九九年那種點陣明體。

What is still short of a 1999 Chinese RPG:

- Walking is still two frames for front and back, and the side view is a standing profile, not four frames in each of four directions.
- The title and the town are closer to a qin, and still synthesized. There is no recorded instrument and no voice.
- Huangjiadu, Bazinao, and Qiaoshe are still one night, not three maps of their own.
- The only rooms you can enter are the shop, the inn, and the yamen. The innkeeper’s face is still drawn in code.
- The type is Source Han Serif: clear, and not a 1999 bitmap Ming face.
