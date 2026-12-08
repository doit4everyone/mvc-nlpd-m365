---
title: "Copilot Governance : Procédure de déploiement MVC nLPD"
description: "Procédure de gouvernance de Microsoft 365 Copilot pour PME suisses (Microsoft 365 Business Premium + Purview Suite) : plan de correction DSPM, DLP pour Copilot, audit des interactions. Conforme nLPD art. 8."
lang: fr
---
<style>
  header, footer { display: none !important; }
  .wrapper {
    max-width: 900px !important;
    margin: 0 auto !important;
    float: none !important;
    position: relative !important;
    padding: 40px 20px !important;
    font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
    font-size: 1.1em !important;
  }
  section {
    width: 100% !important;
    float: none !important;
    margin: 0 !important;
  }
  h1, h2 { text-align: center; }
  table { width: 100%; display: table; margin: 20px 0; }
</style>

<h1>Copilot Governance : Procédure de déploiement</h1>
<h2>MVC nLPD · Gouvernance IA · v1.0</h2>

> [← Retour au guide Copilot Governance](index.html) · [← Retour au bundle MVC nLPD](../index.html)

| Champ | Valeur |
|-------|--------|
| Licence | Microsoft 365 Business Premium + Suite Microsoft Purview pour Microsoft 365 Business Premium (module complémentaire) + Microsoft 365 Copilot |
| Tenant | `[tenant].onmicrosoft.com` : à remplacer |
| Client | `[Nom du client]` : à remplacer |
| Version | 1.0, décembre 2026 (libellés relevés dans le portail Purview entre le 21.11 et le 08.12.2026 ; tests T1 à T3 validés) |

> **ℹ️ INFO : état du document.** Les chemins et libellés des parties 1 à 6 ont été relevés dans le portail, et les tests T1 à T3 de la partie 5 ont été validés sur un tenant de test.

## Sommaire

