# Higgs ML : prise en main

## Lancer dans VS Code
1. Dézippe, puis File > Open Folder > higgs_ml
2. Installe les extensions Python et Jupyter
3. Terminal (Python 3.11 conseillé) :

       python -m venv .venv
       source .venv/bin/activate        # Windows : .venv\Scripts\activate
       pip install -r requirements_vscode.txt

   Sur Mac, XGBoost demande aussi : brew install libomp
4. Ouvre StartingKit_HiggsML_Uncertainty_Challenge.ipynb, choisis le kernel .venv, exécute cellule par cellule.

Laisse USE_PUBLIC_DATASET = False : le notebook utilise alors l'échantillon de 1 000 événements.
Les chiffres obtenus dessus servent à comprendre le code, pas à juger les performances.

## Ton rôle (Feature Analysis)
- Début du notebook : distributions signal / fond, pair plots, effet du TES
- input_data/ : les données (labels, weights, variables PRI_ et DER_)
- ingestion_program/derived_quantities.py : calcul des variables DER_
- ingestion_program/systematics.py : TES, JES, etc. Les jets absents valent -25

## Le reste de la pipeline
- BDT : simple_stat_only_model/model.py (modèle par défaut du notebook, estimation de mu par comptage)
- Profile likelihood : simple_one_syst_model/statistical_analysis.py
  Pour l'essayer : MODEL_TYPE = "simple_one_syst"
  Pour inclure le TES, ajoute avant l'import : os.environ["MODEL_SYST_NAME"] = "tes"
- Réseau de neurones : test/test_model/neural_network_torch.py (demande en plus : pip install torch)
