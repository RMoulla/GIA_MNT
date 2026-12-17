# L’intelligence artificielle au service des développeurs

**Formation GIA à la MNT · Du 14 au 16 décembre 2026 · Redha Moulla**

[Ouvrir le support de cours (PDF)](GIA_Paris_14-16_decembre_2026.pdf)

## Travaux pratiques

| TP | Accès |
| --- | --- |
| Prompting | [Notebook](TP_Prompting.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_MNT/blob/main/TP_Prompting.ipynb) |
| RAG : correction | [Notebook](TP_RAG_Correction.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_MNT/blob/main/TP_RAG_Correction.ipynb) |
| Agent LLM : assistant e-commerce avec MCP | [Notebook](Copie_de_TP_Agent_LLM.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_MNT/blob/main/Copie_de_TP_Agent_LLM.ipynb) |
| Fine-tuning de Gemma 4 avec QLoRA | [Notebook](Gemma4_E2B_MASSIVE_FR_1000_QLoRA_T4.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_MNT/blob/main/Gemma4_E2B_MASSIVE_FR_1000_QLoRA_T4.ipynb) |
| Fusion de l’adaptateur et export GGUF pour Ollama | [Notebook](Fusion_Gemma4_MASSIVE_Colab.ipynb) · [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/GIA_MNT/blob/main/Fusion_Gemma4_MASSIVE_Colab.ipynb) |

## Démarrer

- **Prompting** : copiez les consignes dans votre assistant IA. Pour l’exercice 4, joignez [selogerdata.csv](selogerdata.csv).
- **RAG** : téléchargez le [PDF de la session](GIA_Paris_14-16_decembre_2026.pdf) et importez-le dans Colab sans le renommer.
- **Agent MCP** : importez [products.csv](products.csv) dans Colab. Le panier est simulé : aucun achat n’est effectué.
- **Gemma 4** : choisissez un GPU T4. Le premier notebook produit l’archive à importer dans le second. Le [script de prédiction](predict_gemma4_massive.py) permet de réutiliser l’adaptateur.

Pour les TP RAG et agent, utilisez deux sessions Colab distinctes et ajoutez votre propre clé `OPENAI_API_KEY` dans les secrets de Colab, jamais dans une cellule. Les appels API peuvent être facturés.

## Autres ressources

- [Skill : du besoin aux spécifications](SKILL_besoin-vers-specification.md)
- [Skill : conception d’interfaces](SKILL_frontend-design.md)
- [Workflow n8n : audit de user stories](Audit_User_Story.json)
- [Données de désabonnement client](customer_churn.csv)
