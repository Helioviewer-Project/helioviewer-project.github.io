---
title: "Helioviewer Events API: Tracking Solar Events and Predictions Across Active Regions"
date: 2026-12-18T10:00:00-05:00
author: Helioviewer Team
layout: post
permalink: /2026/12/18/active-region-search
categories:
  - Development
  - General
---

The [Helioviewer Events API](https://events.helioviewer.org) collects solar
events and predictions from the
[Heliophysics Event Knowledge Base (HEK)](https://www.lmsal.com/hek/), NASA's
[CCMC](https://ccmc.gsfc.nasa.gov/) ([DONKI](https://ccmc.gsfc.nasa.gov/tools/DONKI/) flares and CMEs, and the
forecasts submitted to the
[Flare Scoreboard](https://ccmc.gsfc.nasa.gov/scoreboards/flare/)) and
[RHESSI](https://hesperia.gsfc.nasa.gov/rhessi3/). As we collect them, we keep
each one's link to the active region it came from or was issued for. That
shared reference lets us cross-reference events and predictions across all
these sources, and we now offer it to you as a
[search](https://events.helioviewer.org/active-regions): type a region number
and you get everything linked to it on one page, the flares, CMEs and other
events that were observed next to the flare forecasts that were issued for it.

## Finding a region

Open the [active region search](https://events.helioviewer.org/active-regions)
and start typing a NOAA or HARP number. The box suggests matching regions as you
type, each with its observed and prediction counts; pick one and its page opens
straight away.

![Suggestions while typing a region number](/images/uploads/2026/ar_search_autocomplete.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

You can also reach regions from the two lists on the start page: the latest
regions and the regions with the most events. Each row shows how many observed
events and predictions the region has; click the region to open it, or a count
to open it with only its observed events or only its predictions.

![Latest regions and regions with the most events](/images/uploads/2026/ar_search_page.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

## A region's events and predictions

A region's page shows everything linked to that region in two tables: the
events that were observed, and the predictions that forecast models issued
for it. The summary at the top counts both and gives the dates they span.
NOAA 13664, the region behind the May 2024 storms, has 470 observed events and
884 predictions.

![NOAA 13664: the summary and the filters](/images/uploads/2026/ar_13664_pills.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

The filters above the tables let you show only observed events, only
observed events of one type (Flare, CME, Sigmoid and so on), only predictions,
or only the predictions from a single forecast model. The address bar
keeps the region and the filter, so you can share exactly what you are looking
at: this link opens 13664 with only its
[flares](https://events.helioviewer.org/active-regions?organization=NOAA&region=13664&show=Flare).

### Observed events

These are events that actually happened in the region, such as flares, CMEs
and sigmoids, as detected in observations and reported by sources like
[NOAA SWPC](https://www.swpc.noaa.gov/) and
[SSW Latest Events](https://www.lmsal.com/solarsoft/latest_events/) through
[HEK](https://www.lmsal.com/hek/), [DONKI](https://ccmc.gsfc.nasa.gov/tools/DONKI/)
and [RHESSI](https://hesperia.gsfc.nasa.gov/rhessi3/).

![Observed events for NOAA 13664](/images/uploads/2026/ar_13664_observed.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

**Source** is who reported the event and **Type** is what it is, named the same
whichever source it came from. **Event** is the source's label, linked to the
full record as JSON. **Start** and **End** are in UTC, and **Position** carries
its [coordinate system](https://docs.sunpy.org/en/stable/reference/coordinates/index.html):
HGS (Stonyhurst, degrees), HPC (helioprojective, arcseconds) or HGC
(Carrington).

Because every source sits in the same table, one flare reported by several of
them lines up row by row. This is the X3.1 flare from NOAA 12192 on 2014-10-24,
as RHESSI, DONKI and two HEK sources each recorded it:

![The X3.1 flare of 2014-10-24 from NOAA 12192, as RHESSI, DONKI and HEK reported it](/images/uploads/2026/ar_12192_x31.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

### Predictions

These are flare forecasts issued for the region while it was on the disk, by
the models and forecast services that submit to CCMC's
[Flare Scoreboard](https://ccmc.gsfc.nasa.gov/scoreboards/flare/).

![Predictions for NOAA 13664](/images/uploads/2026/ar_13664_predictions.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

**Model** is the model or service that issued the forecast, such as DAFFS, ASAP,
ASSA or SIDC Operator. **Event** is the forecast itself, the chance of a C, M
and X class flare (C+ and M+ mean that class or above), linked to the full
record as JSON. **Issued** is when it was made, **Start** and **End** the window
it covers, and **Position** where the model placed the region.

### Using them together

With both in one place, you can put a prediction next to what really happened.
Here are some of the flare predictions the CCMC Flare Scoreboard has for NOAA
13664 on 2024-05-14, next to the flares DONKI and HEK reported from the region in the
hours that followed:

![Predictions issued for NOAA 13664 on 2024-05-14, next to the flares that followed](/images/uploads/2026/ar_13664_side_by_side.png){: style="max-width: 100%; box-sizing: border-box; padding: 10px; background: #fff; border: 3px solid #5f6b78; border-radius: 6px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25)"}

## How we do it

Every source tells us which region an event belongs to in its own way, so we
meet each one where it is. [HEK](https://www.lmsal.com/hek/) and
[DONKI](https://ccmc.gsfc.nasa.gov/tools/DONKI/) simply give the NOAA number,
and the [RHESSI](https://hesperia.gsfc.nasa.gov/rhessi3/) flare list does the
same for each of its flares. The forecast models on the
[Flare Scoreboard](https://ccmc.gsfc.nasa.gov/scoreboards/flare/) are where it
gets interesting: some give the NOAA number too, DAFFS often names an
[HMI HARP](http://jsoc.stanford.edu/HMI/HARPS.html) instead, and models like ASSA and ASAP keep their own
numbering, so we look for the NOAA region within 10 degrees of where they
point.

## All available through the API

Everything on the page comes from the Events API. One request lists every
region with how many observed events and predictions it has:

```bash
$ curl -s --compressed https://events.helioviewer.org/api/v1/regions | jq
{
  "regions": [
    {
      "organization": "HARP",
      "external_id": "10001",
      "observed_count": 0,
      "prediction_count": 58,
      ...
    },
    {
      "organization": "HARP",
```

and another returns one region with all its events, each marked with
`is_prediction`:

```bash
$ curl -s --compressed https://events.helioviewer.org/api/v1/regions/NOAA/13664 | jq
{
  "region": {
    "organization": "NOAA",
    "external_id": "13664",
    "observed_count": 470,
    "prediction_count": 898,
    ...
  },
  "events": [
    ...
```

The full reference is in the [API documentation](https://events.helioviewer.org/api-docs).

We believe having both in one place can be useful for forecast verification
and for studying how individual regions evolve.

## Links

- [Active region search](https://events.helioviewer.org/active-regions)
- [NOAA 13664](https://events.helioviewer.org/active-regions?organization=NOAA&region=13664)
- [Events API documentation](https://events.helioviewer.org/api-docs)
- [The Events API release post](/2026/11/05/events-api-released)
