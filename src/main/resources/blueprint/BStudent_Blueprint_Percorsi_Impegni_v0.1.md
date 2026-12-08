# BStudent — Blueprint di percorsi, argomenti, impegni e notifiche v0.1

Iniziato il 3/12/2026, dalle decisioni di design prese con Giulia durante il lavoro sui flow dello studente
(documenti «BStudent — Flow dello studente (MVP)» e «BStudent — Flow dello studente che torna (MVP)»).

Le regole già decise restano nei blueprint precedenti: `BStudent_Blueprint_Regole_SQL_v0.2.md`,
`BStudent_Blueprint_Gamification_v0.1.md`, `BStudent_Blueprint_Svolgimento_v0.1.md`. Dove questo documento parla
della stessa cosa, **vale questo**, perché è più recente. Il §9 elenca le regole precedenti che cambiano; il §13 i rimandi da aggiungere; il §14 il genitore e l'abbonamento; il §16 lo sfondo scelto dallo studente.

## 0. Come leggere questo documento

- **Deciso** = confermato da Giulia, con la data.
- **Da decidere** = domanda ancora aperta, con la proposta.
- **TODO dopo la beta** = rimandato di proposito.
- Tutti i numeri sono un punto di partenza, da verificare con la beta (come Gamification §9).

## 1. Perché lo studente torna (deciso il 3/12/2026)

Il motivo per tornare nasce fuori dall'app, a scuola. Dall'esperienza di Giulia con le ripetizioni:

- le ripetizioni costano troppo;
- cerca qualcuno che spieghi davvero, perché molti professori leggono il libro e non spiegano;
- il libro usa parole difficili, e gli appunti dei compagni spesso sono sbagliati;
- prima della verifica vuole controllare se ha capito o ripassare.

Ritmo settimanale (§11), sfida del giorno, vite ed evoluzioni non sono il motivo del ritorno: lo rendono piacevole e fanno vedere
il progresso. Ogni bisogno ha un posto nell'app:

| Bisogno | Dove va |
| --- | --- |
| Non ha capito niente di un argomento | La missione dell'argomento |
| Non si ricorda un argomento | Quaderno: la lezione con le sue note |
| Lo capisce a metà o vuole esercitarsi | Palestra, con le Risorse |
| È dentro una missione e si blocca | Il cappello, che apre l'«In breve» della Risorsa (Gamification §6.2) |
| Ha una verifica, un'interrogazione o dei compiti | Impegni (§5), che portano all'argomento |

## 2. Materia, percorso, argomento (deciso il 3/12/2026)

2.1. Lo studente sceglie la **materia** (Latino, Greco, Italiano), poi un **percorso** o un **argomento**.

2.2. **Argomento**: un singolo tema, per esempio «Ablativo assoluto». **Nell'MVP un argomento è una missione**
(5 tappe). Se la beta va bene, un argomento potrà avere più missioni.

2.3. **Percorso**: una serie di argomenti in un ordine consigliato, pensata per uno scaglione («Preparati a
studiare il latino», «Ripassiamo il primo anno»). Nel codice e nel database resta `courses`; allo studente si
mostra «Percorso». Il nome «lezione» non si usa per il percorso: indica già la pagina di teoria nella missione.

2.4. Nell'MVP l'unico percorso è il **percorso d'ingresso** di Latino (il «corso d'ingresso» di Gamification
§8b.1, gratuito dall'inizio alla fine). Gli altri percorsi sono contenuti da aggiungere dopo l'MVP.

2.5. **L'argomento è il punto d'incontro**: la sua missione, la sua Risorsa e le sue voci della Palestra, le sue
lezioni nel Quaderno. Serve il collegamento missione → argomento (`topics`), oggi presente solo su voci della
Palestra, Risorse ed esercizi del banco (Regole §10.5).

2.6. **Le missioni di un percorso si aprono in qualsiasi ordine.** L'ordine del percorso resta un consiglio:
sulla mappa la missione consigliata è evidenziata. Gli stati sulla mappa diventano: superata, consigliata, da fare
(sostituisce «attuale / bloccata» di Regole §5.9). Il lucchetto premium resta (Regole §5.6).

## 3. Missione: tappe in ordine libero (deciso il 3/12/2026)

