\# Cahier des Charges – Site Web \& Dashboard "Zamunda Shop"



\*\*Version :\*\* 1.0  

\*\*Date :\*\* 22 décembre 2026  

\*\*Client :\*\* Zamunda Mechac Doubogan ("Zamunda Shop")  

\*\*Prestataire :\*\* LiliYagami  

\*\*Dépôt GitHub :\*\* `https://github.com/LiliYagami/ZamundaShop`  

\*\*URL de Production :\*\* `https://zamunda-shop.vercel.app`  



\---



\## 1. Contexte et Objectifs



\### 1.1 Présentation

\*\*Zamunda Shop\*\* est un salon de coiffure afro et moderne situé au Togo. Le projet consiste à créer une plateforme web complète comprenant :

1\. \*\*Un site vitrine public\*\* optimisé pour le référencement local (SEO) et la conversion (réservations WhatsApp et en ligne).

2\. \*\*Un tableau de bord d'administration (Back-office)\*\* permettant au propriétaire de gérer 100 % de son contenu sans compétence technique.



\### 1.2 Objectifs principaux

\- \*\*Visibilité :\*\* Excellent référencement naturel sur Google (SEO local : "coiffure afro Togo", "tresses", "locks", "barbier").

\- \*\*Crédibilité :\*\* Présenter un catalogue professionnel des réalisations (photos avant/après, vidéos).

\- \*\*Conversion :\*\* Faciliter la prise de contact et les réservations (WhatsApp en 1 clic, formulaire à domicile).

\- \*\*Autonomie :\*\* Donner au propriétaire les moyens d'ajouter ses propres photos, vidéos, tarifs et articles sans développeur.

\- \*\*Évolutivité :\*\* Prévoir des emplacements réservés pour les données non encore fournies.



\---



\## 2. Informations Générales (Validées)



| Champ | Valeur |

|---|---|

| \*\*Nom commercial\*\* | Zamunda Shop |

| \*\*Téléphone / WhatsApp\*\* | 96 33 53 49 (Format international : +228 96 33 53 49) |

| \*\*Horaires\*\* | 08h00 – 22h00 |

| \*\*Jours d'ouverture\*\* | Mardi à Dimanche (fermé le lundi) |

