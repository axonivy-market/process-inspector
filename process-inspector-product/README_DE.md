# Prozess Inspektor

Axon Ivy's Prozess Inspektor ist ein Tool, mit dem du die Fertigstellung eines Cases vorhersagen kannst. Die Vorhersage basiert auf den Standard-Dauern der Aufgaben, die in einem Workflow bearbeitet werden. Diese Standard-Dauern der Aufgaben müssen manuell konfiguriert werden.  
  
(1) Konfiguriere die Standarddauer der beteiligten Aufgaben direkt im Prozessmodell.  
(2) Erstelle eine Liste aller Aufgaben im Prozess und deren vorhergesagtem Fertigstellungstermin.

## Setup

Im Projekt fügst du nur die Abhängigkeit in deine pom.xml hinzu und rufst die öffentlichen APIs auf.

**1. Abhängigkeit hinzufügen**
```XML
	<dependency>
		<groupId>com.axonivy.utils.process.inspector</groupId>
		<artifactId>process-inspector</artifactId>
		<version>${process.inspector.version}</version>
	</dependency>
```
**2. Erstelle einen Inspector. Verwende eine Instanz für Berechnungen auf demselben Prozessmodell wieder. Der Prozess und das Startelement werden an jede Analysemethode übergeben.**
```java
	var processInspector = new AdvancedProcessInspector();
```
**3. Du kannst den Prozessfluss oder die Aufgabendauer anpassen**
```java
	/**
	 * Diese Methode kann verwendet werden, um den konfigurierten Pfad nach einem Alternativ-Gateway zu überschreiben.
	 * @param processFlowOverrides
	 * key: Element-ID + Task-Identifier (für die Unterstützung von Callable Sub-Processes müssen wir auch den Pfad der übergeordneten Elemente hinzufügen. In den ersten Versionen jedoch nicht nötig.)
	 * value: gewählte Ausgangs-PID
	 * @return
	 */
	public ProcessInspector setProcessFlowOverrides(Map<String, String> processFlowOverrides)

	/**
	 * Diese Methode kann verwendet werden, um die konfigurierte Aufgabendauer des Modells durch eigene Werte zu überschreiben.
	 * @param durationOverrides
	 * key: ElementTask (ElementTask.createSingle(pid) für eine Aufgabe oder ElementTask.createGateway(pid, taskId) für eine Aufgabe in einem Gateway verwenden)
	 * value: neue Dauer
	 * @return
	 */
	public ProcessInspector setDurationOverrides(Map<ElementTask, Duration> durationOverrides)

	/**
	 * Standardmäßig deaktiviert.
	 * Wenn diese Option aktiviert ist, fügt der Process Inspector auch alle Alternativ-Elemente zum Ergebnis hinzu.
	 * Diese Option wirkt sich auf die Methoden findTasksOnPath und findAllTasks aus. Beide Methoden durchlaufen den Prozess wie gewohnt.
	 * Wenn ein Alternativ-Element umgangen wird, wird es der Ergebnisliste hinzugefügt.
	 */
	public void enableDescribeAlternativeElements()
	public void disableDescribeAlternativeElements()
``` 
**4. Du kannst `findAllTasks`, `findTasksOnPath`, `calculateWorstCaseDuration` und `calculateDurationOfPath` aufrufen, um deinen Prozess zu analysieren.**
```java
	/**
	 * Gibt eine Liste aller Aufgaben im Prozess zurück, die vom Startelement aus erreicht werden können.
	 * @param startAtElement - Element, an dem die Durchquerung des Prozesses beginnt
	 * @param useCase - Use Case, der zum Lesen der Dauerwerte verwendet werden soll. Dauern werden auf 0 gesetzt, falls nichts angegeben ist.
	 * Ist er null, wird die erste konfigurierte Dauerzeile verwendet
	 * @throws Exception
	 */
	public List<DetectedElement> findAllTasks(BaseElement startAtElement, Enum<?> useCase) throws Exception

	/**
	 * Gibt eine Liste aller Aufgaben zurück, die erstellt werden, wenn der Prozess dem markierten Fluss folgt.
	 * @param startAtElement - Element, an dem die Durchquerung des Prozesses beginnt
	 * @param useCase - Use Case, der zum Lesen der Dauerwerte verwendet werden soll. Dauern werden auf 0 gesetzt, falls nichts angegeben ist.
	 * Ist er null, wird die erste konfigurierte Dauerzeile verwendet
	 * @param flowName - Tag-Name, dem wir an Alternativ-Gateways folgen möchten.
	 * @throws Exception
	 */
	public List<DetectedElement> findTasksOnPath(BaseElement startAtElement, Enum<?> useCase, String flowName) throws Exception

	/**
	 * Diese Methode kann verwendet werden, um die erwartete Worst-Case-Dauer von einem Startpunkt im Prozess zu berechnen, bis alle Aufgaben erledigt sind und das Prozessende erreicht ist.
	 * Bei parallelen Prozessflüssen wird immer der „kritische Pfad“ verwendet (also der Pfad mit der längeren Dauer).
	 * @param startElement - Element, an dem die Durchquerung des Prozesses beginnt
	 * @param useCase - Use Case, der zum Lesen der Dauerwerte verwendet werden soll. Dauern werden auf 0 gesetzt, falls nichts angegeben ist.
	 * Ist er null, wird die erste konfigurierte Dauerzeile verwendet
	 * @throws Exception
	 */
	public Duration calculateWorstCaseDuration(BaseElement startElement, Enum<?> useCase) throws Exception

	/**
	 * Diese Methode kann verwendet werden, um die erwartete Dauer von einem Startpunkt aus zu berechnen,
	 * indem ein benannter Fluss oder der Standardfluss verwendet wird. Für parallele Segmente des Prozesses
	 * wird weiterhin der „kritische Pfad“ verwendet (gleiche Logik wie bei der Worst-Case-Dauer).
	 * 
	 * @param startElement - Element, an dem die Durchquerung des Prozesses beginnt
	 * @param useCase      - Use Case, der zum Lesen der Dauerwerte verwendet werden soll.
	 *                     Dauern werden auf 0 gesetzt, falls nichts angegeben ist.
	 * @param flowName     - Tag-Name, dem wir an Alternativ-Gateways folgen möchten.
	 * @return
	 * @throws Exception
	 */
	 public Duration calculateDurationOfPath(BaseElement startElement, Enum<?> useCase, String flowName) throws Exception;
```