3.1. Lo studente può fare le tappe della missione **in qualsiasi ordine**, come in una verifica in classe, dove
non si è obbligati a fare gli esercizi dal primo all'ultimo. L'ordine naturale da 1 a 5 resta il consiglio,
perché la difficoltà cresce: la tappa consigliata è evidenziata.

3.2. **Missione superata = tutte le tappe completate**: tutte le lezioni lette («Ho finito di leggere») e tutti
gli esercizi superati con almeno il 60%.

3.3. **Le lezioni sono obbligatorie, ma si possono passare.** Nessun tempo minimo di lettura: chi conosce già
l'argomento la scorre e preme «Ho finito di leggere». La tappa lo dice («Se la sai già, scorrila e vai avanti»),
come un bravo studente che ripassa anche ciò che sa.

3.4. **L'esercizio corretto dalla docente si apre per ultimo**, quando tutte le altre tappe sono completate.
Mantiene il motivo di Svolgimento §1.1: la missione non deve restare in attesa della docente a metà.

3.5. Restano: vite (una persa per esercizio non superato o tempo scaduto), tempo che parte quando compare
l'esercizio, checkpoint degli esercizi superati, XP solo al primo superamento, risultato della missione come media
pesata (Svolgimento §11).

3.6. **Dove si trova lo studente** non è più «il primo passo non fatto» (Svolgimento §11, `MissionPath`): è
l'insieme delle tappe fatte, più la tappa consigliata (la prima non fatta nell'ordine). Un esercizio ritirato si
salta comunque da solo (Svolgimento §6).

3.7. **Più missioni in pausa per materia** (deciso il 3/12/2026, sostituisce Svolgimento §9.1–§9.2). Lo studente
che ha una missione di Latino a metà e una verifica sull'ablativo può aprire quella missione. Una sola missione
alla volta ha un esercizio aperto; aprirne un'altra mette in pausa la precedente, senza perdere vite. Una missione
in attesa della docente resta fuori dal conto, come oggi.

## 4. Evoluzioni (deciso il 3/12/2026)

4.1. L'evoluzione dice «hai imparato davvero qualcosa», non «hai passato tanto tempo nell'app». Con gli argomenti
aperti, legarla al completamento di un corso escluderebbe lo studente che entra per bisogno.

| Stadio | Condizione | Effetto |
| --- | --- | --- |
| Base | alla registrazione | — |
| Evoluzione I | **4 argomenti superati, in qualsiasi ordine e percorso** | base delle vite da 5 a 7 (invariato) |
| Evoluzione II | 800 XP e livello medio delle skill almeno 3 (invariato) | nuovo aspetto |

Sostituisce «primo corso completato» di Gamification §4.1 e Regole §10.4.

4.2. Il blueprint vuole la prima evoluzione raggiungibile senza abbonamento (Gamification §8b.1): servono almeno
**4 argomenti gratuiti** di Latino. Il percorso d'ingresso resta gratuito e li contiene.

4.3. Il 4 è un numero di partenza, in `evolution_stage_rules` (nuovo tipo di regola: argomenti superati). Da
verificare con la beta: Evoluzione I raggiunta troppo presto, o da nessuno nelle 2 settimane.

4.4. Restano Gamification §4.4–§4.6: stadi in ordine, mai persi, uguali per tutti i personaggi.

4.5. **Livello del giocatore: fuori dall'MVP** (deciso il 3/12/2026). Lo status lo danno le evoluzioni, i livelli
delle skill misurano lo studio e aprono le voci della Palestra: un terzo sistema di crescita confonderebbe.

4.6. **Cristallo: fuori dall'MVP** (deciso il 3/12/2026). Era la chiave della missione successiva, ma con gli
argomenti aperti (§2.6) non c'è più nulla da sbloccare.

## 5. Impegni (deciso il 3/12/2026)

5.1. Non un calendario completo: un elenco di **impegni di scuola** della materia. I compiti i ragazzi li hanno
già sul registro elettronico e sul diario; un calendario da tenere in parallelo resterebbe vuoto.

5.2. Un impegno ha: **tipo** (verifica, interrogazione, compiti), **materia**, **argomento** (scelto dall'elenco
oppure «non lo so»), **giorno**, promemoria acceso o spento. Si scrive in due tocchi. Sostituisce il dato «verifica
dello studente» (argomento, data) previsto dal doc «Beta: todo».

