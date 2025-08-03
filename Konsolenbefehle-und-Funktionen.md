# Konsolenbefehle und Funktionen

## 📜 Skript- und Konfigurationsbefehle

| Befehl | Beschreibung |
|--------|--------------|
| `command-script <script>` | Führt ein Kommando-Skript aus einer Datei aus. |
| `config get [<section>] [<key>]` | Zeigt einen Konfigurationswert an. Synonym für `config show`. |
| `config save <path>` | Speichert die aktuelle Konfiguration in eine Datei am angegebenen Pfad. |
| `config set <section> <key> <value>` | Setzt einen Konfigurationswert. ⚠️ Änderungen werden nicht dynamisch geladen oder gespeichert – manuelle Änderung der Konfigurationsdatei und Neustart erforderlich. |
| `config show [<section>] [<key>]` | Zeigt Konfigurationsinformationen an. |

---

## 🐞 Debugging und Thread-Verwaltung

| Befehl | Beschreibung |
|--------|--------------|
| `debug jobengine <start|stop|status|log>` | Startet, stoppt oder zeigt den Status des Job-Engines. Auch Logging-Level kann gesetzt werden. |
| `debug threadpool level 0..3` | Aktiviert Logging für Aktivitäten im Haupt-Threadpool (Level 0 = aus, 3 = detailliert). |
| `debug threadpool set worker|iocp min|max <n>` | Setzt Parameter für den Threadpool (nur zu Debug-Zwecken). |
| `debug threadpool status` | Zeigt aktuelle Threadpool-Parameter an. |
| `force gc` | Führt manuell Garbage Collection aus (nur für Debugging). |

---

## 📊 Benutzer- und Finanzdaten

| Befehl | Beschreibung |
|--------|--------------|
| `getbalance <userID>` oder `<Vorname> <Nachname>` | Zeigt das Guthaben eines Benutzers an. |
| `gettotalsales <userID>` oder `<Vorname> <Nachname>` | Zeigt die Gesamtverkäufe eines Benutzers. |
| `gettransactions <userID>` oder `<Vorname> <Nachname>` | Zeigt die Transaktionen eines Benutzers. |

---

## 🧭 Allgemeine Hilfe und Systeminformationen

| Befehl | Beschreibung |
|--------|--------------|
| `help [<item>]` | Zeigt Hilfe zu einem bestimmten Befehl oder eine Liste von Befehlen. |
| `quit` | Beendet die Anwendung. |
| `shutdown` | Beendet die Anwendung (Synonym zu `quit`). |
| `set log level <level>` | Setzt das Logging-Level für die aktuelle Sitzung. |
| `get log level` | Zeigt das aktuelle Logging-Level an. |
| `show checks` | Zeigt konfigurierte Prüfungen für diesen Server. |
| `show info` | Zeigt allgemeine Informationen über den Server. |
| `show stats [list|all|(<category>[.<container>])+]` | Zeigt statistische Informationen (Alias für `stats show`). |
| `show threadpool calls complete` | Zeigt Details zu abgeschlossenen Threadpool-Aufrufen. |
| `show threads` | Zeigt den Status aller Threads. |
| `show uptime` | Zeigt die Laufzeit des Servers seit dem Start. |
| `show version` | Zeigt die Version des Servers. |

---

## 📈 Statistikverwaltung

| Befehl | Beschreibung |
|--------|--------------|
| `stats record start|stop` | Startet oder stoppt die regelmäßige Aufzeichnung von Statistiken. |
| `stats save <path>` | Speichert einen Statistik-Snapshot in eine Datei (wird angehängt, wenn Datei existiert). |
| `stats show [list|all|(<category>[.<container>])+]` | Zeigt statistische Informationen für den Server. |

---

## 🧵 Thread-Steuerung

| Befehl | Beschreibung |
|--------|--------------|
| `threads abort <thread-id>` | Beendet einen verwalteten Thread. Nutze `show threads`, um IDs zu finden. |
| `threads show` | Zeigt den Status aller Threads (Synonym für `show threads`). |
