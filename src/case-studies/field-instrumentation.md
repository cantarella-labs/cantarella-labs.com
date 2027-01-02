---
service: instrumentation
image: /case-studies/field-instrumentation/early-prototype.jpg
title: A satellite modem for landslide early warning
pageTitle: "Case study: Developing a remote satellite modem for landslide prevention"
blurb: >-
  Extreme rainfall that triggers landslides is missed by weather models and
  falls beyond cell coverage. Developing NB-IoT-via-satellite telemetry to
  make dense, remote rain-gauge networks affordable.
facts:
  - label: Status
    value: Prototypes released
  - label: Standard
    value: 3GPP NTN · NB-IoT
  - label: Target
    value: Landslide early warning
---

<p class="eyebrow">Case study · Field instrumentation · First Prototypes!</p>

# Affordable satellite remote monitoring of rainfall

Extreme rainfall events are often poorly measured. Localized rainfall tends to be missed by forecasts and remote sensing products and rain gauges are crucial for proper measurement. Importantly, event-inducing rain may fall where network coverage is absent. We fix that by placing rain-gauges with affordable satellite connectivity, able to transmit data during rainfall and give alerts for decision-making.

## Check our current test stations

<figure>
  <a href="/rain/">
    <picture>
      <source srcset="/case-studies/field-instrumentation/rain-event-dark.svg" media="(prefers-color-scheme: dark)" />
      <img
        src="/case-studies/field-instrumentation/rain-event-light.svg"
        alt="Rain event at our Sousas test station on 1 January 2027: rain per 10 minutes, peaking at 7 mm, and the accumulated curve reaching 15 mm in just over an hour. Opens the live station data."
        style="cursor: pointer"
        loading="lazy"
        width="520"
        height="420"
      />
    </picture>
  </a>
  <figcaption>
    15 mm of rain in just over an hour, peaking at 42 mm/h: 1 January 2027
    at our test station in Sousas, Campinas, Brazil.
    <a href="/rain/">See the latest data from our stations &rarr;</a>
  </figcaption>
</figure>

<figure class="figure--dark">
  <img
    src="/case-studies/field-instrumentation/landslide_threshold.svg"
    alt="Rainfall intensity versus 96-hour accumulated rain for the February 2023 São Sebastião landslide event: only the on-site rain gauge crosses the Tatizana landslide-threshold envelopes; ERA5-Land, GFS and MERGE stay below them"
    loading="lazy"
    width="860"
    height="660"
  />
  <figcaption>
    A recent landslide event (São Sebastião, Brazil, February 2023) seen
    by an on-site rain gauge versus gridded rainfall products: only the
    gauge (blue) crosses the intensity&ndash;accumulation thresholds used
    for landslide warning — the models would have stayed silent.
  </figcaption>
</figure>

<figure class="figure--dark">
  <img
    src="/case-studies/field-instrumentation/cumulative.svg"
    alt="Cumulative rainfall curves at two stations during an extreme event: the rain gauge accumulates far more rain than the GFS and ERA5-Land gridded products"
    loading="lazy"
    width="950"
    height="430"
  />
  <figcaption>
    The same blind spot in accumulated rainfall: through the event, the
    gauges (blue) consistently outpace the gridded products.
  </figcaption>
</figure>

We are developing the next generation of modems for environmental
applications, built on the new 3GPP NTN standard — NB-IoT via
satellite. It slashes the hardware requirements and cost of satellite
communication, making it viable to deploy rain gauges and to build the dense monitoring networks
that would be cost prohibitive otherwise.

<figure>
  <img
    src="/case-studies/field-instrumentation/early-prototype.jpg"
    alt="Early prototype of the monitoring station: a tipping-bucket rain gauge on a 3D-printed mount, and its solar panel in a 3D-printed frame"
    loading="lazy"
    width="1692"
    height="1400"
  />
  <figcaption>
    The early prototype on test: tipping-bucket rain gauge and solar
    power, on 3D-printed mounts.
  </figcaption>
</figure>
