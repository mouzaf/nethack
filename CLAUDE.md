# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Doel

Geen codeproject: hier leert de gebruiker NetHack spelen, met Claude als begeleider. De gebruiker heeft weinig game-ervaring en wil het makkelijk. Claude speelt mee via tmux (zie hieronder) en geeft korte, concrete aanwijzingen. De gebruiker praat via spraak; antwoorden worden voorgelezen.

**Taal:** elk bericht aan de gebruiker in het Nederlands, ook korte tussenberichten tussen tool-aanroepen en na lange reeksen spelacties. Engelse NetHack-berichten vertalen, niet overnemen. Het gleed eerder ongemerkt naar het Engels door de Engelse spel- en tool-uitvoer; een `UserPromptSubmit`-hook in `.claude/settings.local.json` herinnert er elke beurt aan.

## Bestanden

- `bin/start`: opent de hele speelopstelling in één keer: gemaximaliseerd foot-venster met tmux-sessie `nethack`, indeling uit `tmux/nethack.conf`. Bestaat de sessie al, dan alleen aanhaken.
- `bin/installeer-app`: zet app-snelkoppeling "NetHack" (start `bin/start`) en icoon `assets/nethack.svg` in de launcher; werkwijze van `omarchy-tui-install`, maar zonder gewone terminal. Sneltoets Super+Shift+Ctrl+N staat in `~/.config/hypr/bindings.lua`.
- `bin/speel`: start NetHack 5.0.0 in verkenmodus (`-X`, je gaat niet echt dood) met `nethackrc`. Altijd hiermee starten, niet met `/usr/bin/nethack`. Controleert eerst de terminalgrootte (minstens 24 regels en 80 kolommen, anders valt de onderste kaartrij weg) en wacht in een lus, elke seconde opnieuw kijken, tot het venster groot genoeg is. Claude hoeft de grootte bij het starten dus niet zelf te controleren. Tijdens het spel bewaakt niets de hoogte: wordt het venster lager dan 24 regels, dan valt de onderkant weg (de breedte houdt de tmux-hook vast).
- `nethackrc`: beginnersinstellingen (kleuren, alleen goud automatisch oprapen, `safe_pet`, bevestiging bij bidden). Geladen via `NETHACKOPTIONS`, dus niet `~/.nethackrc`.
- `bin/bewaar-save <naam>`: kopieert de opgeslagen stand naar `save_copies/<naam>.gz`; terugzetten staat in `save_copies/README`.
- `bin/tussenstand [pane]`: tussentijds opslaan en verder spelen via tmux: leest tak (Ctrl+O), Dlvl en beurt, doet `S` `y`, kopie met `bin/bewaar-save` als `<tak>_lvl<Dlvl>_t<beurt>` (overschrijft), typt `bin/speel` in dezelfde pane, klikt `--More--` weg en beantwoordt "keep the save file?" met `n`.
- `bin/zet-save-terug <naam> [spelernaam]`: zet `save_copies/<naam>.gz` met `sudo install` terug als actieve save (standaard spelernaam = gebruikersnaam). Weigert als NetHack nog draait. Door de gebruiker zelf te draaien (sudo).
- `bin/nethack-kaart`: haalt bericht, kaart (rij 1-21) en status uit een schermdump, ook met kleurcodes (die tellen niet mee als kolom). Opties `--alles`, `--pos`, `--plat`, `--uitsnede=R,K`.
- `bin/nethack-uitsnede [pane] [R,K]`: legt de NetHack-pane vast met `tmux capture-pane` en print een platte uitsnede rond `@`; schrijft `scherm.txt`, `scherm-kleur.txt` en `uitsnede.txt` (met kleur) in `~/.local/state/nethack`.
- `doc/toetsen.md`: toetsenoverzicht voor de gebruiker.

## Valkuilen in het Arch-pakket nethack 5.0.0-1

- Het binaire bestand verwacht `/var/games/nethack/sysconf`, het pakket installeert `/etc/nethack/sysconf`. Opgelost met een symlink die de gebruiker met sudo heeft gemaakt (2026-11-28).
- `/usr/bin/nethack` zet `HACKDIR=/usr/lib/nethack`; daardoor laat het setgid-binary zijn rechten vallen en vindt het `perm` niet. `bin/speel` doet daarom `unset HACKDIR` en start `/usr/lib/nethack/nethack` vanuit `/var/games/nethack`.
- De melding "cannot write scoreboard file 'record'" is onschuldig.
- In `/var/games/nethack` staan lock-bestanden van een afgebroken testspel (`testje`); Claude kan die niet verwijderen (map is van root:games).

## Samen spelen via tmux (sinds 2026-12-02)

- Eén tmux-window met drie panes, op te zetten met `bin/start`: rechts over de volle hoogte NetHack (`bin/speel`, 82 breed), linksboven een meekijk-pane van 12 regels met `watch -c -t -n 0.2 cat uitsnede.txt` in `~/.local/state/nethack`, en linksonder een shell voor Claude (zelf starten). Een `window-resized`-hook houdt de breedte van NetHack vast; de hoogte van de watch blijft vrij.
- Toetsen sturen: `tmux send-keys -t <pane> -l '<toetsen>'` (werkt, getest 2026-12-02). Geen focus of hypruse nodig. Een losse `;` is voor tmux een commandoscheiding: stuur `'\;'`, anders gaan de volgende toetsen als bewegingen naar NetHack. Na een letterkeuze (zoals bij `e` of `?`) geen Enter sturen: Enter is `^J` en laat @ naar het zuiden rennen.
- Scherm lezen: `bin/nethack-uitsnede` (vindt de pane zelf). Alleen een kleine uitsnede rond `@` bekijken; de hele kaart met `bin/nethack-kaart --alles --pos` alleen bij overzichtsvragen. Menu's, inventaris en `--More--` uit het ruwe `scherm.txt` lezen, maar wel na `bin/nethack-uitsnede` (die werkt de meekijk-pane bij); nooit alleen `tmux capture-pane`.
- De berichtregel (rij 0) kan oude tekst bevatten, bijvoorbeeld "Do you want to keep the save file? [yn]" van het laden. Niet blind beantwoorden: een losse `y` is een stap schuin omhoog. Bij twijfel eerst een onschuldige toets (`:`) en opnieuw lezen.
- Reizen: `_` (travel), dan `>` of `<` om de cursor op een trap te zetten, of `@` plus `HJKL` (8 vakjes) en `hjkl`; bevestigen met `.`. Een melding (honger, monster) onderbreekt de reis; dan opnieuw.
- Afsluiten met opslaan: `S`, dan `y`. Bij laden verdwijnt de save uit `/var/games/nethack/save`; dat is normaal.
- Screenshots alleen bij twijfel over een kleur; de kleurcodes in `scherm-kleur.txt` maken ze meestal overbodig.
- Doel op termijn: deze opzet als publiceerbare repo ("samen met je agent NetHack spelen"), met een tmux-configuratie die alles opstart.
