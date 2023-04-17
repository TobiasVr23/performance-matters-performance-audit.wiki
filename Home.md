# Performance Matters Audit
Voor deze audit test ik de website van gemeente Amsterdam: https://www.amsterdam.nl/
<br>
Dit zijn de resultaten: https://pagespeed.web.dev/analysis/https-www-amsterdam-nl/xfu5f6w73e?form_factor=mobile
<br>
## Aanbevelingen
Deze aanbevelingen zijn allemaal op mobile, op desktop was de audit vrijwel helemaal in orde.
<li> Largest Contentful Paint (LCP): Verwijder de ongebruikte JavaScript code.
<li> Cumulative Layout Shift (CLS): Afbeeldingselementen hebben geen expliciete width en height.
<li> First Contentful Paint (FCP): Beperk de ongebruikte CSS.
<li> Speed Index (SI): Hier waren geen aanbevelingen van.
<li> Total Blocking Time (TBT): Voorkom dat oude JavaScript wordt gebruikt op moderne browsers.</li>

## Opportunities en diagnostics

<li> Zorg dat tekst zichtbaar blijft tijdens het laden van weblettertypen
<li> Verwijder document.write()
<li> Afbeeldingselementen hebben geen expliciete width en height.</li>


