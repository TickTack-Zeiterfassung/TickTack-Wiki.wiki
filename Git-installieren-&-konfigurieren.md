# Windows
1. https://git-scm.com/ - Git-Anwendung herunterladen / installieren.
2. Git-Gui starten
3. SSH-Key generieren

![](https://image.prntscr.com/image/GoGtKPFPRUetml46NsJQpw.jpg)

![](https://image.prntscr.com/image/gclLaLqETGyoYd20M4KYCA.jpg)

4. Generierten Code kopieren und unter seinem Profil in Github anlegen (Oben Rechts -> Settings -> SSH and GPG keys -> New SSH key)

![](https://image.prntscr.com/image/1hhAH_SNTtyBBLfGuT-miA.jpg)

5. Titel eingeben, Key pasten und speichern.

6. Git-Konsole konfigurieren. Git muss ausserdem auch noch einen Usernamen und eine Emailadresse wissen. Dafuer gebt die die folgenden Befehle in der Git-Konsole ein:

`$ git config --global user.name "John Doe"`

und

`$ git config --global user.email johndoe@example.com`

7. Enjoy - Ihr solltet nun in der Lage sein, mit Github zu kommunizieren.

# MacOS / Linux
Alles wie bei Windows, ausser:

3. In der Konsole den Befehl `ssh-keygen -t rsa` eingeben und mit Enter bestaegtigen. Passwort braucht ihr nicht eingeben, einfach mit Enter bestaegtigen. Anschliessend befindet sich im Verzeichnis `~/.ssh/` die Datei `id_rsa.pub`. Den Inhalt der Datei müsst ihr auf der Github-Seite als Schlüssel eintragen.