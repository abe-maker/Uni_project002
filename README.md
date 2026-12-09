# Uni_project002

Cloud Programming

# Installation:

- terraform cli installieren
- aws cli installieren
- aws configure

# Struktur:

Website-Ordner für alle Dateien für die zukünftige Website.

variable.tf

- für terraform variablen

outputs.tf

- Informationen die beim Ausführen ausgegeben werden sollen

providers.tf

- Verbindung mit dem Provider "AWS"
- Festlegung der Region

s3.tf

- Erstellung des Buckets
- Inhalt des Buckets
- Bucket-Policy

Cloudfront.tf

- Origin Access Controll
- Distribution, Anfragen, Ursprung der Daten, Caching,

route53

- Zone
- Weiterleitungs-Regeln

# Ausführen:

- mit terraform apply
- um eigene Domain zu verwenden, diese in variable.tf eintragen
- ansonsten die Website über die Cloudfront-Url aufrufen
