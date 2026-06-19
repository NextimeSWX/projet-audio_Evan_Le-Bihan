# 🎙️ Projet Pipeline Voice-to-Voice Assistant

Ce projet implémente un assistant vocal intelligent complet fonctionnant selon un flux multimodal **"Voice-to-Voice"**. L'objectif est de transformer un signal audio d'entrée (la voix de l'utilisateur) en une réponse audio parlée (la voix de l'I.A.), en enchaînant trois modèles d'intelligence artificielle distincts.

---

## 🛠️ Architecture du Pipeline

Le projet est structuré sous forme de pipeline où la sortie de chaque modèle devient l'entrée du suivant :


```

[ Fichier Audio (input.mp3) ]
│
▼
1. Speech-to-Text (STT) ──> Modèle : Whisper-Tiny (OpenAI)
│
▼
[ Texte de la question ]
│
▼
2. Large Language Model ──> Modèle : Qwen2.5-3B-Instruct (Alibaba)
│
▼
[ Texte de la réponse ]
│
▼
3. Text-to-Speech (TTS) ──> Outil : gTTS (Google Text-to-Speech)
│
▼
[ Lecteur Audio Interactif (output.mp3) ]

```

### Détail des composants :
1. **Speech-to-Text (STT) :** Utilisation de **Whisper (version Tiny)** d'OpenAI pour analyser les fréquences sonores du fichier audio et transcrire fidèlement les paroles de l'utilisateur en texte.
2. **Large Language Model (LLM) :** Utilisation de **Qwen2.5-3B-Instruct**. Avec ses 3 milliards de paramètres, ce modèle offre une excellente culture générale et une grande précision en français pour formuler des réponses courtes et factuelles sans hallucination.
3. **Text-to-Speech (TTS) :** Utilisation du moteur **gTTS** de Google pour transformer la réponse textuelle en un fichier audio synthétisé avec une élocution et un accent français naturels.

---

## 📁 Structure du Dépôt

* `notebook.ipynb` : Le notebook Google Colab contenant le code source, les étapes d'installation et l'affichage du lecteur audio interactif.
* `README.md` : Documentation du projet (ce fichier).
* `requirements.txt` : Liste des dépendances Python requises pour exécuter le projet.

---

## 🚀 Installation et Utilisation

### Prérequis
Le projet est optimisé pour tourner sur **Google Colab** en profitant d'un accélérateur matériel graphique (**GPU T4**) pour garantir une exécution des modèles en quelques secondes.

### Dépendances requises
Les bibliothèques suivantes doivent être installées au début du notebook :
```bash
pip install transformers accelerate datasets gtts

```

### Mode d'emploi

1. Placez un fichier audio contenant votre question à la racine de l'espace de stockage Colab et nommez-le **`input.mp3`**.
2. Exécutez les cellules du notebook.
3. Le script affiche :
* La transcription textuelle de votre question (**INPUT**).
* La réponse textuelle générée par le LLM (**OUTPUT**).


4. Un lecteur audio interactif apparaît automatiquement sous la cellule pour écouter le fichier de réponse **`output.mp3`**.

---

## 💡 Concepts Clés Appris

* **Chaînage de modèles (Pipelines) :** Connecter des architectures d'I.A. hétérogènes (Audio ──> Texte ──> Audio).
* **Gestion des ressources (Quantification/Taille) :** Comprendre l'impact de la taille d'un LLM (passer de 0.5B à 3B) sur la pertinence des réponses et la suppression des hallucinations factuelles.
* **Ingénierie de Prompt (System Prompt) :** Configurer un comportement d'assistant vocal strict (concision, limitation du nombre de mots, contrainte de langue).