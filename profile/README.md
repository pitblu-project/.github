# pitblu
<p align="center">
  <img src="assets/pitblu-logo.png" alt="pitblu" width="320">
</p>


**Wifi Gateway for the Weber iGrill 2**

The iGrill App wanted to live on my phone over Bluetooth. Walk more than 3 steps and you're disconnected.  I wanted to be able to use the data somewhere else, connect it to other things and generally do more with a perfectly good piece of hardware I already owned.

pitblu started as a way of getting more out of my iGrill, but it has grown into something broader: an open platform for getting temperature data out of BBQ hardware and then doing whatever you want with it.

If I want to send an alert, hook it into some automation, build another application around it or do something completely ridiculous that nobody else would ever want to do, I should be able to.

That's really what pitblu is about.  A number of iGrill projects helped me understand what was possible, particularly **bendikwa/esphome-igrill, alongside jaydenk/igrill-remote-server, pilot1981/weber-igrill-integration-HA, 1mckenna/esp32_iGrill and sanjay900/igrill**.

pitblu isn't a fork of those projects and doesn't copy their implementations. They were research, reference and inspiration: people who had already done the hard work of poking at the iGrill protocol, figuring out how it behaves and sharing what they'd learned.

Without that work, pitblu would have been a much harder project to start. **Thank you.**

The entirety of pitblu has been built using me + ChatGPT/Codex and is moving to a local development harness.

## High Level Overview

1) Install pitblu-core on a Raspberry Pi (Follow the deployment guide).  https://github.com/pitblu-project/pitblu-core
2) Install a pitblu app (probably pitblu-simple at the time of writing - follow the deployment guide). https://github.com/pitblu-project/pitblu-simple
3) Smoke meat.


## Project architecture

pitblu separates hardware communication from the applications that use it.

There are currently two primary projects.

### [pitblu-core](https://github.com/pitblu-project/pitblu-core)

The hardware and telemetry layer.

`pitblu-core` communicates directly with supported Bluetooth thermometer hardware and exposes its capabilities through a local API.

Responsibilities include:

- Bluetooth Low Energy device discovery
- iGrill device registration and connection
- Physical probe detection
- Temperature telemetry
- Device battery information
- Connection and reconnection management
- REST API
- Server-Sent Events for live telemetry
- Hardware abstraction for future device support

`pitblu-core` is deliberately independent of the pitblu user interface.

Anything capable of consuming its API should be able to use it.

---

### [pitblu-app](https://github.com/pitblu-project/pitblu-app)

The user-facing cooking application.

`pitblu-app` consumes the services exposed by `pitblu-core` and turns probe telemetry into a practical BBQ monitoring experience.

The application is designed around the **cook**, rather than around the thermometer.

Current and planned capabilities include:

- Live probe temperatures
- Multiple thermometers and probes
- Cooker and food temperature monitoring
- Cook setup workflow
- Probe assignment and reassignment during a cook
- Target temperatures and temperature ranges
- Approaching-target alerts
- Live cook dashboard
- Temperature charts
- Cook history and journal
- Read-only shared cook displays
- QR-code sharing
- Progressive Web App support
- REST and SSE APIs for integrations

The frontend is built with **React and TypeScript**, with **FastAPI** providing the application API and serving the production frontend.

### pitblu-simple

Simple probe monitoring dashboard for four live probe readings, probe assignments and temperature graphs.

- [pitblu-simple](https://github.com/pitblu-project/pitblu-simple)

### pitblu-christmas

Simple probe monitoring dashboard for four live probes if you're using Weber iGrill to monitor your Christmas Turkey ;-)

- [pitblu-christmas](https://github.com/pitblu-project/pitblu-Christmas)

## How it fits together

```text id="dn58zk"
┌───────────────────────┐
│ Bluetooth Thermometer │
│     Weber iGrill      │
└───────────┬───────────┘
            │ BLE
            ▼
┌───────────────────────┐
│      pitblu-core      │
│        (RPi)          │
│ Hardware + Telemetry  │
│ REST API / SSE        │
└───────────┬───────────┘
            │
            │ API
            ▼
┌───────────────────────┐
│      pitblu-app(s)    │
│         (RPi)         │
│ Cook Management       │
│ Monitoring + UX       │
└───────────┬───────────┘
            │
            ├──────────────► Web / PWA
            │
            ├──────────────► Shared Cook Display
            │
            ├──────────────► Home Automation
            │
            └──────────────► Third-party Integrations
```


## Project status

pitblu is under active development.

Support currently focuses on the **Weber iGrill 2**, while the architecture is intended to support additional thermometer hardware in the future.

---
