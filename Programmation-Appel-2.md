# Programmation Appel 2 — Documentation

## Données de référence

- **`started_at`** : date de démarrage de la cohorte (toujours un lundi)
- **`MODULE_ZERO_DURATION`** : 4 semaines
- **`hour`** : `(started_at.month % 10).clamp(1, 8)` — ex. cohorte de mars → 3h00
- Les SMS avant appel sont programmés via le **CRON hebdomadaire du mercredi à 5h00** (`Parent::SendBeforeCallsMessageJob`)

---

## Calendrier complet — Exemple cohorte démarrant le 02/03/2026

> `call2_start_date = J+8 sem = 27/04/2026`
> `call2_end_date   = J+10 sem 6j = 17/05/2026`

---

### Avant le démarrage

| Date | Jour | Heure | J+ | Événement |
|------|------|-------|----|-----------|
| 27/02/2026 | Ven | 17h00 | J-3j | SMS avant appel 0 envoyé aux parents |

---

### Phase Appel 0 — Module 0

| Date | Jour | Heure | J+ | Événement | BDD |
|------|------|-------|----|-----------|-----|
| 02/03/2026 | Lun | 03h00 | J+0 | Module 0 programmé et envoyé aux familles | `support_module_sent_dates[1]` |
| 09/03/2026 | Lun | 13h00 | J+1 sem | SMS vérification adresse postale | |
| 16/03/2026 | Lun | 02h00 | J+2 sem | Statut appel 0 assigné par défaut | `call0_status` |
| 16/03/2026 | Lun | 03h00 | J+2 sem | SMS bilingues | |

---

### Phase Appel 1 — Module 1

| Date | Jour | Heure | J+ | Événement | BDD |
|------|------|-------|----|-----------|-----|
| 30/03/2026 | Lun | 03h00 | J+4 sem | Module 1 programmé et envoyé aux familles | `support_module_sent_dates[2]` |
| 13/04/2026 | Lun | 02h00 | J+6 sem | Statut appel 1 assigné par défaut | `call1_status` |

---

### Préparation Appel 2 & Module 2

| Date | Jour | Heure | J+ | Événement | BDD | Job |
|------|------|-------|----|-----------|-----|-----|
| 13/04/2026 | Lun | 03h00 | J+6 sem | Calcul des modules disponibles pour chaque famille (module 2) | `parent1/2_available_support_module_list` | `FillParentsAvailableSupportModulesJob(module_index=3)` |
| 16/04/2026 | Jeu | 03h00 | J+6 sem 3j | Vérification que les listes sont bien remplies → tâche admin si problème | | `VerifyAvailableModulesTaskJob` |
| 22/04/2026 | Mer | 03h00 | J+7 sem 2j | Création des `ChildrenSupportModule` pour le module 2 (`is_programmed: false`, `support_module_id: nil`) | `ChildrenSupportModule` | `CreateChildrenSupportModuleJob` |
| 22/04/2026 | Mer | 05h00 | J+7 sem 2j | ⚙️ CRON hebdo s'exécute, détecte que call2 démarre le 27/04 → programme un SMS pour vendredi 18h | | `SendBeforeCallsMessageJob` |
| 24/04/2026 | Ven | 18h00 | J+7 sem 4j | **SMS avant appel 2 reçu par les parents** | | *programmé le mercredi, envoyé le vendredi* |

> **Deux versions du SMS avant appel 2 :**
> - Appels précédents OK : message standard d'annonce de l'appel à venir
> - Au moins un appel précédent en échec : même message + *"Si elle n'arrive pas à vous parler au téléphone cette fois-ci, le programme va s'arrêter automatiquement :("*
>
> **Beta test** : les familles dont l'appelante est dans `BETA_TEST_CALLERS_EMAIL` reçoivent en plus un lien Calendly : *"Prenez rendez-vous avec elle ici : {CALL2_CALENDLY_LINK}"*

---

### Phase Appel 2

| Date | Jour | Heure | J+ | Événement | BDD |
|------|------|-------|----|-----------|-----|
| **27/04/2026** | **Lun** | — | **J+8 sem** | ✅ **DÉBUT PÉRIODE APPEL 2** — les appelantes commencent à contacter les familles | `Group.call2_start_date` |
| 15/05/2026 | Ven | 03h00 | J+10 sem 4j | **SMS envoyé aux parents pour choisir le module 2** *(voir détail ci-dessous)* | | `SelectModuleJob(module_index=3)` |
| 17/05/2026 | Dim | 06h00 | J+10 sem 6j | **SMS rappel** : dernier appel à choisir le module 2 | | `CheckToSendReminderJob` |
| **17/05/2026** | **Dim** | — | **J+10 sem 6j** | 🔴 **FIN PÉRIODE APPEL 2** / **Deadline choix module 2 par les parents** | `Group.call2_end_date` |

