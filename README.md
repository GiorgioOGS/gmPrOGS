# gmprocess-ogs
A new repository developed from the USGS gmprocess software is designed for advanced, automated processing of seismic network data and is parallelised for fast execution. It produces detailed per-station reports with waveforms, response spectra (PSA), PGA values, epicentral maps, and comparisons with NTC2018 design spectra.


-----
gmProcess is open-source software developed by the U.S. Geological Survey (USGS) for the automatic and standardised processing of ground-motion data recorded during earthquakes (Thompson et al., 2024). It was conceived as a tool for the rapid and systematic management of seismic data, supporting both seismological research and emergency response operations.

The code is based on a modular architecture written in Python, employing scientific libraries such as ObsPy, NumPy, Pandas, and Matplotlib, ensuring high interoperability with other seismological analysis tools. gmProcess allows users to read waveform recordings in MiniSEED or SAC format, remove the instrumental response, apply filters and baseline corrections, and compute key ground-motion parameters, including:
•	PGA (Peak Ground Acceleration)
•	PGV (Peak Ground Velocity)
•	PGD (Peak Ground Displacement)

The gmProcess code, distributed under an open-source Unlicense, has been modified and adapted to meet the operational needs of the Seismological Research Centre of the National Institute of Oceanography and Applied Geophysics – OGS, as part of activities related to the acquisition and processing of seismic data from networks managed by the institute and from collaborative networks, including the Dense Accelerometric Network of Veneto (RAD) (Capotosti et al., 2025).

New code modules have been developed, and several existing components have been modified, including summary_plots.py, which automatically generates summary figures containing seismic traces, response spectra (PSA), and PGA values. The NTC 2018 building code has also been integrated into this module, enabling the calculation and visualisation of design spectra for different soil classes (A–E), allowing direct comparison between observed and theoretical spectra, thus making the final products suitable for both engineering applications and operational monitoring.

The software has also been parallelised to ensure faster computation and rapid report generation, optimising performance for near-real-time processing of large seismic datasets.

At the end of the processing workflow, the software automatically generates a detailed report for each station through a rewritten reporting module designed to improve the completeness and readability of the results. In addition, a newly implemented module produces output files compatible with the external software “ShakeMap”, enabling the generation of ground-shaking maps.

The modified code will be publicly released and made accessible to all users as soon as the related scientific paper is submitted for publication.
