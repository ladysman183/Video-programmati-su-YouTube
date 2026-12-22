# 🚀 Video su YouTube programmati con Claude

<p align="center">
  <img src="youtube-automatico.gif" alt="Il calendario dei video che si riempie" width="380">
</p>

**Ti dimentichi di pubblicare, o ogni sera perdi tempo con titoli, descrizioni e tag?** Qui trovi, passo passo, come programmare i video in modo che escano da soli all'ora che vuoi tu.

Ci sono due strade:

| | Strada A | Strada B |
|---|---|---|
| **Con cosa** | Solo YouTube Studio | Claude + Metricool |
| **Per chi** | Pochi video, tutto a mano | Tanti video, testi preparati da Claude |
| **Costo** | Gratis | Si può partire con i piani gratuiti |

*L'animazione qui sopra è una dimostrazione con dati di esempio.*

---

## 🅰️ Strada A: solo YouTube Studio

1. Apri [studio.youtube.com](https://studio.youtube.com) dal computer
2. Premi **Crea → Carica video** e scegli il file
3. Scrivi titolo, descrizione e gli altri dettagli
4. Nella schermata della visibilità scegli **Programma**
5. Metti data, ora e fuso orario, poi conferma

Fino a quell'ora il video resta privato, poi diventa pubblico da solo. Guida ufficiale: [Programmare la pubblicazione](https://support.google.com/youtube/answer/1270709).

---

## 🅱️ Strada B: Claude + Metricool

### Cosa ti serve
- Un canale **YouTube**
- Un account **Metricool**
- Un account **Claude**
- I video già montati

> 📌 **Limiti da sapere (verificati a dicembre 2026).** Il piano gratuito di Metricool permette 1 marchio e **fino a 20 post pubblicati al mese**. Con Claude gratuito puoi usare un solo connettore personalizzato alla volta. Possono cambiare: controlla le [differenze tra i piani](https://help.metricool.com/en/main-differences-between-free-and-paid-plans-bl0v9) e i [limiti del connettore](https://help.metricool.com/mcp-limits-and-plan-requirements-h72jg).

### 1. Collega YouTube a Metricool
Entra in Metricool, apri le connessioni del tuo marchio e collega il canale. La password di Google la scrivi tu nella pagina di Google.

### 2. Collega Metricool a Claude
Apri la pagina del [connettore Metricool](https://claude.com/connectors/metricool-social-media-management), aggiungilo a Claude e autorizza l'accesso. Per provare, scrivi a Claude:

> Quali canali vedi collegati nel mio Metricool? Non pubblicare niente.

### 3. Metti i video dove Metricool può prenderli
- **Modo più semplice:** carichi tu il video nel calendario di Metricool e lasci a Claude titolo, descrizione, tag e orario. È quello che consiglio per i **file grandi**, così non devi comprimerli.
- **Con Google Drive:** metti i video in una cartella e collega Google Drive **anche dentro Metricool**. Claude può così programmarli usando il link del file.

### 4. Chiedi a Claude di preparare tutto
Usa i prompt di **[PROMPTS.md](PROMPTS.md)**. La regola d'oro è una:

> Prima fammi vedere titolo, descrizione, data e visibilità di ogni video. Programma solo dopo il mio ok.

### 5. Controlla prima di confermare

- [ ] **Visibilità: Pubblico.** Se è **Privato**, il video esce ma lo vedi solo tu!
- [ ] Tipo giusto: **Short** o **Video**
- [ ] Data, ora e **fuso orario** (Europe/Rome)
- [ ] Titolo entro **100 caratteri**
- [ ] "Creato per bambini" impostato correttamente
- [ ] Link affiliati dichiarati, se ci sono
- [ ] Non è rimasto in **bozza**: le bozze non escono da sole

### 6. Il giorno dopo
Chiedi a Claude se è uscito tutto e guarda tu stesso il canale. Gli errori capitano: file rifiutato, collegamento scaduto, limite mensile raggiunto.

---

## 🔁 Vuoi automatizzare anche la preparazione?

Se il tuo piano Claude ha le **attività programmate**, puoi chiedere:

> Ogni domenica sera preparami le bozze dei video della settimana e avvisami. Non pubblicare niente senza il mio ok.

Così Claude prepara e tu approvi. Ti consiglio di tenere sempre questo controllo finale.

## 🧯 Problemi comuni

| Problema | Cosa controllare |
|---|---|
| Il video è uscito ma nessuno lo vede | Visibilità su **Privato** invece di **Pubblico** |
| Non è uscito niente | Era una **bozza**, oppure il collegamento con YouTube è scaduto |
| Esce all'ora sbagliata | Fuso orario |
| La copertina non appare | Il canale deve essere verificato. Per gli Short non è sempre disponibile |
| Titolo rifiutato | Più di 100 caratteri |
| Claude non riesce a prendere il video | Google Drive non collegato dentro Metricool: carica il file a mano |

## 🔒 Sicurezza

- **Non scrivere mai le password in chat.** I collegamenti si autorizzano nelle pagine ufficiali
- Puoi togliere l'accesso quando vuoi, da Claude, da Metricool e dal tuo account Google
- Usa solo video, musica e immagini che hai il diritto di pubblicare

---

## 🎬 Video

Guarda il video su **TikTok** e **YouTube**: [@ladysman183](https://www.tiktok.com/@ladysman183)

Se la guida ti è stata utile lascia una ⭐ al repository e scrivi **VIDEO** nei commenti!

---

<p align="center">Fatto da <b>@ladysman183</b> con l'aiuto di Claude · Smart home, trucchi e AI<br><sub>Progetto indipendente, non sponsorizzato da YouTube, Metricool o Anthropic.</sub></p>
