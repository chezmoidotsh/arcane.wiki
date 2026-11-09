# Home

Arcane est un homelab personnel géré via du code : deux clusters Kubernetes Talos Linux et quelques hôtes autonomes,
déployés en GitOps (ArgoCD), avec Pulumi pour l'infrastructure et OpenBao pour les secrets. Ce répertoire contient la
documentation du dépôt. Il fait foi, se lit directement dans Git et est reflété sur le GitHub Wiki à chaque fusion dans
`main`.

## Exploiter les clusters

| Page                                                                                                                                          | Rôle                                                                              |
| --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [Créer un cluster Talos avec Omni](/chezmoidotsh/arcane/wiki/procedures/omni/OMNI-20260721-00-Creer-un-Cluster-Talos-avec-Omni)                                      | Monter un cluster Talos sur Proxmox, du provisionnement à l'enregistrement GitOps |
| [Mettre à jour Talos avec Omni](/chezmoidotsh/arcane/wiki/procedures/infrastructure/INF-20260525-00-Mettre-a-Jour-Talos-avec-Omni)                                   | Changer la version de Talos d'un cluster                                          |
| [Mettre à jour Kubernetes avec Omni](/chezmoidotsh/arcane/wiki/procedures/infrastructure/INF-20260525-01-Mettre-a-Jour-Kubernetes-avec-Omni)                         | Changer la version de Kubernetes d'un cluster                                     |
| [Mettre à jour un LXC par échange du rootfs](/chezmoidotsh/arcane/wiki/procedures/infrastructure/INF-20260605-00-Mettre-a-Jour-un-LXC-par-Echange-du-Rootfs)         | Déployer une nouvelle image d'un conteneur LXC                                    |
| [Provisionner le SDN Proxmox](/chezmoidotsh/arcane/wiki/procedures/infrastructure/INF-20260627-00-Provisionner-le-SDN-Proxmox)                                       | Réseau défini par logiciel des clusters Talos                                     |
| [Gérer l'état Pulumi et importer des ressources](/chezmoidotsh/arcane/wiki/procedures/infrastructure/INF-20260705-00-Gerer-l-Etat-Pulumi-et-Importer-des-Ressources) | Backend d'état Pulumi et import de ressources existantes                          |
| [Initialiser Lungmen](/chezmoidotsh/arcane/wiki/guides/Initialiser-Lungmen)                                                                                          | Création, configuration et amorçage du cluster des applications domestiques       |
| [Initialiser Kazimierz](/chezmoidotsh/arcane/wiki/guides/Initialiser-Kazimierz)                                                                                      | Création et installation de la passerelle d'accès public (Gateway)                |
| [Initialiser Rimbilliton](/chezmoidotsh/arcane/wiki/guides/Initialiser-Rimbilliton)                                                                                  | Création et installation du serveur Pelican (gaming)                              |

## Reprendre après une panne

| Page                                                                                          | Rôle                                                                     |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Plan de reprise après sinistre](/chezmoidotsh/arcane/wiki/plan-de-reprise/brouillon/Plan-de-Reprise-apres-Sinistre) | Carte des interdépendances et ordre de reconstruction de toute la flotte |
| [Restaurer Rhodes](/chezmoidotsh/arcane/wiki/plan-de-reprise/brouillon/Restaurer-Rhodes)                             | Reprise après sinistre du cluster de la plateforme centrale              |
| [Restaurer OpenBao](/chezmoidotsh/arcane/wiki/plan-de-reprise/brouillon/Restaurer-OpenBao)                           | Restaurer la base de données d'OpenBao après la perte de rhodes          |
| [Restaurer Pocket-Id](/chezmoidotsh/arcane/wiki/plan-de-reprise/brouillon/Restaurer-Pocket-Id)                       | Restaurer la base de données de Pocket-Id après la perte de rhodes       |
| [Incidents](/chezmoidotsh/arcane/wiki/incidents/Index-des-Incidents)                                                 | Post-mortems des incidents de production passés                          |

## Référence

| Page                                                                             | Rôle                                                        |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Architecture & Documentation Réseau](/chezmoidotsh/arcane/wiki/reference/Reseau-Reference)             | Topologie, plan d'adressage, passerelles et DNS             |
| [Plan d'adressage (IPAM)](/chezmoidotsh/arcane/wiki/reference/IPAM-Reference)                           | Réseaux, VLAN, pools d'adresses et identifiants de clusters |
| [Passerelles et DNS](/chezmoidotsh/arcane/wiki/reference/Passerelles-et-DNS-Reference)                  | Passerelles interne et externe, répartition du DNS          |
| [Renovate](/chezmoidotsh/arcane/wiki/reference/Renovate-Reference)                                      | Configuration des mises à jour de dépendances               |
| [Infrastructure manuelle](/chezmoidotsh/arcane/wiki/reference/Infrastructure-Manuelle-Reference)        | Inventaire de ce qui n'est pas géré en code                 |
| [Décisions d'Architecture](/chezmoidotsh/arcane/wiki/decisions/ADR-001-Gestion-Centralisee-des-Secrets) | Pourquoi le dépôt est construit ainsi (ADR)                 |
| [Expérimentations](/chezmoidotsh/arcane/wiki/experiments/Experimentation-2026-06-17-Proxmox-CSI-et-CCM) | Ce qui a été essayé avant d'être adopté ou écarté           |

## Pour aller plus loin

- [README du dépôt](https://github.com/chezmoidotsh/arcane/blob/main/README.md) : le projet en un coup d'œil et son histoire.
- [Skill : écrire la documentation](https://github.com/chezmoidotsh/arcane/blob/main/.agents/skills/documentation-writer/SKILL.md) : comment une page est écrite et le
  guide de style associé.
