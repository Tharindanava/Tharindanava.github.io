---
title: "Watching Tea Grow"
heading: "Watching Tea Grow: Continuous Growth Monitoring of Ceylon Tea under Solar Panels"
tagline: "Using everyday cameras and machine learning to follow tea shoots from one harvest to the next."
layout: project
slug: tea-growth
permalink: /projects/tea-growth/
---

{% assign img = "/images/projects/tea-growth/" %}

{% include figure.html style="photo" src="/images/projects/tea-growth/01_agrivoltaic_tea_site.jpg" alt="Rows of green tea bushes growing beneath a raised steel frame of semi-transparent solar panels, with trees and a cloudy sky behind." caption="Tea growing beneath semi-transparent solar panels at the study site in Hanthana, Sri Lanka." %}

Tea is harvested every few weeks, yet how its young shoots grow between harvests is still mostly measured by hand. In this project, cameras photographed Ceylon tea bushes every hour for about a year at an **agrivoltaic** plantation, where solar panels and tea share the same land. Sensors alongside the cameras logged temperature, humidity and sunlight, and a deep-learning model turned the photos into measurements of shoot and canopy growth. The monitoring system and first results were published at IEEE ICIIS 2025. A journal extension, now under review, turns the photos into a continuous record of shoot growth; it revealed three distinct growth patterns and how they relate to harvesting and weather.

<div class="stat-grid" markdown="0">
<div class="stat"><span class="stat-value">~12 months</span><span class="stat-label">of continuous monitoring (2025–26)</span></div>
<div class="stat"><span class="stat-value">15,000+</span><span class="stat-label">hourly camera photos</span></div>
<div class="stat"><span class="stat-value">4</span><span class="stat-label">camera plots: 3 under solar panels, 1 in the open</span></div>
<div class="stat"><span class="stat-value">760</span><span class="stat-label">hand-labelled images</span></div>
<div class="stat"><span class="stat-value">315</span><span class="stat-label">growth cycles analysed</span></div>
<div class="stat"><span class="stat-value">3</span><span class="stat-label">distinct growth types found</span></div>
</div>

## Project walkthrough

{% include video.html src="/images/projects/tea-growth/project_walkthrough.mp4" poster="/images/projects/tea-growth/project_walkthrough_poster.jpg" label="Project walkthrough video recorded at the agrivoltaic tea site" caption="A walkthrough of the project at the agrivoltaic tea site: the plantation under the solar panels, the monitoring hardware, and the image-analysis and modelling pipeline." %}

## Why this project

Ceylon tea is one of Sri Lanka’s most important exports. Plantations pluck the tender young shoots, the bud and top leaves, every few weeks. Knowing how quickly new shoots appear therefore matters for planning harvests and understanding plant health. Today, that knowledge mostly comes from people walking the fields and checking shoots by hand, which is slow, subjective and hard to do every day.

At the same time, **agrivoltaics** is attracting growing interest. It means growing crops under solar panels, producing food and clean energy on the same land. That raises a practical question: how do the crops underneath actually grow? This project set out to see whether ordinary cameras and machine learning can follow crop growth automatically and continuously, without anyone in the field.

## The study site

The study took place at a tea plantation in Hanthana, in the mid-country tea-growing region of Sri Lanka. Rows of semi-transparent solar panels partly shade the tea bushes there. Four weatherproof cameras watched four plots: three under the panels and one in the open field, covering two tea cultivars. Each camera took a photo every hour for about twelve months, building a dataset of more than 15,000 images.

{% include figure.html style="photo" src="/images/projects/tea-growth/02_camera_views_four_plots.jpg" alt="Four photos of dense tea bushes seen from above, labelled Plot 1 to Plot 3 under solar panels and Plot 4 in the open field." caption="What each of the four monitoring cameras sees: three plots under the solar panels and one in the open field." %}

### In the field

Building the monitoring system meant designing, wiring and mounting the hardware on site: weatherproof enclosures for the cameras, sensors and single-board computers, networking back to the control room, and fixing everything to the solar-panel frame above the tea.

