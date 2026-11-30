---
title: "Following the Water"
heading: "Following the Water: A Simulator for Sri Lanka’s Tank Cascades"
tagline: "A computer model that follows rain through a chain of village reservoirs, along with the crops, soil and nutrients that travel with it."
layout: project
slug: tank-cascade
permalink: /projects/tank-cascade/
---

{% include figure.html style="photo" src="/images/projects/tank-cascade/01a_tank_cascade_illustration_hero.png" alt="Illustration of a valley with forest at the top and three reservoirs stepping down the slope, each held back by an earthen bund, with rice terraces between them and a small village at the bottom." caption="A tank cascade: forest at the head of the valley, reservoirs stepping down the slope, and rice fields in between. (Illustration.)" %}

## At a glance

For centuries, farming communities in Sri Lanka’s dry zone have stored monsoon rain in chains of small reservoirs known as tank cascades. This project builds a physical simulator of one such cascade. It follows rain as it runs off the forest, fills one tank and spills into the next, irrigates rice fields, soaks into the ground and finally leaves the valley. Along the way it tracks the nutrients and soil the water carries and the crops and trees it grows.

<div class="stat-grid" markdown="0">
<div class="stat"><span class="stat-value">8 tanks · 11 fields</span><span class="stat-label">in a 116-hectare example valley</span></div>
<div class="stat"><span class="stat-value">4 processes</span><span class="stat-label">water, nutrients, soil and crops simulated together, from single storms to whole seasons</span></div>
<div class="stat"><span class="stat-value">Nothing lost</span><span class="stat-label">in the books: every drop and kilogram is accounted for, every day</span></div>
<div class="stat"><span class="stat-value">What if?</span><span class="stat-label">change one thing, keep the weather identical</span></div>
</div>

## Background: what is a tank cascade?

In the dry zone of Sri Lanka, most of the year’s rain falls in a few months, yet farmers need water for rice well beyond the rainy season. The solution, developed over many centuries, is the tank cascade: a series of small earthen reservoirs (tanks, or *wewa* in Sinhala) built one below another along a shallow valley.

Forest at the head of the valley catches the rain. Water that spills or seeps out of one tank is caught again by the next one down, so the same water can be used several times on its way through the valley. Each tank feeds its rice fields through small canals, and belts of trees and grass around the tanks help hold back soil. The system has been recognised by the UN Food and Agriculture Organization as a Globally Important Agricultural Heritage System.

{% include figure.html src="/images/projects/tank-cascade/01b_tank_cascade_illustration_annotated.png" alt="Labelled side view of a tank cascade showing rain, runoff from the forest, water spilling from one tank to the next, canal irrigation of rice fields, evaporation, seepage into groundwater, return flow, soil washing downhill and silt settling in a tank." caption="How a tank cascade works. Rain falling on the forest runs into a small tank, spills over its earthen bund to the next tank, and is released through canals to the rice fields. Along the way some water evaporates, some is used by trees and crops, and some seeps into shallow groundwater and returns further down. Soil and nutrients washed off the land travel with the water, and silt slowly settles in the tanks. (Illustration, not to scale.)" %}

### Why build a simulator?

Tank cascades face pressure from changing rainfall, silting tanks, land-use change and shifts in how they are managed. Questions such as “What happens in a drought year?”, “Is a chain of small tanks different from one big reservoir?” or “What does the forest upstream do for the tanks below?” are hard to answer by observation alone, because every part of the valley affects every other part. A simulator makes it possible to change one thing at a time, under exactly the same weather, and see how the whole valley responds.

## The project

The project turns a hand-drawn sketch of a typical cascade into a working computer model, written in Python. It simulates four groups of processes together:

- **Water:** rain, runoff from the land, tank storage, spills and releases, canal flow, irrigation, soil moisture, shallow groundwater, seepage and evaporation.
- **Nutrients:** nitrogen dissolved in the water, fertiliser, uptake by plants and release from organic matter in the soil.
- **Plants:** growth and harvest of rice and upland crops, and growth of the forest.
- **Soil:** erosion during storms, sediment carried by the water, and silt settling in the tanks.

