**[Accueil](/chezmoidotsh/arcane/wiki/Home)**

### Exploiter les clusters

- [Créer un cluster Talos avec Omni](/chezmoidotsh/arcane/wiki/OMNI-20260721-00-Creer-un-Cluster-Talos-avec-Omni)
- [Mettre à jour Talos avec Omni](/chezmoidotsh/arcane/wiki/INF-20260525-00-Mettre-a-Jour-Talos-avec-Omni)
- [Mettre à jour Kubernetes avec Omni](/chezmoidotsh/arcane/wiki/INF-20260525-01-Mettre-a-Jour-Kubernetes-avec-Omni)
- [Mettre à jour un LXC par échange du rootfs](/chezmoidotsh/arcane/wiki/INF-20260605-00-Mettre-a-Jour-un-LXC-par-Echange-du-Rootfs)
- [Installer le collecteur OpenTelemetry sur Proxmox](/chezmoidotsh/arcane/wiki/INF-20261111-00-Installer-le-Collecteur-OpenTelemetry-sur-Proxmox)
- [Provisionner le SDN Proxmox](/chezmoidotsh/arcane/wiki/INF-20260627-00-Provisionner-le-SDN-Proxmox)
- [Gérer l'état Pulumi et importer des ressources](/chezmoidotsh/arcane/wiki/INF-20260705-00-Gerer-l-Etat-Pulumi-et-Importer-des-Ressources)
- [Désactiver le suivi de connexion des pools LB](/chezmoidotsh/arcane/wiki/INF-20260730-00-Desactiver-le-Suivi-de-Connexion-des-Pools-LB)
- [Initialiser Lungmen](/chezmoidotsh/arcane/wiki/Initialiser-Lungmen)
- [Initialiser Horn](/chezmoidotsh/arcane/wiki/Initialiser-Horn)
- [Initialiser Exusiai](/chezmoidotsh/arcane/wiki/Initialiser-Exusiai)

### Reprendre après une panne

- [Plan de reprise après sinistre](/chezmoidotsh/arcane/wiki/Plan-de-Reprise-apres-Sinistre)
- [Restaurer Rhodes](/chezmoidotsh/arcane/wiki/Restaurer-Rhodes)
- [Restaurer OpenBao](/chezmoidotsh/arcane/wiki/Restaurer-OpenBao)
- [Restaurer Pocket-Id](/chezmoidotsh/arcane/wiki/Restaurer-Pocket-Id)
- [Restaurer CNPG depuis le stockage objet](/chezmoidotsh/arcane/wiki/DB-20260723-00-Restaurer-CNPG-depuis-le-Stockage-Objet)
- [Restaurer un PVC Velero sous GitOps](/chezmoidotsh/arcane/wiki/BKP-20260805-00-Restaurer-un-PVC-Velero-sous-GitOps)
- [Restaurer Minecraft depuis restic](/chezmoidotsh/arcane/wiki/BKP-20261005-00-Restaurer-Minecraft-depuis-Restic)
- [Rétablir un cluster CNPG au WAL plein](/chezmoidotsh/arcane/wiki/DB-20260530-00-Retablir-un-Cluster-CNPG-au-WAL-Plein)
- [Corriger l'erreur Expected empty archive de barman-cloud](/chezmoidotsh/arcane/wiki/DB-20260530-01-Corriger-l-Erreur-Expected-Empty-Archive-de-barman-cloud)
- [Incidents](/chezmoidotsh/arcane/wiki/Index-des-Incidents)

### Référence

- [Architecture & Documentation Réseau](/chezmoidotsh/arcane/wiki/Reseau-Reference)
- [Plan d'adressage (IPAM)](/chezmoidotsh/arcane/wiki/IPAM-Reference)
- [Oripathy](/chezmoidotsh/arcane/wiki/Oripathy-Reference)
- [Passerelles et DNS](/chezmoidotsh/arcane/wiki/Passerelles-et-DNS-Reference)
- [Renovate](/chezmoidotsh/arcane/wiki/Renovate-Reference)
- [Infrastructure manuelle](/chezmoidotsh/arcane/wiki/Infrastructure-Manuelle-Reference)
- [Architecture du dépôt](/chezmoidotsh/arcane/wiki/Architecture-du-Depot-Reference)
- [Nommage des machines](/chezmoidotsh/arcane/wiki/Nommage-des-Machines-Reference)
- [Structure Pulumi de la fleet](/chezmoidotsh/arcane/wiki/Structure-Pulumi-Fleet-Reference)

### Post-mortems

- [Échec d'authentification Vault du ClusterSecretStore de Lungmen](/chezmoidotsh/arcane/wiki/Incident-2026-05-25-Echec-Authentification-Vault-ClusterSecretStore-Lungmen)
- [Saturation du disque de Zot](/chezmoidotsh/arcane/wiki/Incident-2026-05-25-Saturation-Disque-Zot-ImagePullBackOff)
- [ImagePullBackOff circulaire Kyverno et Zot sur Amiya](/chezmoidotsh/arcane/wiki/Incident-2026-05-26-ImagePullBackOff-Circulaire-Kyverno-Zot-Amiya)
- [Feature gate supprimée dans Kubernetes 1.35 sur Lungmen](/chezmoidotsh/arcane/wiki/Incident-2026-05-26-Feature-Gate-Supprime-Kubernetes-1-35-Lungmen)
- [Échec de la mise à jour de Cilium 1.19](/chezmoidotsh/arcane/wiki/Incident-2026-05-27-Echec-Mise-a-Jour-Cilium-1-19)
- [WAL plein sur le cluster CNPG apps-secured](/chezmoidotsh/arcane/wiki/Incident-2026-05-30-WAL-Plein-CNPG-Apps-Secured)
- [PushSecrets en 504 : NetworkPolicy de Vault](/chezmoidotsh/arcane/wiki/Incident-2026-05-30-PushSecrets-504-Vault-NetworkPolicy-Lungmen)
- [ImagePullBackOff de Redis : index Zot corrompu](/chezmoidotsh/arcane/wiki/Incident-2026-05-30-ImagePullBackOff-Redis-Index-Zot-Corrompu)
- [Dérive de l'agent Cilium et de la Gateway API sur Amiya](/chezmoidotsh/arcane/wiki/Incident-2026-05-31-Derive-Agent-Cilium-Gateway-API-NetworkPolicy-Amiya)
- [ArgoCD inaccessible : wildcard Cilium incohérent](/chezmoidotsh/arcane/wiki/Incident-2026-06-19-ArgoCD-Inaccessible-Wildcard-Cilium-Incoherent)
- [WAL plein de la base Grafana : Secret de sauvegarde manquant](/chezmoidotsh/arcane/wiki/Incident-2026-11-12-WAL-Plein-CNPG-Grafana-Secret-Manquant)
- [Disque plein sur apps-secured : réplique bloquée et table n8n gonflée](/chezmoidotsh/arcane/wiki/Incident-2026-11-14-Disque-Plein-CNPG-Apps-Secured-Replique-Bloquee)

### Décisions d'Architecture

- [ADR-001 Gestion centralisée des secrets](/chezmoidotsh/arcane/wiki/ADR-001-Gestion-Centralisee-des-Secrets)
- [ADR-002 Topologie des secrets OpenBao](/chezmoidotsh/arcane/wiki/ADR-002-Topologie-des-Secrets-OpenBao)
- [ADR-003 Conventions de nommage des chemins OpenBao](/chezmoidotsh/arcane/wiki/ADR-003-Conventions-de-Nommage-des-Chemins-OpenBao)
- [ADR-004 Conventions de nommage des politiques OpenBao](/chezmoidotsh/arcane/wiki/ADR-004-Conventions-de-Nommage-des-Politiques-OpenBao)
- [ADR-005 Authentification OIDC par Envoy Gateway](/chezmoidotsh/arcane/wiki/ADR-005-Authentification-OIDC-par-Envoy-Gateway)
- [ADR-008 Ansible plutôt que Kubernetes pour Kazimierz](/chezmoidotsh/arcane/wiki/ADR-008-Ansible-plutot-que-Kubernetes-pour-Kazimierz)
- [ADR-009 Consolider les bases PostgreSQL](/chezmoidotsh/arcane/wiki/ADR-009-Consolider-les-Bases-PostgreSQL)
- [ADR-010 Remplacer Gitmoji par des symboles de type de commit](/chezmoidotsh/arcane/wiki/ADR-010-Remplacer-Gitmoji-par-des-Symboles-de-Type-de-Commit)
- [ADR-011 Pré-rendre les manifestes Kubernetes dans Git](/chezmoidotsh/arcane/wiki/ADR-011-Pre-rendre-les-Manifestes-Kubernetes-dans-Git)
- [ADR-012 Remplacer Kyverno par OPA](/chezmoidotsh/arcane/wiki/ADR-012-Remplacer-Kyverno-par-OPA)
- [ADR-013 Observabilité centralisée VictoriaMetrics sur LXC](/chezmoidotsh/arcane/wiki/ADR-013-Observabilite-Centralisee-VictoriaMetrics-sur-LXC)
- [ADR-014 Séparer le trafic des nœuds Talos du VLAN Homelab](/chezmoidotsh/arcane/wiki/ADR-014-Separer-le-Trafic-des-Noeuds-Talos-du-VLAN-Homelab)
- [ADR-015 Migrer Crossplane vers Pulumi](/chezmoidotsh/arcane/wiki/ADR-015-Migrer-Crossplane-vers-Pulumi)
- [ADR-016 NixOS plutôt qu'Ansible pour Kazimierz](/chezmoidotsh/arcane/wiki/ADR-016-NixOS-plutot-qu-Ansible-pour-Kazimierz)
- [ADR-018 OTLP comme protocole d'ingestion unique](/chezmoidotsh/arcane/wiki/ADR-018-OTLP-comme-Protocole-d-Ingestion-Unique-pour-l-Appliance-d-Observabilite)
- [ADR-019 ToolHive pour gérer les serveurs MCP](/chezmoidotsh/arcane/wiki/ADR-019-ToolHive-pour-Gerer-les-Serveurs-MCP)
- [ADR-020 Parser les logs des pods dans l'agent OpenTelemetry](/chezmoidotsh/arcane/wiki/ADR-020-Parser-les-Logs-des-Pods-dans-l-Agent-OpenTelemetry-avec-une-Bibliotheque-de-Components-Kustomize)
- [ADR-021 Passer d'une vue projet à une vue flotte](/chezmoidotsh/arcane/wiki/ADR-021-Passer-d-une-Vue-Projet-a-une-Vue-Flotte)
- [ADR-022 Héberger l'appliance d'observabilité sur un Mac Studio dédié](/chezmoidotsh/arcane/wiki/ADR-022-Heberger-l-Appliance-d-Observabilite-sur-un-Mac-Studio-Dedie)

### Expérimentations

- [Proxmox CSI et CCM](/chezmoidotsh/arcane/wiki/Experimentation-2026-06-17-Proxmox-CSI-et-CCM)
- [Évaluation de Pulumi contre Crossplane](/chezmoidotsh/arcane/wiki/Experimentation-2026-07-02-Evaluation-Pulumi-contre-Crossplane)
- [Sauvegarde de PVC avec Velero](/chezmoidotsh/arcane/wiki/Experimentation-2026-08-03-Sauvegarde-de-PVC-avec-Velero)
- [Propriétés des applications ArgoCD](/chezmoidotsh/arcane/wiki/Experimentation-2025-01-10-Proprietes-des-Applications-ArgoCD)
- [ArgoCD en Zero Trust avec Tailscale](/chezmoidotsh/arcane/wiki/Experimentation-2025-03-12-ArgoCD-Zero-Trust-avec-Tailscale)

### Migrations

- [Migrer vers la flotte](/chezmoidotsh/arcane/wiki/MIGR-20261114-00-Migrer-vers-la-Flotte)
- [Migrer l'observabilité vers le Mac Studio](/chezmoidotsh/arcane/wiki/MIGR-20261115-00-Migrer-l-Observabilite-vers-le-Mac-Studio)

### Archives

- [ADR-017 Conserver une phrase secrète Pulumi par projet](/chezmoidotsh/arcane/wiki/ADR-017-Conserver-une-Phrase-Secrete-Pulumi-par-Projet-et-Interdire-le-Partage-par-StackReference)
- [ADR-007 Structure des projets et conventions de nommage](/chezmoidotsh/arcane/wiki/ADR-007-Structure-des-Projets-et-Conventions-de-Nommage)

- [Migrer Amiya vers Rhodes](/chezmoidotsh/arcane/wiki/MIGR-20260729-00-Migrer-Amiya-vers-Rhodes)
- [Relier Lungmen au réseau Talosnet](/chezmoidotsh/arcane/wiki/MIGR-20260801-00-Relier-Lungmen-au-Reseau-Talosnet)
- [Audit de la documentation](/chezmoidotsh/arcane/wiki/AUDIT-20261011-00-Audit-de-la-Documentation)
- [Migrer les nœuds Talos du VLAN 2 au VLAN 5](/chezmoidotsh/arcane/wiki/MIGR-20260628-00-Migrer-les-Noeuds-Talos-du-VLAN-2-au-VLAN-5)
- [Ajouter une SecurityPolicy OIDC sur une HTTPRoute](/chezmoidotsh/arcane/wiki/SEC-20250808-00-Ajouter-une-SecurityPolicy-OIDC-sur-une-HTTPRoute)
- [Installer node-exporter sur Proxmox](/chezmoidotsh/arcane/wiki/INF-20260620-00-Installer-Node-Exporter-sur-Proxmox)
- [Migration de Kazimierz vers NixOS](/chezmoidotsh/arcane/wiki/Migration-de-Kazimierz-vers-NixOS)
- [Intégration de CrowdSec dans Kazimierz](/chezmoidotsh/arcane/wiki/Integration-de-CrowdSec-dans-Kazimierz)
- [Réflexion sur le déploiement Kubernetes de Kazimierz](/chezmoidotsh/arcane/wiki/Reflexion-sur-le-Deploiement-Kubernetes-de-Kazimierz)

9 other conflicted commits exist — scope with `but resolve conflicts <branch>`. Resolve with
`but resolve apply <path>[:<N>] --commit docs/balayage-final --ours|--theirs` or pipe mixed content into
`but resolve apply <path>:<N> --commit docs/balayage-final`. `but resolve --ai` resolves everything at once.
