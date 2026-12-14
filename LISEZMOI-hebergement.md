# Version iPhone (PWA) : hébergement gratuit

Le dossier `StrategyLabFR-<version>-pwa/` est prêt à déposer tel quel. Il contient environ 12 fichiers, dont `index.html` (~1 Mo).
Sur iPhone, l’installation exige une adresse **HTTPS**. Une fois installée, l’appli fonctionne **sans réseau**.

Rien n’a été publié. Aucun compte n’a été créé. Le choix revient à Allan.

## Options gratuites (vérifiées le 19 novembre 2026)

| Option | Compte | Coût | Mise en ligne | Remarques |
|---|---|---|---|---|
| **Cloudflare Pages** (recommandé) | compte Cloudflare gratuit, sans carte bancaire | 0 € ; bande passante et requêtes non comptées | glisser-déposer du dossier (Workers & Pages → Create application → Drag and drop) | adresse `<nom>.pages.dev` ; dépôt par glisser-déposer : 1 000 fichiers et 25 Mio par fichier au plus |
| **GitHub Pages** | le compte GitHub d’Allan (à créer) | 0 € **seulement si le dépôt est public** ; un dépôt privé exige GitHub Pro (payant) | dépôt public séparé ne contenant que ce dossier, Settings → Pages | adresse `<compte>.github.io/<dépôt>/` ; le dépôt du code peut rester privé |
| **Netlify** (Drop) | facultatif pour déposer, nécessaire pour garder le site | 0 € avec 300 crédits par mois, plafond strict (chaque mise en ligne coûte 15 crédits) | glisser-déposer sur app.netlify.com/drop | sans compte, le lien reste protégé par un mot de passe temporaire ; au-delà des crédits, le site est suspendu jusqu’au mois suivant |

Sources :
- developers.cloudflare.com/pages (pages *Direct Upload* et *Limits*) ;
- docs.github.com (*Creating a GitHub Pages site* et *GitHub’s plans*) ;
- docs.netlify.com (*Netlify Drop Quickstart* et *Credit-based pricing plans*) ;
- netlify.com/pricing.

**Confidentialité** : sur ces trois services, la page publiée est accessible à toute personne qui connaît l’adresse. Elle n’est pas annoncée et ne contient aucune donnée personnelle : les équipes et les sauvegardes restent dans l’iPhone.

## Installer sur l’iPhone
1. Ouvrir l’adresse HTTPS dans **Safari**.
2. Bouton Partager → **Sur l’écran d’accueil** → Ajouter.
3. Ouvrir l’appli une fois avec le réseau pour qu’elle se mette en cache. Ensuite, elle fonctionne en mode Avion.

## Mettre à jour
- Déposer le nouveau dossier au même endroit.
- Au lancement suivant avec réseau, l’appli télécharge la nouvelle version. Elle s’applique au lancement d’après.
- Les sauvegardes sont conservées : elles sont liées à l’adresse, qui ne doit donc **jamais changer**.

## Sauvegardes sur iPhone
iOS peut effacer les données d’un site peu utilisé. L’appli demande un stockage persistant, mais iOS peut le refuser.
- Faire régulièrement **« Sauvegarde complète »** : équipes, scénarios et réglages. Sur iPhone, la feuille de partage s’ouvre ; choisir « Enregistrer dans Fichiers ».
- Pour restaurer : **« Importer une sauvegarde »**. Ce bouton accepte aussi les anciens fichiers « Exporter ».
