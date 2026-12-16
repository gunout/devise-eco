# devise-eco

> **Tableau de conversion provisoire ECO → monnaies mondiales**
> République française — Liberté · Égalité · Fraternité

[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![Statut](https://img.shields.io/badge/statut-provisoire-orange)](https://github.com/gunout/devise-eco)
[![ECO 2027](https://img.shields.io/badge/ECO-2027-0055A4)](https://github.com/gunout/devise-eco)
[![République française](https://img.shields.io/badge/R%C3%A9publique-Fran%C3%A7aise-000091)](https://www.gouvernement.fr/)
[![GitHub last commit](https://img.shields.io/github/last-commit/gunout/devise-eco)](https://github.com/gunout/devise-eco)
[![GitHub repo size](https://img.shields.io/github/repo-size/gunout/devise-eco)](https://github.com/gunout/devise-eco)
[![Made with ❤️](https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F-red)](https://github.com/gunout)

---

## 📋 Présentation

Ce dépôt contient une **page HTML autonome** de conversion provisoire de la future monnaie ouest-africaine **ECO** vers les principales monnaies mondiales.

> ⚠️ **Avertissement important** : l'ECO n'a pas encore été lancée. La CEDEAO a adopté un **régime de change flottant**, sans ancrage à l'euro ni au franc CFA. Ce tableau est une **référence provisoire basée sur la parité du franc CFA** (1 ECO ≈ 1 XOF ; 1 EUR = 655,957 XOF). Il ne s'agit **pas** d'un taux de change officiel de l'ECO. La valeur réelle dépendra du marché après le lancement.

---

## 🎨 Design

La page reprend l'identité visuelle officielle de la **République française** :

- Bandeau tricolore **bleu-blanc-rouge**
- Bloc **Marianne** et mention « République française »
- Devise **« Liberté · Égalité · Fraternité »**
- Couleurs officielles de l'État : bleu `#000091`, rouge `#E1000F`
- Typographie **Marianne** (police officielle de l'État)

---

## 🚀 Utilisation

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/gunout/devise-eco.git

    Ouvrez le fichier index.html dans votre navigateur.

    Utilisez la barre de recherche pour filtrer par nom de monnaie ou code ISO.

Aucune dépendance, aucun build : la page est 100 % autonome (HTML + CSS + JavaScript intégrés).
🌍 Couverture

Le tableau couvre plus de 150 monnaies et territoires (codes ISO 4217), avec :

    Les principales monnaies mondiales (EUR, USD, GBP, JPY, CNY, CHF, CAD, AUD, etc.)

    Les monnaies africaines (NGN, GHS, KES, MAD, DZD, ZAR, etc.)

    Les monnaies complétées par conversion croisée via les taux de la BCE, de la Réserve fédérale, de la Bundesbank, de la BAD, du FMI et de banques centrales nationales

    Les monnaies sans données disponibles (marquées « — »)

Sources des taux de change
Source	Utilisation
BCE (Banque centrale européenne)	Taux de référence euro, décembre 2026
Réserve fédérale américaine	Taux mensuels dollar, novembre 2026
Bundesbank	Taux de référence, juin-août 2026
Banque africaine de développement	Taux mensuels, avril-juin 2026
FMI	Taux de référence, décembre 2026
BMF Autriche	Taux de référence, novembre 2026
Banque nationale de Hongrie	Taux de référence, T1 2026
Banques centrales nationales	Arménie, Bahreïn, Biélorussie, Bangladesh, etc.
📐 Formule de conversion
text

1 ECO ≈ 1 XOF
1 EUR = 655,957 XOF

Si 1 EUR = X unité de devise cible :
    1 ECO ≈ X / 655,957

📁 Structure du dépôt
text

devise-eco/
├── index.html      # Page de conversion complète (HTML + CSS + JS)
└── README.md       # Ce fichier

🤝 Contribution

Les contributions sont les bienvenues pour :

    Ajouter des taux de change manquants (avec source vérifiable)

    Améliorer le design ou l'accessibilité

    Corriger des erreurs de conversion

    Ajouter des langues (anglais, etc.)

Merci de préciser la source de tout nouveau taux de change.
📄 Licence

Ce projet est distribué sous licence MIT. Voir le fichier LICENSE pour plus d'informations.
⚖️ Avertissement

Ce tableau est indicatif et provisoire. Il ne constitue pas un taux de change officiel de l'ECO, ni une recommandation financière. L'ECO n'a pas encore été lancée ; sa valeur réelle dépendra de l'offre et de la demande du marché après son lancement, dans le cadre de la fourchette de fluctuation fixée par les autorités monétaires de la CEDEAO.
<p align="center"> <strong>RÉPUBLIQUE FRANÇAISE</strong><br> <em>Liberté · Égalité · Fraternité</em> </p> ```
