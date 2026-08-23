# Détection de signes glaucomateux pour assistance au triage

Notebook complet et reproductible produit dans le cadre du mémoire IPSSI, réalisé au sein de la DSI du Groupe Théa.

Le dépôt contient le code source intégral de l'étude : pipeline de segmentation deux étages, application cross-dataset, évaluation rigoureuse et figures au format publication.

## Contexte

Le glaucome est une neuropathie optique chronique, première cause de cécité irréversible dans le monde. Son dépistage repose sur l'examen du fond d'œil, dont l'interprétation est chronophage et sujette à variabilité. Ce travail explore l'apport d'un modèle de vision par ordinateur comme outil d'**assistance au triage** : aider un opérateur non spécialiste à prioriser les examens à risque avant avis médical.

Le projet n'a pas vocation à remplacer un diagnostic médical, il vise à **enrichir le pool de triage** en signalant les fonds d'œil méritant une lecture spécialisée.

## Contenu du dépôt

| Fichier | Description |
| --- | --- |
| `mémoire.ipynb` | Notebook unique exécutable de bout en bout (43 cellules, 13 sections) |

## Approche

Le pipeline est organisé en deux étages, suivis d'une étape de classification du risque :

1. **Étage 1, localisateur du disque optique** : U-Net (encodeur ResNet-34) entraîné sur G1020 pour localiser la papille dans l'image entière.
2. **Étage 2, segmenteur fin** : U-Net (encodeur ResNet-34) appliqué sur des crops alignés sur le disque, produisant les masques de la cup et du disque optique.
3. **Indice vCDR** (vertical cup-to-disc ratio) : rapport du diamètre vertical de la cup sur celui du disque, calculé à partir des masques segmentés.
4. **Classification du risque** : trois conditions comparées :
   - **A** : image entière ;
   - **B** : crop du disque ;
   - **C** : crop du disque + vCDR (fusion tardive par régression logistique).

Cette architecture reproduit le raisonnement clinique : le vCDR est l'indicateur quantitatif utilisé par les ophtalmologistes, et la segmentation permet une explicabilité directe des décisions.

## Données

| Dataset | Usage | Contenu |
| --- | --- | --- |
| **G1020** (via Kaggle) | Entraînement segmentation | 1 020 fonds d'œil avec masques cup/disque, utilisés pour l'apprentissage des deux étages et la validation end-to-end du vCDR |
| **AIROGS** | Évaluation cross-dataset | Set équilibré (plafond 2 000 images par classe), images jamais vues pendant l'entraînement, pour tester la généralisation |

Le test AIROGS est touché une seule fois. Les images dont le disque n'est pas détecté de façon fiable sont exclues et comptées comme « ingradables ».

## Évaluation

- **Discrimination** : AUC avec intervalle de confiance à 95 % par bootstrap (2 000 rééchantillonnages) ;
- **Point de fonctionnement clinique** : sensibilité / spécificité / valeur prédictive positive (VPP) à sensibilités cibles (90, 95, 97, 99 %), seuil fixé sur la validation, à prévalence réaliste de 3 % ;
- **Explicabilité quantifiée** : part de saillance Grad-CAM contenue dans le disque optique, comparée entre conditions.

## Résultats clés

- Segmentation vCDR end-to-end fiable sur G1020 (MAE et corrélation rapportés, bruit d'annotation identifié et mesuré) ;
- Généralisation cross-dataset confirmée sur AIROGS ;
- Détection : **AUC ≈ 0,96** ;
- À sensibilité égale (usage triage), la condition **crop + vCDR est au moins aussi spécifique que l'image entière** ;
- Explicabilité : la saillance Grad-CAM est **environ 8 fois plus concentrée sur la papille** avec le crop qu'avec l'image entière.

### Lecture honnête

La fusion du vCDR n'améliore l'AUC qu'à la marge : le vCDR apporte une **explication interprétable**, pas un gain de performance décisif. La VPP faible à prévalence réelle est l'arithmétique du dépistage : l'outil **enrichit le pool de triage**, il ne diagnostique pas.

## Limites

- Assistance au triage, pas diagnostic autonome ;
- Fuite patient potentielle sur G1020 (à vérifier sur AIROGS) ;
- Transfert de seuil validation vers test (variance) ;
- Un seul dataset de test : une validation externe reste à faire (pistes : SMDG, ORIGA, ACRIMA).

## Reproducibilité

Le notebook s'exécute sur **Google Colab** (GPU recommandé) et suit une logique « entraîne si le checkpoint manque, sinon charge ». Les crops AIROGS sont mis en cache sur Google Drive : la première exécution dure environ 45 à 60 minutes, les suivantes 1 à 2 minutes.

Prérequis :

- Compte Google avec Google Drive monté ;
- Compte Kaggle (fichier `kaggle.json`) pour le téléchargement de G1020 et d'AIROGS ;
- Les artefacts sont écrits dans `MyDrive/datasets/glaucoma_seg` sur le Drive.

Les variables `FORCE_*` du bloc `CFG` (par exemple `FORCE_LOC`, `FORCE_FINE`, `FORCE_REGEN`) permettent de forcer le recalcul des modèles ou du cache.

## Structure du notebook

1. Setup et configuration
2. Données G1020 (images entières + masques)
3. Étage 1 : localisateur du disque
4. Étage 2 : segmenteur fin sur crops alignés
5. Validation end-to-end du vCDR sur G1020
6. AIROGS : données (set équilibré)
7. Génération des crops + garde-fou qualité (avec cache)
8. Trois conditions : image entière (A), crop disque (B), crop + vCDR (C)
9. Métriques sur le test : AUC (IC 95 %) + points de fonctionnement
10. Explicabilité quantifiée : saillance Grad-CAM dans le disque
11. Figures publication (PDF vectoriel + PNG 300 dpi)
12. Rapport d'aide au triage : analyse d'une image uploadée
13. Bilan pour le mémoire + expériences complémentaires (augmentation renforcée, vCDR nettoyé du bruit d'annotation, pistes de validation externe)

## Dépendances principales

Python 3, PyTorch, Torchvision, segmentation-models-pytorch, Albumentations, OpenCV, scikit-learn, NumPy, Pandas, Matplotlib, Kaggle CLI.

## Avertissement

Outil de recherche à visée d'**aide au triage**, non destiné au diagnostic médical. Les résultats ne remplacent en aucun cas l'avis d'un professionnel de santé.