5.3. In Home l'impegno più vicino sta in cima («Per giovedì: ablativo assoluto»), con i tre posti dell'argomento:
missione, Palestra, Quaderno. Dopo la data compare «Com'è andata?» (risposta facoltativa), senza notifiche.

5.4. Lo studente lo trova in «I miei impegni» (menu, prima «Ho una verifica») e dalla card in Home. Gli viene
proposto la prima volta dopo la prima missione superata: «Hai una verifica o dei compiti di latino in arrivo?».

5.5. Nessun conto alla rovescia (Gamification §8b.4): la Home dice «Per giovedì», non «mancano 2 giorni».

5.6. **Fascia di studio** (deciso il 3/12/2026): creando un impegno lo studente indica quando studia di solito
(primo pomeriggio, tardo pomeriggio, prima di cena; di default il tardo pomeriggio). I promemoria arrivano lì.

5.7. **Ripasso per la verifica** (deciso il 3/12/2026). Il promemoria di verifica o interrogazione apre una
sessione guidata breve (circa 10 minuti) sull'argomento dell'impegno, pensata per scaricare l'ansia da prestazione
e non per aumentarla:

1. l'«In breve» della Risorsa (circa 2 minuti);
2. 3 voci della Palestra dell'argomento, **dalla più facile alla più difficile** (difficoltà, Gamification §3),
   così i primi esercizi riescono; prima quelle già superate, poi una da rifare o mai svolta;