<div class="photo-grid" markdown="0">
<a href="{{ img | append: 'field_01.jpg' | relative_url }}"><img src="{{ img | append: 'field_01.jpg' | relative_url }}" alt="A single-board computer and network switch wired inside a weatherproof enclosure on a wall." loading="lazy"></a>
<a href="{{ img | append: 'field_02.jpg' | relative_url }}"><img src="{{ img | append: 'field_02.jpg' | relative_url }}" alt="An open sensor enclosure with a microcontroller board and wiring, held up among the tea bushes under the solar panels." loading="lazy"></a>
<a href="{{ img | append: 'field_03.jpg' | relative_url }}"><img src="{{ img | append: 'field_03.jpg' | relative_url }}" alt="View across the top of the solar panels towards misty hills." loading="lazy"></a>
<a href="{{ img | append: 'field_04.jpg' | relative_url }}"><img src="{{ img | append: 'field_04.jpg' | relative_url }}" alt="A team member carrying a ladder through the tea rows beneath the panels." loading="lazy"></a>
<a href="{{ img | append: 'field_05.jpg' | relative_url }}"><img src="{{ img | append: 'field_05.jpg' | relative_url }}" alt="Rows of tea under the solar-panel frame, with a person installing equipment on a post." loading="lazy"></a>
<a href="{{ img | append: 'field_06.jpg' | relative_url }}"><img src="{{ img | append: 'field_06.jpg' | relative_url }}" alt="A person in a rain jacket fixing a cable to the edge of the solar-panel structure." loading="lazy"></a>
</div>

{% include video.html loop=true src="/images/projects/tea-growth/pulsating_light.mp4" poster="/images/projects/tea-growth/pulsating_light_poster.jpg" label="Lights mounted under the solar panels switching on and off above the tea" caption="Supplementary lights under the solar panels running in a pulsating mode, part of the light sensing and control work at the site." %}

## Real fields are messy

Unlike photos taken in a lab, these images capture everything a real plantation throws at a camera: harsh sun and deep shade, lens glare and mist, leaf disease, flowering under stress, overgrown bushes, and days when the camera was simply offline. Coping with this messiness was a central part of the work. It also makes the dataset valuable for anyone building computer-vision tools that have to work outdoors.

{% include figure.html style="photo" src="/images/projects/tea-growth/04_field_conditions.jpg" alt="Six tea-bush photos labelled low light, strong sunlight, lens glare, blister blight, flowering and overgrown bushes; red boxes mark the disease and flowers." caption="Real-world conditions in the dataset: changing light, lens glare, leaf disease, flowering under stress and overgrown bushes." %}

## How it works

The published monitoring system turns raw camera photos and sensor readings into measurements of how tea grows:

1. **Watch.** Fixed IP cameras photograph the tea bushes every hour, while sensor modules log temperature, humidity and sunlight (irradiance). The data are collected on a local single-board computer and uploaded to the cloud, so the site can be monitored remotely.
2. **Detect.** Hand-labelled photos were used to train a U-Net deep-learning model that finds the harvestable shoots and the canopy in each photo.
3. **Measure.** From each result, simple growth indices are calculated: the share of the image covered by shoots (shoot area ratio) and by canopy (canopy area ratio). The sunlight readings give the daily light integral, the total light the plants receive each day.
4. **Relate.** The growth indices are compared over time, between plots, and against light and temperature, including with unsupervised clustering.

The journal extension, currently under review, builds a continuous model of growth over space and time from the same images, splits the record into growth cycles between harvests, and compares their shapes. Its methods will be shared after publication; its main results are summarised below.

## From photos to shoots

A “harvestable shoot” is the young bud and top leaves that pickers pluck. The detection model learned to pick these out from the surrounding mature leaves, even though they are small and similar in colour.

{% include figure.html style="photo" src="/images/projects/tea-growth/03_harvestable_shoot_detection.jpg" alt="Three images: a close-up of a tea shoot outlined in red; a camera photo of tea bushes; the same photo with small shoot regions highlighted in bright green." caption="Left: a harvestable shoot, the young bud and top leaves that are plucked. Middle: a camera view. Right: the same view with the shoots found by the deep-learning model highlighted in green." %}

{% include figure.html src="/images/projects/tea-growth/06_segmentation_model_comparison.png" alt="Dot chart comparing Dice scores of five models: U-Net 0.90, SegFormer 0.88, DeepLabV3 0.87, FPN 0.86, LinkNet 0.83." caption="Five image-segmentation models were trained on 760 hand-labelled images. U-Net detected harvestable shoots most accurately." %}

## Published results (IEEE ICIIS 2025)

