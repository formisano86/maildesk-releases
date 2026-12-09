# MailDesk – Informativa sulla privacy

_Ultimo aggiornamento: 7 dicembre 2026_

MailDesk è un client di posta elettronica per Windows. Questa informativa spiega quali dati
tratta l'app, dove li conserva e a chi li invia. In breve: **MailDesk non ha server propri,
non richiede un account presso lo sviluppatore e non raccoglie statistiche d'uso.** I tuoi dati
restano sul tuo computer, salvo i collegamenti descritti qui sotto, che servono a far funzionare
le funzioni che scegli di usare.

## Dati conservati sul tuo computer

- **Posta, cartelle, contatti, calendario, regole ed etichette**: copia locale in un database
  nella cartella dei dati dell'applicazione del tuo profilo Windows.
- **Password degli account di posta e chiavi API dei servizi di intelligenza artificiale**:
  nella Gestione credenziali di Windows, protette dal sistema operativo.
- **Icone dei mittenti**: una copia delle icone dei siti (favicon) in una cartella locale.

Rimuovendo un account da MailDesk vengono eliminate la sua copia locale e la sua password.
Disinstallando l'app installata dal Microsoft Store, Windows elimina anche i suoi dati.

## Collegamenti verso l'esterno

1. **I tuoi server di posta** (IMAP e SMTP) che configuri tu: per scaricare, spostare e inviare
   i messaggi. MailDesk usa sempre connessioni cifrate verso il server IMAP.
2. **Assistente IA, solo se lo attivi**. Puoi scegliere tra:
   - **Claude** (Anthropic) o **ChatGPT** (OpenAI): quando chiedi un riassunto o una risposta,
     il testo del messaggio, il mittente, l'oggetto e le tue istruzioni vengono inviati al servizio
     scelto. Se attivi le **etichette automatiche**, per ogni messaggio in arrivo vengono inviati
     mittente, oggetto e l'inizio del testo (circa 1.200 caratteri), salvo i mittenti che escludi.
     Le richieste usano la tua chiave API e sono soggette alle condizioni e all'informativa sulla
     privacy del servizio scelto.
   - **Ollama**: un modello che gira su un computer indicato da te, di solito il tuo. In questo
     caso il testo non viene inviato a servizi di terzi.
3. **Icone dei mittenti**: per mostrare l'icona di un mittente MailDesk contatta il sito del dominio
   del suo indirizzo (per esempio `esempio.it`) e, se non la trova, il servizio di icone di
   DuckDuckGo (`icons.duckduckgo.com`), a cui comunica solo il nome del dominio.
4. **Immagini nei messaggi**: le immagini remote sono bloccate finché non scegli di mostrarle per
   quel messaggio. Mostrandole, il mittente può sapere che hai aperto il messaggio.
5. **Aggiornamenti**: la versione installata dal Microsoft Store si aggiorna tramite lo Store.
   La versione scaricata da GitHub controlla periodicamente su GitHub se c'è una nuova versione.
6. **Riunioni video**: i link Jitsi vengono creati sul tuo computer; si aprono nel browser solo
   quando scegli di partecipare.

In nessun caso questi dati vengono inviati allo sviluppatore di MailDesk.

## Minori

MailDesk non è rivolta ai minori di 16 anni e non raccoglie consapevolmente dati che li riguardano.

## Modifiche e contatti

Eventuali modifiche a questa informativa vengono pubblicate a questo indirizzo con una nuova data.
Per domande sulla privacy apri una segnalazione nella sezione Issues del repository
[formisano86/maildesk-releases](https://github.com/formisano86/maildesk-releases/issues).

---

# MailDesk – Privacy policy (English)

_Last updated: 7 December 2026_

MailDesk is an email client for Windows. **MailDesk has no servers of its own, does not require an
account with the developer and does not collect usage analytics.** Your data stays on your computer,
except for the connections listed below, which power the features you choose to use.

**Stored on your computer:** a local copy of your mail, folders, contacts, calendar, rules and tags
(in the app data folder of your Windows profile); account passwords and AI API keys in Windows
Credential Manager; cached sender icons. Removing an account deletes its local copy and password;
uninstalling the Microsoft Store version removes its data.

**Outgoing connections:**
1. Your own mail servers (IMAP/SMTP), to download, move and send messages.
2. The AI assistant, only if you enable it: with Claude (Anthropic) or ChatGPT (OpenAI), the message
   text, sender, subject and your instructions are sent when you ask for a summary or a reply; with
   automatic tags enabled, the sender, subject and the first ~1,200 characters of each incoming message
   are sent (excluded senders are skipped). Requests use your own API key and are subject to that
   provider's terms and privacy policy. With Ollama, the model runs on a computer you choose and no
   text is sent to third parties.
3. Sender icons: the website of the sender's domain and, as a fallback, DuckDuckGo's icon service,
   which receives only the domain name.
4. Remote images in messages are blocked until you choose to show them for that message.
5. Updates: the Microsoft Store version is updated by the Store; the version downloaded from GitHub
   checks GitHub for new versions.
6. Video meeting links (Jitsi) are generated locally and opened in your browser only when you join.

None of this data is ever sent to the developer of MailDesk. MailDesk is not directed to children under
16. Changes are published at this address with a new date. For privacy questions, open an issue at
[formisano86/maildesk-releases](https://github.com/formisano86/maildesk-releases/issues).
