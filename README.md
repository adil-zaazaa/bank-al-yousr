
Bonjour à tous,

Je souhaite faire un point sur deux sujets nécessitant une coordination entre les équipes concernées :

**1. Google Business Profile – Vérification d'une agence**

La fiche Google Business Profile d'une de nos agences rencontre actuellement un blocage au niveau de la procédure de vérification.

Je propose d'étudier une alternative permettant de finaliser cette vérification, idéalement par e-mail, en remplacement de la vérification vidéo. Une autre possibilité serait d'envisager la création et la validation d'une fiche correspondant à une autre agence physique, puis de traiter séparément la fiche actuellement bloquée.

L'objectif est de régulariser la situation tout en préservant les fiches des agences déjà validées.

**2. Procédure de mise à jour du site web officiel**

Je souhaite également que nous définissions une procédure claire de gestion et de mise à jour du site officiel de Banque Al Yousr, en coordination avec l'agence digitale et le service SI.

Cette procédure devrait notamment préciser :
- Le circuit de transmission et de validation des demandes de modification.
- La répartition des responsabilités entre Marketing, agence digitale et SI.
- Les modalités de traitement et de suivi des demandes.
- Les délais de prise en charge et de mise en production.
- La validation des modifications avant leur mise en ligne.

L'objectif est de fluidifier les échanges, d'améliorer le suivi des interventions et de garantir une gestion efficace du site web.


---------------------------------------------------------
À partir de la « Synthèse stratégique des audits SEO & UX » présente dans mes sources, enrichis ou rédige la section dédiée aux recommandations techniques prioritaires à transmettre à l'agence web pour le site Drupal de Bank Al Yousr (alyousr.ma).
Contexte constaté : Les balises <title> et <h1> contiennent déjà le nom exact « Bank Al Yousr », mais plusieurs optimisations techniques d'indexation, d'architecture d'URL et de stabilité visuelle (Core Web Vitals) sont manquantes.
Éléments techniques à intégrer et structurer selon le ton et le format de mon document :
1. Correction de l'affichage de la homepage et du multilingue (SERP & commande site:) :
	• Balise Canonical (rel="canonical") : Implémenter la balise via le module Drupal Metatag sur la homepage pour éviter la duplication d'URL et imposer l'URL principale à Google.
	• Balises Hreflang (fr-MA, ar-MA, x-default) : Activer et configurer le module natif Content Translation pour cloisonner les versions francophone et arabophone dans les résultats de recherche.
	• Données structurées Schema.org : Intégrer le balisage JSON-LD WebSite et BankOrCreditUnion / Organization (via Schema.org Metatag) avec "name": "Bank Al Yousr" pour sécuriser l'affichage du nom de marque et des Sitelinks.
2. Normalisation des slugs et assainissement du Sitemap XML :
	• Purge des caractères encodés (type %C3%A9) : Configurer le module Drupal Pathauto (option Transliterate) afin de supprimer automatiquement les accents et caractères spéciaux dans les URL.
	• Redirections et régénération : Mettre en place des redirections 301 des anciennes URL encodées vers les URL normalisées, puis régénérer et soumettre le Sitemap XML propre.
3. Stabilisation visuelle et réduction du CLS (< 0,1) :
	• Images et médias : Appliquer systématiquement des Image Styles Drupal (attributs width et height) et utiliser aspect-ratio en CSS.
	• Blocs dynamiques et polices : Imposer une hauteur minimale (min-height) aux conteneurs asynchrones (carrousel, cookies, simulateurs) et optimiser le chargement des polices (font-display) via le thème ou le module AdvAgg.
4. Recette et suivi post-déploiement (Rôle Webmarketer) :
	• Contrôle du code source, vérification du score CLS sur PageSpeed Insights et demande de réindexation via l'outil Inspection d'URL de la Google Search Console.
Présente ces recommandations avec le même niveau de priorité, le même vocabulaire et la même mise en page (tableaux, puces ou niveaux d'urgence) que le reste de ma synthèse stratégique.
