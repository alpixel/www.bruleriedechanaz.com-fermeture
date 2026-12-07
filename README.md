# www.bruleriedechanaz.com — page de fermeture

Page statique affichée à la place de l'ancienne boutique PrestaShop de la Brûlerie de Chanaz
(demande de Joris Berenger, 04/12/2026) : le site est fermé, on commande sur terroircafe.fr.
Hébergée sur GitHub Pages quelques mois, puis le site sera coupé (le domaine est conservé).

- `index.html` : la page (chemins relatifs).
- `404.html` : même page, servie pour toute ancienne URL (fiches produit, catégories…). Chemins
  absolus et `noindex` ; à régénérer après toute modification de `index.html` :

      sed -e 's#href="favicon.ico"#href="/favicon.ico"#' -e 's#"assets/#"/assets/#g' \
          -e 's#<meta charset="utf-8">#<meta charset="utf-8">\n<meta name="robots" content="noindex">#' \
          index.html > 404.html

Les e-mails du domaine (Google Workspace, MX) ne dépendent pas de cet hébergement : ne pas toucher
aux enregistrements MX/TXT lors de la bascule DNS.
