# KQL Queries – Mini-SOC Sentinel

Ce dossier regroupe l’ensemble des requêtes **Kusto Query Language (KQL)** utilisées pour analyser les logs Syslog, détecter les attaques SSH par force brute, identifier les IP sources et alimenter le dashboard SOC dans Microsoft Sentinel.

Chaque section présente la requête et sa capture d'écran correspondante.

---

## 1. Total SSH Failed Attempts (Last 24h)

```kql
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed password"
| where TimeGenerated > ago(24h)
| summarize CountSSHFailed = count()
```

![failed_ssh_last24h](failed_ssh_last24h.kql.png)

---

## 2. Raw Syslog – Failed Events (Inspection des logs)

```kql
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed"
| project TimeGenerated, SyslogMessage, Computer, Facility, SeverityLevel
| take 200
```

![raw_logs_failed_ssh](raw_logs_failed_ssh.kql.png)

---

## 3. SSH Brute Force Timeline (1-minute buckets)

```kql
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed password"
| summarize Attempts = count() by bin(TimeGenerated, 1m)
| order by TimeGenerated asc
```

![ssh_bruteforce_timeline](ssh_bruteforce_timeline.kql.png)

---

## 4. Successful SSH Connections Count

```kql
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Accepted password"
| summarize SuccessfulConnections = count()
```

![ssh_successful_connections](ssh_successful_connections.kql.png)

---

## 5. Top Attacker IPs (Regex Extraction)

```kql
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed password"
| extend AttackerIP = extract("from ([0-9.]+)", 1, SyslogMessage)
| summarize Count = count() by AttackerIP
| top 10 by Count desc
```

![top_attacker_ips](top_attacker_ips.kql.png)

---

## Structure du dossier

```
KQL/
│── README.md
│── failed_ssh_last24h.kql.png
│── raw_logs_failed_ssh.kql.png
│── ssh_bruteforce_timeline.kql.png
│── ssh_successful_connections.kql.png
└── top_attacker_ips.kql.png
```

---

## Objectif

Ce dossier sert de référence technique pour :

- Les analyses dans **Microsoft Sentinel**  
- Le dashboard SOC  
- La documentation du Mini-SOC  
- Les revues techniques ou audits de sécurité  
