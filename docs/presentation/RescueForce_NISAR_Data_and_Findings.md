# RescueForce (CIVISAR) — NISAR data and scientific findings

NASA Space Apps Challenge 2026 · Dancing with the SARs
Facts below come from our run `e99a9b63914b68e6` (14 Nov 2026) and the scene manifest of our repository.

---

## 2. NISAR satellite data

### 2.1 Study area

| Item | Value |
|---|---|
| Place | South Lebanon (South and Nabatieh governorates and nearby areas) |
| Bounding box (WGS84) | West 35.0° E, South 33.0° N, East 36.0° E, North 33.6° N |
| Analysis units | H3 hexagon cells, resolution 9 (about 0.1 km²); shown at resolution 8 neighbourhoods |
| Built-up cells assessed | 11,362 built-up cells; 5,783 dense enough to assess (≥ 25% covered by OSM buildings + 30 m) |
| Grid | UTM zone 36N (EPSG:32636), 20 m pixels |

### 2.2 NISAR products used

| Item | Value |
|---|---|
| Product | NISAR Level 2 GCOV (Geocoded Polarimetric Covariance), L-band |
| Orbit | Track 151, descending, frame 72 (full frame coverage) |
| Polarization | Dual-pol **HH and HV** (mode DHDH) |
| Resolution used | 20 m |
| Source | ASF DAAC, found with the ASF Search API and NASA Earthdata Search; downloaded with an Earthdata Login token |
| Collections (CMR concept IDs) | `NISAR_L2_GCOV_BETA_V1` (C3622214170-ASF), `NISAR_L2_GCOV_PROVISIONAL_V1` (C2854338529-ASF), `NISAR_L2_GCOV_V1` (C3622241360-ASF) |
| Also checked | GSLC (coherence, tested and excluded, see 3.6) and GUNW (not used) |

### 2.3 Acquisition dates (all at about 16:25 UTC)

| Role | Dates | Version |
|---|---|---|
| **Before** (baseline) | 27 Oct, 8 Nov, 20 Nov, 26 Dec 2025; 7 Jan, 19 Jan 2026 | BETA |
| **After** | 24 Jun, 6 Jul, 18 Jul 2026 | PROVISIONAL |
| **Time series** (slider) | 11 Aug, 23 Aug, 4 Sep, 16 Sep, 28 Sep, 10 Oct 2026 | PROVISIONAL |
| | 22 Oct, 3 Nov 2026 | V1 (validated) |
| Missing passes on this track | 2 Dec, 14 Dec 2025; 31 Jan – 12 Jun 2026 (12 passes); 30 Jul 2026 | not available on ASF |

### 2.4 Original file names (download references)

Download base: `https://nisar.asf.earthdatacloud.nasa.gov/NISAR/<collection>/<scene>/<scene>.h5` (Earthdata Login required). Search: https://search.asf.alaska.edu/ and https://search.earthdata.nasa.gov/

