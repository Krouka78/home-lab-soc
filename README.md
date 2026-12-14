# Home-Lab SOC

Laboratoire personnel de cybersécurité — environnement isolé sur VMware Workstation pour s'entraîner aux deux facettes d'un SOC : **attaquer** (red team) et **détecter** (blue team), sur des machines qui m'appartiennent.

Objectif : acquérir les compétences d'un analyste SOC niveau 1 (triage d'alertes, investigation, rédaction de rapports d'incident) en rejouant de vraies attaques et en observant leur détection.

## Architecture

Tout tourne sur un réseau NAT isolé (`192.168.2.0/24`), sans accès au réseau de production ni à Internet depuis les VM cibles.

```mermaid
graph TB
    subgraph HOST["💻 Poste hôte (VMware Workstation)"]
        direction TB
        subgraph NET["Réseau isolé NAT — 192.168.2.0/24"]
            ARTEX["🔴 ARTEX<br/>192.168.2.135<br/>Système de pentest<br/>autonome piloté par IA<br/>(console web :8787)"]
            CIBLE["🎯 Cible d'entraînement<br/>192.168.2.136<br/>DVWA (:80)<br/>OWASP Juice Shop (:3000)"]
            WIN11["🪟 Poste surveillé<br/>192.168.2.10<br/>Windows 11<br/>Agent Wazuh installé"]
            WAZUH["🔵 Wazuh SOC<br/>192.168.2.5<br/>SIEM — Manager +<br/>Indexer + Dashboard"]
        end
    end

    ARTEX -- "scan, bruteforce,<br/>exploitation" --> CIBLE
    ARTEX -- "scan, bruteforce RDP" --> WIN11
    WIN11 -- "logs (Security.evtx,<br/>Sysmon)" --> WAZUH
    CIBLE -. "logs applicatifs" .-> WAZUH

    style ARTEX fill:#5a1d1d,stroke:#e06c6c,color:#fff
    style CIBLE fill:#5a1d1d,stroke:#e06c6c,color:#fff
    style WIN11 fill:#1d3a5a,stroke:#6ca0e0,color:#fff
    style WAZUH fill:#1d3a5a,stroke:#6ca0e0,color:#fff
```

## Composants

| Machine | Rôle | Détail |
|---|---|---|
| **ARTEX** | Red team | Framework de pentest autonome (agents pilotés par un LLM) qui planifie et exécute de vraies attaques : scan de ports, bruteforce, exploitation web. Déployé en Docker (Go + PostgreSQL). |
| **Cible d'entraînement** | Surface d'attaque web | Deux applications volontairement vulnérables : **DVWA** et **OWASP Juice Shop**, pour que l'agent offensif ait de vraies failles web à trouver. |
| **Poste surveillé (Windows 11)** | Cible système | Poste avec le service RDP exposé et un **agent Wazuh** installé, qui remonte les journaux d'événements Windows. |
| **Wazuh** | Blue team / SIEM | Collecte et corrèle les journaux, déclenche des règles de détection (ex. bruteforce, échecs de connexion répétés) et sert de console d'investigation. |

## Méthode d'exercice

1. **Attaquer** — ARTEX reçoit un objectif (ex. « teste le service RDP exposé ») et mène seul la reconnaissance puis l'attaque.
2. **Détecter** — Wazuh corrèle les journaux générés sur la machine ciblée et déclenche une alerte.
3. **Analyser** — j'investigue l'alerte dans Wazuh : source, cible, technique utilisée, impact.
4. **Documenter** — je rédige un rapport d'incident complet (chronologie, preuves, classification MITRE ATT&CK, recommandations).

## Rapports d'incident

| Date | Incident | Détection | Rapport |
|---|---|---|---|
| 2026-11-30 | Bruteforce RDP sur le poste Windows 11 (24 tentatives, source ARTEX) | Wazuh — règle de corrélation « échecs de connexion multiples » (niveau 10) | [📄 Voir le rapport](reports/2026-11-30-bruteforce-rdp-wazuh-detection.pdf) |

D'autres rapports seront ajoutés au fil des exercices (phishing, scan réseau, exfiltration, persistance…).

## Compétences mises en pratique

- Lecture et triage des journaux Windows (événements 4624/4625/4688…)
- Utilisation d'un SIEM (Wazuh) : recherche, filtres, règles de corrélation
- Cartographie des attaques selon **MITRE ATT&CK** (ex. T1110 Brute Force, T1021 Remote Services)
- Distinction vrai positif / faux positif
- Rédaction de rapports d'incident à destination d'un lecteur non technique comme technique

## Avertissement

Ce laboratoire est **strictement personnel et isolé** : toutes les machines ciblées m'appartiennent, sur un réseau sans sortie vers Internet ni vers un système tiers. Aucune de ces techniques n'est destinée à être utilisée en dehors de ce cadre d'entraînement autorisé.

---

*Projet mené dans le cadre de ma préparation au métier d'analyste SOC (BTS SIO, option SISR).*
