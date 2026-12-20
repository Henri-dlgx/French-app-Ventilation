# French-app-Ventilation

Application client WoodMood en français, **build autonome « Ventilation
manuelle »**. Dérivée de [`French-app-Demo`](https://github.com/Henri-dlgx/French-app-Demo)
(`main` e4a4ccb, 18 déc. 2026) ; la démo elle-même n'est pas modifiée.

## Ce que ce build ajoute

Un mode **Ventilation manuelle**, pour continuer à faire tourner un poêle dont
la sonde de température (thermocouple / MAX6675) est en panne :

- l'utilisateur choisit la puissance du **ventilateur principal** (curseur
  0–100 % : 0 = arrêté, 1–100 = vitesse réelle 12–50 %, conversion faite par
  le firmware) ; le poêle la garde sans regarder la température ;
- le **ventilateur de refroidissement** suit toujours le niveau T (et la
  programmation) ;
- **aucun chargement par la machine**, automatique ou manuel : l'utilisateur
  ajoute les bûches (donc pas de blocage, pas de mode défaut) ;
- le poêle **ne s'arrête jamais tout seul** dans ce mode (feu éteint, mode
  silencieux, rechargement non fait : aucun ne déclenche le refroidissement) ;
- à l'arrêt, refroidissement de **1 h** quand la sonde n'est pas fiable
  (sinon arrêt à 150 °C comme d'habitude) ;
- le poêle **ne bascule jamais tout seul** : quand la température ne bouge
  plus pendant 15 min (ou que la sonde renvoie des valeurs incohérentes
  pendant 5 min), il envoie une notification « Température à vérifier » et
  l'app affiche un bandeau avec un bouton « Passer en ventilation manuelle ».

## Contrat MQTT (firmware HenriLib, branche `flash/mrundg-v54-vent2`, MRUNDG b104/b105)

| Sujet | Sens | Contenu |
|---|---|---|
| `cmd/vent_mode` | app → poêle, non retenu | `manual` / `auto` |
| `cmd/vent_pct` | app → poêle, non retenu | niveau `0`–`100` tel que l'utilisateur le voit (enregistré même mode coupé) |
| `status/full` → `vent` | poêle → app | `0` = automatique, `1` = ventilation manuelle |
| `status/full` → `vent_lvl` | poêle → app | niveau `0`–`100` du ventilateur principal (envoyé dans les deux modes) |
| `status/full` → `t_stuck` | poêle → app | `0` ok, `1` température figée 15 min, `2` sonde incohérente 5 min |

Le firmware garde le mode et le niveau en NVS. Le code diagnostic reste `7`
(ventilation manuelle — chargement coupé).

Un firmware sans ces champs ne publie ni `vent` ni `t_stuck` : l'app masque
alors toute la section « Ventilation manuelle » (elle n'apparaît qu'au premier
status/full qui contient `vent`), pour que la bascule ne puisse pas mentir.
Les builds b102/b103 (premier contrat : `vent` = % réel 10–50) affichent la
section mais leur niveau ne correspond pas : passer à b104/b105.

## Différences volontaires avec la démo

| Différence | Raison |
|---|---|
| Clés `localStorage` suffixées `_vent` | Même origine `henri-dlgx.github.io` que la démo et la copie Pages de la production : sans suffixe propre, les réglages s'écraseraient. |
| Bandeau « BUILD VENTILATION MANUELLE », nom du manifeste | Impossible de confondre ce build avec la démo ou la version stable. |
| Cache du service worker `wm-push-throttle-v1-vent` | Pas de partage de cache avec la démo. |

Les différences de la démo avec la production (pas de `CNAME`, chemins
relatifs, thème ardoise) sont conservées.
