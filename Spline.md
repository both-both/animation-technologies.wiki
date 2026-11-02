## 1. Hvilken teknologi bygger systemet på?
* Til browserbaseret 3D-rendering bygger Spline på **WebGPU og WebGL.**

* På mobile platforme benyttes native renderere via Metal på Apple/iOS og Vulkan på Android.

og det er basseret på Three.js

## 2. Hvordan implementeres det i DOM'en?
* Det implementeres i webmiljøer ved at indlejre en viewer (embed viewer), integrere det i React, eller ved at eksportere koden til dit eget web-stack.

##  3. Er der et API eller Library, der kan hjælpe med implementationen? 
Til webudvikling findes der et **Spline API** via npm-pakken @splinetool/runtime.
 Derudover understøttes biblioteker og rammeværker som **React** til web, **SwiftUI** til iOS, **Jetpack Compose** til Android
 samt **Spline MCP** til integration med AI-agenter.


## 4: Hvilke muligheder er der for implementation?

De primære implementeringsveje er:

* **Publiceret link** til direkte deling.

* **Embed af viewer** på en eksisterende webside.

* **Kode-eksport** til React eller et tilpasset web-stack.

* **Native mobilintegration** til iOS (SwiftUI / Xcode) og Android (Jetpack Compose / APK).

## 5. Hvilke hosting-muligheder er der i forbindelse med systemet?

* Du kan lade **Spline hoste scenen** og indlejre den via et publiceret link/embed.

* Du kan **eksportere koden og selv hoste** den på dit eget web-stack eller en valgfri hostingplatform (som f.eks. GitHub Pages).

Kilde: spline.design/