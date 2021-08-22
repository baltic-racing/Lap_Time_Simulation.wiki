== Übersicht ==


=== Bedienung ===

* [[#GitHub|Installieren]]
* Setup erstellen
* Simulation starten
* Daten auswerten


=== Programmierung ===

* [[#Übersicht der Dateien und Funktionen|Übersicht der Dateien und Funktionen]]
* [[#Hinzufügen neuer Variablen|Hinzufügen neuer Variablen]]
* Erstellen neuer Plots
* Streckengenerierung


=== GitHub ===

Der aktuelle Sourcecode sowie die neusten Installer der Simulation lassen sich direkt von GitHub unter folgendem Link herunterladen: [https://github.com/baltic-racing/Lap_Time_Simulation Laptime Simulation GitHub].
Es kann entweder der Installer genutzt werden, um die Rundenzeit Simulation auf einfache weise direkt zu installieren oder es kann der Programmcode gedownloadet werden, um beispielsweise direkt Veränderungen am Code vorzunehmen und einige besondere Features zu nutzen.
Wenn der Installer genutzt wird ist keine Installation von Matlab notwendig ansonsten muss Matlab mit einigen Erweiterungen installiert sein, um die Simulation auszuführen.

<br>Notwendige Matlab Add-ons:

* Curve Fitting Toolbox -> Streckengenerierung
* Mapping Toolbox -> Streckengenerierung
* Simulink -> Datenanalyse

Eine einfache Möglichkeit über neue Features informiert zu bleiben bietet das Wochenupdate, welches unter dem folgenden Link zu erreichen ist [https://hochschulestralsundde-my.sharepoint.com/:w:/g/personal/racing_hochschule-stralsund_de/EWT1kDvSA0RBt-WC8mDQciYBJrAmHY1KO04tbeP0GFqoDQ?e=pslaXW Wochenupdate].

=== Übersicht der Dateien und Funktionen ===

{| class="wikitable sortable"
|+ Dateien
|-
! Dateiname !! Dateityp !! class="unsortable" |Beschreibung
|-
| [[#Accumulator.mlapp | Accumulator.mlapp]] || Matlab App || App zum Setup der Parameter der HV-Batterie
|-
| [[#Aerodynamik.mlapp | Aerodynamik.mlapp]] || Matlab App || App zum Setup der Parameter der Aerodynamik des Rennfahrzeuges
|-
| [[#Chassis.mlapp | Chassis.mlapp]] || Matlab App || App zum Setup der Parameter des Chassis des Rennfahrzeuges
|-
| [[#Drivetrain.mlapp | Drivetrain.mlapp]] || Matlab App || App zum Setup der Parameter des Antriebsstranges des Rennfahrzeuges
|-
| [[#Environment.mlapp | Environment.mlapp]] || Matlab App || App zum Setup der Umgebungsparameter des Rennfahrzeuges
|-
| [[#laptime_Simulation_GUI.mlapp | laptime_Simulation_GUI.mlapp]] || Matlab App || Hauptapp der Simulation
|-
| plotAeroData.m || Matlab Code || Script zum Erstellen der Plots für die Aerodynamik Setup App
|-
| plotGearboxData.m || Matlab Code || Script zum Erstellen der Plots für das Getriebe in der Drivetrain App
|-
| PlotResults.m || Matlab Code || App zum Plotten verschiedener Plots aus den Ergebnisdateien
|-
| PlotSensitvity.m || Matlab Code || App zum Plotten der Ergebnisse aus Sensitivitätsanalysen
|-
| [[#Suspension.mlapp | Suspension.mlapp]] || Matlab App || App zum Setup der Parameter des Fahrwerks des Rennfahrzeuges
|-
| [[#TelemetryConverter.mlapp | TelemetryConverter.mlapp]] || Matlab App || App zur Umwandlung von Telemetriedaten und zur Generierung von Strecken
|-
| [[#TrackAnalyzer.mlapp | TrackAnalyzer.mlapp]] || Matlab App || App zur Analyse von Ergebnissen insbesondere der Rennstrecke
|-
| [[#TrackManager.mlapp | TrackManager.mlapp]] || Matlab App || App zum Verwalten der Rennstrecken, der Simulation
|-
| Tracks.mat || Matlab Data || Enthält Informationen über die verfügbaren Strecken der Simulation
|-
| writeToLogfile.m || Matlab Code || Script zum Erstellen der Logfiles
|}

==== Variablen Verzeichnis ====
{| class="wikitable sortable"
|+ Variablen
|-
! Variablenname !! Einheit !! class="unsortable" |Beschreibung
|-
| aero_pv || [-] || Anteil der aerodynamischen Last auf der Vorderachse
|-
| aero_ph || [-] || Anteil der aerodynamischen Last auf der Hinterachse
|-
| A || [m²] || Stirnfläche des Rennwagens
|-
| c_w || [-] || Strömungswiderstandskoeffizient
|-
| c_l || [-] || Auftriebsbeiwert
|-
| c_d_DRS || [-] || Strömungswiderstandskoeffizient bei aktiviertem DRS
|-
| capacity_singlecell || [Wh] || Kapazität einer einzelnen Zelle
|-
| capacaty_accumulator || [Wh] || Gesamt Kapazität des HV-Akkus
|-
| downforce_multiplier || [-] || Multiplikator für die erzielte aerodynamische Anpresskraft (Standard = 1)
|-
| DRS || [-] || Status des DRS ein (1) aus (0)
|-
| drivetrain_eff || [-] || Effizienz des Antriebsstrangs (Kette bzw. Getriebe usw.) 
|-
| eta_inv || [-] || Effizienz des Inverters
|-
| Energy_i || [kWh] || Gesamt Kapazität des HV-Akkus
|-
| FG || [N] || Gewichtskraft des Rennwagens (m*g)
|-
| FB || [N] || Maximale Bremskraft des Rennwagens
|-
| g || [m/s²] || Erdbeschleunigung (Erde: ~9,81 m/s²)
|-
| gr || [-] || Übersetzungen der jeweiligen Gänge des Getriebes
|-
| GAMMA || [°] || Sturz der Reifen
|-
| h_COG || [mm] || Höhe des Massenschwerpunkts des Rennwagens
|-
| h_COG_balast || [mm] || Höhe des Massenschwerpunktes des zusätzlichen Ballastes
|-
| h_COG_driver || [mm] || Höhe des Schwerpunktes des Fahrers
|-
| i_P || [-] || Primäre Übersetzung
|-
| i_G || [-] || Gesamtübersetzung (Motor zu Rad)
|-
| J_Tire || [kg*m²] || Trägheitsmoment des Reifens um die Drehachse
|-
| k_R || [-] || Rollwiderstandskoeffizient
|-
| lf || [mm] || Distanz Vorderachse zum Massenschwerpunkt
|-
| lr || [mm] || Distanz Hinterachse zum Massenschwerpunkt
|-
| m_tot || [kg] || Gesamte Fahrzeugmasse
|-
| m_balast || [kg] || Masse eines Zusatzbalasts 
|-
| m_driver || [kg] || Masse des Fahrers
|-
| m_ph || [%] || Prozent der statischen Radlast auf der Hinterachse
|-
| M || [Nm] || Array mit Motor Drehmoment Parametern in Abhängigkeit der Drehzahl (siehe n)
|-
| max_power || [W] || Maximale Leistungsabgabe des HV-Akkumulators zum Antriebsstrang (FSG Regeln 80.000 W)
|-
| n || [1/min] || Array mit Motordrehzahlen in Abhängigkeit zum Drehmoment (siehe M)
|-
| num_motors || [-] || Anzahl der Motoren (1, 2 oder 4)
|-
| n_Mmax || [1/min] || Maximale Drehzahl des Motors bzw. der Motoren
|-
| n_shift || [1/min] || Schaltdrehzahl
|-
| n_downshift || [1/min] || Zieldrehzahl zum herunterschalten
|-
| num_gears || [-] || Anzahl der Gänge des Getriebes
|-
| ncells_parallel || [-] || Anzahl der parallelen Zellen des HV-Akkumulators
|-
| number_cells_in_a_row || [-] || Anzahl der Zellen in Reihe des HV-Akkumulators
|-
| p_L || [Pa] || Umgebungsluftdruck
|-
| P || [W] || Vom Motor erzeugte Leistung
|-
| P_Mmax || [W] || Maximale Motorleistung
|-
| ptype || [-] || Typ des Antriebsstranges (0=Verbrenner, 1=Elektrisch)
|-
| p_infl || [Pa] || Reifenluftdruck
|-
| R_L || [J/kg*K] || Gaskonstante der Luft (287 J/kg*K)
|-
| rho_L || [kg/m³] || Luftdichte
|-
| track || [mm] || Spurweite (Vorne und hinten)
|-
| thetaV_X || [kg*m²] || Trägheitsmoment des Fahrzeugs um die x-Achse
|-
| thetaV_Y || [kg*m²] || Trägheitsmoment des Fahrzeugs um die y-Achse
|-
| thetaV_Z || [kg*m²] || Trägheitsmoment des Fahrzeugs um die z-Achse
|-
| t_L || [°C] || Lufttemperatur
|-
| trq_multiplier || [-] || Multiplikator für das Motordrehmoment
|-
| t_shift || [s] || Schaltzeit
|-
| V_i || [V] || Spannung des HV-Akkumulators
|-
| wheelbase || [mm] || Radstand
|-
| x_COG || [mm] || x-Koordinate des Massenschwerpunkts in der CAD
|-
| x_vA || [mm] || x-Koordinate der Frontachse in der CAD
|-
| x_COP || [mm] || x-Koordinate des Druckzentrums in der CAD
|-
| z_chaindrive || [-] || Anzahl der Zähne des Kettenblatts
|-
| z_pinion || [-] || Anzahl der Zähne des Ritzels
|}

=== Hinzufügen neuer Variablen ===

==== Hinzufügen einer Variable in der GUI: ====

Beispiel für den Auftriebsbeiwert:

<br>1. Hinzufügen in [[#laptime_Simulation_GUI.mlapp | laptime_Simulation_GUI.mlapp]] in den public properties:
<br>Der Wert wird dabei in diesem Fall mit 3 vorinitialisiert
<pre>
properties (Access = public)
        c_l = 3;
end
</pre>
2. Die Variable ist nun nutzbar mit app.Variablenname

3. Variablen die in der Simulation genutzt werden sollen (Vehiclesim_Endurance_GUI_Version.m) müssen im Setup gespeichert und wieder geladen werden 
<br>-> function SaveButtonPushed, function LoadButtonPushed

<pre>
function SaveButtonPushed(app, event)
        setup.c_l = app.c_l;
end
</pre>

<pre>
function LoadButtonPushed(app, event)
        app.c_l = setup.c_l;   
end                              
</pre>

Soll die Variable auch als Variable für eine Sensitivitätsanalyse nutzbar sein, muss die Variable zu "sensitvityData" und hinzugefügt werden. Diese Variable lässt sich in der StartupFcn finden.
<br>Dabei ist zu beachten das die Liste automatisch sortiert wird und damit die neue Variable einfach an das Ende angefügt werden kann. 

<pre>
function startupFcn(app)
     sensitvityData = {... ,'c_l'};
     DropDownData = [... 6];
end
</pre>

==== Hinzufügen einer Variable in der Simulation: ====

Die zum Setup hinzugefügten Variablen können nun in der Simulation genutzt werden. Dies wird wieder am Beispiel des Auftriebsbeiwert erklärt. 
<br>1. Um die Variable zu nutzen muss diese mit dem prefix setup. aufgerufen werden:

<pre>
c_l = setup.c_l;                                    % [-] cl value 
</pre>

<br>Soll die Variable auch als Variable für eine Sensitivitätsanalyse nutzbar sein, muss die Variable zum switch für die erste sowie die zweite SensitivityID hinzgefügt werden:

<pre>
switch sensitivityID
...
    case 6
        c_l = minValue + stepSize*(steps1-1);
...
end
</pre>

<pre>
switch sensitivityID2
...
    case 6
        c_l = minValue2 + stepSize2*(steps2-1);
...
end
</pre>

==== Hinzufügen einer Variable zum Ergebnis ====

Um Variablen der Ergebnisdatei hinzuzufügen, reicht es bereits aus eine Zeile zum Ende der beiden For Schleifen der Sensitivitätsanalyse zu erstellen:

<code>result.c_l(:,steps) = c_l(:);</code>

==== Hinzufügen der Variablen zum Wiki ====
'''Alle Variablen sind außerdem unbedingt zur [[#Variablen Verzeichnis | Liste der Variablen]] im Wiki hinzuzufügen!'''

=== GUI Anwendungen ===

==== Accumulator.mlapp ====
[[Datei:AccumulatorGUI.png|ohne|miniatur|339x339px|GUI zum Einstellen der Parameter der HV-Batterie]]

==== Aerodynamik.mlapp ====
[[Datei:AerodynamicsGUI.png|ohne|miniatur|GUI zum Einstellen der Parameter der Aerodynamik|500x500px]]

==== Chassis.mlapp ====
[[Datei:ChassisGUI.png|ohne|miniatur|500x500px|GUI zum Einstellen der Parameter des Chassis]]

==== Drivetrain.mlapp ====
[[Datei:DrivetrainSetupGUI.png|ohne|miniatur|500x500px|GUI zum Einstellen der Parameter des Antriebsstranges]]

==== Environment.mlapp ====
[[Datei:EnvironmentGUI.png|ohne|miniatur|306x306px|GUI zum Einstellen der Umwelteinflüsse]]

==== laptime_Simulation_GUI.mlapp ====

===== Startseite =====
[[Datei:LaptimeSimulationGUI 001.png|ohne|miniatur|Laptime Simulation GUI Seite 1|506x506px]]
Die erste Seite der Laptime Simulation GUI enthält grundlegende Informationen zur Nutzung der Simulation und beinhaltet weitere Links zu relevanten Quellen. Außerdem ist ein Update log finden, in welchem die größten Änderungen zwischen den einzelnen Versionen aufgeführt sind.

===== Fahrzeugsetup Seite =====
[[Datei:LaptimeSimulationGUI 002.png|ohne|miniatur|Laptime Simulation GUI Seite 2|505x505px]]
Die zweite Seite enthält alle Möglichkeiten, um ein Setup zu laden oder zu erstellen. Es kann dabei entweder ein Setup über die Schaltfläche "Load" geladen werden oder mit der Schaltfläche "Save" gespeichert werden. Ein geladenes Setup kann danach mit den weiteren Anwendungen weiter angepasst werden oder es kann ein komplett neues Setup erstellt werden, indem die Voreinstellungen editiert werden. Eine schnelle Möglichkeit zwischen Presets zu wechseln bieten dabei die "Setup Presets" auf der rechten Seite der Anwendung.

===== Simulationssetup Seite =====
[[Datei:LaptimeSimulationGUI 003.png|ohne|miniatur|Laptime Simulation GUI Seite 3|505x505px]]
Auf der dritten Seite wird die Simulation gestartet. Dabei muss zuerst eine Strecke bestimmt werden. Danach wird die Disziplin gewählt. Die Strecken lassen sich dabei über die App <nowiki>[[#Track Manager | Track Manager]]</nowiki> verwalten. Diese App kann einfach über die Schaltfläche gestartet werden. Wenn die Strecken mit dem <nowiki>[[#Track Manager | Track Manager]]</nowiki> bearbeitet wurden, ist es nun notwendig die Strecken mit der Schaltfläche "Update Tracks" zu aktualisieren.

Nach der Auswahl der Strecke und der Disziplin ist es möglich Parameter für eine Sensitivitätsanalyse zu bestimmen. Damit ist es möglich bis zu zwei Variablen während der Laufzeit des Programmes zu verändern. Dabei wird ein neuer Startwert mit "min" für die Variablen festgelegt, welcher die Variable aus dem Setup überschreibt. Die "Step Size" zu deutsch Schrittweite bestimmt dabei um welche Größe sich die jeweiligen Variablen bei einer Iteration verändern sollen. "Num Steps" bestimmt die Anzahl an Schritten die das Programm ausführen soll. Bei einer 1 wird das Programm nur einmal ausgeführt (die Variablen werden nicht verändert). Bei einer zwei wird das Programm zweimal ausgeführt bzw. viermal ausgeführt, wenn zwei Variablen gewählt wurden. Dadurch ist bei der Auswahl der Schrittweite große Vorsicht zu nutzen, da die Rechenzeit und die Größe der Ergebnisdatei schnell enorm ansteigt.

Nachdem auswählen aller Parameter kann ausgewählt werden, ob die Simulation Status Meldungen ausgeben soll und ob Zellendaten gespeichert werden sollen. Dabei ist zu beachten, dass die Rechenzeit durch die Ausgabe von Status Meldungen insbesondere bei langen Sensitivitätsanalysen linear zunimmt und die Rechenzeit somit deutlich zunimmt. Durch die Aufzeichnung von Batterie Daten nimmt außerdem die Größe der Ergebnisdateien deutlich zu.

Durch die Schaltfläche "Start Simulation" kann die Rundenzeitsimulation gestartet werden. Nach dem Betätigen der Schaltfläche erfolgt eine Aufforderung eine Setup Datei auszuwählen. Diese Datei muss zuerst mit Hilfe der zweiten Seite der "Laptime Simulation GUI" erstellt werden. Dabei ist zu beachten das jede Änderung im Car Setup manuell gespeichert werden muss und nur die Daten aus der CarSetup.mat Datei genutzt werden und nicht die Werte aus den Setup Apps.

===== Ergebnis Seite =====
[[Datei:LaptimeSimulationGUI 004.png|ohne|miniatur|Laptime Simulation GUI Seite 4|506x506px]]
Die vierte Seite dient der Auswertung der Simulation. Dabei können bis zu zwei verschiedene Ergebnis Dateien geladen werden. Diese Dateien sind dabei immer dadurch erkennbar, das sie denselben Namen wie das Setup besitzen, aber über das angehängte Wort "_result" verfügen. Die wichtigsten Informationen der Dateien werden dabei direkt in den jeweiligen Textboxen angezeigt und miteinander verglichen. Das Laden der Ergebnisdateien erfolgt dabei genauso, wie das Laden der Setup Dateien.

Aus diesen Daten können nun verschiedene Plots erstellt werden. Dafür kann die Box "Plot Results" genutzt werden. Falls eine Sensitivitätsanalyse Ausgewertet werden soll ist die Box "Sensitivity Analysis" zu nutzen, wobei empfehlenswerter weise immer die Zeit als letzte Achse genutzt werden sollte. Falls ein dreidimensionaler Plot erstellt werden soll, sollten für die x und y-Auflösung die jeweiligen Schrittweiten aus dem Simulationssetup als Anfangswerte genutzt werden.
Mit der Box "Compare Runs" können zwei verschiedene Ergebnis Dateien miteinander verglichen werden.

Neben den vorgefertigten Plots bietet die Ergebnisseite auch die Möglichkeit Setup Daten anzuzeigen und Datensätze für den Simulink Data Inspector zu generieren. Dafür wird, wenn gewünscht ein Name ausgewählt und die Schaltfläche zum Generieren der Daten für die erste bzw. für die zweite Ergebnisdatei ausgewählt. Der Simulink Data Inspector kann durch technische Gründe nur genutzt werden, wenn die Simulation aus Matlab heraus gestartet wird.    

==== Suspension.mlapp ====
[[Datei:SuspensionGUI.png|ohne|miniatur|659x659px|GUI zum Einstellen der Parameter des Fahrwerks]]
Die Suspension GUI bietet Möglichkeiten zum Einstellen der Fahrwerksparameter des Rennwagens. Die Eingaben werden dabei durch das Betätigen der Schaltfläche "Save" gespeichert werden. Wenn die Eingaben noch nicht gespeichert wurden lassen sich diese auch noch mit der Schaltfläche "Reset" zurücksetzen.

==== TelemetryConverter.mlapp ====
[[Datei:TelemetryConverter.png|ohne|miniatur|500x500px|GUI zum Konvertieren von Telemetrie Daten und zur Generierung von Strecken]]

Der Telemetrie Konverter erlaubt das Umwandeln von .CSV Daten von RaceStudio in Dateien, welche im Simulink Data Inspector genutzt werden können, sowie die Generierung von Strecken aus GPS Daten.

Um diese Funktionen zu nutzen, muss erst der Start sowie der Endpunkt angepasst werden, bis die abgebildete Strecke dem gewünschten Abschnitt entspricht. Danach muss die Einheit der Entfernung entweder auf Kilometer oder Meter eingestellt werden, je nachdem welches Format in den geladenen Daten genutzt wurde. Im Anschluss kann die Funktion "Generate Track" genutzt werden, um die Strecke zu generieren. Um den Verlauf des Kurvenradius zu glätten, kann dabei ein Filter konfiguriert werden.

Die Strecke kann nun gespeichert werden und über den [[#TrackManager.mlapp | Track Manager]] zur Simulation hinzugefügt werden.

==== TrackAnalyzer.mlapp ====
[[Datei:TrackAnalyzerGUI.png|ohne|miniatur|500x500px|GUI zum Analysieren von Strecken und zur Ergebnisauswertung]]

==== TrackManager.mlapp ====
[[Datei:TrackManagerGUI.png|ohne|miniatur|500x500px|GUI zum Verwalten der in der Simulation genutzten Strecken]]

Der Track Manager ermöglicht das einfache Verwalten von Strecken in der Rundenzeitsimulation.
Strecken können über die Nutzung der Schaltfläche "Add Track" hinzugefügt werden. Es öffnet sich ein Dateibrowser in dem die Strecke ausgewählt wird. Nach dem auswählen der Strecke und dem Bestätigen können nun noch einige Parameter, wie der Name der Strecke und der Typ der Strecke angepasst werden.

Nicht mehr benötigte Strecken lassen sich löschen, indem die Position des Eintrags in der Liste in das Feld "Row" eingegeben wird und die Schaltfläche "Remove Track" betätigt wird.

Bei den Parametern im Track Manager handelt es sich um die folgenden:
{| class="wikitable sortable"
|+ Parameter
|-
! Parameter !! Einheit !! class="unsortable" |Beschreibung
|-
| Track Name || String || Name der Strecke (Wird unteranderem im [[#Simulationssetup Seite|Simulation Setup]] genutzt
|-
| Length || [m] || Länge der Strecke
|-
| Data points || [-] || Anzahl der Datenpunkte der Strecke
|-
| isEnduranceTrack || [-] || Bestimmt, ob es sich bei der Strecke um eine für Endurance nutzbare Strecke handelt (0 = false, 1 = true = Endurance Strecke)
|-
| EnduranceLaps || [-] || Anzahl der Runden für ein komplettes Endurance
|-
| StartingSpeed || [m/s] || Start Geschwindigkeit für die Simulation
|-
| Filename || String || Name der .mat Datei (Verweis auf die Strecken Datei)
|}
