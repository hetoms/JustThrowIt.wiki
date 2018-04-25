### Hea:
* SQL injection sisse logimisel ei tööta.
### Halb:
* URL'ilt näeb kõiki kasutajaid /persons alt - vajab fixi.
* Kasutajanime sisestades saab tagasi parooli(hashitult).
* Päringute limiteerimist pole.

### Analüüs:
Peame sisse logimise ümber tegema, backendis tuleb teha password check mitte frontendis. Kolimine HTTPS peale.