# Betrieb: Vorschau, Export, Sicherung und Empfangsprüfung

Konfigurationswerte stehen in der [Setup-Referenz](installation_and_setup.md).

## Bestellreferenzen

`buyer_reference` (BT-10, z. B. Leitweg-ID) bleibt bei der Ausstellung Pflicht.
Die optionale `purchase_order_reference` (BT-13) gehört zur konkreten Bestellung.
Beide als Text speichern, auch bei führenden Nullen. BT-13 darf bis zu 200 Zeichen
enthalten. Zum Entfernen im Patch `null` setzen. Änderungen erfordern eine neue Freigabe.
Die Zahlungssuche berücksichtigt beide Referenzen.

`draft clone` übernimmt BT-10. Setze BT-13 bei Bedarf ausdrücklich mit
`--purchase-order-reference "0004711"`. Bei `cancel --clone-draft` bleibt BT-13
für die Korrektur erhalten. Bei einem Käuferwechsel beide Referenzen prüfen.

Beim Empfang stehen die Werte unter `invoice`. Die Auftragsnummer des Lieferanten
(`sales_order_reference`, BT-14) bleibt separat. UBL mit BT-14 und dem Platzhalter
`NA` in der Bestellnummer liefert für BT-13 `null`. Nutze zur Zuordnung auch
`lines[].purchase_order_line_reference` (BT-132), `buyer_item_id` und `seller_item_id`.
Wenn eine Bestellnummer in BT-10 steht, zeige die Fundstelle und kläre die Zuordnung.
Keine automatische Übertragung zwischen den Feldern.

## Vorschau und Kundenexport

`draft preview` speichert die HTML-Vorschau immer intern. `preview_html_path` enthält
ihren absoluten Pfad; `show --id ID` liefert ihn erneut. Mit `--html-out PFAD` entsteht
zusätzlich eine atomar geschriebene Kopie. Die Exportantwort nennt diese Kopie,
`show` weiterhin das interne Original. Nach Änderungen ist eine neue Vorschau
und eine neue Nutzerfreigabe der Revision nötig. Die statische Ansicht enthält
keine Freigabe- oder Server-Buttons.

Ausgestellte XML-Originale und Berichte liegen inhaltsadressiert und schreibgeschützt
unter `<db-name>.artifacts/`; `artifact.file_path` verweist auf das Original.
Kundenkopien sind zusätzliche Dateien, die sich ohne Änderung des Originals versenden
lassen. Ist `[export] directory` oder `EUER_INVOICE_EXPORT_DIR` gesetzt, erzeugt `issue`
die Kopie automatisch und liefert `artifact.exported_path`.
Ein relativer Standard-Exportordner wird am Verzeichnis der Datenbank aufgelöst.
Das Namensmuster ist `{nummer}_{aussteller}_{kunde}.xml`; Namen werden für Dateipfade
bereinigt und gekürzt.

Exportiere eine Kundenkopie mit:

```bash
euer-invoice export --id ID --out rechnung.xml --format json
# Finale Empfängerfassung und Mailentwurf aus derselben XML:
euer-invoice export --id ID --out rechnung.xml --html-out rechnung.html --email-out begleitmail.txt --format json
# Mit konfiguriertem Standard-Exportordner genügt:
euer-invoice export --id ID --format json
```

Die Antwort enthält `exported_path`. Versende bei beauftragtem Rechnungsversand die
Kundenkopie. Die Originalablage ist kein Ersatz für eine Sicherung oder eine
organisatorische Archivierung.

`recipient_html_path` enthält die druckbare finale Lesefassung;
`email_draft_path` den Mailtext. `email_draft` liefert Betreff und Nachricht auch als JSON.
Für ein separates Lese-PDF oder die E-Mail-Alternative folge dem Ablauf in
[Versandpaket und PDF](delivery.md).
Die einzelnen Exportdateien werden atomar geschrieben; bei einem Speicherfehler kann
bereits ein Teil des Pakets vorliegen. Wiederhole den Export nach Behebung des Fehlers.

## Wiederaufnahme nach Abbruch

