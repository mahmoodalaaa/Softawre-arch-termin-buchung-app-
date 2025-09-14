# Terminator Architektur-Dokumentation 

## Inhaltsverzeichnis
1. [Einführung und Ziele](#1-einführung-und-ziele)  
   1.1 [Aufgabenstellung](#11-aufgabenstellung)  
   1.2 [Qualitätsziele](#12-qualitätsziele)  
   1.3 [Stakeholder](#13-stakeholder)  
2. [Randbedingungen](#2-randbedingungen)  
3. [Kontextabgrenzung](#3-kontextabgrenzung)  
4. [Lösungsstrategie](#4-lösungsstrategie)  
5. [Bausteinsicht](#5-bausteinsicht)  
6. [Laufzeitsicht](#6-laufzeitsicht)  
7. [Verteilungssicht](#7-verteilungssicht)  
8. [Querschnittliche Konzepte](#8-querschnittliche-konzepte)  
9. [Architekturentscheidungen](#9-architekturentscheidungen)  
10. [Qualitätsanforderungen](#10-qualitätsanforderungen)  
11. [Risiken und technische Schulden](#11-risiken-und-technische-schulden)  
12. [Glossar](#12-glossar) 
13. [Ehrenwörtliche Erklärung](#ehrenwörtliche-erklärung) 

---
> **Hinweis:**
Dies ist eine Gruppenarbeit, die folgendermassen eingeteilt wurde: Sami-Can Durademir war für die Mobile App, Mahmood Alasad für das Backend und Henry Brell für das Frontend verantwortlich
---

## 1. Einführung und Ziele

### 1.1 Aufgabenstellung  
Das System **Terminator** wurde mit dem Ziel entwickelt, die Organisation und Buchung von Terminen für Menschen deutlich zu vereinfachen. In vielen Alltagssituationen stoßen Nutzer bei der Terminvereinbarung auf Hindernisse: Manche verfügen nicht über die notwendige Zeit, um sich aktiv um Terminbuchungen zu kümmern, andere kämpfen mit Sprachbarrieren oder fehlenden technischen Kenntnissen. Darüber hinaus sind die Prozesse vieler Organisationen oft komplex, unübersichtlich und für Außenstehende schwer zugänglich. Genau an dieser Stelle setzt Terminator an.  

Die Kernidee besteht darin, dass das System die Terminbuchung vollständig übernimmt und automatisiert durchführt. Nutzer müssen sich nicht mehr selbst um Kontaktaufnahmen oder umständliche Formulare kümmern, sondern überlassen diese Aufgabe der Software. Das System stellt sicher, dass Anfragen zuverlässig verarbeitet und Termine korrekt gebucht werden.  

Eine besondere Stärke von Terminator ist die **Flexibilität** im Hinblick auf die Kommunikationskanäle. Anwender können ihre Terminwünsche über unterschiedliche Wege äußern: über klassische E-Mails, per SMS oder sogar telefonisch. Ergänzend dazu stehen moderne digitale Zugänge zur Verfügung, wie eine **mobile App (Flutter)** sowie eine **Webanwendung (Angular)**, die speziell für eine intuitive Bedienung entwickelt wurden.  

Auch die Organisationen selbst sind in den Prozess integriert. Sie können ihre freien Termin-Slots entweder aktiv über die Plattform bereitstellen oder indirekt angebunden werden. In Fällen, in denen Organisationen keine direkte Schnittstelle anbieten, übernimmt der integrierte **AI Contact Agent** die Aufgabe, über externe Kanäle wie E-Mail oder Telefon den Kontakt herzustellen und die Terminbuchung zu organisieren. Auf diese Weise stellt Terminator eine Brücke zwischen den Nutzern und den Organisationen dar und schafft eine einheitliche Lösung, unabhängig von den technischen Möglichkeiten der jeweiligen Partner.  

### 1.2 Qualitätsziele  
Die Architektur von Terminator orientiert sich an klar definierten Qualitätszielen, die entscheidend für den Erfolg des Systems sind. Diese Ziele geben nicht nur die Richtung der technischen Umsetzung vor, sondern stellen auch sicher, dass die Erwartungen der verschiedenen Stakeholder erfüllt werden.  

Ein zentrales Qualitätsziel ist die **Sicherheit**. Da Terminator mit hochsensiblen Daten arbeitet – dazu gehören beispielsweise Gesundheitsinformationen bei Arztterminen oder private Kontaktdaten der Nutzer – ist der Schutz dieser Informationen von höchster Priorität. Alle Datenübertragungen erfolgen verschlüsselt, die Speicherung ist streng reguliert und ausschließlich in europäischen Rechenzentren erlaubt, um die Einhaltung der DSGVO zu garantieren.  

Ein weiteres wesentliches Ziel ist die **Benutzerfreundlichkeit**. Die Zielgruppe des Systems besteht häufig aus Menschen, die nicht technikaffin sind oder für die digitale Lösungen eine Hürde darstellen. Deshalb legt Terminator großen Wert auf einfache Bedienbarkeit, klare Abläufe und die Möglichkeit, das System in mehreren Sprachen zu nutzen. Nur durch eine intuitive Nutzererfahrung kann eine breite Akzeptanz erreicht werden.  

Darüber hinaus ist die **Verfügbarkeit** des Systems kritisch. Terminbuchungen sind oft zeitkritisch, und ein Ausfall der Plattform würde bei den Nutzern sofort zu Vertrauensverlust führen. Daher wurde die Architektur so ausgelegt, dass sie hochverfügbar, ausfallsicher und flexibel skalierbar ist.  

Schließlich spielt auch die **Mehrsprachigkeit** eine zentrale Rolle. Damit Terminator für Menschen mit Sprachbarrieren gleichermaßen nutzbar ist, müssen nicht nur die Benutzeroberflächen, sondern auch Benachrichtigungen und Sprachdialoge in verschiedenen Sprachen unterstützt werden.  

Diese Qualitätsziele beeinflussen direkt die Architekturentscheidungen – von der Wahl der Datenbank über die eingesetzten Frameworks bis hin zu den Sicherheitsmechanismen und Integrationsmustern.  

### 1.3 Stakeholder  
Das Projekt Terminator wird von verschiedenen Interessengruppen getragen, die jeweils unterschiedliche Erwartungen an das System haben.  

| Rolle          | Erwartungshaltung |
|----------------|-------------------|
| Endnutzer      | Eine einfache, schnelle und sichere Terminbuchung. |
| Organisationen | Übersicht über Termin-Slots, einfache Anbindung und Kommunikation. |
| Entwicklerteam | Eine klare Architektur mit modularen Komponenten und sauberen Schnittstellen. |
| Betreiber      | Ein System, das leicht zu überwachen, zu betreiben und zu skalieren ist. |

Die **Endnutzer** bilden die wichtigste Zielgruppe. Sie erwarten ein System, das ihre Terminwünsche zuverlässig umsetzt, unabhängig davon, ob sie eine moderne App bedienen oder lediglich eine SMS versenden können. Für sie zählt in erster Linie die Einfachheit und Verlässlichkeit des Prozesses.  

Die **Organisationen** – wie Arztpraxen, Behörden oder andere Institutionen – profitieren durch die zentrale Plattform von einer strukturierten Verwaltung ihrer freien Slots. Damit sie das System aktiv nutzen, ist es entscheidend, dass Terminator Schnittstellen bietet, die ohne großen technischen Aufwand integriert werden können.  

Das **Entwicklerteam** wiederum benötigt eine Architektur, die klar dokumentiert und modular aufgebaut ist. Nur so lassen sich neue Funktionen flexibel einbinden, ohne dass die Stabilität des Gesamtsystems gefährdet wird. Die Verwendung gängiger Entwurfsmuster und Prinzipien, wie beispielsweise Domain-Driven Design und hexagonale Architektur, unterstützt diese Zielsetzung.  

Die **Betreiber** schließlich sind dafür verantwortlich, dass das System dauerhaft und zuverlässig läuft. Für sie stehen Monitoring, Logging und die Einhaltung gesetzlicher Rahmenbedingungen – insbesondere der DSGVO – im Vordergrund. Eine transparente Architektur erleichtert es ihnen, das System zu überwachen, Engpässe zu identifizieren und bei Bedarf Maßnahmen zur Optimierung einzuleiten.  

---

## 2. Randbedingungen  

Die Entwicklung des Systems **Terminator** unterliegt einer Reihe von äußeren Rahmenbedingungen, die das Projektteam zwingend berücksichtigen muss. Diese Randbedingungen schränken die Freiheit bei der Architektur- und Technologieauswahl ein, geben aber gleichzeitig eine klare Richtung vor und schaffen rechtliche sowie organisatorische Verbindlichkeit.  

Eine der wichtigsten Vorgaben ist die **Einhaltung der Datenschutz-Grundverordnung (DSGVO)**. Da Terminator mit sensiblen personenbezogenen Daten arbeitet – darunter Namen, Kontaktdaten, Gesundheitsinformationen oder Terminverläufe – ist ein konsequenter Datenschutz unverzichtbar. Die DSGVO schreibt vor, dass alle Daten nur mit ausdrücklicher Zustimmung der Nutzer erhoben und verarbeitet werden dürfen, dass die Speicherung ausschließlich in gesicherten Umgebungen erfolgt und dass betroffene Personen jederzeit Rechte auf Auskunft, Löschung oder Korrektur ihrer Daten haben. Diese Anforderungen wirken sich direkt auf die Architektur aus: Von der Auswahl der Datenbank über die Verschlüsselungsverfahren bis hin zu den Logging- und Monitoring-Prozessen muss sichergestellt sein, dass keine unbefugten Zugriffe stattfinden und dass eine lückenlose Nachvollziehbarkeit gewährleistet ist.  

Eine weitere Randbedingung betrifft das **Hosting** des Systems. Es ist vorgeschrieben, dass alle Datenverarbeitungs- und Speicherprozesse ausschließlich in Rechenzentren innerhalb der Europäischen Union stattfinden dürfen. Damit wird sichergestellt, dass die Daten jederzeit dem europäischen Datenschutzrecht unterliegen und nicht durch andere nationale Gesetzgebungen (wie beispielsweise den US CLOUD Act) gefährdet werden. Für die Architektur bedeutet dies eine klare Einschränkung bei der Wahl der Cloud-Provider, da nur solche Anbieter in Frage kommen, die zertifizierte Standorte in der EU betreiben.  

Zusätzlich wurde die technische Vorgabe definiert, dass für die **Dokumentation aller Schnittstellen** verbindlich **OpenAPI/Swagger** zum Einsatz kommt. Diese Entscheidung dient der Standardisierung und Transparenz: Alle Entwickler und beteiligten Organisationen erhalten dadurch eine einheitliche, maschinenlesbare und leicht verständliche Dokumentation der vorhandenen APIs. Dadurch können externe Partner ihre Systeme schneller integrieren und interne Entwicklerteams haben eine verlässliche Grundlage für die Implementierung neuer Funktionen.  

Neben diesen Hauptpunkten gibt es weitere implizite Randbedingungen, die sich aus den organisatorischen Rahmenbedingungen ergeben. So müssen Entwicklungs- und Testumgebungen klar von der Produktionsumgebung getrennt sein, um Datenschutz- und Sicherheitsrisiken zu minimieren. Ebenso ist eine konsequente Versionsverwaltung (z. B. über Git) verpflichtend, damit Änderungen am Code jederzeit nachvollziehbar und kontrollierbar bleiben.  

Zusammengefasst sorgen diese Randbedingungen dafür, dass Terminator nicht nur technisch funktionsfähig ist, sondern auch die rechtlichen, organisatorischen und sicherheitsrelevanten Anforderungen erfüllt. Sie bilden die Grundlage, auf der alle weiteren Architekturentscheidungen aufbauen, und sind damit unverzichtbar für den erfolgreichen Betrieb des Systems.  


---

## 3. Kontextabgrenzung  

### Fachlicher Kontext  
Das folgende Kontextdiagramm zeigt die Position des Systems **Terminator** im Gesamtsystem und grenzt es von seinen direkten Kommunikationspartnern ab. Dabei werden sowohl die Nutzer als auch Organisationen und externe Dienste berücksichtigt, um deutlich zu machen, welche Rollen Terminator selbst übernimmt und welche Aufgaben außerhalb des Systems liegen.  

![Kontextabgrenzung](images/Backend/Kontextabgrenzung.png)  

**Erläuterung:**  
Im Zentrum des Diagramms steht das System **Terminator**. Dieses umfasst eine Vielzahl an Funktionsbereichen, darunter **Notification**, **Termine**, **Kalender**, **Support**, **Scheduling**, **Kommunikation**, **Organisation Management**, **User Management** und die **UI**. Diese Bausteine verdeutlichen die internen Verantwortlichkeiten von Terminator: Das System kümmert sich darum, Terminbuchungen zu verwalten, Benutzer und Organisationen zu betreuen sowie alle notwendigen Benachrichtigungen und Kommunikationskanäle anzubieten.  

Auf der linken Seite sehen wir die **Nutzerrollen**. Der generische **User** wird hier unterteilt in **Patient** und **Mitarbeiter**, die als Spezialisierungen auftreten. Diese Erweiterung („Extends“) wurde eingeführt, weil unterschiedliche Nutzergruppen zwar ähnliche Grundfunktionen nutzen (z. B. Terminbuchung), jedoch teilweise unterschiedliche Anforderungen haben. Ein Patient benötigt typischerweise medizinische Termine, während ein Mitarbeiter eher interne oder organisatorische Termine anfragt. Beide greifen über die von Terminator bereitgestellten Kanäle – App, Web oder SMS/Telefon – auf das System zu.  

Ebenfalls angebunden ist ein **Zahlungsdienstleister** (z. B. **Stripe**). Dieser stellt sicher, dass Bezahlprozesse, die im Zusammenhang mit bestimmten Terminarten anfallen können (z. B. kostenpflichtige Leistungen), außerhalb des Terminator-Systems abgewickelt werden. Damit bleibt die Zahlungsabwicklung ausgelagert, während Terminator lediglich die Schnittstelle dazu bereitstellt.  

Auf der rechten Seite des Diagramms befinden sich die **Organisationen**, die ihrerseits in Unterrollen wie **Arzt** oder **Government Offices** (Behörden) untergliedert sind. Diese Unterteilung verdeutlicht, dass verschiedene Organisationstypen mit Terminator verbunden sind, jedoch unterschiedliche Terminarten und Kommunikationsbedürfnisse besitzen. Terminator übernimmt hier die Rolle eines Vermittlers: Es sorgt dafür, dass die Kommunikation und Koordination funktioniert, ohne selbst die internen Prozesse der Organisationen steuern zu müssen.  

Unterhalb des Systems sind die **External Dienste** (z. B. **E-Mail-, SMS- oder Call-Dienste**) und die **Data Storage-Komponente (DB)** angebunden.  
- Die **External Dienste** repräsentieren Kanäle, über die Terminator mit der Außenwelt kommuniziert. Da viele Organisationen oder Nutzer nicht direkt über eine API eingebunden sind, nutzt Terminator externe Kommunikationsdienste, um Nachrichten zu verschicken oder Telefonate zu automatisieren.  
- Die **Datenbank (DB)** stellt die interne Speicherung dar. Hier werden Nutzerdaten, Termin-Slots, Organisationsinformationen und Kommunikationsverläufe verwaltet. Wichtig ist: Die Datenhaltung geschieht innerhalb von Terminator, während externe Systeme keinen direkten Zugriff auf diese Datenbank haben.  


---

## 4. Lösungsstrategie  

Die Architektur von **Terminator** basiert auf einer Kombination aus **Microservices**, **Domain-Driven Design (DDD)** und der **Hexagonalen Architektur (Ports & Adapters)**. Dieses Zusammenspiel stellt sicher, dass das System sowohl fachlich klar strukturiert als auch technisch flexibel und erweiterbar ist.  

### Microservice-Architektur  
Terminator wurde als Microservice-System konzipiert. Jeder Dienst ist eigenständig und kann unabhängig von den anderen entwickelt, getestet, deployed und skaliert werden. Dieses Vorgehen ist besonders vorteilhaft, da Terminbuchungen von stark schwankenden Lasten geprägt sind. In Zeiten hoher Nachfrage kann etwa der **Scheduling Service** oder der **Notification Service** separat hochskaliert werden, ohne dass andere Systemteile betroffen sind.  

Darüber hinaus erlaubt die Microservice-Architektur eine technologische Vielfalt: Während die **Frontends** in **Flutter** (Mobile App) und **Angular** (Webanwendung) umgesetzt sind, werden die Backend-Services flexibel mit unterschiedlichen Technologien realisiert. Der **FastAPI-Service** übernimmt dabei die KI-Funktionalitäten, während für die Datenhaltung eine **PostgreSQL-Datenbank** eingesetzt wird.  

### Domain-Driven Design (DDD)  
Um die Komplexität der Terminbuchung fachlich zu meistern, orientiert sich Terminator stark am Prinzip des **Domain-Driven Design**. Die Domäne „Terminbuchungen“ wird in verschiedene **Subdomänen** unterteilt, die wiederum durch **Bounded Contexts (BCs)** modelliert sind.  

![DDD Modell](images/Backend/ddd.png)  

**Erläuterung:**  
- Die Subdomäne **Appointment Management** umfasst die Kernfunktionen rund um Termine und Kalender.  
- **Buchungen Management** deckt Themen wie Benachrichtigungen und KI-gestützte Buchungen ab.  
- **Users Management** und **Organisation Management** bilden die Grundlage für die Verwaltung von Benutzern und Institutionen.  
- **Support Management** stellt mit einem Chatbot sicher, dass Nutzer bei Problemen oder Fragen unterstützt werden.  

Durch diese klare Aufteilung werden Verantwortlichkeiten sauber getrennt, Abhängigkeiten minimiert und die Nachvollziehbarkeit erhöht. Änderungen in einer Subdomäne haben dadurch weniger Einfluss auf andere Bereiche.  

### Hexagonale Architektur (Ports & Adapters)  
Technisch wird die Implementierung der Subdomänen durch die **Hexagonale Architektur** unterstützt. Dieses Muster trennt die **Domäne** strikt von der **Infrastruktur** und sorgt dafür, dass Geschäftslogik unabhängig von technischen Details bleibt.  

![Hexagonale Architektur](images/Backend/hexagunal.png)  

**Erläuterung:**  
- Im **Zentrum** steht die Domäne mit ihren Geschäftsregeln und Modellen.  
- Um diese Domäne herum befindet sich die **Application-Schicht**, die die Abläufe koordiniert.  
- Die Kommunikation zur Außenwelt geschieht über **Ports** (definierte Schnittstellen).  
- **Adapter** implementieren diese Ports für konkrete Technologien, z. B. Datenbanken, REST-APIs, E-Mail- oder SMS-Dienste.  

Auf der **Driving Side** (links) stehen die Benutzer und Schnittstellen, die Anforderungen in das System bringen (z. B. UI, REST-Endpunkte). Auf der **Driven Side** (rechts) befinden sich externe Systeme wie Datenbanken oder Drittanbieter-APIs. Durch diese klare Trennung kann die Domäne unabhängig entwickelt und getestet werden, ohne dass die Infrastruktur im Weg steht.  

### Zusammenfassung  
Die Kombination von **Microservices**, **DDD** und **Hexagonaler Architektur** ermöglicht es, Terminator sowohl fachlich als auch technisch sauber zu strukturieren.  
- **Microservices** sorgen für Flexibilität, Skalierbarkeit und Unabhängigkeit der Services.  
- **DDD** schafft eine gemeinsame Sprache und klare Abgrenzungen zwischen fachlichen Bereichen.  
- **Hexagonale Architektur** stellt sicher, dass die Domäne im Zentrum bleibt und unabhängig von technischen Änderungen oder externen Systemen funktioniert.  

Diese Lösungsstrategie wurde gewählt, um den hohen Anforderungen an Sicherheit, Verfügbarkeit, Erweiterbarkeit und Benutzerfreundlichkeit gerecht zu werden.  


---

## 5. Bausteinsicht

### Whitebox Gesamtsystem
#### Backend


Die Bausteinsicht zeigt, wie das Backend von Terminator in einzelne Bausteine zerlegt ist. Ziel ist es, die Architektur verständlich zu machen, Verantwortlichkeiten abzugrenzen und die Abhängigkeiten zwischen den Modulen sichtbar zu machen.  

### Whitebox Gesamtsystem (Backend)  

![Bausteine](images/Backend/bausteine.png)  

Das Backend von Terminator ist in verschiedene funktionale Bausteine gegliedert, die jeweils eine klar definierte Aufgabe übernehmen. Durch diese Struktur wird das System wartbar, erweiterbar und widerstandsfähig gegenüber Änderungen oder Ausfällen.  

- **Gateway**  
  Der Gateway-Baustein bildet die zentrale Eingangsstelle des Backends. Alle Anfragen von außen laufen hier zusammen und werden an die zuständigen Module weitergeleitet. Durch diese Schicht wird sichergestellt, dass das Backend nur über klar definierte Schnittstellen erreichbar ist. Der Gateway schützt also die innere Struktur, entlastet die einzelnen Module und stellt ein einheitliches API nach außen bereit.  

- **User Management**  
  Das User Management ist für die Verwaltung aller Benutzerkonten zuständig. Hier finden Authentifizierung, Autorisierung und Pflege von Benutzerdaten statt. Außerdem übernimmt das Modul die Weiterleitung von Nutzeranfragen an die passenden Stellen. Damit bildet es die Grundlage für personalisierte Abläufe und die Einhaltung von Sicherheitsanforderungen.  

- **Organisation Management**  
  Dieser Baustein übernimmt die Verwaltung der angebundenen Organisationen wie Arztpraxen oder Behörden. Hier werden Organisationen angelegt, bearbeitet und mit Termin-Slots ausgestattet. Neben klassischen CRUD-Funktionen ist das Organisation Management auch für die Koordination der organisatorischen Abläufe verantwortlich.  

- **Appointment Scheduler**  
  Der Appointment Scheduler bildet den fachlichen Kern des Systems. Hier wird die Terminplanung durchgeführt – von der Erstellung über die Verwaltung bis hin zur Stornierung von Terminen. Zusätzlich kümmert er sich um Kalenderfunktionen, wie die Koordination von Zeitfenstern oder die Vermeidung von Doppelbuchungen. Dieses Modul stellt sicher, dass die Logik der Terminbuchung konsistent und zuverlässig abläuft.  

- **Notification Service**  
  Der Notification Service sorgt dafür, dass alle Beteiligten rechtzeitig über ihre Termine informiert werden. Dazu gehören Erinnerungen, Bestätigungen und auch Absagen. Die Benachrichtigungen erfolgen über verschiedene Kanäle wie E-Mail oder SMS. Der Service entlastet andere Module, indem er die gesamte Kommunikationslogik bündelt und standardisiert.  

- **AI Model (Ollama)**  
  Um Benutzerinteraktionen möglichst komfortabel zu gestalten, ist ein KI-Modell in das Backend integriert. Dieses Modell analysiert natürliche Spracheingaben (z. B. „Ich brauche einen Arzttermin nächste Woche“) und übersetzt sie in strukturierte Befehle, die vom System verstanden werden. Auf diese Weise können auch Nutzer ohne technisches Wissen Termine anfragen, was die Zugänglichkeit des Systems stark verbessert.  

- **Contact Agent**  
  Viele Organisationen besitzen keine moderne Schnittstelle (API). Damit Terminator trotzdem mit ihnen kommunizieren kann, übernimmt der Contact Agent diese Aufgabe. Er übersetzt systeminterne Anfragen in externe Kommunikationsformen wie E-Mails, SMS oder Telefonanrufe. Damit schlägt er die Brücke zwischen digitaler Terminverwaltung und analog geprägten Organisationsprozessen.  

- **Kafka (Messaging-System)**  
  Damit die einzelnen Module lose gekoppelt bleiben, wird das Messaging-System Kafka eingesetzt. Es ermöglicht asynchrone Kommunikation: Wenn ein Termin erstellt wird, erzeugt der Scheduler ein Ereignis, das an Kafka gesendet wird. Andere Module wie der Notification Service können dieses Ereignis abonnieren und darauf reagieren. Durch dieses Muster wird das System robuster, da Module unabhängig voneinander arbeiten und Lastspitzen abgefedert werden können.  

### Whitebox Contact Agent (Detail)  

Im unteren Teil des Diagramms ist der Contact Agent im Detail dargestellt.  

- Der Contact Agent nutzt das **AI Model**, um Benutzeranfragen korrekt zu interpretieren.  
- Über die **Organisation Communication**-Komponente werden dann konkrete Nachrichten erzeugt, die per E-Mail, SMS oder Telefon verschickt werden.  
- Auf diese Weise kann Terminator mit Organisationen zusammenarbeiten, die technisch weniger fortgeschritten sind.  

### Begründung der Zerlegung  

Die Zerlegung des Backends in diese Bausteine folgt dem Prinzip der klaren Verantwortlichkeiten:  
- Jeder Baustein deckt eine bestimmte Aufgabe ab und kann unabhängig angepasst werden.  
- Durch Kafka wird die Kommunikation entkoppelt, wodurch sich das System leichter skalieren lässt.  
- Kritische Funktionen wie Terminplanung und Benachrichtigung sind bewusst voneinander getrennt, um die Wartbarkeit zu erhöhen.  
- Externe Abhängigkeiten (z. B. Contact Agent für analoge Organisationen) sind in eigene Module ausgelagert, damit die Kernlogik nicht unnötig komplex wird.  

Insgesamt ergibt sich so ein Backend, das flexibel erweiterbar ist, hohe Lasten verarbeiten kann und gleichzeitig robust gegenüber Störungen bleibt.  

#### Mobile App

```mermaid
classDiagram
    %% UI Layer - Mobile App Screens
    class LoginScreen {
        <<UI>>
        +render() void
        +handleLogin() void
        +validateCredentials() boolean
        +showLoadingState() void
    }
    
    class HomeScreen {
        <<UI>>
        +render() void
        +displayWelcomeMessage() void
        +showQuickActions() void
        +navigateToChat() void
    }
    
    class AppointmentListScreen {
        <<UI>>
        +render() void
        +renderList() void
        +onAppointmentClick() void
        +refreshList() void
        +showEmptyState() void
    }
    
    class AppointmentDetailScreen {
        <<UI>>
        +render() void
        +renderDetails() void
        +onBookAppointment() void
        +showConfirmation() void
        +editAppointment() void
    }
    
    class LLMChatbotScreen {
        <<UI>>
        +render() void
        +sendInput(input: String) void
        +displayResponse(response: String) void
        +collectAppointmentData() AppointmentData
        +showTypingIndicator() void
        +handleVoiceInput() void
    }
    
    class NotificationBanner {
        <<UI>>
        +show(message: String) void
        +dismiss() void
        +setType(type: NotificationType) void
        +animate() void
    }
    
    class SettingsScreen {
        <<UI>>
        +render() void
        +toggleAutoAdvance() void
        +manageNotifications() void
        +updateProfile() void
    }

    %% Mobile App Navigation & Controller
    class Navigator {
        <<Service>>
        +navigateTo(screen: String) void
        +goBack() void
        +getCurrentScreen() String
        +resetToHome() void
        +handleDeepLink(url: String) void
    }
    
    class AppController {
        <<Service>>
        -navigator: Navigator
        -userRepository: UserRepository
        -appointmentRepository: AppointmentRepository
        +startApp() void
        +handleError(error: Error) void
        +authenticateUser() boolean
        +initializeApp() void
    }

    %% Mobile-specific Services
    class ChatService {
        <<Service>>
        -apiClient: APIClient
        +sendMessage(message: String) ChatResponse
        +processUserInput(input: String) AppointmentData
        +handleVoiceInput(audio: AudioData) String
        +getChatHistory() List~ChatMessage~
    }
    
    class NativeCalendarService {
        <<Service>>
        +syncWithNativeCalendar(appointment: Appointment) boolean
        +createCalendarEvent(appointment: Appointment) void
        +updateCalendarEvent(appointment: Appointment) void
        +deleteCalendarEvent(appointmentId: String) void
        +requestCalendarPermission() boolean
    }
    
    class NativeContactService {
        <<Service>>
        +accessAddressBook() List~Contact~
        +findContactByName(name: String) Contact
        +requestContactPermission() boolean
        +searchContacts(query: String) List~Contact~
    }
    
    class PushNotificationService {
        <<Service>>
        +scheduleReminder(appointment: Appointment) void
        +sendLocalNotification(message: String) void
        +cancelReminder(appointmentId: String) void
        +requestNotificationPermission() boolean
        +handleNotificationTap(notification: Notification) void
    }
    
    class MessagingService {
        <<Service>>
        -contactService: NativeContactService
        +sendWhatsAppMessage(contact: Contact, message: String) void
        +sendSMSMessage(contact: Contact, message: String) void
        +generateAppointmentMessage(appointment: Appointment) String
    }

    %% Client-side Data Layer
    class UserRepository {
        <<Repository>>
        -localDB: LocalDB
        -apiClient: APIClient
        +getUser() User
        +saveUser(user: User) void
        +updateUserPreferences(preferences: UserPreferences) void
        +syncUserData() void
    }
    
    class AppointmentRepository {
        <<Repository>>
        -localDB: LocalDB
        -apiClient: APIClient
        +getAppointments() List~Appointment~
        +saveAppointment(appointment: Appointment) void
        +updateAppointment(appointment: Appointment) void
        +deleteAppointment(id: String) void
        +syncAppointments() void
        +getAppointmentById(id: String) Appointment
    }
    
    class ChatRepository {
        <<Repository>>
        -localDB: LocalDB
        +saveChatMessage(message: ChatMessage) void
        +getChatHistory() List~ChatMessage~
        +clearChatHistory() void
    }

    %% API Client for Backend Communication
    class APIClient {
        <<Service>>
        +makeAPICall(endpoint: String, data: Object) Response
        +authenticateWithBackend() AuthToken
        +sendAppointmentRequest(data: AppointmentData) AppointmentResponse
        +getChatResponse(message: String) ChatResponse
        +checkServerStatus() boolean
        +handleOfflineMode() void
    }

    %% Local Storage
    class LocalDB {
        <<Database>>
        +query(sql: String) Result
        +insert(table: String, data: Object) void
        +update(table: String, data: Object) void
        +delete(table: String, id: String) void
        +createTable(schema: String) void
    }

    %% Mobile App Models
    class User {
        <<Model>>
        +id: String
        +email: String
        +name: String
        +preferences: UserPreferences
        +authToken: String
        +isLoggedIn: boolean
    }
    
    class Appointment {
        <<Model>>
        +id: String
        +title: String
        +description: String
        +dateTime: DateTime
        +location: String
        +status: AppointmentStatus
        +participants: List~String~
        +isLocal: boolean
        +isSynced: boolean
    }
    
    class Contact {
        <<Model>>
        +name: String
        +phoneNumber: String
        +email: String
        +whatsappAvailable: boolean
        +isNativeContact: boolean
    }
    
    class ChatMessage {
        <<Model>>
        +id: String
        +message: String
        +isFromUser: boolean
        +timestamp: DateTime
        +appointmentData: AppointmentData
    }
    
    class AppointmentData {
        <<Model>>
        +businessName: String
        +phoneNumber: String
        +preferredDateTime: DateTime
        +alternativeTimes: List~DateTime~
        +participants: List~String~
        +specialRequests: String
        +autoAdvance: boolean
    }

    %% UI to Navigation Relationships (1:1)
    LoginScreen "1" --> "1" Navigator : uses
    HomeScreen "1" --> "1" Navigator : uses
    AppointmentListScreen "1" --> "1" Navigator : uses
    AppointmentDetailScreen "1" --> "1" Navigator : uses
    LLMChatbotScreen "1" --> "1" Navigator : uses
    SettingsScreen "1" --> "1" Navigator : uses
    
    %% UI to Services
    AppointmentListScreen "1" --> "1" AppointmentRepository : displays
    AppointmentDetailScreen "1" --> "1" AppointmentRepository : manages
    LLMChatbotScreen "1" --> "1" ChatService : communicates
    LLMChatbotScreen "1" --> "1" ChatRepository : stores
    NotificationBanner "1" --> "1" PushNotificationService : displays
    
    %% App Controller Relationships (1:1)
    AppController "1" --> "1" Navigator : controls
    AppController "1" --> "1" UserRepository : manages
    AppController "1" --> "1" AppointmentRepository : manages
    AppController "1" --> "1" PushNotificationService : schedules
    
    %% Service Dependencies
    ChatService "1" --> "1" APIClient : communicates
    NativeCalendarService "1" --> "1" AppointmentRepository : syncs
    MessagingService "1" --> "1" NativeContactService : accesses
    MessagingService "0..1" --> "0..*" AppointmentRepository : notifies
    
    %% Repository to Storage (1:1)
    UserRepository "1" --> "1" LocalDB : persists
    UserRepository "1" --> "1" APIClient : syncs
    AppointmentRepository "1" --> "1" LocalDB : persists
    AppointmentRepository "1" --> "1" APIClient : syncs
    ChatRepository "1" --> "1" LocalDB : persists
    
    %% Repository to Model Relationships (1:many)
    UserRepository "1" --> "1" User : manages
    AppointmentRepository "1" --> "0..*" Appointment : manages
    ChatRepository "1" --> "0..*" ChatMessage : stores
    NativeContactService "1" --> "0..*" Contact : accesses
    ChatService "1" --> "0..*" AppointmentData : processes
    
    %% Domain Model Relationships
    User "1" --> "0..*" Appointment : creates
    Appointment "1" --> "0..*" Contact : involves
    ChatMessage "0..1" --> "0..1" AppointmentData : contains
    PushNotificationService "1" --> "0..*" Appointment : reminds
    NativeCalendarService "1" --> "0..*" Appointment : syncs
```

#### Frontend

### Komponentendiagramm 
#### Backend  

![Komponentendiagramm](images/Backend/Komponentendiagreamme.png)  

Das Komponentendiagramm zeigt, wie die einzelnen Services im Backend von Terminator miteinander und mit externen Systemen interagieren. Es geht dabei weniger um die innere Logik der Module, sondern vielmehr um die **Schnittstellen** und die Kommunikationswege, die den Austausch von Informationen ermöglichen.  

#### Zentrale Schnittstellen  

- **REST API Gateway**  
  Der Einstiegspunkt für alle externen Anfragen ist das REST API Gateway. Hier laufen Anfragen von der mobilen App und der Weboberfläche zusammen. Das Gateway leitet die Anfragen an die zuständigen Backend-Services weiter. REST wurde hier bewusst gewählt, weil es leicht verständlich, standardisiert und mit nahezu allen Frontend-Frameworks kompatibel ist.  

- **User Management Service & Organization Management Service (REST)**  
  Diese Services sind über REST-Endpunkte angebunden. Sie bieten Funktionen wie Benutzer-Authentifizierung, Benutzerverwaltung sowie das Anlegen und Pflegen von Organisationen. REST eignet sich hier besonders, weil diese Operationen oft CRUD-Charakter haben (Create, Read, Update, Delete) und eine synchrone Antwort benötigt wird.  

- **Communication Layer mit gRPC**  
  Eine Besonderheit stellt die **Communication Layer** dar, die aus dem **AI Model** und dem **Contact Agent Service** besteht. Diese beiden Komponenten kommunizieren untereinander über **gRPC**.  
  - **Warum gRPC?** gRPC ist ein Hochleistungs-Framework für Remote Procedure Calls, das auf HTTP/2 basiert. Es ermöglicht bidirektionales Streaming, effiziente Serialisierung (Protocol Buffers) und eine deutlich höhere Geschwindigkeit als klassische REST-Aufrufe.  
  - In Terminator wird gRPC gezielt eingesetzt, um die Kommunikation zwischen dem AI Model und dem Contact Agent so effizient wie möglich zu gestalten. Hier müssen oft viele Daten in kurzer Zeit übertragen werden (z. B. Sprachverarbeitung oder Echtzeit-Kommunikation), sodass Latenz und Geschwindigkeit entscheidend sind.  

- **Appointment Scheduler & Notification Service (REST & Kafka)**  
  Beide Services arbeiten hybrid: Sie können direkt über REST-Endpunkte angesprochen werden, kommunizieren aber zusätzlich asynchron über **Kafka**.  
  - **REST** wird genutzt, wenn eine sofortige Antwort benötigt wird (z. B. „Termin erstellen“).  
  - **Kafka** wird verwendet, wenn Informationen verteilt oder mehrere Services gleichzeitig benachrichtigt werden müssen (z. B. „Neuer Termin erstellt“ → Scheduler informiert Notification Service und eventuell weitere Module).  
  Diese Kombination stellt sicher, dass das System sowohl reaktiv als auch robust gegenüber Lastspitzen ist.  

- **Externe Systeme**  
  - **Stripe (REST)**: Als externer Zahlungsdienstleister ist Stripe über eine REST-Schnittstelle angebunden. Hierüber laufen Bezahlprozesse, ohne dass Terminator selbst Zahlungsinformationen speichern muss.  
  - **Database SQL**: Die zentrale Datenhaltung erfolgt in einer SQL-Datenbank. Alle Services, die Daten benötigen, kommunizieren mit ihr über standardisierte Datenbanktreiber.  
  - **Kafka**: Dient als zentrales **Messaging-System**. Es entkoppelt die Services voneinander, sorgt für Lastverteilung und macht das System widerstandsfähig gegen Teilausfälle.  

#### Zusammenfassung der Kommunikationsarten  

- **REST**: Standardisierte Schnittstellen für CRUD-Operationen und synchrone Kommunikation (z. B. Nutzerverwaltung, Organisationen, Zahlungen).  
- **gRPC**: Leistungsfähige, binäre Kommunikation für interne Services mit hohen Performance-Anforderungen (z. B. AI Model ↔ Contact Agent).  
- **Kafka**: Asynchrone, eventbasierte Kommunikation für lose Kopplung, Lastverteilung und Ausfallsicherheit (z. B. Terminereignisse).  

#### Begründung  

Die Wahl der Schnittstellentechnologien folgt einer klaren Strategie:  
- REST wird dort genutzt, wo Kompatibilität und Einfachheit entscheidend sind.  
- gRPC kommt dort zum Einsatz, wo hohe Geschwindigkeit und geringe Latenz erforderlich sind.  
- Kafka dient als Rückgrat für eventbasierte Kommunikation und Skalierbarkeit.  

Damit kombiniert Terminator die Vorteile verschiedener Schnittstellenarten, um sowohl **Flexibilität** als auch **Performance** sicherzustellen. Dieses Zusammenspiel erlaubt es, dass einzelne Services unabhängig voneinander weiterentwickelt werden können, ohne dass die Gesamtarchitektur leidet.  

#### Mobile App

#### Frontend

### Klassendiagramm  

#### Backend  
![Klassendiagramm](images/Backend/Klassendiagramme.png)  

Das Klassendiagramm stellt die innere Struktur des **Organization Management Service** dar. Es zeigt nicht nur die zentralen Entitäten, sondern auch die Interaktion zwischen Controllern, Services, Ports, Mappings und Events. Auf diese Weise wird deutlich, wie der Service intern aufgebaut ist und wie er nach außen über Schnittstellen agiert.  

**Erläuterung der wichtigsten Bausteine:**  

- **Organization Controller**  
  Der Controller ist die Eingangsschicht des Services. Er verarbeitet Anfragen von außen (z. B. über REST) und leitet diese an die passenden Services weiter. Seine Methoden umfassen das Erstellen, Löschen, Aktualisieren und Suchen von Organisationen. Damit bildet er die Brücke zwischen der Außenwelt und der Geschäftslogik.  

- **Organization Write Service & Organization Read Service**  
  Diese beiden Services trennen die **Schreiboperationen** (Create, Update, Delete) von den **Leseoperationen** (Get, Search). Dieses Prinzip – bekannt als **CQRS (Command Query Responsibility Segregation)** – sorgt dafür, dass Schreib- und Lesezugriffe klar getrennt bleiben und unabhängig voneinander optimiert werden können.  
  - Der Write Service nutzt Ports, um neue Organisationen zu speichern oder bestehende zu aktualisieren.  
  - Der Read Service greift über Ports auf gespeicherte Organisationen zu und stellt sie für Anfragen bereit.  

- **Ports (Schnittstellen)**  
  - **Organization Write Port** und **Organization Read Port** definieren die Verträge, wie Daten gespeichert oder gelesen werden können.  
  - **Organization DB Port** abstrahiert den Zugriff auf die Datenbank. Durch diese Ports wird die Geschäftslogik von der konkreten technischen Implementierung entkoppelt. Das ist ein zentrales Prinzip der **Hexagonalen Architektur**.  
  - **Organization Event Port** ermöglicht es, Ereignisse nach außen zu veröffentlichen (z. B. „Neue Organisation erstellt“). Andere Module können diese Events abonnieren.  

- **Mapper (OrganizationDTO Mapper)**  
  Der Mapper ist für die Umwandlung von Datenformaten zuständig. Er übersetzt Datenbankobjekte (Entities) in Data Transfer Objects (DTOs) und umgekehrt. Auf diese Weise wird sichergestellt, dass die interne Domänenlogik sauber von der externen Schnittstellenschicht getrennt bleibt.  

- **Entities**  
  - **Organization** ist die zentrale Entität, die Eigenschaften wie `id`, `name`, `description` und `type` besitzt.  
  - **Doctor**, **Company** und **Government Offices** sind Spezialisierungen der Organisation, die zusätzliche Attribute wie `opening_hours` oder `specialization` enthalten. Damit wird das Domänenmodell flexibel, da verschiedene Arten von Organisationen mit ihren individuellen Eigenschaften abgebildet werden können.  

- **Organization Verification Chain**  
  Dieser Baustein stellt sicher, dass eine Organisation vor ihrer endgültigen Speicherung bestimmte Prüfungen durchläuft (z. B. Validierung von Daten, Sicherheitschecks). Damit wird die Datenkonsistenz und Qualität gewährleistet.  

- **Event Handling (Kafka Event Impl)**  
  Der Service integriert sich in das **Event-System (Kafka)**. Über das `Organization Event Port` können Ereignisse generiert und an Kafka gesendet werden. Dadurch werden Änderungen im Organisation Management auch für andere Services verfügbar (z. B. Notification Service), ohne dass eine direkte Kopplung zwischen den Modulen besteht.  

- **JPA Implementation**  
  Die JPA-Schicht implementiert den Datenbankzugriff. Sie erfüllt die Verträge, die im `Organization DB Port` definiert sind, und sorgt dafür, dass Daten dauerhaft gespeichert werden. Durch die Abstraktion über Ports kann diese Implementierung jederzeit gegen eine andere Speicherlösung ausgetauscht werden.  

**Warum diese Struktur?**  

Das Klassendiagramm folgt klar den Prinzipien von **Domain-Driven Design** und der **Hexagonalen Architektur**:  
- Durch die Trennung von Ports und Implementierungen bleibt die Domäne unabhängig von technischen Details.  
- CQRS erhöht die Klarheit, indem Lese- und Schreiboperationen konsequent getrennt werden.  
- Mapper und DTOs verhindern, dass externe Formate direkt in die Domäne gelangen.  
- Events über Kafka machen den Service erweiterbar und erlauben lose Kopplung mit anderen Modulen.  
- Spezialisierte Entitäten wie Doctor oder Company stellen sicher, dass unterschiedliche Organisationstypen realitätsnah abgebildet werden können.  

**Fazit:**  
Das Klassendiagramm macht sichtbar, wie der Organization Management Service fachlich und technisch aufgebaut ist. Es verdeutlicht die Trennung zwischen Kernlogik, Schnittstellen und Infrastruktur und zeigt, wie saubere Architekturprinzipien die Erweiterbarkeit, Testbarkeit und Stabilität des Gesamtsystems sichern.  


#### Mobile App

#### Frontend
---

# 6. Laufzeitsicht

### Sequenzdiagramm  

#### Backend  

![Sequenzdiagramm](images/Backend/Sequenzdiagramme1.png)  

Das erste Sequenzdiagramm beschreibt den Ablauf einer **klassischen Authentifizierung mit E-Mail und Passwort**.  
- Zunächst übermittelt der Nutzer seine Registrierungsdaten, die im Backend gespeichert werden.  
- Anschließend erfolgt der Login mit denselben Daten. Das Backend überprüft die Informationen in der Datenbank und erstellt bei erfolgreicher Prüfung ein **JWT-Token (JSON Web Token)**.  
- Dieses Token wird an den Client zurückgesendet und dort gespeichert.  
- Bei allen folgenden Anfragen sendet die mobile App das Token im Header mit, sodass das Backend die Authentifizierung prüfen kann.  

Das zentrale nicht-funktionale Ziel hier ist die **Sicherheit (Authentication & Authorization)**. Passwörter werden nicht im Klartext übertragen, sondern ausschließlich über verschlüsselte Kanäle. JWT-Tokens stellen sicher, dass ein Nutzer nach erfolgreichem Login eindeutig identifiziert und seine Berechtigungen geprüft werden können.  



![Sequenzdiagramm](images/Backend/Sequenzdiagramme2.png)  

Das zweite Sequenzdiagramm zeigt die **Authentifizierung über Google (OAuth2)**. Dieser Ablauf unterscheidet sich von der klassischen Variante:  
- Der Nutzer leitet den Login über die Google-Oberfläche ein. Google prüft die Anmeldedaten und stellt bei Erfolg ein **Google Token** aus.  
- Dieses Token wird an das Terminator-Backend übermittelt. Das Backend überprüft die Gültigkeit des Tokens bei Google (Verifikationsschritt).  
- Sind die Daten korrekt, speichert das Backend die Nutzerinformationen in der Datenbank und erzeugt ebenfalls ein JWT-Token.  
- Genau wie im klassischen Login wird das Token anschließend an den Client zurückgegeben, gespeichert und bei weiteren Anfragen im Header mitgeschickt.  

Der Vorteil dieses Ansatzes ist, dass Terminator keine eigenen Passwörter verwalten muss, sondern auf ein etabliertes Sicherheitsverfahren setzt. Damit wird die Angriffsfläche verringert, gleichzeitig aber auch der Komfort für Nutzer erhöht, die sich mit ihrem bestehenden Google-Konto anmelden können.  

> **Hinweis:**  
> In den folgenden Sequenzdiagrammen wird bewusst vom **Normalfall (Happy Path)** ausgegangen.  
> Das bedeutet, dass alle Abläufe fehlerfrei funktionieren und externe Systeme wie Datenbanken oder Google OAuth korrekt reagieren.  
> Fehlerbehandlungen (z. B. falsches Passwort, abgelaufene Tokens, Verbindungsprobleme) wurden in dieser Darstellung **nicht berücksichtigt**, um die Diagramme übersichtlich zu halten und die Kernlogik der Authentifizierung hervorzuheben.  
> In der tatsächlichen Implementierung existieren jedoch selbstverständlich Mechanismen zur Fehlererkennung und -behandlung.  


**Warum diese Darstellung wichtig ist:**  
Diese Sequenzdiagramme verdeutlichen, dass Authentifizierung und Autorisierung nicht nur funktionale Anforderungen sind, sondern vor allem **nicht-funktionale Qualitätsanforderungen**. Sie betreffen Datenschutz, Sicherheit, Zugriffskontrolle und Nutzerfreundlichkeit gleichermaßen.  

Die Architektur stellt sicher:  
- **Keine sensiblen Daten werden unverschlüsselt übertragen.**  
- **JWT-Token** erlauben eine klare Trennung zwischen Authentifizierung (Identität prüfen) und Autorisierung (Zugriffsrechte prüfen).  
- **Mehrere Login-Methoden** (klassisch und Google OAuth2) erhöhen die Flexibilität und senken die Einstiegshürden für Nutzer.  

Damit bildet die Authentifizierung einen zentralen Bestandteil der Sicherheitsarchitektur von Terminator, der durch diese Sequenzdiagramme nachvollziehbar dokumentiert ist.  

## Mobile App

```mermaid
sequenceDiagram
    title Happy Path

    participant User
    participant MobileAppUI
    participant MobileAppLogic
    participant Backend
    participant NativeCalendarAPI

    activate User
    User->>MobileAppUI: requestBooking()
    deactivate User
    
    activate MobileAppUI
    MobileAppUI->>MobileAppLogic: processValidatedInput(details)
    deactivate MobileAppUI
    
    activate MobileAppLogic
    activate Backend
    MobileAppLogic->>Backend: createBookingRequest(userDetails, requestDetails)
    deactivate MobileAppLogic
    deactivate Backend
    
    activate Backend
    alt Internal Booking successful
    activate Backend
        Backend-->>MobileAppLogic: bookingSuccessful(confirmation)
        activate MobileAppLogic
    else Anruf nötig
        Backend-->>MobileAppLogic: jobAccepted(jobId)
        
        MobileAppLogic->>MobileAppUI: displayWaitingState()
        activate MobileAppUI
        deactivate MobileAppLogic
        deactivate MobileAppUI
        
        Backend->>MobileAppLogic: onBookingSuccess(finalDetails)
        activate MobileAppLogic
        deactivate Backend
    end
    

    par 
        MobileAppLogic->>MobileAppUI: displaySuccess(details)
        activate MobileAppUI
        MobileAppUI-->>MobileAppLogic: displayed
        deactivate MobileAppUI
    and
        MobileAppLogic->>MobileAppLogic: saveToLocalDatabase(details)
    and
        MobileAppLogic->>NativeCalendarAPI: createCalendarEntry(details)
        activate NativeCalendarAPI
        NativeCalendarAPI-->>MobileAppLogic: created
        deactivate NativeCalendarAPI
    end

    deactivate MobileAppLogic
```

### Erläuterung

Das Sequenzdiagramm modelliert den erfolgreichen Buchungsprozess ("Happy Path") der "Terminator"-App aus der Perspektive des mobilen Clients. Es visualisiert die Kette von Interaktionen, die nach der Anfrage des Nutzers beginnt und mit der erfolgreichen Bestätigung des Termins endet. **Die Lebenslinie** `:MobileAppLogic` dient hier als bewusste Abstraktion für die gesamte Geschäftslogik-Schicht der App. Sie fasst die Interaktionen mehrerer Klassen zusammen, die im zugehörigen Klassendiagramm detailliert spezifiziert sind (insbesondere `AppController`, die `Services` und `Repositories`).

---

### Ablauf
Der Prozess startet, nachdem der Nutzer seine Termindaten bestätigt hat (`requestBooking`). Die `MobileAppLogic` sendet eine einzige Anfrage (`createBookingRequest`) an das `:Backend`. An diesem Punkt greift die Kernlogik, visualisiert durch ein `alt`-Fragment: Das Backend entscheidet, ob eine sofortige interne Buchung möglich ist, sofern der Zielkontakt als B2B-Partner im System hinterlegt ist, oder ob der externe Anrufprozess gestartet werden muss. Im ersten Fall antwortet es direkt mit einer Erfolgsnachricht (`bookingSuccessful`). Im zweiten Fall bestätigt es nur die Annahme des Jobs (`jobAccepted`), versetzt die App in einen Wartezustand und meldet den finalen Erfolg erst später über einen **asynchronen Mechanismus (z.B. eine Push-Notification)**, der den `onBookingSuccess`-Flow anstößt.

Nach Erhalt der finalen Erfolgsbestätigung – egal aus welchem Pfad – führt die App-Logik, dargestellt durch ein `par`-Fragment, mehrere Aktionen parallel aus: Sie aktualisiert die Benutzeroberfläche (`MobileAppUI`), speichert den Termin lokal **via** `AppointmentRepository` und synchronisiert ihn mit dem nativen Gerätekalender **via** `NativeCalendarService`.

---

### Geschäftslogik

Das Diagramm macht mehrere wesentliche Geschäftsregeln transparent. Erstens die Abstraktion des Backends: Die mobile App agiert gegen eine einzige Schnittstelle und muss die interne Komplexität des Backends nicht kennen. Zweitens die intelligente Routing-Entscheidung: Das System unterscheidet zwischen einem hoch-effizienten, internen Buchungspfad und dem Standardprozess des Telefonanrufs. Diese Unterscheidung ist ein zentraler Bestandteil des Geschäftsmodells. Drittens wird die Notwendigkeit einer asynchronen Architektur für langlaufende Aufgaben verdeutlicht, um eine reaktionsfähige und nutzerfreundliche Oberfläche zu garantieren, die nicht blockiert. Schließlich stellt die parallele Verarbeitung am Ende sicher, dass nach einem Erfolg alle relevanten Systemteile konsistent aktualisiert werden.

_Sami-Can Durademir_

```mermaid

sequenceDiagram
    title Error Handling: Unreachability

    participant User
    participant MobileAppUI
    participant MobileAppLogic
    participant Backend

    activate Backend
    Backend->>MobileAppLogic: onFailure(reason: 'not_reachable')
    deactivate Backend

    activate MobileAppLogic
    activate MobileAppUI
    MobileAppLogic->>MobileAppUI: displayErrorWithOptions("We couldn't reach anyone.", ["Try again", "Check data", "Cancel"])
    deactivate MobileAppLogic
    deactivate MobileAppUI
    


    alt [User chooses 'retry']
        activate User
        User->>MobileAppUI: retryBooking()
        deactivate User
        MobileAppUI->>MobileAppLogic: forwardUserAction("retry")
        MobileAppLogic->>Backend: retryBookingJob(jobId)

    else [User chooses 'check contact info']
        User->>MobileAppUI: checkContactDetails()
        MobileAppUI->>MobileAppLogic: forwardUserAction("check_details")
        MobileAppLogic->MobileAppUI: navigateToContactScreen()

    else [User chooses 'cancel']
        User->>MobileAppUI: cancelFlow()
        MobileAppUI->>MobileAppLogic: forwardUserAction("cancel")
        MobileAppLogic->MobileAppUI: navigateToPreviousScreen()
    end
```

### Erläuterung

Dieses Sequenzdiagramm ergänzt den Happy Path um ein spezifisches Fehlerbehandlungsszenario: die Unerreichbarkeit des Zielkontakts während des externen Anrufprozesses. Es modelliert die Reaktion der mobilen App auf ein proaktiv vom Backend gemeldetes Problem und stellt die dem Nutzer angebotenen Lösungswege dar. Der Prozess beginnt nicht durch eine Nutzerinteraktion, sondern durch einen asynchronen Event vom Server.

---

### Ablauf

Der Prozess wird durch eine `onFailure`-Nachricht vom `:Backend` initiiert, die den Grund `not_reachable` enthält. Die `:MobileAppLogic` empfängt diese Benachrichtigung und weist die `:MobileAppUI` an, einen Dialog mit einer kontextspezifischen Fehlermeldung und drei Handlungsoptionen anzuzeigen. Ein `alt`-Fragment visualisiert die drei möglichen Pfade, die der Nutzer nun wählen kann:

1.  **Retry:** Der Nutzer wählt die Option, den Prozess erneut zu versuchen. Die App leitet diesen Wunsch an das Backend weiter, indem sie den entsprechenden Job (`retryBookingJob`) erneut anstößt.
2.  **Check data:** Der Nutzer vermutet fehlerhafte Kontaktdaten und wählt die entsprechende Option. Dies löst eine rein clientseitige Navigation zum Bildschirm für die Kontaktdatenpflege aus.
3.  **Cancel:** Der Nutzer entscheidet sich, den gesamten Buchungsvorgang abzubrechen, was zu einer Navigation zum vorherigen Bildschirm führt.

---

### Geschäftslogik

Dieses Fehlerbehandlungsszenario offenbart mehrere strategische Design-Entscheidungen, die auf **Resilienz** und eine **positive User Experience (UX)** abzielen.

* **Graceful Failure:** Statt den Prozess mit einer generischen Fehlermeldung abzubrechen, erkennt das System das spezifische Problem und scheitert "anmutig", indem es dem Nutzer die Kontrolle zurückgibt.
* **Problemorientierte Lösungen:** Die angebotenen Optionen (`Retry`, `Check data`) sind keine technischen Befehle, sondern direkte Lösungsansätze für das zugrundeliegende Geschäftsproblem (ein potenziell verlorener Termin). Dies maximiert die Chance, eine fehlgeschlagene Buchung doch noch erfolgreich abzuschließen.
* **Geteilte Zustandsverwaltung:** Der Ablauf verdeutlicht, dass der Buchungsauftrag (`Job`) ein Zustandsobjekt ist, das sowohl vom Backend als auch vom Client verwaltet wird. Das Backend besitzt den Ausführungszustand, während der Client die Benutzeroberfläche zur Manipulation dieses Zustands bereitstellt.

_Sami-Can Durademir_

---



#### Frontend



### Aktivitätsdiagramm  

#### Backend – Terminbuchung  

![Aktivitätsdiagramm](images/Backend/Aktivitätsdiagramme1.png)  

Das erste Aktivitätsdiagramm stellt den Ablauf einer **Terminbuchung** dar. Dabei wird von einem einfachen Szenario ausgegangen: Ein Kunde möchte einen Termin vereinbaren. Wichtige Details wie die exakte Wahl des Kalenders oder komplexe Zeiträume (z. B. „finde mir einen Termin in diesem Zeitraum, sonst einen alternativen Slot“) werden hier nicht betrachtet. Diese Funktionalität ist prinzipiell vorgesehen, liegt aber außerhalb des dargestellten Ablaufs.  

Der Ablauf gliedert sich in folgende Schritte:  
- Der **Kunde** startet den Prozess über die Benutzeroberfläche mit einer Anfrage nach einem Termin.  
- Das **Backend** übernimmt zunächst die Authentifizierung und Autorisierung. Sollte der Nutzer nicht berechtigt sein, wird ein **403-Fehler** zurückgegeben und der Prozess beendet.  
- Ist der Nutzer autorisiert, wird seine Anfrage weiterverarbeitet. Das Backend sucht in den gespeicherten Daten nach der passenden Organisation.  
- Falls keine passende Organisation gefunden wird, erhält der Kunde eine Fehlermeldung (**400 Bad Request**).  
- Wird die Organisation gefunden, wird der Termin gebucht. Gleichzeitig wird die Organisation über die Buchung informiert und kann diese bestätigen.  
- Der Kunde erhält eine Benachrichtigung über den Status des Termins. Sobald der Termin bestätigt ist, werden die Kalender von Kunde und Organisation automatisch aktualisiert.  

**Begründung:**  
Dieses Aktivitätsdiagramm zeigt die Kernlogik einer Terminbuchung. Es macht klar, dass Fehler wie „Organisation nicht gefunden“ oder „Kunde nicht autorisiert“ frühzeitig abgefangen werden. Gleichzeitig wird ersichtlich, dass Terminator sowohl Nutzer als auch Organisationen aktiv einbindet und über jeden Schritt informiert. Damit wird eine konsistente und transparente Buchungserfahrung gewährleistet.  



#### Backend – Communication Layer  

![Aktivitätsdiagramm](images/Backend/Aktivitätsdiagramme2.png)  

Das zweite Aktivitätsdiagramm beschreibt das Verhalten der **Communication Layer**, die aus dem **Contact Agent Service** und dem **AI Model** besteht. Diese Schicht ist notwendig, um Organisationen einzubinden, die keine direkte API-Schnittstelle besitzen, und um Benutzeranfragen automatisch zu übersetzen.  

Der Ablauf gliedert sich in folgende Schritte:  
- Der **User Management Service** leitet eine Termin-Anfrage an den Contact Agent Service weiter.  
- Der **Contact Agent Service** empfängt die Anfrage und analysiert den Inhalt.  
- Abhängig vom Ergebnis entscheidet der Contact Agent, ob die Organisation über einen automatischen Kanal (E-Mail oder SMS) kontaktiert werden soll oder ob ein direkter Anruf notwendig ist.  
- Falls Textnachrichten nötig sind, erstellt das **AI Model** automatisch die Nachricht im passenden Format. Diese Nachricht wird dann durch den Contact Agent verschickt.  
- Alternativ kann der Contact Agent auch einen **Telefonanruf** auslösen, um die Organisation direkt zu erreichen.  
- Das Ergebnis der Kommunikation (z. B. Bestätigung oder Ablehnung eines Termins) wird zurück an den Appointment Service gesendet, sodass der Gesamtprozess abgeschlossen werden kann.  

**Begründung:**  
Dieses Diagramm verdeutlicht, wie Terminator trotz fehlender technischer Schnittstellen flexibel bleibt. Durch die Verbindung von AI Model und Contact Agent können auch Organisationen erreicht werden, die nur per Telefon oder E-Mail arbeiten. Gleichzeitig wird die Kommunikation durch **gRPC** besonders effizient gestaltet, da hier schnelle Datenübertragung und geringe Latenz entscheidend sind.  


**Fazit:**  
Die beiden Aktivitätsdiagramme ergänzen sich:  
- Das erste zeigt die **fachliche Sicht auf die Terminbuchung** – Kunde, Backend und Organisation arbeiten eng zusammen.  
- Das zweite zeigt die **technische Umsetzung der Kommunikation** – wie Terminator auch mit Organisationen umgehen kann, die keine API-Schnittstellen anbieten.  

Damit wird sowohl die **Geschäftslogik** als auch die **technische Integrationslogik** klar dokumentiert.  


## Mobile App
![Aktivitätsdiagramm](images/mobile/Aktivitätsdiagramm_1.png)
### Erläuterung

Dieses Aktivitätsdiagramm visualisiert den gesamten End-to-End-Prozess von der Terminanfrage des Nutzers bis zum Beginn der eigentlichen Terminplanung. Der Fokus liegt hierbei auf der **Monetarisierungslogik** und der Interaktion zwischen den vier Hauptakteuren: dem `User`, der `Mobile App`, dem `Backend` und dem externen Zahlungsdienstleister `Stripe`. Das Diagramm stellt den Entscheidungsprozess dar, der bestimmt, ob ein Nutzer für eine Buchung bezahlen muss (Paywall).

---

### Ablauf

Der Prozess beginnt mit der Eingabe des Terminwunsches durch den `User`. Die `Mobile App` sendet diese Anfrage zur Analyse an das `Backend`, welches zunächst die Nutzereingabe verarbeitet und den dazugehörigen Nutzerprofil- sowie den aktuellen Abonnement-Status lädt.

Das `Backend` gibt den Status und die bisherige Nutzung an die `Mobile App` zurück. Hier findet die zentrale Entscheidung statt: Ist eine Zahlung erforderlich? Die Bedingung `[!subscriptionActive and freeUsed >= 3]` (gleichbedeutend mit `yes`) implementiert eine Paywall für Nutzer, die noch keine Kunden sind und ihr Kontingent an freien Buchungen aufgebraucht haben. Falls keine Zahlung nötig ist (`[subscriptionActive or freeUsed < 3]`), wird der Bezahlvorgang übersprungen und die Terminplanung direkt fortgesetzt.

Muss der Nutzer bezahlen, wird ihm eine entsprechende Bezahlschranke angezeigt (`Show paywall (plans&price)`) die eine Auswahl an Abbonements beinhaltet. Nach der Auswahl durch den Nutzer erzeugt die `Mobile App` eine sichere `Checkout-Session` und präsentiert das native Bezahlformular von `Stripe` (`Stripe PaymentSheet`). Der Nutzer gibt seine Daten direkt in dieser sicheren Umgebung ein. `Stripe` verarbeitet die Transaktion. Bei Erfolg (`[yes]`) sendet `Stripe` eine Bestätigung an das `Backend`, welches umgehend den Abonnement-Status des Nutzers aktualisiert. Parallel dazu zeigt die App dem Nutzer die erfolgreiche Zahlung an. Alle erfolgreichen Pfade – ob mit oder ohne Bezahlung – münden im finalen Zustand `Continue scheduling`.

---

### Geschäftslogik

Dieses Diagramm offenbart die fundamentalen Geschäftsregeln der Monetarisierung und die technische Architektur dahinter.

* **Freemium/Metered-Modell:** Die Kernlogik basiert auf einem nutzungsbasierten Modell. Nutzer erhalten eine festgelegte Anzahl freier Aktionen (hier: 3 Buchungen), bevor eine Zahlung fällig wird. Dies senkt die Einstiegshürde und ermöglicht es Nutzern, den Dienst zu testen, bevor sie dafür bezahlen.

* **Klare Trennung der Verantwortlichkeiten (Separation of Concerns):** Die Swimlanes zeigen eine saubere Architektur:
   * **Backend als "Single Source of Truth":** Das Backend allein entscheidet über die Notwendigkeit einer Zahlung. Dies verhindert Manipulationen auf der Client-Seite und zentralisiert die Geschäftslogik.
   * **Mobile App als Orchestrator:** Die App steuert den User-Flow, rendert die Benutzeroberfläche und integriert externe Dienste, ohne selbst kritische Geschäftsregeln zu halten.
   * **Stripe für Sicherheit und Compliance:** Die Auslagerung der Zahlungsabwicklung an `Stripe` ist eine strategische Entscheidung. Sie stellt die Einhaltung von Sicherheitsstandards (PCI-DSS, SCA) sicher und reduziert die Eigenentwicklungskomplexität massiv.

* **Nahtlose User Experience (UX):** Durch die Integration des `Stripe PaymentSheet` direkt in der App wird der Nutzer nicht auf eine externe Webseite weitergeleitet. Dieser integrierte Ansatz schafft Vertrauen und reduziert die Abbruchrate während des Bezahlvorgangs erheblich.

* **Transaktionale Konsistenz:** Die sofortige Aktualisierung des Abonnement-Status im `Backend` nach erfolgreicher Zahlung stellt sicher, dass der Nutzer seine neu erworbenen Rechte ohne Verzögerung nutzen kann.

>Sami-Can Durademir
---
![Aktivitätsdiagramm](images/mobile/Aktivitätsdiagramm_2.png)

### Erläuterung

Dieses Aktivitätsdiagramm modelliert den Prozess der **intelligenten Terminkonfliktlösung** aus Sicht der mobilen App. Es beschreibt den Workflow, der ausgelöst wird, nachdem ein Nutzer seinen Terminwunsch formuliert hat. Der Fokus liegt auf der automatisierten Erkennung von Terminkollisionen mit dem nativen Gerätekalender und den verschiedenen, dem Nutzer angebotenen Lösungspfaden.

---

### Ablauf

Der Prozess startet, wenn der `User` eine Terminanfrage in freier Textform stellt (`Write appointment request`). Die `Mobile App` empfängt diese Anfrage und leitet sofort einen Verarbeitungsprozess ein:

1. **Analyse:** Mittels Natural Language Processing (NLP) werden Absicht (`intent`) und relevante Daten (`entities` wie Datum, Uhrzeit, Teilnehmer) aus dem Text extrahiert.
2. **Konfliktprüfung:** Die App greift auf den nativen Kalender des Geräts zu und prüft, ob der gewünschte Zeitpunkt bereits belegt ist.

Wird ein Konflikt festgestellt, informiert die App den Nutzer (`send conflict message`). Der Nutzer hat nun die Wahl (`User Choice`) zwischen drei Optionen: die Anfrage zu ändern (`change request`), den Konflikt zu ignorieren und trotzdem fortzufahren (`proceed anyway`) oder die App nach Alternativen suchen zu lassen (`find alternative`).

Entscheidet sich der Nutzer für die Alternativsuche, durchsucht die App den Kalender nach freien Zeitfenstern (`Query native calendar for free slots`). Abhängig von den Voreinstellungen des Nutzers wird entweder die Liste der Vorschläge zur manuellen Auswahl angezeigt (`select alternative slot`) oder der Prozess wird bei aktivierter `auto-continue`-Funktion automatisch fortgesetzt. Alle erfolgreichen Pfade münden schließlich im nächsten Schritt des Buchungsprozesses (`Continue scheduling`).

---

### Geschäftslogik

Dieses Diagramm verdeutlicht mehrere Kernaspekte des Geschäftsmodells und des Nutzererlebnisses, die auf Effizienz und Intelligenz abzielen:

* **Proaktive Problemlösung:** Anstatt eine Anfrage bei einem Konflikt einfach abzulehnen, agiert die App als proaktiver Assistent. Sie identifiziert das Problem, informiert den Nutzer und bietet sofort mehrere Lösungsstrategien an. Dies wandelt eine potenziell frustrierende Erfahrung in einen produktiven Dialog um.

* **Reduzierung der kognitiven Last:** Durch das automatische Parsen der Anfrage und das proaktive Suchen nach Alternativen nimmt die App dem Nutzer wesentliche Denkarbeit ab. Die Terminfindung wird von einer manuellen Suchaufgabe zu einem einfachen Bestätigungsprozess.

* **Flexibilität und Benutzerkontrolle:** Das System bevormundet den Nutzer nicht. Mit Optionen wie `auto-continue` oder der manuellen Auswahl von Alternativen behält der Nutzer stets die volle Kontrolle. Die `auto-continue`-Funktion ist ein gutes Beispiel für anpassbare Automatisierung, die sowohl Power-Usern (Effizienz) als auch vorsichtigeren Nutzern (Kontrolle) gerecht wird.

* **Tiefe Systemintegration:** Die direkte Anbindung an den nativen Kalender ist ein zentrales Wertversprechen. Die App arbeitet mit den bestehenden Daten des Nutzers, vermeidet redundante Dateneingaben und integriert sich nahtlos in dessen digitalen Alltag.

> Hinweis zur Abstraktion
>
>In diesem Diagramm wird bewusst auf die explizite Darstellung des Backends verzichtet. Aktionen wie die NLP-Analyse der Anfrage oder die Kommunikation von Konflikten, die technisch eine Server-Interaktion erfordern können, sind zur besseren Lesbarkeit und zur Fokussierung auf den User-Flow in der Swimlane `Mobile App` zusammengefasst. Die detaillierte Client-Server-Kommunikation ist im Aktivitätsdiagramm zur Zahlungsabwicklung modelliert.

>Sami-Can Durademir
---

## Frontend

### Zustandsdiagramm  

#### Backend  

![Zustandsdiagramm](images/Backend/Zustandsdiagramme.png)  

Das Zustandsdiagramm beschreibt die möglichen **Lebenszyklen eines Termins** innerhalb des Terminator-Backends. Jeder Termin bewegt sich durch definierte Zustände, abhängig davon, wie Nutzer, Organisationen und das System selbst miteinander interagieren.  

**Erläuterung der wichtigsten Zustände und Übergänge:**  

- **Ruhe (Startzustand)**  
  Der Prozess beginnt im Zustand „Ruhe“. Hier liegt noch keine Anfrage vor, und das System wartet auf eine Eingabe durch den Nutzer.  

- **Eingabeprüfung**  
  Sobald eine Anfrage gestartet wird, prüft das Backend die Eingaben. Stimmen die Daten nicht (z. B. ungültige Felder), wird der Nutzer informiert. Das System sendet über den **User Service** eine Fehlermeldung an die UI.  

- **Fehlermeldung & Wiederholungen**  
  Der Nutzer kann die Eingabe erneut versuchen. Das Diagramm zeigt, dass nach **drei fehlgeschlagenen Versuchen** keine weiteren Eingaben akzeptiert werden. Dies ist eine Sicherheitsmaßnahme, um Missbrauch oder Endlosschleifen zu verhindern.  

- **Termin buchen**  
  Sind die Eingaben korrekt, wird der **Contact Agent** beauftragt, den Termin zu buchen. Hier kann es zu zwei möglichen Verläufen kommen:  
  1. Der Termin wird erfolgreich gebucht.  
  2. Der Termin kann nicht gebucht werden, woraufhin der Nutzer erneut eine Eingabe versuchen kann (solange die maximale Anzahl an Versuchen nicht überschritten wird).  

- **Notification Service**  
  Sobald ein Termin erfolgreich gebucht wurde, informiert der Notification Service den Nutzer und die Organisation über den neuen Termin.  

- **Endzustand**  
  Der Prozess endet entweder mit einem erfolgreich gebuchten Termin oder mit einer Fehlermeldung nach drei erfolglosen Versuchen.  

**Warum diese Sicht wichtig ist:**  

Das Zustandsdiagramm macht deutlich, dass Terminator nicht nur die **Buchung** selbst abbildet, sondern auch mögliche Fehler- und Ausnahmefälle berücksichtigt. Wichtige nicht-funktionale Anforderungen wie **Fehlertoleranz** und **Datenkonsistenz** werden damit unterstützt:  
- Fehlerhafte Eingaben werden nicht einfach ignoriert, sondern aktiv behandelt.  
- Durch die Begrenzung der Versuche wird verhindert, dass das System durch Endlosschleifen belastet wird.  
- Erfolgreiche Buchungen werden zuverlässig durch Benachrichtigungen bestätigt, wodurch Nutzer und Organisationen stets synchronisiert sind.  

**Fazit:**  
Das Zustandsdiagramm stellt sicher, dass die Daten im System konsistent bleiben und dass die Prozesse für Terminbuchungen robust und nachvollziehbar ablaufen. Es ist damit ein zentrales Werkzeug, um Fehler wie doppelte Buchungen oder unklare Terminstatus zu vermeiden.  

## Mobile App
```mermaid
---
title: State Diagram - Mobile App Behavior
---
stateDiagram-v2
    %% Terminator Mobile App - UI State Machine
    [*] --> Ready_for_Input

    Ready_for_Input: entry / displayChatInterface()

    Ready_for_Input --> Processing_Request: userSubmitsPrompt(data) / sendInitialRequest(data)

    Processing_Request: entry / displayLoadingAnimation()

    state choice_state_1 <<choice>>
    Processing_Request --> choice_state_1: backendResponseReceived

    choice_state_1 --> Awaiting_Payment       : [paymentRequired]
    choice_state_1 --> Awaiting_Call_Result   : [callInitiated]
    choice_state_1 --> Process_Successful     : [directBookingSuccessful]
    choice_state_1 --> Process_Failed         : [invalidRequest]
    choice_state_1 --> Process_Failed         : [else]

    %% Paywall
    Awaiting_Payment: entry / displayPaywall()
    Awaiting_Payment --> Processing_Request : paymentSuccessful(token) / sendPaymentToken(token)
    Awaiting_Payment --> Process_Failed     : paymentFailed
    Awaiting_Payment --> Ready_for_Input    : userCancelsPayment

    %% Call in progress
    Awaiting_Call_Result: entry / displayWaitingStatus("Arranging your appointment...")
    Awaiting_Call_Result: do / subscribeToUpdates()
    Awaiting_Call_Result: exit / unsubscribe()

    state choice_state_2 <<choice>>
    Awaiting_Call_Result --> choice_state_2: backendUpdateReceived

    choice_state_2 --> Process_Successful    : [success]
    choice_state_2 --> Process_Failed        : [failure]
    choice_state_2 --> Awaiting_User_Decision: [alternativeOffered]
    %% Auto-Continue (falls aktiviert) -> akzeptiere Alternative ohne Nutzer:
    choice_state_2 --> Processing_Request    : [alternativeOffered && autoContinue] / sendAutoDecision()
    choice_state_2 --> Process_Failed        : [else]

    %% Nutzerentscheidung
    Awaiting_User_Decision: entry / displayAlternative(details)
    Awaiting_User_Decision --> Awaiting_Call_Result : userMakesChoice(decision) / sendDecisionToBackend(decision)

    %% Timeouts & Abbruch
    Awaiting_Call_Result --> Process_Failed : after 60s / showTimeout()
    Awaiting_Call_Result --> Ready_for_Input: userCancels

    %% Erfolg & Misserfolg
    Process_Successful: entry / displaySuccessBanner(), saveToCalendar()
    Process_Successful --> Ready_for_Input : after 5s

    Process_Failed: entry / displayErrorWithOptions()
    Process_Failed --> Ready_for_Input : userAcknowledgesError

    %% Hinweis
```
### Erläuterung

Dieses UML-Zustandsdiagramm modelliert den vollständigen Lebenszyklus und das dynamische **Verhalten** der mobilen "Terminator"-App während des Kernprozesses der Terminbuchung. Im Gegensatz zu anderen Diagrammen, die die statische Struktur (Bausteinsicht) oder die Verteilung (Verteilungssicht) zeigen, fokussiert diese Laufzeitsicht darauf, in welchen **Zuständen** sich die App befinden kann und durch welche **Ereignisse** (Events) sie ihren Zustand ändert.

>Hinweis:
>Das Backend wird als eine "Black Box" behandelt, von welcher die Mobile App asynchrone Ereignisse empfängt. Es visualisiert, wie App auf Nutzerinteraktionen, Netzwerkantworten und Zeitüberschreitungen reagiert und dabei stets in einem definierten bzw. determinierten Zustand verbleibt.

---

### Ablauf

Der Prozess beginnt im Ruhezustand `Ready_for_Input`. Ein `userSubmitsPrompt`-Ereignis versetzt die App in den kurzen Zustand `Processing_Request`, in dem die initiale Anfrage an das Backend gesendet wird.

Die erste Antwort des Backends (`backendResponseReceived`) führt zu einem **Entscheidungspunkt**, der die App in einen von vier Hauptpfaden leitet:

1. `Awaiting_Payment`: Falls die Geschäftslogik eine Zahlung erfordert.
2. `Awaiting_Call_Result`: Der Standardpfad für den langlaufenden, asynchronen Anrufprozess.
3. `Process_Successful`: Der schnelle "Happy Path", falls eine sofortige B2B-Buchung möglich war.
4. `Process_Failed`: Wenn die initiale Anfrage ungültig war.

Der zentrale Wartezustand ist `Awaiting_Call_Result`. Dieser kann durch verschiedene Ereignisse verlassen werden: ein `backendUpdateReceived`, eine `userCancels`-Aktion oder ein `after 60s`-Timeout. Ein Backend-Update führt zu einem weiteren Entscheidungspunkt, der zwischen Erfolg, Misserfolg und dem Anbieten einer Alternative (`Awaiting_User_Decision`) unterscheidet. Alle Pfade enden schließlich in den finalen, aber temporären Zuständen `Process_Successful` oder `Process_Failed`, von denen aus die App wieder in den Ausgangszustand `Ready_for_Input` zurückkehrt, um für die nächste Interaktion bereit zu sein.


---
### Geschäftslogik

Dieses Zustandsdiagramm offenbart kritische Geschäfts- und Architekturlogiken, die in anderen Diagrammen nicht sichtbar sind:

* **Event-Driven Client:** Das Diagramm beweist, dass die Mobile App nicht nur ein einfacher Sender von Anfragen ist, sondern ein **reaktives, ereignisgesteuertes System**. Sie reagiert auf unvorhersehbare, asynchrone Ereignisse vom Backend (`backendUpdateReceived`) und der Benutzeroberfläche (`userCancels`).

* **Client-seitiges State Management:** Es wird deutlich, dass die App eine komplexe Zustandslogik besitzt. Sie weiß zu jeder Zeit, ob sie auf eine Zahlung, einen Anruf oder eine Nutzerentscheidung wartet. Dieses explizite Zustandsmanagement auf dem Client ist die Grundlage für eine robuste und transparente User Experience, die den Nutzer nie im Unklaren lässt.

* **Robustheit und Fehler-Toleranz:** Der Prozess ist explizit darauf ausgelegt, Fehlerfälle und Ausnahmen "anmutig" (gracefully) zu behandeln. Die Modellierung von **Timeouts** (`after 60s`) und expliziten **Nutzerabbrüchen** (`userCancels`) stellt sicher, dass die App niemals in einem undefinierten Zustand stecken bleibt, sondern immer zu einem sicheren Ausgangspunkt zurückkehrt.

* **Automatisierung vs. Nutzerkontrolle:** Die `autoContinue`-Logik ist als direkter, bedingter Übergang modelliert. Dies zeigt, wie eine Geschäftsregel das Systemverhalten direkt steuert, um Effizienz zu maximieren, während der `Awaiting_User_Decision`-Zustand sicherstellt, dass der Nutzer in kritischen Momenten die volle Kontrolle behält.

---
#### Frontend
## 7. Verteilungssicht

### Backend

![Verteilungssicht](images/Backend/verteilungssicht2.png)

Die Verteilungssicht beschreibt die technische Infrastruktur, auf der Terminator betrieben wird. Das System läuft in einer **EU-Cloud**; jede Backend-Komponente wird als **Container** deployt (z. B. Kubernetes/Container-Orchestrierung). So können Services unabhängig voneinander skaliert, ausgetauscht oder gewartet werden, ohne den Gesamtbetrieb zu beeinträchtigen.

#### Knoten & Zuordnung der Softwareartefakte

- **REST API Gateway (Application Server)**
  - Aufgabe: zentraler Eintrittspunkt für Mobile/Web-Clients; Routing, Throttling, Auth-Weitergabe (JWT), API-Versionierung.
  - Kommunikation: HTTP/REST nach außen; intern REST/gRPC zu Services.
  - Skalierung: horizontal (mehrere Replikate hinter einem Load Balancer).

- **User Management Service (Application Server)**
  - Aufgabe: Authentifizierung/Autorisierung, Benutzerprofile, Token-Issuing.
  - Abhängigkeiten: **PostgreSQL** (persistente Daten), **Redis** (Token-/Session-Cache), **Stripe** (optional, falls user-gebundene Zahlvorgänge).
  - Kommunikation: REST (synchrone CRUD-Operationen), **Kafka** (Events: „UserCreated“, „UserUpdated“).

- **Organization Management Service (Application Server)**
  - Aufgabe: Organisationen, Öffnungszeiten/Time-Slots, Stripe-Onboarding je Organisation.
  - Abhängigkeiten: **PostgreSQL** (Stammdaten), **Redis** (Hot-Lookup für Organisations-/Slot-Daten), **Stripe** (Konten/Payments).
  - Kommunikation: REST, **Kafka** (Domänenereignisse, z. B. „OrganizationVerified“).

- **Appointment Scheduler (Application Server)**
  - Aufgabe: Terminplanung, Kollisionserkennung, Kalenderabgleich.
  - Abhängigkeiten: **PostgreSQL** (Transaktionen/Locks), **Kafka** (Event-Outbox: „AppointmentBooked“, „AppointmentCancelled“).
  - Kommunikation: REST (synchrone Buchungen), Kafka (asynchron für Benachrichtigung/Prozessketten).

- **Notification Service (Application Server)**
  - Aufgabe: Versand von SMS/E-Mails/Voice-Calls; Zustellstatus.
  - Abhängigkeiten: **Kafka** (Ereignisse konsumieren), externe Provider (Twilio/Vonage).
  - Kommunikation: asynchron (Consumer); optional REST Admin-API.

- **Communication Layer**
  - **Contact Agent Service (Application Server)**  
    Aufgabe: Wenn keine API vorhanden ist, kommuniziert er mit Organisationen via E-Mail/SMS/Call, generiert/liest Antworten.
    Kommunikation: **gRPC** ↔ **AI Model** (niedrige Latenz, binäre Protobuf-Payloads); **Kafka** für Ergebnisereignisse.
  - **AI Model (Application Server mit GPU)**
    - Aufgabe: Sprach-/Texterkennung, Prompt-Verarbeitung, Textgenerierung (z. B. E-Mail-Entwürfe, SMS-Templates).
    - **Warum GPU?** Viele Inferenz-Workloads (LLM/ASR/TTS) sind massiv parallel. **GPUs** beschleunigen Matrix-Operationen deutlich und reduzieren die **Latenz** gegenüber CPU-only um Größenordnungen. Für Nutzer spürbar: schnellere Antworten bei natürlicher Sprache und bei der automatischen Erstellung von Kontakttexten.
    - Kommunikation: **gRPC** (AI-RPCs), internes REST für Admin/Health; nutzt lokalen Model-Cache/Weights.

- **Datenhaltung**
  - **PostgreSQL (Datenbankserver)**
    - Aufgabe: persistente, transaktionale Speicherung (Benutzer, Organisationen, Termine, Audit).
    - Betrieb: EU-Region, verschlüsselte Volumes, ggf. HA-Setup mit Replikation/Failover.
  - **Redis (In-Memory-Datenbank)**
    - **Warum Redis?**  
      1) **User Management**: Token-Blacklists, Session-Fingerprints, Rate-Limits → **schnelle Key-Value-Zugriffe**.  
      2) **Organization/Appointment**: **Hot-Caches** für Organisations-/Slot-Daten (z. B. „nächste freie Slots“), um wiederkehrende Lesezugriffe zu beschleunigen und die DB zu entlasten.
    - Betrieb: In-Memory Cluster, optional Persistenz (AOF/RDB) je nach Use-Case.

- **Messaging**
  - **Kafka (Messages)**
    - Aufgabe: Event-Backbone für lose Kopplung und **Resilienz**. Services veröffentlichen Domänenereignisse (Outbox-Pattern), andere konsumieren diese unabhängig (z. B. Notification).
    - Nutzen: Backpressure, Replays, entkoppelte Skalierung (Produzenten/Consumer separat skalierbar).

- **Externe Dienste**
  - **Stripe** (REST): Zahlungsfluss/Onboarding je Organisation. Out-of-process gehalten, um PCI-Scope zu minimieren.

#### Netz & Protokolle

- **HTTP/REST**: Standard für Client↔Gateway und CRUD-artige Interaktionen zwischen Services.
- **gRPC (HTTP/2, Protobuf)**: Performance-kritische interne Calls (AI Model ↔ Contact Agent) – **niedrigere Latenz**, **höherer Durchsatz**, **Bidirectional Streaming**.
- **Kafka**: Asynchrones Eventing: robuste Verarbeitung bei Lastspitzen, **At-least-once**-Semantik, Reprocessing bei Fehlern.

#### Skalierung, Verfügbarkeit & Sicherheit

- **Skalierung**
  - Horizontal pro Service (ReplicaSets/Autoscaler); AI-Modelle zusätzlich **GPU-NodePools** mit separaten Scaling-Policies.
  - Caches (Redis) verringern Latenzen und Datenbank-Last; Kafka konsumiert mit Consumer-Groups (Skalierung über Partitionen).

- **Hochverfügbarkeit**
  - Mehrere Replikate pro kritischem Service, Readiness/Liveness-Probes, Rolling Updates.
  - Datenbanken mit **HA-Setup** (Postgres-Replikation, automatisches Failover), Redis-Cluster mit Sentinel/Cluster-Mode.
  - **Multi-AZ** Deployment innerhalb der EU-Region, um Zonen-Ausfälle abzufangen.

- **Datenresidenz & Compliance**
  - **Alle Datenverarbeitungen** und **Speicher** in **EU-Regionen** (DSGVO-Konformität).
  - **Transportverschlüsselung (TLS)** überall; **at-rest-Encryption** für Volumes/Backups.
  - Secrets/Keys in Secret-Stores (z. B. KMS/Secrets-Manager), striktes RBAC/Least-Privilege.

- **Observability**
  - Zentrales **Logging**, **Metrics** (Latenz, Fehlerraten, Queue-Lag), **Tracing** (z. B. verteilte Traces über Gateway→Service→Kafka).
  - Dashboards/Alerts (SLOs: Verfügbarkeit, Buchungs-Latenz, Fehlerrate Notification).

#### Begründung für die Verteilung

- **GPU beim KI-Service** reduziert Antwortzeiten bei Inferenz (LLM/ASR/TTS) signifikant und verbessert UX bei sprachgetriebenen Flows.
- **Redis** in **User Management** (Security/Rate-Limiting/Token-Cache) und **Organization/Appointment** (Hot-Slot-Caches) senkt Latenzen und schützt Postgres vor Lastspitzen.
- **Kafka** entkoppelt kritische Pfade (Buchung → Benachrichtigung), bietet Replays und erhöht die Robustheit.
- **gRPC** zwischen AI-kritischen Komponenten vermeidet Overhead von JSON/REST und ermöglicht Streaming-Szenarien.

**Fazit:**  
Die Deployment-Architektur trennt Zuständigkeiten klar, erlaubt **zielgerichtete Skalierung** (inkl. GPU-Pools), wahrt **DSGVO-Konformität** durch EU-Regionen und kombiniert **REST, gRPC und Kafka** so, dass sowohl **Performance** (KI-Pfade) als auch **Resilienz** (Event-Backbone) gewährleistet sind.

#### Mobile App
![Verteilungssicht](images/mobile/verteilungssicht.png)
### Erläuterung

Dieses UML-Verteilungsdiagramm illustriert die physische Systemarchitektur der "Terminator"-Anwendung aus der Perspektive der **Mobile App**. Es zeigt, auf welchen Geräten die App-Komponenten laufen und wie sie mit dem Backend-System interagieren.

Die Architektur gliedert sich in zwei Hauptbereiche:

**Client-Seite:** Um den plattformspezifischen Anforderungen gerecht zu werden, werden zwei **repräsentative Client-Knoten** vom Typ `<<device>>` dargestellt: ein `Apple iPhone` und ein `Google Pixel`. Jeder Knoten beherbergt eine `<<executionEnvironment>>` (iOS bzw. Android OS), in der das jeweilige App-Artefakt (`TerminatorApp.ipa` oder `TerminatorApp.apk`) ausgeführt wird. Innerhalb dieses Artefakts sind die wesentlichen Software-`<<component>>`en der App deployt. Eine entscheidende Unterscheidung ist die jeweilige **Native Access Komponente** (`iOS Native Access` vs. `Android Native Access`), welche die Notwendigkeit für separate Darstellungen begründet. Aus Gründen der Übersichtlichkeit werden beispielhaft Smartphones gezeigt; die abgebildete Architektur ist jedoch repräsentativ und gilt gleichermaßen für Tablets (iPadOS/Android), da keine abweichende Verteilungsstruktur vorliegt.

**Server-Seite & Kommunikation:** Das gesamte Backend wird aus Sicht der App als eine einzige **"Black Box"** dargestellt – ein `<<device>>`-Knoten namens `Terminator Backend`. Dies spiegelt die klare Trennung der Zuständigkeiten im Projekt wider. Der einzige für die Mobile App sichtbare und relevante Interaktionspunkt ist die darauf deployte `<<component>> Terminator REST API`. Die Kommunikation zwischen den mobilen Clients und dem Backend erfolgt ausschließlich gesichert über das `HTTPS`-Protokoll.

### Geschäftslogik

Die Verteilung der Geschäftslogik folgt einem klassischen **Client-Server-Modell**, bei dem die Mobile App als **intelligenter Rich-Client** agiert.

**Logik auf dem Client (Mobile App):**
* Die `UI/Chat`-Komponente ist für die gesamte Nutzerinteraktion, die Entgegennahme des Terminwunsch-Kontexts sowie für Live-Validierungen während der Eingabe zuständig.
* Der `Auth Client` verwaltet die Authentifizierung des Nutzers über externe Anbieter (Google/Apple) und die sichere Handhabung von Authentifizierungs-Tokens.
* Die `Native Access`-Komponente implementiert die Geschäftslogik für die Integration mit nativen Gerätefunktionen, insbesondere das Schreiben von Terminen in den Kalender und den Zugriff auf Kontakte für Benachrichtigungen.
* `Secure Storage` stellt die sichere, persistente Speicherung von sensiblen Daten wie Tokens oder Nutzerpräferenzen direkt auf dem Gerät sicher.

**Logik auf dem Server (Backend):**
* Die `Terminator REST API` dient als zentrales Gateway für die gesamte Kern-Geschäftslogik. Sie nimmt die Anfragen der App entgegen und orchestriert alle serverseitigen Prozesse.
* Dahinter verbergen sich die zentralen Domänen-Logiken wie die Verarbeitung und Interpretation des Terminwunschs, die Verwaltung von Nutzerprofilen und deren Berechtigungen (**Free-Trial-Logik**), die Abwicklung von Bezahlvorgängen sowie die Ausführung des eigentlichen Terminvereinbarungs-Jobs durch den `Contact Agent Service`.

Diese Aufteilung stellt sicher, dass die App für eine **reaktive und ansprechende User Experience** verantwortlich ist, während die **komplexe, zustandsbehaftete und sicherheitskritische Geschäftslogik** zentral im Backend gekapselt ist.
_Sami-Can Durademir_
#### Frontend
---

## 8. Querschnittliche Konzepte  

Die querschnittlichen Konzepte sind grundlegende Prinzipien und Lösungsansätze, die sich durch das gesamte System ziehen und nicht nur auf ein einzelnes Modul beschränkt sind. Sie bilden das Fundament, auf dem die Qualität, Sicherheit und Erweiterbarkeit von Terminator beruhen.  

- **Sicherheit**  
  Sicherheit ist ein zentrales Anliegen des Systems. Sie betrifft sowohl die Authentifizierung (wer ist der Nutzer?) als auch die Autorisierung (welche Rechte hat der Nutzer?). Alle Datenübertragungen erfolgen ausschließlich verschlüsselt (TLS). Sensible Informationen wie Login-Daten oder Terminhistorien werden nie im Klartext gespeichert. Zusätzlich müssen alle Prozesse DSGVO-konform sein: Nutzer haben jederzeit das Recht, ihre Daten einzusehen, zu löschen oder zu korrigieren. Diese Anforderungen sind nicht auf einen einzelnen Service beschränkt, sondern betreffen das gesamte System.  

- **Logging und Monitoring**  
  Um Stabilität und Transparenz sicherzustellen, ist ein zentrales Logging- und Monitoring-System integriert. Jeder Service protokolliert Fehler, Warnungen und relevante Systemereignisse. Diese Daten werden zentral gesammelt und analysiert, um Probleme frühzeitig zu erkennen. Zusätzlich liefert das Monitoring Kennzahlen wie Antwortzeiten oder Auslastung, was für Betreiber entscheidend ist, um die Verfügbarkeit und Performance des Systems kontinuierlich sicherzustellen.  

- **Mehrsprachigkeit**  
  Terminator richtet sich an eine heterogene Nutzergruppe, von der viele nicht über ausreichende Sprachkenntnisse verfügen. Deshalb wurde Mehrsprachigkeit als querschnittliches Konzept implementiert. Sowohl die Benutzeroberflächen als auch Benachrichtigungen und Sprachdialoge unterstützen mehrere Sprachen. Die Architektur stellt sicher, dass Texte, E-Mails und Benachrichtigungen dynamisch übersetzt und je nach Nutzerprofil angepasst werden können.  

- **API-Design**  
  Das Backend bietet standardisierte REST-Endpunkte an, die nach dem Muster `/api/v1/...` gestaltet sind. Dieses konsistente API-Design vereinfacht die Integration für externe Partner und erleichtert die Erweiterung des Systems. Für die Zukunft ist außerdem vorgesehen, an ausgewählten Stellen gRPC-Schnittstellen zu nutzen, wenn besonders schnelle und effiziente Kommunikation notwendig ist.  

- **Benachrichtigungskanäle**  
  Die Kommunikation mit den Nutzern und Organisationen erfolgt über mehrere Kanäle: SMS, Telefonie und E-Mail. Diese Vielfalt stellt sicher, dass das System unabhängig von technischen Voraussetzungen oder Präferenzen genutzt werden kann. Alle Kanäle sind modular angebunden, sodass bei Bedarf weitere Kommunikationswege (z. B. WhatsApp oder Push-Benachrichtigungen) integriert werden können.  

Diese Konzepte gewährleisten, dass Terminator als System konsistent, sicher und flexibel bleibt – unabhängig davon, wie groß die Nutzerbasis oder die technische Vielfalt der angebundenen Organisationen ist.  

---

## 9. Architekturentscheidungen  

Die Architekturentscheidungen wurden bewusst getroffen, um die zuvor definierten Qualitätsziele zu erfüllen. Jede Entscheidung basiert auf einer Abwägung zwischen Flexibilität, Performance, Sicherheit und Zukunftsfähigkeit.  

- **Microservice-Architektur**  
  Terminator wurde als Sammlung von Microservices entworfen. Diese Entscheidung erhöht die Skalierbarkeit und Flexibilität. Jeder Service kann unabhängig voneinander entwickelt, getestet und deployed werden. Das reduziert die Komplexität und ermöglicht schnelle Anpassungen bei Änderungen der Anforderungen.  

- **PostgreSQL als Datenbank**  
  PostgreSQL wurde als zentrale Datenbank gewählt, da sie zuverlässig, performant und Open Source ist. Sie unterstützt komplexe Abfragen und gewährleistet hohe Datenintegrität. Besonders für ein System wie Terminator, das viele Relationen zwischen Nutzern, Organisationen und Terminen verwaltet, ist PostgreSQL eine stabile und bewährte Lösung.  

- **Twilio/Vonage als Kommunikationsprovider**  
  Für die Integration von SMS, Telefonie und E-Mail wurden externe Provider wie Twilio oder Vonage ausgewählt. Diese Anbieter sind weltweit verfügbar, hoch skalierbar und bieten eine stabile Infrastruktur. Dadurch kann Terminator die Kommunikation mit Nutzern und Organisationen sicherstellen, ohne eigene Infrastruktur für diese Kanäle betreiben zu müssen.  

- **FastAPI für den AI-Service**  
  FastAPI wurde als Framework für den AI-Service gewählt, weil es besonders gut für performante Web-APIs geeignet ist. Es unterstützt asynchrone Kommunikation und bietet eine einfache Möglichkeit, Machine-Learning-Modelle einzubinden. Dies ist entscheidend, um Benutzeranfragen in natürlicher Sprache schnell und zuverlässig zu verarbeiten.  

- **Flutter und Angular für die Frontends**  
  Die Wahl von Flutter für die mobile App und Angular für die Webanwendung ermöglicht es, eine große Nutzerbasis abzudecken. Flutter erlaubt die Entwicklung plattformübergreifender Apps mit einer einheitlichen Codebasis, während Angular eine stabile Basis für komplexe Webanwendungen bietet.  

Diese Architekturentscheidungen bilden die Grundlage für ein System, das sowohl den aktuellen Anforderungen gerecht wird als auch zukünftige Erweiterungen ermöglicht.  

---

## 10. Qualitätsanforderungen  

Die Qualitätsanforderungen legen fest, welche Eigenschaften das System haben muss, um die Erwartungen der Stakeholder zu erfüllen.  

### Qualitätsbaum  
- **Sicherheit**: DSGVO-Konformität, Verschlüsselung sämtlicher Übertragungen und strikte Zugriffskontrollen.  
- **Benutzerfreundlichkeit**: intuitive Bedienung, mehrsprachige Unterstützung und einfache Terminbuchung.  
- **Verfügbarkeit**: Redundanzmechanismen, kontinuierliches Monitoring und automatisierte Neustarts bei Fehlern.  

### Qualitätsszenarien  
- **Sicherheit**: Login-Daten werden verschlüsselt übertragen und sicher gespeichert. Tokens werden regelmäßig erneuert, um Missbrauch zu verhindern.  
- **Performance**: Eine Terminbuchung wird innerhalb von maximal zwei Sekunden abgeschlossen, auch unter hoher Last.  
- **Ausfallsicherheit**: Sollte ein Kommunikationsprovider wie Twilio ausfallen, erfolgt automatisch ein Retry oder es wird auf einen alternativen Provider umgeschaltet.  

---

## 11. Risiken und technische Schulden  

Wie bei jedem komplexen System gibt es Risiken und technische Schulden, die berücksichtigt werden müssen:  

- **Unsicherheit der KI-Erkennung**  
  Das AI-Modell kann Benutzeranfragen falsch interpretieren. Dieses Risiko wird durch umfangreiche Tests, Feedbackschleifen und die Möglichkeit manueller Korrekturen reduziert. Dennoch bleibt es ein inhärentes Risiko, wenn KI in produktiven Abläufen eingesetzt wird.  

- **Abhängigkeit von externen Diensten**  
  Dienste wie Twilio oder Vonage stellen potenzielle Single Points of Failure dar. Wenn sie ausfallen, kann Terminator bestimmte Kommunikationswege nicht mehr nutzen. Diese Abhängigkeit ist eine technische Schuld, die durch Backup-Lösungen und Failover-Mechanismen entschärft werden sollte.  

- **Komplexität der Integration**  
  Die Vielzahl an externen Schnittstellen (Stripe, Kommunikationsprovider, Datenbank) erhöht die Integrationskomplexität. Technische Schulden entstehen, wenn Schnittstellen nicht regelmäßig aktualisiert und getestet werden.  

Die Dokumentation dieser Risiken ist wichtig, damit sie aktiv gemanagt und durch Architekturentscheidungen oder organisatorische Maßnahmen minimiert werden können.  

---

## 12. Glossar  

Das Glossar definiert die wichtigsten Begriffe, die im Zusammenhang mit Terminator verwendet werden. Es dient als Referenz, um Missverständnisse zu vermeiden und eine gemeinsame Sprache für alle Stakeholder zu schaffen.  

| Begriff          | Definition |
|------------------|------------|
| **Terminator**   | Name des Systems, das Terminbuchungen automatisiert übernimmt. |
| **Organisation** | Institution, bei der Termine gebucht werden (z. B. Arztpraxis, Behörde, Unternehmen). |
| **Appointment**  | Ein geplanter Termin zwischen einem Nutzer und einer Organisation. |
| **Notification** | Nachricht (z. B. E-Mail, SMS, Anruf), die Nutzer oder Organisation über den Status eines Termins informiert. |
| **AI Contact Agent** | KI-gestützter Service, der Anfragen analysiert und Kommunikation mit Organisationen übernimmt, wenn keine API vorhanden ist. |
| **User**         | Eine natürliche Person, die Termine über Terminator bucht oder verwaltet. |
| **Bounded Context** | Abgegrenzter fachlicher Bereich im Domain-Driven Design, z. B. User Management oder Appointment Management. |

Das Glossar sorgt dafür, dass technische und fachliche Begriffe im Projektteam und bei den Stakeholdern eindeutig und konsistent verwendet werden.  



## Ehrenwörtliche Erklärung:

Hiermit erklären wir, dass wir die vorliegende Studienarbeit selbständig
angefertigt haben. Es wurden nur die in der Arbeit ausdrücklich benannten
Quellen und Hilfsmittel benutzt. Wörtlich oder sinngemäß übernommenes
Gedankengut haben wir als solches kenntlich gemacht. Diese Arbeit hat in
gleicher oder ähnlicher Form noch keiner Prüfungsbehörde vorgelegen.


Datum: 21.9.2025

Unterschrift: MAHMOOD ALASAD ; HENRY BRELL ; SAMI-CAN DURADIMIER
