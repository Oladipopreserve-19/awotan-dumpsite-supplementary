# Awotan dumpsite: supplementary data and scripts

Supplementary material for the paper "Leachate at an unlined dumpsite on crystalline basement: resistivity imaging checked against groundwater, topsoil metals and the vadose zone at Awotan, Ibadan, Nigeria".

Lead author: Preserve Oladipo, Independent Researcher, Ibadan, Nigeria (oladipopreserve@gmail.com).

## Contents

`1_resistivity`
- `traverses.csv`: start and end coordinates (WGS84) of the six dipole-dipole traverses T1 to T6.
- `apparent_resistivity.csv`: the 330 apparent resistivity readings (position along the line, dipole separation n, pseudodepth, Ω m).
- `res2dinv_model_blocks.csv` and `res2dinv_model_blocks_utm.csv`: RES2DINV model blocks, by distance along the line and in UTM zone 31N.
- `pygimli_cells_T1.csv` to `pygimli_cells_T6.csv`: pyGIMLi model cells. `pygimli_cells_T2_without_n_5.csv` is the T2 test without the n = 5 readings.
- `pygimli_summary.csv`, `cross_code_*.csv`, `class_share_by_traverse_depth.csv`, `near_vs_outer_tests.csv`, `depth_map_stats.csv`, `plume_map_*.csv`: summaries behind the tables and the code comparison.

`2_groundwater`
- `wells_field_and_metals.csv`: wells AJ1 to AJ10 with position, distance to the dump, field pH, EC, TDS, temperature and dissolved metals.
- `major_ions_AJ2_AJ10.csv`: laboratory major ions (Temsol Consults Ltd, October 2025; Table S4). AJ1 is left out because its row repeats a Lapite sample. These ions disagree with the field EC and are not used in the interpretation.
- `water_table_and_flow.csv`, `hydraulic_gradient_fit.csv`, `gradient_sensitivity.csv`: heads, the fitted water-table plane and its sensitivity to doubtful inputs.
- `well_traverse_distances.csv`, `wells_buffer_zones.csv`, `well_water_columns.csv`: well geometry and distance bands from the dump edge.

`3_topsoil_vadose`
- `topsoil_metals.csv`: metals and properties at the four Awotan topsoil stations.
- `enrichment_factors.csv`, `soil_station_context.csv`: recalculated enrichment factors and each station's position relative to the traverses and wells.
- `well_vadose.csv`: vadose zone thickness, assigned hydraulic conductivity and hydraulic resistance.

`4_maps`
- `dump_outline.gpkg`: the dump outline used in the paper.
- `*.tif`: resistivity depth slices and the kriged plume map (GeoTIFF, UTM zone 31N).

`5_scripts`
- `inversion_and_analysis`: pyGIMLi inversion, block statistics, hydraulic gradient and the code comparison.
- `figures_and_build`: figure and map scripts and the scripts that build the paper.
- `qgis_projects`: QGIS projects and print layouts for the maps.
- `hydrochemistry`: transcription and checks of the laboratory results.

## Notes

- The well, topsoil and vadose zone values come from the project group's shared field data at the University of Ilorin. They were transcribed from the group's unpublished B.Sc. reports because the original laboratory records were not available.
- The survey date of the resistivity data is not recorded. The EC of AJ10 is uncertain (160 or 360 µS/cm); see the paper.
- The scripts were run on the author's computer and contain local file paths. Change these to the folders above before running them. The Python scripts use numpy, pandas, scipy, matplotlib and seaborn; the inversion uses pyGIMLi; the map scripts run in the Python that comes with QGIS (GDAL/OGR).
