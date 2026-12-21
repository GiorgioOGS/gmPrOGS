# gmPrOGS

**An open-source extension of gmProcess for rapid ground-motion characterization**

gmPrOGS is an extended and parallelized implementation of [gmProcess](https://code.usgs.gov/ghsc/esi/groundmotion-processing), the open-source ground-motion processing software developed by the U.S. Geological Survey (USGS). It is designed to support rapid earthquake response by seismic network operators, research institutions and civil protection agencies. It can be adapted to different monitoring infrastructures, networks and operational requirements.

gmPrOGS retains the gmProcess core for data organization, quality control and waveform correction. It adds modules for:

- magnitude-dependent instrument selection;
- export of ground-motion intensity measures;
- comparison of response spectra with reference elastic spectra;
- map generation;
- multilevel reporting;
- dissemination of results through a web portal.

gmPrOGS was developed and is operated at the Centre for Seismological Research of the National Institute of Oceanography and Applied Geophysics – OGS (Udine, Italy). Its operational application in northeastern Italy is the reference case study described below.

> **Status:** the code is being prepared for public release in this repository. The release will include documentation, example configuration files, a reproducible processing example and a basic, customizable version of the web interface.

---

## Why gmPrOGS

Dense networks of cost-effective sensors greatly increase the number of records available after an earthquake. These records must still be retrieved, quality-controlled and processed within the few minutes required by rapid response. As dense networks become more widespread, many seismic network operators face the same need for fast, automated processing and dissemination of ground-motion observations.

gmPrOGS addresses this need with:

- station-level parallel processing;
- integration of heterogeneous data sources;
- automated products for users with different levels of technical expertise.

## Main features

- **Station-level parallelization.** Every module whose workload grows with the number of stations runs on several cores. These modules are `assemble`, `process_waveforms`, `export_metrics`, `generate_report`, `generate_maps`, `mapspga`, `stationreport` and `combinedreport`. Parallel execution uses Python’s `multiprocessing` and `concurrent.futures`, and stations are handed out to workers in groups so that no worker sits idle.
- **Heterogeneous data sources.** gmPrOGS works with any network that provides SeedLink streams or FDSN web services with StationXML metadata, whether permanent or temporary. Real-time streams can be archived locally as daily miniSEED files, with FDSN web services as a fallback.
- **Magnitude-dependent instrument selection.** At stations with both a velocimeter and an accelerometer, the instrument is chosen according to the magnitude. In the OGS configuration:
  - for M < 4.0 the velocimeter is used when its record is valid, and the accelerometer otherwise;
  - for M ≥ 4.0 the accelerometer is always used.
- **Intensity measures.**
  - PGA, PGV and PSA at 0.3, 1.0 and 3.0 s (5% damping) for each component;
  - response spectra at 105 periods between 0.01 and 10 s.
- **Magnitude-dependent distance limits.** These reduce the computational load during seismic sequences. In the OGS configuration:

  | Magnitude | Maximum epicentral distance |
  |---|---|
  | up to 3.0 | 50 km |
  | up to 3.5 | 70 km |
  | up to 4.0 | 100 km |
  | up to 4.5 | 200 km |
  | above 4.5 | no limit |

- **Comparison with building-code spectra.** Observed spectra are compared with reference elastic spectra at each station site. The current implementation uses the Italian building code (NTC2018), with the life-safety limit state (TR ≈ 475 yr) and the subsoil category derived from Vs30. This step is implemented in a single module, whose inputs are a hazard grid, a Vs30 map and the spectral shapes of the code. It can therefore be adapted to Eurocode 8 or to other national regulations.
- **Outputs:**
  - a CSV table with the results for each component;
  - a ShakeMap input file in XML;
  - a JSON file for external applications.
- **Multilevel reporting.**
  - The event report is a single PDF: a summary map and a PGA-versus-distance plot come first, followed by a table of all stations and one page per station.
  - Reports limited to selected groups of stations can also be generated, for example for the institutions or companies that host the sensors.
- **Web portal.** Interactive event and station pages show maps, time histories and response spectra.

## Workflow

For each earthquake, gmPrOGS runs the following steps:

1. **Trigger.** An automatic location system writes each new or updated solution to a trigger file. Processing starts for every event above a magnitude threshold (M 2.5 in the OGS configuration).
2. **Data extraction.** For each station, a waveform window is extracted from the local real-time archive: from 60 s before to 100 s after the origin time in the OGS configuration. Only stations inside a user-defined area are used. In the OGS configuration, the area is extended by 100 km for M ≥ 4.0.
3. **assemble** ★. The data, metadata and event parameters are organized into the workspace file.
4. **process_waveforms** ★. Quality checks are run, the instrument response is removed and the waveforms are corrected.
5. **export_metrics** ★. The intensity measures are computed and exported as CSV, ShakeMap XML and JSON.
6. **generate_report**, **generate_maps** and **mapspga** ★. These produce the station plots and the maps.
7. **cover page**, **stationreport** ★ and **brandedreport**. These build the pages of the reports.
8. **combinedreport** ★. The pages are merged into the final PDF event report.
9. **Ground Motion Portal.** The results are published on the web portal.

★ = parallelized over stations.

The ground-motion parameters and the ShakeMap input files are written immediately after waveform processing, before maps and reports are generated, so they are available well before the end of the whole chain.

## Adapting gmPrOGS to other networks

gmPrOGS is modular: each step of the chain is performed by a separate module, so individual components can be replaced or extended without changing the rest of the system. Users can:

- **add their own networks**, permanent or temporary, including those deployed during seismic sequences, through SeedLink or FDSN web services;
- **set their own parameters**, such as the magnitude threshold, the monitored area, the time window, the distance limits and the instrument-selection rule;
- **replace the reference spectra** with those of Eurocode 8 or of another national regulation, by changing the hazard grid, the Vs30 map and the spectral shapes;
- **tailor the products** to different users, such as regional authorities, infrastructure and utility operators, and the scientific community;
- **adopt the whole workflow or reuse individual modules** within their own processing systems.

## Case study: OGS, northeastern Italy

In the OGS application, gmPrOGS processes data from **634 stations in 16 networks** (about 1900 channels). The area covers northeastern Italy and the neighbouring border regions of Austria, Slovenia and Croatia. Of these stations, **386 are cost-effective MEMS accelerometers** installed in urban areas.

The system runs on a virtual machine with 24 cores and 64 GB RAM, with 22 worker processes:

| Event size | gmProcess (sequential) | gmPrOGS |
|---|---|---|
| ~300 stations | ~1 h | 5–6 min |
| All 634 stations (M > 4.5) | – | < 10 min |

For events with about 300 stations, the ShakeMap input files are ready within about 2–4 minutes from the start of processing.

## Requirements

- Python 3
- [gmProcess](https://code.usgs.gov/ghsc/esi/groundmotion-processing) and its dependencies ([ObsPy](https://www.obspy.org), NumPy, pandas, Matplotlib)
- For the comparison with building-code spectra: a seismic hazard grid and a Vs30 map for the study area. The OGS application uses the NTC2018 hazard grid (Annex B of the 2008 code) and the Vs30 map of Italy by Mori et al. (2020).

Detailed installation instructions will be provided with the code release.

## Citation

If you use gmPrOGS, please cite:

> Capotosti, G., P. L. Bragato, C. Scaini, L. Cataldi, P. Comelli, and M. Picozzi. gmPrOGS: An Open-Source Extension of gmProcess for Rapid Ground-Motion Characterization, *Seismological Research Letters* (submitted).

and the original gmProcess software:

> Thompson, E. M., et al. (2025). Automated, near real-time ground-motion processing at the U.S. Geological Survey, *Seismol. Res. Lett.* 96, no. 1, 538–553, doi: [10.1785/0220240021](https://doi.org/10.1785/0220240021).

## Related work

- Bragato, P. L., et al. (2025). Implementing a dense accelerometer network in Veneto (NE Italy): A support for rapid earthquake impact assessment, *Bull. Earthq. Eng.* 23, 1859–1884, doi: [10.1007/s10518-025-02133-w](https://doi.org/10.1007/s10518-025-02133-w).
- Capotosti, G., P. L. Bragato, C. Scaini, and P. Comelli (2025). Near real-time acquisition and processing of seismological data from dense accelerometric networks with gmProcess, OGS Internal Report 2025/45, doi: [10.13140/RG.2.2.24911.11683](https://doi.org/10.13140/RG.2.2.24911.11683).

## License

gmPrOGS is distributed under the BSD 3-Clause License (see [LICENSE](LICENSE)). It builds on gmProcess, which the USGS releases into the public domain (Unlicense).

## Contact

Giorgio Capotosti – gcapotosti@ogs.it  
National Institute of Oceanography and Applied Geophysics – OGS, Centre for Seismological Research, Via Treviso 55, 33100 Udine, Italy
