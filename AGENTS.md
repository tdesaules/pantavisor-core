# Travailler dans Pantavisor Core

- Ce dépôt possède le rootfs ARM64/musl de **gestion**, ses scripts DHCP/NTP/SSH,
  les clients Kubernetes et son contrat ; pas le BSP, l'EFI, le serveur k0s ni
  les montages physiques. Ne pas importer de code d'un autre producteur.
- Lire `runtime/contract.json`, `runtime/lxc.conf.in`, `docs/runtime-contract.md`
  et `docs/integration.md` avant de changer réseaux, chemins ou readiness.
  Le bail DHCP permet `READY`; le signal d'heure fiable est distinct. Core doit
  rester joignable sans serveur k0s ni NVMe.
- Conserver `pantavisor-core-v1`, rôle `mgmt`, `/data` permanent et clés injectées
  sauf migration explicite avec System. Ne pas inclure de clé SSH, kubeconfig ou
  état privé dans `dist/core`, l'OCI, les logs publics ou les fixtures.
- Modifier `services/` et la recette Yocto correspondante ; l'image OCI seule
  ne fournit pas le descripteur de déploiement. Versionner avec `VERSION`,
  inventaire et provenance. `task check`; pour un changement de runtime :
  `task build`, `task package` vers un export neuf, `build/smoke.py`, qualification
  consommateur System. Un test QEMU utilisateur ne démontre ni DHCP ni la carte.
- Workflow consommateur généré dans `.github/workflows/main.yml`, catalogue à
  tags sans `v`, release de Core `v<VERSION>`. Utiliser l'App du projet pour
  les opérations CI prévues. Travailler sur `main`, commits locaux avec raison ;
  le push et la promotion restent au propriétaire.
