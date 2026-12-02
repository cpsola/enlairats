# Enlairats

Click [here](README.en.md) for the English version of this README.

<p align="center">
  <img src="2d_prints/graphics/cover_v2.png" alt="Portada d'Enlairats" width="420">
</p>

**Enlairats** és una reinterpretació del clàssic joc de lògica **Gratacels** (també conegut com a Torres), inspirada en l’arquitectura modernista catalana. L’objectiu del joc és completar una graella amb edificis de diferents alçades, respectant les pistes que indiquen quants edificis es poden veure des de cadascun dels costats del tauler.

Aquest repositori recull tots els materials i recursos necessaris per crear la teva pròpia versió del joc: el tauler i les peces per imprimir en 3D, les regles, els taulers en format 2D per imprimir en paper o cartolina i el programari per generar aquests materials.

**Enlairats** és una proposta original que combina els reptes de lògica del conegut joc *Skyscrapers* amb el modernisme català, oferint una experiència de joc 'analògic' d'aquest clàssic passatemps.

<p align="center">
  <img src="3d_prints/photos/enlairats_all.jpg" alt="Conjunt complet d'Enlairats: caixa, tauler, cartes i regles" width="480">
</p>

**Llicència:** [CC BY-NC 4.0](LICENSE) (no comercial). Les tipografies incloses són sota la SIL OFL — vegeu [NOTICE](NOTICE).

## Continguts