The conference paper analysed four months of data:

- **Canopy is easier than shoots.** The U-Net model segmented the tea canopy with high, consistent scores. Shoots were harder: they cover only a small fraction of each image, and the limited training set and changing light added to the difficulty.
- **Shoot growth rises and falls.** The shoot area ratio varied clearly over time, with a peak of accelerated shoot growth followed by a gradual decline.
- **Plots differ.** Plotting shoot area against canopy area separated the data into clusters that matched the different plots, suggesting that each plot’s microclimate, such as how much shade it gets, influences shoot growth.
- **Light and temperature.** The daily light integral was strongly correlated with average temperature (correlation coefficient 0.869).
- **Good and poor conditions.** Unsupervised clustering (DBSCAN) of light, temperature and shoot area separated conditions with high shoot area from those with low shoot area.

These are associations observed over a four-month period, not proof of cause and effect. Full details are in the [paper]({{ '/papers/epakanda2025computer.pdf' | relative_url }}).

## Journal extension results (under review)

The results below come from the journal manuscript, which is still under peer review.

### Filling the gaps

When the camera goes offline, or a frame is spoiled by glare, frame-by-frame detection has nothing reliable to work with. The continuous model fills those days with a plausible shoot map, and it keeps the shoot pattern consistent from one day to the next.

{% include figure.html style="photo" src="/images/projects/tea-growth/07_gap_filling_before_after.jpg" alt="Grid of eight days. The top row shows camera photos with four grey “No photo” days in the middle; the middle row shows shoot detections only on photo days; the bottom row shows a shoot map for every day." caption="During a four-day camera outage, frame-by-frame detection has nothing to work with. The continuous model still produces a plausible shoot map for every day." %}

{% include video.html loop=true src="/images/projects/tea-growth/timelapse_tea_shoot_growth.mp4" poster="/images/projects/tea-growth/timelapse_poster_frame.jpg" label="Animation of tea bushes changing day by day next to a black-and-green shoot map and a line chart that draws itself" caption="Four months of growth in one patch of tea: the daily photo, the shoots tracked by the model, and the growth record building up day by day." %}

### Tracking growth over time

Turning each day’s shoot map into a single number gives a growth record you can read at a glance. Shoot coverage builds up after each harvest, peaks, and then drops when the shoots are plucked or mature into ordinary leaves.

{% include figure.html src="/images/projects/tea-growth/08_shoot_coverage_over_time.png" alt="Line chart from April to August 2025 of the share of the image covered by shoots, mostly between 1 and 4 percent, rising and falling between harvests, with daily dots scattered around the line." caption="Shoot coverage for one patch of tea. Orange dots come from individual photos; the blue line is the continuous, gap-filled estimate. Coverage builds up after each harvest (grey lines) and then falls." %}

### What we found

- **Filling the gaps matters.** Standard growth curves describe the continuous record far better than the raw frame-by-frame record. For the best-fitting curve, typical agreement between curve and data rose from 0.80 to 0.94 (on a scale where 1 is a perfect match).

{% include figure.html src="/images/projects/tea-growth/09_growth_curve_fit_improvement.png" alt="Dot chart for four growth models showing median correlation rising from about 0.62–0.80 with frame-by-frame data to 0.81–0.94 with gap-filled data." caption="Growth curves fit the continuous record much better than the frame-by-frame record, for all four curve types tested." %}

- **Three types of growth.** *Early & fast* (46% of cycles): shoots build up within about a week of harvest, then mature. *Delayed* (36%): a slow start; shoots build up late and peak roughly three weeks after harvest. *Low growth* (19%): little visible change in harvestable shoots.

{% include figure.html src="/images/projects/tea-growth/10_three_growth_types.png" alt="Three small line charts of shoot coverage against days after harvest: one peaks after about a week, one rises late and peaks after about three and a half weeks, one stays low and flat." caption="The three growth types: early & fast, delayed, and low growth." %}

{% include figure.html src="/images/projects/tea-growth/11_growth_type_map.png" alt="Scatter plot of 315 dots in three coloured groups: early & fast at upper left, delayed to the right, low growth at the bottom." caption="Each dot is one growth cycle, placed by the timing and size of its growth. The three types form distinct groups." %}

- **The mix changes through the year.** In some harvest rounds almost nine in ten cycles were early & fast. In others, delayed growth dominated.