3. una chiusura che dice cosa lo studente sa fare («Hai tradotto 3 frasi con l'ablativo assoluto»), senza voti.

Le voci valgono come in Palestra (punti, tris, sfida del giorno). Lo studente può fermarsi quando vuole: ciò che ha
fatto resta. Senza argomento nell'impegno, la sessione chiede prima l'argomento. È il «piano corto» della lavagna
(«Ho il compito domani») reso il cuore del promemoria.

5.7-bis. **Dettagli del ripasso** (3/12/2026, flow nel documento «BStudent — Flow del ripasso per la verifica
(MVP)»). Due sessioni: ripasso completo due giorni prima, **ripasso leggero** il giorno prima (circa 5 minuti:
«In breve» in una riga, 1 esercizio sul punto da rivedere, chiusura). Con una risposta sbagliata compare la
spiegazione legata all'opzione scelta (Motore errori §3.1; nella beta un campo di spiegazione per distrattore) e
«Riprova con una frase simile», una volta. Se sbaglia i primi due esercizi, propone la missione dell'argomento.
La chiusura dice cosa sa fare e al massimo un punto da rivedere; mai voti né percentuali.

5.8. **Il ripasso e l'abbonamento** (deciso il 3/12/2026). Il **primo ripasso per la verifica è gratuito**; i
successivi sono nell'abbonamento. Il ripasso è, con l'esperienza di studio della missione, il momento in cui si
decide se pagare: è lo stesso bisogno per cui oggi si pagano le ripetizioni. Per questo va progettato con cura e
validato con gli studenti prima di chiuderlo dietro l'abbonamento.

- Il primo ripasso è completo (tutti e tre i passi), non un'anteprima tagliata.
- Senza abbonamento restano aperti la Palestra e il Quaderno dell'argomento: lo studente non resta mai senza
  niente da fare prima di una verifica (come Regole §12.1 con le vite a zero).
- Il promemoria arriva comunque; dal secondo ripasso, toccandolo, lo studente senza abbonamento vede cosa
  contiene l'abbonamento e la strada per attivarlo (flow del genitore, da progettare).
- **Beta** (deciso il 3/12/2026; 20 tester, nessun pagamento): dal secondo ripasso compare la schermata
  dell'abbonamento con «Sblocca»; lo studente avvisa il genitore e il ripasso si apre comunque. Si contano chi
  vede la schermata, chi tocca «Sblocca», quanti genitori aprono la loro pagina e toccano «Attiva».
- **Dopo la beta** (deciso il 3/12/2026): pagamento subito, nessuno sblocco in attesa del genitore. Mentre il
  genitore paga, lo studente ha Palestra e Quaderno dell'argomento.
- Il primo ripasso gratuito è **uno per studente** (deciso il 3/12/2026).

## 6. Notifiche (deciso il 3/12/2026)

6.1. **Web push dalla webapp installata (PWA)**, nessuna app nativa per l'MVP. Android: permesso dal browser.
iPhone: solo se BStudent è aggiunto alla schermata Home (iOS 16.4 o successivo), e il permesso si chiede dopo un
tocco dello studente.

6.2. **Solo avvisi legati a qualcosa che ha deciso lo studente:**

| Avviso | Quando |
| --- | --- |
| Promemoria di verifica o interrogazione | Due giorni prima (ripasso dell'argomento) e il giorno prima (ripasso leggero), nella fascia di studio; apre il ripasso guidato (§5.7) |
| Promemoria dei compiti | Il giorno prima, nella fascia di studio; apre l'argomento |
| Correzione della docente arrivata | All'esito (prima previsto dopo la beta, Svolgimento §4.3) |
| Vite tornate | Solo se era a zero con una missione a metà |

6.3. Al massimo **una notifica al giorno**, mai prima delle 14 nei giorni di scuola né dopo le 21; ogni
promemoria si spegne dall'impegno. Mai «stai per perdere il ritmo», mai marketing al ragazzo (Gamification §8b.4).

6.3-bis. **Il promemoria calma, non allarma.** Niente «verifica domani!» né conti alla rovescia: propone un passo
piccolo e concreto, partendo da ciò che lo studente sa già. Esempio: «Giovedì c'è la verifica di ablativo. 10
minuti oggi per arrivarci con calma: si parte da quello che sai già.»

6.4. Il permesso si chiede quando lo studente aggiunge un impegno («Vuoi che te lo ricordi?»), non alla
registrazione. Su iPhone, nello stesso momento, la guida per aggiungere BStudent alla schermata Home.

6.5. **Effetto sulla misura della beta:** il successo è «tornano da soli». Avvisi legati agli impegni dello
studente lasciano la misura onesta; promemoria generici la falserebbero.

6.6. **TODO legale:** iscrizioni alle notifiche e impegni sono dati di minorenni, da indicare nell'informativa
(Piano MVP, P.3).

## 7. Registrazione e primo accesso (deciso il 3/12/2026)

7.1. **Dai 14 anni l'account nasce subito**, anche con l'email, in stato `pending_verification`; l'email si
conferma dopo. In Home resta un promemoria chiudibile «Conferma la tua email · Rinvia». Nella beta l'email non
confermata non blocca nulla: serve per recuperare la password e ricevere le email di BStudent.

7.2. **Sotto i 14 anni** resta il consenso del genitore prima dell'account (Regole §4, codice attuale: 7 giorni,
5 invii, 60 secondi tra un invio e l'altro).

7.3. **Email già registrata:** messaggio neutro («Ti abbiamo scritto: se hai già un account, accedi») ed email
al proprietario, senza rivelare se l'account esiste.

7.4. **Rinvio del link** della conferma dell'email e del consenso del genitore, con i limiti di oggi.

7.5. **Esercizio di prova senza account**, per chi aspetta il genitore e per la landing 2: corretto senza
salvare nulla.

7.6. **Avviso al genitore da WhatsApp:** condivisione dal frontend. Il messaggio non contiene il link del consenso
(lo studente potrebbe confermare da solo): dice al genitore di aprire l'email di BStudent.

7.7. Dopo la registrazione: classe (obbligatoria) e scuola (facoltativa), poi il personaggio (Gamification §6.6,
§5.1). La leggibilità si sceglie nell'ultima scheda del tutorial della prima missione.

## 8. Rappresentazione SQL prevista (proposta)

Solo aggiunte, come nelle migrazioni precedenti. I nomi si fissano scrivendo la migrazione.

- `missions`: argomento (`topic_id`, obbligatorio per pubblicare nell'MVP).
- `mission_runs` / `mission_run_lessons` / checkpoint: lo stato per tappa basta già; cambia il calcolo in
  `utilities.MissionPath` (§3.6) e il controllo «dopo un esercizio si procede solo se superato».
- `evolution_stage_rules`: tipo di regola «argomenti superati» con soglia (4).
- `student_commitments`: studente, materia, tipo (`test` | `oral` | `homework`), `topic_id` facoltativo, giorno,
  promemoria acceso, esito facoltativo («Com'è andata?»), date di creazione e modifica.
- `students`: obiettivo del ritmo (giorni a settimana, da 2 a 4, predefinito 3).
- `student_commitments`: fascia di studio (anche come preferenza dello studente, riusata come predefinita).
- `push_subscriptions`: studente, endpoint, chiavi, dispositivo, data, revoca.
- `notification_log`: studente, tipo, oggetto, data di invio (serve al limite di una al giorno e all'idempotenza).
- `users`: con la registrazione dai 14 anni l'utente nasce in `pending_verification` senza passare da
  `registration_requests`.

## 9. Regole precedenti che cambiano

| Prima | Ora |
| --- | --- |
| Lezioni ed esercizi uno alla volta, nell'ordine; dopo un esercizio si procede solo se superato (Regole §9.1) | Tappe in qualsiasi ordine; esercizio della docente per ultimo (§3) |
| Stato sulla mappa: completata, attuale, bloccata (Regole §5.9) | Superata, consigliata, da fare (§2.6) |
| Evoluzione I al primo corso completato (Gamification §4.1, Regole §10.4) | 4 argomenti superati (§4) |
| «Dove si trova lo studente» = primo passo non fatto (Svolgimento §11) | Tappe fatte + tappa consigliata (§3.6) |
| Verifica dello studente: argomento e data (doc «Beta: todo») | Impegni: verifica, interrogazione, compiti (§5) |
| Avviso della correzione dopo la beta (Svolgimento §4.3) | Notifica nell'MVP (§6) |
| Account dopo il clic sul link di conferma, anche dai 14 anni | Account subito dai 14 anni (§7.1) |
| «Corso» mostrato allo studente | «Percorso» (§2.3) |
| Una missione in corso per materia (Svolgimento §9) | Più missioni in pausa, un solo esercizio aperto alla volta (§3.7) |
| Livello del giocatore e cristallo nell'MVP (nota di stato del 3/12) | Fuori dall'MVP (§4.5, §4.6) |
| Serie giornaliera (Gamification §7.2) | Ritmo settimanale scelto dallo studente (§11) |
| Promemoria la sera prima | Due promemoria nella fascia di studio, con il ripasso guidato (§5.6, §5.7, §6) |
| — | Primo ripasso per la verifica gratuito, i successivi nell'abbonamento (§5.8) |

## 10. Studio, immersione, mondo virtuale (deciso il 3/12/2026)

10.1. Personaggi ed evoluzioni erano nati per una roadmap con un mondo virtuale (college, gare annuali) e per dare
immaginazione a chi non ne ha. Nell'MVP si tengono, con un ruolo al servizio dello studio, in tre livelli:

| Livello | A cosa serve | Quando |
| --- | --- | --- |
| 1 · Studio | Capire, ricordare, prepararsi: argomenti, missioni, Palestra, Quaderno, impegni | MVP |
| 2 · Immersione | Vedere il mondo del testo: una scena per missione, con il personaggio come compagno | MVP, versione minima |
| 3 · Mondo virtuale | College, gare, personaggio personalizzabile | Dopo la beta, se il livello 2 funziona |

10.2. **Livello 2, versione minima:** una scena per argomento (illustrazione AI a tutta larghezza nel briefing e,
sfumata, a fine missione); il personaggio dello studente è un'immagine a parte, appoggiata sopra la scena, così non
si ridisegna in ogni scena. Nessuna animazione, nessun mondo da esplorare. Immagini: circa 5 scene per il percorso
d'ingresso e 6 del personaggio (2 personaggi × 3 stadi, una posa).

10.3. **Regola di priorità:** il livello 2 si fa solo dopo che i contenuti delle missioni del percorso d'ingresso
sono pronti. Se tempo o contenuti mancano, è la prima cosa da tagliare.

10.4. **Dati:** la scena usa il campo copertina della missione (`cover_reference`, Cloudinary); le immagini dei
personaggi per stadio usano `skin_evolutions`. Nessuna tabella nuova.

10.5. **Da misurare nella beta:** quanti aprono «Io», quanti cambiano personaggio, cosa succede alla prima
evoluzione. Nel test con 3–5 ragazzi: la stessa missione con la scena e senza.

10.6. **TODO prima del livello 3:** parere legale sulle gare sponsorizzate da brand reali, che sono pubblicità
rivolta a minorenni (oggi vietata da Gamification §8b.4).

## 11. Ritmo settimanale al posto della Serie (deciso il 3/12/2026)

11.1. La Serie giornaliera allena a non rompere la catena, non a studiare bene. Il **Ritmo** allena la costanza
come la serve lo studio: ripasso distribuito nella settimana. Sostituisce la Serie di Gamification §7.2.

11.2. Lo studente sceglie quanti **giorni di studio a settimana** vuole fare: 2, 3 o 4 (di default 3, lo stesso
obiettivo della beta); si cambia dalla schermata Io. Un giorno conta come nella Serie (Gamification §7.2): almeno un esercizio superato
con il 60%, in Palestra o in missione; il giorno segue l'ora italiana; la settimana va da lunedì a domenica.

11.3. In alto si vede «Ritmo 2 di 3»; in Home la settimana con 7 pallini. Il record è il numero di **settimane di
fila** in cui lo studente ha raggiunto il suo ritmo; una settimana mancata riparte da zero senza cancellare il
record e senza rimproveri.

11.4. Con un impegno in arrivo, il ritmo suggerisce di distribuire le sessioni nei giorni prima invece di studiare
tutto l'ultimo giorno.

11.5. Nessun premio legato al ritmo, nessun messaggio di pressione (come Gamification §7.2). Si calcola dai tentativi valutati;
serve solo salvare l'obiettivo scelto.

## 12. Linguaggio inclusivo (deciso il 3/12/2026)

12.1. BStudent non chiede il genere dello studente, e il personaggio scelto non lo indica. I testi rivolti allo
studente (schermate, notifiche, email) sono **neutri per costruzione**: si riformula per evitare gli accordi di
genere. «Ciao di nuovo» invece di «Bentornato/a», «Ce l'hai fatta» o «Sai tradurlo» invece di «Sei pronto/a»,
«Missione superata» (riferito alla missione) invece di «Sei stato bravo».

12.2. Niente asterischi, chiocciole o schwa: con i lettori di schermo e con il carattere ad alta leggibilità
(Leggibilità, dislessia) rendono il testo più difficile.

12.3. **Dopo l'MVP, da valutare:** una preferenza facoltativa «Come preferisci che ti scriviamo?» (al femminile, al
maschile, neutro) in Account, da indicare nell'informativa.

## 13. Da aggiungere ai blueprint precedenti

Una riga di rimando a questo documento in: Regole §5.9 e §9.1; Gamification §4.1, §7.2 e §8b.1; Svolgimento §9 e §11.

## 14. Genitore e abbonamento (deciso il 3/12/2026, dettagli da confermare)

Flow completo nel documento «BStudent — Flow del genitore e abbonamento (MVP)».

14.1. **Due ingressi, una pagina.** Il ragazzo arriva da passaparola e influencer e incontra l'abbonamento al
secondo ripasso (§5.8); il genitore arriva dalle ads alla landing per i genitori. Entrambi finiscono nella
**pagina del genitore**: progressi del figlio, abbonamento, prezzo, pagamento.

14.2. **Avviso al genitore dall'app:** il ragazzo scrive l'email del genitore (sotto i 14 anni è già nota dal
consenso) e BStudent manda l'email; in alternativa condivide un link su WhatsApp. Al ragazzo non si mostrano
prezzi né offerte (Gamification §8b.4).

14.3. **Collegamento genitore–figlio:** dall'ingresso 1 la pagina del genitore è legata all'account del figlio
da un link personale; dall'ingresso 2 il genitore, dopo il pagamento, riceve un link da mandare al figlio, che
crea l'account o accede e si collega.

14.3-bis. **Area genitore** (deciso il 3/12/2026): un accesso del genitore separato da quello del figlio, come
nel registro elettronico, con email e password (o Google); dalle email di BStudent entra con un tocco. Ci trova
il riepilogo del figlio e gestisce o disdice l'abbonamento (portale Stripe). Il genitore c'è, ma non entra nello
spazio del ragazzo.

14.4. **Cosa vede il genitore** (deciso il 3/12/2026): impegni, argomenti superati, ripassi fatti, giorni di
studio della settimana. Errori, note, tentativi e tempi restano solo dello studente. Lo studente lo legge prima di
avvisare a casa: «BStudent resta tuo».

14.5. **Email al genitore:** la richiesta del figlio, la conferma del pagamento, una dopo ogni verifica
(«Com'è andata?», con il riepilogo). Nessuna newsletter senza consenso.

14.6. **Beta:** nessun pagamento (§5.8). Si contano: schermata vista, «Sblocca», avviso mandato, pagina del
genitore aperta, «Attiva».

14.7. **SQL previsto (proposta):** `parent_links` (studente, email del genitore, token, stato, date), utente genitore con ruolo proprio,
`subscriptions` legata allo studente con l'email di chi paga, contatore degli impegni preparati per studente.

14.8. **Pagamento** (deciso il 3/12/2026): Stripe. **Prezzo e piani: da decidere dopo la beta e la stima dei
costi di produzione.** Proposta di Giulia: 9,90 € per le versioni, con piani superiori in rilasci successivi.
Alternativa da valutare: piani superiori divisi per presenza dell'insegnante (correzioni, interrogazioni).
Riferimento: un'ora di ripetizioni di latino o greco costa 20–40 €. Nella beta la pagina del genitore mostra
un prezzo provvisorio, configurabile senza toccare il codice. **Modello dati:** l'abbonamento salva un piano e
cosa sblocca (per esempio versioni, grammatica, correzioni), non un sì/no «premium», così i piani si aggiungono
senza migrazioni. **Da decidere:** informativa per l'email del genitore scritta da un minorenne e per il
collegamento.

14.9. **Contenuti** (deciso il 3/12/2026): le spiegazioni sono di Giulia, insegnante laureata in Lettere
classiche; la landing lo dice con nome e laurea.

## 15. Preparazione alla versione (deciso il 3/12/2026, sostituisce §5.7 e §5.7-bis)

Flow nel documento «BStudent — Flow della preparazione alla verifica (MVP)». Il ripasso da 10 minuti dei §5.7 e
§5.7-bis è superato: il latino e il greco non si ripassano, si allenano. Il metodo è quello delle ripetizioni di
Giulia: pratica → teoria quando serve → spiegazione → pratica.

15.1. **Perimetro dell'MVP: solo la versione.** Nell'MVP un impegno è una versione (verifica di traduzione), con
uno o più argomenti, giorno e fascia di studio. Verifica di grammatica, interrogazione e compiti arrivano in
rilasci successivi (la verifica di grammatica pesa soprattutto in prima superiore).

15.2. **Piano di preparazione:** salvando l'impegno, l'app distribuisce le sessioni nei giorni che mancano, nella
fascia di studio: due sessioni da 6 righe di una versione scelta sugli argomenti e, il giorno prima, le regole
incontrate nella versione (lezione e 1–2 voci della Palestra ciascuna). Con più giorni: una seconda versione o
la simulazione (12 righe in 2 ore). Lo studente può spostare le sessioni; una sessione saltata ricalcola il piano.

15.3. **Righe all'ora:** per la sufficienza in una versione di circa 12 righe servono circa 6 righe all'ora. Righe
valide diviso tempo attivo (pausa e app chiusa non contano). È la misura del progresso, non un voto.

15.4. **Sessione (modalità verifica):** le 6 righe sempre visibili insieme, con titolo e sottotitolo in italiano;
un campo di traduzione per riga; timer del tempo trascorso (mai conto alla rovescia, nascondibile; sempre visibile
nella simulazione); salvataggio automatico. Poi le domande chiuse sui **punti critici**, scritte dall'insegnante
(solo dove servono, ognuna legata alla sua riga), poi «ricontrolla» con le righe da rivedere segnate, poi conferma
e confronto con la **versione commentata** riga per riga. Una riga è valida se i suoi punti critici sono giusti;
una riga senza punti critici è valida.

15.5. **Contro l'abbandono:** «Bloccato?» su ogni riga (saltarla e tornarci, un indizio di metodo, la teoria del
Quaderno); dopo la riga 3 un messaggio con tempo impiegato e ora prevista di fine, e l'invito facoltativo a una
pausa (il tempo si ferma); il lavoro parziale conta e il piano riparte dalla riga successiva.

15.6. **Lacune di italiano:** un punto critico sbagliato di analisi (soggetto, complemento) propone anche una scheda
breve di grammatica italiana.

15.7. **Niente AI, niente cappello, niente vite:** la correttezza passa dai punti critici e dalla versione
commentata; il cappello resta solo nelle missioni (Regole §11); la preparazione non usa vite. Dizionario: quello
cartaceo dello studente, come in verifica. Nessuna risposta da riordinare (difficile per chi ha la dislessia).

15.8. **Gratuito e abbonamento:** è gratuito il primo impegno, con il suo piano completo; dal secondo serve
l'abbonamento (§5.8, §14). Beta: si apre comunque.

15.9. **Contenuti per versione:** testo diviso in righe, titolo e sottotitolo in italiano, argomenti coperti,
traduzione commentata riga per riga con le alternative accettabili, domande sui punti critici con la spiegazione
di ogni risposta sbagliata e il collegamento alla lezione, indizi di metodo, schede di italiano collegate quando
servono.

15.10. **SQL previsto (proposta):** `versions` (titolo, sottotitolo, autore, argomenti, stato editoriale),
`version_lines` (numero, testo, traduzione commentata, alternative), `version_critical_points` (riga, domanda,
risposte, spiegazioni, lezione collegata), `preparation_plans` e `preparation_sessions` (impegno, giorno, righe,
stato), `version_attempts` e `version_attempt_lines` (testo dello studente, tempo attivo, righe valide).

## 16. Sfondo scelto dallo studente (deciso il 7/12/2026)

16.1. L'app dello studente ha più sfondi scuri, ognuno con le sue card (design system «BStudent Notte»): **Notte** (default),
**Cielo sul mare** e **Notte sulla scogliera**. Il foglio di traduzione resta chiaro su ogni sfondo. Lo sfondo scelto
vale in tutta l'app dello studente, lezioni video comprese: non ci sono sfondi a parte.

16.2. Lo studente sceglie lo sfondo dalla pagina «Io». La scelta vale su tutti i suoi dispositivi, quindi si salva nel
backend: campo `background_theme` su `students`, con valori `notte`, `mare`, `scogliera` e default `notte`; si legge e si
cambia sotto `/me`.

16.3. **Misura della beta:** un evento a ogni cambio di sfondo (studente, sfondo precedente, sfondo nuovo, data). Dopo la
beta si tengono gli sfondi più usati; uno sfondo tolto riporta i suoi studenti al default.

16.4. Landing e area genitore non usano questi sfondi: possono restare chiare.

## 17. Calendario e sincronizzazione (deciso l'8/12/2026)

17.1. Il Calendario diventa una sezione dell'app dello studente (barra a sinistra su tablet e desktop, barra in basso sul
telefono): qui si aggiungono e si cambiano gli impegni. Supera il §5.1 («non un calendario completo»); i contenuti della
pagina sono da definire. In Home la fila dei giorni («La tua settimana» sul telefono, «La tua organizzazione» su tablet e
desktop) apre il Calendario sul giorno toccato.

17.2. **TODO dopo la beta: sincronizzazione con Google Calendar, nel backend.** Il frontend mostra solo «Collega Google
Calendar» e lo stato del collegamento; tutto il resto sta nel backend, perché:
- i token di Google (refresh token) sono segreti e vanno conservati cifrati sul server, mai nel browser;
- la sincronizzazione deve funzionare anche ad app chiusa (impegno aggiunto da un altro dispositivo, promemoria);
- il consenso al collegamento va registrato (chi, quando, cosa) ed è revocabile.

Ordine proposto: prima l'**esportazione** dei nostri impegni verso il calendario dello studente (feed iCal personale,
in sola lettura, senza OAuth), poi l'eventuale collegamento con OAuth in scrittura. La lettura del calendario Google dello
studente richiede la verifica dell'app da parte di Google: si valuta solo se serve davvero.

17.3. **TODO legale:** impegni e collegamento a un account Google sono dati di minorenni, da indicare nell'informativa
insieme a quelli del §6.6.
