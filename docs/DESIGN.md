# RH Phone design proposal

[简体中文](DESIGN.zh-CN.md) · [Overview](../README.md) · [Discuss](https://github.com/RoshutsuH-Community/RH-Phone/discussions) · [CC BY-NC-SA 4.0](../LICENSES/CC-BY-NC-SA-4.0.txt)

## When does an item need an app?

Consider a new piece of equipment with a remote. Register the item, model, shelf and price with Core and both the PC and phone can show the same product. Register a toggle and a key with Mod Manager and players can edit the same setting from Options or the phone. The author only needs a custom app for a dedicated remote screen.

| Player action | Phone provides | Owner of the result |
|---|---|---|
| Shopping, abilities and quests | Lists, details, confirmation, results and notifications | Core and gameplay providers handle quotes, delivery, abilities and progress |
| Mod Manager | Home icon, narrow view, back navigation and search entry | Mod Manager owns discovery, validation, key conflicts, saving and change notifications |
| Custom app | Icon, launch, navigation, notifications, styling, input and close | The author owns behavior, eligibility, assets and persistent data |

Phone requires RH Core. Both foundation mods expose their own interfaces without Phone. We propose hiding just the Mod Manager app when its provider is absent. Would an explanation be more useful?

## From discovery to close

1. **Register.** A loaded mod supplies a stable app ID, icon, title, suggested order, requirements, availability, pages and close handler. One mod may register several apps. Repeating a registration cannot duplicate the icon. The phone displays installed content only.
2. **Open.** Check the current save, scene and provider. Hide absent apps. Explain temporary restrictions. A notification may open a detail page after checking that the target still exists.
3. **Use.** Reuse the phone's pages, lists, controls, dialogs and navigation. Chat can return movement controls to the game. A camera app may retain camera input. Ask Core to coordinate pauses and withdraw only this page's request.
4. **Close.** Back navigation, scene changes and page failures release input and temporary subscriptions. Closing the phone preserves completed purchases. Removing an app preserves its provider's save data.

Players can drag icons, move them across pages, rearrange the dock and hide apps. Stable IDs keep positions through renames and translation. New apps fill gaps. A reinstalled app should recover its previous place if that space is still free.

## Whole-device themes

| Layer | What can change | What must survive |
|---|---|---|
| Hardware | Shell, bezel, screen ratio, corners, cutouts, physical keys and hit regions | Navigation and close controls stay accessible |
| System | Status bar, grid, dock, icons, notifications, navigation keys and transitions | Reflow icons into the usable area and move overflow to the next page |
| Apps | Fonts, buttons, cards, text fields, toggles and chat bubbles | Prefer shared widgets and retain a working fallback for custom screens |
| Preferences | Wallpaper, banners and icon layout | Store separately from the device skin. Remember each layout |

Artists can provide a preview, acquisition conditions and a shop listing. Players can cancel a preview. An owned skin offers **Use** without charging again. If a skin disappears, keep ownership and fall back to the default appearance. A different shell preserves phone level, personal data and equipped abilities.

## Six abilities learned. Which two do you take outside?

This is an optional progression idea. The numbers are examples. Suppose the player knows six abilities and the phone grants two slots. Equip Light Step and Crisis Focus before leaving home and the display reads **2/2 equipped**.

| Player action | Slots |
|---|---|
| Buy or learn a third ability | Still 2/2. Track learned and equipped separately |
| One effect has never triggered, another is cooling down or one is toggled off | Still 2/2. Equipping takes a slot until removal |
| Cancel a swap | Keep both original choices |
| Remove one ability | 1/2. Its cooldown continues |
| Upgrade to three slots or change the skin | Upgrading gives 2/3. Changing a skin leaves capacity alone |

Phone level supplies capacity. Core tracks the equipped list. Ability authors decide triggers and effects. Consumables with no equip step cost no slots. We propose preserving existing saves until the player opts in. Prices, levels, capacity and when swaps are allowed are open questions.

## First contributions

- Can a new product and a setting appear on the phone with no custom pages?
- A notification opens a remote after the item has been sold. What should players see and where should Back take them?
- Would you contribute a full theme, an icon pack or a layout? Should players be able to swap abilities at safe locations while outside?
