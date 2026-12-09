# Atelier IA : la piscine

La prise en main des agents IA, en deux versions. La page d'accueil, `index.html`, fait choisir :

- **ChatGPT gratuit** (`chatgpt.html`) : dans le navigateur, sans rien installer. ChatGPT (outil principal), Gemini (images) et Gamma (présentations). Elle renvoie à `100-assistants.html` : 100 assistants par métier, chacun avec sa consigne à copier dans ChatGPT.
- **Claude Code** (`claude-code.html`) : sur l'ordinateur. Les agents s'installent comme skills (dossier `skills/` et les deux `Kit Agents Claude`). Elle renvoie à `100-assistants-claude.html` : les mêmes 100 assistants, à télécharger comme skills (un par un ou par famille de 10, zip fabriqué par la page).

Un bouton en haut de chaque version ramène au choix. La progression est gardée à part pour chaque version.

## Ce que contient la version ChatGPT gratuit

- **Commencer** : créer ses trois comptes gratuits (ChatGPT, Gemini, Gamma).
- **Créer un site** : une consigne prête à l'emploi, à ouvrir dans ChatGPT (par défaut) ou dans Gemini.
- **Assistants du jour 1** : d'abord la mémoire (texte pour les instructions personnalisées de ChatGPT, fabriqué par 8 questions), puis la veille, puis emails, guides de procédures, comptes rendus, posts LinkedIn, image (Gemini) et présentation (Gamma).
- **Assistants du jour 2** : dix assistants métiers (audit, marchés, chiffres, visite terrain, clients, synthèse, RH, demandes internes, achats et stocks, collecte d'indicateurs).
- **Quelle IA pour quoi ?** (bouton en haut) : le résumé de cinq outils (ChatGPT, Gemini, Claude, Veo 3.1 dans Google Flow, ElevenLabs) et le tableau complet à télécharger en Word, `Quelle IA pour quoi.docx`.
- **Aide** : les cas fréquents (limite de 3 fichiers par jour sur ChatGPT gratuit, crédits Gamma, ce qu'il ne faut jamais coller).

Chaque assistant se fait en 4 gestes : copier la consigne, ouvrir l'outil, coller puis Entrée, « Ça marche ».
La progression de chacun reste dans son navigateur, sur son ordinateur. Rien n'est envoyé.

## Mettre en ligne avec GitHub Pages (une fois)

1. Sur github.com : **New**, un nom court (par exemple `atelier-ia`), **Public**, **Create repository**.
2. **Add file**, **Upload files** : glissez `index.html`, `chatgpt.html`, `100-assistants.html`, `claude-code.html`, `100-assistants-claude.html`, `Quelle IA pour quoi.docx`, les deux fichiers `Kit Agents Claude, jour 1.zip` et `jour 2.zip`, et le dossier `skills` en entier (et ce README si vous voulez), puis **Commit changes**.
3. **Settings**, **Pages** : branche **main**, dossier **/ (root)**, **Save**. L'adresse s'affiche après une à deux minutes.

## Limites des versions gratuites (vérifiées le 6/12/2026)

- ChatGPT gratuit : 3 fichiers par jour ; images, analyse de données et Deep research limitées ; pas de création de GPT.
- Gemini gratuit : images avec Nano Banana 2 ; plus de Gems ; Deep Research parfois indisponible aux heures chargées.
- Gamma gratuit : 400 crédits à l'inscription, sans recharge ; badge « Made by Gamma » sur les exports PDF et PowerPoint.
- À tester sur place avec un vrai compte : l'aperçu des pages web dans Canvas (ChatGPT et Gemini).