{% include figure.html src="/images/projects/tea-growth/12_growth_types_through_the_year.png" alt="Twelve horizontal bars, one per harvest round, each split into blue, orange and green shares that vary strongly from round to round." caption="The share of each growth type in each harvest round, April 2025 to February 2026." %}

- **Under the panels vs. in the open.** All three growth types appeared both under the solar panels and in the open field, in similar proportions. Location and cultivar did not clearly separate them.

{% include figure.html src="/images/projects/tea-growth/13_growth_types_inside_vs_outside_panels.png" alt="Two horizontal bars: under solar panels 44% early & fast, 36% delayed, 19% low growth; open field 49%, 34%, 17%." caption="Growth types under the solar panels and in the open field occurred in similar proportions." %}

- **Harvesting and weather.** How often a plot was harvested was the factor most closely linked to growth type. Frequent harvesting went with more early & fast cycles and fewer delayed ones. Low-growth cycles were more common in sunnier periods with higher evaporation, which may point to dry-weather stress. These are associations, not proof of cause and effect.

{% include figure.html src="/images/projects/tea-growth/14_factors_linked_to_growth_types.png" alt="Grid of correlations between three growth types and seven factors. Harvest frequency is +0.52 for early & fast and −0.60 for delayed; sunshine and evaporation are +0.69 and +0.60 for low growth." caption="How strongly each growth type was associated with harvesting and weather. Red means more common when the factor is high; blue means less common." %}

## Why it matters

The project shows that continuous, camera-based monitoring of tea is feasible in real outdoor conditions, as a complement to slow manual checks. A continuous record can capture patterns that occasional field visits would miss. It is a step towards “digital twins” of perennial crops like tea, and towards understanding how agrivoltaic systems affect the crops growing beneath them.

## What’s next

- Combining the image record with weather data to forecast shoot growth ahead of harvest.
- Using the same images to study disease spread (such as blister blight), plant stress and flowering.
- Zooming in on growth within a single day, using the hourly photos.
- Extending the approach to more plantations, regions and tea cultivars.

<div class="section-card project-facts">

### My role

I worked on this project with Buwaneka Epakanda and Thevindu Samarasekera at the Department of Electrical and Electronic Engineering, University of Peradeniya. My contributions include conceptualisation, the field investigation and data curation, methodology and software, formal analysis, visualisation and writing.

### Recognition

- **Gold Award (1st place)**, Most Outstanding Undergraduate Energy Research 2026, Sri Lanka Energy Managers Association (SLEMA)
- **Provincial Winner (Central)**, Best Innovative Product – University, SLASSCOM National Ingenuity Awards 2025, for the AI-based remote monitoring system behind this work
- **Prof. E. F. Bartholomeusz Prize** (PEFAA, 2025) for the related project *Light Sensing and Control of an Agro-voltaic Plant*

### Publications

- B. A. B. Epakanda, **J. M. T. R. B. Navarathne**, T. D. Samarasekera, J. B. Ekanayake, G. M. R. I. Godaliyadda and M. P. B. Ekanayake, “Computer Vision-Based Remote Monitoring System for Phenotyping and Analysis of Tea,” *2025 IEEE 19th International Conference on Industrial and Information Systems (ICIIS)*, pp. 268–273. [DOI](https://doi.org/10.1109/ICIIS69028.2026.11450665) · [PDF]({{ '/papers/epakanda2025computer.pdf' | relative_url }})
- B. Epakanda, **T. Navarathne**, T. Samarasekera, R. Godaliyadda, P. Ekanayake, L. K. Weerasinghe and J. Ekanayake, “Continuous Spatio-Temporal Growth Modelling of Ceylon Tea.” Manuscript submitted; full methods and results will be shared after publication.

### Tools & techniques

Python · PyTorch · Image segmentation (U-Net, SegFormer, DeepLabV3, FPN, LinkNet) · Growth-curve modelling · PCA and clustering (including DBSCAN) · Label Studio · IP cameras with RTSP capture · ESP32 sensor modules · MQTT · Raspberry Pi · pandas · scikit-learn · matplotlib

### Acknowledgements

Thanks to the Rathnasiri Wickramanayake Training Center, maintained by the Tea Small Holdings Development Authority, for access to the agrivoltaic tea site, and to the Tea Research Institute of Sri Lanka for weather observations.

</div>
