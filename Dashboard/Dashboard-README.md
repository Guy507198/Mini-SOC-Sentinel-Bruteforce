# Dashboard – Mini-SOC Sentinel  
Ce dossier regroupe les visuels et éléments utilisés pour la création du tableau de bord SOC basé sur Microsoft Sentinel.  
Le workbook présente plusieurs KPIs essentiels pour analyser les attaques SSH ciblant la VM Ubuntu du SOC.

---

## 1. Total SSH Failed (24h)
Affiche le nombre total de tentatives SSH échouées détectées dans les dernières 24 heures.

### KQL utilisé :
```
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed password"
| where TimeGenerated > ago(24h)
| summarize CountSSHFailed = count()
```

![Total SSH Failed](workbook-kpi-sshfailed.png)

---

## 2. Raw Logs – SSH Failed Attempts
Affiche un extrait brut des logs syslog contenant le terme “Failed”.

### KQL utilisé :
```
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed"
| project TimeGenerated, SyslogMessage, Computer, Facility, SeverityLevel
| take 200
```

![Raw Logs Failed](workbook-rawlogs-sshfailed.png)

---

## 3. SSH Successful Connections

### KQL utilisé :
```
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Accepted password"
| summarize SuccessfulConnections = count()
```

![SSH Success](workbook-ssh-success.png)

---

## 4. SSH Brute Force Timeline  

### KQL utilisé :
```
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed password"
| summarize Attempts = count() by bin(TimeGenerated, 1m)
| order by TimeGenerated asc
```

![Timeline SSH Bruteforce](workbook-timeline-ssh-bruteforce.png)

---

## 5. Top SSH Attacker IPs

### KQL utilisé :
```
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where SyslogMessage contains "Failed password"
| extend AttackerIP = extract("from ([0-9.]+)", 1, SyslogMessage)
| summarize Count = count() by AttackerIP
| top 10 by Count desc
```

![Top SSH Attackers](workbook-top-ssh-attackers.png)

---

## Fichier du Workbook
- `workbook.json`

Importation : Sentinel → Workbooks → Import → Upload from file

---

## Résumé
Le tableau de bord permet de :
- Surveiller les tentatives SSH échouées et réussies  
- Identifier les IP sources des attaques  
- Visualiser les pics d’activité bruteforce  
- Consulter les logs bruts pour investigation  

Ce Dashboard constitue la vue centrale du Mini-SOC.
