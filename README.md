# Jupyter Notebook Data Analysis

[badge: build] [badge: python] [badge: jupyter] [badge: license]

## Descrizione

Questo repository contiene un notebook interattivo (`python_data_analysis.ipynb`) che definisce una piccola libreria per la gestione di ricette in Python. Il notebook è pensato come esempio pratico di manipolazione dati, OOP semplice e filtri/analisi leggeri — utile per didattica e prototipazione.

Obiettivi principali:
- Fornire classi semplici per modellare ricette (`Recipe`) e un manager (`RecipeManager`).
- Offrire helper interattivi per inserire ricette, cercare e filtrare in modo avanzato.
- Calcolare statistiche descrittive suldataset di ricette.

---

## Funzionalità chiave

- Definizione delle classi `Recipe` e `RecipeManager` con valori ammessi e timestamp di creazione.
- Inserimento interattivo di ricette tramite `create_recipe(manager)`.
- Ricerca e filtraggio: `search_by_field`, `advanced_filter` e funzioni helper `search_recipe`, `filter_recipes`.
- Statistiche aggregate (conteggi per difficulty/category/status, tempo medio, ricetta più recente).
- Set di esempio pre-caricato per testare subito il notebook.

---

## Classi

### Recipe
Rappresenta una ricetta con i seguenti campi (campi obbligatori nel notebook):

- `id` (int): identificatore univoco, impostato dal `RecipeManager`.
- `name` (str): nome della ricetta.
- `ingredients` (list[str]): lista di ingredienti.
- `procedure` (str): descrizione della procedura.
- `origin_country` (str): paese di origine.
- `prep_time` (int): tempo di preparazione in minuti.
- `difficulty` (str): livello di difficoltà; valori ammessi: `easy`, `medium`, `hard`.
- `category` (str): categoria della ricetta; valori ammessi: `main_course`, `snack`, `ingredient`, `other`.
- `quantity` (int): porzioni o quantità.
- `status` (str): stato della ricetta; valori ammessi: `available`, `donated`, `out_of_stock`.
- `source` (str): fonte/nota.
- `created_at` (datetime): timestamp UTC impostato automaticamente alla creazione.

Comportamento notevole:
- Il metodo `__str__` restituisce una rappresentazione multi-linea leggibile per stampa nel terminale/Notebook.

### RecipeManager
Responsabilità: mantenere una lista di `Recipe`, gestire id, fornire ricerche, filtri e statistiche.

Metodi principali implementati nel notebook:
- `add_recipe(recipe)` — aggiunge una ricetta e assegna `id` progressivo.
- `show_all()` — stampa tutte le ricette registrate.
- `search_by_field(field, value)` — ricerca semplice su campi testuali (case-insensitive). I campi "searchable" sono: `name`, `origin_country`, `difficulty`, `category`, `status`, `source`.
- `advanced_filter(filters)` — filtri combinati: supporta confronto esatto su stringhe, confronto numerico su `prep_time` e `quantity` (con operatori `<=`, `>=`, `==`) e ricerca su singolo ingrediente tramite `ingredients`.
- `generate_statistics()` — restituisce un dizionario con: totale ricette, distribuzioni per difficulty/category/status, tempo medio di preparazione e nome della ricetta più recente.

Nota: il Notebook contiene un mapping `FIELD_ALLOWED_VALUES` per i campi con set di valori ammessi e una lista `SEARCHABLE_FIELDS`.

---

## Funzioni helper (interattive)

- `create_recipe(manager)` — procedura guidata CLI che richiede tutti i campi necessari, valida input (es. difficulty, category, status) e crea un oggetto `Recipe` aggiungendolo al manager.

- `search_recipe(manager)` — helper che chiede all'utente il campo e il valore, poi invoca `manager.search_by_field(...)`.

- `filter_recipes(manager)` — interattivo per costruire più filtri combinati (es. `{"difficulty": "easy", "prep_time": ("<=", 30)}`) e invoca `manager.advanced_filter(...)`.

Esempi d'uso (da eseguire nelle celle del notebook):

- Inserire ricette predefinite: il notebook include una lista `recipes_data` e uno snippet che le aggiunge tutte al manager.
- Stampare tutte le ricette: `manager.show_all()`
- Generare statistiche: `manager.generate_statistics()`
- Filtrare: `filter_recipes(manager)` (interattivo)

---

## Come eseguire il notebook

Prerequisiti:
- Python 3.8+ (consigliato 3.10+)
- Jupyter Notebook o JupyterLab

Suggerimenti rapidi:
1. Crea e attiva un ambiente virtuale:

```bash
python -m venv .venv
source .venv/bin/activate  # zsh
pip install --upgrade pip
pip install jupyter
```

2. Avvia Jupyter nella cartella del progetto:

```bash
jupyter notebook
```

3. Apri `python_data_analysis.ipynb` e esegui le celle in ordine.

---

## Esempio di output

Ricetta stampata (formato di esempio):

```
Recipe ID: 1
Name: Spaghetti al Pomodoro
Ingredients: spaghetti, pomodoro, basilico, olio
Procedure: Cuocere la pasta, preparare il sugo e unire.
Preparation Time: 25 min | Difficulty: easy
Origin: Italy | Category: main_course
Source: Family recipe | Status: available
Created at: 2026-02-11 12:34:56 UTC
```

Statistiche di esempio (snippet):

```
--- STATISTICS ---
Total recipes: 5
Average preparation time: 31.0 minutes

Difficulty distribution:
  easy: 3
  medium: 1
  hard: 1

Category distribution:
  main_course: 2
  snack: 2
  ingredient: 1

Status distribution:
  available: 4
  donated: 1

Most recent recipe: Pancakes
-------------------
```

---

## Estensioni suggerite

- Persistenza su file JSON/SQLite per salvare/riaprire il dataset.
- API REST semplice (Flask/FastAPI) per interagire con le ricette da un client.
- UI minimalista (streamlit) per inserimento e filtraggio senza Notebook.
- Test unitari per `RecipeManager` (pytest).

---

## FAQ & Risoluzione problemi

Q: Il notebook non parte / kernel non risponde.
A: Verifica il venv, reinstallare `jupyter` e riavviare il kernel.

Q: Input interattivi non funzionano nel browser.
A: Alcune installazioni di Jupyter Notebook in browser non supportano bene `input()` nelle celle; provare JupyterLab o eseguire lo script in un terminale.

---

