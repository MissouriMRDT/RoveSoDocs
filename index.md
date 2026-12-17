---
layout: home

title: RoveSoDocs
titleTemplate: Documentation Hub

hero:
  name: RoveSoDocs
  text: Documentation Hub
  tagline: Guides for Today, Tomorrow, and Forever.
  image:
    src: /logo.png
    alt: VitePress

features:
  - icon: "🤖"
    title: "Autonomy Software (Doxygen)"
    details: "C++ rover autonomy stack—API reference, class interfaces, and low-level code documentation."
    link: /autonomy/_d/
    linkText: "Open Autonomy Docs"

  - icon: "📖"
    title: "Autonomy Software (Binder)"
    details: "High-level autonomy operations manual & architecture guide—subsystem deep dives, state machine, tuning guide, and vision pipelines."
    link: /autonomy/_j/
    linkText: "Open Autonomy Binder"

  - icon: "🖥️"
    title: "Basestation Software (Binder)"
    details: "Blazor-based rover basestation operations manual & architecture guide—UI components, telemetry, controls, and setup."
    link: /basestation/_j/
    linkText: "Open Basestation Binder"
    
  - icon: "🔋"
    title: "Embedded Docs (Doxygen)"
    details: "Embedded rover firmware stack—setup, API docs, hardware bring-up, framework tutorials, tips + best practices for reliable competition-ready embedded code."
    link: /embedded/
    linkText: "Open Embedded Docs"

  - icon: "📡"
    title: "RoveComm C++ (Doxygen)"
    details: "RoveComm C++ networking interface for MRDT high-level systems—API reference, source, and resources. Not intended for microcontrollers."
    link: /rovecomm/_cpp/
    linkText: "Open RoveComm C++ Docs"

  - icon: "📖"
    title: "RoveComm Protocol (Binder)"
    details: "Universal rover communications manual—wire format specifications, manifest ecosystem, multi-language bindings, and diagnostic tester tooling."
    link: /rovecomm/_j/
    linkText: "Open RoveComm Guide"

  - icon: "🛰️"
    title: "RoveSoSimulator (Jekyll)"
    details: "Unreal Engine 5 simulation environment for MRDT—testing with realistic scenarios, sensors, and repeatable runs."
    link: /RoveSoSimulator/_j/
    linkText: "Open Simulator Docs"

  - icon: "🛰️"
    title: "RoveSoSimulator (Doxygen)"
    details: "Unreal Engine 5 simulation environment for MRDT—testing with realistic scenarios, sensors, and repeatable runs."
    link: /RoveSoSimulator/_d/
    linkText: "Open Simulator Docs"
    
---

<style>
:root {
  --vp-home-hero-name-color: transparent;

  --vp-home-hero-name-background: -webkit-linear-gradient(
    120deg,
    #7a0016 0%,
    #b00020 40%,
    #0b1220 92%
  );

  --vp-home-hero-image-background-image:
    radial-gradient(560px circle at 78% 32%, rgba(153, 0, 0, 0.22) 0%, rgba(153, 0, 0, 0) 72%),
    linear-gradient(-45deg, #f6f8fb 0%, #e9eef5 55%, #dde6f2 100%);

  --vp-home-hero-image-filter: blur(36px);
}

/* Dark mode overrides */
html.dark {
  --vp-home-hero-name-background: -webkit-linear-gradient(
    120deg,
    #b00020 10%,
    #e14b4b 45%,
    #e9eef2 95%
  );

  --vp-home-hero-image-background-image:
    radial-gradient(560px circle at 78% 32%, rgba(153, 0, 0, 0.40) 0%, rgba(153, 0, 0, 0) 72%),
    linear-gradient(-45deg, #05070D 0%, #0B1220 55%, #121824 100%);

  --vp-home-hero-image-filter: blur(44px);
}

@media (min-width: 640px) {
  :root {
    --vp-home-hero-image-filter: blur(56px);
  }
}

@media (min-width: 960px) {
  :root {
    --vp-home-hero-image-filter: blur(68px);
  }
}

/* Always 3 columns for the homepage feature cards (except small screens) */
@media (min-width: 1400px) {
    .item.grid-4[data-v-b1eea84a] {
        width: 33%;
    }
}
  
@media (min-width: 960px) {
    .item.grid-4[data-v-b1eea84a] {
        width: 50%;
    }
}
</style>
