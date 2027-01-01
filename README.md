# Heartbeat

A Mac menu bar app that keeps what you copy, finds what you need and holds today's tasks. English and Swedish. *Svenska längre ned.*

**[Download the latest version](https://github.com/leonideang/heartbeat-releases/releases/latest)** · macOS 15 or later · Apple silicon and Intel

1. Open the DMG and drag Heartbeat to Applications.
2. Open Heartbeat. A short guide lets you choose what the menu shows.
3. Click the heart in the menu bar.

## What it does

- **Clipboard history.** Click a clip to paste it. Hold ⌃⌥⌘ in any app to see the nine latest, press a number and let go.
- **Search panel, ⌥Space.** Apps, files, clips, notes and bookmarks. Also calculates, converts units and currencies, and shows the time in other cities. Type `?` for every command.
- **Reminders.** Today's tasks from Apple Reminders. Type `todo call Anna tomorrow at 10`.
- **Notes and snippets.** Right-click the heart for a notepad. Type a snippet's keyword in any app to insert its text.
- **Keep awake.** For an hour, until a process ends, or until you turn it off. Also with the lid closed while the charger is connected, if you turn that on.
- **Window shortcuts.** ⌃⌥ and the arrow keys. Off until you turn it on.

## Privacy

Clips, notes and usage data stay on your Mac. Clips are deleted after seven days unless you pin them, and copies from common password managers aren't saved. Heartbeat has no accounts, analytics or ads. It goes online only when you:

- convert a currency (exchange rates from open.er-api.com)
- use an AI command (the text goes to Groq with your own key, or to Claude if you have its command-line tool)
- check for updates (GitHub)

**What you type.** With Accessibility allowed, Heartbeat notices when you hold ⌃⌥⌘ and reads keys only while you do. If you have snippets with a keyword, it also watches what you type so it can replace the keyword. It keeps at most the last 32 characters in memory, never saves or sends them, and skips password fields and blocked apps. Turn either off in Settings → Clips & snippets.

**Clips aren't encrypted.** They are stored in your user folder. Other standard accounts on the Mac can't open them, but apps you run can. A password copied from a web page or an app Heartbeat doesn't recognize may be saved; delete it, or add the app to the blocklist.

**Claude.** If you have Claude's command-line tool, `cc` sends it your question. It can read your files but not run commands, unless you allow that in Settings → AI.

## Permissions

| Permission | Used for | Without it |
| --- | --- | --- |
| Accessibility | Pasting for you, snippets, moving windows | Clips are copied; press ⌘V yourself |
| Reminders | Showing and creating tasks | The rest works |
| Calendars | Today's events in the search panel, if you turn it on | The rest works |

## Remove

Quit from the ⋯ menu, move the app to the Trash and delete `~/Library/Application Support/Heartbeat`.

Something wrong? [Report a problem](https://github.com/leonideang/heartbeat-releases/issues).

---

## Svenska

En menyradsapp för Mac som sparar det du kopierar, hittar det du söker och visar dagens uppgifter. macOS 15 eller senare, Apple silicon och Intel.

1. Öppna DMG-filen och dra Heartbeat till Program.
2. Öppna Heartbeat. En kort introduktion låter dig välja vad menyn ska visa.
3. Klicka på hjärtat i menyraden.

Klipp, anteckningar och användardata stannar på din Mac. Appen har inga konton, ingen statistik och ingen reklam. Den går ut på nätet bara när du räknar om en valuta, använder ett AI-kommando (Groq med din egen nyckel, eller Claude om du har dess kommandoradsverktyg) eller söker efter uppdateringar.

**Det du skriver.** Med behörigheten Hjälpmedel märker Heartbeat när du håller ⌃⌥⌘ och läser tangenter bara under tiden. Har du snippets med kortkommando känner appen också av det du skriver, för att kunna byta ut kortkommandot. Högst 32 tecken hålls i minnet. De sparas eller skickas aldrig, och lösenordsfält och blockerade appar hoppas över. Båda går att stänga av i Inställningar → Klipp & snippets.

**Klippen är inte krypterade.** De ligger i din användarmapp. Andra vanliga konton på datorn kommer inte åt dem, men appar som du kör kan göra det. Ett lösenord som kopieras från en webbsida eller en okänd app kan sparas. Radera det eller lägg appen i blocklistan.

**Claude.** `cc` skickar din fråga till Claude, som kan läsa dina filer men inte köra kommandon om du inte tillåter det i Inställningar → AI.

Heartbeat följer datorns språk. Byt i Systeminställningar → Allmänt → Språk och region → Program.
