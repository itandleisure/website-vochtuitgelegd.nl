# Website: Vocht & Fundering Uitgelegd

Een statische, Nederlandstalige website over optrekkend vocht. Er is geen build-stap nodig: alle bestanden staan klaar in deze map en alle paden zijn relatief. De site werkt daardoor vanuit elke map en op elke statische host.

## Inhoud van de map

| Bestand | Doel | Primair zoekwoord |
|---|---|---|
| `index.html` | Homepage: wat het is, 5 signalen, zelftest, oplossingen, video, FAQ | optrekkend vocht |
| `optrekkend-vocht-binnenmuur.html` | Binnenmuren en kruipruimte | optrekkend vocht binnenmuur |
| `optrekkend-vocht-buitenmuur.html` | Gevel, maaiveld, verschil met doorslaand vocht | optrekkend vocht buitenmuur |
| `vochtige-muur-oorzaken.html` | Vergelijkingstabel en folietest | vochtige muur / vochtplekken muur |
| `muur-injecteren-kosten.html` | Methoden en indicatieve kosten | muur injecteren (kosten) |
| `schimmel-en-gezondheid.html` | Schimmel, gezondheid, huurwoning | schimmel muur |
| `veelgestelde-vragen.html` | 16 vragen met FAQPage-schema | long tail / "Mensen vragen ook" |
| `gratis-inspectie.html` | Aanvraagformulier en nieuwsbriefblok | (conversiepagina) |
| `privacy.html` | Sjabloon voor de privacyverklaring | – |
| `404.html` | Foutpagina (noindex) | – |
| `styles.css` | De enige stylesheet (licht en donker thema) | |
| `sitemap.xml`, `robots.txt`, `site.webmanifest` | Technische SEO en PWA-metadata | |
| `img/` | Videoposter / OG-afbeelding (1200×675 en 640×360) en iconen (180, 192, 512) | |

Er wordt geen externe JavaScript geladen. Alleen het lettertype Inter komt van Google Fonts (`display=swap`), met een systeemlettertype als terugval. Er staan twee kleine inline scripts in de site: de zelftest op de homepage en de bedankmelding bij de formulieren.

## Publiceren

Werkt op elke statische host. Upload of koppel de **inhoud van deze map** als hoofdmap van de site.

- **Netlify:** sleep de map naar *app.netlify.com → Add new site → Deploy manually*, of koppel een Git-repo met publish directory `.` en geen build command. `404.html` wordt automatisch gebruikt.
- **Vercel:** `vercel deploy` in deze map (framework preset: *Other*, geen build command). `404.html` wordt automatisch gebruikt.
- **Eigen hosting (Apache/Nginx):** upload via (S)FTP naar de webroot. Apache: voeg `ErrorDocument 404 /404.html` toe aan `.htaccess`. Nginx: `error_page 404 /404.html;`. Zet HTTPS aan en stuur `http://` en het domein zonder `www` met een 301 door naar één canonieke variant (`https://www.…`).
- **GitHub Pages / Cloudflare Pages:** werkt ook zonder aanpassingen.

Let op: de 404-pagina gebruikt relatieve paden. Bij een fout-URL in een submap (bijv. `/a/b/`) kan de opmaak ontbreken. Zet de site daarom in de hoofdmap van het domein. Wil je dit helemaal uitsluiten, maak de links in `404.html` dan absoluut (`/styles.css`, `/index.html`).