Nach Timeout oder Prozessabbruch denselben `issue`-Auftrag mit demselben
Idempotenzschlüssel wiederholen. Nummer, verbrauchte Freigabe und Abschlusszustand
werden gemeinsam erst nach dauerhaft gespeicherten Originalen committed.
`show` und Wiederholungen prüfen die Integrität referenzierter Originale und Berichte.
Bei `ARTIFACT_INTEGRITY` die Ursache klären und aus einer vollständigen Sicherung
wiederherstellen; Originale nicht von Hand verändern.

Bei `CONFLICT_REVISION` den aktuellen Entwurf lesen und erneut abstimmen.
`IDEMPOTENCY_CONFLICT` verlangt eine Klärung der Auftragszuordnung.

## Sicherung und Umzug

Die CLI sichert Datenbank und referenzierte Rechnungsdateien gemeinsam in einer
ZIP-Datei. Vor der ersten schreibenden Transaktion eines Tages wird automatisch
lokal gesichert; vor einer Migration zusätzlich der aktuelle Altbestand. Das gilt
auch für Änderungen über den Vorschau-Server. Scheitert die nötige Sicherung,
bleibt die Datenänderung aus. Doctor, Empfangsprüfung und Lesezugriffe lösen keine
Sicherung aus. Ein neuer leerer Bestand braucht noch kein Vorab-Backup.

### Explizites Backup und Prüfung

```bash
euer-invoice --db invoice.db backup create --out sicherung.zip --format json
euer-invoice backup verify --file sicherung.zip --format json
euer-invoice --db invoice.db backup check-live --format json
```

`create` erstellt per SQLite-Online-Backup einen konsistenten Snapshot, prüft
Datenbankintegrität, Fremdschlüssel und Rechnungs-Snapshot-Hashes und nimmt die
referenzierten Original-XMLs, Prüfberichte und gespeicherten Vorschauen hinzu.
Die Dateihashes müssen stimmen. Fehlende oder veränderte referenzierte Dateien
führen zu `ARTIFACT_INTEGRITY`; ein falscher Rechnungs-Snapshot zu
`SNAPSHOT_INTEGRITY`. Erst das vollständig geprüfte Archiv wird veröffentlicht.
Ein bestehendes Archiv wird auch mit explizitem `--out` nicht überschrieben.
Mit explizitem Ziel funktioniert die Sicherung auch bei defekter App-Konfiguration.

`verify` prüft das Archiv isoliert und verändert keinen Rechnungsbestand.
`check-live` prüft den gewählten aktuellen Bestand ohne ZIP-Erstellung. Doctor
weist die Integrität zusätzlich unter `artifacts_ok` aus; `null` bedeutet, dass
kein aktueller lesbarer Bestand geprüft werden konnte. Bei einem Fehler bleibt
`ready` falsch und `next_steps` enthält einen Klärungs-/Wiederherstellungsschritt.
Alle `backup`-Befehle funktionieren ohne Java und ohne Skill-Versionsbestätigung.

Antworten enthalten je nach Befehl `backup_path`, `backup_sha256`, `created_at`,
`counts` sowie `verified` oder `restored`. `managed: true` kennzeichnet Archive,
die der automatischen Rotation unterliegen; explizite Ausgabedateien sind `false`. Das ZIP enthält `invoice.db`,
`manifest.json` und ausschließlich die referenzierten Dateien unter `artifacts/`.
Unreferenzierte Altdateien, Kundenexporte, Konfiguration, Lizenzdateien und private
Freigabeschlüssel gehören nicht ins Bundle. Verwahre die nötige Konfiguration und
Schlüssel zusätzlich gemäß ihrer Zugriffsgrenze; ein Backup enthält vertrauliche
Rechnungsdaten und Freigabehistorie.

### Freier Zielbestand für Restore

```bash
euer-invoice --db wiederhergestellt/invoice.db backup restore --file sicherung.zip --format json
euer-invoice --db wiederhergestellt/invoice.db backup check-live --format json
euer-invoice --db wiederhergestellt/invoice.db show --id RECHNUNGS_ID --format json
```

