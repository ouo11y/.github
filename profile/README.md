<p align="center">
  <img src="https://ouo11y.github.io/logo.svg" width="72" alt="ouo11y logo">
</p>

<h1 align="center">ouo11y</h1>

<p align="center"><b>Open Unified Observability</b>: OpenTelemetry-native Real User Monitoring for web and mobile.<br>
<sub>Say "oh-you-oh-eleven-why", or just "ouo".</sub></p>

<p align="center">
  <a href="https://ouo11y.github.io"><b>Website</b></a> ·
  <a href="https://ouo11y.github.io/#features">Features</a> ·
  <a href="https://ouo11y.github.io/#pilot">Pilot program</a>
</p>

---

ouo11y gives you sessions, errors, crashes, traces and session replay from your web and mobile apps, joined to your backend traces and shown in Grafana, on infrastructure you control.

- **OpenTelemetry all the way down.** Every signal is OTLP with OTel semantic conventions, stored in Loki, Tempo and Mimir. No proprietary format; leaving ouo11y loses neither the data nor the instrumentation.
- **Session health by release.** Healthy, errored and crashed percentages per platform and app version.
- **One timeline per session.** Navigation, errors, requests and traces next to rrweb replay, with inputs masked by default.
- **Frontend to backend in one trace.** W3C Trace Context joins browser and mobile spans to your services.
- **Runs next to Sentry.** The ouo11y bridge forwards Sentry SDK traffic unchanged and turns it into OTel signals and replay.
- **Self-hosted.** Helm on Kubernetes, Docker on a single VM, or Compose on a laptop.

| SDK | Package |
|---|---|
| Web | `@ouo11y/browser` |
| React Native | `@ouo11y/react-native` |
| iOS | `ouo11y-ios` (SwiftPM) |
| Any backend | any OpenTelemetry SDK |

SDKs, the Grafana plugin, the collector distribution and deploy files are Apache-2.0; the session service (rum-api) is AGPL-3.0.

**Status:** MVP complete, pilot program open. Source is not public yet; follow the org to hear when it is.
