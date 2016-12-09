Zusätzliche Felder (zum ER-Diagramm):
- Klassenstufe*
- Wie hast du von uns Erfahren?*
- Programmiererfahrung*
- Notfallnummer*
- Essgewohnheiten (Vegetarisch, Vegan, Allergie vorhanden)
- Welche Allergien?

Create Page:
- Workshop-ID wird als POST Parameter übergeben (:workshop_id)
- User-ID wird vom current_user Objekt bezogen

Show page:
- Bearbeitungsbutton nach ablauf der deadline mittels css auf disabled gesetzt (außerdem Validierung im Model)

Model:
- Validierung der deadline des events mit einem Proc (http://stackoverflow.com/questions/6232099/rails-validation-if-proc-new-or-lambda ,
http://stackoverflow.com/questions/8848601/rails-how-to-validate-a-field-only-if-a-another-field-has-a-certain-value)