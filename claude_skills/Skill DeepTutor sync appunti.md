---
name: deeptutor-sync-appunti
description: Usa questa skill quando l'utente ha aggiunto, modificato o cancellato appunti in ~/axpico-notes/Politecnico e vuole che DeepTutor li conosca. Attivala per richieste tipo "aggiorna analisi in DeepTutor", "ho finito gli appunti di Analisi, aggiungili alla conoscenza", "sincronizza i knowledge base", o per collegare una nuova cartella/materia a un knowledge base.
tags:
  - claude-skills
  - deeptutor
---

# Sincronizzare gli appunti con DeepTutor

DeepTutor (installato in `~/Projects/DeepTutor`, runtime home uguale, API su `http://127.0.0.1:8001`) cerca negli appunti tramite knowledge base (KB). Un KB può essere **collegato a una cartella** (linked folder): da lì si importano i file nuovi e modificati.

| KB | Cartella | Collegato? |
| --- | --- | --- |
| `analisi1` | `~/axpico-notes/Politecnico/Analisi 1` | sì (linked folder) |
| `gal` | `~/axpico-notes/Politecnico/Geometria e Algebra Lineare` | sì (linked folder; video esclusi) |

Verifica sempre lo stato reale con `curl -s localhost:8001/api/knowledge-bases/<kb>/linked-folders` prima di agire.

## Aggiornare un KB collegato (caso normale)

```bash
deeptutor-sync analisi1 --dry-run   # mostra nuovi (+), modificati (~), eliminati (-) senza toccare nulla
deeptutor-sync analisi1             # applica
```

Lo script `~/.local/bin/deeptutor-sync`:
1. avvia DeepTutor se è spento (`deeptutor start --detach --no-browser`);
2. confronta la cartella con i file già sincronizzati (stessa regola di DeepTutor: data di modifica);
3. per i file **modificati o eliminati** cancella la vecchia copia dal KB (`DELETE /api/knowledge-bases/<kb>/files/<percorso relativo>`);
4. lancia la sync della cartella (`POST .../sync-folder/<folder_id>`) e aspetta la fine;
5. se qualcosa era modificato/eliminato, forza la ricostruzione dell'indice (`POST .../reindex` con `embedding_model` = selezione attuale) e aspetta.

Riporta all'utente le righe `+ ~ -` e l'esito finale (`completed: N/N file`). Se l'indicizzazione fallisce, lo script esce con errore: guarda `~/Projects/DeepTutor/data/knowledge_bases/<kb>/.indexing-run.json` (campo `documents[*].reason`).

### Perché non basta la sync della cartella

Verificato su DeepTutor 1.7.5:
- un file **modificato** viene aggiunto come `nome (2).md` e la versione vecchia resta;
- `DELETE` di un file toglie la copia da `raw/` ma **non** i suoi pezzi dall'indice: la ricerca continua a trovare la versione vecchia;
- `POST /reindex` senza parametri risponde `noop` ("no reindex needed"): serve passare `embedding_model` per forzarlo.

- i **video/audio** (`.mp4`, `.mp3`, …) vengono presi dalla sync ma non c'è una trascrizione vera: o falliscono (`runtime_failure`) o diventano un pezzo vuoto `### Audio Transcript`. Lo script toglie le loro copie dal KB dopo la sync e li lascia segnati come sincronizzati;
- se un'indicizzazione è **parziale**, DeepTutor non registra nessun file come sincronizzato (la sync successiva li riaggiungerebbe tutti come `(2)`): se gli unici falliti sono video/audio lo script registra lui il batch; se fallisce un appunto vero si ferma ed elenca file e motivo.

Quindi: solo file nuovi → basta la sync (veloce). Modifiche/cancellazioni → anche la ricostruzione completa (circa 6 minuti per 150 file sulla GPU).

## Collegare una nuova materia

```bash
A=localhost:8001/api/knowledge-bases
curl -s -X POST $A -F name=<kb>                       # KB vuoto
curl -s -X POST $A/<kb>/link-folder -H 'Content-Type: application/json' \
  -d '{"folder_path":"/home/axpico/axpico-notes/Politecnico/<Materia>"}'
deeptutor-sync <kb>                                    # prima indicizzazione
```

Nome KB: minuscolo, senza spazi (es. `fondamenti`). La sync prende `.md`, `.pdf`, `.html`, `.svg`; i video li prende ma lo script li esclude.

## Collegare un KB esistente creato copiando i file (es. `gal`)

Non collegare la cartella a un KB che ha già i file: alla prima sync verrebbero tutti duplicati. Chiedi conferma all'utente, poi ricrealo (gli appunti non vengono toccati):

```bash
curl -s -X DELETE $A/<kb>
```
poi i passi di "Collegare una nuova materia" con lo stesso nome.

## Regole

- Non usare `deeptutor run`/`deeptutor chat` mentre l'app web è accesa (un solo processo per runtime home).
- Ollama deve essere attivo (`systemctl is-active ollama`): gli embedding sono `bge-m3` locale sulla GPU.
- Non cancellare KB senza conferma dell'utente.
