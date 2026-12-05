# Installer et exploiter Core

Core est le plan de gestion Pantavisor. L'opérateur se connecte à **Core**, pas
au PID 1 de l'hôte. Un même export sert à l'image usine seule et aux systèmes
avec d'autres conteneurs. Les clients Kubernetes sont inclus ; ni kubeconfig ni
serveur ne sont nécessaires pour démarrer.

## Première installation

Depuis ce dépôt : `task check`, `task build`, `task package`,
`python3 build/smoke.py dist/core`. Conserver l'export `dist/core/` intact.
Depuis System : `python3 -m tools.pvbuild verify /chemin/vers/core`, puis
`assemble --profile base --bsp … --core …`. Pour une installation usine choisir
l'override v2 et suivre [la procédure System](https://github.com/tdesaules/pantavisor-system/blob/main/docs/factory-install.md).
On peut substituer à la construction locale un `fetch-component` de l'artefact
`ghcr.io/tdesaules/pantavisor-core/component@sha256:…`. Le digest de l'OCI de
test ne désigne pas cet artefact.

Au rendu, System injecte clés autorisées, clé Dropbear propre à la carte,
interface/MAC, port et pairs NTP. Épingler la clé publique du rendu dans le
`known_hosts` du poste avant connexion. Le port de base est 2222, le compte est
`root`. Dans Core :

```sh
pvcontrol steps get current
pvcontrol containers ls
ip -br address
cat /trial-status/health.status /run/platform/time-ready
df -k /data
```

Sans bail : contrôler MAC/interface et serveur DHCP. Avec SSH mais sans heure
fiable : contrôler la route, les serveurs `NTP_SERVERS` et leur accessibilité UDP.
Un changement d'adresse après reboot ne justifie pas de désactiver le pin SSH.
`/data` et la clé d'hôte doivent persister ; `/run` est volatile.

## Mettre à jour un Core existant

Utiliser le CLI du checkout **System**, les deux exports vérifiés et le dossier
d'état privé exact de la révision active. La procédure conserve clé d'hôte,
authorized_keys, configuration, rôles, volumes, BSP et autres applications.
Exemple depuis la racine System :

```bash
CHANGE=dist/board2-core-v2
python3 -m tools.pvbuild component-revision --installed-state "$INSTALLED" \
  --previous-component "$OLD_CORE" --component "$NEW_CORE" \
  --revision locals/core-refresh-1 --output "$CHANGE"
python3 -m tools.pvbuild revision-stage --package "$CHANGE/update" \
  --host "root@$HOST" --port 2222 --ssh-key "$KEY" --known-hosts "$KH"
```

Dans Core, enregistrer un témoin dans `/data`, puis `pvcontrol cmd run
locals/core-refresh-1`. Après reconnexion, vérifier `steps show-progress`, la
révision, Core `READY`, DHCP/SSH, l'heure et relire le témoin. Après succès
seulement, utiliser `$CHANGE/state` comme état installé suivant. Ne pas installer
un second `core` en parallèle pour « tester » : DHCP, horloge et socket de
gestion sont partagés.

En cas de divergence du descripteur précédent, de l'ABI, de `runtime.json` ou
du template LXC, `component-revision` refuse le remplacement : prévoir un rendu
et une migration System appropriés. Si SSH disparaît lors d'une activation,
ne pas répéter `run` ni `reboot` sans identifier le boot et le résultat. Utiliser
le [secours et les sauvegardes](https://github.com/tdesaules/pantavisor-system/blob/main/docs/operations.md).
