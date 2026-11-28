<div align="center">

<img src="../assets/git-swapping-mark.svg" width="96" height="96" alt="Simbolo dei due profili di Git Swapping" />

# Git Swapping

[English](../../README.md) · [Español](../es/README.md) · **Italiano**

**Ogni repository, con il suo account.**

Profili Git per repository da PowerShell.

[![v0.1.0-alpha.3](https://img.shields.io/badge/release-v0.1.0--alpha.3-256b56?style=flat-square)](../releases/v0.1.0-alpha.3.md) [![CI](https://github.com/karatekah/git-swapping/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/karatekah/git-swapping/actions/workflows/ci.yml) [![Windows](https://img.shields.io/badge/piattaforma-Windows-64748b?style=flat-square)](#requisiti)

[Avvio rapido](#avvio-rapido) · [Comandi](#comandi) · [Note alfa.3](../releases/v0.1.0-alpha.3.md) · [Segnala un errore](https://github.com/karatekah/git-swapping/issues)

</div>

---

Assegna un profilo una volta e lavora in ogni progetto con la sua identità locale. **Alfa sperimentale:** remoti GitHub via HTTPS, configurazione locale e controlli espliciti.

## Funzioni dell'alfa

- Identità locale con `user.name` e `user.email`, mantenendo la configurazione globale.
- Selezione del profilo in base al proprietario o associazione esplicita a un repository condiviso nella versione di sviluppo.
- Controllo degli URL di fetch e push, aggiornando anche un `pushurl` esplicito. Devono indicare lo stesso repository.
- Modifiche preparate sotto lock e sostituzione atomica della configurazione, evitando aggiornamenti parziali.
- Errori espliciti per comandi Git falliti, remoti mancanti, URL incompatibili e identità in conflitto.
- Dati reali in `profiles.psd1`, escluso da Git; nel repository è inclusa soltanto una configurazione di esempio.

## Requisiti

Windows PowerShell 5.1 o PowerShell 7 su Windows; Git 2.31 o successivo in `PATH`; autenticazione HTTPS già configurata, per esempio con Git Credential Manager.

Sono supportati repository di lavoro normali con un URL fetch di `origin` e al massimo un URL push esplicito. SSH, repository bare, GitHub Enterprise, URL multipli e file di configurazione simbolici non sono supportati. La sostituzione atomica richiede un filesystem locale compatibile.

## Avvio rapido

Queste istruzioni usano `main`, che include l'installazione guidata e la gestione interattiva dei profili introdotte in `v0.1.0-alpha.3`.

```powershell
git clone https://github.com/karatekah/git-swapping.git
cd git-swapping
.\install.ps1
git-profile list
```

Il programma di installazione chiede un'etichetta per ciascun profilo, il nome e l'indirizzo email per i commit e il nome utente GitHub. Puoi usare etichette come `personal` o `lavoro`. Per i commit puoi usare un indirizzo `noreply` di GitHub.

Il comando è disponibile nella sessione corrente e nelle successive sessioni dello stesso host di PowerShell. Esegui lo script in ogni edizione o host che usi. Se `profiles.psd1` esiste, lo script riutilizza gli account e salva una copia del profilo di PowerShell prima di modificarlo.

## Lavorare in un repository di tua proprietà

Se il progetto esiste già su GitHub, esegui `git clone URL_HTTPS` ed entra nella directory del clone. Git configura `origin` durante la clonazione. Per un nuovo progetto locale, crea prima un repository vuoto su GitHub con l'account che vuoi usare. Nella directory del progetto, sostituisci l'URL di esempio con il tuo:

```powershell
git init -b main
git remote add origin https://github.com/tuo-account/progetto.git
```

Nella versione di sviluppo, esegui `git-profile start` nel repository prima del primo commit. Git Swapping seleziona il profilo del proprietario di `origin`, mostra le modifiche previste e chiede conferma prima di salvarle. Mostra il repository, il profilo, il branch corrente e l'URL di push. Per pubblicare un nuovo progetto su `main`, sostituisci `README.md` con i file che hai creato.

```powershell
git-profile start
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

## Lavorare come collaboratore

Accetta l'invito su GitHub con l'account che userai, oppure verifica che abbia già il permesso di scrittura. Clona il repository condiviso tramite HTTPS ed entra nella directory. Se hai già il clone, apri quella directory ed esegui `git-profile start`.

```powershell
git clone https://github.com/organizzazione/progetto.git
cd progetto
git-profile start
```

La prima volta, scegli il profilo con accesso al repository e digita `y` per confermare le modifiche mostrate. In seguito il comando riutilizza il profilo del clone e chiede conferma solo se ci sono modifiche da salvare. Premi Invio per annullare. Se cloni un repository privato e il gestore delle credenziali ha più account, inserisci il nome utente prima di `@github.com` nell'URL di clonazione per indicare l'account da usare.

`start` mantiene il branch corrente. Se sei su `main` e il progetto consente il push diretto, crea i commit ed esegui `git push origin main`. Se richiede una pull request, crea un branch con `git switch -c fix-login`, crea i commit, pubblica il branch con `git push -u origin fix-login` e apri la pull request. Se hai accesso in lettura e il progetto permette i fork, clona il tuo fork e preparalo come un repository di tua proprietà.

## Applicare un profilo esplicitamente

`git-profile use -Auto -WhatIf` mostra l'anteprima per il profilo di collaborazione salvato o per il profilo del proprietario di `origin`. `git-profile use -Auto` lo applica direttamente. Usa `git-profile use personal` per indicare il profilo oppure `git-profile use lavoro -Repository organizzazione/progetto` per associare esplicitamente l'account di collaborazione. Se cambia il repository in `origin`, `start` si ferma per consentirti di controllare la destinazione e associare nuovamente l'account corretto. `git-profile status` mostra la diagnostica locale completa.

## Comandi

| Comando | Funzione |
| --- | --- |
| `git-profile` oppure `git-profile help` | Mostrare utilizzo e versione |
| `git-profile list` | Elencare i profili, anche fuori da un repository |
| `git-profile add PROFILO` | Creare un profilo con l'identità per i commit e il nome utente GitHub |
| `git-profile edit PROFILO` | Modificare un profilo salvato. Premi Invio per mantenere il valore di un campo |
| `git-profile remove PROFILO` | Rimuovere un profilo salvato dopo aver confermato |
| `git-profile current` | Mostrare l'identità locale e gli URL effettivi di fetch e push di `origin` |
| `git-profile start` | Preparare il repository corrente e confermare le modifiche locali |
| `git-profile use PROFILO` | Verificare e applicare il profilo scelto al repository |
| `git-profile use PROFILO -Repository PROPRIETARIO/REPO` | Applicare e salvare un profilo di collaborazione per questo clone |
| `git-profile use -Auto` | Applicare il profilo di collaborazione salvato o scegliere in base al proprietario di `origin` |
| `git-profile use -Auto -WhatIf` | Vedere il profilo, l'identità e gli URL effettivi prima di salvare. Funziona anche con un profilo esplicito |
| `git-profile check` | Verificare il profilo atteso, le destinazioni di `origin`, il remoto predefinito per il push e le identità effettive di autore e committer |
| `git-profile status` | Mostrare il profilo atteso, le identità effettive e la provenienza delle impostazioni in conflitto |
| `git-profile audit [CARTELLA]` | Controllare ricorsivamente il profilo atteso e i problemi di configurazione di ogni albero di lavoro Git |

Esegui `list`, `add`, `edit` o `remove` da qualsiasi directory. Questi comandi gestiscono gli account nel file locale `profiles.psd1`. Per applicare un'identità modificata a un repository, esegui `git-profile use PROFILO` al suo interno. Digita `y` per confermare la rimozione o premi Invio per annullarla. Se rimuovi un profilo salvato, i repository conservano l'identità e gli URL già applicati. Se l'elenco è vuoto, puoi creare un nuovo profilo con `add`.

Gli errori generano eccezioni PowerShell, gestibili con `try` / `catch`. La funzione non chiude il terminale. `use` conferma il salvataggio; esegui `check` per rilevare altre impostazioni che sovrascrivono l'identità.

Nella versione di sviluppo, `git-profile audit 'C:\Progetti'` controlla la cartella e le sottocartelle senza connessione e in sola lettura. Se ometti il percorso, parte dalla cartella corrente. Salta le sottocartelle collegate. Il risultato `OK` indica che la configurazione locale ha superato i controlli. Per ogni riga `Review`, `NextAction` indica cosa fare nell'albero di lavoro. Un'impostazione che sovrascrive l'identità o un conflitto con il remoto ha la precedenza. Il controllo consiglia `git-profile use -Auto -WhatIf` dopo aver verificato gli URL proposti. Il comando seguente include tutti i motivi.

```powershell
git-profile audit 'C:\Progetti' | Where-Object Result -eq 'Review' | Format-List *
```

Se `git push` senza argomenti seleziona una destinazione diversa da `origin`, `check` e `status` indicano l'impostazione Git responsabile e la sua provenienza. La verifica avviene senza connessione. `use` richiede che `origin` sia definito direttamente nella configurazione Git locale. In presenza di una regola `includeIf.hasconfig:remote.*.url`, configura `origin` con l'account HTTPS desiderato prima di eseguire `use`.

## Identità e autenticazione

Autore del commit, utente nell'URL e credenziale di autenticazione sono distinti. `check` funziona senza rete e non verifica permessi remoti. Un fetch riuscito dimostra accesso in lettura; non dimostra permessi push e non identifica la credenziale utilizzata.

Lo strumento mantiene credenziali e configurazione globale esistenti e non cambia l'account attivo di `gh`. I commit precedenti conservano i propri metadati; `noreply` protegge i nuovi commit.

## Architettura e sviluppo

| Parte | Implementazione |
| --- | --- |
| CLI | Funzione in `git-profile.ps1`, caricata da `$PROFILE` |
| Installazione | `install.ps1` configura gli account e registra la funzione |
| Account | File dati locale `profiles.psd1` |
| Configurazione | Git installato, codici di uscita verificati e sostituzione atomica |
| Test | Repository temporanei reali, senza rete né credenziali salvate |
| CI | GitHub Actions su Windows PowerShell 5.1 e PowerShell 7 |

I test richiedono Git 2.32 o successivo per isolare la configurazione Git dell'utente. Non serve installare altre dipendenze:

```powershell
powershell -NoProfile -File .\tests\git-profile.Tests.ps1
# Con PowerShell 7 installato:
pwsh -NoProfile -File .\tests\git-profile.Tests.ps1
```

I test coprono entrambi i profili, ripetizione, proprietario errato, URL push separati, lock, scritture fallite e identità che sovrascrivono il profilo.

## Documentazione e prossimi passi

- [Ambito e verifica dell'alfa.3](../releases/v0.1.0-alpha.3.md) · [Changelog](../../CHANGELOG.md).
- Prossimi passi per provare il flusso su altri PC Windows. SSH e altri provider richiedono una progettazione specifica dell'autenticazione.

Se sposti o rinomini la copia, esegui `install.ps1` dalla nuova posizione. Salva una copia di `profiles.psd1` prima di eliminare il repository perché Git esclude il file.

---

[Made by Karatekah](https://github.com/karatekah)
