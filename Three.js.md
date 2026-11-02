## 1. Hvilken teknologi bygger systemet på?
Three.js bygger på browserens lavniveau web-grafik-API'er:
* **WebGL (1.0 og 2.0):** Baseret på OpenGL ES. Det har været standarden for 3D på webbet i over 10 år og understøttes i stort set alle moderne browsere.
* **WebGPU:** Det nyeste næstegenerations grafik-API, som taler direkte med moderne GPU-backends (Vulkan, Metal og Direct3D 12) for lavere CPU-overhead og bedre ydeevne.
* **Fallback-mekanisme:** Three.js' nyere WebGPURenderer understøtter automatisk fallback til WebGL 2, hvis brugerens enhed eller browser ikke har WebGPU aktiveret.

## 2. Hvordan implementeres det i DOM'en?
Three.js renderer al grafik inde i et HTML5 <canvas>-element. Det tilknyttes DOM'en på en af to måder:

**1. Automatisk oprettelse:** Rendereren opretter selv sit eget canvas-element (renderer.domElement), som du indsætter i DOM'en via JavaScript (f.eks. document.body.appendChild(renderer.domElement)).

**2. Eksisterende Canvas:** Du kan sende et eksisterende <canvas id="myCanvas"></canvas> fra din HTML direkte ind i rendereren: new THREE.WebGLRenderer({ canvas: document.getElementById('myCanvas') }).

## 3. Er der et API eller Library, der kan hjælpe implementeringen?
Ja, der findes et stærkt økosystem af hjælpebiblioteker og moduler:

* **React Three Fiber (R3F):** En populær React-renderer, der lader dig bygge Three.js-scener deklarativt som React-komponenter (<Canvas>, <mesh>, osv.).

* **Drei:** En omfattende samling af færdige helpers og kontroller til React Three Fiber (kameraer, tekst-effekter, loaders).

* **lil-gui / dat.gui:** Grafiske kontrolpaneler til hurtig prototyping og justering af lys, materialer og parametre i realtid.

* **Postprocessing:** Biblioteker til visuelle effekter som bloom, depth-of-field og motion blur.
Three.js Addons: Indbyggede moduler fra Three.js såsom OrbitControls (kamerastyring) og GLTFLoader (import af 3D-filer som .gltf / .glb).

## 4. Hvilke muligheder er der for implementation?

* **ESM via CDN (Quickstart):** Importér biblioteket direkte i HTML med <script type="module"> via CDN'er (som jsDelivr, unpkg eller cdnjs) uden behov for byggeværktøjer.

* **NPM + Bundler (Produktion):** Installer pakken via npm install three og anvend et byggeværktøj som Vite, Webpack eller Parcel.
Framework-integration: Anvend dedikerede framework-wrappers som React Three Fiber (React), TresJS (Vue) eller Threlte (Svelte).

## 5. Hvilke hosting-muligheder er der i forbindelse med systemet?

Da et Three.js-projekt kører rent klient-side i browseren (HTML, CSS, JS og statiske 3D-aktiver som .gltf/.glb og teksturer), kan det hostes på alle statiske webhostingtjenester:

* **GitHub Pages:** Gratis hosting direkte fra dit GitHub-repository (velegnet til projekter og demoer).

* **Vercel / Netlify / Cloudflare Pages:** Automatisk deployment fra Git med indbygget globalt CDN.

* **AWS S3 + CloudFront / Firebase Hosting:** Skalerbar produktionshosting.
