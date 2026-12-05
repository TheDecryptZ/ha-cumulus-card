# Cumulus Card

[![Validation HACS](https://github.com/TheDecryptZ/ha-cumulus-card/actions/workflows/validate.yml/badge.svg)](https://github.com/TheDecryptZ/ha-cumulus-card/actions/workflows/validate.yml)
[![hacs_badge](https://img.shields.io/badge/HACS-Personnalisé-orange.svg)](https://hacs.xyz)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

**[▶ Démo en ligne](https://thedecryptz.github.io/ha-cumulus-card/)** : essayez la carte dans un faux Home Assistant, sans rien installer.

Carte Lovelace pour **piloter et suivre un cumulus (chauffe-eau)** dans Home Assistant, pensée pour une chauffe programmée une nuit sur deux en heures creuses avec les couleurs **Tempo** EDF.

| Cumulus arrêté | Chauffe + marche forcée | Confirmation et durée | Thème sombre |
| :---: | :---: | :---: | :---: |
| ![Cumulus arrêté](docs/screenshot-off.png) | ![Cumulus en chauffe](docs/screenshot-on.png) | ![Confirmation et choix de la durée](docs/screenshot-confirm.png) | ![Thème sombre](docs/screenshot-dark.png) |

## Fonctionnalités

- **État et bouton on/off** du cumulus (un clic sur le titre ouvre la fiche de l'entité).
- **Mesures** : puissance, tension, courant et énergie cumulée.
- **Marche forcée** : interrupteur avec confirmation avant le lancement, **durée au choix (3 h, 6 h, 9 h ou 12 h)**, temps restant en direct, heure de fin et barre de progression.
- **Notification smartphone** (optionnelle) : à la confirmation, un message « Marche forcée lancée pour 6 h, fin prévue à 14:32 » est envoyé sur votre téléphone via l'application mobile Home Assistant.
- **Coûts** : jour, mois et cycle.
- **Dernière chauffe** (relative : « Hier à 05:20 ») et **prochaine chauffe programmée**, calculée comme l'automatisation (une nuit sur deux, 22:01 → 06:00).
- **Couleurs Tempo** d'aujourd'hui et de demain (bleu, blanc, rouge, inconnu).
- **Éditeur visuel** complet : chaque entité, la plage horaire et les sections affichées sont configurables.
- Interface en français et en anglais (selon la langue de Home Assistant), thèmes clair et sombre.

## Installation

### Via HACS (recommandé)

1. Dans HACS, ouvrir le menu **⋮ → Dépôts personnalisés**.
2. Ajouter l'URL de ce dépôt, catégorie **Tableau de bord** (anciennement « Lovelace »).
3. Rechercher **Cumulus Card**, **Télécharger**, puis recharger le navigateur (Ctrl + F5).

La ressource `/hacsfiles/ha-cumulus-card/ha-cumulus-card.js` est ajoutée automatiquement.

### Manuelle

1. Copier `ha-cumulus-card.js` dans `/config/www/`.
2. Ajouter la ressource (**Paramètres → Tableaux de bord → ⋮ → Ressources**) :
   - URL : `/local/ha-cumulus-card.js`
   - Type : **Module JavaScript**

## Utilisation

Ajouter une carte **Cumulus Card** depuis l'éditeur visuel, ou coller le YAML ci-dessous.

### Exemple minimal

Les valeurs par défaut correspondent aux entités de l'exemple complet : si les vôtres portent ces noms, il suffit de :

```yaml
type: custom:cumulus-card
```

### Exemple complet

```yaml
type: custom:cumulus-card
name: Cumulus

# Cumulus et mesures
switch: switch.cumulus
power: sensor.cumulus_power
voltage: sensor.cumulus_voltage
current: sensor.cumulus_current
energy: sensor.cumulus_energy

# Marche forcée
force_boolean: input_boolean.marche_forcee_cumulus
force_timer: timer.cumulus_marche_forcee
force_duration: 3            # durée proposée par défaut (heures)
force_durations: [3, 6, 9, 12]   # durées au choix dans la confirmation
confirm_force: true          # confirmation (et choix de la durée) avant le lancement

# Notification sur smartphone (facultatif)
notify_service: notify.mobile_app_mon_telephone
notify_default: true         # case « Me notifier » cochée par défaut

# Coûts
cost_day: sensor.cout_cumulus_jour
cost_month: sensor.cout_cumulus_mois
cost_cycle: sensor.cout_cumulus_cycle

# Programmation et Tempo
last_heat: input_datetime.cumulus_derniere_chauffe
automation: automation.gestion_cumulus_tempo_rte_dev
schedule_start: "22:01"
schedule_end: "06:00"
schedule_parity: 0           # 0 ou 1 : décale la chauffe d'une nuit
tempo_today: sensor.myelectricaldata_tempo_today
tempo_tomorrow: sensor.myelectricaldata_tempo_tomorrow

# Sections affichées
show_metrics: true
show_force: true
show_costs: true
show_schedule: true
show_tempo: true
```

### Options

| Option | Défaut | Description |
| --- | --- | --- |
| `name` | `Cumulus` | Titre de la carte. |
| `switch` | `switch.cumulus` | Interrupteur du cumulus (bouton on/off et état). |
| `power`, `voltage`, `current`, `energy` | voir ci-dessus | Capteurs de mesure ; laisser vide pour masquer une tuile. |
| `force_boolean` | `input_boolean.marche_forcee_cumulus` | Booléen de marche forcée (interrupteur de la carte). |
| `force_timer` | `timer.cumulus_marche_forcee` | Minuteur donnant le temps restant. |
| `force_duration` | `3` | Durée proposée par défaut (heures) ; sert aussi de repli si le minuteur n'expose pas `duration`. |
| `force_durations` | `[3, 6, 9, 12]` | Durées au choix dans la confirmation (heures). |
| `confirm_force` | `true` | Demande une confirmation avec choix de la durée (Confirmer / Annuler, annulation automatique après 10 s) avant de lancer la marche forcée. L'arrêt reste immédiat. Avec `false`, la marche forcée démarre aussitôt avec la durée du minuteur, sans choix. |
| `notify_service` | *(vide)* | Service de notification du smartphone, par exemple `notify.mobile_app_mon_telephone`. Vide : pas de notification. |
| `notify_default` | `true` | Case « Me notifier sur mon téléphone » cochée par défaut dans la confirmation. |
| `cost_day`, `cost_month`, `cost_cycle` | voir ci-dessus | Capteurs de coût ; laisser vide pour masquer une tuile. |
| `last_heat` | `input_datetime.cumulus_derniere_chauffe` | Date et heure de la dernière chauffe. |
| `automation` | `automation.gestion_cumulus_tempo_rte_dev` | Automatisation de gestion (affiche « désactivée » si elle est coupée). |
| `schedule_start` / `schedule_end` | `22:01` / `06:00` | Plage horaire de chauffe. |
| `schedule_parity` | `0` | Parité des nuits de chauffe (voir ci-dessous). |
| `tempo_today`, `tempo_tomorrow` | `sensor.myelectricaldata_tempo_*` | Capteurs de couleur Tempo (`BLUE`/`WHITE`/`RED` ou `bleu`/`blanc`/`rouge`). |
| `show_metrics`, `show_force`, `show_costs`, `show_schedule`, `show_tempo` | `true` | Affiche ou masque une section. |

## Fonctionnement

- **Interrupteur de marche forcée** : la carte ne fait que basculer le booléen. Le démarrage et l'annulation du minuteur restent confiés à votre automatisation (ici « fin de la marche forcée après 3 h »), pour ne pas dupliquer la logique.
- **Prochaine chauffe** : calculée côté navigateur avec la même règle que l'automatisation. Une nuit est active lorsque le numéro ordinal du jour où elle commence est pair (`date.toordinal() % 2 == 0` en Python). Si la prochaine chauffe affichée ne correspond pas à la vôtre, mettez `schedule_parity: 1`.
- **Durée au choix** : l'automatisation démarre le minuteur avec sa durée par défaut (3 h). Quand vous choisissez une autre durée, la carte détecte le minuteur actif et le redémarre avec `timer.start` et la durée choisie (jusqu'à 3 essais en 20 s). L'automatisation « fin de la marche forcée » n'a pas besoin de changer : elle coupe la marche forcée à la fin du minuteur, quelle que soit sa durée.
- **Notification** : envoyée par la carte au moment de la confirmation, via `notify_service`. La carte ne peut pas envoyer de message à la fin du minuteur si le tableau de bord est fermé : pour une notification de fin, utilisez une automatisation (exemple ci-dessous).
- **Compte à rebours** : calculé à partir de l'attribut `finishes_at` du minuteur, sans appels supplémentaires à Home Assistant.

### Notification de fin (facultatif)

À ajouter si vous voulez être prévenu quand la marche forcée se termine, tableau de bord fermé. Si votre automatisation existante envoie déjà un message de fin, adaptez-la plutôt (son texte doit citer la durée réelle, pas « 3 h »).

```yaml
alias: Cumulus – notification de fin de marche forcée
triggers:
  - trigger: event
    event_type: timer.finished
    event_data:
      entity_id: timer.cumulus_marche_forcee
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      title: "🚿 Marche forcée terminée"
      message: "Le cumulus reprend son programme."
```

## Développement

```bash
node --check ha-cumulus-card.js      # contrôle de syntaxe
pip install playwright && playwright install chromium
python3 test/run.py                  # tests de rendu, d'actions, de logique et d'éditeur
python3 test/demo_test.py            # tests de la page de démo (index.html)
```

`test/run.py` génère aussi les captures d'écran du dossier `docs/`. La page de démo (`index.html`, publiée avec GitHub Pages, branche `main`, dossier racine) se teste aussi en local avec `python3 -m http.server`. La validation HACS est exécutée par GitHub Actions (`.github/workflows/validate.yml`).

## Licence

[MIT](LICENSE) Copyright (c) 2026 TheDecryptZ 