> **SMS choix module 2 (15/05) — points clés :**
> - Envoyé **uniquement aux familles dont `call2_status` est `KO`, `Ne pas appeler` ou `Non terminé`** au moment de l'envoi. Les familles jointes pendant l'appel choisissent leur module *pendant l'appel*.
> - Message : *"Cliquez sur le lien pour choisir votre prochain thème pour [ENFANT] et recevoir un nouveau livre. Dans 2 jours, nous choisirons à votre place !"*
> - Lien valide **2 jours** (vs. 3 jours pour les modules suivants).

---

### Clôture Appel 2 & Envoi Module 2

| Date | Jour | Heure | J+ | Événement | BDD | Job |
|------|------|-------|----|-----------|-----|-----|
| 18/05/2026 | Lun | 02h00 | J+11 sem | Statut appel 2 assigné par défaut *(voir logique ci-dessous)* | `call2_status` | `AssignDefaultCallStatusJob(2)` |
| 18/05/2026 | Lun | 02h00 | J+11 sem | ⚠️ **Décrochage automatique** éventuel *(voir logique ci-dessous)* | `Child.group_status = disengaged` | → `ChildrenDisengagementService(2)` |
| 18/05/2026 | Lun | 03h00 | J+11 sem | **Auto-sélection du module 2** si les parents n'ont pas choisi | `ChildrenSupportModule.support_module_id` | `SelectDefaultSupportModuleJob` |
| 18/05/2026 | Lun | 04h00 | J+11 sem | Tâche admin créée si des modules sont encore manquants | | `VerifyChosenModulesTaskJob` |
| 22/05/2026 | Ven | 03h00 | J+11 sem 4j | Préparation de l'envoi du module 2 (SMS programmés, livres sauvegardés) | `Group.support_module_programmed += 1` | `ProgramSupportModuleSmsJob` |
| **25/05/2026** | **Lun** | — | **J+12 sem** | ✅ **Module 2 envoyé aux familles** | `support_module_sent_dates[3]` | — |

> **Logique d'assignation du statut appel 2 (spécifique, différente des autres appels) :**
> → **KO** si `call2_notes` vide ET `call2_duration` vide ET aucun module sélectionné
> → **OK** dans tous les autres cas
>
> **Logique de décrochage automatique :**
> → Famille décrochée si `call2_status` est `KO`, `Ne pas appeler` ou `Numéro erroné` **ET** que `call0_status` ou `call1_status` était également en échec
> → Bloqué si `call2_avoid_disengagement_date` est renseigné sur la fiche de suivi

---

## Formules de calcul (à partir de `started_at`)

| Événement | Formule |
|-----------|---------|
| Module 0 envoyé | `started_at` |
| Module 1 envoyé | `started_at + 4.weeks` |
| `call2_start_date` | `started_at + 56.days` (= 8 semaines) |
| `call2_end_date` | `started_at + 76.days` (= 10 sem 6j) |
| Calcul modules disponibles (module 2) | `started_at + 6.weeks` |
| Vérification listes disponibles | `started_at + 7.weeks - 4.days` |
| Création ChildrenSupportModule module 2 | `started_at + 7.weeks + 2.days` |
| SMS avant appel 2 (envoi) | Vendredi avant `call2_start_date` à 18h (via CRON mercredi) |
| SMS choix module 2 | `(started_at + 11.weeks).prev_occurring(:friday)` |
| Reminder choix module 2 | SMS choix + 2 jours à 6h |
| Assignation statut appel 2 / Décrochage | `started_at + 11.weeks` à `hour-1` |
| Auto-sélection module 2 | `(started_at + 10.weeks).next_occurring(:monday)` à `hour` |
| Vérification modules choisis | idem auto-sélection à `hour+1` |
| Préparation envoi module 2 | `started_at + 12.weeks - 3.days` |
| Module 2 envoyé | `started_at + 12.weeks` |

> `hour = (started_at.month % 10).clamp(1, 8)` — ex. mars → 3, octobre → 8
