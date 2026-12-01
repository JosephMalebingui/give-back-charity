# Give Back Charity – Site vitrine WordPress

Exercice WordPress « Création d'un site vitrine » : site de l'association **Give Back Charity**, association loi 1901 créée en 2019 par l'artiste Dadju.

## Contenu du site

| Élément | Détail |
|---|---|
| **Pages** | Accueil, À propos, Nos activités, Actualités, Contact |
| **Menu** | « Menu principal » avec les 5 pages (en-tête + menu mobile) |
| **Articles** | « Une Rentrée de Prince à Saint-Denis » et « Concert Solidarité Congo » |
| **Formulaire** | WPForms : nom et prénom, e-mail, objet, message, bouton Envoyer |
| **Thème** | Astra, personnalisé en noir, rose (#EA375C) et blanc |
| **Extensions** | WPForms Lite, Yoast SEO, Elementor |
| **Défis bonus** | Carte Google Maps, site responsive, SEO, boutons réseaux sociaux |

## Structure du dépôt

```
public/   → fichiers du site WordPress (thème, extensions, médias)
sql/      → give-back-charity.sql : export de la base de données
```

## Installation en local

1. Créer un site WordPress vide (par exemple avec **Local**).
2. Remplacer le dossier `public` du nouveau site par celui de ce dépôt.
3. Copier `wp-config-sample.php` en `wp-config.php` et renseigner les accès à la base de données.
4. Importer `sql/give-back-charity.sql` dans la base (Local : *Database > Adminer* ou `wp db import`).
5. Si l'adresse du site est différente de `http://give-back-charity.local` :
   `wp search-replace 'http://give-back-charity.local' 'http://nouvelle-adresse'`
6. Dans *Réglages > Permaliens*, cliquer sur « Enregistrer ».

## Outils

- Local (nginx, PHP 8.2, MySQL 8.4)
- WordPress 7.1.5 (français)

## Crédits photos (Wikimedia Commons)

| Photo | Auteur | Licence |
|---|---|---|
| Amani Festival, Goma 2016 | MONUSCO Photos | CC BY-SA 2.0 |
| Portrait de Dadju | Likfa02 | CC0 |
| Dadju sur scène, août 2022 | Gzzz | CC BY-SA 4.0 |
| Femmes près de Goma | MONUSCO Photos | CC BY-SA 2.0 |
| Classe à Goma | USAID in Africa | Domaine public |
| Foule de concert | Shixart1985 | CC BY 2.0 |
| Écolière en classe | hdptcar | CC BY-SA 2.0 |
| Accor Arena, Paris | Vilacor | CC BY 4.0 |

Le logo et les bannières des pages ont été créés pour l'exercice.

---
Projet réalisé dans le cadre d'un exercice scolaire – rendu le 6 décembre 2026.
