Voici la **mise à jour complète de la synthèse de situation**, intégrant l'architecture prévisionnelle du site, les **espaces réservés pour les données manquantes**, ainsi que la conception d'un **Dashboard (Back-office) autonome** permettant au propriétaire de gérer lui-même ses photos, vidéos, avant/après et le reste du contenu.

---

# 📋 Synthèse de Situation Mise à Jour – Projet Site Web "Zamunda Shop"

## 1. Rappel du Contexte
- **Client :** Zamunda Mechac Doubogan (Mecho)
- **Prestataire :** Vous (Fofo)
- **Projet :** Site web professionnel pour **Zamunda Shop** (coiffure afro, tresses, locks, coupes, perruques, soins, service à domicile) au Togo.
- **Nom du salon :** Zamunda Shop
- **Téléphone / WhatsApp :** 96 33 53 49
- **Horaires :** 08h00 – 22h00, Mardi à Dimanche
- **Localisation :** `https://maps.app.goo.gl/yEvZTVbGFV8AifL5A`
- **Sites de référence choisis :**
  1. Dreads ET Crépus (`dreads-et-crepus.com`)
  2. Barber Home (`barber-home.fr`)
  3. ÅBIBÄ BRAIDS (`abibabraids.com`)
- **Budget :** Démarrage gratuit ; prévoir ~50 000 FCFA pour les frais techniques (domaine, hébergement).

---

## 2. Données Fournies vs Données Manquantes (Espaces Réservés)

Le site sera développé avec une **structure évolutive** : chaque élément non fourni par le client dispose d'un **emplacement réservé** dans l'interface, clairement identifié, et modifiable à tout moment via le dashboard.

| Élément | Statut | Emplacement réservé sur le site |
|---|---|---|
| Nom du salon | ✅ Fourni | En-tête, footer, page À propos |
| Téléphone / WhatsApp | ✅ Fourni | Bouton flottant, page Contact |
| Horaires & jours | ✅ Fourni | Footer, page Contact, Google Maps |
| Localisation (Maps) | ✅ Fourni (lien) | Carte intégrée, page Contact |
| Service à domicile | ✅ Confirmé (photos) | Section dédiée "À domicile" |
| Photos réalisations | ✅ Fournies (lot initial) | Galerie, catalogue |
| Photos du salon | ⚠️ Partielles | Section "Le Salon" – **espace réservé** |
| Grille tarifaire | ❌ Manquante | Chaque carte prestation – **champ "Tarif à définir"** |
| Durées des prestations | ❌ Manquantes | Fiches prestations – **champ "Durée"** |
| Liste exhaustive des prestations | ⚠️ Partielle (déduite des photos) | Catalogue – **catégories pré-créées modifiables** |
| URL Facebook / Instagram | ❌ Manquantes | Footer + section réseaux – **icônes en attente de lien** |
| URL TikTok (contenu coiffure) | ⚠️ Compte existe mais contenu non dédié | Section réseaux – **lien à activer plus tard** |
| Zone de déplacement à domicile | ❌ Manquante | Section "À domicile" – **champ "Zone couverte"** |
| Vente de perruques (oui/non) | ❌ Non confirmé | Page Boutique – **module activable/désactivable** |
| Avis clients | ❌ Manquants | Section Témoignages – **espace vide à alimenter** |
| Photos de l'équipe | ⚠️ Partielles (le gérant) | Page Équipe – **fiches membres pré-structurées** |
| Logo du salon | ❌ Manquant | En-tête – **emplacement logo (placeholder)** |
| Textes de présentation (histoire, valeurs) | ❌ Manquants | Page À propos – **zones de texte éditables** |

> 🎯 **Principe :** Aucun blocage. Le site est livré fonctionnel avec des **placeholders élégants** (ex. "Tarif sur demande", "Photo à venir") que le propriétaire remplit lui-même depuis son dashboard.

---

## 3. Arborescence du Site (Plan Validé)

```
🏠 Accueil
├── Hero : slogan, photo phare, bouton "Réserver sur WhatsApp"
├── Aperçu des services (4–6 cartes)
├── Galerie avant/après (aperçu)
├── Bandeau "Service à domicile"
└── Témoignages (espace réservé)

💈 Prestations (Catalogue)
├── Coupes hommes & enfants
├── Tresses & vanilles (cornrows, motifs)
├── Locks & microlocks
├── Perruques & tissages (module boutique)
└── Soins capillaires
   → Chaque fiche : photo, description, tarif, durée, bouton WhatsApp

🖼️ Galerie Avant / Après
├── Filtres par catégorie
└── Slider interactif avant/après

🏠 Service à Domicile
├── Explication du fonctionnement
├── Zone de déplacement (champ réservé)
└── Formulaire de demande à domicile

👥 Équipe (espace réservé)
└── Fiches membres (photo, rôle, spécialité)

⭐ Avis Clients (espace réservé)
└── Formulaire d'avis + affichage modéré

🛍️ Boutique (module activable)
└── Perruques, produits capillaires

📝 Blog / Conseils capillaires (SEO)
└── Articles éditables depuis le dashboard

📞 Contact
├── Google Maps intégré
├── Horaires, téléphone, WhatsApp
└── Formulaire de contact
```

