# Yoshi

Kleine Client-Mod für **Hypixel SkyBlock** auf **Minecraft 26.2 (Fabric)**.

## ⬇️ Download

**[yoshi-2.46.1.jar herunterladen](https://github.com/ReZYoshi/Yoshi-Releases/raw/main/download/yoshi-2.46.1.jar)** und die `.jar` direkt in den `mods`-Ordner legen.

> ⚠️ **Nicht** den grünen Knopf „Code → Download ZIP“ benutzen: Die `Yoshi-main.zip` ist nur der Quellcode und
> funktioniert im `mods`-Ordner nicht. Falls sie dort liegt, löschen und stattdessen die `.jar` von oben nehmen.
> Bei einem Update von Hand die alte `yoshi-….jar` aus dem `mods`-Ordner entfernen, damit nur eine Version drin ist.

**Updates ab 2.20.20:** Yoshi meldet neue Versionen im Chat und oben im Menü. Ein Klick auf **[Update]** lädt sie
herunter, beim Schließen von Minecraft wird sie automatisch installiert (die alte Version landet in
`config/yoshi-update/old`). Abschalten unter General → Check for Updates.
Ab 2.24.0 kommt beim Start ein Fenster: **Update & Restart** lädt die neue Version, schließt das Spiel und startet
die Prism-Instanz von selbst neu.

## Features

**Third Person**
- Deine große Ego-Hand mit Item (inkl. Viewmodel-Mods wie SkySoft) auch in der Third-Person-Ansicht (F5, von hinten)
- Item und Schwingen an der eigenen Spielfigur ausblenden
- Fadenkreuz bleibt in F5 sichtbar
- Skip Front View: F5 springt nach der Ansicht von hinten direkt zurück in die Ego-Perspektive

**Slayer Overlay**
- Zeigt, wie viele Kills du noch bis zum Boss-Spawn brauchst (exakt bei „x/y Kills“, gemessen bei Combat XP)
- Fortschritt, Kills pro Minute bzw. XP pro Kill, „Boss spawned!“ mit Spawn-Zeit
- Nur in den Gebieten sichtbar, in denen dein Slayer spawnt (abschaltbar)
- Session-Stats: Bosse (+ pro Stunde), Quest-Zeit, Session-Zeit
- Slayer-Level: XP bis zum nächsten Level, wie viele Bosse noch fehlen und ein Fortschrittsbalken (nach dem ersten Boss, pro Profil; lernt, wie viel XP ein Boss gibt, und rechnet den XP-Bonus von Mayor und Minister wie Aatrox automatisch ein)
- Umschaltbar auf Total (alle Bosse und die gesamte Zeit pro Slayer-Stufe): Knöpfe im Inventar oder im Menü
- Bestzeit: schnellster Boss-Kill der Session und insgesamt, pro Slayer und Stufe (abschaltbar)
- Kleines Extra-Panel „13 kills to spawn“ für die Bildschirmmitte: zeigt „Boss spawning!“, sobald alle Kills erledigt sind, und verschwindet, wenn der Boss da ist

**Slayer Alerts und Boss Highlight**
- Große Warnung mit Sound, wenn dein Boss oder ein Miniboss spawnt, und ein Ping, wenn du deinen Boss cocoonst (im HUD-Editor verschiebbar)
- Chat-Nachricht mit der Kill-Zeit (Spawn bis Kill, dazu die Zeit inklusive Spawnen), auch wenn du den Boss cocoonst (mit „(cocooned)“)
- Umrandung in frei wählbarer Farbe für deinen Boss und deine Minibosses (optional alle Minibosses)
- Linie vom Fadenkreuz zu deinem Boss (ohne Boss zu deinem nächsten Miniboss), verschwindet, wenn du nah dran bist

**Storage Overlay** (Inventory › Storage & Value)
- Ersetzt das `/storage`-Menü durch eine Übersicht aller Ender-Chest-Seiten und Backpacks als Karten mit ihrem Inhalt (gespeichert, sobald du eine Seite einmal geöffnet hast)
- Suche (Klick ins Suchfeld oder Strg+F) über Namen und Lore, Treffer leuchten auf, Strg+A markiert alles, beim Wiederkommen ist sie leer; Rarity-Farben, Tooltips, Füllstand pro Seite
- Klick auf eine Karte öffnet die Seite; die Übersicht bleibt dabei offen, die offene Seite und dein Inventar sind direkt bedienbar, Klick auf eine andere Karte springt dorthin
- Karten in einem festen Raster, Spalten pro Reihe per Button im Kopf (Auto, 2-6)
- „Vanilla“ bleibt für alle Seiten aktiv, bis du oben rechts auf „Yoshi Overlay“ klickst
- Hintergrund-Transparenz einstellbar (0 % = Welt klar sichtbar), Rarity-Farben wie beim Rarity Overlay, „Vanilla“ zeigt das normale Menü

**Enchant Colors** (Inventory › Items)
- Enchants im Tooltip eingefärbt wie bei SkyHanni: Max-Level in Regenbogenfarben, hohe Level gold, normale blau, niedrige grau, Ultimates lila
- Die Max-Level werden beim Start aktuell aus SkyHanni-REPO geladen, neue Enchants bleiben blau

**Craft Helper** (Inventory › Items)
- Ziel setzen: in einem Menü (oder in der SkyBlock Item List) mit der Maus über ein Item und **K** drücken, oder `/yoshi craft <Item> [Anzahl]`; im Rezeptfenster der Item List per ⚒-Knopf
- Liste mit dem Rezeptbaum (Werkbank und Forge) und wie viel du hast / brauchst; zählt Inventar, Storage und Sacks (jeden Sack einmal öffnen, danach folgen die Mengen den „[Sacks]“-Chatnachrichten und Bazaar-Verkäufen wie „Sell Sacks Now“)
- Sind alle Zutaten da, öffnet der **Craft**-Button im Kopf das Hypixel-Rezept mit Supercraft (nimmt Items aus Inventar und Sacks)
- Ansichten: Baum, nur die direkten Zutaten, oder nur die Grundmaterialien (Klick auf die Kopfzeile wechselt); Enchanted-Materialien werden nicht bis zum Rohstoff aufgelöst (einstellbar)
- In Menüs: Mausrad scrollt, Klick auf eine Zeile kopiert die fehlende Menge und öffnet die Bazaar- oder AH-Suche; Meldung, sobald alles da ist
- Kosten mit Insta Buy und Buy Order: Gesamtkosten, was du mit deinen Items noch zahlen musst, Verkaufspreis des fertigen Items und Profit
- Zutaten, die billiger zu kaufen als zu craften sind, werden gekauft statt aufgelöst
- Zutaten, die es nicht im Bazaar gibt (z. B. Block of Iron, Wooden Hoe, Sticks, Truhen), werden bis zum Material aufgelöst, auch Ofen-Items wie Glas oder Stein
- In Menüs an der Titelzeile verschiebbar, Strg+Mausrad ändert die Größe, × schließt ihn

**Search Overlay** (Inventory › Menus)
- Ersetzt das Such-Schild im Bazaar, Auktionshaus, Museum, Pet-Menü, Bestiary, RNG Meter, Rezeptbuch und weiteren Menüs durch ein Suchfenster
- Vorschläge mit Icon und Rarity-Farbe beim Tippen, immer nur das, was man in dem Menü finden kann (im Bazaar und Auktionshaus nur, was dort wirklich verkauft wird; im Museum auch Sets)
- Pet-Menü, Accessory Bag, Abiphone und Hunting Box: einmal alle Seiten öffnen, danach werden nur noch deine eigenen vorgeschlagen
- Deine letzten 3 Suchen pro Ort, mit × löschbar; Pfeiltasten + Enter, Tab übernimmt einen Vorschlag, Esc bricht ab

**Inventory HUD** (Inventory)
- Dein Inventar (27 Slots) dauerhaft als Panel auf dem Bildschirm, aktualisiert sich live, verschiebbar und skalierbar im HUD-Editor
- Hintergrund-Transparenz (0 % = nur die Items) und Rarity-Farben einstellbar
- Animationen: verschobene Items fliegen in ihren neuen Slot (auch von/zur Hotbar), neue Items ploppen auf, gedroppte oder verbrauchte Items schrumpfen weg

**Custom Hotkeys** (Yoshi › Hotkeys)
- Beliebig viele Hotkeys anlegen: Taste oder Maustaste (Links-, Rechts-, Mittelklick, Maus 4/5 ...) + Befehl (z. B. `/warp hub`) oder Chat-Text, einzeln an/aus, funktioniert nur im Spiel (nicht in Menüs/Chat)
- **Second Keys**: zweite Taste für eine normale Aktion (Rechtsklick, Linksklick, Springen, Sneaken, Hotbar 1–9 ...), z. B. Teleportieren auch auf F; die normale Taste geht weiter, auf Wunsch nur mit dem Aspect of the Void / End in der Hand

**Item Lock & Clean Inventory** (Inventory)
- Gesperrte Items lassen sich auch nicht verkaufen (NPC-Shops; „Sell Inventory Now“ nur, wenn ein gesperrtes Bazaar-Material dabei ist; Shift+Klick verkauft trotzdem), salvagen, auktionieren oder traden
- Item mit **V** (einstellbar) im Inventar sperren: gesperrte Items lassen sich nicht droppen, auch nach Kiste/Storage rein und raus (gemerkt über die SkyBlock-UUID), dezentes Schloss-Symbol im Slot, in der Hotbar und im Inventory HUD (nicht bei Vorschau-Items wie im Loadout-Menü)
- Trank-Effekte (HUD und neben dem Inventar), den Rezeptbuch-Button und den Offhand-Slot ausblenden
- **Equipment im Inventar**: Necklace, Cloak, Belt und Gloves als Spalte links vom Crafting-Feld (statt des Offhand-Slots), mit Rarity und Tooltip; Klick öffnet `/equipment`. Wird aus `/equipment`, Equipment Sets und dem Loadouts-Menü gelesen und folgt Loadout-Wechseln sofort (einmal `/eq` öffnen, damit Yoshi dein Equipment kennt)
- Schloss-Symbol bleibt auch bei Rüstung mit Reactive-Skin stehen
- **Inventory Buttons** (Inventory › Menus, standardmäßig aus): kleine Knöpfe rund ums Inventar und unter dem Crafting-Feld, die einen Befehl ausführen (`/pets`, `/wardrobe`, `/bz`, `/warp hub` ...). Im Editor auf ein **+** klicken, Befehl eintippen, fertig: das passende Icon kommt von selbst oder du suchst eins aus. Ziehen verschiebt, Startset mit 15 Knöpfen inklusive, auf Wunsch auch in Kisten und anderen Menüs; Rechtsklick auf einen Knopf öffnet den Editor
- **Attribute Guide** (Inventory › Menus): Panel neben dem Attribute Menu, der Hunting Box und den Shards im Bazaar mit den günstigsten Attributen zum Leveln (nächstes Level oder bis Max, Insta Buy oder Buy Order). Linksklick auf eine Zeile sucht den Shard im Bazaar und kopiert die Anzahl, Rechtsklick nimmt das andere Ziel. Einmal alle Seiten von `/am` öffnen, das Panel sagt, welche noch fehlen; eigene Shards werden abgezogen, in Edit HUD verschiebbar
- **Hunting Box Value**: in der Hunting Box zeigt dasselbe Panel, was deine Shards wert sind (alle Seiten zusammen, Sell Offer oder Insta Sell) und wie viel davon du nicht mehr brauchst. Klick auf eine Zeile blättert zur Seite des Shards (eine Seite pro Klick, im Guide mit Shift), beim Drüberfahren wird das Item markiert. Auf den Items steht im Attribute Menu das Level, in der Hunting Box die Anzahl
- **Scrollable Tooltips** (Inventory › Items): Shift + Mausrad bewegt das Tooltip des Items, über dem du bist. Tooltips, die höher als der Bildschirm sind, fangen oben beim Namen an. Ohne Shift scrollt das Mausrad wie immer, z.B. das Storage Overlay, also nie beides gleichzeitig.
- **Slot Binding**: einen Inventar-Slot an einen Hotbar-Slot binden (über dem Slot **B** halten, zum anderen Slot ziehen, loslassen); Shift+Linksklick auf einen der beiden tauscht die Items. B kurz drücken löst die Bindung

**Keep Cursor Position** (Inventory)
- Der Mauszeiger bleibt beim Wechsel zwischen Menüs (z. B. Backpack zu Backpack) an seiner Stelle, statt in die Mitte zu springen

**Tab Completion** (Yoshi › General)
- Tab nach `/warp`, `/call`, `/p`, `/msg`, `/visit`, `/f`, `/g` und mehr: Warp-Ziele, Abiphone-Kontakte (`maddox`, `slayer` ...), Freunde, Party und Spieler in der Lobby
- Zuletzt benutzte Einträge stehen oben; neue Warps lernt Yoshi aus dem Fast-Travel-Menü und aus jedem `/warp`, das klappt
- Freunde merkt sich Yoshi, sobald du einmal `/f list` aufrufst

**Copy Chat Messages** (Yoshi › General)
- Rechtsklick auf eine Nachricht im offenen Chat kopiert sie, mit Strg nur die Zeile unter der Maus

**Comma in Numbers** (Yoshi › General)
- Auf Hypixels Schildern (Bazaar, Auktionen, Bank) geht auch `1,5m` statt `1.5m`; Tausender wie `1,500` bleiben, wie sie sind

**Auto Sprint** (Yoshi › General)
- Immer sprinten beim Laufen, optional mit eigener Umschalt-Taste

**Buff Timers** (Visuals › HUD)
- Ein kleines Panel mit Icons: wie lange dein Booster Cookie, deine God Potion und deine Century Cakes noch laufen
- Jeder der drei einzeln an/aus (alle aus = nichts zu sehen), Überschrift und Rahmen abschaltbar
- God Potion: liest die Zeit aus Chat, Tab-Liste und `/effects` (dort auf die Sekunde genau), rechnet Verlängerungen mit ein und hält an, wenn Hypixel den Timer pausiert
- Booster Cookie: aus Tab-Liste, SkyBlock-Menü und Chat (+4 Tage pro Cookie), läuft in Echtzeit weiter
- Century Cake: 48 Stunden pro Stat ab dem Essen, auch wenn das Spiel zu ist; zeigt den nächsten, der ausläuft, und wie viele aktiv sind
- Pop-up, wenn einer ausläuft, und beim Einloggen für alles, was inzwischen abgelaufen ist
- Getrennt pro SkyBlock-Profil: beim Profilwechsel siehst du die Timer des jeweiligen Profils

**Experimentation Table** (Inventory › Menus)
- Chronomatron: die nächste Farbe grün markiert (optional die übernächste blau)
- Ultrasequencer: die Zahlen bleiben sichtbar, der nächste Klick grün, der übernächste blau, geklickte Felder sehen wieder wie Glas aus
- Alert „MAX CLICKS!“, sobald Chronomatron oder Ultrasequencer keine weiteren Bonus-Klicks für Superpairs mehr geben (je nach Stufe und benutzten Metaphysical Serums), in Edit HUD verschiebbar
- Prevent misclicks: nur der Klick auf das nächste richtige Feld geht durch, alles andere wird blockiert (Bass-Ton), auch Doppelklicks und Klicks, während das Muster noch läuft
- Superpairs: aufgedeckte Karten merken sich ihr Item (mit Buch-Level), bekannte Paare grün, Power-ups lila, gefundene Paare abgedunkelt mit ✔; Hover zeigt den Wert und eine Linie zum Partner; das Glas bleibt beim Klicken nicht mehr am Cursor hängen
- Optional: in Superpairs andere verdeckte Karten blockieren, wenn der Partner der ersten Karte bekannt ist (Shift+Klick geht immer)
- Panel „Superpairs Run“: die in diesem Spiel gefundenen Paare nach Preis
- Profit-Tracker „Experiments“: alle geclaimten Belohnungen, Enchanting XP, Bonus Charges (Bits), minus die XP-Bottles aus „Bottles of Enchanting“; Session und Total
- Kennt auch die Preise von Pets und Dyes; was gerade niemand handelt, steht als „not sold“ in der Liste

**Compact Hearts & Hide Armor Bar** (Visuals › HUD)
- Herzen in einer Reihe (10 Herzen), die sich prozentual zu deinem Leben leeren, statt vieler Reihen; Rüstungsleiste ausblendbar

**Custom Scoreboard** (Visuals › HUD, standardmäßig aus, wie SkyHannis Custom Scoreboard)
- Ersetzt die Sidebar durch ein Yoshi-Panel; im HUD-Editor verschiebbar, mit Live-Vorschau im Menü
- Zeilen einzeln an/aus und per Drag & Drop sortieren, Leerzeilen hinzufügen und entfernen
- Purse, Bits, Bank & Co. auf Wunsch nebeneinander (bis 3 pro Zeile) und mit Kurzzahlen (373.0M), Stats mit 0 ausgeblendet
- Bank aktualisiert sich sofort beim Ein- und Auszahlen
- Extras: Booster Cookie (kurz, z. B. 6d 23h), Accessory Power, ausgewählte Power, Tuning, Lobby-Spieler (z. B. 10/12), Mayor und Minister mit Perks, Party
- Eigener Titel und Footer mit &-Farbcodes

**Rarity Overlay** (Inventory)
- Farbiger Hintergrund hinter Items in Inventaren und der Hotbar je nach Rarität (Common bis Divine/Special), auch für Pets im Pets-Menü
- Stile: Glow, Gradient, Round, Square, Border; Deckkraft einstellbar
- Auch im Attribute Menu

**Zoom** (Visuals › Player & Camera, wie Zoomify)
- Zoom-Taste halten (oder umschalten): sanftes Reinzoomen, Stärke einstellbar (Standard 4x), mit dem Mausrad weiter bis 50x
- Die Taste stellst du im Yoshi-Menü oder in den normalen Minecraft-Einstellungen ein: Options › Controls › Key Binds › Yoshi (Standard C)
- Maus wird beim Zoomen passend langsamer (einstellbar), Smoothness einstellbar

**Held Item & Player Size** (Visuals › Player & Camera)
- Item in der Hand frei verschieben, drehen und skalieren (Ego-Sicht und die große Hand in F5)
- „Edit Held Item“: Item live per Drag & Drop verschieben (folgt genau der Maus), drehen (Rechtsklick ziehen), nach vorne/hinten (Mittelklick oder Shift+Linksklick) und skalieren (Mausrad); mit Undo/Redo (Strg+Z / Strg+Y), Revert und Reset
- Swing-Animation schneller/langsamer, optional ohne Haste-Einfluss; einstellbar, wie weit das Item zur Mitte wandert (bis „auf der Stelle“) und wie stark es kippt; mit „Let it finish“ gehen die Schläge beim Weiterklicken fließend ineinander über
- Eigenes Spielermodell breiter/schmaler und größer/kleiner, nur für dich sichtbar

**Voidgloom Helper** (Enderman Slayer, wie bei SkyHanni)
- Beacon (Yang Glyph): der Boss mit Beacon in der Hand wird umrandet, fliegende Beacons markiert, gelandete Beacons bekommen eine Box, einen 5-Sekunden-Countdown bis zur Explosion, eine Linie und einen „BEACON“-Alarm
- Nukekubi-Schädel werden golden markiert, optional mit Linie
- Boss-Panel: zeigt je nach Phase die fehlenden Hits, die Boss-HP oder wie lange die Beams noch dauern (im HUD-Editor verschiebbar)
- Beam-Phase: zusätzlich ein Countdown direkt am Boss

**Boss Focus**
- Während dein Boss lebt, werden andere Mobs durchsichtig (0–70 % sichtbar, bei 0 % sind sie ganz weg), auch die Bosse anderer Spieler, optional auch andere Spieler. Dein Boss (auch die Dämonen des Inferno Demonlord) bleibt sichtbar, nur der Teil, der gerade IMMUNE ist, wird mit durchsichtig; beim Sven Packmaster T5 bleibt nur der Wolf sichtbar und umrandet, den du gerade treffen musst; beim Sven Packmaster T4 gehen Linie und Markierung in der Welpen-Phase auf die Welpen, solange der Boss geschützt ist (bei 100 % wird er durchsichtig)
- Abschaltbar: ob auch die Teile deines Bosses verschwinden, die du gerade nicht treffen kannst („Also boss parts you can't hit right now“)
- Namensschilder der durchsichtigen Mobs und Spieler werden mit durchsichtig
- Cocoon-Ping auch für Minibosse, Ghast-Sound beim Blaze Slayer stummschaltbar
- Cocoon-Countdown über jedem Cocoon mit dem Namen des Mobs darüber; optional als eigenes HUD-Panel mit Restzeit (im HUD-Editor verschiebbar)

**Clean Boss Names**
- Eine kurze Zeile direkt über dem Kopf von Slayer-Bossen und Minibossen (HP, Effekte und Status) statt Hypixels Textblock; Höhe einstellbar, Name und Restzeit optional

**Fire Pit Marks**
- Inferno Demonlord: Die Blöcke der Fire Pits neben dir werden rot, schon während sie entstehen

**Clean Damage & Compact Damage Numbers**
- Clean Damage: nur noch die Haupttreffer (Crits) als Schadenszahl, ohne Cleave, Fire Aspect, Venomous und Schaden auf dich selbst; optional auch graue Treffer ohne Crit
- Compact Damage Numbers: große Schadenszahlen kurz, z. B. „4.45M“ (0–3 Nachkommastellen)

**RNG Meter**
- Panel mit deinem ausgewählten RNG-Drop: Fortschritt in Prozent, XP und ungefähr wie viele Bosse noch fehlen
- Einmal das RNG-Meter-Menü öffnen (oder einen Drop auswählen), danach liest es die XP nach jedem Boss aus dem Chat
- Optional: großer Titel bei seltenen Drops (standardmäßig aus), nur ab einem einstellbaren Mindestwert (Standard 1M, wie bei Skysoft); kennt die Preise aller Slayer-Drops (Runen, Bücher, Dyes, Pets ...) und zeigt den Wert im Titel; der Itemname knallt riesig rein (z. B. „Chimera!“) in seiner Farbe (Regenbogen bei RNGesus), darunter der hochzählende Preis und das Magic Find; Drops ohne bekannten Preis (z. B. Tränke) bekommen keinen Titel
- Drop-Animation (wie Skyblocker) bei jedem Drop ab 10M, auch bei Diana (einstellbar, 0 = Skyblockers Item-Liste): dazu derselbe Drop-Titel mit Item und Preis an der Position der Alert-Titel; kommen mehrere Drops auf einmal, gibt es Animation und Titel nur für den wertvollsten

**Item Value, Chest Value & Preise** (Inventory › Storage & Value, wie SkyHannis Estimated Item Value)
- Beim Hovern über ein Item im Inventar: geschätzter Wert mit Aufschlüsselung (Basispreis, Recombobulator, Reforge-Stein, Hot Potato/Fuming, Sterne und Master Stars, Gemstones und freigeschaltete Slots, Enchantments einzeln, Scrolls, Skins, Runen ...)
- In Backpacks, Ender-Chest-Seiten und Kisten: Gesamtwert des Inhalts und die wertvollsten Items
- Beide Panels im HUD-Editor verschiebbar, Preise wahlweise Sell Offer oder Instant Sell
- Preise im Tooltip: bei Bazaar-Items Sell Order und Buy Order, bei AH-Items der Lowest BIN; mit **Shift** für den ganzen Stack
- Minions werden mit ihren Craft-Kosten bewertet (alle Zutaten aller Stufen zum Bazaar-Preis)
- **Minion Value** im Minion-Menü: Wert des Lagers; mit Budget/Enchanted Hopper auch die Coins im Hopper. Storage-Kisten neben dem Minion werden mitgerechnet, sobald du sie einmal geöffnet hast (wie bei SkyHanni)
- **Sack Value** im Sack-Menü: Wert jedes Items und des ganzen Sacks, dazu alle Sacks zusammen; auf den Slots steht die gelagerte Menge, Items, die du nicht hast, sind abgedunkelt, volle rot. In „Sack of Sacks“ deine wertvollsten Sack-Items, ein Klick auf eins öffnet direkt seinen Sack
- **Crown of Avarice**: die gesammelten Coins zählen mit (Preis der günstigsten Crown mit mindestens so vielen Coins)
- **Midas' Sword & Midas Staff**: das bezahlte Gebot zählt mit, bis zur Grenze, ab der es keinen Bonus mehr gibt (auch nachgezahlte Coins)

**Slayer Profit Tracker** (wie bei SkyHanni)
- Zählt Slayer-Drops (Inventar, Sacks und Attribute Shards mit Basar-Preis), Mob-Kill-Coins, Spawn-Kosten und Bosse pro Slayer-Tier
- Profit, Profit/h und Uptime; **Session** und dauerhaft gespeichertes **Total**
- Preise live: Bazaar (Instant Sell oder Sell Offer), sonst Lowest BIN, sonst NPC
- Im Inventar Knöpfe zum Umschalten (Session/Total, Instant Sell/Sell Offer)
- `/yoshi profit reset` (Session), `/yoshi profit resettotal` (Total des aktuellen Slayers)

**Ragnarock**
- Countdown-Overlay ab dem Rechtsklick: Channel (3 s) → Buff mit Strength (10 s) → Cooldown (20 s)
- Immer sichtbar, solange du die Ragnarock in der Hand hast: Ready / Casting / Active / Cancelled / Cooldown
- Wegwechseln beim Channel zählt als Abbruch (Cooldown läuft weiter), Cooldown wird mit Hypixels Meldung abgeglichen
- Kleiner Timer-Balken unter der Ragnarock in der Hotbar: grün für den Buff, grau für den Cooldown
- Optional ein großes Pop-up im Stil des Drop-Titels: „RAGNAROCK ACTIVE“ mit Glanz-Effekt, Ragnarock-Icon und hochzählender Stärke, oder „RAGNAROCK CANCELLED“ mit dem Grund und dem Cooldown (in der Ragnarock-Karte anschalten)

**Gummy Bear Timer**
- Zeigt, wie lange „Smoldering Polarization“ (Re-heated Gummy Polar Bear) noch läuft, rot blinkend „Expired“ wenn abgelaufen
- Startet automatisch beim Essen (+1 Stunde pro Bär), läuft nur auf SkyBlock weiter, bleibt über Neustarts gespeichert
- Gleicht sich automatisch ab, wenn du `/effects` öffnest; sonst von Hand: `/yoshi gummy <Minuten>`
- Mit „Only in slayer areas“ nur mit einer Slayer-Quest im Gebiet dieses Slayers sichtbar

**Item Timer Bars**
- Balken unter dem Item, der abläuft, solange der Effekt hält: Weird Tuba, Weirder Tuba und deine eigenen Power Orbs, Flares, Lanterns, Will-o'-wisp, Umberella und Black Hole
- In der Hotbar, im Inventar und im Inventory HUD; grau heißt: steht noch, aber du bist zu weit weg

**Deployables**
- Zeigt, welche Deployables dich gerade buffen und wie lange noch: Power Orbs, Flares, Lanterns, Will-o'-wisp, Umberella, Black Hole
- „Whose“: deine eigenen gehen vor (Standard), nur deine eigenen, oder von allen das stärkste pro Art (z. B. SOS statt Alert Flare)
- Jede Art einzeln ausschaltbar, z. B. Alert Flares oder Lanterns
- Flares haben keinen Timer im Namen: ihre Zeit zählt ab dem Moment, in dem du sie siehst

**Clean Particles**
- Blendet alle Partikel aus, nur der lila Wirbel kurz bevor dein Slayer-Boss spawnt bleibt (als Vorwarnung)
- Blendet auch Blitze und das helle Aufblitzen aus (abschaltbar)
- Lässt im Hub auf Wunsch die Diana-Partikel an, die SBO nutzt (Burrows, Guesses, Lynx)

**Etherwarp Overlay** (Visuals › World)
- Box auf dem Block, zu dem dich Etherwarp bringt: beim Schleichen mit AOTE/AOTV mit Etherwarp Merger oder mit der Etherwarp Conduit
- Reichweite 57 Blöcke + Tuned Transmission; rot, wenn über dem Ziel kein Platz ist
- Farbe, ganzer Block und „durch Wände sichtbar“ einstellbar

**Pause bei Inaktivität**
- Session-Zeit, Quest-Zeit und die Uptime vom Profit-Tracker pausieren, wenn du eine Weile nichts tötest (einstellbar, Standard 60 s); im Panel steht dann „Paused“
- Die Zeit ohne Fortschritt bis zur Pause wird wieder abgezogen, AFK-Zeit zählt also nicht mit

**Hide Screen Effects**
- Kein Wabern und kein grünes Overlay mehr, wenn du Nausea hast (z. B. in Dungeons)
- Auf Wunsch auch ohne den schwarzen Nebel von Blindness und das pulsierende Dunkel von Darkness (beides ab Werk aus)
- Ändert nur die Anzeige, den Effekt selbst hast du weiterhin

**Less Fire**
- Keine Flammen mehr an deiner eigenen Spielfigur und kein Feuer-Overlay auf dem Bildschirm, wenn du brennst
- Feuerblöcke (z. B. die Fire Pits vom Blaze Slayer) werden als flacher roter Boden angezeigt (eingebautes Resourcepack, lädt beim Schließen des Menüs kurz neu)

**Steady Head Skins**
- Animierte Skins (Helme, Pets, Minions, Power Orbs, Backpacks) zeigen nicht mehr kurz den Steve-Kopf, weder beim Bildwechsel noch nach einem Inselwechsel; auch bei den Icons im Inventar

**Design**
- Akzentfarbe per RGB-Regler oder Farbfeld, optional Regenbogen oder eigene Farbe pro Slayer
- Hintergrundfarbe per RGB, Deckkraft bis komplett transparent, Rahmen ein-/ausblendbar

**HUD-Editor**
- Alle Panels mit der Maus verschieben, Mausrad = Größe, Rechtsklick = Einstellungen dazu öffnen, Taste R = zurücksetzen
- Im Menü oben links über den Button **Edit HUD** erreichbar (oder `/yoshi gui`)
- Direkt aus der Option: „Edit position & size“ (oder „Move“ neben dem Schalter) öffnet Edit HUD mit genau diesem Element ausgewählt
- Mit eigener Taste (Yoshi › Hotkeys › „Edit HUD Key“) jederzeit erreichbar, auch in offenen Menüs: das Menü bleibt dahinter sichtbar, dieselbe Taste oder Esc bringt dich zurück
- Die Overlays behalten ihre Größe, wenn du Minecrafts GUI Scale änderst; nur in zu kleinen Fenstern werden sie kleiner (Visuals › HUD › **Keep Overlay Size**, abschaltbar)

## Befehle

| Befehl | Was es macht |
| --- | --- |
| `/yoshi` | Einstellungsmenü öffnen (oben rechts Suchfeld; einfach lostippen oder Strg+F) |
| `/yoshi gui` | HUD-Editor öffnen |
| `/yoshi gummy <Minuten>` | Gummy-Bear-Timer von Hand setzen |
| `/yoshi slayers` | Profit, Coins pro Stunde, Bosse und Zeit pro Slayer (alle Stufen zusammen) im Chat |
| `/yoshi profit reset` | Session-Profit zurücksetzen |
| `/yoshi profit resettotal` | Total-Profit des aktuellen Slayers zurücksetzen |
| `/yoshi testdrop [Item]` | Drop-Animation zur Vorschau abspielen |
| `/yoshi experiments reset` | Profit-Tracker der Experimentation Table zurücksetzen |
| `/yoshi craft <Item> [Anzahl]` | Ziel des Craft Helpers setzen (`/yoshi craft clear` entfernt es) |
| `/cake` | Besucht die Insel von ReZ_Yoshi (`/visit ReZ_Yoshi`) |
| `/yoshi update` | Sucht nach der neuesten Version und lädt sie direkt herunter (wird beim Schließen von Minecraft installiert) |
| `/yoshi report` | Bug-Report speichern: Yoshis Infos der letzten 10 Minuten in eine Datei (ohne Spieler-Chat), zum Verschicken an ReZ_Yoshi |

Das Menü (`/yoshi`) hat links Kategorien (Slayer, Inventory, Visuals, Yoshi), in der Mitte die Einstellungen als Karten mit Schalter und rechts die Optionen der angeklickten Einstellung. Einfach lostippen durchsucht alle Einstellungen, Treffer im Namen stehen oben. Die Befehle stehen auch im Menü unter Yoshi → Commands, ein Klick zeigt rechts die Beschreibung. Es gibt das Menü auch über **Mod Menu → Yoshi → Zahnrad**.

## Installation

1. Fabric Loader für Minecraft 26.2 und **Fabric API** installieren
2. **[yoshi-2.46.1.jar herunterladen](https://github.com/ReZYoshi/Yoshi-Releases/raw/main/download/yoshi-2.46.1.jar)** (oder aus dem Ordner [`download`](download)) und in den `mods`-Ordner legen
3. Optional: **Mod Menu** für den Einstellungs-Knopf in der Mod-Liste

## Fehler melden

Nach einem Bug am besten direkt `/yoshi report` eingeben: Yoshi speichert eine kleine Datei in `config/yoshi-reports` und öffnet den Ordner. Die Datei an ReZ_Yoshi schicken. Sie enthält nur Yoshis eigene Infos, deine Yoshi-Einstellungen und Boss-/Drop-Meldungen aus dem Chat, keinen Spieler-, Party- oder Gilden-Chat; Purse und Bits sind geschwärzt.

Bugs und Wünsche gern als [Issue](https://github.com/ReZYoshi/Yoshi-Releases/issues).

## Hinweis

Nur Anzeige-Funktionen auf dem Client, keine Automatisierung. Nutzung auf eigene Verantwortung, halte dich an die Hypixel-Regeln.

## Credits

Die Liste der Slayer-Drops für den Profit-Tracker stammt aus dem [SkyHanni-REPO](https://github.com/hannibal002/SkyHanni-REPO) (LGPL-2.1).
Preise: Hypixel API und NEU Lowest BIN.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