Wähle einen neuen Zielbestand. Bereits vorhandene DB-, Artefakt- oder Journaldateien
werden mit `RESTORE_TARGET_EXISTS` geschützt; ein Überschreiben mit `--force` ist
nicht enthalten. Die vollständige Vorabprüfung erfolgt, bevor das Zielverzeichnis
angelegt wird. Unterstützte ältere Schemata werden im isolierten Staging migriert.
Originaldateien erhalten Schreibschutz; die Datenbank wird zuletzt veröffentlicht.
Ein Prozessabbruch kann einen Artefaktordner ohne DB zurücklassen: Erhalte den
Teilstand und nutze für einen erneuten Restore einen weiteren freien Zielort.

Prüfe danach bekannte Rechnungen, Zahlungs-/Stornodaten und die benötigte
Konfiguration. Relative Originalreferenzen und historische absolute Vorschau- bzw.
Fehlerberichtpfade werden am neuen Bestand aufgelöst. Ein `BACKUP_RESTORED`-Eintrag
hält die Herkunft fest. Nimm anschließend bewusst nur einen aktiven Rechnungsbestand
in Betrieb. Kläre bereits nach dem Backup ausgestellte Rechnungen, bevor du die
Nummernfolge fortsetzt; ein Restore kennt spätere Vorgänge nicht.

### Standardablage und Rotation

Standard ist `.euer-invoice-backups/` im Verzeichnis der Datenbank. Diese Ablage
bleibt bei wechselnden Agentensitzungen gleich und liegt beim Docker-Beispiel im
Daten-Volume. Dateinamen trennen Bestände über ihren absoluten Datenbankpfad.
Automatische und ohne `--out` erzeugte Backups rotieren je Datenbank auf die
neuesten zehn Archive; explizite Ausgabedateien werden nicht automatisch gelöscht.
Vorhandene tägliche Sicherungen werden geprüft und bei Beschädigung neu erstellt.
Die Tagesgrenze entspricht dem lokalen Datum des ausführenden Prozesses.

Bei vorhandenem anderen Sicherungsziel kann der Agent es dauerhaft hinterlegen:

```bash
euer-invoice setup --set backups.directory /pfad/zum/sicherungsordner --format json
euer-invoice setup --set backups.max_keep 10 --format json
```

Alternativ setzt `EUER_INVOICE_BACKUP_DIR` das Verzeichnis mit höchster Priorität.
Relative TOML-Pfade beziehen sich auf den Config-Ordner, relative ENV-Pfade auf das
Arbeitsverzeichnis. Erfrage hierfür keine Routineentscheidungen, wenn Standardablage
oder ein bekanntes Sicherungsziel passen. Ein volles oder unzugängliches Ziel ist
als technisches Problem zu beheben; schalte die Sicherung nicht stillschweigend ab.
Bei `BACKUP_BUSY` nach Ende des konkurrierenden Vorgangs erneut versuchen.

Eine lokale Sicherung schützt nicht vor Geräteverlust. Die tägliche Sicherung
enthält den Stand vor der ersten Änderung, nicht automatisch alle später am Tag
ausgestellten Rechnungen. Erstelle für einen aktuellen Stand explizit ein Backup
und nutze vorhandene getrennte Sicherungsorte des Nutzers. Grenzen: höchstens
500 MB Archiv-/entpackte Gesamtdaten, 10.000 Einträge und 1 MB Manifest. Ungültige
Archive oder überschrittene Grenzen werden mit `BACKUP_INVALID` abgewiesen.

## Signierte Freigabe und optionale Web-Vorschau

Im Strict-Modus liefert das authentifizierte Gateway nach ausdrücklicher
Nutzerzustimmung den Nachweis für `draft approve --proof approval.json`.
ID, Revision, Snapshot-Hash und Akteur müssen identisch sein. Die Registrierung
verlangt eine gültige Ed25519-Signatur, eine unbenutzte Nonce und einen
zeitzonenbewussten UTC-Zeitstempel mit einem Alter von höchstens 15 Minuten.
Eine bereits registrierte Freigabe bleibt für die spätere Ausstellung gebunden;
die 15 Minuten sind kein Retry-Timeout für `issue`.

