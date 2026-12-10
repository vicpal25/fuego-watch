# Fuego Watch design

Status: approved, 2026-12-10. Built on God's Eye View (GEV), linked as the
`upstream` remote.

## Why
- **The need.** The 3 June 2018 eruption of Volcán de Fuego killed about 200 people in communities such as San Miguel Los Lotes, which had little warning. Mudflows (lahars) still threaten the same ravines every rainy season.
- **The aim.** Help the people who decide whether to warn or evacuate those communities see what they need, in one place, in Spanish.

## Who it's for
- **The user:** a local disaster coordinator near Fuego, working at a computer. That could be a COLRED or COMRED volunteer, a municipal official, or an NGO staffer.
- **First pilot:** a specific community near Fuego that the project owner knows. Its details are to be confirmed with them.
- **The moment:** Fuego starts acting up. The coordinator opens Fuego Watch and sees:
  - what the volcano is doing
  - which way the ash is heading
  - which villages, roads and ravines are at risk
  - the latest official bulletin

  They decide whether to warn people or start an evacuation.

## Goals (first version)
1. **Opens ready for Fuego.** One link or launch option opens GEV in Spanish, framed on Fuego, Acatenango and the surrounding communities, with the right layers on and the keyless labelled satellite map (`esri-labels`).
2. **Volcano activity in one view**, from data GEV already reads:
   - earthquakes near the volcano (USGS)
   - NASA FIRMS heat hotspots on and around the summit
   - the volcano itself, from the Smithsonian GVP Data Library entry
3. **Ash direction:** the current wind at summit height (about 3,760 m), from the existing wind and weather layers (Open-Meteo), so downwind towns are visible.
4. **Who is at risk.**
   - Villages within about 15 km, from the bundled Wikidata place packs.
   - The main mudflow ravines highlighted: Las Lajas, Ceniza, Seca, Taniluyá, El Jute, Santa Teresa and others, confirmed with local sources.
   - Each village says which ravine it sits on.
5. **Official word alongside.** The latest INSIVUMEH volcano bulletin and any CONRED alert level, linked to the source and labelled as official.
6. **A 2018 replay as the opening screen:** a short guided story of 3 June 2018 in GEV's scene/story format, for training and trust.

## Non-goals (first version)
- **No alerts to families' phones** (SMS or WhatsApp). Decided later, after the coordinator has used this.
- **No other volcanoes.** Pacaya and Santiaguito come later, once the setup is reusable.
- **No eruption or mudflow modelling of our own.** Observations and official information only.

## Anti-goals: failures even if the code works
- **Looking like an official warning, or contradicting one.** Every screen carries "No es una alerta oficial — siga a CONRED y al INSIVUMEH."
- **Showing "all clear" when data is missing.** A feed that is down reads as unavailable, never as "no activity".
- **Unusable on the coordinator's real computer and connection.**

## Constraints
- **Licensing.**
  - The Smithsonian GVP volcano data is non-commercial use only.
  - Imagery and story assets must allow redistribution; Vantor open data, as in the Nepal pack, is CC BY-NC.
  - INSIVUMEH and CONRED terms for republishing bulletins are to be checked.
  - Revisit all of these before any paid use.
- **Language:** Spanish first, using GEV's `es` catalog. Keep text translatable for K'iche' or Kaqchikel later.
- **Hardware:** GEV needs a reasonably modern computer with GPU support. If the coordinator's machine can't run it, build Approach B.
- **Ownership.** GEV is MIT-licensed (Bilawal Sidhu); keep its LICENSE and copyright notice. General improvements may still go upstream as pull requests.

## Approaches considered
- **A. Fuego Watch mode inside GEV: chosen.** A preset plus a few new data pieces, reusing GEV's layers, scenes and Spanish translation. Fastest to put in front of a real coordinator. Trade-off: needs a decent computer and connection.
- **B. Lightweight 2D dashboard** fed by GEV's server. Better on weak hardware, but more new code and no 3D terrain view. Kept in reserve.
- **C. Fuego 2018 story first.** Good for training and trust, but not live. Folded into A as its opening screen.

## What it reuses in GEV
- **Volcanoes:** `src/library/entries/gvp-holocene-volcanoes.json`, the Smithsonian GVP entry in the Data Library.
- **Activity layers:** `src/layers/earthquakes`, `src/layers/firms`, `src/layers/wind`, `src/layers/weather`, and GDACS alerts in the Data Library.
- **Labelled satellite map:** the `esri-labels` map stack. Its work sits on the local branch `feat/esri-satellite-labels` and still has to be merged in.
- **Village names:** `src/data/local_data/wikidata_places` and `wikidata_cities`.
- **Event pack template:** the Nepal flood pack, `public/events/bhote-koshi-2026/` with `src/scenes/packs/nepal.js` and the scene pack registry.
- **Share links:** the view-link format in `src/view/index.js` opens a framed view with layers on.

## Open items for the build plan
1. **Ravine data:** CONRED or INSIVUMEH hazard maps, OpenStreetMap waterways, or tracing from published maps. Check the licence.
2. **Bulletin feed:** whether INSIVUMEH bulletins can be read automatically (website, RSS, social posts), or whether the first version just links to them.
3. **2018 imagery:** openly licensed before and after imagery of Fuego.
4. **The pilot community:** the villages covered, how warnings reach them today (WhatsApp, radio, bulletins), and the coordinator's computer and connection.

## Verification
- **Link test:** the Fuego Watch link opens in Spanish, framed on Fuego, with volcano, earthquake, hotspot, wind and village layers on, and the labelled map.
- **Feed-down test:** with a feed turned off, the screen says that data is unavailable.
- **Browser gate:** a check in the style of `scripts/qa-*.mjs` covers the preset and the replay.
- **Hardware test:** a manual run on a machine like the coordinator's.
- **Real-user test:** a walkthrough with the pilot coordinator.

## Keeping up with GEV
`git fetch upstream && git merge upstream/main`
