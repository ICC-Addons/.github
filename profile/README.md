# ICC-Addons

Addons for **WoW Forever**, made by a small group of friends.

## Addons

| Addon | What it does | Download |
|---|---|---|
| [**LFG Inbox**](https://github.com/ICC-Addons/LFGInbox) | Collects the whispers you get while your LFG listing is up into one window, and closes the whisper tabs they open. | [Latest release](https://github.com/ICC-Addons/LFGInbox/releases/latest) |
| [**Tooltip Tidy**](https://github.com/ICC-Addons/TooltipTidy) | Cleans up tooltips and separates the lines added by different addons. | [Latest release](https://github.com/ICC-Addons/TooltipTidy/releases/latest) |
| [**Forever Prof Guide**](https://github.com/ICC-Addons/ForeverProfGuide) | 1–300 leveling steps and shopping lists for seven professions, priced live from Auctioneer. | [Latest release](https://github.com/ICC-Addons/ForeverProfGuide/releases/latest) |
| [**HealerMana**](https://github.com/ICC-Addons/HealerMana) | Shows your group's healers' mana % at the top of the screen. Low mana gets big. | [Latest release](https://github.com/ICC-Addons/HealerMana/releases/latest) |
| [**Mage Utilities**](https://github.com/ICC-Addons/MageUtilities) | Helpers for mages, starting with an Arcane Blast stack tracker and timer. | [Latest release](https://github.com/ICC-Addons/MageUtilities/releases/latest) |
| [**Bank Restock**](https://github.com/ICC-Addons/BankRestock) | Tops up your consumables from the bank to the minimums you set, whenever you open it. Alerts you when the bank runs low. | [Latest release](https://github.com/ICC-Addons/BankRestock/releases/latest) |

## Installing an addon

1. Click **Latest release** for the addon you want, and download the `.zip` under **Assets**.
2. Unzip it into:
   ```
   World of Warcraft\_forever_\Interface\AddOns\
   ```
   You should end up with `...\Interface\AddOns\AddonName\AddonName.toc`, not a folder inside another folder.
3. Start the game (or type `/reload`), and check that the addon is ticked in the AddOns list.

To update an addon, download the new zip and replace the old folder. Your settings are saved separately, so you won't lose them.

## For developers

Start every new addon from the [**addon-template**](https://github.com/ICC-Addons/addon-template) repo: click **Use this template**, and follow the checklist in its README.
