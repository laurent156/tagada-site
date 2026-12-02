# Tagada — consignes pour les agents IA

Site vitrine statique de Tagada SRL (atelier polystyrène et Forex, Forest, Bruxelles), en ligne sur https://tagada.be (hébergement one.com). Le README décrit le projet ; ce fichier dit comment travailler dessus.

## Règles de travail

- **Chaque push sur `main` met le site en production** (workflow `deploy-onecom.yml`). Ne jamais commiter ni pousser sans l'accord explicite de l'équipe ; après un push, vérifier que le déploiement a réussi et contrôler le site en ligne.
- Répondre en français.
- Ne jamais demander, lire ni manipuler le mot de passe SFTP : les 4 secrets `ONECOM_SFTP_*` sont gérés directement dans GitHub par l'équipe.

## À ne jamais supprimer

- Sur le serveur (`webroots/www`) : le dossier `signature/` (signature e-mail de Tagada) et l'ancien site (`Tagada/`, `Photos/`, `onewebmedia/`). Le déploiement ne supprime jamais rien, garder ce comportement.
- Dans le DNS one.com : l'enregistrement TXT `google-site-verification` (Search Console) et les enregistrements MX (e-mail).
- Dans Google Analytics : le compte « gasparpalace », qui contient la propriété tagada.be.

## Structure du site

- HTML/CSS/JS pur, sans build. Français à la racine, anglais dans `en/`, néerlandais dans `nl/`. Toute modification de contenu se fait dans les 3 langues (sauf `realisations.html`, qui n'existe qu'en français).
- `scripts/build-deploy.py` sélectionne les fichiers envoyés en ligne : un nouveau fichier utilisé par le site doit y être pris en compte.
- Formulaire : `contact.php` (PHP `mail()` vers info@tagada.be) avec anti-spam (champ piège, champ `elapsed` ajouté par le script des pages d'accueil, contrôle d'origine). Si on modifie le script du formulaire, garder l'envoi de `elapsed`.
- Google Analytics (G-HF92ERQL9P) ne se charge qu'après consentement cookies.

## Pièges connus

- macOS ne distingue pas majuscules et minuscules dans les noms de fichiers, le serveur oui. Pour renommer `Logo-x.png` en `logo-x.png`, passer par un nom temporaire, sinon git garde l'ancien nom et l'image casse en ligne.
- one.com limite les requêtes rapides (erreur 429) : espacer les vérifications automatiques du site en ligne.
- En local, prévisualiser avec `python3 -m http.server` (pas de PHP local : le formulaire ne s'envoie pas en local).
