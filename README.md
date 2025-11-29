# badminton-smash-landing-prediction
GNN-based badminton smash landing prediction from pose sequences. MediaPipe → pose normalization → CTR-GCN → left/center/right landing zone classification. Full pipeline + training code + reproducible demo.

🏸 Badminton Smash Landing Prediction

ST-GCN / CTR-GCN based pose-sequence classification

🎯 Projet n°2 – Programmation Probabiliste, Machine Learning, Théorie des jeux
EPF – Ingénierie & Santé (IA 101)
📌 Objectif du projet

L’objectif est de prédire la zone d’atterrissage d’un smash de badminton (gauche / centre / droite)
à partir d’une séquence temporelle de squelette (20–30 frames avant l’impact).

Pipeline complet :

Vidéo → extraction du squelette → preprocessing → CTR-GCN → prédiction

📁 Structure du dépôt
data/           # vidéos, skeletons, npy...
scripts/        # extraction & preprocessing
models/         # CTR-GCN, training
demo/           # notebook de démonstration
slides/         # présentation finale

🔧 Pipeline technique
1. Préparation vidéo

conversion en 60 fps

découpage en clips → left / centre / right

annotations stockées dans labels.csv

2. Extraction du squelette

MediaPipe Pose → (T, 33, 2)

interpolation + smoothing (Savitzky-Golay)

normalisation par le bassin

3. Modèle

Baseline: ST-GCN

Final: CTR-GCN (plus récent et plus performant)

Format entrée CTR-GCN :

(N, C, T, V, M)

📊 Résultats (placeholder)

À remplir après entraînement :

accuracy

F1-score

matrice de confusion

visualisation des prédictions

▶️ Demo

Un notebook simple permet de tester :

demo/demo_notebook.ipynb

📚 Références

ST-GCN (AAAI 2018)

CTR-GCN (ICCV 2021)

MediaPipe Holistic

Badminton predictive analysis (sports analytics)
