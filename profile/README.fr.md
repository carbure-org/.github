<p align="center">
  <img src="https://raw.githubusercontent.com/carbure-org/Carbure/main/portal/icon.png" width="96" alt="Carbure">
</p>

<h1 align="center">Carbure</h1>

<p align="center">
  <a href="https://github.com/carbure-org">English</a> · <strong>Français</strong>
</p>

<p align="center">
  <strong>Le budget du foyer en pilote automatique. Sur votre propre serveur.</strong><br>
  Des comptes qui se synchronisent seuls, des dépenses qui se classent seules, des budgets suivis<br>
  depuis le navigateur, l'iPhone ou Android. Gratuit, open source, et vos données ne quittent jamais la maison.
</p>

<p align="center">
  <strong>💸 Gratuit, sans abonnement · 🏠 100 % hébergé chez vous · 🙅 Ni agrégateur, ni cloud tiers</strong>
</p>

<p align="center">
  <a href="https://demo.carbure.org/"><img src="https://img.shields.io/badge/D%C3%A9mo_en_ligne-Essayer-EF4860?style=for-the-badge" alt="Essayer la démo en ligne"></a>
  <a href="https://apps.apple.com/fr/app/carbure/id6824057363"><img src="https://img.shields.io/badge/App_Store-iPhone_et_iPad-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Télécharger sur l'App Store (iPhone et iPad)"></a>
  <a href="https://play.google.com/store/apps/details?id=org.carbure.app"><img src="https://img.shields.io/badge/Google_Play-Android-01875F?style=for-the-badge&logo=googleplay&logoColor=white" alt="Disponible sur Google Play (Android)"></a>
</p>

<p align="center">
  <a href="https://github.com/carbure-org/Carbure/actions/workflows/ci.yml"><img src="https://github.com/carbure-org/Carbure/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/carbure-org/Carbure/releases"><img src="https://img.shields.io/github/v/release/carbure-org/Carbure" alt="Release"></a>
  <a href="https://hub.docker.com/r/ltoinel/carbure"><img src="https://img.shields.io/docker/pulls/ltoinel/carbure?logo=docker&logoColor=white" alt="Docker pulls"></a>
  <a href="https://github.com/carbure-org/Carbure/stargazers"><img src="https://img.shields.io/github/stars/carbure-org/Carbure?style=flat&logo=github" alt="GitHub stars"></a>
  <a href="https://carbure.org/"><img src="https://img.shields.io/badge/docs-carbure.org-EF4860" alt="Documentation"></a>
  <a href="https://github.com/carbure-org/Carbure/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="Licence MIT"></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=PUCd27oJkig"><img src="https://carbure.org/assets/teaser-youtube-play.jpg" alt="Voir le teaser de Carbure (1 min) sur YouTube" width="100%"></a>
</p>

## Pourquoi Carbure ?

Les applications de budget demandent le mot de passe de votre banque et envoient toute votre
vie financière dans leur cloud. **Carbure fait l'inverse.** Il tourne sur votre NAS ou un
petit serveur chez vous, parle directement à votre banque avec
[woob](https://woob.tech/) et garde chaque opération dans votre propre base. Pas de compte à
créer, pas d'abonnement, pas de publicité, personne pour lire par-dessus votre épaule.

- 🔄 **Zéro saisie** : vos opérations arrivent chaque jour, directement de votre banque.
- 🏷️ **Classées pour vous** : des règles simples (« CARREFOUR → Supermarché ») catégorisent
  chaque nouvelle ligne.
- 🎯 **Des budgets qui ont du sens** : budgets mensuels par catégorie, sous-catégories
  additionnées, et un flux du mois qui montre d'où vient l'argent et où il part.
- 📈 **Des tendances utiles** : 3, 6 ou 12 mois, comparés à l'an dernier, exportables.
- 🔔 **Des alertes dans la poche** : grosse dépense, budget presque atteint, règle surveillée.
- 👨‍👩‍👧 **Pensé pour le foyer** : plusieurs personnes sur les mêmes comptes, chacune avec sa
  langue et ses appareils.
- 🤖 **Interrogez votre IA** : « combien en restaurants cette année ? », par un serveur MCP
  intégré en lecture seule (Claude, ChatGPT, Cursor, Copilot, Gemini…).
- 🌗 **Accessible** (WCAG 2.2 AA), clair ou sombre, en six langues.

👉 **[Toutes les fonctionnalités, écran par écran](https://carbure.org/fonctionnalites/)** ·
**[Comparatif avec Firefly III, Actual Budget, Kresus…](https://carbure.org/comparatif/)**

## Démarrer en trois étapes

1. **Essayez** sans rien installer : [demo.carbure.org](https://demo.carbure.org/).
2. **Installez votre serveur** en quelques minutes avec Docker, sur un NAS Synology ou en
   application YunoHost : [guide d'installation](https://carbure.org/installation/).
3. **Emportez-le** : connectez les apps [iPhone](https://apps.apple.com/fr/app/carbure/id6824057363) et [Android](https://play.google.com/store/apps/details?id=org.carbure.app) à votre serveur.

## La famille Carbure

| Projet | Ce qu'il vous apporte |
|---|---|
| [**Carbure**](https://github.com/carbure-org/Carbure) | Le serveur : portail web, synchronisation bancaire, budgets, API REST et serveur MCP |
| [**Carbure pour iPhone et iPad**](https://github.com/carbure-org/Carbure-app-ios) | L'app iOS native, avec Face ID et notifications push |
| [**Carbure pour Android**](https://github.com/carbure-org/Carbure-app-android) | L'app Android native, avec biométrie et notifications push |
| [**Carbure-docs**](https://github.com/carbure-org/Carbure-docs) | La documentation et la spécification de référence, sur [carbure.org](https://carbure.org/) |
| [**carbure_ynh**](https://github.com/carbure-org/carbure_ynh) | L'installation en un clic sur un serveur YunoHost |
| [**Carbure ScamPrint**](https://github.com/carbure-org/Carbure-ScamPrint) | Un référentiel ouvert des libellés d'arnaques sur les relevés bancaires |

## Rejoindre la communauté

<p>
  <a href="https://discord.gg/QsxYw4Rx9D"><img src="https://img.shields.io/badge/Discord-Rejoindre%20le%20serveur-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Rejoindre le serveur Discord de Carbure"></a>
  <a href="https://www.youtube.com/@carbure-org"><img src="https://img.shields.io/badge/YouTube-Voir%20les%20vid%C3%A9os-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Voir les vidéos de Carbure sur YouTube"></a>
</p>

- 💬 Questions et entraide sur le [Discord](https://discord.gg/QsxYw4Rx9D), FAQ dans
  l'[assistance](https://carbure.org/assistance/).
- 🐛 Un bug ? Ouvrez une issue dans le dépôt concerné.
- 🛠️ Envie de contribuer ? Les pull requests sont les bienvenues : commencez par le
  [guide du développeur](https://carbure.org/developpement/).
- ⭐ Carbure vous plaît ? Une étoile sur [le dépôt principal](https://github.com/carbure-org/Carbure)
  aide d'autres foyers à le découvrir.
