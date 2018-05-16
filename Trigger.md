## Trigger
<br>
### Beschreibung
Dies ist die Grundlegende Klasse _Trigger_ von welcher alle im Projekt verwendeten Trigger-Klassen erben. Diese Klasse wird nicht direkt verwendet sondern ausschließlich als Grundlage für verwendbare Trigger.<br>

### Globale Variablen
* triggerType, string **Protected**
Speichert den Typ des Triggers als String

### Public Methoden
* Interact, virtual void
Wird in Kindern aufgerufen um die Interaktion des Triggers zu starten
* GetTriggerType, string
Wird verwendet um den Triggertyp als String zurückzugeben