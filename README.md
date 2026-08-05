# vendite-esterne

Pagina statica della dashboard **Vendite Esterne** (progetto interno Silicon Prime).

Live su **https://sales.primepro-management.com/** (GitHub Pages + dominio custom, HTTPS forzato). Il file `CNAME` in questo repo àncora il dominio: non eliminarlo.

Questa pagina non contiene dati né segreti: tutto l'accesso ai dati avviene via
RPC remote protette da token personale (`?t=<token>`). Senza un token valido la
pagina non mostra nulla.

Sviluppo e documentazione: repo privato `Silicon-Prime/vendite-esterne-dev`.
