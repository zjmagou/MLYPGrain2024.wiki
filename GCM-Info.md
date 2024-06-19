# Shared Socioeconomic Pathways

The Shared Socioeconomic Pathways outline several different pathways
based on varying degrees of socio-economic challenges to mitigation and
adaptation. These scenarios range from sustainable development to
regional rivalry and fragmentation ([Bond, 2022](https://www.sciencedirect.com/science/article/pii/B9780128197660000067)). SSPs are integral to the
ScenarioMIP activity of CMIP6, providing narratives that guide the
projection of future emissions and land use in the models. The list of
SSPs included in this study is reproduced here.

| ID         | Activity       | Experiment                                            | Start Year | End Year | Description                                                                                                                                                                 |
|------------|----------------|-------------------------------------------------------|------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| historical | CMIP           | all-forcing simulation of the recent past             | 1850       | 2014     | CMIP6 historical.                                                                                                                                                          |
| SSP126     | ScenarioMIP    | update of RCP2.6 based on SSP1                        | 2015       | 2100     | Future scenario with low radiative forcing by the end of the century. Following approximately RCP2.6 global forcing pathway but with new forcing based on SSP1. Concentration-driven. |
| SSP245     | ScenarioMIP    | update of RCP4.5 based on SSP2                        | 2015       | 2100     | Future scenario with medium radiative forcing by the end of the century. Following approximately RCP4.5 global forcing pathway but with new forcing based on SSP2. Concentration-driven. |
| SSP370     | ScenarioMIP, AerChemMIP | gap-filling scenario reaching 7.0°C based on SSP3 | 2015       | 2100     | Future scenario with high radiative forcing by the end of the century. Reaches about 7.0 W/m² by 2100; fills a gap in RCP forcing pathways between 6.0 and 8.5 W/m². Concentration-driven. |
| SSP585     | ScenarioMIP    | update of RCP8.5 based on SSP5                        | 2015       | 2100     | Future scenario with high radiative forcing by the end of the century. Following approximately RCP8.5 global forcing pathway but with new forcing based on SSP5. Concentration-driven. |


# Info on NEX-GDDP-CMIP6

The NEX-GDDP-CMIP6 dataset is obtained from NASA's NCCS THREDDS Data Server.
A full list of the 25 GCMs selected and their information is reproduced here.

| Model              | Institution         | Atmos Component          | Ocean Component         |
|--------------------|---------------------|--------------------------|-------------------------|
| ACCESS-CM2         | CSIRO-ARCCSS        | MetUM-HadGEM3-GA7.1      | ACCESS-OM2              |
| ACCESS-ESM1-5      | CSIRO               | HadGAM2                  | MOM4                    |
| BCC-CSM2-MR        | BCC                 | BCC-AGCM3-MR             | MOM4                    |
| CanESM5            | CCCma               | CanAM5                   | NEMOv3.4.1              |
| CMCC-CM2-SR5       | CMCC                | NEMO3.6                  | NEMOv3.6                |
| CMCC-ESM2          | CMCC                | NEMO3.6                  | NEMOv3.6                |
| CNRM-CM6-1         | CNRM-CERFACS        | Arpege 6.3               | NEMOv3.6                |
| CNRM-ESM2-1        | CNRM-CERFACS        | Arpege 6.3               | NEMOv3.6                |
| EC-Earth3          | EC-Earth-Consortium | IFS cy36r4               | NEMOv3.6                |
| FGOALS-g3          | CAS                 | GAMIL3                   | LICOM3.0                |
| GFDL-CM4           | NOAA-GFDL           | GFDL-AM4.0.1             | GFDL-OM4p25             |
| GISS-E2-1-G        | NASA-GISS           | GISS-E2.1                | GISS Ocean              |
| HadGEM3-GC31-LL    | MOHC                | MetUM-HadGEM3-GA7.1      | NEMO-HadGEM3-GO6.0      |
| HadGEM3-GC31-MM    | MOHC                | MetUM-HadGEM3-GA7.1      | NEMO-HadGEM3-GO6.0      |
| INM-CM4-8          | INM                 | INM-AM4-8                | INM-OM5                 |
| INM-CM5-0          | INM                 | INM-AM5-0                | INM-OM5                 |
| IPSL-CM6A-LR       | IPSL                | LMDZ                     | NEMO-OPA                |
| KACE-1-0-G         | NIMS-KMA            | MetUM-HadGEM3-GA7.1      | MOM4p1                  |
| KIOST-ESM          | KIOST               | GFDL-AM2.0               | GFDL-MOM5.0             |
| MIROC6             | MIROC               | CCSR AGCM                | COCO4.9                 |
| MIROC-ES2L         | MIROC               | CCSR AGCM                | COCO4.9                 |
| MRI-ESM2-0         | MRI                 | MRI-AGCM3.5              | MRI.COM4.4              |
| NESM3              | NUIST               | ECHAM v6.3               | NEMOv3.4                |
| NorESM2-LM         | NCC                 | CAM4-Oslo                | MICOM                   |
| UKESM1-0-LL        | NIMS-KMA            | MetUM-HadGEM3-GA7.1      | NEMO-HadGEM3-GO6.0      |

[Taylor (2001)](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2000JD900719) proposed a diagram that statistically summarizes how well
geospatial data match each other's patterns in terms of their
correlation (such as Pearson correlation) and the ratio of their
variances (therefore standard deviations). In this study, to evaluate
the performance of downscaled GCMs, standard deviation of each variable
and the data's Pearson correlation with the original datasets are
plotted onto a polar grid below.

<img src="https://github.com/zjmagou/MLYPGrain2024/assets/165925089/b9e3e8b5-9e9b-4f3a-b292-55760a96eb5a" alt="taylorNew" width="800"/>

Overall, the 25-model ensemble excels at reconstructing historical mean, minimum and maximum temperatures while demonstrating a degree of deviation from the precipitation dataset used, with the ensemble uniformly having a correlation over 0.8 with the
observation datasets. However, the models are systemically biased. The
standard deviation of monthly mean of historical tas and daily
historical tasmax falls uniformly below the observation standard
deviation of the respective variable. The daily historical tasmin
ensemble has an average (excluding 1 outlier) of approximately 8.6,
which is, then, approximately 0.2degC more than the observation standard
deviation.