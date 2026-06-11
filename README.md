# Projet 2 — Configurer et automatiser le déploiement d'un poste de travail Windows 11

> Projet réalisé dans le cadre de la formation **Technicien Informatique** (OpenClassrooms — RNCP niveau 5, code RNCP40357), novembre 2025.

## Contexte

Demande client : assembler un PC fixe pour un utilisateur professionnel travaillant sur **AutoCAD** (CAO/DAO 3D).

Contraintes :
- Budget ~1 800 € HT
- Format compact, design sobre (sans LED)
- Fluidité garantie sur AutoCAD (configuration recommandée par l'éditeur)
- Windows 11 comme système d'exploitation
- Préparation à un déploiement automatisé en environnement entreprise

## Objectifs techniques

1. Sélectionner et justifier le choix des composants matériels
2. Schématiser le montage et identifier les connectiques de la carte mère
3. Créer une image Windows 11 standardisée (master)
4. Mettre en place un déploiement automatisé via **MDT** et **WDS**
5. Livrer un poste client opérationnel, prêt à l'emploi

## Stack technique

| Catégorie | Outils |
|---|---|
| Système d'exploitation | Windows 11 Entreprise |
| Déploiement automatisé | MDT (Microsoft Deployment Toolkit), WDS (Windows Deployment Services) |
| Virtualisation (laboratoire) | Oracle VirtualBox |
| Personnalisation poste | Sysprep, applications métier (AnyDesk, Thunderbird, KeePass, Chrome, VLC, Google Workspace) |
| Documentation | PDF, captures d'écran annotées |

## Configuration matérielle retenue

| Composant | Modèle | Tarif HT | Justification |
|---|---|---|---|
| **Boîtier** | be quiet! Pure Base 501 (noir) | 80,79 € | Format compact, design sobre sans LED, bon volume interne |
| **Processeur** | AMD Ryzen 7 9700X | 295,96 € | 8 cœurs / 16 threads, Zen 5, fréquence turbo 5,5 GHz, TDP 65 W efficient |
| **Carte mère** | Asus TUF GAMING B850-PLUS WIFI | 224,96 € | Socket AM5, DDR5, PCIe 5.0, Wi-Fi 7, format ATX |
| **Refroidissement CPU** | be quiet! Dark Rock 5 | 66,63 € | 210 W TDP de marge, silencieux, compatible AM5, hauteur OK boîtier |
| **Carte graphique** | Asus Radeon RX 7600 DUAL OC | 266,63 € | 8 Go GDDR6, DirectX 12 Ultimate, bonnes perfs pour CAO 3D |
| **Mémoire vive** | G.Skill Flare X5 — 2×16 Go DDR5 6000 CL30 | 340,76 € | 32 Go (reco AutoCAD), profil optimisé Ryzen AM5 |
| **Stockage SSD** | Samsung SSD 990 EVO Plus — 1 To NVMe PCIe 4.0 | 75,96 € | Réactivité système, lecture jusqu'à 5 000 Mo/s |
| **Stockage HDD** | Seagate BarraCuda — 2 To, 7 200 tr/min | 66,63 € | Grande capacité pour fichiers projet |
| **Alimentation** | Corsair RM750e (2025) — 750 W | 99,96 € | Certif 80+ Gold, full modulaire, marge évolutivité |
| **Total HT** | | **1 437,49 €** | Sous le budget de 1 800 € HT |

## Livrables

- 📄 [Schéma de carte mère annotée](docs/02-schema-carte-mere.pdf) — identification des slots PCIe, M.2, ports SATA, connectiques façade
- 📄 [Procédure MDT/WDS — captures d'écran](docs/03-deploiement-mdt-wds.pdf) — configuration des services de déploiement, séquence de tâches, test sur VM

## Démarche

1. **Analyse du besoin client** — usage CAO/DAO, contraintes budget et design, niveau de performance attendu
2. **Vérification de la configuration recommandée** par l'éditeur AutoDesk pour AutoCAD
3. **Sélection des composants** avec recherche revendeur et justification technique (compatibilité socket, format, alimentation)
4. **Schématisation de la carte mère** pour planifier le montage et anticiper les connectiques
5. **Création du master Windows 11** sur une VM VirtualBox (installation propre, applications métier, paramétrage utilisateur)
6. **Configuration de MDT + WDS** : partage de déploiement, intégration du master, séquence de tâches, drivers
7. **Test de déploiement automatisé** sur une VM cliente vierge → poste opérationnel en ~25 minutes sans intervention

## Difficultés rencontrées et solutions

- **Problème** : intégration des drivers réseau dans MDT pour le déploiement sur VM (échec à l'étape PXE).
- **Solution** : ajout manuel des drivers VirtIO dans la base de pilotes MDT et ajustement des règles de sélection par modèle.
- **Apprentissage** : un environnement de test virtualisé impose des contraintes spécifiques sur les drivers — anticiper cette étape pour un déploiement sur matériel physique en entreprise (drivers OEM).

## Compétences validées

- Déployer des postes de travail prêts à l'emploi et opérationnels
- Préparer un environnement de travail informatique répondant aux besoins utilisateurs
- Industrialiser une opération de mise en service récurrente
- Rédiger une documentation technique exploitable

## Liens

- [← Retour au portfolio](https://github.com/PortetWilfried)