- [Préface](#preface)
- [Partie 0 : Prérequis](#partie-0)
- [Partie 1 : Ouvrir le plan de correction Copilot](#partie-1)
- [Partie 2 : Bloquer les requêtes contenant des données sensibles](#partie-2)
- [Partie 3 : Tenir Copilot à l'écart des contenus étiquetés](#partie-3)
- [Partie 4 : Audit et conservation des interactions](#partie-4)
- [Partie 5 : Tests et validation](#partie-5)
- [Partie 6 : Revue périodique](#partie-6)
- [Checklist de remise client](#checklist)

---

## Préface {#preface}

> **ℹ️ INFO** : ce guide est un guide nLPD (nouvelle Loi fédérale sur la Protection des Données, Suisse, RS 235.1).

Ce guide encadre l'usage de Microsoft 365 Copilot dans une PME de 5 à 25 utilisateurs. Il vise le minimum utile : deux stratégies créées en quelques clics depuis le plan de correction proposé par Microsoft, puis activées après une période de simulation. Copilot répond à partir des contenus auxquels l'utilisateur a déjà accès : des permissions et des étiquettes correctes (guide Purview) restent la première protection.

| Mesure | Ce que ça apporte |
|--------|-------------------|
| **Requêtes sensibles bloquées** | Copilot refuse de traiter une requête qui contient un numéro AVS ou un IBAN `[nLPD art. 8]` |
| **Contenus étiquetés exclus** | Copilot n'utilise pas les documents et e-mails portant l'étiquette `2 - Confidentiel` `[nLPD art. 8]` |
| **Audit** | Les interactions Copilot sont tracées dans l'audit Purview `[nLPD art. 8]` |
| **Conservation 1 an** | Les requêtes et réponses Copilot sont conservées 1 an pour une enquête interne, puis supprimées `[nLPD art. 6 al. 4]` |
| **Revue périodique** | Contrôle régulier des correspondances et des alertes `[nLPD art. 24]` |

> **ℹ️ INFO : durée indicative.** 1 à 2 h de travail technique, plus 2 à 4 semaines de simulation avant l'activation. Prévoyez aussi un délai de prise en compte après l'activation : lors du test T1, la stratégie n'agissait pas 3 minutes après l'activation et bloquait environ 3 h 20 plus tard.

---

## Partie 0 : Prérequis {#partie-0}

### 0.1 Licences

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Vérifier que les licences couvrent les fonctions utilisées. |
| 1 | Base | Microsoft 365 Business Premium. |
| 2 | Complément Purview | Suite Microsoft Purview pour Microsoft 365 Business Premium. Selon la description du service Purview de Microsoft, la DLP qui empêche Copilot de traiter des fichiers et e-mails étiquetés relève de la Suite Purview, et non de Business Premium seul. |
| 3 | Licence Copilot | Microsoft 365 Copilot sur les utilisateurs concernés. Selon la même source, les journaux d'audit des interactions Copilot ne sont générés que si Copilot est licencié et utilisé. |
| 4 | Vérification | admin.microsoft.com → Utilisateurs → Utilisateurs actifs → l'utilisateur → Licences et applications. |

> **ℹ️ INFO : ce que couvre le complément.** La page Microsoft consacrée à la Suite Microsoft Purview pour Business Premium liste notamment la visibilité sur la posture de sécurité des données (DSPM), la DLP sur les applications, appareils et services cloud, des « contrôles par stratégie pour les expériences IA et les interactions Copilot », ainsi qu'Audit Premium et eDiscovery Premium. Les tests T1 à T3 de ce guide ont été réalisés sur un tenant de test équipé de Business Premium, de cette Suite et d'une licence Microsoft 365 Copilot. Source : [Microsoft, Suite Microsoft Purview pour Business Premium](https://www.microsoft.com/security/small-medium-business/microsoft-purview-suite-business-premium).

### 0.2 Rôles

| N° | Étape | Action |
|----|-------|--------|
| 1 | Compte | Les manipulations de ce guide ont été faites avec un compte administrateur général. |
| 2 | Moindre privilège | Le portail propose des groupes de rôles dédiés : Data Security AI Admins, Data Security AI Content Viewers, Data Security AI Viewers, DSPM Admins, DSPM Analysts, DSPM Investigators. |

> **ℹ️ INFO : rôle minimal.** Selon Microsoft, peuvent agir dans DSPM (étapes de démarrage, actions des cartes de recommandation) : le rôle Entra Administrateur de conformité, le rôle Entra Administrateur général et le groupe de rôles Purview « Compliance Administrator ». Le moins privilégié est ce groupe de rôles Purview, qui ne permet toutefois pas d'activer l'audit (voir le guide Purview, section 0.3). Les rôles en lecture seule (Security Reader, Data Security AI Viewer, Data Security Viewer) ne peuvent pas appliquer le plan. Source : [Microsoft Learn, autorisations DSPM](https://learn.microsoft.com/purview/data-security-posture-management-permissions).

### 0.3 Audit et étiquettes

| N° | Étape | Action |
|----|-------|--------|
| 1 | Audit | L'audit Purview doit être actif : voir le guide Purview, Partie 1. |
| 2 | Types d'informations sensibles | Le type personnalisé `AVS Suisse` du guide Purview (section 2.1) doit exister. |
| 3 | Étiquettes | L'étiquette `2 - Confidentiel` du guide Purview (section 2.2) doit exister et être publiée. |

---

## Partie 1 : Ouvrir le plan de correction Copilot {#partie-1}

> **ℹ️ INFO : nouveau DSPM.** Le portail annonce que « Gestion de la posture de sécurité des données pour l'IA (classique) » sera mis hors service le 30 septembre 2026, ses fonctions étant reprises dans le nouveau DSPM. Ce guide utilise le nouveau DSPM.

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Accéder aux stratégies proposées par Microsoft pour Copilot. `[nLPD art. 8]` |
| 1 | Navigation | purview.microsoft.com → **DSPM** (menu de gauche) → **Posture**. |
| 2 | Objectif | Section « Principaux objectifs pour protéger les données sensibles » → carte **Empêchez l'exposition de données dans les interactions Microsoft 365 Copilot et Microsoft Copilot** → **Afficher le plan de correction**. |
| 3 | Lecture | Le volet affiche à gauche les « Protections par défaut en place » et trois actions de correction. Le MVC en utilise deux : partie 2 et partie 3. |

> **ℹ️ INFO : hors périmètre MVC.** La troisième action, « Détectez les interactions à risque dans Microsoft 365 Copilot et d'autres applications d'IA », relève de la gestion des risques internes. Elle n'est pas nécessaire au minimum nLPD.

---

## Partie 2 : Bloquer les requêtes contenant des données sensibles {#partie-2}

### 2.1 Créer la stratégie depuis le plan

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Empêcher Copilot de traiter une requête qui contient un numéro AVS ou un IBAN. `[nLPD art. 8]` |
| 1 | Carte | Dans le plan de correction : carte **Appliquez une stratégie DLP existante pour protéger les données dans les interactions Microsoft 365 Copilot et Microsoft Copilot** → **Consulter les détails de la stratégie**. Nom proposé : `Default DLP policy - Protect sensitive M365 Copilot interactions`. |
| 2 | Types d'informations | « Types d'informations sensibles à détecter » → **Modifier** → recherchez et cochez `AVS Suisse`, **Swiss Social Security Number AHV** et **International Banking Account Number (IBAN)** → **Ajouter (3)**. |
| 3 | Utilisateurs (option) | Pour limiter la stratégie à certains comptes, par exemple le temps d'un test : « Utilisateurs et groupes concernés » → **Modifier** → cochez les comptes → **Ajouter**. Sinon, laissez « Aucun utilisateur n'est sélectionné » : la stratégie couvre alors tout le tenant (voir l'encadré ci-dessous). |
| 4 | Action | Section « Actions » : cochez **Empêcher le traitement des requêtes utilisateur**. |
| 5 | Appliquer | **Appliquer** → message « 1 action appliquée » → **OK**. |

> **ℹ️ INFO : « Aucun utilisateur n'est sélectionné ».** Selon Microsoft, la stratégie `Default DLP policy - Protect sensitive M365 Copilot interactions` inclut initialement tous les utilisateurs et groupes du tenant. Ne rien sélectionner revient donc à couvrir tout le monde. La même page précise que la liste de types d'informations proposée par défaut ne contient aucun type suisse : l'étape 2 est indispensable. Source : [Microsoft Learn, stratégie DLP par défaut pour Microsoft 365 Copilot](https://learn.microsoft.com/purview/dlp-microsoft365-copilot-location-default-policy).

> **⚠️ ATTENTION : la stratégie démarre en simulation.** Le volet indique « Cette stratégie sera on », mais la stratégie est créée en mode « Dans la simulation sans notifications » : rien n'est bloqué à ce stade. Après l'application, la carte indique d'ailleurs « Une stratégie DLP a été créée automatiquement en mode simulation ». L'activation se fait en 2.2.

### 2.2 Activer la stratégie après la simulation

Laissez la stratégie 2 à 4 semaines en simulation, comme les stratégies DLP du guide Purview, puis contrôlez les correspondances avant d'activer.

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Passer de la simulation au blocage réel. `[nLPD art. 8]` |
| 1 | Contrôle | purview.microsoft.com → Protection contre la perte de données → **Stratégies** → cliquez sur le nom de la stratégie → **Afficher la simulation**. Vérifiez que les correspondances sont légitimes. |
| 2 | Sélection | Dans la liste, cochez la stratégie (une seule ligne sélectionnée) → icône crayon **Modifier la stratégie**. |
| 3 | Assistant | **Suivant** sur les étapes Nom, Unités d'administration, Emplacements (« Microsoft 365 Copilot et Copilot Chat ») et Règles de DLP avancées. |
| 4 | Mode | « Mode de la stratégie » → **Activer immédiatement la stratégie** → **Suivant**. |
| 5 | Envoyer | « Vérifier et finaliser » → **Envoyer** → « Stratégie mise à jour » → **Terminé**. |
| 6 | Délai | Une modification peut prendre jusqu'à quatre heures pour être prise en compte dans Copilot. Sur le lab : non bloqué 3 minutes après l'activation, bloqué 3 h 20 plus tard. |

> **ℹ️ INFO : contenu de la règle.** À l'étape Règles de DLP avancées, la règle créée par le plan affiche : condition « Le contenu inclut ces types d'informations sensibles » (les trois choisis en 2.1), actions « Envoyer des alertes à l'administrateur » et « Restreindre le traitement des requêtes ».

---

## Partie 3 : Tenir Copilot à l'écart des contenus étiquetés {#partie-3}

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Empêcher Copilot d'utiliser les documents et e-mails étiquetés `2 - Confidentiel`. `[nLPD art. 8]` |
| 1 | Carte | Dans le plan de correction : carte **Protéger les données sensibles référencées dans Microsoft 365 Copilot et Microsoft Copilot** → **Consulter les détails de la stratégie**. Nom proposé : `DSPM for AI - Protect sensitive data from Copilot processing`. |
| 2 | Condition | « Conditions de détection » : cochez **Le contenu comprend l'une de ces étiquettes de confidentialité** → **Modifier** → cochez `2 - Confidentiel` → **Ajouter**. Laissez « E-mails externes » décoché. |
| 3 | Portée | « Utilisateurs et groupes concernés » : Tous les utilisateurs et groupes. Action affichée : « Restreindre l'accès de Copilot aux documents et e-mails étiquetés ». |
| 4 | Appliquer | **Appliquer**. Le volet indique « Cette stratégie sera créée en mode simulation ». |
| 5 | Résultat | La stratégie `DSPM for AI - Protect sensitive data from Copilot processing` apparaît dans Protection contre la perte de données → Stratégies, en mode « Test sans notifications ». Sa règle affiche la condition « Le contenu contient indifférent de ces étiquettes de confidentialité : `2 - Confidentiel` » et les actions « Envoyer des alertes à l'administrateur » et « Restreindre l'accès aux sources de connaissances ». |
| 6 | Portée réduite (option) | Pour tester d'abord sur un compte : crayon **Modifier la stratégie** → Emplacements → « Microsoft 365 Copilot et Copilot Chat » → **Modifier** → **utilisateurs et groupes spécifiques** → Inclure → **Inclure utilisateur(s)** → choisissez le compte → **OK**. |
| 7 | Activation | Après la simulation, activez la stratégie comme en 2.2 : Mode de la stratégie → **Activer immédiatement la stratégie** → **Envoyer**. |

> **✅ CONSEIL : résultat attendu (test T2).** Avec la stratégie active, une demande de résumé d'un document étiqueté est refusée. Dans Word : « La stratégie de votre organisation empêche Copilot d'accéder à ce fichier protégé. Essayez d'utiliser un autre fichier. », et Word affiche en haut du document un conseil de stratégie (en anglais lors du test : « This item conflicts with a policy in your organization. »). Dans Copilot Chat, avec le document joint : « Aucun des fichiers ou ressources que vous avez demandés n'est disponible en raison des stratégies de votre organisation. En savoir plus sur les restrictions d'accès » ; la carte du document reste affichée sous la réponse.

> **ℹ️ INFO : limites connues (documentation Microsoft).** Copilot n'utilise pas le contenu étiqueté dans sa réponse, mais l'élément peut encore apparaître dans les citations. Dans Word, Excel et PowerPoint, la stratégie est évaluée à l'ouverture du fichier : une étiquette appliquée en cours de session n'agit qu'à la réouverture. Pour la stratégie de la Partie 2 (types d'informations sensibles), les fichiers joints directement à une requête ne sont pas analysés, seul le texte saisi l'est. La stratégie de la Partie 3 agit, elle, sur l'étiquette : lors du test T2, un document étiqueté joint dans Copilot Chat a bien été refusé.

---

## Partie 4 : Audit et conservation des interactions {#partie-4}

### 4.1 Audit

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Pouvoir retrouver une interaction Copilot en cas d'incident ou de demande. `[nLPD art. 8]` |
| 1 | Navigation | purview.microsoft.com → **Audit** → **Rechercher**. |
| 2 | Filtre | « Types d'enregistrements » → tapez `Copilot` → cochez **CopilotInteraction**. Renseignez la période et, au besoin, l'utilisateur → **Rechercher**. |

> **ℹ️ INFO : ce que montre l'audit (relevé le 23.11.2026).** La recherche a pris environ 9 minutes. Chaque interaction apparaît avec l'activité « Interaction avec Copilot » ; le détail indique l'application (par exemple `Copilot.M365Copilot.Bizchat` pour Copilot Chat) et l'utilisateur, mais **ni le texte de la requête ni la réponse**, et pas de trace du blocage DLP. Pour savoir qu'une requête a été bloquée, consultez les alertes DLP (Partie 6).

### 4.2 Conservation : 1 an, puis suppression

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Garder les requêtes et réponses Copilot assez longtemps pour une enquête interne, puis les supprimer automatiquement. `[nLPD art. 6 al. 4]` `[nLPD art. 24]` |
| 1 | Navigation | purview.microsoft.com → Gestion du cycle de vie des données → Stratégies → **Stratégies de rétention** → « … » → **Nouvelle stratégie de rétention**. |
| 2 | Nom | Nom : `Retention-Copilot-1an` → Suivant. Unités administratives : laissez le répertoire complet → Suivant. |
| 3 | Type | Cochez **Statique** (Adaptative est présélectionné) → Suivant. |
| 4 | Emplacements | **Désactivez** « Boîtes aux lettres Exchange », « Sites SharePoint classiques et de communication », « Comptes OneDrive » et « Boîtes aux lettres et sites de groupe Microsoft 365 », activés par défaut. **Activez** uniquement **Expériences Microsoft Copilot** (« Expériences Copilot intégrées et personnalisées »), portée par défaut sur tous les utilisateurs. Laissez les autres emplacements désactivés → Suivant. |
| 5 | Durée | **Conserver des éléments pendant une période donnée** → liste « Conserver des éléments pendant une période donnée » : **Personnalisé** (la liste ne propose que 5, 7 et 10 ans) → `1` années, `0` mois, `0` jours. « Démarrer la période de rétention fondée sur » : **Lorsque les éléments ont été créés**. « À la fin de la période de rétention » : **Supprimer automatiquement les éléments** (présélectionné) → Suivant. |
| 6 | Terminer | La page « Examiner et finaliser » affiche « Expériences Microsoft Copilot (Tous Utilisateurs) » et « Conserver les éléments pour 1 ans en fonction de date de création / Supprimer les éléments à la fin de la période de rétention » → **Envoyer**. |
| 7 | Registre | Inscrivez la durée au registre des activités de traitement (Annexe H du guide Purview). `[nLPD art. 12]` |

> **⚠️ ATTENTION : suppression de l'existant.** Le portail avertit : « Les éléments actuellement antérieurs à 1 ans seront supprimés après l'activation de cette stratégie. » Les interactions Copilot de plus d'un an disparaissent donc dès l'application de la stratégie, qui peut prendre jusqu'à une semaine. Vérifiez avant l'envoi qu'aucune enquête en cours n'en a besoin, et que seul l'emplacement Copilot est activé : avec les emplacements activés par défaut, les e-mails et fichiers de plus d'un an seraient aussi supprimés.

> **ℹ️ INFO : pourquoi 1 an (choix MVC).** L'audit (4.1) montre qu'une interaction a eu lieu, jamais son contenu. Sans conservation, on ne peut pas savoir, lors d'un incident, ce qu'un collaborateur a demandé ni ce que Copilot a répondu. À l'inverse, une conservation longue garde des données personnelles sans nécessité (minimisation, art. 6 al. 4 nLPD). Un an couvre une enquête interne ; le client peut choisir une autre durée, à justifier au registre.

> **ℹ️ INFO : ce que dit Microsoft (documentation consultée le 08.12.2026).**
> - **Stockage :** les requêtes et réponses sont copiées dans un dossier masqué de la boîte aux lettres Exchange de l'utilisateur. Un élément supprimé passe dans le dossier `SubstrateHolds` (au moins 1 jour), puis est supprimé définitivement au passage suivant du traitement de rétention, en général sous 1 à 7 jours.
> - **Sans stratégie :** la documentation ne le dit pas explicitement. Elle indique que, dans la plupart des cas, les messages ne sont pas supprimés : ils restent, masqués, quand l'utilisateur ferme la conversation ou l'application. Sans stratégie, rien ne limite donc leur durée de conservation.
> - **Effacement par l'utilisateur :** chaque utilisateur peut supprimer tout son historique : myaccount.microsoft.com → **Paramètres & confidentialité** → onglet **Confidentialité** → « Options de données » → **Historique des activités de Copilot** → **Supprimer l'historique**. Le portail précise : « La suppression complète peut prendre un certain temps, mais votre historique sera effacé la prochaine fois que vous ouvrirez l'application. » La suppression vaut pour toutes les applications (Word, Outlook, Teams, Copilot Chat, etc.) et peut prendre du temps ; le contenu enregistré dans un fichier n'est pas supprimé. Il peut aussi supprimer une conversation dans Copilot Chat. Avec une stratégie de conservation, un élément supprimé reste conservé jusqu'au terme de la stratégie.
>
> Sources : [Microsoft Learn, rétention pour Copilot et les applications IA](https://learn.microsoft.com/purview/retention-policies-copilot) ; [Support Microsoft, supprimer l'historique d'activité Microsoft 365 Copilot](https://support.microsoft.com/office/delete-your-microsoft-365-copilot-activity-history-76de8afa-5eaf-43b0-bda8-0076d6e0390f).

---

## Partie 5 : Tests et validation {#partie-5}

| Test | Objet | Résultat attendu | État |
|------|-------|------------------|------|
| T1 | Requête Copilot Chat contenant `756.1234.5678.97` (numéro de test à clé valide) et un IBAN, puis `756.1234.5678.94` seul (clé fausse, seul `AVS Suisse` correspond), stratégie 2.1 activée | Copilot répond « Nous n'avons pas pu traiter entièrement cette demande en raison des stratégies de votre organisation. En savoir plus sur les restrictions d'accès » | ✅ Validé le 22.11.2026 |
| T2 | Demande de résumé d'un document étiqueté, stratégie partie 3 activée : dans Word (document fermé puis rouvert), puis dans Copilot Chat (document joint) | Refus dans les deux cas (messages en Partie 3) | ✅ Validé le 08.12.2026 |
| T3 | Recherche d'audit CopilotInteraction sur l'utilisateur de T1 | Interactions visibles, sans texte de requête | ✅ Validé le 23.11.2026 |

---

## Partie 6 : Revue périodique {#partie-6}

| N° | Étape | Action |
|----|-------|--------|
| C1 | Objectif | Vérifier que les protections Copilot restent actives et pertinentes. `[nLPD art. 24]` |
| 1 | Fréquence | Lors de la routine mensuelle du guide d'exploitation Purview (Partie 3). |
| 2 | Stratégies | purview.microsoft.com → Protection contre la perte de données → **Stratégies** : `Default DLP policy - Protect sensitive M365 Copilot interactions` et `DSPM for AI - Protect sensitive data from Copilot processing` sont en mode **Activé**, colonne « État de synchronisation de stratégie » : **Synchronisation terminée**. |
| 3 | Alertes | Protection contre la perte de données → **Alertes**. Les requêtes bloquées produisent des alertes « Correspondance de la stratégie DLP pour Microsoft 365 Copilot et Copilot Chat », gravité **Faible** ; plusieurs blocages rapprochés peuvent être regroupés dans une même alerte (lors du test T1, deux requêtes bloquées ont donné une alerte de deux événements). Cliquez sur une alerte → onglet **Détails** : nombre d'événements, stratégie concernée, emplacement « Microsoft 365 Copilot et Copilot Chat » et utilisateur. Le texte de la requête n'est pas affiché. `[nLPD art. 24]` |
| 4 | Lecture | Des alertes répétées pour un même utilisateur signalent un besoin à traiter (formation, autre outil, document mal étiqueté), pas forcément une faute. Une alerte récente peut afficher « Some investigation details aren't available yet » : les détails apparaissent plus tard. |
| 5 | Utilisateurs | Si les stratégies ont été limitées à certains comptes (Partie 3, étape 6), ajoutez-y les nouveaux utilisateurs Copilot. |

---

## Checklist de remise client {#checklist}

| N° | Contrôle | Fait |
|----|----------|------|
| 1 | Licences Purview Suite et Copilot confirmées pour `[Nom du client]` | |
| 2 | Audit actif, `AVS Suisse` créé, `2 - Confidentiel` publiée | |
| 3 | Stratégie de la partie 2 créée, simulation contrôlée, puis activée | |
| 4 | Stratégie de la partie 3 créée, simulation contrôlée, puis activée | |
| 5 | Stratégie `Retention-Copilot-1an` créée (emplacement « Expériences Microsoft Copilot » seul) et durée inscrite au registre | |
| 6 | Limites connues expliquées au client | |
| 7 | Revue planifiée | |

---

ℹ️ *Références, structuration et aide à la rédaction assistées par IA, avec validation humaine finale.*
