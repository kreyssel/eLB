# NFC Interaktion Workflow

## Workflow Bestätigung

```mermaid
---
config:
  theme: redux-color
---
sequenceDiagram
    autonumber
    actor LER as Leistungerbringer
    participant LER_APP as Leistungserbringer App
    participant LER_BE as Leistungserbringer Backend
    actor VRS as Versicherter
    participant KK_APP as Krankenkassen NFC App
    participant KK_BE as Krankenkassen NFC Backend
    participant BS as eLB<br>Bestätigungssystem
    participant POPP as TI<br>PoPP-Service


    LER->>LER_APP: Erklärt Leistung für erbracht
    LER_APP->>LER_BE: Übermittlung Leistungsdaten
    LER_BE->>LER_BE: Speichert Leistungsdaten und<br>generiert Bestätigungsanfrage
    LER_BE->>BS: Stellt Bestätigungsanfrage OHNE Versichertenbezug aber mit Leistungsdaten ein
    BS-->>LER_BE: Rückmeldung mit DeepLink inkl. Anfrage ID für GKV NFC App
    LER_BE->>LER_APP: Pusht Krankenkassen DeepLink<br>inkl. Anfrage ID für GKV NFC App
    LER_APP->>KK_APP: Ruft per DeepLink GKV NFC App auf<br>Link enthält auch Leistungserbringer Callback-DeepLink 
    KK_APP->>KK_BE: Bestätigungsanfrage mit Anfrage ID abrufen
    KK_BE->>BS: Bestätigungsanfrage abrufen
    BS-->>KK_BE: Daten der Bestätigungsanfrage
    KK_BE-->>KK_APP: Daten der Bestätigungsanfrage
    KK_APP->>KK_APP: Zeigt Teilnahmebedingungen und<br>Leistungsdaten an
    VRS-->>KK_APP: Nimmt Teilnahmebedingungen und<br>Leistungsdaten wahr<br>gibt CAN ein und<br>hält eGK an Device
    KK_APP->>KK_APP: Liest Infos aus eGK aus
    KK_APP->>KK_BE: Abruf PoPP-Token inkl. Anfrage ID
    KK_BE->>POPP: Abruf PoPP-Token
    POPP-->>KK_BE: Bereitstellung PoPP-Token
    KK_BE->>BS: Bestätigung inkl. PoPP-Token übermitteln
    BS->>BS: PoPP-Token prüfen 
    BS->>BS: Aus Bestätigungsanfrage und eKVNR des<br>PoPP-Token ein Bestätigungsobjekt mit Anfrage ID erstellen
    BS-->>KK_BE: Rückmeldung
    KK_BE-->>KK_APP: Rückmeldung
    KK_APP->>LER_APP: Leistungserbringer App per Callback-DeepLink aufrufen
    LER_APP->>LER_BE: Bestätigung per Anfrage ID<br>aus Callback-DeepLink abrufen
    LER_BE->>BS: Bestätigung abrufen
    BS-->>LER_BE: Bestätigung übermitteln
    LER_BE->>LER_BE: Bestätigung speichern
    LER_BE-->>LER_APP: Bestätigung übermitteln
    LER_APP->>LER_APP: Info zu erfolgreicher<br>Bestätigung anzeigen
    LER-->>LER_APP: Nimmt erfolgreiche Bestätigung wahr
```
