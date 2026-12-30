# LEONIDA TCG

![LEONIDA TCG: trade with real players, inside a single-player game](images/banner.jpg)

**A trading card mod (Working with VISE)**

Tired of hunting collectible cards all over Leonida? LEONIDA TCG turns card collecting into a real trading card game, and now lets you trade with **real players, inside a single-player game**.

## 🎬 Official Trailer

https://github.com/user-attachments/assets/e98302ea-c2c3-4d4a-a607-1c47bad7ee95

## 🔧 New in version 1.4.2: controls fix

On some launchers, controllers and keyboards could do nothing in WhatNut, and buttons could act on the game behind it. The controls now work there too. If yours already work, nothing changes.

## 🛠️ New in version 1.4.1: WhatNut fixes

If WhatNut wouldn't open, or wouldn't let you sell, this update is for you.

- **Sales stuck on "The game is not ready yet"**: fixed. The mod no longer waits for the game before you can sell. Just give it about 30 seconds after loading your save.
- **"Leonida TCG plugin 2.28 is missing"**: fixed for players with a lot of mods. The mod now takes 2 VISE event slots instead of 32, which also leaves more room for your other mods.
- **"Phone screen not found"**: fixed. WhatNut could refuse to open for a whole game session. If something goes wrong, it now tries again each time you open the app.
- **Sales right after loading a save**: a sale could show an error, then go through later. It is now refused right away, and your card stays in your collection. Try again a few seconds later.
- **Some cards not set up**: fixed. Two parts of the mod could mix up their messages when the game started.
- **Clearer messages**: WhatNut now tells you which plugin is not running, or if your game version is not supported.

## 🆕 New in version 1.4

**Rip. Flip. Collect. Now in full 3D.**

- **New pack openings**: packs tear open and cards flip in real 3D, with new lighting, reflections and lettering, and more suspense for the rare ones.
- **New binder**: a real 3D album. Turn the pages, take a card out of its pocket, look at it up close and flip it to see the back of its set.
- **Sorting by edition**: when you sell on WhatNut Online, pick an edition first and find your card faster.
- **SFX volume**: sound effects are much softer, and you choose how loud they are. Press Y in the binder: Normal, Soft, Very soft or Off.
- **Xbox 360 controllers**: now supported in WhatNut, when opening packs and in the binder.
- **White cards fixed**: for some players on recent VISE versions with frame generation, cards were white or invisible. They now show up properly, with no setting to change.

## 🛒 Buy boosters

![Buy boosters at pawn shops](images/1-buy.jpg)

Walk into any pawn shop, lock on to the clerk and buy a pack for **$20**. Up to 5 packs per in-game day.

## ✨ Rip them open

![Rip them open: 5 cards per pack, now in full 3D](images/2-open.jpg)

Tear the pack open in **full 3D**, then flip your **5 cards** one by one. Some are rarer than others... good luck.

<details>
<summary><b>See the drop rates</b></summary>

Each pack holds 5 cards, and the 5th card is at least Bronze.

| Rarity | Cards 1–4 | Card 5 |
|---|---|---|
| Standard | 55% | — |
| Color | 33% | — |
| Bronze | 8% | 60% |
| Silver | 3% | 30% |
| Gold | 1% | 10% |

Any card can also be replaced by one from a special set:

| Special set | Chance |
|---|---|
| Uncommon (the 5 other original editions) | about 1 pack in 3 |
| B&W Wasted | about 1 pack in 8 |
| Leonida Legendary | even rarer... |

</details>

## 🃏 Collect them all

![6 original editions, 25 sets, 556 cards](images/3-sets.jpg)

**556 cards across 25 sets**, including 6 original editions: *Urban Legends*, *A Better Paradise*, *Consume!*, *Leonida Unfiltered*, *Midnight Motors* and *B&W Wasted*. And a few **Legendaries**, if you're lucky.

Every card you pull is also added to your in-game safehouse collection.

## 📖 Your binder

![Turn the pages: a real album for all 556 cards](images/6-binder.jpg)

Open your album and turn the pages, set by set. Empty pockets show what you're still missing.

Take a card out of its pocket to look at it up close, then flip it to see its back.

## 📱 WhatNut, your card trading app

![WhatNut, the card trading app on your in-game phone](images/4-app.jpg)

An app on your in-game phone, next to all the others. The money goes to BuckMe.

- **Market**: card prices that move every day, and market news.
- **Offers**: daily buyers contact you. Accept, or push for a better price.
- **Live auctions**: go live and let the bids climb.

You can also sell your cards at any pawn shop.

## 🌐 WhatNut Online: real players

![Real players, inside a single-player game](images/5-online.jpg)

Put a card up for sale in your solo game. A real player buys it in *theirs*. You get paid in *yours*.

Open WhatNut on your in-game phone, go to the **Online** tab and join the market.

