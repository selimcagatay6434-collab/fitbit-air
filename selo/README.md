# Air Relay Selo

Air Relay officiel (MIT, © Thore Koritzius) + un petit patch pour Selim.

- **Alertes fortes** : toute notification d'alarme (catégorie `alarm`) ou plein écran,
  de n'importe quelle appli (réveils, minuteurs, applis d'alarme, rappels de pilule…),
  fait vibrer la Fitbit Air environ une fois par seconde jusqu'à ce qu'elle disparaisse
  du téléphone (10 min max), même pendant les heures calmes. Un rappel (`reminder`)
  donne une courte sonnerie. Les appels gardent le comportement officiel.
- **Préréglages** : `assets/selo_preset.json` (dans le patch) est appliqué une fois par
  `presetVersion`. Il peut fixer `urgentAlerts` et n'importe quelle partie des réglages
  (`rules` : `apps`, `calls`, `silence`, `keywords`…), fusionnée avec les réglages actuels.
- **Ne pas déranger** : ce que le Ne pas déranger du téléphone coupe ne vibre pas ; ce qu'il laisse passer (contacts choisis, appels répétés, alarmes) vibre. Clé de préréglage `followDnd`.
- **Pilotage par Home Assistant** : HA envoie un broadcast `dev.airpulse.airrelay.selo.CONFIG`
  (notify `command_broadcast_intent`, paquet `dev.airpulse.airrelay.selo`) avec `token` (code partagé,
  le premier reçu est retenu), `b64` (config JSON en base64, même format que le préréglage) et
  `request`. L'appli répond par une notif silencieuse « Air Relay Selo · état » dont le texte est
  l'état en JSON, lue par le capteur « dernière notification » de HA.
- **Alertes HA** : seules les notifs HA du canal `haWristChannel` (défaut « poignet », `channel: Poignet` côté HA) vibrent.
- **Appels classiques et Ne pas déranger** : pendant le Ne pas déranger, un appel ne vibre que si
  sa notif passe le filtre (favoris, appels répétés).
- **Identifiant** `dev.airpulse.airrelay.selo`, nom « Air Relay Selo ».

## Fichiers

- `patch.diff` : le patch, écrit contre le tag officiel indiqué dans `BASE`.
- `selo.jks.enc` : la clé de signature, créée et chiffrée (AES-256, PBKDF2) au premier build. Seul le secret
  `SELO_KEY_PASS` l'ouvre. Garder ce mot de passe dans un gestionnaire de mots de passe.
- `../.github/workflows/selo.yml` : chaque nuit, prend la dernière version officielle,
  applique le patch, teste, signe et publie une Release (`air-relay-selo.apk`)
  qu'Obtainium installe sur le téléphone. Rien n'est publié si une étape échoue.
