Die API fürs Datahub Dashboard ist unter `http://aml.media.tuwien.ac.at:11312/api/datasource/<id>` erreichbar, wobei die `<id>` via admin-interface ausfindig gemacht werden kann (Spalte `Source Id`). 

Wenn ein Projekt, an dem die DataSource dran hängt, nicht öffentlich ist, dann muss die User:in eingeloggt sein, um über den API-Endpunkt Daten zu bekommen. Dazu reicht es, die Person an folgende URL zu schicken: `http://aml.media.tuwien.ac.at:11312/user/sign-in?next=https://www.mobillab.wien/path/to/dashboard` und nach dem Login wird wieder zu `https://www.mobillab.wien/path/to/dashboard` redirected. Wer schon über das Admin-Interface eingeloggt ist, sollte automatisch die sichtbaren Daten angezeigt bekommen. 

**Wichtig:** Ich habe den code so geschrieben, dass aus Sicherheitsgründen nur Redirects auf `http://www.mobillab.wien/...` und `https://www.mobillab.wien/...` akzeptiert werden!

### Date filter

Ich habe auch Support für einen Datumsfilter eingebaut: `http://aml.media.tuwien.ac.at:11312/api/datasource/<id>?from=2021-01-01&to=2021-01-31` inkludiert nur die Reading Points des Sensors im Jänner 2021. `to` und `from` können unabhängig gesetzt sein, d.h. es müssen nicht beide gesetzt werden. 