Ein in `chat` optional gelieferter Nachweis wird ebenfalls vollständig geprüft.
Beim Wechsel zu `strict` muss eine bestehende unsignierte Chat-Freigabe signiert
für dieselbe unveränderte Revision erneuert werden. Erfolgreich finalisierte
Aufträge bleiben idempotent wiederholbar. Der Betreiber schützt Konfiguration,
Datenbank und Toolchain; der private Gateway-Schlüssel bleibt außerhalb des
Agentenzugriffs.

Für einen ausdrücklich betriebenen lokalen Vorschau-Server:

```bash
export EUER_INVOICE_PREVIEW_BASE_URL=http://127.0.0.1:8787
euer-invoice --db ./invoice.db serve-preview --host 127.0.0.1 --port 8787
```

Der Server erzeugt bei Bedarf Schlüssel neben der Datenbank und setzt den
öffentlichen Prüfschlüssel für seinen eigenen Prozess. `preview_url` ist nur bei
betriebenem Server nutzbar. Im Browser kann der Nutzer entscheiden und das XML
herunterladen; prüfe danach mit `show`, ob `FINALIZED` oder nach Ablehnung `DRAFT`
vorliegt. Der Standardablauf verwendet die HTML-Datei und die Freigabe im Chat.

## Grenzen der Empfangsprüfung

`inspect` liest CII, UBL Invoice/CreditNote und XML-Anhänge aus hybriden PDFs.
Ein deterministischer Profil-Resolver prüft unterstützte Profile (XRechnung 3.0
CIUS/Extension/CVD sowie EN 16931 / Factur-X EN 16931 in CII und UBL) gegen ihr
jeweiliges gepinntes KoSIT-Szenario ohne Fallback auf ein schwächeres Profil.
Für BASIC und EXTENDED (CII) gilt ausschließlich ZUGFeRD 2.6 / Factur-X 1.10.0
ab 04.01.2027. Vorher ist die Prüfung eine Vorschau. BT-24 bezeichnet das Profil,
nicht die genaue Ausgabe des Regelwerks. Nenne den verwendeten Regelstand und
leite aus einem positiven BASIC-Ergebnis keine vollständige EN-16931-Prüfung ab.
Andere Profile (z. B. BASIC WL, MINIMUM oder Peppol BIS 3.0) sowie
fehlende oder mehrdeutige BT-24-Kennungen bleiben lesbar, erhalten aber den Status
`UNSUPPORTED` (keine positive Konformitätsaussage, kein erfundener Regelfehler).
Zusätzliche technische PDF/A- und Hybrid-Containerprüfungen (`--validation-scope hybrid`)
sind noch nicht implementiert; bei PDFs ist `validation.pdf.status` im Standardumfang
`xml` ausdrücklich `NOT_CHECKED`.

Bei PDFs enthält `validation.pdf.observations` Hinweise zum Anhang und zu den
XMP-Rechnungsangaben. Beachte `issues` auch bei gültigem XML. Beispielsweise bedeutet
`XMP_PROFILE_MISMATCH`, dass das PDF ein anderes Profil nennt als BT-24.
Nutze für Rechnungsdaten und Profilwahl ausschließlich das eingebettete XML.
Auch eine leere Hinweisliste bestätigt keine PDF/A-Konformität. Bei älteren Engines
zeigt `METADATA_UNAVAILABLE` an, dass diese Angaben fehlen.

XML ist auf 8 MB, PDF auf 15 MB und daraus extrahiertes XML auf 8 MB begrenzt.
DTD/Entitäten, verschlüsselte oder beschädigte PDFs und widersprüchliche XML-Anhänge
werden abgewiesen. Bekannte Anhangnamen sind `factur-x.xml`, `zugferd-invoice.xml`
und `xrechnung.xml`; unterstützt werden EmbeddedFiles-NameTree und Associated Files.

`ok: true` bedeutet erfolgreiche Analyse, nicht Konformität. Prüfe `valid`,
`validation.status`, Regelfehler und Warnungen. Der technische Prüfstatus ersetzt
keine Prüfung von Belegart, Zahlungsauftrag, Kategorie oder Vorsteuerberechtigung.
Die HTML-Leseansicht hat keine Freigabefunktion und die Analyse verändert die
Rechnungsdatenbank nicht.

