```mermaid
stateDiagram-v2
    %% Titel: Zustandsdiagramm der Terminator Mobile App
    %% Definiert den Startpunkt des Diagramms
    [*] --> Bereit_zur_Eingabe

    %% 1. Zustand: App wartet auf die Eingabe des Nutzers
    Bereit_zur_Eingabe: entry / zeigeChatInterface()

    %% Der Nutzer sendet seinen Prompt ab. Der REST Call zur initialen Prüfung
    %% findet während des Übergangs statt.
    Bereit_zur_Eingabe --> Anfrage_wird_verarbeitet : nutzerSendetPrompt(daten) / sendeInitialenRequest(daten)

    %% 2. Zustand: Kurzer Ladezustand, während die App auf die erste Antwort wartet.
    Anfrage_wird_verarbeitet: entry / zeigeLadeanimation()
    
    %% Das Backend hat geantwortet. Ein Entscheidungspunkt wird verwendet,
    %% um die verschiedenen Pfade basierend auf der Antwort zu modellieren.
    state choice_state_1 <<choice>>
    Anfrage_wird_verarbeitet --> choice_state_1 : backendAntwortErhalten

    %% Pfade vom ersten Entscheidungspunkt
    choice_state_1 --> Wartend_auf_Zahlung : Zahlung noetig
    choice_state_1 --> Wartend_auf_Anruf_Ergebnis : Anruf gestartet
    choice_state_1 --> Prozess_Fehlgeschlagen : Ungueltige Anfrage

    %% 3. Zustand: Paywall wird angezeigt
    Wartend_auf_Zahlung: entry / zeigePaywall()
    note right of Wartend_auf_Zahlung
        App wartet auf Ergebnis
        vom Stripe SDK.
    end note
    Wartend_auf_Zahlung --> Anfrage_wird_verarbeitet : zahlungErfolgreich(token) / sendePaymentToken(token)
    Wartend_auf_Zahlung --> Prozess_Fehlgeschlagen : zahlungFehlgeschlagen

    %% 4. Zustand: Langlaufender Wartezustand während des Anrufs
    Wartend_auf_Anruf_Ergebnis: entry / zeigeWartestatus("Wir telefonieren für dich...")
    
    %% Das Backend sendet ein Update (Erfolg, Fehler oder Alternative)
    state choice_state_2 <<choice>>
    Wartend_auf_Anruf_Ergebnis --> choice_state_2 : backendUpdateErhalten

    %% Pfade vom zweiten Entscheidungspunkt
    choice_state_2 --> Prozess_Erfolgreich : Ergebnis Erfolg
    choice_state_2 --> Prozess_Fehlgeschlagen : Ergebnis Fehler
    choice_state_2 --> Wartend_auf_Nutzer_Entscheidung : Alternative angeboten

    %% 5. Zustand: App wartet auf explizite Nutzer-Entscheidung
    Wartend_auf_Nutzer_Entscheidung: entry / zeigeAlternativvorschlag(details)
    Wartend_auf_Nutzer_Entscheidung --> Wartend_auf_Anruf_Ergebnis : nutzerTrifftWahl(entscheidung) / sendeEntscheidungAnBackend(entscheidung)

    %% 6. Zustand: Der Prozess war erfolgreich
    Prozess_Erfolgreich: entry / zeigeErfolgsbanner(), speichereInKalender()
    Prozess_Erfolgreich --> Bereit_zur_Eingabe : after(5s)

    %% 7. Zustand: Der Prozess ist gescheitert
    Prozess_Fehlgeschlagen: entry / zeigeFehlermeldungMitOptionen()
    Prozess_Fehlgeschlagen --> Bereit_zur_Eingabe : nutzerBestaetigtFehler
    ```