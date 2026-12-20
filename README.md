# French-app-Ventilation

Application client WoodMood en français, **build autonome « Ventilation
manuelle »**. Dérivée de [`French-app-Demo`](https://github.com/Henri-dlgx/French-app-Demo)
(`main` e4a4ccb, 18 déc. 2026) ; la démo elle-même n'est pas modifiée.

## Ce que ce build ajoute

Un mode **Ventilation manuelle**, pour continuer à faire tourner un poêle dont
la sonde de température (thermocouple / MAX6675) est en panne :

- l'utilisateur choisit la puissance du **ventilateur principal** (curseur
  10–50 %) ; le poêle la garde sans regarder la température ;
- le **ventilateur de refroidissement** suit toujours le niveau T (et la
  programmation) ;
- **aucun chargement automatique** : l'utilisateur ajoute les bûches ;
- à l'arrêt, refroidissement de **1 h** quand la sonde n'est pas fiable
  (sinon arrêt à 150 °C comme d'habitude) ;
- le poêle **ne bascule jamais tout seul** : quand la température ne bouge
  plus pendant 15 min (ou que la sonde renvoie des valeurs incohérentes
  pendant 5 min), il envoie une notification « Température à vérifier » et
  l'app affiche un bandeau avec un bouton « Passer en ventilation manuelle ».

## Contrat MQTT (firmware HenriLib, branche `claude/probe-fail-vent-levels-084667`)

| Sujet | Sens | Contenu |
|---|---|---|
| `cmd/vent_mode` | app → poêle, non retenu | `manual` / `auto` |
| `cmd/vent_pct` | app → poêle, non retenu | `10`–`50` (enregistré même mode coupé) |
| `status/full` → `vent` | poêle → app | `0` = automatique, sinon % du ventilateur principal |
| `status/full` → `t_stuck` | poêle → app | `0` ok, `1` température figée 15 min, `2` sonde incohérente 5 min |

Le firmware garde le mode et le % en NVS. Le code diagnostic reste `7`
(ventilation manuelle — chargement coupé).

Un firmware sans ces champs ne publie ni `vent` ni `t_stuck` : l'app n'affiche
alors rien de nouveau, et ses commandes sont ignorées (« Unhandled topic »).

## Différences volontaires avec la démo

| Différence | Raison |
|---|---|
| Clés `localStorage` suffixées `_vent` | Même origine `henri-dlgx.github.io` que la démo et la copie Pages de la production : sans suffixe propre, les réglages s'écraseraient. |
| Bandeau « BUILD VENTILATION MANUELLE », nom du manifeste | Impossible de confondre ce build avec la démo ou la version stable. |
| Cache du service worker `wm-push-throttle-v1-vent` | Pas de partage de cache avec la démo. |

Les différences de la démo avec la production (pas de `CNAME`, chemins
relatifs, thème ardoise) sont conservées.
