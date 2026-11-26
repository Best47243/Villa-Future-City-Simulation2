# Future City Villa – Rooftop PV 3D Simulation (SOE ENGINEERING)

Interactive 3D simulation of the 64.5 kWp hybrid PV system at Future City Villa, Erbil
(100 × LONGi 645 W, Deye 100 kW hybrid inverter, 2 × Genex Green 96 kWh battery).

* `index.html` – start page: animated SOE ENGINEERING logo, then **Enter** (button or Enter key).
* `simulation.html` – the 3D simulation: sun & power, shading, energy & savings, battery & backup, structure, dust & cleaning.

Everything is static HTML/JavaScript – no build step, no server code, no internet libraries.

## Publish with GitHub Pages
1. Create a new repository on GitHub (for example `future-city-villa-pv`), public.
2. Upload **all the files and folders of this zip to the root of the repository**
   (`index.html`, `simulation.html`, `README.md`, `.nojekyll`, the `js` and `assets` folders).
   If the web uploader hides `.nojekyll`, it still works without it.
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   choose **main** and **/ (root)**, then **Save**.
4. After about one minute the site is live at `https://<your-user-name>.github.io/<repository-name>/`.
5. Make the QR code from that address. Scanning it opens the SOE logo animation; tap **Enter** to open the simulation.

Add `?lite` to the address for older phones and computers.
