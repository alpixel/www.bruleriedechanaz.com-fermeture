# www.bruleriedechanaz.com — page de fermeture

Page statique affichée à la place de l'ancienne boutique PrestaShop de la Brûlerie de Chanaz
(demande de Joris Berenger, 04/12/2026) : le site est fermé, on commande sur terroircafe.fr.
Reste en ligne quelques mois, puis le site sera coupé (le domaine est conservé).

- `public/` : le site publié (`index.html`, logos, favicon). Chemins **absolus** : la même page est
  servie à toutes les anciennes adresses (`/nos-cafes/101-inde.html`…), des chemins relatifs y casseraient.
- `amplify.jsonc` : hébergement AWS Amplify, sans build. Règles qui renvoient toute ancienne URL vers la
  page (voir le fichier).

Les e-mails du domaine (Google Workspace, MX) ne dépendent pas de cet hébergement : ne pas toucher
aux enregistrements MX/TXT lors de la bascule DNS.