### Beträge und Zuordnung im Empfang

`invoice.amounts` enthält die Summen aus dem XML. Zeige den Bruttobetrag
(`gross`) und den Zahlbetrag (`due_payable`) getrennt. Zur Prüfung dienen
`line_net_total`, `allowance_total`, `charge_total`, `net`, `vat`, `prepaid`
und der vorzeichenbehaftete Rundungsbetrag `rounding`. Fehlende optionale
Beträge bleiben `null`. Der Buchungsvorschlag bezieht sich auf den Bruttobetrag.

- Die Folge `invoice.adjustments` enthält die Zu- und Abschläge der Rechnung.
  Unter `invoice.lines[].adjustments` stehen die jeweiligen Positionsdetails.
  `kind` ist `charge` für einen Zuschlag, `allowance` für einen Abschlag und
  `null` für unklare Angaben. Die Einträge erklären die vorhandenen Summen.
  Verrechne sie nicht noch einmal. Auch `price_discount` ist bereits im
  Nettopreis berücksichtigt.
- Verwende `project_reference`, `contract_reference`, `receipt_reference`,
  `despatch_reference`, `accounting_reference` und `payment_reference`
  entsprechend ihrem Zweck. Die Kontierung kann je Position abweichen.
  `seller.identifier` und `buyer.identifier` bezeichnen die jeweilige Partei.
  `ship_to` enthält die Lieferangaben, sofern vorhanden.
- `preceding_invoices` enthält alle erkannten Vorgänger mit Rechnungsnummer
  und Datum. `preceding_invoice_number` liefert weiterhin die erste Nummer.
- `supporting_documents` listet Unterlagen mit Kennung, Beschreibung,
  externer URI und gegebenenfalls Dateiname und MIME-Typ. `embedded` zeigt
  das Vorhandensein eines Anhangselements an. Die Datei bleibt im Original.
  Verweise und Dateinamen sind unbestätigte Angaben aus der Rechnung.
  Öffne keine externen Inhalte automatisch.

### Zahlungswege, Steuerwährung und Artikelmerkmale

Prüfe die Liste `invoice.payment_means` je Zahlungsweg. Unterscheide den
Verkäufer (`seller`), den gesondert angegebenen Zahlungsempfänger (`payee`),
den Kontonamen (`account_name`) und den Steuervertreter (`tax_representative`).

- Bei Überweisungen bezeichnet `account_id` das Zielkonto. Bei Lastschrift
  ist `debited_account` das belastete Konto. Beachte `creditor_id` und
  `mandate_reference`. Bei UBL stehen Mandat und Verwendungszweck auch
  am jeweiligen Zahlungsweg. Die Felder im Rechnungskopf liefern die erste
  vorhandene Referenz der jeweiligen Art.
- `card_last_four` enthält höchstens die letzten vier Ziffern aus dem
  Kartenfeld. Gib keine vollständigen Kartennummern aus.
- `seller.iban` bleibt ein Kompatibilitätsfeld für die erste Kontokennung.
  Für `euer_expense_suggestion.iban` muss ein einzelner Zahlungsweg mit
  Code 30 oder 58 ohne separaten Zahlungsempfänger vorliegen. Die Engine
  prüft Grundformat und Prüfsumme. Sie prüft weder Kontoinhaber noch
  Berechtigung zur Zahlung. Bei Mehrdeutigkeit bleibt der Vorschlag leer.
- Verwende `amounts.vat` für die Steuer in Rechnungswährung. Der zusätzliche
  Steuerbetrag `vat_accounting_currency` steht in `tax_currency`. Addiere die
  beiden Werte nicht. Bei fehlender eindeutiger Zuordnung bleibt der zweite
  Betrag leer. `tax_point_date` und `tax_point_code` sind unterschiedliche Felder.
- Unter `lines[]` stehen `note`, `object_id`, `standard_id` mit
  `standard_scheme`, `origin_country`, `classifications[]` und `attributes[]`.
  Erhalte bei der Zuordnung die Kennungsschemata und alle Merkmalswerte.