Aanbevolen (optioneel): stel bij de host lange caching in voor `img/*` en `styles.css`, en voeg beveiligingsheaders toe (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`).

## In te vullen placeholders [INVULLEN]

Zoek in de map naar `[INVULLEN` en `voorbeeld-domein`. Bijvoorbeeld: `grep -rn "INVULLEN\|voorbeeld-domein" .`

| Placeholder | Waar | Wat invullen |
|---|---|---|
| `https://www.voorbeeld-domein.nl/` | Alle HTML (canonical, og:url, og:image, JSON-LD), `sitemap.xml`, `robots.txt` | Het echte domein, met `https://` en een slash aan het eind. Zoek-en-vervang over alle bestanden. |
| `https://www.youtube.com/watch?v=[INVULLEN]` | `index.html` (videolink en `VideoObject.contentUrl`) | De URL van de video "Optrekkend vocht herkennen" |
| `https://www.youtube.com/embed/[INVULLEN]` | `index.html` (`VideoObject.embedUrl`) | De embed-URL met dezelfde video-ID |
| `https://www.youtube.com/@[INVULLEN]` | Footer van alle pagina's, homepage, `Organization.sameAs` | De URL van het YouTube-kanaal |
| `uploadDate` `2026-11-07…` | `index.html` (VideoObject) | Controleer de echte publicatiedatum van de video |
| `[INVULLEN: bedrijfsnaam]`, `KvK [INVULLEN]`, `[INVULLEN: adres]`, `Telefoon [INVULLEN]`, `Werkgebied [INVULLEN]` | Footer van alle pagina's | Bedrijfsgegevens |
| `[INVULLEN: formulier-endpoint]` | `gratis-inspectie.html` (`action` van het inspectieformulier) | URL van de formulierdienst (Netlify Forms, Formspree, eigen backend). **Pas daarna het inline script onderaan de pagina aan:** dat voorkomt nu dat er iets wordt verstuurd (`preventDefault`) en laat alleen een bedankmelding zien. Het formulier gebruikt `multipart/form-data` voor foto's, dus de dienst moet bestandsuploads ondersteunen. |
| `[INVULLEN: nieuwsbrief-endpoint]` | `gratis-inspectie.html` (nieuwsbriefformulier) | Aanmeld-URL van de e-maildienst (bijv. MailerLite, Brevo, Mailchimp). Gebruik double opt-in. |
| `[INVULLEN: naam bedrijf of partner]`, `[INVULLEN: werkgebied]` | `gratis-inspectie.html` | Wie voert de inspectie uit, en waar |
| `[INVULLEN: termijn]` | `gratis-inspectie.html` (bedankmelding) | Bijv. "twee werkdagen". Beloof alleen wat haalbaar is. |
| `[INVULLEN: bewaartermijn]` | `gratis-inspectie.html`, `privacy.html` | Hoe lang je aanvragen bewaart |
| Alle `[INVULLEN: …]` in `privacy.html` | Privacyverklaring | Bedrijfsgegevens, verwerkers (hosting, formulierdienst, e-maildienst, inspectiepartner), cookies/analytics, datum. **Laat de tekst juridisch controleren.** |

Plaats zonder echte bronnen géén reviews, klantaantallen, keurmerken of garanties. Voeg die pas toe als ze echt zijn en controleerbaar (bijv. via een gekoppeld reviewplatform).

## Checklist voor livegang

1. [ ] Alle `[INVULLEN]`-placeholders vervangen en `voorbeeld-domein.nl` overal vervangen door het echte domein (ook in `sitemap.xml` en `robots.txt`).
2. [ ] Formulier-endpoint gekoppeld, inline script aangepast, testaanvraag verstuurd en ontvangen (inclusief foto).
3. [ ] Nieuwsbrief gekoppeld met double opt-in en getest.
4. [ ] HTTPS actief; redirects van http en non-www naar de canonieke URL (301).
5. [ ] **Google Search Console:** domeineigendom verifiëren (DNS-record).
6. [ ] **Sitemap indienen:** `https://<domein>/sitemap.xml` in Search Console → Sitemaps. Vraag indexering aan voor de homepage en de belangrijkste pagina's via URL-inspectie.
7. [ ] **Rich results controleren:** test elke pagina met de Rich Results Test en de Schema Markup Validator (validator.schema.org).
8. [ ] **Google Bedrijfsprofiel** (Google Business Profile) aanmaken als er een echt bedrijf met werkgebied achter de inspecties zit: servicegebied instellen, de categorie kiezen (bijv. vochtbestrijdingsbedrijf), naar de website linken en dezelfde NAW-gegevens gebruiken als in de footer.
9. [ ] **Analytics met cookietoestemming:** kies een privacyvriendelijke oplossing (bijv. Plausible, Matomo zonder cookies, of GA4 met Consent Mode v2 en een cookiebanner). Plaats geen tracking-cookies vóór toestemming en werk de privacyverklaring bij. Meet als conversies: verzonden inspectieformulier, nieuwsbriefaanmelding en klik op de YouTube-link.
10. [ ] Bing Webmaster Tools: sitemap indienen (gaat ook via import vanuit Search Console).
11. [ ] YouTube: in de videobeschrijving linken naar de homepage en naar `gratis-inspectie.html`. Op het kanaal linken naar de website.
12. [ ] PageSpeed Insights / Lighthouse op mobiel draaien (doel: groen voor Core Web Vitals).
13. [ ] Social preview testen (bijv. de LinkedIn Post Inspector of de Facebook Sharing Debugger) met de definitieve URL's.
14. [ ] Datum "Bijgewerkt op" en `dateModified` in de JSON-LD bijwerken als je inhoud aanpast.

## Onderhoud

De HTML is gegenereerd, maar je kunt de bestanden gewoon met de hand aanpassen. Houd per pagina de `<title>` onder 60 tekens en de meta description onder 155 tekens. Controleer na een wijziging of de JSON-LD nog geldige JSON is. Kleuren staan als custom properties bovenaan `styles.css`. Het donkere thema volgt de systeeminstelling. Met `data-theme="light"` of `data-theme="dark"` op `<html>` dwing je een thema af.
