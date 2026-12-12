# fibertilalle.no

Dette er kildekoden til nettstedet [fibertilalle.no](https://fibertilalle.no) basert på nettsidegeneratoren [Hugo](https://gohugo.io).

Du trenger å ha installert `hugo`, `go`, `ssh` og `rsync`.

Du redigerer innholdet under `content/` katalogen.

Du bygger en ny versjon av nettstedet som statiske filer under `docs/` ved å kjøre kommandoen `hugo` fra denne katalogen.

Kjør `hugo server` for å starte opp en [lokal webserver](http://localhost:1313) hvor du får direkte forhåndsvisning av hvordan nettstedet ser ut mens du redigerer innholdet.

Kjør `./publish` for å publisere oppdateringene dine for verden. Dette krever at du har satt opp ssh-innlogging fra din konto mot fibertilalle sin konto hos [Domeneshop](https://domene.shop).
