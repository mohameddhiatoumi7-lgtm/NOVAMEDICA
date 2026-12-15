# NovaMedica – Plateforme d'aide à la gestion des données médicales

**NovaMedica** est une plateforme d'aide médicale basée sur l'IA. Elle automatise l'extraction des noms de médicaments et des posologies à partir d'images d'ordonnances (texte imprimé et manuscrit), recommande des traitements personnalisés et propose des alternatives thérapeutiques.

Ce projet a été réalisé dans le cadre du programme **Data Science** de l'**Esprit School of Engineering**, en collaboration avec la startup **Doxaria**, spécialisée dans le traitement de documents manuscrits par l'IA. Doxaria a fourni la base de données d'ordonnances utilisée pour l'entraînement et les tests.

## Objectifs

### Objectifs métier

- **BO1** : extraire les noms de médicaments et les posologies des ordonnances, grâce à un OCR affiné (TrOCR).
- **BO2** : recommander des traitements personnalisés à l'aide de GPT-2.
- **BO3** : suggérer des médicaments alternatifs par similarité sémantique (Sentence-BERT).

## Fonctionnalités

- **Détection d'objets** : localisation des boîtes de médicaments et des indicateurs de posologie sur une image (YOLOv8). Le modèle atteint un **mAP@50 de 0,694**.
- **Pipeline OCR** : extraction du texte des zones détectées avec un TrOCR affiné pour le texte imprimé et manuscrit. Le texte est corrigé par correspondance floue (fuzzy matching) avec un dictionnaire de médicaments.
- **Système de recommandation** :
  - recommandations contextuelles générées par GPT-2 affiné sur des jeux de données (symptômes, médicaments, régimes, précautions) ;
  - alternatives sémantiques par similarité cosinus sur les embeddings Sentence-BERT (`all-MiniLM-L6-v2`).
- **Interface web** : application React/Next.js pour déposer une ordonnance, consulter les résultats, obtenir des recommandations et gérer les prescriptions.
- **Base de données** : MongoDB pour les utilisateurs, les médicaments et les prescriptions.

## Technologies

| Composant | Technologie |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | FastAPI, Uvicorn |
| Détection d'objets | YOLOv8 (PyTorch) |
| OCR | TrOCR (Hugging Face Transformers) |
| NLP | GPT-2, Sentence-BERT (`all-MiniLM-L6-v2`) |
| Base de données | MongoDB |
| Annotation des données | Roboflow |

## Structure du dépôt

```
NovaMedica-main/
├── Doxaria-Project-data-preparation/   # Préparation des données et extraction
│   ├── extraction.ipynb
│   ├── personalized_treatments.ipynb
│   └── alternative_drug_recommendation_system_final_version.ipynb
├── Doxaria-Project-modeling/           # Entraînement et évaluation des modèles
│   ├── yolo8_detection_test_extraction.ipynb
│   ├── finetunnig_yolo8L.ipynb
│   ├── trocr_finetuning_for_extraction.ipynb
│   ├── fine-tuning-bo2-updated-final-4.ipynb
│   ├── recommandation-systeme-final.ipynb
│   └── model_detection_performance.ipynb
├── Doxaria-Project-deployment/
│   └── frontend/                       # Application Next.js
├── LICENSE                             # Apache License 2.0
└── README.md
```

## Installation et lancement de l'interface

Les notebooks s'exécutent dans Jupyter ou Google Colab. Le frontend se lance comme suit :

```bash
cd Doxaria-Project-deployment/frontend
npm install
npm run dev
```

L'interface est disponible sur http://localhost:3000.

Pages principales : connexion et inscription, tableau de bord, ordonnances, médicaments, recommandations, chat, analyse IA, pharmacies et profil.

## Résultats

- **Détection d'objets** : mAP@50 de **0,694** sur le jeu de test.
- **Système de recommandation** : identification des médicaments similaires par similarité cosinus sur des embeddings Sentence-BERT normalisés.
- **Stabilité** : bons résultats dans les tests. La précision peut encore progresser avec davantage de données d'entraînement et une optimisation de l'inférence.

## Perspectives

- Intégrer les modèles dans une application interactive prête pour la production.
- Tester la plateforme auprès de professionnels de santé pour valider son efficacité en conditions réelles.
- Enrichir et diversifier les jeux de données pour améliorer la généralisation.

## Équipe et partenaires

- Projet réalisé dans le cadre du programme Data Science, Esprit School of Engineering.
- Données d'ordonnances fournies par la startup Doxaria.

## Licence

Ce projet est distribué sous licence **Apache License 2.0**. Voir le fichier [LICENSE](LICENSE).

## Avertissement

NovaMedica est un prototype de recherche. Ses résultats ne remplacent pas l'avis d'un professionnel de santé.
