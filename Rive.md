Welcome to the animations-teknologier wiki!

## 1. Hvilken teknologi bygger systemet på?
Rive bygger på deres egen GPU-optimerede render-motor (Rive Renderer), som leverer 2D-vektorgrafik, raster og 3D-elementer direkte på grafiksystemet (via WebGL, WebGL2 og WebGPU på web)
.
### Teknologistakken består primært af:
* riv-filformatet: En kompakt binær fil, der samler alt grafik, tidslinjeanimationer, rigs (ben/mesh), State Machines og interaktionslogik i én samlet fil.

* Rive Markup Language (.rml): Et klartekstformat til Rive CLI, hvor AI-agenter og udviklere kan generere og inspicere kildekoden til scener i et læsbart format.

* **AnimaScript:** Rives eget scriptsprog med TypeScript-syntaks, der kompileres til WebAssembly (WASM) for sandboxed afvikling med tæt på native ydeevne.

## 2. Hvordan implementeres det i DOM’en?
På webplatformen implementeres Rive i DOM'en ved at indlejre et standard HTML <canvas>-element.

Rives JavaScript/WASM runtime overtager styringen af canvas-elementet og tegner grafikken direkte i GPU-konteksten (via WebGL/WebGPU)
. Man placerer et canvas-element i HTML-strukturen (fx <canvas id="rive-canvas"></canvas>) og initialiserer Rive-objektet i sin JavaScript-kode med en reference til elementet og stien til .riv-filen.

## 3. Er der et API eller Library der kan hjælpe implementation?
Ja, Rive stiller et bredt udvalg af open-source, MIT-licenserede runtimes og biblioteker til rådighed:

### **Web API / Libraries:** Official Vanilla JS/TypeScript biblioteker som @rive-app/canvas og @rive-app/webgl
.
* **Framework Wrappers:** Officielle biblioteker til React (@rive-app/react-canvas), React Native, Flutter, Webflow, Wix Studio og Framer.

* **State Machine & Data Binding API:** Programmable JavaScript/Dart/Swift APIs til at udløse triggers, lytte på events og ændre tilstande og data direkte fra applikationskoden.

* **Rive CLI:** Et kommandolinjeværktøj til at bygge og teste .riv-filer programmatisk

## 4. Hvilke muligheder er der for implementation?
Én .riv-fil kan genbruges på tværs af et stort antal platforme og miljøer uden behov for omkodning
:
* **Web:** Vanilla JS, React, Vue/Angular, React Native, Webflow, Wix Studio og Framer.

* **Mobil:** Native iOS (Swift/SwiftUI), Android (Kotlin/Java) samt Flutter.

* **Desktop & Spilmotorer:** macOS, Windows, Linux, Unity, Unreal Engine og C++ applikationer.

* **Embedded & Konsoller:** PlayStation 5, Xbox, Nintendo Switch, Smart-TVs (Apple TV) samt biler/infotainment-skærme.