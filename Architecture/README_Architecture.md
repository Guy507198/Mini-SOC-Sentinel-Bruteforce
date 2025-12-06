# Architecture du Mini SOC – Azure Sentinel

Ce répertoire documente l’architecture complète du mini SOC déployé dans Azure.
Il présente les composants majeurs, l’ingestion des logs ainsi que les ressources créées.

---

## 1. Diagramme d’architecture général

Schéma illustrant tout le flux : machine Kali → attaque brute force → IP publique Azure → NSG → VM Ubuntu-SOC → DCR → Log Analytics Workspace → Microsoft Sentinel → Dashboard SOC.

![Architecture générale](architecture-diagram.png)

---

## 2. Ressources Azure du groupe RG-MiniSOC

Aperçu de toutes les ressources déployées : réseau virtuel, VM Ubuntu, disque, NSG, IP publique, workspace Log Analytics, data collection rule, workbook.

![Ressources Azure](azure-resources.png)

---

## 3. Déploiement du Log Analytics Workspace (LAW-MiniSOC)

Capture validant la création du workspace permettant d’ingérer les logs Syslog provenant de la VM Ubuntu-SOC.

![Déploiement du Workspace](Log Analytics Workspace Deployment.png)

---

## 4. Confirmation de création du groupe de ressources RG-MiniSOC

Vue montrant que le groupe de ressources du SOC est correctement créé.

![RG-MiniSOC créé](RG-MiniSOC-created.png)

---

## 5. Configuration réseau de la VM Ubuntu-SOC

Détails de l’interface réseau : IP privée, IP publique, sous-réseau, NSG associé, configuration NIC.

![Configuration réseau VM Ubuntu-SOC](vm-networking.png)

---

## Structure du dossier

```
Architecture/
   ├── architecture-diagram.png
   ├── azure-resources.png
   ├── Log Analytics Workspace Deployment.png
   ├── RG-MiniSOC-created.png
   ├── vm-networking.png
   └── README.md
```
