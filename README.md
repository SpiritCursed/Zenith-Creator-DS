# Zenith Creator DS

Zenith Creator DS is a Windows editor for **Dragon Quest IV, V and VI** on Nintendo DS. Redesign a town, change who joins the party, rebalance battles or choose the music that plays when you sail away.

**You need a legally obtained European, US or Japanese copy of Dragon Quest IV, V or VI for Nintendo DS.** Keep a clean dump of your own game for patch exports.

[Download Zenith Creator DS 1.0 for Windows x64](https://github.com/SpiritCursed/Zenith-Creator-DS/releases/download/v1.0/Zenith-Creator-DS-v1.0-win-x64.zip)

Extract the ZIP and run **Zenith Creator DS.exe**. Press **Ctrl+O** or choose **File > Open ROM** and select an `.nds` or `.srl` file. **File** shows the game, region, four-character game code and whether the file matches the clean release. You can reopen an edited ROM and continue working on it.

## Feature overview

| Tab | What you can do |
| --- | --- |
| [Maps](#local-maps) | Edit terrain, buildings, characters, [events](#events-and-flags), [encounters](#overworld-and-encounters) and [overworld music](#overworld-music). |
| [Database](#party-and-monster-recruitment) | Change party growth, [vocations](#vocations), [enemies and spells](#enemies-and-battle-actions), [items](#items-and-equipment), [text and audio](#text-and-audio). |
| [Graphics](#sprites-and-battle-effects) | Preview animations and exchange sprite sheets, icons and tilesets. |
| [Flags](#events-and-flags) | Find the scripts and story checkpoints that use a flag. |
| [Custom](#custom-start) | Select the [game text language](#languages), starting location, party, inventory and revival point. |
| [File](#saving-and-exporting) | Save an edited ROM or export a BPS patch. |

## Languages

Use the picker beside the theme switch in the top right to change the interface at any time. Choose **English**, **日本語**, **Français** or **Español**. This changes editor labels without touching your ROM.

Use **Custom > Game text language** to choose which messages and names to display and edit. Apply pending edits before switching. Japanese copies have a single text language, so the selector stays on **日本語**. For example, you can keep the editor in Spanish while editing French dialogue. Switch to English under **Custom** and reopen **Database > Text** to compare the same message ID when both languages have it.

| ROM region | Default game text | Other text available |
| --- | --- | --- |
| Europe | English | French, Spanish, German, Italian |
| USA | English | French, Spanish |
| Japan | Japanese | None |

All three regions support the same tools for each game. Switching the interface also updates open dialogs, field descriptions and search labels. Names, dialogue and menu choices from the game stay in the selected text language.

## Local maps

In **Maps > Local maps**, search by place name or floor ID. Select a result to open the 3D view. Drag a divider to give the map or the object list more room.

- Shape terrain in **Map Shell**, mark walkable areas in **Collision** and place scenery in **Objects**. In **Functional**, select a chest, barrel or pot and click **Configure** to edit its contents.
- Link rooms in **Events > Teleports**. Set battle backgrounds for random and scripted fights in **Enemies**.
- Left-click to select and **Ctrl+click** to add to your selection. Drag the handles to move, hold **Shift** to stretch or **Ctrl** to snap. **Delete** removes supported objects. **Esc** clears a selection or cancels placement.

To move the camera, right-drag or **Alt+left-drag** to orbit. Middle-drag or **Shift+left-drag** away from a handle to pan. Scroll to zoom. **F** or **Home** resets the view.

![A pot selected in Strathbaile with the Dragon Quest IV 3D map editor](screenshots/local-maps.png)

## Overworld and encounters

Choose a world under **Maps > Overworld**. Middle-drag to pan, scroll vertically, use **Shift+wheel** to scroll sideways and **Ctrl+wheel** to zoom.

- **Tiles** lets you paint with the left button and sample with the right. **Shift+left-drag** selects a rectangle. Drag inside it to move it. **Shift+right-drag** copies a brush, left-click stamps it and right-click clears it.
- **Entities** and **Vehicles** let you drag markers to new coordinates. Toggle collision and logic overlays to check routes and destinations.
- In **Encounters**, click a region and preview its enemies. Choose **Add pool** or **Remove** to change the groups that can appear there. Enter a rate and click **Set** or press **Enter**. Dragon Quest V can use different pools for childhood, adulthood and sailing.
- Open **Database > Encounter pools** to edit which monsters appear together, their relative chances and their group sizes.

![Dragon Quest V encounter pools for childhood, adulthood and sailing](screenshots/overworld.png)

## Overworld music

Open **Maps > Overworld > Music**. Each row represents a situation where the game chooses a track. Open a row's list, choose a track from the current game and click **Apply**. **Defaults** fills in the original choices for review. Click **Apply** to commit them.

| Game | Situations | Tracks | When each track plays |
| --- | ---: | ---: | --- |
| Dragon Quest IV | 16 | 50 | Chapters 1 through 4, early Chapter 5, the hero alone, the hero leading a party, other party leaders, Azimuth and Nadiria, ship and balloon. |
| Dragon Quest V | 7 | 75 | Overworld, Faerie World, Nadiria, ship, flying carpet, Zenithia and flying dragon. |
| Dragon Quest VI | 9 | 85 | Dream World, Real World, Underwater World, Dread Realm, sailing, underwater ship, flying bed, flying carpet and Pegasus. |

For example, give **Early Chapter 5**, **Hero alone** and **Hero leads party** three different tracks. When another character leads, the game uses that leader's row. Characters listed together, such as Alena, Kiryl and Borya, share one choice.

![Chapter and leader music choices in Dragon Quest IV](screenshots/music.png)

## Events and flags

Open **Maps > Local maps** and select the floor where the scene takes place.

- In **Sprites**, search for a name or line of dialogue. Press **Enter** to find the next match. Change the character's position, facing and dialogue, or edit a shopkeeper's stock. On multilingual copies, new lines start as `...` in the other languages. Choose each language in **Custom** to fill them in.
- In **Events > Scenes**, select a step in the sidebar and press **Enter** or **Space** to inspect it. Edit its settings below the map.
- Use **Ctrl+D** to duplicate a step, **Alt+Up** or **Alt+Down** to reorder it, **Delete** to remove it and **Ctrl+Enter** to apply.
- Search **Flags** by name, location, script or a decimal or hexadecimal ID. Select a flag to see which scripts and New Game checkpoints use it. Refresh the list after changing a scene.
- In **Dragon Quest VI**, open **+ Module > View retail story chains** to follow a quest across scenes. Select a chain to see which flags change, which lines play and how the player's answers affect the outcome.

![Dialogue conditions for Aigneas in Burland Castle](screenshots/events.png)

## Party and monster recruitment

Select a character in **Database > Party Configuration**. Use the tabs above the character list to switch pages.

- Set names, portraits, starting stats, equipment and actions. Open **Level growth & learning** to change how stats develop and when the character learns an ability.
- In **Dragon Quest V**, select a species in **Monster Recruitment**. Choose a recruitment chance preset. The three values apply to the first, second and third recruits of that species. Check the four nicknames or open **Growth & Learning**. Choosing a portrait or a menu sprite updates both images.
- Click a row to inspect it, choose replacement values from the lists and apply the changes before selecting another character.

![Slime knight recruitment chances and graphics in Dragon Quest V](screenshots/recruitment.png)

## Vocations

In **Dragon Quest VI**, open **Party Configuration > Vocations** and select a vocation.

- Edit stat modifiers, battles per rank, rank traits and learned abilities. Select a rank to change its rewards.
- For an advanced vocation such as Gladiator, use **Add requirement** to choose a prerequisite and rank. Set whether all or any must be met. **Remove last** removes the final requirement.
- Edit the vocation name and each rank title. French, Spanish, German and Italian game text also offers **Feminine names and titles**.
- **Create custom vocation** starts with a copy of the selected vocation. Click **Apply vocation changes** to keep your edits.

![Gladiator unlock requirements and stat modifiers in Dragon Quest VI](screenshots/vocations.png)

## Enemies and battle actions

- Select a monster in **Enemy Data** to edit stats, rewards, drops and resistances. Click an **Actions** slot to assign a move, change how the monster chooses its moves and preview the animation.
- Open **Spells & Abilities** to edit a move shared by several users. For Frizz, you can change the MP cost, choose targets and set separate damage ranges for party members and monsters. Use **Create private copy** to make a variation without changing the original move.
- In **Type damage**, set a percentage for each monster type and click **Apply type damage**. For example, 200% doubles damage against dragons. If several types match, their multipliers combine.

![A green dragon's action slots and Poison Breath animation in Dragon Quest IV](screenshots/enemies.png)

## Items and equipment

- Choose **Usable Items**, **Key Items** or **Equipment**. Search by name or ID, then select an item to edit its name, description, icon, price and sorting order. **New item** uses an available slot.
- Use **Field Action** to choose what happens outside combat and **Battle Action** to assign a move during a fight. Edit shared moves under **Spells & Abilities**.
- For equipment, select who can wear it and adjust its bonuses and special effects. Step through a weapon's attack effect frame by frame. Click **Apply item** to keep your changes.

![Silver Tarot Cards, item prices and attack bonus in Dragon Quest IV](screenshots/items.png)

## Text and audio

- In **Database > Text**, search for a phrase or message ID. Filter by map, category or unused slots. Click a result to see a cleaned preview, edit the raw text and click **Apply**. Keep the name placeholders and control codes the game needs. Undo and redo affect the language you edited.
- In **Database > Audio**, select a music or sound effect entry. Export a sequence as SSEQ or import a MIDI or SSEQ file into a compatible slot.
- Under **Local maps > Audio**, choose a floor and select its music. Dragon Quest IV and V have day and night choices. Dragon Quest VI uses one track per map.

![Dragon Quest VI audio sequences and import controls](screenshots/audio.png)

## Sprites and battle effects

- Select a character and direction in **Graphics** to preview a walk cycle. Export a sheet as PNG and import your edited artwork. You can also edit item icons and overworld tilesets.
- In **Enemy animations** and **Battle effects**, click **Play** to check timing. Use **Prev** and **Next** to inspect placement. Duplicate a frame or add a part, then edit its position, scale and rotation.

![A mottle slime animation and the sprite parts used to draw it in Dragon Quest VI](screenshots/graphics.png)

## Custom Start

Under **Custom**, set **Start mode** to **Custom local-map start** and choose a map and story checkpoint. Set **X** and **Z** to a walkable position and **Y** to its height.

- Choose starting gold and bag contents, select party members and set their levels and equipment. Story guests use their fixed starting values.
- Start at a different chapter in **Dragon Quest IV**, place recruited monsters in the party or in storage in **Dragon Quest V**, or set starting vocations and ranks in **Dragon Quest VI**.
- In **Defeat and Revival**, choose a church and edit the solo and party messages. Keep `{name}` where the game should insert the character’s name.
- Check **Starting items only** to show just the items with a starting quantity above zero. Click **Apply startup** when ready.

![Japanese Dragon Quest V starting party and revival messages in the English interface](screenshots/custom-start.png)

## Saving and exporting

- Use **Apply** on the page you edited. In Maps and Database, press **Ctrl+Z** to undo and **Ctrl+Y** or **Ctrl+Shift+Z** to redo.
- **Ctrl+Shift+S** opens **File > Save ROM As**. Choose a new filename to preserve the original.
- **File > Export BPS Patch** saves the changes against a clean copy of the same game and region. If you opened an edited ROM, choose the matching clean ROM when prompted. The patch includes earlier edits and any changes applied in this session.
