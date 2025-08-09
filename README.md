# Transformation d'une filière en départements - ATL (M2M)

Projet académique du Master SNIA (S2) - Module Ingénierie Dirigée par les Modèles (IDM).

##  Description
Ce projet met en œuvre une transformation **MMS2MMC** en **ATL** sous **Eclipse** pour convertir un modèle source "Filière" en un modèle cible "Département".

### Modèle Source
- **Établissement** : nom, adresse
- **Filière** : nom, spécialité, type (LF, LP, Master...)
- **Module** : nom, spécialité, semestre, département

### Modèle Cible
- **Département** : nom, établissement
- **Module** : nom, spécialité, filière, spécialité filière, semestre

## 🛠 Technologies utilisées
- Eclipse Modeling Framework (EMF)
- ATL (Atlas Transformation Language)
- Métamodèles au format `.ecore`
- Modèles `.xmi`

##  Structure du projet:
1_Metamodels/ # Métamodèles source et cible (.ecore, .genmodel)
2_SourceModels/ # Modèles source (.xmi)
3_ATL/ # Fichiers ATL (.atl)

## Objectif
Automatiser la transformation d'une description de filière vers une structure orientée départements à l'aide de règles ATL.

