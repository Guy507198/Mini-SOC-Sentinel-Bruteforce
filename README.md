# README – Mini-SOC-Sentinel
Supervision des attaques SSH et détection de brute-force avec Microsoft Sentinel

## 1. Présentation du projet
Ce projet met en place un Mini-SOC complet sur Azure permettant la collecte des logs Linux, la détection d’attaques SSH, la génération d’alertes Sentinel, et un dashboard SOC complet.

## 2. Architecture du Mini SOC
![Architecture](Architecture/architecture-diagram.png)

## 3. Déploiement
Toutes les étapes de déploiement (installation outils, attaques Kali, ingestion Syslog) se trouvent dans le dossier Deployment/.

## 4. Règle d’analyse Sentinel
![Alert Rule](Alert-Rules/alert-rule-ssh-bruteforce.png)

## 5. Requêtes KQL
Exemples :
![KQL Failed](KQL/failed_ssh_last24h.kql.png)
![KQL Raw Logs](KQL/raw_logs_failed_ssh.png)
![KQL Timeline](KQL/ssh_bruteforce_timeline.kql.png)
![KQL Success](KQL/ssh_successful_connections.kql.png)
![KQL Top IPs](KQL/top_attacker_ips.kql.png)

## 6. Dashboard SOC
![Dashboard KPI](Dashboard/workbook-kpi-sshfailed.png)
![Dashboard Raw](Dashboard/workbook-rawlogs-sshfailed.png)
![Dashboard Success](Dashboard/workbook-ssh-success.png)
![Dashboard Timeline](Dashboard/workbook-timeline-ssh-bruteforce.png)
![Dashboard Attackers](Dashboard/workbook-top-ssh-attackers.png)

## 7. Structure du projet
```
Mini-SOC-Sentinel
│
├── Architecture/
├── Deployment/
│   └── kali/
├── Alert-Rules/
├── Dashboard/
├── KQL/
└── README.md
```

## 8. Auteur
Guy Dorlant Moubaghou Mangui – ESAIP – Cloud & Cybersecurity – 2025