### Beispiel

- Jetzt üben wir, wie du den Prozess unten mit einigen Szenarien analysierst.
 ![process-inspector-demo](images/exampleWorkflow.png)
 
**1. Wie analysierst du den Workflow auf Basis des Flow-Namens {external} mit dem Use Case BIGPROJECT?**
```java
	// Wir erstellen einen neuen Process Inspector und verwenden an den Alternativen den flowName "external"
	var processInspector = new AdvancedProcessInspector();
	List<DetectedElement> detectedTasks = processInspector.findTasksOnPath(start, UseCase.BIGPROJECT, "external");
	
	// Das Ergebnis ist die Liste der Aufgaben auf dem Pfad: Task A -> Task D -> Task1A -> Task K -> Task1B -> Task G -> Task F
	// Am Alternativ-Element wird der Pfad anhand des Flow-Namens oder des Standardpfads gewählt (die Bedingung ist leer)  
	// Die Dauer der Aufgabe basiert auf der Konfiguration BIGPROJECT. Also beträgt die Dauer von Task A 5 Stunden
```
	
**2. Wie analysierst du den Workflow auf Basis eines Prozessfluss-Overrides?**
```java
	// Wir erstellen einen neuen Process Inspector und rufen findTasksOnPath mit flowName null auf.
	// Grundsätzlich wird der Pfad nach dem Alternativ-Element anhand des Standardpfads gewählt. Wir überschreiben ihn aber mit der API setProcessFlowOverrides
	var processInspector = new AdvancedProcessInspector();
	var flowOverrides = new HashMap<String, String>();
	flowOverrides.put("18E180A64355D4D9-f4", "18E180A64355D4D9-f13"); //alter1 -> Sequenzfluss {internal}\n{external}\n{mixed}
	flowOverrides.put("18E180A64355D4D9-f12", "18E180A64355D4D9-f14"); //int/ext? -> Sequenzfluss {internal}
	processInspector.setProcessFlowOverrides(flowOverrides);
		
	List<DetectedElement> detectedTasks = processInspector.findTasksOnPath(start, null, null);
	
	// Das Ergebnis ist die Liste der Aufgaben auf dem Pfad: Task A -> Task C	
```

## Demo

- Wähle den Prozess und einige Konfigurationen aus, die für deine Analyse benötigt werden
![process-inspector-demo](images/advancedProcessInspectorSelectionDemo.png)
- Klicke auf den Button **Run**, um das Analyseergebnis zu erhalten
![process-inspector-demo](images/advancedProcessInspectorResultDemo.png)
