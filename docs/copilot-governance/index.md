---
title: "Guide MVC Copilot Governance (nLPD Suisse) | DoIt4Everyone"
description: "Guide MVC Copilot Governance pour PME suisses : plan de correction DSPM, DLP pour Microsoft 365 Copilot, audit et conservation des interactions. Conformité nLPD."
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

> [← Retour au bundle MVC nLPD](../)

<h1>Guide MVC : Copilot Governance</h1>
<h2>Plan de correction DSPM · DLP Copilot · Audit · Version 1.0</h2>

Ce guide encadre l'usage de Microsoft 365 Copilot dans une PME de 5 à 25 utilisateurs, dans le périmètre **Business Premium + Purview Suite + Microsoft 365 Copilot**. Il vise le minimum utile : deux stratégies créées depuis le plan de correction proposé par Microsoft, activées après une période de simulation, puis l'audit et la conservation des interactions. Il s'appuie sur l'étiquette `2 - Confidentiel` et le type d'informations `AVS Suisse` du [guide Purview](../purview/index.html).

---

## 📄 Document de ce guide

| Document | Destinataire | Objet |
|----------|-------------|-------|
| [Procédure de déploiement](procedure-deploiement.html) | Consultant / MSP | Mise en place en 1 à 2 heures, plus 2 à 4 semaines de simulation |

---

## 🧩 Mesures couvertes

| Mesure | Ce que ça apporte |
|--------|-------------------|
| Requêtes sensibles bloquées | Copilot refuse de traiter une requête qui contient un numéro AVS ou un IBAN |
| Contenus étiquetés exclus | Copilot n'utilise pas les documents et e-mails étiquetés `2 - Confidentiel`, dans Word comme dans Copilot Chat |
| Audit | Les interactions Copilot sont tracées (sans le texte des requêtes) |
| Conservation 1 an | Requêtes et réponses conservées 1 an pour une enquête interne, puis supprimées |
| Revue périodique | Contrôle des stratégies et des alertes DLP |

Tests T1 à T3 (blocage des requêtes, exclusion des contenus étiquetés, audit) validés sur un tenant de test.

---

## 🇨🇭 Conformité nLPD

| Article | Mesure |
|---------|--------|
| Art. 6 al. 4 | Conservation limitée à 1 an des interactions Copilot |
| Art. 8 | DLP sur les requêtes et les contenus étiquetés, audit des interactions |
| Art. 24 | Alertes DLP et audit qui facilitent la détection et la documentation d'un incident |

---

## 📥 Téléchargements

- [Version Word (.docx)]({{ '/downloads/docx/MVC-nLPD_04-Copilot-Governance_Procedure_v1.0.docx' | relative_url }})
- [Version PDF]({{ '/downloads/pdf/MVC-nLPD_04-Copilot-Governance_Procedure_v1.0.pdf' | relative_url }})

---

[← Retour au bundle MVC nLPD](../) · [🏠 Retour au portail principal](https://doit4everyone.github.io/)

---

ℹ️ *Références, structuration et aide à la rédaction assistées par IA, avec validation humaine finale.*
