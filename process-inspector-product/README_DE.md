# Verarbeitet Inspektor

#Axon EfeusArbeitsgang Inspektor ist ein Tool jener erlaubt du zu prophezeien
den Abschluss von einem Fall. Die Vorhersage ist gegründet auf den
#voreingestellt #Dauer für Tasks verarbeitet herein #ein workflow. Dieser
Vorgabe Task #Dauer müssen sein konfiguriert manuell.

(1) Konfiguriert die #voreingestellt Dauer von die von den Tasks involvierten
direkt dabei modellieren.\
(2) Schafft eine Liste von alle Tasks dabei und ihr prophezeit Abschluss
datiert.

## Setup

In dem Projekt, du zufügen nur die Kolonie herein eure pom.xml Und rufen
öffentlich APIs

**1. Füg zu Kolonie**
```XML
<dependency>
		<groupId>com.axonivy.utils.process.inspector</groupId>
		<artifactId>process-inspector</artifactId>
		<version>${process.inspector.version}</version>
	</dependency>
```
**2. Ruf den Erbauer zu setzen einige einfache Auskunft. Jede Instanz von den
Arbeitsgang Inspektor sollte von eins spezifisches Arbeitsgang Model kümmern.
Hier können wir lagern einige persönliche Auskunft (#z.B. vereinfacht
modelliert) in der Instanz und #wiederbenutzen ihm für verschieden Berechnungen
auf diesem Objekt.**
```java
/** 
	 * @param process - The process that should be analyzed.	 
	 */
	public AdvancedProcessInspector(Process process)
```
**3. Du kannst #benutzerdefiniert die Arbeitsgang Strömung oder beschäftigen
Dauer**
```java
/**
	 * This method can be used to override configured path taken after an alternative gateway.
	 * @param processFlowOverrides
	 * key: element ID + task identifier (for support of callable sub-processes, we also need to add the path of parent elements. However, not needed in first versions.)
	 * value: chosen output PID
	 * @return
	 */
	public ProcessInspector setProcessFlowOverrides(HashMap<String, String> processFlowOverrides)

	/**
	 * This method can be used to override configured task duration of the model by own values.
	 * @param durationOverrides
	 * key: element ID + task identifier (for support of callable sub-processes, we also need to add the path of parent elements. However, not needed in first versions.)
	 * value: new duration
	 * @return
	 */
	public ProcessInspector setDurationOverrides(HashMap<String, Duration> durationOverrides)

	/**
	 * Disabled by default.
	 * If this option is enabled, the Process Inspector will also add all alternative elements to the result.
	 * This option will affect findTasksOnPath as well as findAllTasks method. Both methods will traverse the process as usual.
	 * When it bypasses an alternative element, it will be added to the result list.
	 */
	public void enableDescribeAlternativeElements()
	public void disableDescribeAlternativeElements()
```
**4. Du kannst rufen `findAllTasks`, `findTasksOnPath`,
`calculateWorstCaseDuration` `calculateDurationOfPath` zu analysieren euren
Arbeitsgang.**
```java
/**
	 * Return a list of all tasks in the process which can be reached from the starting element.
	 * @param startAtElement - Element where we start traversing the process
	 * @param useCase - Use case that should be used to read duration values. Durations will be set to 0 in case not provided.
	 * If it is null, it will get first duration configure line
	 * @param flowName - Tag name we want to follow at alternative gateways.
	 * @throws Exception
	 */
	public List<? extends DetectedElement> findAllTasks(BaseElement startAtElement, Enum<?> useCase) throws Exception

	/**
	 * Return a list of all tasks which are created when process follows the tagged flow. Uses the flow name set in the constructor.
	 * @param startAtElement - Element where we start traversing the process
	 * @param useCase - Use case that should be used to read duration values. Durations will be set to 0 in case not provided.
	 * If it is null, it will get first duration configure line
	 * @param flowName - Tag name we want to follow at alternative gateways.
	 * @throws Exception
	 */
	public List<? extends DetectedElement> findTasksOnPath(BaseElement startAtElement, Enum<?> useCase, String flowName) throws Exception

	/**
	 * This method can be used to calculate expected worst case duration from a starting point in a process until all task are done and end of process is reached.
	 * In case of parallel process flows, it will always use the “critical path” (which means path with longer duration).
	 * @param startElement - Element where we start traversing the process
	 * @param useCase - Use case that should be used to read duration values. Durations will be set to 0 in case not provided.
	 * If it is null, it will get first duration configure line
	 * @param flowName - Tag name we want to follow at alternative gateways.
	 * @throws Exception
	 */
	public Duration calculateWorstCaseDuration(BaseElement startElement, Enum<?> useCase) throws Exception

	/**
	 * This method can be used to calculate expected duration from a starting point
	 * using a named flow or default flow. For parallel segments of the process, it
	 * will still use the “critical path” (same logic like worst case duration).
	 * 
	 * @param startElement - Element where we start traversing the process
	 * @param useCase      - Use case that should be used to read duration values.
	 *                     Durations will be set to 0 in case not provided.
	 * @return
	 * @throws Exception
	 */
	 public Duration calculateDurationOfPath(BaseElement startElement, Enum<?> useCase, String flowName) throws Exception;
```

### Beispiel

- Jetzt wollen wir #einüben Wie den Arbeitsgang zu analysieren unten mit einigen
  Szenarios. ![Verarbeiten-Inspektor-Demo](images/exampleWorkflow.png)

**1. Wie zu analysieren das workflow gründen auf den Strömung Namen {extern} mit
benutzen Fall BIGPROJECT?**
```java
// We create a new process inspector with UseCase.BIGPROJECT and flowName is "external"
	var processInspector = new AdvancedProcessInspector(process);	
	public List<DetectedElement> detectedTasks = processInspector.findTasksOnPath(start, UseCase.BIGPROJECT, "external");

	// The result is list of task on path: Task A -> Task D -> Task1A -> Task K -> Task1B -> Task G -> Task F
	// At the alternative, the path taken is base on the flow name or default path (the condition is empty)  
	// The task's duration will base on the configuration BIGPROJECT. So duration Task A is 5 hours
```

**2. Wie zu analysieren das workflow gründen auf die Arbeitsgang Strömung
Überbrückung?**
```java
// We create a new process inspector with flowName is null.
	// Basically, the path taken after alternative will base on default path. But we will override it by setProcessFlowOverrides API
	var processInspector = new AdvancedProcessInspector(process);
	var flowOverrides = new HashMap<String, String>();
	flowOverrides.put("18E180A64355D4D9-f4", "18E180A64355D4D9-f13"); //alter1 -> sequence flow {internal}\n{external}\n{mixed}
	flowOverrides.put("18E180A64355D4D9-f12", "18E180A64355D4D9-f14"); //int/ext? -> sequence flow {internal}
	processInspector.setProcessFlowOverrides(flowOverrides);

	public List<DetectedElement> detectedTasks = processInspector.findTasksOnPath(start, null, null);

	// The result is list of task on path: Task A -> Task C
```

## Demo

- Wählt aus den Arbeitsgang und einige Konfiguration #welche braucht für eure
  Auswertung
  ![Verarbeiten-Inspektor-Demo](images/advancedProcessInspectorSelectionDemo.png)
- Treffen das **Rennen** #zuknöpfen zu bekommen das Auswertung Resultat
  ![Verarbeiten-Inspektor-Demo](images/advancedProcessInspectorResultDemo.png)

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
