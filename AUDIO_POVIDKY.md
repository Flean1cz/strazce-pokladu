# Audio k povídkám v češtině — možnosti a doporučení

Stav: 7 povídek (tajemství) v `STORIES` v `index.html`, každá cca
1 000–1 360 znaků / 170–230 slov, tedy asi 1,3–1,7 minuty čtení.
Celkem cca 7 965 znaků, zhruba 10–11 minut audia. Čtečka
(`screen-reader`) dosud měla jen ambientní hudbu, text se nečetl.

## 1. Web Speech API (`speechSynthesis`) — prototyp v tomto PR

- Hlas dodává zařízení, `lang: 'cs-CZ'`, výběr z českých hlasů.
- Cena 0 Kč, žádné soubory navíc, funguje i offline (podle hlasu),
  text a audio nikdy nemůžou „ujít“ od sebe při úpravě povídky.
- Nevýhoda: kvalita a dostupnost českého hlasu závisí na zařízení.
  Android (Google TTS) a iOS (hlasy v Zpřístupnění) češtinu umí,
  ale nemusí být nainstalovaná — appka to pozná a ukáže návod.
  Hlas zní robotičtěji než nahraný vypravěč.
- Implementace: čtení po větách (řeší i zamrzání dlouhých utterancí
  v Chrome), zvýraznění právě čtené věty, pauza/pokračování od věty,
  stop, rychlost 0,85×/1×/1,15×, výběr hlasu, zastavení při odchodu
  z čtečky, vypnutí ambientní hudby během čtení.

## 2. Předgenerované MP3 (externí TTS služba)

- Stejný kvalitní hlas na všech zařízeních, funguje offline po stažení,
  přesné zvýraznění by šlo časovat podle vět.
- Velikost: cca 10–11 minut mono MP3 = asi 5 MB při 64 kb/s,
  7–8 MB při 96 kb/s. Do precache service workeru spíš nepatří celé;
  lepší stahovat líně při prvním přehrání a pak cache-first.
- Cena vygenerování všech 7 povídek (7 965 znaků) je zanedbatelná:
  - Google Cloud TTS: WaveNet/Standard 4 USD / 1M znaků (4M zdarma
    měsíčně), Neural2 16 USD / 1M (1M zdarma) → v praxi 0 Kč.
  - Azure AI Speech Neural: 15 USD / 1M znaků (0,5M zdarma měsíčně)
    → v praxi 0 Kč.
  - ElevenLabs: Multilingual v2 0,08 USD / 1 000 znaků, free plán
    10 000 kreditů měsíčně → všech 7 povídek se vejde do free plánu;
    nejpřirozenější hlas, pozor na podmínky licence free plánu.
  Ceny ověřeny z veřejných ceníků v prosinci 2026, před použitím
  zkontrolovat aktuální podmínky a licenci pro publikaci v appce.
- Nevýhoda: při každé úpravě textu se musí audio přegenerovat;
  potřeba účet u služby a jednorázové vygenerování.

## 3. Vlastní nahrávka hlasu

- Nejosobnější pro děti (tátův hlas), žádná licence, plná kontrola
  nad přednesem. 7 povídek × ~1,5 minuty nahrávání + střih.
- Nevýhoda: čas, kvalita záznamu z mobilu, při úpravě textu přenahrát.
  Velikost souborů stejná jako u MP3 výše.

## Doporučení

1. Teď: Web Speech API (tento PR) — okamžitě, zdarma, ověří zájem dětí.
2. Pokud bude čtení oblíbené: předgenerovat MP3 přes ElevenLabs
   (nejlepší čeština) nebo Google/Azure (zdarma v rámci free tieru),
   líné stahování + cache, Web Speech nechat jako zálohu.
3. Vlastní hlas zvážit jako „speciální edici“, ne jako nutnost.

Pozn.: Muse TTS češtinu nepodporuje, proto předgenerování přes něj
nejde — je potřeba jedna ze služeb výše, případně vlastní nahrávka.
