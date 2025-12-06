# Alert Rules – SSH Brute Force Detection

Ce répertoire contient la règle d’analyse Microsoft Sentinel permettant de détecter des attaques SSH Brute Force contre la machine **VM-Ubuntu-SOC**.

---

## 1. Règle d’analyse Sentinel  
Cette capture montre la règle active configurée dans Microsoft Sentinel :

![Alert Rule](alert-rule-ssh-bruteforce.png)

---

## 2. Template JSON de la règle  
Le fichier JSON ci-dessous contient la définition complète de la règle Sentinel (exportée depuis Azure) :

`ssh_bruteforce_detection_Sentinel_analytic_rule.json`

```json
<contenu_non_affiché_ici>
```

Pour afficher le contenu complet sur GitHub, ce fichier sera directement lisible.

---

## 3. Fonctionnement de la règle

La règle analyse les logs **Syslog** provenant de Ubuntu, en particulier :
- Facility = `auth`
- Message contenant `"Failed password"`
- Comptage du nombre d’échecs par adresse IP
- Déclenchement si un seuil (`threshold`) est dépassé

---

## 4. Exemple de requête KQL utilisée dans la règle

```kusto
let threshold = 5;
Syslog
| where HostName == "VM-Ubuntu-SOC"
| where Facility == "auth"
| where SyslogMessage contains "Failed password"
| summarize FailedCount = count(),
          FirstAttempt = min(TimeGenerated),
          LastAttempt = max(TimeGenerated)
          by IP = extract("from ([0-9.]+)", 1, SyslogMessage)
| where FailedCount >= threshold
```

---

## Structure des fichiers

```
Alert-Rules/
 ├── alert-rule-ssh-bruteforce.png
 └── ssh_bruteforce_detection_Sentinel_analytic_rule.json
```

---

## Auteur
Mini-SOC Sentinel – Projet SOC & Sécurité Cloud  