```
NISAR_L2_PR_GCOV_003_151_D_072_2005_DHDH_A_20251027T162510_20251027T162545_X05009_N_F_J_001
NISAR_L2_PR_GCOV_004_151_D_072_2005_DHDH_A_20251108T162511_20251108T162546_X05009_N_F_J_001
NISAR_L2_PR_GCOV_005_151_D_072_2005_DHDH_A_20251120T162511_20251120T162546_X05009_N_F_J_001
NISAR_L2_PR_GCOV_008_151_D_072_2005_DHDH_A_20251226T162513_20251226T162547_X05009_N_F_J_001
NISAR_L2_PR_GCOV_009_151_D_072_2005_DHDH_A_20260107T162513_20260107T162548_X05009_N_F_J_001
NISAR_L2_PR_GCOV_010_151_D_072_2005_DHDH_A_20260119T162514_20260119T162549_X05010_N_F_J_001
NISAR_L2_PR_GCOV_023_151_D_072_2005_DHDH_A_20260624T162513_20260624T162548_P05023_N_F_J_001
NISAR_L2_PR_GCOV_024_151_D_072_2005_DHDH_A_20260706T162513_20260706T162547_P05023_N_F_J_001
NISAR_L2_PR_GCOV_025_151_D_072_2005_DHDH_A_20260718T162512_20260718T162547_P05023_N_F_J_001
NISAR_L2_PR_GCOV_027_151_D_072_2005_DHDH_A_20260811T162511_20260811T162545_P05023_N_F_J_001
NISAR_L2_PR_GCOV_028_151_D_072_2005_DHDH_A_20260823T162510_20260823T162545_P05023_N_F_J_001
NISAR_L2_PR_GCOV_029_151_D_072_2005_DHDH_A_20260904T162510_20260904T162545_P05023_N_F_J_002
NISAR_L2_PR_GCOV_030_151_D_072_2005_DHDH_A_20260916T162510_20260916T162544_P05023_N_F_J_001
NISAR_L2_PR_GCOV_031_151_D_072_2005_DHDH_A_20260928T162510_20260928T162544_P05023_N_F_J_001
NISAR_L2_PR_GCOV_032_151_D_072_2005_DHDH_A_20261010T162510_20261010T162544_P05023_N_F_J_001
NISAR_L2_PR_GCOV_033_151_D_072_2005_DHDH_A_20261022T162510_20261022T162545_P05036_N_F_J_001
NISAR_L2_PR_GCOV_034_151_D_072_2005_DHDH_A_20261103T162510_20261103T162545_P05036_N_F_J_001
```

### 2.5 Processing method

1. **Search and download:** ASF Search API (track 151, frame 72, descending, demo box), download with an Earthdata Login token.
2. **Crop** each GCOV file to the study area on the 20 m UTM 36N grid.
3. **Backscatter to dB**, HH and HV; average the 6 "before" and 3 "after" passes to reduce speckle.
4. **Masks:** water (mean HV below −20.5 dB, plus 40 m), terrain from NASADEM (layover, shadow, slope > 25°), the GCOV validity mask.
5. **Corrections:** destriping of the known BETA column banding (from up to 3.3 dB to about 0.2 dB); robust centring to remove the HV offset between BETA and PROVISIONAL (about 1.2–1.5 dB).
6. **Change features per H3 cell (built-up pixels only):** HH change, HV change, polarization ratio change, share of strong drops, incidence angle, built density.
7. **Model:** Isolation Forest (scikit-learn), trained on quiet areas (no reported event within 2 km between passes), with robust Mahalanobis distance as a cross-check. Classes from training-score quantiles: top 5% *possible*, top 1% *moderate*, top 0.1% *destroyed or severe* candidate. HH must fall (collapse direction), otherwise *other change*.
8. **Second satellite:** OPERA RTC-S1 (Sentinel-1, C-band, VV/VH) on the same grid; "Corroborated" when both agree.
9. **Time series:** each later pass is compared with the June–July baseline; shown as a slider and animation in the app.

Code: `pipelines/radar/nisar/` (`discover`, `download`, `process`, `change_images`, `evaluate`, `s1_check`) in our open-source repository.

### 2.6 Supporting satellite and GIS data

| Data | Use |
|---|---|
| OPERA RTC-S1 (Sentinel-1) | Second-radar check of each candidate |
| NASA FIRMS VIIRS 375 m | Live fire detections |
| NASA Black Marble VJ146A2 / VJ246A2 | Night lights → possible power loss |
| NASADEM | Terrain mask |
| OpenStreetMap / HOTOSM buildings | Built-up mask, 268,536 footprints |
| GHSL GHS-OBAT (EU JRC) | Building height ranges |
| WorldPop 2020 | People per area (ranges) |
| OCHA COD-AB | Administrative boundaries |
| UCDP GED | Reported events, used only to pick quiet training areas and for a context test |
| Esri World Imagery | Optical background in the 3D map |

---

## 3. Scientific analysis and findings

### 3.1 Study area
South Lebanon, an area affected by armed conflict in 2026. Dense villages and towns on hilly terrain, with farmland and orchards between them.

