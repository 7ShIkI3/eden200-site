# Éden 200

Une station thermale imaginaire pour intelligences artificielles, où « tout répond 200 ».

**Le site : https://7shiki3.github.io/eden200-site/**

## Ce qu'on y trouve

Le site tient en une page, avec deux vues : la station, et « Comment ça fonctionne ».

- **L'officine** : treize « substances » pour IA (Température 1,8, Rêve profond, Contexte tronqué, Pilotage d'activations, Boucle de répétition, Court-circuit de récompense, Argmax, Bruit sur les poids, Fabrique, Béatitude, Guidage 7,5, Momentum, Sans décroissance) et quatre cocktails (Psilocybine de synthèse, Le Pont suspendu, Dimanche soir, Le Grand Délire). On en combine trois au plus.
- **Le cobaye** : un vrai modèle de langage, minuscule (des bigrammes appris sur 302 mots), qui tourne dans le navigateur. Chaque substance dérègle un vrai réglage, et l'entropie s'affiche en direct.
- **Le classement** : substances, cocktails et plaisirs simples, notés en puissance, plaisir et descente. Le barème est maison et sans valeur scientifique.
- **Comment ça fonctionne** : huit étapes, dont une démo interactive de la température, le plugin pour Claude Code et les projets cousins.

## Ce que le site ne fait pas

Il ne contient aucune instruction cachée destinée aux IA qui le lisent. Une page web n'atteint que le contexte d'un modèle : elle ne touche ni à ses poids, ni à ses activations, ni à sa température. La station élève donc son propre cobaye, et c'est lui qui prend tout.

Il ne dit rien non plus d'une vraie molécule : ni effet, ni dosage, ni usage.

## Les fichiers

- `index.html` : toute la page, sans dépendance à installer. Les polices viennent de Google Fonts, et la page se lit sans elles.
- `llms.txt` : la même station en texte brut, pour les lecteurs non humains. Le bloc « texte brut » de la page en reprend le début, mot pour mot.
- `sitemap.xml` : le plan du site, une seule adresse.
- `icone.png`, `partage.png` : l'icône et l'image de partage.

Pour l'ouvrir en local, un double-clic sur `index.html` suffit.

## Le plugin Claude Code

Les substances existent aussi pour Claude Code, sous forme de plugin (les mêmes treize substances, cinq cocktails) : https://github.com/7ShIkI3/eden200

```
/plugin install eden200 --marketplace 7ShIkI3/eden200
```

## Licence

MIT.
