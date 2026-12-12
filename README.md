# fibertilalle.no

Dette er kildekoden til nettstedet [fibertilalle.no](https://fibertilalle.no) basert på den nettsidegeneratoren [Hugo](https://gohugo.io).

Du trenger å installere `hugo`, `go`, `ssh` og `rsync`.

Du redigerer innholdet under `content/` katalogen.

Du bygger en ny versjon av nettstedet som statiske filer under `docs/` ved å kjøre kommandoen `hugo` fra denne katalogen.

Du kan kjøre `hugo server` for å kjøre opp en [lokal webserver](http://localhost:1313) hvor du får live preview av hvordan det ser ut mens du redigerer innholdet.

Kjør `./publish` for å publisere oppdateringene dine. Dette krever at du har satt opp ssh-innlogging fra din konto mot fibertilalle sin konto hos [Domeneshop](https://domene.shop).
