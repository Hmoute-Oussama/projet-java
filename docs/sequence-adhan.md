# Séquence d’appel de l’Adhan

Le diagramme interactif est disponible dans [sequence-adhan.html](sequence-adhan.html).

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler as PrayerScheduler
    participant Controller as AppController
    participant Audio as AudioService

    Scheduler->>Controller: onAdhan(prayer)
    Note right of Scheduler: Déclenché à l’heure de prière si l’Adhan n’a pas déjà été signalé.
    Controller->>Audio: play(ADHAN ou ADHAN_FAJR, prayer)
    Note over Controller,Audio: AppController vérifie que l’Adhan est activé. Fajr utilise ADHAN_FAJR. AudioService met la lecture en file sur son exécuteur en arrière-plan.
```
