# SolarTech | Software & IoT Portfolio

Selected work by **Miguel Ángel Guarín Nieto**, software developer and technical lead at SolarTech, based in Armenia, Colombia. The projects below show how I connect web interfaces, payment workflows, and physical devices.

## Selected projects

| Project | What I built | Status and source |
| --- | --- | --- |
| **Smart Pool Automation** | Retrofitted a pool for remote control, integrating automated valves, sensors, and Shelly devices. The project included an API, a web dashboard, and mobile controls. | Installed system. The control code is not included in this repository. |
| **Cooliving Av. Colón** | Built service selection, fixed-price Wompi checkout links, and a separate payment-reporting flow for a laundry and lodging business. | [Live site](https://solartechsolutions.github.io/cooliving-av-colon/) · [Web source](./cooliving-av-colon/) · [Fixed-price checkout implementation](./lavanderia-cesar/index.html) |
| **MIGBoutique** | Built a storefront with product listings, a shopping cart, and favorites saved in the browser. | [Live storefront](https://solartechsolutions.github.io/migboutique/) · [Source](./migboutique/) |
| **SolarTech website** | Built a responsive company website with service and project sections, contact flows, and search metadata. | [Live site](https://solartechsolutions.github.io/) · [Source](./index.html) |

### In development: laundry machine activation

The working web checkout is separate from the machine-control prototype. The prototype uses Google Apps Script and Sheets to track authorized orders and flag duplicate references. An ESP32 provides independent credit-pulse outputs for the washer and dryer. The prototype is not presented as a live, end-to-end payment-to-machine integration.

## Repository guide

- This is a GitHub Pages repository. The public sites use HTML, CSS, and JavaScript and share a single deployment.
- The project directories are separate entry points. Keep both Cooliving paths in place because they serve different pages and may be linked from existing QR codes.
- To preview a static page locally, run `python -m http.server 8000` from the repository root and open `http://localhost:8000`. Browsing the public source does not require a checkout or a payment.