How people decide to manage the tanks and share the water is deliberately left out of this first stage. The aim is to get the physical system right first, as a solid base for adding the human side later.

## How it works, in plain words

**The valley as a network.** The model draws the cascade like a power grid or a plumbing diagram. Tanks, canal sections, fields, forest patches and buffer strips are stores, and the connections between them carry water downhill. The example valley has 8 tanks, 11 fields, 4 canal sections, 3 forest areas and 4 buffer strips, covering about 116 hectares.

{% include figure.html src="/images/projects/tank-cascade/02_model_network_map.png" alt="Network diagram of the model cascade: forest areas at the top, eight tanks drawn as circles, canal sections as small squares and eleven fields as rectangles, connected by arrows for tank releases, irrigation, return flow and seepage, ending at an outlet." caption="The example cascade as the model sees it. Forests at the top feed small tanks, which spill into canals leading to the upper tank (T1) and then the village tank (T2). Canals deliver irrigation water to rice and upland fields, and water returns from the fields to the tanks below. Line width shows how much water each connection carried over four simulated years." %}

**Weather drives everything.** Hourly rain, sunshine and wind come from a built-in weather generator or from measured data. During storms, water is moved in steps of a few minutes so that fast floods are captured; crops and trees grow in daily steps.

**Strict bookkeeping.** Every movement of water, nitrogen, soil or carbon is taken out of one store and added to another through a single shared ledger. Nothing is created or lost, and the model checks this balance every simulated day. That is what makes comparisons between scenarios trustworthy.

**Built in layers.** The model is organised in layers that can be switched on one at a time: water first, then nutrients, then crops and forests, then erosion, then tank siltation. Each step keeps the books balanced, so the effect of each process can be seen on its own.

{% include figure.html src="/images/projects/tank-cascade/03_how_the_model_is_built.png" alt="Five cards showing the model’s layers (water, nutrients, crops and forests, soil erosion, silting tanks) and a dashed sixth card for people and decisions, above a banner explaining the shared bookkeeping ledger." caption="The model’s five physical layers, all resting on one shared bookkeeping ledger. The human side of the cascade (people and decisions) is the natural next layer." %}

**Easy to change, fair to compare.** A tank can be moved, a dam made leakier, a canal re-routed, a field enlarged or a crop variety swapped by editing one configuration file. Comparisons always keep the same rainfall, land area and farming calendar, so any difference comes from the change itself and not from a lucky year.

**Tested and visual.** An automated suite of 85 tests checks the model against simple cases where the right answer is known, and every run can be turned into a dashboard or an animation.

## Example: four very different years

To show what the model can do, it was run through four contrasting years: a normal year, a drought year with half the usual rain, a wet year with two extreme storms (160 mm of rain in four hours, and 110 mm in three hours), and a return to normal.

{% include video.html loop=true src="/images/projects/tank-cascade/cascade_four_years.mp4" poster="/images/projects/tank-cascade/cascade_four_years_poster.png" label="Animation of the cascade network over four years: tanks fill and empty, fields turn green and fade with each crop, and flows swell after storms, next to charts of rainfall, tank storage and crop growth." caption="Four years in 25 seconds. Tanks fill and empty, fields turn green as crops grow and fade when they are harvested, and flow lines swell after storms. The panels on the right show rainfall, water stored in the tanks and crop growth, with the current day marked." %}

- **Drought:** the tanks slowly emptied. The first rice crop of the year was still fine because it lived on water stored the year before, but the second crop almost failed and the year’s harvest fell by about 40%. Very little water left the valley.
- **Wet year:** every tank filled and spilled. The two storms briefly washed over the tops of some earthen bunds, and far more water, soil and nitrogen were flushed downstream.
- **Memory:** water stored in the tanks carries over from one season to the next. The cascade acts as the valley’s memory of past rain.

