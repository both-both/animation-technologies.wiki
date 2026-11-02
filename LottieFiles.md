## 1. Hvilken teknologi bygger systemet på
LottieFiles bygger på to vektorbaserede animationsfil-formater: **Lottie JSON** (.json) og det optimerede **dotLottie** (.lottie).

* **Filstørrelse og ydelse**: Lottie JSON er ca. 60 % mindre end en GIF, mens dotLottie kan være op til 90 % mindre. Det reducerer belastningen og giver op til 5x hurtigere sideindlæsning.

* **Render-motorer & Værktøjer:** Afspilningenstegningen understøttes af høj-performance afspilningsmotorer som ThorVG, og arbejdsgangen integrerer med After Effects, Figma samt Lottie Creator.

## 2. Hvordan implementeres det i DOM'en?
* På websider implementeres Lottie ved at tilføje en Web Player
eller benytte dedikerede dotLottie runtimes.

* Afspilleren og animationsdataene hentes og afvikles via et **built-in CDN** eller lokale assets. (Bemærk: Kilderne beskriver overordnet anvendelsen af Web Player, CDN og runtimes, men indeholder ikke specifikke tekniske detaljer om, hvorvidt DOM-rendering sker via SVG- eller Canvas-elementer).

## 3. Er der et API eller Library der kan hjælpe implementationen?
Ja, platformen stiller flere officielle værktøjer til rådighed:

*  **Open Source Libraries:** Tilgængelige direkte via LottieFiles på GitHub (github.com/lottiefiles).

* **Runtimes & Players:** Offentligt tilgængelige **dotLottie runtimes**
og et klar-til-brug **Web Player**-værktøj.

* **Developer & Design Integrations:** En **VSCode-integration**
 samt plugins til Webflow, Framer, Canva og Figma.

## 4. Hvilke muligheder er der for implementation?
* **No-code / Low-code:** Direkte integration i design- og webbyggere som Webflow, Framer og Canva.

* **Web & Mobil-apps:** Indlejring i kildekode på tværs af web og mobile platforme via SDK'er og afspiller-biblioteker.

* **Interaktivitet & Data-binding**: Mulighed for at skabe interaktive animationer samt benytte Motion Tokens til at binde animations-egenskaber til dynamiske realtidsdata.

* **Filformater:** Vælg mellem standard Lottie JSON eller det stærkt komprimerede dotLottie-format.

## 5. Hvilke hosting muligheder er der i forbindelse med systemet?
* **Indbygget CDN (built-in CDN):** LottieFiles har et integreret CDN til hurtig levering af animationsfiler direkte til websider og apps.

* **Cloud Workspace / DAM (Digital Asset Management):** Centraliseret cloud-lagring til at administrere, forhåndsvise og dele animationsaktiver i teams.

* **Community Library:** Hosting og adgang til over 800.000+ gratis og premium ready-to-use animationer, der kan indlejres direkte.

Kilde: lottiefiles.com/