---

## 4. Le Dashboard (Back-office) – Cœur du Dispositif

Un **tableau de bord d'administration simple, en français**, accessible par le propriétaire depuis son téléphone ou un ordinateur, avec identifiant sécurisé.

### 4.1 Fonctionnalités Clés

| Module | Fonction | Bénéfice pour le propriétaire |
|---|---|---|
| **📸 Galerie Avant/Après** | Ajouter une photo/vidéo, choisir la catégorie, associer un "avant" et un "après" | Met à jour son portfolio seul, sans développeur |
| **🎬 Vidéos** | Upload de vidéos courtes (coupes en cours, transformations) | Alimente le site et le SEO |
| **💈 Prestations & Tarifs** | Créer/modifier une prestation, son prix, sa durée, sa photo | Gère sa grille tarifaire en temps réel |
| **🖼️ Photos du Salon** | Ajouter des photos d'ambiance, façade, intérieur | Montre un salon vivant et accueillant |
| **👥 Équipe** | Ajouter/modifier les membres (photo, rôle, bio) | Valorise l'équipe |
| **⭐ Avis Clients** | Valider, masquer ou supprimer un avis | Contrôle sa réputation |
| **🛍️ Boutique** | Activer/désactiver le module, ajouter des produits (perruques) | Vend en ligne si souhaité |
| **📝 Blog** | Rédiger des articles (conseils, tendances) | Améliore le référencement Google |
| **⚙️ Paramètres** | Modifier horaires, téléphone, WhatsApp, zone de déplacement, réseaux sociaux | Tout le site reste à jour sans intervention technique |
| **📊 Statistiques** | Voir les visites, clics WhatsApp, prestations populaires | Suit l'impact du site |

### 4.2 Ergonomie du Dashboard
- **Mobile-first** : le gérant gère tout depuis son smartphone.
- **Interface en français**, simple, avec icônes et boutons larges.
- **Glisser-déposer** pour réordonner les photos.
- **Aperçu en direct** avant publication.
- **Notifications** : "Nouvel avis client", "Nouvelle demande à domicile".
- **Sécurité** : mot de passe fort, connexion sécurisée, sauvegarde automatique.

### 4.3 Workflow "Avant/Après" (exemple concret)
1. Le propriétaire ouvre le dashboard → **Galerie** → **Ajouter une réalisation**.
2. Il upload **2 photos** : *Avant* et *Après* (ou une vidéo).
3. Il choisit la **catégorie** (ex. "Dégradé homme", "Tresses collées").
4. Il ajoute un **titre** et une **description courte** (optionnel).
5. Il clique **Publier** → la réalisation apparaît immédiatement dans la galerie du site avec le slider avant/après.

---

## 5. Contenu Pré-rempli & Espaces Réservés

Pour éviter toute page vide au lancement, le site sera livré avec :

- **Placeholders visuels élégants** pour les photos manquantes (ex. "Photo à venir – ajoutez depuis le dashboard").
- **Textes de base générés** à partir des informations connues (horaires, localisation, services déduits des photos), modifiables par le client.
- **Catégories de prestations pré-créées** (Coupes, Tresses, Locks, Perruques, Soins, Domicile) avec champs **Tarif** et **Durée** en attente.
- **Section Avis** avec message "Soyez le premier à laisser un avis".
- **Icônes réseaux sociaux** en attente de liens (Facebook, Instagram, TikTok).
- **Module Boutique** désactivé par défaut, activable en un clic si le client vend des perruques.

---

## 6. Plan d'Action Actualisé

### Étape 1 – Finalisation des données (côté client)
- [ ] Fournir la **grille tarifaire** et **durées**.
- [ ] Confirmer la **zone de déplacement** à domicile.
- [ ] Donner les **URL Facebook / Instagram**.
- [ ] Confirmer la vente de **perruques** (oui/non).
- [ ] Envoyer **logo** (ou le créer) et **photos complémentaires du salon**.
- [ ] Rédiger ou valider les **textes de présentation** (histoire du salon).

### Étape 2 – Conception (côté prestataire)
- [ ] Analyse détaillée des 3 sites de référence.
- [ ] Maquette de la page d'accueil + charte graphique (couleurs, typographie).
- [ ] Développement de l'arborescence complète avec placeholders.
- [ ] Conception du **dashboard d'administration** (modules listés ci-dessus).

### Étape 3 – Intégration & Lancement
- [ ] Réservation du nom de domaine (ex. `zamundashop.tg` / `.com`).
- [ ] Hébergement et configuration SEO de base (Google Business Profile, balises).
- [ ] Intégration des photos fournies + création des premiers sliders avant/après.
- [ ] Test du dashboard par le propriétaire (formation rapide).
- [ ] Mise en ligne et suivi des performances.

---

## 7. Résumé en une Phrase

> **Zamunda Shop** dispose désormais d'un plan complet : le site sera livré avec une structure professionnelle incluant des **espaces réservés pour toutes les données manquantes**, et surtout un **dashboard autonome** permettant au propriétaire d'ajouter lui-même ses photos, vidéos avant/après, tarifs et contenus à tout moment, sans dépendre d'un développeur.