1. [Què hi ha al repositori](#1-què-hi-ha-al-repositori)
2. [Com es juga a Gratacels/Enlairats](#2-com-es-juga-a-gratacelsenlairats)
3. [Com imprimir el joc](#3-com-imprimir-el-joc)
4. [Programari (CLI)](#4-programari-cli)
5. [Per a desenvolupadors](#5-per-a-desenvolupadors)
6. [Llicència i atribució](#6-llicència-i-atribució)

---

## 1. Què hi ha al repositori

```text
enlairats/
├── skyscrapers/          # Python package: generate, play, rate, print PDFs
├── sample_boards/        # Sample 4×4 puzzles (JSON)
├── 2d_prints/
│   ├── graphics/         # Cover art, building art, OFL fonts
│   ├── rules/            # Rules source + sample PDFs (CA/EN)
│   └── boards/           # Sample printable board PDF
├── 3d_prints/            # 3D STLs, photos, print guide
├── scripts/              # Helpers (e.g. trim boards per difficulty)
├── LICENSE               # CC BY-NC 4.0
└── NOTICE                # Third-party font notices (OFL)
```
---

## 2. Com es juga a Gratacels/Enlairats

Per a les instruccions de joc d’Enlairats, consulteu el [llibre de regles (català)](2d_prints/rules/sample_instructions.pdf) o el [llibre de regles (anglès)](2d_prints/rules/sample_instructions_en.pdf).

**Enlairats** es basa en les regles del clàssic joc de lògica Gratacels. El joc clàssic (abstracte) de Gratacels funciona així.

L’**objectiu** és completar una graella `N×N` amb edificis de diferents alçades, respectant les pistes situades al voltant del tauler.

Les regles són senzilles:

- Cada casella ha de contenir un edifici d’una alçada entre **1** (el més baix) i **N** (el més alt).
- A cada **fila** i a cada **columna** hi ha d’haver exactament un edifici de cada alçada, sense repeticions.
- Els números situats als quatre costats del tauler indiquen quants edificis es poden veure des d’aquella perspectiva. Els edificis més alts amaguen els més baixos que tenen al darrere.
- L’absència d’una pista significa que no es proporciona cap informació des d’aquella perspectiva.

Cada repte generat té una única solució correcta, que cal descobrir mitjançant la lògica i la deducció.

**Enlairats** dona vida a aquest joc abstracte i el converteix en una experiència tangible i visual. En lloc d’escriure números en una graella, els jugadors construeixen un petit paisatge urbà col·locant miniatures d’edificis modernistes catalans sobre un tauler físic.

---

## 3. Com imprimir el joc

### 3.1 Impressions 2D (paper / cartolina)

El llibre de regles ([català A4](2d_prints/rules/sample_instructions_a4.pdf) / [anglès A4](2d_prints/rules/sample_instructions_en_a4.pdf)) i els taulers d’exemple ([català](2d_prints/boards/sample_boards.pdf) / [anglès](2d_prints/boards/sample_boards_en.pdf)) a punt per imprimir es troben a la carpeta [2d_prints](2d_prints/).

També podeu fer servir el codi Python del projecte per generar nous taulers i tornar a generar el llibre de regles (vegeu la [secció 4](#4-programari-cli)). Els scripts permeten personalitzar la mida del tauler i altres paràmetres.

**Paràmetres d’impressió recomanats:** escala al 100%, color, cartolina 250–300 g/m², dúplex, gir pel **cantó llarg**, enquadernació amb cargol Chicago o anella (llibre de regles).

<p align="center">
  <img src="3d_prints/photos/enlairats_rules_and_boards.jpg" alt="Llibre de regles i cartes de tauler d'Enlairats impresos" width="480">
</p>

### 3.2 Impressions 3D

Consulteu [`3d_prints/README.md`](3d_prints/README.md) per a les indicacions específiques sobre com imprimir les parts 3D del joc.

Els fitxers STL del tauler, els edificis, les fitxes de pista i la caixa són a [`3d_prints/stl/`](3d_prints/stl/).

<p align="center">
  <img src="3d_prints/photos/enlairats_box.jpg" alt="Caixa d'Enlairats amb tauler, edificis i fitxes de pista" width="480">
</p>

<p align="center">
  <img src="3d_prints/photos/enlairats_game.jpg" alt="Tauler d'Enlairats en joc amb edificis i fitxes de pista" width="480">
</p>

---

## 4. Programari (CLI)

El paquet Python de `skyscrapers/` és una eina de línia d’ordres per a la part digital d’Enlairats. Amb ella podeu:

- **Generar** puzzles Skyscrapers/Enlairats amb solució única en JSON
- **Mostrar**, **jugar** i **valorar** taulers (vista ASCII, interfície d’escriptori, traça de dificultat)
- **Imprimir** el llibre de regles (català o anglès) i les cartes de tauler modernistes en PDF

Les subseccions següents cobreixen la configuració i cada ordre.

### 4.1 Configuració

**Requisits:** Python 3.10+, NumPy, ReportLab (per als PDF), Tkinter (per a `play`). Les tipografies són a `2d_prints/graphics/fonts/`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 4.2 Inici ràpid

```bash
# Generate boards
python3 -m skyscrapers generate

# Show / play / rate a sample
python3 -m skyscrapers show sample_boards/<id>.json
python3 -m skyscrapers play --random
python3 -m skyscrapers rate sample_boards/<id>.json

# Printable PDFs
python3 -m skyscrapers print_rules --a4
python3 -m skyscrapers print_boards
```

Per defecte, els JSON es desen a `./sample_boards` i els PDF a `./2d_prints/`.

### 4.3 `generate`

Crea taulers amb solució única i n’escriu cadascun com a fitxer JSON (amb pistes, solució i metadades de dificultat).

```bash
python3 -m skyscrapers generate
python3 -m skyscrapers generate --size 4 --count 3 --clues 6-12 --output-dir ./sample_boards
python3 -m skyscrapers generate --count 2 --show
python3 -m skyscrapers generate --count 1 --show --solution
```

| Opció | Per defecte | Significat |
| ----- | ----------- | ---------- |
| `--size` | `4` | Mida del tauler `N` |
| `--count` | `10` | Nombre de taulers |
| `--clues` | `1-4N` | Interval de pistes `MIN-MAX` |
| `--max-attempts` | `1000` | Intents màxims per tauler |
| `--output-dir` | `./sample_boards` | Directori de sortida |
| `--show` | off | Art ASCII després de cada escriptura |
| `--solution` | off | Amb `--show`, omple la graella |

### 4.4 `show` / `play` / `rate`

Visualitzeu un tauler existent al terminal (`show`), resoleu-lo en una finestra d’escriptori (`play`), o torneu a puntuar-lo i imprimiu una traça completa de l’escala de tècniques (`rate`).

```bash
python3 -m skyscrapers show sample_boards/<id>.json
python3 -m skyscrapers show sample_boards/<id>.json --solution
python3 -m skyscrapers play sample_boards/<id>.json
python3 -m skyscrapers play --random --output-dir ./sample_boards
python3 -m skyscrapers rate sample_boards/<id>.json
```

**Finestra de joc:** cliqueu una casella, escriviu `1…N`, **Undo** / **Clear cell** / **Reset**. Delete/Backspace buida la selecció.

### 4.5 `print_rules`

Genera el PDF del llibre de regles d’Enlairats a partir del text encastat (català o anglès) i l’art de `2d_prints/graphics/`.

```bash
python3 -m skyscrapers print_rules
python3 -m skyscrapers print_rules --a4
python3 -m skyscrapers print_rules --card-size 8 --a4
python3 -m skyscrapers print_rules --lang en
python3 -m skyscrapers print_rules --lang en --a4
python3 -m skyscrapers print_rules --output 2d_prints/rules/sample_instructions.pdf
```

| Opció | Per defecte | Significat |
| ----- | ----------- | ---------- |
| `--lang` | `ca` | `ca` o `en` |
| `--output` | depèn de `--lang` / `--a4` | Vegeu més avall |
| `--a4` | off | Imposa les cartes en fulls A4 (l’empaquetat s’adapta a `--card-size`); el dors és el logo |
| `--card-size` | `10` (o `9` amb `--a4`) | Costat de la carta quadrada (**cm**); amb `--a4` falla només si una sola carta no cap a l’A4 |

Fitxers de sortida per defecte:

| | Català | Anglès |
| - | ------ | ------ |
| Pàgines quadrades | `sample_instructions.pdf` | `sample_instructions_en.pdf` |
| Imposició A4 | `sample_instructions_a4.pdf` | `sample_instructions_en_a4.pdf` |

El contingut es dissenya a 10×10 cm i s’escala uniformement fins a `--card-size`. Amb `--a4`, les cartes s’empaqueten en tants fulls com calgui (orientació i graella òptimes); imprimiu en **dúplex, gir pel cantó llarg**, i retalleu les cartes de la mida demanada (per defecte **9×9 cm**).

### 4.6 `print_boards`

Genera un PDF A4 imprimible a casa amb cartes de tauler d’Enlairats (estil modernista): anvers del puzzle i dors amb la solució mirall per a impressió dúplex. Només s’accepten taulers **4×4**. Els noms de nivell de les cartes segueixen `--lang`.

```bash
python3 -m skyscrapers print_boards
python3 -m skyscrapers print_boards --lang en
python3 -m skyscrapers print_boards --input-dir ./sample_boards --output 2d_prints/boards/sample_boards.pdf
python3 -m skyscrapers print_boards --board-size 6 --difficulty easy --difficulty "Mestre artesà"
```

| Opció | Per defecte | Significat |
| ----- | ----------- | ---------- |
| `--input-dir` | `./sample_boards` | Carpeta de JSON de taulers |
| `--output` | `sample_boards.pdf` o `sample_boards_en.pdf` | Sota `2d_prints/boards/` |
| `--board-size` | `6` | Costat exterior de la carta (**cm**) |
| `--difficulty` | all | Filtre (repetible); claus o etiquetes CA/EN |
| `--lang` | `ca` | `ca` o `en` (noms de nivell impresos / “Solution”) |

| `difficulty` al JSON | Etiqueta (`--lang ca`) | Etiqueta (`--lang en`) |
| -------------------- | ---------------------- | ---------------------- |
| `easy` | Aprenent | Apprentice |
| `medium` | Oficial | Journeyman |
| `hard` | Mestre artesà | Master Craftsman |
| `expert` | Arquitecte | Architect |

### 4.7 JSON del tauler

Cada puzzle generat es desa com un fitxer JSON a `sample_boards/`, amb el nom de l’identificador del puzzle.

```text
sample_boards/<id>.json
```

```json
{
  "id": "57d4d1d3146b0ff6",
  "N": 4,
  "clues": {
    "top": [1, 2, 3, 0],
    "bottom": [3, 3, 1, 2],
    "left": [1, 2, 2, 2],
    "right": [0, 0, 0, 2]
  },
  "solution": [[4, 3, 2, 1], [1, 4, 3, 2], [3, 2, 1, 4], [2, 1, 4, 3]],
  "clue_count": 12,
  "difficulty_score": 50.0,
  "difficulty": "medium",
  "seed": 3930816346819978606
}
```

- `0` en un vector de pistes = no hi ha pista en aquell cantó.
- `id` = els primers 16 caràcters hexadecimals de SHA-256 sobre `N` + pistes en forma canònica.
- `difficulty` es deriva de `difficulty_score`.

### 4.8 Conservar taulers per dificultat

Conserva una mostra aleatòria de taulers per nivell de dificultat a `./sample_boards` i mou la resta a `sample_boards/to_delete/` (ignorat per git). Demana confirmació abans de moure res.

```bash
scripts/keep_boards.sh 10 15 10 5
```

---

## 5. Per a desenvolupadors

### 5.1 Estructura del paquet

```text
skyscrapers/
  __main__.py      # python -m skyscrapers
  cli.py           # argparse CLI
  display.py       # ASCII board rendering
  play.py          # Tkinter play UI
  boards_pdf.py    # printable board cards
  rules_pdf.py     # rules booklet PDF
  latin.py         # random Latin-square solutions
  visibility.py    # visible-count + clues-from-grid
  clues.py         # clue slots, counting, encoding
  solver.py        # backtracking; uniqueness
  generator.py     # fill → reduce clues → validate → rate
  rater.py         # technique-ladder difficulty
  serialize.py     # puzzle id + JSON write
```

### 5.2 Pipeline de generació

1. **Solution-first** — quadrat llatí aleatori de mida `N`.
2. **Full clues** — tots els `4N` comptadors de visibilitat del contorn.
3. **Target clue count** — tria `k` a `[lo, hi]` (per defecte `1…4N`).
4. **Removal** — elimina pistes mentre el puzzle es manté **únicament** solvable; s’atura a `k` quan és possible.
5. **Accept** si el nombre final de pistes és a `[lo, hi]`; si no, es torna a provar.
6. **Rate** amb l’escala de tècniques; escriu el JSON.

La unicitat és obligatòria (límit del solucionador = 2).

### 5.3 Decisions d’arquitectura

| Decisió | Motiu |
| ------- | ----- |
| Solution-first + eliminació de pistes | Solució real; la unicitat és més fàcil que generar a partir de pistes |
| Eliminació uniforme aleatòria de pistes | Sense biaix posicional |
| Comptatge més proper dins de l’interval | Exactament `k` no sempre és assolible |
| Solucionador i rater separats | Validesa vs duresa “humana” |
| Stdlib + NumPy | Graelles simples per a la v1 |
| Id hash a partir de `N` + pistes | Identitat jugable estable |
| Llavor per tauler | Individuals reproducibles; lots no deterministes per disseny |

### 5.4 Model de dificultat (`rater.py`)

Les tècniques sempre van de fàcil a difícil. Després de qualsevol progrés, el rater **reinicia des de `direct`**.

1. **`direct`** — fets immediats de les vores (pista `1` → col·loca `N`; pista `N` → línia `1…N`).
2. **`latin`** — singles nusos / amagats.
3. **`visibility`** — límits de l’edifici més alt.
4. **`line_enum`** — permuta les línies llatines restants davant les pistes dels extrems.
5. **`shallow_case`** — cas a profunditat 1 sobre 2–3 candidats.
6. **`deep_search`** — ramifica fins a la solució única.

```text
score = Σ (weight[technique] × count[technique])
      + 3.0 × deep_search_nodes
      + 8.0 × deep_search_max_depth
```

| Technique | Weight |
| --------- | ------ |
| `direct` | 1.0 |
| `latin` | 2.0 |
| `visibility` | 4.0 |
| `line_enum` | 8.0 |
| `shallow_case` | 20.0 |
| `deep_search` | 40.0 |

| Label | Score |
| ----- | ----- |
| easy | < 25 |
| medium | < 70 |
| hard | < 150 |
| expert | ≥ 150 |

Les coordenades a la traça de `rate` són `(row, col)` amb `(0,0)` a dalt a l’esquerra.

---

## 6. Llicència i atribució

- **Projecte** (codi, art, regles, taulers d’exemple, PDF, STL, fotos): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — vegeu [`LICENSE`](LICENSE).
- **Tipografies** (Cormorant Garamond, Cinzel): SIL Open Font License 1.1 — vegeu [`NOTICE`](NOTICE) i `2d_prints/graphics/fonts/`.

Els dissenys 3D (tauler, edificis, fitxes de pista i STL relacionats) són de [cpsola](https://github.com/cpsola). La caixa és un remix de [Magnetic Box (Parametric)](https://www.printables.com/model/643648-magnetic-box-parametric) (CC BY 4.0). L’art 2D, els materials de regles i el programari els ha creat [cpsola](https://github.com/cpsola) amb Cursor com a assistent de programació amb IA.

Si compartiu derivats no comercials, citeu **Enlairats** i enllaceu aquest repositori.