| \*\*Localisation\*\* | \[Google Maps](https://maps.app.goo.gl/yEvZTVbGFV8AifL5A) |

| \*\*Service à domicile\*\* | Oui (zone de déplacement à préciser) |

| \*\*Langue du site\*\* | Français (architecture prête pour l'anglais) |

| \*\*Sites de référence\*\* | Dreads ET Crépus, Barber Home, ÅBIBÄ BRAIDS |



\---



\## 3. Périmètre du Site Public (Front-office)



\### 3.1 Arborescence et Pages



| Page | URL | Contenu principal | Statut / Données |

|---|---|---|---|

| \*\*Accueil\*\* | `/` | Hero (slogan, photo phare, CTA WhatsApp), aperçu services, mini-galerie avant/après, bandeau domicile, avis | Pré-rempli + placeholders |

| \*\*Prestations\*\* | `/prestations` | Catalogue par catégories : Coupes, Tresses, Locks, Perruques, Soins, Domicile | Catégories pré-créées ; prix/durées à remplir via dashboard |

| \*\*Galerie Avant/Après\*\* | `/galerie` | Filtres par catégorie, slider interactif avant/après, lecteur vidéo | Médias fournis + ajout dynamique |

| \*\*Service à Domicile\*\* | `/domicile` | Explication, zone couverte, formulaire de demande | Zone couverte à définir |

| \*\*Équipe\*\* | `/equipe` | Fiches membres (photo, rôle, spécialités) | Placeholder + éditable dashboard |

| \*\*Avis Clients\*\* | `/avis` | Affichage des témoignages + formulaire de soumission | Placeholder + modération dashboard |

| \*\*Boutique\*\* (optionnel) | `/boutique` | Vente de perruques/produits | Module activable/désactivable |

| \*\*Blog / Conseils\*\* | `/blog` | Articles SEO (conseils capillaires, tendances) | Placeholder + éditeur dashboard |

| \*\*Contact\*\* | `/contact` | Carte Google Maps, horaires, téléphone, formulaire | Validé |

| \*\*Mentions légales\*\* | `/mentions-legales` | Politique de confidentialité, CGV simplifiées | À générer |



\### 3.2 Fonctionnalités transverses

\- Bouton \*\*WhatsApp flottant\*\* (lien `wa.me/22896335349` avec message pré-rempli).

\- \*\*SEO local :\*\* balises Metadata, OpenGraph, JSON-LD `LocalBusiness`, `sitemap.xml`, `robots.txt`.

\- \*\*Responsive mobile-first\*\* (majorité du trafic depuis smartphone).

\- \*\*Performances :\*\* images optimisées (`next/image`), chargement différé des vidéos, score Lighthouse > 90.

\- \*\*Accessibilité :\*\* contrastes, navigation clavier, attributs ARIA.



\---



\## 4. Dashboard d'Administration (Back-office)



Accessible sur `/admin` (protégé par authentification sécurisée), conçu \*\*mobile-first\*\* pour être utilisé depuis un smartphone par le gérant.



\### 4.1 Modules du Dashboard



| Module | Fonctionnalités détaillées | Priorité |

|---|---|---|

| \*\*Authentification\*\* | Connexion email/mot de passe (Auth.js), session persistante, déconnexion | P0 (Indispensable) |

| \*\*Tableau de bord\*\* | Vue d'ensemble : nombre de photos, prestations, avis en attente, clics WhatsApp | P1 |

| \*\*Prestations \& Tarifs\*\* | CRUD prestations : titre, catégorie, description, prix (FCFA), durée, photo, ordre | P0 |

| \*\*Galerie Avant/Après\*\* | Upload 2 images (Avant + Après) ou 1 vidéo, catégorie, titre, description, glisser-déposer | P0 |

| \*\*Vidéos\*\* | Upload courtes vidéos (coupes, transformations), catégorie, titre | P1 |

| \*\*Photos du Salon\*\* | Upload photos d'ambiance (façade, intérieur, équipement) | P1 |

| \*\*Équipe\*\* | CRUD membres : nom, rôle, bio, photo, spécialités | P2 |

| \*\*Avis Clients\*\* | Liste des avis soumis, modération (publier / masquer / supprimer), ajout manuel | P1 |

| \*\*Boutique\*\* | Activation/désactivation du module, CRUD produits (nom, prix, photo, description, stock) | P2 |

| \*\*Blog\*\* | Éditeur d'articles simple (titre, contenu, image, catégorie, brouillon/publié) | P2 |

| \*\*Paramètres généraux\*\* | Modifier horaires, téléphone, WhatsApp, zone de déplacement, réseaux sociaux, slogan | P0 |

| \*\*Statistiques\*\* | Compteur de visites, clics WhatsApp, prestations les plus consultées | P2 |



\### 4.2 Workflow d'ajout "Avant / Après"

1\. Connexion → \*\*Galerie\*\* → \*\*Ajouter une réalisation\*\*.

2\. Sélection de la catégorie (ex. "Dégradé homme").

3\. Upload de l'image \*Avant\* et de l'image \*Après\* (ou d'une vidéo).

4\. Ajout d'un titre court et d'une description optionnelle.

5\. Aperçu en direct → \*\*Publier\*\*.

6\. La réalisation est immédiatement visible sur `/galerie` avec son slider interactif.



\---



\## 5. Modèle de Données (Prisma / PostgreSQL)



La base de données sera hébergée sur \*\*Neon\*\* (PostgreSQL serverless) et modélisée via \*\*Prisma\*\*.



\### Entités principales

\- \*\*`Setting`\*\* : clé/valeur pour les paramètres globaux (horaires, téléphone, WhatsApp, zone domicile, liens sociaux, slogan, activation boutique).

\- \*\*`Service`\*\* : catégorie, nom, description, prix (optionnel → "Sur demande"), durée (optionnel), image, ordre, actif.

\- \*\*`GalleryItem`\*\* : type (`AVANT\_APRES`, `VIDEO`, `SALON`), catégorie, titre, description, `beforeUrl`, `afterUrl`, `videoUrl`, ordre, publié.

\- \*\*`TeamMember`\*\* : nom, rôle, bio, photoUrl, spécialités, ordre, actif.

\- \*\*`Review`\*\* : auteur, note (1-5), texte, statut (`PENDING`, `PUBLISHED`, `HIDDEN`), date.

\- \*\*`BlogPost`\*\* : titre, slug, extrait, contenu, imageUrl, statut (`DRAFT`, `PUBLISHED`), dates.

\- \*\*`Product`\*\* (boutique) : nom, description, prix, imageUrl, stock, actif.

\- \*\*`HomeRequest`\*\* : nom, téléphone, localisation, date souhaitée, message, statut (`NEW`, `CONTACTED`, `DONE`).

\- \*\*`AdminUser`\*\* : email, mot de passe hashé, rôle.



\---



\## 6. Gestion des Médias



\- \*\*Stockage :\*\* Vercel Blob (ou Cloudinary si les vidéos dépassent le quota gratuit).

\- \*\*Upload direct\*\* depuis le dashboard vers le stockage cloud.

\- \*\*Formats acceptés :\*\* JPG, PNG, WebP pour les images ; MP4 (H.264) pour les vidéos.

\- \*\*Optimisation :\*\* redimensionnement automatique + conversion WebP pour les images ; miniatures pour les vidéos.

\- \*\*Limites indicatives :\*\* images ≤ 5 Mo, vidéos ≤ 50 Mo (à ajuster selon la solution retenue).



\---



\## 7. Stack Technique



| Couche | Technologie | Rôle |

|---|---|---|

| \*\*Framework\*\* | Next.js 16.5.3 (App Router, TypeScript, Turbopack) | SSR/SSG, API Routes, SEO |

| \*\*Style\*\* | Tailwind CSS (+ shadcn/ui à ajouter) | UI rapide et cohérente |

| \*\*Base de données\*\* | PostgreSQL (Neon) + Prisma | Données structurées |

| \*\*Auth\*\* | Auth.js (NextAuth v5) | Protection `/admin` |

| \*\*Médias\*\* | Vercel Blob (ou Cloudinary) | Stockage cloud + CDN |

| \*\*Emails\*\* | Resend (optionnel) | Notifications avis / demandes domicile |

| \*\*Analytics\*\* | Vercel Analytics + Google Analytics 4 | Suivi trafic \& conversions |

| \*\*Déploiement\*\* | Vercel (Root Directory : `src`) | CI/CD, HTTPS, CDN |



\### Variables d'environnement à prévoir

\- `DATABASE\_URL` (Neon)

\- `AUTH\_SECRET`, `AUTH\_URL`

\- `BLOB\_READ\_WRITE\_TOKEN` (Vercel Blob)

\- `RESEND\_API\_KEY` (optionnel)

\- `NEXT\_PUBLIC\_WHATSAPP\_NUMBER=22896335349`

\- `NEXT\_PUBLIC\_MAPS\_URL=https://maps.app.goo.gl/yEvZTVbGFV8AifL5A`



\---



\## 8. Éléments en Attente Fournis par le Client (Placeholders)



Ces éléments ne bloquent pas le développement : chacun dispose d'un \*\*emplacement réservé\*\* dans l'interface et d'un champ éditable dans le dashboard.



| Élément manquant | Traitement provisoire sur le site |

|---|---|

| Grille tarifaire \& durées | Affichage "Tarif sur demande" / "Durée à préciser" |

| Photos complémentaires du salon | Placeholder élégant "Photo à venir" |

| Logo officiel | Texte stylisé "Zamunda Shop" en attendant |

| URL Facebook / Instagram | Icônes affichées, lien vers `#` en attendant |

| TikTok (contenu coiffure) | Lien activable plus tard depuis les paramètres |

| Zone de déplacement à domicile | Texte générique + champ "Zone couverte" éditable |

| Vente de perruques (oui/non) | Module boutique désactivé par défaut |

| Avis clients | Section vide "Soyez le premier à laisser un avis" |

| Textes de présentation (histoire) | Texte généré à partir des infos connues, éditable |

| Photos de l'équipe | Fiche du gérant pré-remplie, autres membres en placeholder |



\---



\## 9. Planning Prévisionnel \& Jalons



| Phase | Contenu | Statut |

|---|---|---|

| \*\*Phase 0 – Initialisation\*\* | Dépôt Git, squelette Next.js, docs, médias, déploiement Vercel | ✅ Terminé |

| \*\*Phase 1 – Design \& Modèle de données\*\* | Charte graphique, maquettes pages clés, schéma Prisma, setup Neon | 🔜 À démarrer |

| \*\*Phase 2 – Site public (statique/dynamique)\*\* | Pages Accueil, Prestations, Galerie, Domicile, Contact + SEO | ⏳ |

| \*\*Phase 3 – Dashboard Admin\*\* | Auth, CRUD Prestations, Galerie Avant/Après, Paramètres, upload Blob | ⏳ |

| \*\*Phase 4 – Modules complémentaires\*\* | Avis, Équipe, Blog, Boutique, Statistiques | ⏳ |

| \*\*Phase 5 – Tests \& Déploiement\*\* | Tests responsive, Lighthouse, déploiement Vercel, domaine | ⏳ |

| \*\*Phase 6 – Formation \& Recette\*\* | Prise en main du dashboard par le client, ajustements | ⏳ |



\---



\## 10. Livrables Attendus



1\. Code source complet versionné sur GitHub (`LiliYagami/ZamundaShop`).

2\. Site en production sur Vercel (URL personnalisée).

3\. Dashboard admin fonctionnel avec compte propriétaire.

4\. Documentation utilisateur simplifiée (guide PDF ou page Notion) pour le gérant.

5\. Fichier `README.md` à jour avec les instructions de déploiement.



\---



\## 11. Validation



\- \*\*Client :\*\* Zamunda Mechac Doubogan — \*Date \& signature (WhatsApp valant acceptation)\*

\- \*\*Prestataire :\*\* LiliYagami — \*22/12/2026\*

