# 🟡 CAN / CNA — Terminale STI2D SIN

**Lycée Baggio, Lille** · Conversion analogique ↔ numérique · Séquence cours + TP

> Comment un capteur devient-il un nombre ? Et comment un nombre redevient-il un son, une tension, un mouvement ?

---

## 🎯 Objectifs

À la fin de la séquence, je sais :

- décrire une **chaîne d'acquisition** : capteur → conditionnement → CAN → microcontrôleur → CNA → actionneur ;
- appliquer la **loi d'Ohm** pour calculer la tension fournie par un capteur (pont diviseur) ;
- expliquer l'**échantillonnage** ($F_e$) et la règle de **Shannon** : $F_e > 2 \times f_{max}$ ;
- calculer le **quantum** $q = PE / 2^N$ et le **code** numérique d'une tension ;
- lire un **spectre** simple : un signal = une somme de sinus (série de Fourier) ;
- donner des exemples réels : musique, capteurs, sport, détection militaire, glycémie (médical), maintenance industrielle.

---

## 📁 Contenu du dossier

| Fichier | Rôle |
|---|---|
| `Cours_CAN_CNA_STI2D_SIN.pptx` | Diaporama du cours (Fourier simplifié, applications, lexique de 24 mots-clés) |
| `TP_CAN_CNA_STI2D_SIN_ELEVE.docx` | Sujet du TP — commence par un **exercice corrigé** (capteur de lumière LDR) |
| `portail_can_cna.html` | Outil interactif commun aux 3 classes : signal, échantillonnage, bits, spectre, cas industriel |
| `TP_CAN_CNA.ipynb` | Notebook Python (Google Colab) commun aux 3 classes |

> 👩‍🏫 Le fichier `TP_CAN_CNA_STI2D_SIN_CORRIGE.docx` est réservé à l'enseignant : ne pas le diffuser aux élèves.

---

## 🚀 Démarrer

### 1. Le portail HTML
1. Ouvrir `portail_can_cna.html` dans **Chrome, Edge ou Firefox** (double-clic, aucune installation).
2. Choisir une source (guitare, batterie, sinus…) et cliquer sur ▶.
3. Faire varier **Fe** et le **nombre de bits** : écouter et regarder ce qui change.
4. Onglet **Cas industriel** : simuler une broche de machine CNC et observer le voyant vert / orange / rouge.

### 2. Le notebook Python
1. Ouvrir [Google Colab](https://colab.research.google.com) → *Fichier → Importer un notebook* → `TP_CAN_CNA.ipynb`.
2. Dans la **partie 0**, écrire :
   ```python
   CLASSE = "SIN"
   ```
3. Menu *Exécution → Tout exécuter*. Seules **vos** cellules s'exécutent ; les autres affichent « ⏭️ ignorée ».
4. Répondre uniquement aux questions ✍️ marquées **🟡**.

---

## 🧭 Votre parcours dans le notebook

| Partie | À faire |
|---|:-:|
| 0. Préparation (choisir sa classe) | ✅ |
| 1. Signal analogique | ✅ |
| 2. Échantillonnage | ✅ |
| 3. Repliement de spectre | ✅ |
| 4.1–4.2 Quantification | ✅ |
| 4.3–4.4 SNR, plage | — |
| 5. Reconstruction par le CNA | ✅ |
| 6. Dimensionner un convertisseur | — |
| 7.1–7.2 CNA R-2R interactif (boutons de bits) | ✅ |
| 7.3 Non-linéarité | — |
| 8.1 Exercice corrigé : broche CNC | ✅ |
| 8.2–8.3 Vibrations et voyant andon | ✅ |
| 8.4–8.6 Spectre, enveloppe, choix de chaîne | — |
| Bilan | ✅ |

---

## 📐 Formules à retenir

| Grandeur | Formule | Unité |
|---|---|---|
| Loi d'Ohm | $U = R \times I$ | V = Ω × A |
| Période d'échantillonnage | $T_e = 1 / F_e$ | s |
| Shannon | $F_e > 2 \times f_{max}$ | Hz |
| Quantum | $q = PE / 2^N$ | V |
| Code numérique | $code = V_e / q$ (arrondi) | sans unité |
| Fréquence de rotation | $f_r = \text{tr/min} / 60$ | Hz |

---

## 🗓️ Et après ?

Le **projet de Terminale** (à partir de janvier 2027) réutilise ces notions. Dans le TP, deux questions ouvertes vous préparent :
- donner un exemple d'application utilisant un **CAN** ou un **CNA** ;
- proposer un **schéma-bloc SysML** (bdd / ibd) pour réaliser cet exemple.

---

## 🔗 Ressources

- Carte **M5Stack Tab5** : [documentation](https://docs.m5stack.com/en/core/Tab5) · [schéma électrique (PDF)](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1132/Tab5_Schematics_PDF.pdf)
- CAN 10 bits **MCP3008** : [page produit Microchip](https://microchip.com/en-us/product/MCP3008)
- CAN 16 bits **ADS1115** : [datasheet TI](https://www.ti.com/product/ADS1115/datasheet)
- CNA audio **PCM5102A** : [datasheet TI](https://www.ti.com/product/PCM5102A/datasheet)
- Langage **SysML** : [spécification OMG](https://www.omg.org/spec/SysML/)
