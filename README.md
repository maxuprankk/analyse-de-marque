# Brand analyzer

Donne à Claude l'adresse du compte Instagram d'une marque et l'adresse de son site : il les ouvre dans ton navigateur, relève les publications qui ont le mieux marché, puis analyse la stratégie de la marque (positionnement, persona visé, produits, logique de marque) et ce que tu peux en reprendre.

## Ce qu'il fait

- Il vérifie que le compte donné est celui que montre le site ; sinon, il te demande lequel analyser.
- Il ouvre le compte Instagram dans ton navigateur et lit jusqu'à 24 publications du haut de la grille (date, format, j'aime, commentaires, vues quand Instagram les affiche), puis les range par date.
- Il classe les publications lues et montre les 5 qui ont le plus de j'aime ; les concours sont mis à part.
- Il lit jusqu'à 5 pages du site (accueil, collection, produit mis en avant, « à propos »).
- Il en tire le positionnement, le persona visé, la façon dont les produits lui sont tournés, la logique de la stratégie de marque, et 3 à 5 éléments à reprendre, chacun avec ce qu'il a vu.

## Ce qu'il ne fait pas

- Il ne voit ni la portée, ni les enregistrements, ni les partages, ni les ventes : seule la marque les voit.
- Il ne lit pas tout l'historique du compte : 24 publications au plus, celles du haut de la grille (pas forcément les plus récentes).
- Il ne relève le nom de personne : ni de qui commente, ni de qui aime.
- Il ne like rien, ne suit personne, n'écrit à personne, ne se connecte pas à ta place.
- Sans navigateur piloté par Claude, il ne lit pas Instagram : il te dit comment l'installer.

## Ce qu'il te faut

- Google Chrome, avec l'extension **Claude in Chrome** (Chrome Web Store), sur un plan payant de Claude.
- Être connecté à Instagram dans ce navigateur : sans connexion, Instagram ne montre pas les publications d'un profil.
- À savoir : les conditions d'utilisation d'Instagram interdisent la collecte automatisée d'informations sans son accord. Le skill lit un seul compte, peu de publications, dans ta session et à ta demande ; c'est ton compte, donc ta décision.

## Installation dans Claude

1. Ouvrez **Customize > Skills**.
2. Cliquez sur **+**, puis **Create skill** et **Upload a skill**.
3. Importez le fichier ZIP.
4. Vérifiez que le skill est activé dans votre liste.

Le ZIP contient un seul dossier racine `analyse-de-marque/`, dont le nom correspond au champ `name` du fichier `SKILL.md`.

## S'en servir

Dans le panneau latéral de Claude, dans Chrome, écris par exemple : « Analyse cette marque : instagram.com/typologyparis et typology.com ».

Un vrai exemple, le 08/12/2026, avec `instagram.com/typologyparis` et `typology.com` : 12 publications lues (du 16/11 au 07/12/2026) et 5 pages du site. Les 5 publications qui avaient le plus de j'aime :

| Date | Format | J'aime | Commentaires |
|---|---|---|---|
| 04/12 | reel | 1 120 | 23 |
| 30/11 | reel | 678 | 54 |
| 16/11 | reel | 525 | 45 |
| 17/11 | publication | 484 | 18 |
| 01/12 | reel | 469 | 35 |

Puis l'analyse : positionnement, persona visé, produits, logique de marque et éléments à reprendre, chacun relié à ce qui a été vu.

## Licence et contact

Skill offert par [@maxime.and](https://www.instagram.com/maxime.and/), sous licence MIT (fichier `LICENSE`).