- **Buy**: the price is taken from your BuckMe and the card joins your collection.
- **Sell**: pick an edition, then a card, and set your price. It leaves your collection, and you can take it back until someone buys it.
- **Collect**: once it's sold, get your money in *My sales*. BuckMe needs enough room for the full amount; if it's full, your money waits for you.
- **Fair play**: 10 sales and 10 purchases a day, 1 Legendary for sale a day, and a highest price for each card. Two players on the same internet connection can't trade with each other.
- **Save your game** after collecting money or taking a card back. Reloading an older save would lose it.
- **If a sale isn't confirmed** after a menu changed your money, reload your save and try again.
- **Privacy**: the server keeps your chosen name, avatar, sales and a scrambled print of your connection, never the address itself. You can delete your account in the app.

Online is optional: everything else works without it.

## Requirements

- **Compatible with VISE 0.6.0 and newer** (with vise-luau, vise-mnk and the `scripts\lib` library shipped with VISE)
- **Recommended: VISE 0.9.0 or newer**
- **4 languages**: English, French, Spanish and Italian, following your game language

## Installation

1. Close the game.
2. Download the latest release and extract it **into your VISE folder** (the one holding `plugins` and `scripts`), merging folders. You should end up with:
   ```
   plugins\tcg-cards.asi, tcg-market.asi, tcg-market.ini
   scripts\tcg.luau, tcg_art.luau, tcg_coll.luau, tcg_lab.luau, tcg_market.luau, tcg_tool.luau
   scripts\lib\tcg_*.luau
   scripts\tcg\, scripts\tcg_market\   (images and sounds)
   ```
3. Start the game. The first launch takes a little longer while the images are unpacked. After a few minutes, a tip tells you that card boosters are now sold at pawn shops.

**Updating from an older version?** Follow the same steps and replace the files when asked. Your cards and boosters are kept.

## Controls

| Action | Controller | Keyboard |
|---|---|---|
| Buy a pack (at a pawn shop clerk) | LT on the clerk, then X | Right mouse on the clerk, then X |
| Open a pack / the binder | "LEONIDA TCG Booster" / "LEONIDA TCG Binder" in the weapon wheel (tools slot) | same |
| Pack: tear open, flip cards | A | Enter |
| Pack: show all cards | Y | Space |
| Pack: close | A or B | Enter or Esc |
| Binder: change set | LB / RB | Q / E |
| Binder: choose a card | Left stick or D-pad | Arrows |
| Binder: take out a card, flip it | A | Enter |
| Binder: SFX volume | Y | V |
| Binder: put the card back, close | B | Esc |
| WhatNut: open | WhatNut icon on the in-game phone | same |
| WhatNut: move, select, back | D-pad, A, B | Arrows, Enter, Esc |
| WhatNut: change tab | LB / RB | Q / E |

## Version safety

The plugin checks the game code itself at startup, so any launcher works as long as the game files are the same. On a different game build, it touches nothing in game memory and the mod runs in a safe reduced mode (mod packs and binder only: F3 buy, F4 open a pack, F5 binder, or LB + down / up / left on the controller).

## Uninstall

Delete `plugins\tcg-cards.asi`, `plugins\tcg-market.asi`, `plugins\tcg-market.ini`, `scripts\tcg*.luau`, `scripts\lib\tcg_*.luau`, and the `scripts\tcg` and `scripts\tcg_market` folders.

<details>
<summary><b>Previous versions</b></summary>

### Version 1.3

- **WhatNut Online**: sell your cards to real players, and buy the ones you're missing.
- **Your profile**: pick your own name and one of 20 avatars.
- **Top sellers**: a leaderboard for the week and for all time.
- **PS4 and PS5 controllers fixed**: they now work directly in WhatNut, when opening packs and in the binder.

### Version 1.2.1

- **WhatNut controller fix**: buttons and tabs now work for players whose controller was ignored or opened another app.
- **WhatNut flickering fix**: the phone's home screen no longer flashes over the app.

### Version 1.2

- **WhatNut, a card trading app on your in-game phone**: daily prices, live auctions, buyers and market news.
- **Over 3 times less disk space**: about 160 MB once installed instead of 520 MB, with the same image quality.
- **5 boosters a day**: pawn shops now sell up to 5 boosters per in-game day.

### Version 1.1

- **66 new cards in 6 new sets**: *B&W Wasted*, *A Better Paradise*, *Leonida Unfiltered*, *Urban Legends*, *Midnight Motors* and *Consume!*
- **Over 3 times smaller download**: images are unpacked automatically on first launch.
- **Works with frame generation** (use borderless windowed mode).
- **Smoother start**: no more freezes, stutters or card notifications when a game loads.

</details>

---

Everything here is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/neuralagent001) ☕
https://www.libertycity.net/user/Neural001/
*Unofficial fan mod.*
