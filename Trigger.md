[Zurück](https://github.com/FSpitzner/Breakout/wiki/Code-Dokumentation)
## Trigger

### Beschreibung
Dies ist die grundlegende Klasse _Trigger_ von welcher alle im Projekt verwendeten Trigger-Klassen erben. Diese Klasse wird nicht direkt verwendet sondern dient ausschließlich als Grundlage für verwendbare Trigger.<br>

### Globale Variablen
* triggerType, string **Protected**<br>
Speichert den Typ des Triggers als String

### Public Methoden
* Interact, virtual void<br>
Wird in Kindern aufgerufen um die Interaktion des Triggers zu starten
* GetTriggerType, string<br>
Wird verwendet um den Triggertyp als String zurückzugeben