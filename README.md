# Atelier agents IA : mettre la page en ligne

La page tient en un seul fichier, `index.html`. Les deux kits sont à côté, sous ces noms exacts :

- `Kit Agents Claude, jour 1.zip`
- `Kit Agents Claude, jour 2.zip`
- le dossier `skills`, avec un zip par agent (agent-01-emails.zip, etc.) et redaction-administrative.zip

Pour l'essayer sur ce PC : double-clic sur `index.html`.

## Mettre en ligne avec GitHub Pages (une fois)

1. Sur github.com, connectez-vous, puis bouton **New** (nouveau dépôt).
2. Donnez un nom court, par exemple `atelier-agents`. Choisissez **Public** (GitHub Pages gratuit l'exige). Cliquez sur **Create repository**.
3. Sur la page du dépôt : **uploading an existing file** (ou **Add file**, puis **Upload files**). Glissez `index.html`, les deux zips des kits et le dossier `skills` entier (le glisser tel quel garde son nom). Gardez leurs noms tels quels. Cliquez sur **Commit changes**.
4. Onglet **Settings** du dépôt, puis **Pages** dans la colonne de gauche.
5. Sous **Build and deployment** : Source **Deploy from a branch**, branche **main**, dossier **/ (root)**. Cliquez sur **Save**.
6. Attendez une à deux minutes et rechargez la page **Pages** : l'adresse s'affiche en haut, sous la forme `https://votre-compte.github.io/atelier-agents/`. C'est elle que vous donnez aux participants.

## Mettre à jour un kit

Dans le dépôt : **Add file**, **Upload files**, glissez le nouveau zip avec exactement le même nom, puis **Commit changes**. La page en ligne se met à jour en une à deux minutes.

## À savoir

- Le dépôt est public : n'y mettez que les kits vides, jamais un kit rempli, une mémoire, une clé ou un mot de passe.
- Thème clair uniquement. La page tient sur un seul écran, sans défilement : cinq carrés à l'accueil (Commencer, Créer un site, Agents du jour 1, Agents du jour 2, Aide), puis des carrés dans chaque thème. La touche Échap revient en arrière.
- Un clic sur un agent ouvre sa fiche avec trois phrases (Installer, Lancer, Régler). Un clic sur une phrase la copie : on la colle dans Claude, onglet Code, dossier du kit ouvert.
- « Créer un site » ouvre Claude ou ChatGPT dans un nouvel onglet, consigne écrite si le site le permet, et toujours copiée.
- La page n'envoie rien. Seule la police Lato vient de Google Fonts.

## Skills

Le bouton « Skills », en haut de la page, permet de créer sa mémoire d'entreprise en skill (8 questions ; le fichier ma-memoire-entreprise.zip est fabriqué dans le navigateur, rien n'est envoyé) et de télécharger le skill de rédaction administrative. La page montre aussi comment installer un skill dans l'application Claude (Claude Code : extraire le zip, glisser le dossier dans %USERPROFILE%\.claude\skills, nouvelle session) et pour l'onglet Code (dossier C:\Users\VOTRE-NOM\.claude\skills).

Chaque fiche d'agent télécharge son skill (dossier `skills`) et montre les gestes : l'ajouter dans Claude (Claude Code : extraire le zip, glisser le dossier dans %USERPROFILE%\.claude\skills, nouvelle session), puis l'essayer avec la phrase donnée. Les textes des skills sont dans `skills-source` (inutile de le mettre en ligne).
