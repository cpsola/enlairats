# Enlairats — Guia d’impressió 3D

Click [here](README.en.md) for the English version of this README.

Fitxers STL i notes d’impressió per a l’edició física d’**Enlairats**.

Totes les peces d’aquesta carpeta estan pensades per a **PLA**, **sense suports**, i (excepte els cargols Chicago) s’imprimeixen a escala **100%**.

## Continguts

1. [Fotos](#1-fotos)
2. [Joc complet — què cal imprimir](#2-joc-complet--què-cal-imprimir)
3. [Paràmetres d’impressió recomanats](#3-paràmetres-dimpressió-recomanats)
4. [Caixa (remix)](#4-caixa-remix)
5. [Cargols Chicago (llibre de regles)](#5-cargols-chicago-llibre-de-regles)
6. [Estructura de carpetes](#6-estructura-de-carpetes)
7. [Llicència](#7-llicència)

---

## 1. Fotos

Impressió acabada del joc físic (vegeu [`photos/`](photos/)):

<p align="center">
  <img src="photos/enlairats_all.jpg" alt="Conjunt complet d'Enlairats: caixa, tauler, cartes i regles" width="520">
</p>

<p align="center"><em>Conjunt complet — caixa, tauler, cartes de puzzle i llibre de regles</em></p>

<p align="center">
  <img src="photos/enlairats_box.jpg" alt="Caixa d'Enlairats amb tauler, edificis i fitxes de pista" width="520">
</p>

<p align="center"><em>Caixa amb tauler, edificis i fitxes de pista</em></p>

<p align="center">
  <img src="photos/enlairats_game.jpg" alt="Tauler d'Enlairats en joc amb edificis i fitxes de pista" width="520">
</p>

<p align="center"><em>Tauler en joc amb edificis i fitxes de pista</em></p>

---

## 2. Joc complet — què cal imprimir

| Element | Fitxer(s) | Qtat. | Notes |
| ------- | --------- | ----- | ----- |
| Tauler | [`stl/board/board.stl`](stl/board/board.stl) | 1 | Superfície de joc (4×4) |
| Masia Freixa | [`stl/buildings/Masia_Freixa.stl`](stl/buildings/Masia_Freixa.stl) | 4 | Alçada 1 — imprimiu quatre còpies |
| Casa Amatller | [`stl/buildings/Casa_Amatller.stl`](stl/buildings/Casa_Amatller.stl) | 4 | Alçada 2 — imprimiu quatre còpies |
| Torre Galatea | [`stl/buildings/Torre_Galatea.stl`](stl/buildings/Torre_Galatea.stl) | 4 | Alçada 3 — imprimiu quatre còpies |
| Sagrada Família | [`stl/buildings/Sagrada_Familia.stl`](stl/buildings/Sagrada_Familia.stl) | 4 | Alçada 4 — imprimiu quatre còpies |
| Fitxes de pista | [`stl/clues/Clues_all.stl`](stl/clues/Clues_all.stl) | 1 placa | Conjunt complet de pistes del contorn |
| Cos de la caixa | [`stl/box/box_body.stl`](stl/box/box_body.stl) | 1 | Remix — vegeu [§4 Caixa](#4-caixa-remix) |
| Tapa de la caixa | [`stl/box/box_lid.stl`](stl/box/box_lid.stl) | 1 | Remix — vegeu [§4 Caixa](#4-caixa-remix) |
| Logo de la caixa | [`stl/box/box_logo.stl`](stl/box/box_logo.stl) | 1 | Enganxeu-lo a la tapa |
| Cargol Chicago (enquadernació de regles) | [Model de MakerWorld](https://makerworld.com/es/models/1420755-chicago-screws) | 1 | Imprimiu a escala **65%** — vegeu [§5](#5-cargols-chicago-llibre-de-regles) |
| Imants (caixa) | — (ferreteria) | 8 | 6×3 mm, per al cos i la tapa |

[`Clues_nums_1234.stl`](stl/clues/Clues_nums_1234.stl) és disponible si preferiu imprimir les fitxes de pista en lots més petits. [`Clues_num_2.stl`](stl/clues/Clues_num_2.stl) és un **suplement** opcional: la pista “2” s’utilitza més sovint, així que pot ser útil tenir-ne de més.

---

## 3. Paràmetres d’impressió recomanats

| Peça | Alçada de capa | Farciment | Altres |
| ---- | -------------- | --------- | ------ |
| Edificis | 0,08 mm | 10% | Un color per edifici (un sol extrusor és suficient) |
| Fitxes de pista | 0,08 mm | 15% | Aspecte bicolor amb canvi de filament (vegeu [§3.1](#31-consells-de-color-una-sola-extrusora)) |
| Tauler | 0,4 mm | 15% | |
| Cos i tapa de la caixa | 0,4 mm | 10% | Calen 8 imants 6×3 mm |
| Logo de la caixa | 0,08 mm | 10% | Enganxeu-lo a la tapa després d’imprimir |
| Cargols Chicago | 0,16 mm | 15% | Escala **65%**, 4 parets — vegeu [§5](#5-cargols-chicago-llibre-de-regles) |

Tot el projecte: **PLA**, **sense suports**.

### 3.1 Consells de color (un sol extrusor)

- Imprimiu cada tipus d’**edifici** en un **color diferent** perquè les alçades es distingeixin fàcilment a la taula.
- Per a les **fitxes de pista**, comenceu amb un color i **canvieu el filament cap al final de la impressió** perquè les capes superiors (els números) siguin d’un color contrastat i destaquin.

---

## 4. Caixa (remix)

La caixa ([`box_body.stl`](stl/box/box_body.stl), [`box_lid.stl`](stl/box/box_lid.stl)) és un remix de:

[Magnetic Box (Parametric)](https://www.printables.com/model/643648-magnetic-box-parametric) de l’autor original a Printables.

Aquesta obra està sota llicència **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Cal atribuir el model original quan compartiu la caixa remesclada.

L’inserció del **logo** d’Enlairats ([`box_logo.stl`](stl/box/box_logo.stl)) és original d’aquest projecte; enganxeu-la a la tapa. Col·loqueu **8** imants (**6×3 mm**) al cos i a la tapa tal com està dissenyat.

---

## 5. Cargols Chicago (llibre de regles)

Per enquadernar les regles impreses en paper (vegeu [`2d_prints/`](../2d_prints/)), podeu imprimir cargols Chicago a partir de:

[Chicago screws a MakerWorld](https://makerworld.com/es/models/1420755-chicago-screws)

Paràmetres recomanats per a Enlairats: escala **65%**, alçada de capa **0,16 mm**, **4 parets**, farciment **15%**. Un conjunt de cargol és suficient per al llibre de regles.

---

## 6. Estructura de carpetes

```text
3d_prints/
├── README.md          # guia en català (per defecte)
├── README.en.md       # guia en anglès
├── photos/            # fotos de la impressió acabada
└── stl/
    ├── board/         # board.stl
    ├── buildings/     # one STL per building (print ×4 each)
    ├── clues/         # Clues_all + optional supplements
    └── box/           # body, lid, logo
```

---

## 7. Llicència

Si no s’indica el contrari més amunt, els fitxers d’aquesta carpeta segueixen la llicència del repositori: **CC BY-NC 4.0** (vegeu [`LICENSE`](../LICENSE) i [`NOTICE`](../NOTICE) a l’arrel). Només ús no comercial; cal atribució.

El **cos i la tapa** de la caixa remesclada, a més, exigeixen complir els termes **CC BY 4.0** del model original (citeu la [font de Printables](https://www.printables.com/model/643648-magnetic-box-parametric) enllaçada a la [§4](#4-caixa-remix)).
