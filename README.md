# Ship-Traffic Monitoring around Monaco with Sentinel-1 SAR

Seasonal ship-traffic monitoring around Monaco with Sentinel-1 SAR in Google Earth Engine:
water masking, fixed and Otsu thresholding, object counting and monthly time series in Python.

## Overview
Every year the Monaco Formula 1 Grand Prix fills the waters around the principality with
superyachts. The idea for this project came from a MarineTraffic video,
[*Monaco yacht traffic surges during Grand Prix weekend*](https://www.facebook.com/MarineTraffic/videos/monaco-yacht-traffic-surges-during-grand-prix-weekendvessel-activity-around-mona/1494347062703335/).
MarineTraffic tracks ships through their AIS transponders; the question here is whether
the same surge can be seen without AIS: **can it be seen from space?**
Sentinel-1 radar works through clouds and at night, so it can follow a short event pass by
pass. The project counts vessels on every Sentinel-1 pass from April to June 2026 to catch
the Grand Prix peak, and compares winter with summer to put it in a seasonal context, all
without AIS data.

## Data
- **Sentinel-1 GRD** (C-band SAR, IW mode, VV + VH), descending orbit 66: ship detection
- **Sentinel-2 MSI** (optical, 10 m): visual check of the SAR detections and an NDWI-based
  independent count
- **JRC Global Surface Water**: permanent-water mask (occurrence ≥ 80%)

**Orbit selection**: all 2026 descending IW scenes over the area come from a single
relative orbit (66, 38 scenes, Jan–Jul). Using one orbit keeps the viewing geometry
identical across passes, so backscatter is comparable over time. From mid-April to
mid-June 2026 Sentinel-1D repeated Sentinel-1C's track one day later, which adds the
extra consecutive-day passes (e.g. 3 and 4 June).

Area of interest: ~21.3 km² of sea and coast around Monaco; 13.1 km² remain after masking
land, an 80 m coastal buffer and a hand-drawn marina/breakwater exclusion zone.

## Method
1. **Composite**: VV × VH amplitude converted to dB, which boosts ship/sea contrast.
2. **Masking**: JRC water mask, coastal buffer and marina exclusion polygon.
3. **Thresholding**: a fixed −35 dB threshold and a per-scene **Otsu** threshold
   (searched in the −40 to −10 dB tail of the histogram).
4. **Counting**: two estimators side by side
   - *connected components* (6–800 px): a conservative lower bound, since densely anchored
     yachts merge into one object
   - *pixel-based estimate*: bright pixels / 6 px per yacht, closer to reality in dense anchorages
5. **Time series**: every pass of the period, averaged per month; obvious outlier passes
   are removed before averaging.
6. **Optical check**: Sentinel-2 RGB overlays and NDWI anomaly detection.

The method is adapted from the course notebooks `ee_ship_sar` and `ee_otsu`.

## Key results
Run period: January–July 2026. Winter = Jan–Mar, summer = May–Jul (April is a transition month).

- **Grand Prix season** (April–June, every pass): traffic peaks on **4 June 2026** (~113
  estimated vessels), about 10.5× the baseline of ~11 (mean of the passes more than 10
  days from the peak). The 2026 Monaco GP ran 4–7 June, with the F1 weekend on 5–7 June.
  No Sentinel-1 pass fell on 5–7 June: the peak captures yachts arriving just before the
  race weekend, and by 9 June (two days after the race) the count is back to ~24. A
  smaller rise follows on 21 June (~48). This index uses a simplified pipeline (fixed
  threshold, pixel-based estimate) and is comparable only within its own plot.

![Grand Prix season, April–June 2026](results/gp_season_april_june.png)

**Seasonal context**

| Metric (mean per pass) | Winter | Summer | Ratio |
|---|---|---|---|
| Pixel-based estimate, Otsu | 11.0 | 75.3 | 6.8× |
| Connected components, fixed −35 dB | 1.5 | 14.9 | 10.2× |
| Connected components, Otsu | 6.9 | 12.4 | 1.8× |

- **Single scene** (22 Jan vs 9 Jun 2026): fixed threshold 3 → 22 objects, Otsu 3 → 18.
  Otsu thresholds: −34.5 dB (winter) and −29.0 dB (summer).
- **June stands out even within summer**: the pixel-based estimate averages ~137 per pass
  in June against ~36 in May and ~53 in July.

![Monthly pixel-based vessel estimate](results/monthly_pixel_estimate.png)
![Monthly connected-component counts, fixed vs Otsu](results/monthly_cc_fixed_vs_otsu.png)

<!-- Maps (screenshots of the Folium outputs), to be added:
![Detections on Sentinel-2](results/maps/s2_overlay.png)
![Summer vs winter change map](results/maps/change_map.png)
-->

### Supporting figures
| | |
|---|---|
| ![Backscatter histogram](results/backscatter_histogram.png) | ![VV vs VH](results/vv_vh_comparison.png) |
| Sea-pixel backscatter: summer has a heavier bright tail | VV, VH and VV × VH for the summer scene |

## Limitations
- **No ground truth (AIS) validation — results are relative change**, not absolute vessel counts.
- Small yachts (< ~20 m) fall below the detection limit; vessels inside the coastal buffer
  are excluded.
- Densely anchored yachts merge into single objects, so connected-component counts
  underestimate peak traffic.
- Single passes vary with transit timing and sea state; monthly averages are more robust.
- The run covers January–July. A longer run (to November) shows September as the busiest
  month; a full-year analysis is left for future work.

## How to run
The notebook runs in Google Colab and needs a Google Earth Engine account with a Cloud project.

1. Open `monaco_ship_traffic.ipynb` in Colab.
2. In the first code cell set `EE_PROJECT = 'your-ee-project-id'` to your project ID.
3. All tunable settings (period, orbit, thresholds, pixel filters) are in the
   **2.5 Parameters** cell.
4. Run the cells in order. The full period makes many Earth Engine requests; on the free
   non-commercial tier the compute quota can be reached.

## Tech stack
Python · Google Earth Engine (`earthengine-api`) · NumPy · pandas · Matplotlib · Folium
