# Changelog

## Unreleased

### Other topics

- Sicherheitslücken in den Entwicklungsabhängigkeiten der Admin-App behoben; produktive Abhängigkeiten und Plugin-Verhalten bleiben unverändert.
- Der Composer-Audit im PR prüft auch Entwicklungsabhängigkeiten; die leere produktive Paketliste führt nicht mehr zu einem vorzeitigen CI-Abbruch.
- Veralteten PHPUnit-Verweis auf das nie eingecheckte Verzeichnis `tests/Integration` entfernt; vorhandene Unit- und separate WordPress-Integrationstests bleiben unverändert aktiv.
- Änderungen werden verbindlich im Changelog dokumentiert.

---

Open source by Stefan Warnat – free to use, free to change, better together.