{% include figure.html src="/images/projects/tank-cascade/04_four_contrasting_years_timeline.png" alt="Four stacked charts over four years showing daily rainfall, water stored in the tanks, crop growth and water leaving the valley; the drought year empties the tanks and the wet year’s storms refill them quickly." caption="Four years day by day: rainfall, water stored in the tanks, crops growing in the fields and water leaving the valley. The drought year (orange) drains the tanks and the second crop almost fails; the storms of the wet year (blue) refill the tanks within days and flush water downstream." %}

{% include figure.html src="/images/projects/tank-cascade/05_year_by_year_at_a_glance.png" alt="Bar charts comparing the four years for rainfall, grain harvested, irrigation delivered and water leaving downstream; the drought year is lowest on every measure." caption="The four years at a glance. Halving the rain in the drought year cut the harvest by about 40%, halved the irrigation water the tanks could deliver and reduced the water leaving the valley by over 80%. Results from an illustrative test landscape, not a real catchment." %}

## Where does the rain go?

Following every drop shows where the rain ends up. Over the four years, about half of it was used by the forest at the head of the valley, about a sixth evaporated straight back from wet leaves after showers, and roughly another sixth flowed out of the valley. The crops used only a few percent, because fields cover a small part of the land. That is why what happens in the forest matters so much for the tanks below.

{% include figure.html src="/images/projects/tank-cascade/06_where_the_rain_goes.png" alt="Flow diagram splitting rain into five destinations: about half used by forest trees, 3% by crops, 17% evaporated from wet leaves, 13% evaporated from soil, fields and tanks, and 17% flowing out downstream." caption="Where four years of rain ended up in the example valley. Shares are of all the water that left the valley. Slightly more left than fell (about 3%), because the tanks and soils ended the four years drier than they started. Illustrative test landscape." %}

## Asking “what if?”

Because every comparison uses identical weather, the model can isolate the effect of a single change. Averaged over ten synthetic weather years:

- **One large tank instead of a cascade**, holding the same total water, delivered less irrigation and gave a smaller harvest, while more water and nitrogen left the valley. A single tank at the bottom of the valley cannot supply fields that sit above it.
- **Removing all the tanks** cut the irrigation water delivered by more than half.
- **Replacing the forest with bare land** more than doubled the water leaving the valley and raised nitrogen losses by about 70%, while barely changing the harvest.

{% include figure.html src="/images/projects/tank-cascade/07_what_if_experiments.png" alt="Bar charts of percentage change, compared with the traditional cascade, for four experiments: one large tank, no tanks, forest replaced by bare land and buffer strips removed, across grain harvested, irrigation, water leaving and nitrogen leaving." caption="Four what-if experiments compared with the traditional cascade, each run under the same ten synthetic weather years. These results demonstrate the method on a simplified, uncalibrated test landscape. They are not predictions for a real cascade." %}

## The simulator

Each run produces a dashboard: the network coloured by water level, crop growth or nutrient concentration, the weather, tank levels, crop growth and what leaves the valley, together with a plain-language panel describing what is happening that day. Runs can be animated day by day.

{% include video.html src="/images/projects/tank-cascade/simulator_dashboard_four_years.mp4" poster="/images/projects/tank-cascade/08_simulator_dashboard.png" label="Video of the simulator dashboard playing through four simulated years." caption="The simulator’s dashboard, with the cascade network on the left, time-series charts on the right and text panels describing each day. Press play to run through all four simulated years." %}

<p class="project-note">All numbers on this page come from the model’s illustrative test configuration with synthetic weather. They demonstrate the method; they are not predictions for a real catchment.</p>

<div class="section-card project-facts">

### Status and next steps

The physical model is a working prototype that uses illustrative values; it has not yet been calibrated against a real cascade. Natural next steps are to test it against field measurements from a real cascade, and to add the human side (how farmers and communities share water and look after their tanks) so the cascade can be studied as a coupled human–water system.

### Tools

Python · NumPy · NetworkX · Matplotlib · pytest · JSON / YAML configuration · FFmpeg

</div>
