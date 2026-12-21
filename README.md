# gmPrOGS

**An open-source extension of gmProcess for rapid ground-motion characterization**

gmPrOGS is an extended and parallelized implementation of [gmProcess](https://code.usgs.gov/ghsc/esi/groundmotion-processing), the open-source ground-motion processing software developed by the U.S. Geological Survey (USGS). It was developed at the Centre for Seismological Research of the National Institute of Oceanography and Applied Geophysics – OGS (Udine, Italy) to support rapid earthquake response in northeastern Italy.

gmPrOGS retains the gmProcess core for data organization, quality control and waveform correction. It adds modules for:

- magnitude-dependent instrument selection;
- export of ground-motion intensity measures;
- comparison of response spectra with reference elastic spectra;
- map generation;
- multilevel reporting;
- dissemination of results through a web portal.

> **Status:** the code is being prepared for public release in this repository. The release will include documentation, example configuration files, a reproducible processing example and a basic, customizable version of the web interface.

---

## Why gmPrOGS

Dense networks of cost-effective sensors greatly increase the number of records available after an earthquake. These records must be processed within the few minutes required by rapid response.

In the OGS implementation, gmPrOGS processes data from **634 stations in 16 networks** (about 1900 channels). Of these, **386 are cost-effective MEMS accelerometers** installed in urban areas. With the original sequential gmProcess workflow adopted at OGS, an event recorded by about 300 stations took nearly **one hour** to process. With gmPrOGS, the same event is processed in **5–6 minutes**.

## Main features

- **Station-level parallelization.** Every module whose workload grows with the number of stations runs on several cores. These modules are `assemble`, `process_waveforms`, `export_metrics`, `generate_report`, `generate_maps`, `mapspga`, `stationreport` and `combinedreport`. Parallel execution uses Python's `multiprocessing` and `concurrent.futures`, and stations are handed out to workers in groups so that no worker sits idle.
- **Heterogeneous data sources.** Data arrive as real-time SeedLink streams and are archived locally as daily miniSEED files. FDSN web services, with StationXML metadata, are used as a fallback.
- **Magnitude-dependent instrument selection.**
  - For M < 4.0 the velocimeter is used when its record is valid, and the accelerometer otherwise.
  - For M ≥ 4.0 the accelerometer is always used.
- **Intensity measures.**
  - PGA, PGV, and PSA at 0.3, 1.0 and 3.0 s (5% damping), for each component.
  - Response spectra at 105 periods between 0.01 and 10 s.
- **Magnitude-dependent distance limits.** These reduce the computational load during seismic sequences:

  | Magnitude | Maximum epicentral distance |
  |---|---|
  | up to 3.0 | 50 km |
  | up to 3.5 | 70 km |
  | up to 4.0 | 100 km |
  | up to 4.5 | 200 km |
  | above 4.5 | no limit |

- **Comparison with building-code spectra.** Observed spectra are compared with the NTC2018 elastic spectra (Italian building code) at each station site. The life-safety limit state (TR ≈ 475 yr) is used, and the subsoil category is derived from Vs30. This step is implemented in a single module, so it can be adapted to Eurocode 8 or to other national regulations.
- **Outputs:**
  - a CSV table with the results for each component;
  - a ShakeMap input file in XML;
  - a JSON file for external applications.
- **Multilevel reporting.**
  - The event report is a single PDF: a summary map and a PGA-versus-distance plot come first, followed by a table of all stations and one page per station.
  - Reports limited to selected groups of host stations can also be generated.
- **Web portal.** Interactive event and station pages show maps, time histories and response spectra.

## Workflow

For each earthquake, gmPrOGS runs the following steps:

1. **Trigger.** The OGS automatic location system writes each new or updated solution to a trigger file. Processing starts for every event of magnitude 2.5 or larger.
2. **Data extraction.** For each station, the waveform window from 60 s before to 100 s after the origin time is extracted from the local real-time archive. Only stations inside the OGS area are used; for M ≥ 4.0 the area is extended by 100 km.
3. **assemble** ★. The data, metadata and event parameters are organized into the workspace file.
4. **process_waveforms** ★. Quality checks are run, the instrument response is removed and the waveforms are corrected.
5. **export_metrics** ★. The intensity measures are computed and exported as CSV, ShakeMap XML and JSON.
6. **generate_report**, **generate_maps** and **mapspga** ★. These produce the station plots and the maps.
7. **cover page**, **stationreport** ★ and **brandedreport**. These build the pages of the reports.
8. **combinedreport** ★. The pages are merged into the final PDF event report.
9. **Ground Motion Portal.** The results are published on the web portal.

★ = parallelized over stations.

The ground-motion parameters and the ShakeMap input files are written immediately after waveform processing, before maps and reports are generated. For events with about 300 stations they are ready within about 2–4 minutes from the start of processing.

## Performance

These figures come from the OGS operational setup: a virtual machine with 24 cores and 64 GB RAM, with 22 worker processes.

| Event size | gmProcess (sequential) | gmPrOGS |
|---|---|---|
| ~300 stations | ~1 h | 5–6 min |
| All 634 stations (M > 4.5) | – | < 10 min |

## Requirements

- Python 3
- [gmProcess](https://code.usgs.gov/ghsc/esi/groundmotion-processing) and its dependencies ([ObsPy](https://www.obspy.org), NumPy, pandas, Matplotlib)
- For the NTC2018 comparison: the NTC2018 hazard grid (Annex B of the 2008 code) and a Vs30 map (in the OGS application, Mori et al., 2020)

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