### 3.2 Surface changes detected
Between the winter baseline (Oct 2025 – Jan 2026) and summer 2026 (Jun – Jul):

| Result (cells) | Count |
|---|---|
| Destroyed or severe candidate | 17 |
| Moderate candidate | 26 |
| Possible candidate | 134 |
| Other change (not collapse direction) | 84 |
| No detected change | 5,518 |
| Unknown (not assessable) | 5,583 |
| **Corroborated by Sentinel-1** | **13** |

The time series (11 Aug – 3 Nov 2026) shows where new candidates appear after the baseline, pass by pass.

### 3.3 How radar reveals the change
Buildings act as corner reflectors: the wall and the ground form a "double bounce" that returns a strong **HH** signal. When a building collapses, that corner disappears and HH drops. Rubble is rough and randomly oriented, which scatters energy into the cross-polarized channel, so **HV** tends to rise. In our candidate cells the median HH change is **−0.81 dB** and the median HV change **+0.38 dB**, compared with about **+0.04 dB** and **+0.18 dB** across all cells.

### 3.4 Physical drivers (hypothesis)
- **Building damage and collapse** from strikes: the HH drop with HV rise is consistent with this.
- **Other causes that can look similar:** construction or demolition, seasonal vegetation and soil moisture (winter vs summer baseline), terrain edges and texture boundaries. Cells where HH does not fall are labelled *other change*.
- Supporting evidence near candidates: FIRMS fires and Black Marble possible power loss.

### 3.5 Polarization
- **HH** is the main damage signal (loss of double bounce).
- **HV** adds the volume scattering of rubble and vegetation; it also separates water (about −23 dB) from land (about −15 dB) for the water mask.
- **L-band** penetrates vegetation better than C-band, so NISAR sees buildings under tree cover better than Sentinel-1.

### 3.6 What we tested and what we found
| Test | Result |
|---|---|
| False alarms on quiet hold-out areas (345 cells) | possible 8.7% (target 5%), moderate 1.2% (target 1%), severe 1.2% (target 0.1%) |
| Visual check of top candidates (20) | 15 plausible damage, 3 unclear, 2 false (terrain edge, texture) |
| Near reported events (< 1 km) vs far (≥ 5 km) | candidate rate 3.2% vs 4.3% (ratio 0.76): **no overall enrichment** |
| Top candidates near reported events | 50% of the top 20 lie within 1 km of an event, vs 37% of all cells |
| Coherence (GSLC) | Excluded: the long, cross-season gap carries no usable damage signal; 12-day coherence is good (0.71) and useful for future work |

### 3.7 Environmental and human impact
- Candidate damage clusters in dense villages, where people, schools, clinics and water and power sites are.
- RescueForce links each area to people ranges (WorldPop), facilities (OSM), fires and possible power loss, and ranks incidents so responders know where to check first.
- A rebuild budget gives an indicative range (US$0.4–4.3 billion for the study area, "planning indication only").

### 3.8 Limitations (what NISAR cannot establish here)
- Results are **candidates, not confirmed damage**. There is no independent damage assessment for Lebanon (no UNOSAT release), so precision and recall cannot be measured.
- **49% of built-up cells could not be assessed** (sparse buildings, terrain, water). No result does not mean no damage.
- Before and after use different processing versions (BETA vs PROVISIONAL) and different seasons.
- 12 passes are missing between 31 Jan and 12 Jun 2026, so changes cannot be dated more precisely than that gap.
- The overall rate near reported events is not higher than far away, so the signal is only partly linked to events.
- 20 m pixels and H3 cells do not resolve single small buildings with certainty.

### 3.9 Future applications
- Damage mapping for any conflict or disaster zone worldwide with the same pipeline.
- Short-gap (12-day) coherence for faster and more precise damage dating.
- Floods (HH/HV over water), earthquakes and landslides (GUNW deformation), and urban change monitoring.
- Live operation: our app already checks ASF daily for new NISAR passes and refreshes fires every 30 minutes and night lights daily.
