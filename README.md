# Inglesiamo

L'inglese pratico per chi parla italiano. Nasce per gli studenti universitari che, dopo anni di esami, ancora non riescono a *usare* la lingua.

**Si prova qui: [inglesiamo.pages.dev](https://inglesiamo.pages.dev)**

![Esercizi e argomenti](.github/copertina.jpg)

## Che cosa fa

- **Insiste sugli errori degli italiani.** Ogni risposta sbagliata finisce in una categoria (present perfect, articoli, preposizioni, false friend…) e il ripasso riparte da lì, anche con esercizi nuovi sullo stesso punto.
- **Fa produrre.** Oltre alla scelta multipla si completano frasi, si leggono brani e notizie, si ripassa con le immagini. Un errore di battitura non conta come errore di grammatica.
- **Copre un percorso intero**: grammatica, vocabolario, inglese per il lavoro (grafici, dati, tendenze) e una simulazione d'esame da 50 domande in 60 minuti.
- **Tiene il conto**: progressi, premi e profilo, sincronizzabili fra dispositivi.

## Com'è fatto

Expo (React Native) e TypeScript, con expo-router: la stessa base gira su iPhone, Android e browser. Supabase si occupa della sincronia, Cloudflare Pages del sito.

| Cartella | Contenuto |
|---|---|
| `app` | le schermate |
| `src/content` | le unità di studio e gli esercizi |
| `src/domain` | correzione, ripasso e premi |
| `src/sync` | sincronia e aggiornamenti |
| `supabase` | lo schema del database |

## Avviarlo

```sh
git clone https://github.com/Izarpix/app-inglese.git
cd app-inglese
npm install
npx expo start
```

Con l'app Expo Go si inquadra il codice QR; telefono e computer devono stare sulla stessa rete. Con `npm run web` si apre nel browser. Il progetto resta su Expo SDK 54, la versione che Expo Go supporta sull'App Store.

---

Un'app di [Izarpix](https://github.com/izarpix-community), marchio indipendente.
