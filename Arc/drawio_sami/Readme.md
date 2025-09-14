# Mahmood-Alasad--Henry-Brell--Sami-Durademir-
 
# Git-Workflow Anleitung 
## Schritt -1: Ordner vorbereiten und VS Code öffnen
Bevor du irgendetwas mit Git machst:
1. Erstelle oder wähle einen Ordner, wo das Projekt liegen soll. 
2. Öffne diesen Ordner mit VS Code: 
Rechtsklick ® 'Mit Code öffnen' oder in VS Code: Datei > Ordner öffnen
3. Öffne das integrierte Terminal in VS Code: 
Menü: Terminal > Neues Terminal (oder STRG + `)
## Schritt 0: Projekt klonen
Wenn du das Projekt zum ersten Mal lädst, verwende diese zwei Befehle nacheinander: 
- git clone https://github.com/FHDW-25SS-SMA-IFWS423C/Mahmood-Alasad--Henry-Brell--Sami-Durademir-.git
- cd Mahmood-Alasad--Henry-Brell--Sami-Durademir-
## Schritt 1: Aktuellen Stand vom `main` holen
Bevor du mit etwas Neuem beginnst, sicherstellen, dass dein lokales Projekt auf dem neuesten Stand ist: 
- git checkout main
- git pull origin main
## Schritt 2: Neuen Branch erstellen
Benutze einen sprechenden Namen für deinen Branch (z.nB. feature/login-form): 
- git checkout -b feature/dein-feature-name
## Schritt 3: Änderungen machen und committen
Bearbeite die Dateien in VS Code. Dann: 
- git add .
- git commit -m "Kurzbeschreibung deiner Änderung"
## Schritt 4: Branch zum Remote-Repo pushen
Deinen Branch zum Remote hochladen: 
- git push origin feature/dein-feature-name
## Schritt 5: Merge Request (Pull Request) erstellen
1. Öffne dein Repository auf GitHub:
https://github.com/FHDW-25SS-SMA-IFWS423C/Mahmood-Alasad--Henry-Brell--Sami-Durademir-
2. Erstelle einen Pull Request vom neuen Branch zum `main`
3. **Nicht selbst mergen** - Ich prüfe die Änderung vorher.
Schritt 6: Nach dem Merge Request zurück zu `main`
Nach dem Erstellen des Merge Requests: 
- git checkout main
- git pull origin main
## Warum dieser Ablauf?
1. Sauberer Codefluss
2. Klare Trennung von Features
3. Leichtere Überprüfung & Fehlersuche
4. Kein Chaos im main-Branch