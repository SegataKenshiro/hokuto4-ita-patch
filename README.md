# Hokuto no Ken 4: Shichisei Haken Den — Traduzione italiana

Patch di traduzione in italiano di **Hokuto no Ken 4: Shichisei Haken Den - Hokuto Shinken no Kanata e**
(Famicom, 1991), il gioco di ruolo di Ken il guerriero uscito solo in Giappone (Toei Animation / Shouei System).

Anni dopo la saga di Kenshiro, un giovane della casata Hokuto Soke parte per diventare il successore
dell'Hokuto Shinken, mentre il Nanto Oscuro e il Gento Ryuken tornano a spadroneggiare.

**Versione 1.0 — 27 novembre 2026.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

Anche su Romhacking.net: https://www.romhacking.net/translations/8229/

| | | |
|---|---|---|
| ![Titolo](immagini/1-titolo.png) | ![Prologo](immagini/2-prologo.png) | ![Nome](immagini/3-nome.png) |
| ![Palestra](immagini/4-palestra.png) | ![Stato](immagini/5-stato.png) | ![Battaglia](immagini/6-battaglia.png) |
| ![Negozio](immagini/7-negozio.png) | | |

## Cosa serve

La ROM giapponese standard No-Intro
`Hokuto no Ken 4 - Shichisei Haken Den - Hokuto Shinken no Kanata e (Japan).nes`,
256 KB + intestazione da 16 byte (262.160 byte):

| | |
|---|---|
| CRC32 file intero | `2CDE09BE` |
| CRC32 senza intestazione | `63469396` |
| MD5 | `D72FC0676AE28FBDDE98FBBBAF1E1AB2` |
| SHA-1 | `8272EA411A97EB9C30A42A6D33FEF50CD7940374` |

La ROM non è inclusa e non lo sarà mai.

## Come applicare

Applica il file `.ips` alla ROM con un qualunque programma per patch IPS (Lunar IPS, Floating IPS,
[Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)). Il risultato è una ROM da 512 KB:

| | |
|---|---|
| Dimensione | 524.304 byte |
| CRC32 | `ADAD9D36` |
| MD5 | `21E78AE0D4F977C228CDDAFDD46DB88F` |
| SHA-1 | `E7C01A92BBEA5A8458F9319FA39AF231510D3A4B` |

La ROM italiana è più grande dell'originale: il testo italiano non entrava nei 256 KB della
cartuccia, quindi la patch la porta a 512 KB (stessa scheda MMC1 di Dragon Quest III e IV, "SUROM").
Gli emulatori moderni la riconoscono da soli (Mesen, FCEUX, Nestopia, puNES, MAME, RetroArch).
Su console vera serve una flash cart che supporti MMC1 a 512 KB (Everdrive, PowerPak); su cartuccia
rifatta serve la scheda da 512 KB, non quella originale del gioco.

## Cosa è tradotto

- Tutti i dialoghi (circa 700 messaggi), riletti a confronto col giapponese.
- Nomi di oggetti, equipaggiamento, tecniche, città, personaggi e bande nemiche.
- Menu dei comandi, stato, equipaggiamento, oggetti, negozio, palestra, menu iniziale,
  scelta della velocità del testo.
- Battaglia: comandi, grida, messaggi e danni.
- Griglia per scrivere il nome con lettere latine e accentate.
- Finale: i cartigli dei personaggi con la grafia italiana dei nomi.
- Titolo: "PREMI START" e i crediti della traduzione.
- Font nuovo con maiuscole, minuscole e lettere accentate.
- Finestre allargate dove servivano: menu dei comandi, elenco oggetti, equipaggiamento, tecniche,
  listino del negozio.

## Scelte di traduzione

- Termini e nomi seguono l'originale giapponese: Hokuto Shinken, Nanto Seiken, Raoh, Toki, Rin, Bat,
  Julia (non i nomi del doppiaggio italiano anni '80).
- Le grida di morte dei nemici (abeshi, hidebu, tawaba...) sono rese con onomatopee da fumetto
  italiano (*Aaargh!*, *Uaaagh!*, *Gwaaah!*); restano i kiai di Kenshiro (*"Atatata!"*).
- Per lo spazio sullo schermo alcuni nomi sono abbreviati nei menu: i compagni (Kaze per Kazemaru,
  Yasha per Kuroyasha, Ken per Kenshiro), le bande nemiche in battaglia, alcuni spallacci
  ("Spall.ferro"). Nei dialoghi i nomi sono sempre interi.

Il glossario completo è in [`testo/glossario.md`](testo/glossario.md).

## Cosa resta in giapponese

- Il logo del titolo, lasciato apposta così.
- La scritta "THE END" del finale (è un disegno).

## Il testo

La cartella [`testo`](testo) contiene il testo italiano così come entra nella ROM:

- `dialoghi/blocco1.json` … `blocco8.json` — tutti i messaggi, per numero di messaggio.
- `nomi/nomiA.json`, `nomi/nomiB.json` — oggetti, equipaggiamento, tecniche, luoghi, personaggi,
  bande nemiche.
- `comandi.json` — i comandi del campo e della battaglia.
- `glossario.md` — la terminologia.

Codici dentro il testo: `[eroe]` è il nome dell'eroe, `[F2]`…`[F6]` sono nomi e numeri inseriti dal
gioco, `[pausa]` è una breve pausa, `[attendi]` aspetta un tasto, `[fine]` chiude il messaggio.
`「` apre una battuta, `※` indica una battuta senza nome di chi parla.

## Note tecniche

- Il copione e il font stanno nella metà nuova della ROM; un piccolo intervento sul motore dei
  dialoghi li va a leggere lì. Il font italiano è scritto direttamente nei dati grafici originali,
  così lo usano anche le battaglie.
- Provata in emulazione (MAME e Mesen): prologo, menu, negozio, battaglia, salvataggio.
  Non è ancora stata provata su hardware originale: segnalazioni benvenute nelle [Issues](../../issues).
- Dello stesso autore c'è anche la traduzione inglese:
  [hokuto4-eng](https://github.com/SegataKenshiro/hokuto4-eng)
  (su Romhacking.net: https://www.romhacking.net/translations/8239/).

## Crediti

(C)2026 Ita Translation: Segata Kenshiro

Opera amatoriale gratuita, non affiliata a Toei Animation, Shouei System né ai titolari dei diritti
di Hokuto no Ken.
