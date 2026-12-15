---
title: 'HistoWUI-US: Mapping the Wildland-Urban Interface across the conterminous United States at fine spatial granularity from 1985 to 2020'
authors:
- YuyingRenCU
- Leyk, Stefan
- Balch, Jennifer K.
- Iglesias, Virginia
- Berg, Aleksander
- Davydzenka, Tsimur
year: '2026'
journal: Scientific Data
doi: 10.1038/s41597-026-08983-6
tags:
- urban interface
- wildland urban
zotero_key: JUF62A5S
item_type: journalArticle
url: https://openalex.org/W7249718245
source_url: 'unpaywall: https://www.nature.com/articles/s41597-026-08983-6_reference.pdf'
fulltext_status: fulltext
synced: '2026-12-15'
---

# HistoWUI-US: Mapping the Wildland-Urban Interface across the conterminous United States at fine spatial granularity from 1985 to 2020

## Abstract

Wildfire risk is increasingly shaped by the rapid transformation of human–environment interactions in the Wildland–Urban Interface (WUI). Yet, existing WUI maps are often static and do not capture how settlement expansion and land-cover change affect fire dynamics over time. This research develops a multi-decadal time series of fine-resolution gridded WUI maps (HistoWUI-US) that account for spatial and temporal variability in human–vegetation interactions at the local scale across most of the conterminous United States. By expanding the WUI representations to a series of layers with fine spatial (30 m) and temporal (5 years) resolution over more than three decades (1985–2020), this novel data product enables unprecedented analyses of changes in WUI classes over time. Such data analysis can help advance understanding of how potential wildfire exposure evolves in response to settlement growth, land-use change, and shifting climatic conditions. Ultimately, this data infrastructure can be used to derive new empirical evidence to support long-term fire risk monitoring, mitigation, and policy development.

## Full text

Scientific Data 

DATA DESCRIPTOR | Article in Press 

# **HistoWUI-US: Mapping the Wildland-Urban Interface across the conterminous United States at fine spatial granularity from 1985 to 2020** 

**Yuying Ren ]]]** ● **Stefan Leyk ]]]** ● **Jennifer K. Balch** ● **Virginia Iglesias ]]]** ● **Aleksander Berg ]]]** ● **Tsimur Davydzenka ]]]** 

Received: 13 July 2026 / Accepted: 28 November 2026 

#### **Abstract** 

Wildfire risk is increasingly shaped by the rapid transformation of human–environment interactions in the Wildland–Urban Interface (WUI). Yet, existing WUI maps are often static and do not capture how settlement expansion and land-cover change affect fire dynamics over time. This research develops a multi-decadal time series of fine-resolution gridded WUI maps (HistoWUI-US) that account for spatial and temporal variability in human–vegetation interactions at the local scale across most of the conterminous United States. By expanding the WUI representations to a series of layers with fine spatial (30 m) and temporal (5 years) resolution over more than three decades (1985–2020), this novel data product enables unprecedented analyses of changes in WUI classes over time. Such data analysis can help advance understanding of how potential wildfire exposure evolves in response to settlement growth, land-use change, and shifting climatic conditions. Ultimately, this data infrastructure can be used to derive new empirical evidence to support long-term fire risk monitoring, mitigation, and policy development. 

## **Background and Summary** 

Wildfire risk has emerged as a significant global concern, affecting ecosystems, economies, and societies. With climate change accelerating in recent years and the built environment rapidly expanding into flammable landscapes, an increasing number of structures and people are directly impacted by wildfire events, drawing heightened public attention to this issue. Wildfires can behave in varied ways depending on local conditions, which can be observed and best measured at appropriate spatial and temporal scales. For instance, frequent, lowto moderate-intensity fire was a defining ecological process across much of the West in North America, maintaining relatively open and heterogeneous forest structures, promoting nutrient cycling, and limiting the accumulation and continuity of surface and ladder fuels<sup>1–4</sup> . However, the rising intensity of human activities, including decades of fire suppression, and global and regional climate change have altered land use and land cover patterns, leading to substantial changes in fire characteristics. Regional climates, particularly, have shifted, leading to longer and drier fire seasons across much of the country. Concurrently, the fire season has also been expanded by the prevalence of human-ignited wildfires in the United States<sup>5</sup> . Human-caused wildfires are now 

This Article in Press is shared early to give you faster access to new research. It is citable and carries a permanent DOI. The final edited version will replace it automatically. 



~~<u>Sc</u>~~ ientific Data 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

among the most pressing natural hazards, with devastating social, health, economic, and environmental consequences. 

The behavior of wildfires varies significantly under different local conditions, due to natural environments, socio-economic factors, and cultural contexts<sup>6</sup> . Understanding these variations is critical for addressing wildfire risks effectively. Policymakers aim to develop strategies for improved wildfire management and monitoring, while the general public seeks guidance on safe residential areas, and researchers strive to identify the factors driving changes in fire behavior or regimes. 

One of the critical tools in wildfire risk assessment is the Wildland-Urban Interface (WUI), which represents the area where houses and flammable wildland vegetation intermingle<sup>7</sup> . Recent research has found an increase in global WUI area by 35.6% from 2000 to 2020 and estimated 1.2 billion people living in the WUI worldwide in 2020<sup>8</sup> . Existing WUI maps<sup>8–14</sup> have proven to be useful representations of these areas of human-vegetation interactions, locally and nationally, as well as contemporary and historically, but persistent limitations remain. For example, block-based WUI maps<sup>14</sup> determine the WUI class labels using census block units for the U.S. from 1990 to 2020 at a 10-year interval. Due to the use of large irregular administrative units, block-level WUI maps suffer from spatial aggregation effects such as the Modifiable Areal Unit Problem (MAUP)<sup>15</sup> that can result in biased attribute summaries. 

In contrast, building-based WUI maps are derived raster data layers that represent the WUI classes for the U.S. at very fine spatial resolution (30 m) using building footprints from the Microsoft Open Building Footprints dataset and land cover data as ancillary variables around 2015<sup>11</sup> . These building-based WUI maps have been created for single points in time both for the conterminous U.S.<sup>11</sup> and globally<sup>16</sup> . Additionally, building-based multi-temporal maps have been generated for more constrained geographies<sup>10,13</sup> . 

All existing WUI data products have in common that they are based on class definitions that remain constant across different regions and climate zones. To date, there are no consistent and systematic multi-temporal WUI maps based on actual property locations for the conterminous U.S. The time-series of fine-resolution gridded WUI maps described herein (HistoWUI-US) overcomes some of these limitations and fills this data gap. First, HistoWUI-US enables researchers to track landscape changes at fine resolution (i.e., 30 m) over time, and thus, understand what places are most likely to transition to a specific WUI class. Second, time-series WUI maps can provide a more complete understanding of how potential wildfire exposure may have developed, locally, in different regions, and what the potential impact could be for population and society. Third, the customizable classification tools provided with this data product can be used to adjust local class definitions to different environmental or climatic conditions to advance research on local housing-vegetation interactions that are relevant for wildfire hazards. 

## **Methods** 

We mapped our WUI classes as guided by previous efforts that created block-level WUI (BKWUI, hereafter) layers<sup>12</sup> and building-based WUI (using Microsoft Building Footprints; called MSWUI-2020, hereafter) maps<sup>9,11</sup> but integrated fine-resolution multi-temporal built-up data to revise the local classification procedure to define meaningful WUI and non-WUI classes. Using these class definitions, we created time-series of WUI maps using wildland vegetation categories from the annual landcover maps of the National Landcover Database (NLCD)<sup>17</sup> and a harmonized, multi-source building dataset with construction year and structure type information from the Historical Settlement Data Compilation for the U.S. (HISDAC-US) project<sup>18–20</sup> for different points in time. We created the gridded WUI time series maps at 30 m spatial resolution and 5 years temporal resolution for most of the conterminous United States (CONUS) from 1985 to 2020. Such a time series product has the potential to advance our current understanding of spatial WUI distributions and their evolution over longer 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

periods, at fine spatial detail and over large geographic extents, thus overcoming some of the most persistent limitations in existing data products. 

These spatial data layers were integrated through raster overlay operations, and WUI and other land cover classes were defined based on focal raster analysis involving vegetation and building-related data as described in more detail below. 

### **Representations of the Built Environment** 

Building data were derived from the building dataset that was used to develop HISDAC-US Version II, an integrated, nationwide dataset including approximately 145 million building records that combines Microsoft Open Building Footprints (Open City Model), Parcel Atlas data, and property records from Zillow’s Transaction and Assessment Database (ZTRAX)<sup>21</sup> , including point geolocation, year of construction, and building use (e.g., residential, commercial, industrial, agricultural)<sup>18</sup> . 

The availability of building construction year information enables a reliable reconstruction of historical building distributions, while structure type (building use) attributes allow the selection of residential buildings only as well as the use of all building types. This distinction supports the generation of alternative WUI products and provides different perspectives of WUI distributions depending on the assumed role of residential housing versus other structure types that may influence wildfire exposure and land-use dynamics<sup>22</sup> . Buildings lacking construction-year information cannot be assigned to a historical time step and are therefore excluded from the time-series layer. Consequently, apparent temporal differences in building density and WUI extent may reflect both actual settlement change and spatial variation in construction-year information<sup>18,20</sup> . Users should consider the accompanying completeness indicators when interpreting temporal trends, particularly in regions with substantial missing construction-year information. The magnitude and spatial distribution of this source of uncertainty is assessed in the Technical Validation section. 

#### **Creating Gridded Layers of Building Counts** 

To ensure data quality and consistency, we applied a series of hierarchical filtering steps to the building dataset. First, records associated with parcel-level placeholders or non-residential vacant land were excluded from the main dataset (i.e., entries with integration codes indicating parcels and those classified as vacant land use). These removed records were preserved separately for reference. Next, exact duplicate records - defined as having identical geographic coordinates, construction year, and land use classification - were identified and reduced to a single representative entry. For locations with multiple records sharing the same geometry, we prioritized records with valid construction year information. If at least one record at a given location contained a valid year of construction, all records lacking valid year information were removed. These excluded records were saved separately to document data loss associated with missing temporal attributes. Finally, for records sharing both the same geographic coordinates and construction year, we prioritized entries with valid land use classification. If valid classifications were present within a group, only those records were retained. If all records in the group lacked valid classification, a single record was preserved to maintain spatial representation (Fig. 1). 

Building point records were first partitioned by time (5-year intervals) using the built-year attribute from 1985 to 2020 and structure type (building use; all buildings versus residential only). To generate time-series of gridded layers of building counts per grid cell at 30-m resolution, we used the raster properties of the CONUSwide NLCD raster layers as reference for spatial resolution, extent and projection (using Albers Equal Area Conic projection, EPSG: 5070). The building point coordinates were spatially overlain on the gridded layer; if a building point was located within a grid cell, that cell value was incremented ( + 1) resulting in building count per grid cell (Fig. 1). 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 



**Fig. 1** Workflow for creating multi-temporal gridded layers of the built environment using different input data sources (Microsoft Open Building Footprints (Open City Model), Parcel Atlas parcel data, and property records from Zillow’s Transaction and Assessment Database (ZTRAX)) as well as layers of wildland vegetation coverage based on NLCD annual layers, at fine spatial and temporal resolution. 

To carry out the rasterization process, each building centroid was assigned to the grid cell index within the template raster layer based on its geographic coordinates as described above. Building point features sharing the same row and column indices were added, producing a building count per grid cell layer where cell values represent the number of structures located within that 30-m grid cell. 

This rasterization process created multi-temporal (1985–2020 in 5-year steps) data layers, what we call Builtup Property Locations (BUPL), as related to the original HISDAC-US BUPL data product<sup>18,20</sup> . It was carried out separately for: (a) all building types (resulting in layers BUPL-ALL-YEAR with YEAR indicating years 1985–2020), and (b) residential buildings only (resulting in BUPL-RES-YEAR with YEAR indicating years 1985–2020). This differentiation will allow the user to create different versions of the WUI classification involving building use as an underlying criterion. 

In addition to the time series of BUPL layers (1985–2020), we created a 2020-complete version that also included all valid and non-duplicative building locations without a built year record by the end of 2020 (BUPLALL-2020-compl and BUPL-RES-2020-compl). Since the most recent date of the combined data sources was early 2021, the combination of records with and without construction year represents a BUPL layer of maximum completeness. The resulting multi-temporal BUPL gridded layers provide a fine-resolution representation of the number of built structures suitable for detailed spatial and spatial-temporal analysis and for subsequent neighborhood-based density estimation as described below. 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

#### **Building density** 

Building density was estimated using a circular moving-window approach applied to the gridded BUPL building count layers. For each grid cell, density represents the number of buildings within a surrounding circular neighborhood, expressed as buildings per square kilometer. For a given grid cell at column _c_ and row _r_ , building density was calculated as Eq. (1): 



<!-- Start of picture text -->
P i;j 2Ω c;r Bi;j<br>BD c;r ¼ � 1 ;  000 ;  000 ð1Þ<br>πR 2<br><!-- End of picture text -->

where BD _c;r_ is the building density for the grid cell at column _c_ and row _r_ , Ω _c;r_ denotes the circular neighborhood centered on that grid cell, _Bi;j_ is the number of buildings in cell ð _i; j_ Þ, _R_ is the neighborhood radius in meters, and the factor 1 _;_ 000 _;_ 000 converts the denominator from square meters to square kilometers. 

A circular neighborhood with a target area of 1 km<sup>2</sup> (A) was used to calculate local building density and wildland vegetation coverage. This corresponds to a radius of approximately 564 m based on ( _A_ = πR<sup>2</sup> ), and was implemented as a 19-cell radius, or 570 m, at 30 m spatial resolution. The selected neighborhood size is broadly consistent with the 500 m-radius neighborhood recommended for building-based WUI mapping by Carlson _et al_ . (2022), who found that this scale provided a useful balance between capturing meaningful clusters of development and retaining spatial precision. Smaller neighborhoods were more sensitive to isolated buildings and classification errors, whereas larger neighborhoods provided limited additional gains and could reduce spatial detail<sup>11</sup> . The slightly larger radius used in this study preserves the general scale supported by Carlson _et al_ . (2022) while defining an approximately 1 km<sup>2</sup> neighborhood, therefore improving interpretability and reducing sensitivity to small positional or classification uncertainties in the underlying building and landcover data. 

This focal aggregation approach avoids smoothing assumptions often associated with kernel density estimation while providing a spatially explicit measure of local building intensity in the immediate surroundings of each grid cell. 

To improve computational efficiency at the CONUS scale, raster layers were processed in three spatial chunks with overlapping padding equal to twice the neighborhood radius used for density estimation. This ensured accurate density estimation for cells near chunk boundaries. Building density layers were generated for each time step and for both building-type variants. 

### **Spatial Layers of Vegetation Classes** 

The National Land Cover Database (NLCD), produced by the Multi-Resolution Land Characteristics (MRLC) consortium, provides nationwide land cover classifications derived from Landsat imagery and other ancillary data<sup>17</sup> . We used the annual NLCD product, which offers land cover maps from 1985 to 2025 generated using deep learning–based classification approaches that improve temporal consistency and classification accuracy<sup>17,23</sup> . 

To match the time points of the building datasets, NLCD layers from 1985 to 2020 at 5-year intervals were selected. 

#### **Wildland vegetation** 

Wildland vegetation classes assumed to be relevant to wildfire processes, including deciduous forest, evergreen forest, mixed forest, shrub/scrub, grassland/herbaceous, woody wetlands, and emergent herbaceous wetlands, were extracted and used to quantify potentially flammable vegetation cover in the surrounding landscape (Fig. 1). In addition, the open water and perennial ice/snow class from the NLCD was saved separately for the mapping process. 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

#### **Vegetation coverage** 

NLCD land cover maps were first reclassified into binary rasters, distinguishing wildland vegetation from all other land cover types. This binary classification was used to estimate wildland vegetation coverage within a 1 km<sup>2</sup> circular neighborhood around each grid cell, consistent with the building density analysis (Fig. 1). For each grid cell, wildland vegetation coverage was calculated as shown in Eq. (2): 



<!-- Start of picture text -->
P i;j 2Ω c;r Vi;j<br>WVC c;r ¼ � 100 ð2Þ<br>Nc;r<br><!-- End of picture text -->

where WVC _c;r_ represents the percentage of wildland vegetation coverage for the grid cell at column _c_ and row _r_ , Ω _c;r_ is the 1 km<sup>2</sup> circular neighborhood centered on that grid cell, _Vi;j_ is a binary indicator equal to 1 for wildland vegetation cells and 0 otherwise in cell _(i,j)_ and _Nc;r_ is the total number of valid cells within the neighborhood. This approach provides a spatially explicit measure of proximate vegetation exposure while maintaining consistency with established WUI definitions based on neighborhood-level conditions. 

To distinguish between intermix and interface WUI, a second set of wildland vegetation layers was created by first identifying contiguous patches composed of pixels with at least 75% wildland vegetation coverage. Patches with a total area of at least 5 km<sup>2</sup> were retained, and a 2.4 km buffer was generated around them. The resulting layers include both the qualifying vegetation patches and their surrounding buffer areas that will be used subsequently in the classification process. 

### **Mapping the Wildland-Urban Interface at fine spatial and temporal resolution** 

All building and vegetation gridded layers were clipped to the CONUS boundary and harmonized to a common Albers Equal Area Conic projection with 30 m spatial resolution. Although building and land cover datasets originate from different sources and carry different projections, all final products share identical grid geometry, extent, spatial reference system and resolution. 

To increase efficiency in processing large spatial data and computationally costly moving-window calculations, the gridded layers were split into three overlapping chunks, with overlap widths determined by the neighborhood radius times two (38 pixels). This padding ensured accurate focal statistics near chunk boundaries. Both the vegetation layers and building data were temporally aligned covering the period 1985 to 2020 at 5-year intervals as well as the 2020-complete layers. 

The WUI classification framework derives from established census-block-based definitions applied to a raster environment by evaluating local neighborhood conditions around each grid cell using definitions that are adapted to that neighborhood scale<sup>9</sup> as has been tested recently<sup>11</sup> . This approach reduces spatial aggregation effects, including the Modifiable Areal Unit Problem (MAUP), and enables fine-scale, multi-temporal analysis. 

The WUI classification process relies on the above-described derived gridded data inputs for each time step: (a) building density (residential-only as well as all building types), (b) wildland vegetation coverage, and (c) the original annual NLCD layers (for Open water and perennial ice/snow classes). 

Each grid cell was evaluated based on the below neighborhood-scale criteria and thresholds (Fig. 2) and assigned to one of the following classes: 

- **Intermix WUI (class code 1)** : If local building density (Local BD) exceeds 6.17 structures/km2 and local wildland vegetation coverage (Local WVC) is greater than or equal to 50%. 

- **Interface WUI (class code 2)** : If Local WVC is less than 50%, but the cell is located within 2.4 km of an area of at least 5 km2 with at least 75% wildland vegetation and Local BD is greater than 6.17 structures/km<sup>2</sup> . 

- **Wildland–Low Building (class code 3)** : If Local WVC is greater than or equal to 50% within the surrounding neighborhood and Local BD is greater than 0 and less than or equal to 6.17 structures/km<sup>2</sup> . 

- **Wildland–No Building (class code 4)** : If Local WVC is greater than or equal to 50% and Local BD equals 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 



**Fig. 2** HistoWUI-US map classification criteria to produce two WUI classes, two wildland classes, and two urban classes. 

0 structures/km<sup>2</sup> . 

- **Other vegetated (urban, agricultural, and barren; class code 5):** If Local WVC is less than 50%, but cell is located within 2.4 km of an area of at least 5 km<sup>2</sup> with at least 75% wildland vegetation, and Local BD is less than or equal to 6.17 structures/km<sup>2</sup> . OR: If Local WVC is less than 50%, and cell is not located within 2.4 km of an area of at least 5 km<sup>2</sup> with at least 75% wildland vegetation, and Local BD is less than 49.42 structures/ km<sup>2</sup> . 

- **Urban–High Building (class code 6):** If Local WVC is less than 50% and cell is not located within 2.4 km of an area of at least 5 km<sup>2</sup> with at least 75% wildland vegetation and Local BD is greater than or equal to 49.42 structures/km<sup>2</sup> . 

- **Water (class code 7):** NLCD open water and perennial ice/snow classes. 

- **NoData (class code 0):** cells outside the mapped area. 

This classification was applied independently for each time step and for both building-type variants (all buildings and residential only), resulting in a consistent, high-resolution WUI time series suitable for longitudinal analysis of WUI evolution, expansion and transformation. It should be noted that although the output WUI layers have a spatial resolution of 30 m, 30 m represents the output grid spacing not the spatial support of the classification variables. Building density and vegetation coverage assigned to each 30-m cell are calculated from the surrounding ~1 km<sup>2</sup> neighborhood (i.e., the spatial context). Thus, each cell provides a spatially precise location for the resulting WUI class, while the class itself represents built environment-vegetation conditions in the surrounding landscape. This is crucial for the identification of WUI classes that are defined by the cooccurrence of buildings and flammable vegetation. 

## **Data Records** 

The datasets described herein<sup>24–26</sup> are located in the collection (sub-dataverse) “Historical classifications of the Wildland-Urban Interface across the conterminous United States” (HistoWUI-US v1.0), accessible through the 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

“Data Compilation on Vegetation-Urban Interaction across the conterminous United States (HISVUI-US)” hosted at the Harvard Dataverse data repository. The HistoWUI-US v1.0 collection contains three datasets: 

1. Time series of gridded maps of the Wildland-Urban Interface across the conterminous United States (1985–2020) (HistoWUI-US v1.0 Time-Series): Includes the time series of the WUI maps 1985–2020 for all building types and residential buildings only (https://doi.org/10.7910/DVN/0UASLU). 

2. Gridded maps of the Wildland-Urban Interface across the conterminous United States based on complete building records in 2020 (HistoWUI-US v1.0 2020 complete): Includes the WUI classifications for all building types and residential buildings only, using building records with and without built year by the end of the year 2020 (https://doi.org/10.7910/DVN/ASCQAZ). 

3. HistoWUI-US tract-level building data completeness and uncertainty indicators across the conterminous United States (HistoWUI-US v1.0 Input Data Uncertainty): Includes a vector file with various uncertainty and agreement metrics at the tract level (https://doi.org/10.7910/DVN/VBRXFI). 

Below, these different datasets are described in more detail. 

### **Fine resolution WUI maps: Time series and 2020 complete versions** 

The multi-temporal WUI classifications (Fig. 3) are organized as compressed archives in the dataset “HistoWUIUS v1.0 Time-Series” (HistoWUI-US-ALL-TS.zip and HistoWUI-US-RES-TS.zip). They are available as georeferenced gridded layers with file names indicating the respective year and the building types included, for example “HistoWUI_ALL_1985.tif” for WUI classes in 1985 based on all building types or “HistoWUI_RES_1985.tif” for WUI classes in 1985 based on residential buildings only. As mentioned above, these gridded layers cover the period from 1985 to 2020, have a spatial resolution of 30 meters, and a temporal resolution of 5 years, and all layers are provided in GeoTIFF format. 

For ALL types of buildings, the data include not only residential, but also commercial, industrial, agricultural, and miscellaneous building types. To avoid over-estimating the number of structures, we merged the different building types into one if they share the same geometry as explained above. We built a time-series of WUI maps for which we only take residential building types (RES) into account during the mapping process. It should be noted that some additional uncertainty must be expected since building (land) use data are subject to underestimation depending on the completeness of the original input data. Duplicate residential property records with identical geographic locations were merged to only one record to avoid local overestimation of structure locations. Users who integrate the residential version of gridded WUI maps should be aware of such uncertainties. 

Also included is a dataset “HistoWUI-US v1.0 2020 complete” which contains the 2020-complete classifications that are based on all buildings with and without construction year information by the end of 2020 (HistoWUI_ALL_2020_compl.tif and HistoWUI_RES_2020_compl.tif organized in a compressed archive HistoWUI-US-2020-compl.zip). The 2020-complete layers additionally include building records with valid geolocation but missing construction year. Because these records occur in the integrated contemporary building inventory, they are treated as buildings present at approximately the time represented by the 2020 inventory. They are therefore included in the 2020-complete representation but are not assigned a construction year of 2020 or added to any historical time step. Thus, these records cannot be included in the time series data. 

These layers cover most of the CONUS, excluding Hawaii, Alaska. Tracts with incomplete building data are flagged in the uncertainty layer (see below). To maintain uniformity across input and output data layers, we have adjusted the alignment of the WUI layers to match the raster properties of the NLCD layers. We use the Albers Equal Area Conic projection specifically designed for the contiguous United States (EPSG:5070) as the spatial reference system for the gridded WUI data products. 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 



**Fig. 3** Fine-resolution time series and contemporary WUI maps for the CONUS ( **a** ) More recent, complete (2020) WUI map for the CONUS ( **b,e** ) WUI time stamps for the Denver Metro ( **b,c** ) and Greater Los Angeles area ( **d,e** ) for 1990 and 2020, respectively. 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

### **Spatial uncertainty layer and agreement measures** 

We provide some relevant uncertainty information based on differences between building datasets aggregated to 2010 census tract boundaries for temporal and spatial consistency. Census tracts were selected as the reporting unit because they provide sufficient spatial detail to represent local variation in data completeness and reliability while avoiding overinterpretation of small positional and classification discrepancies. Although census blocks offer finer spatial granularity, building footprint centroids may not always fall within the correct block because of geolocation uncertainty, footprint geometry, boundary alignment, or errors introduced during image-based building detection and classification. Aggregating these differences at the tract level reduces sensitivity to such localized mismatches and provides a more stable representation of broader spatial patterns of uncertainty, rather than emphasizing errors at individual pixels or buildings. The uncertainty data are distributed through a vector layer using 2010 census tract boundaries, with all uncertainty measures included in the associated attribute table. The vector file in GeoParquet (PARQUET) format (HistoWUI_input_data_uncertainty_by_tract.parquet) is hosted in the dataset “HistoWUI-US v1.0 Input Data Uncertainty.” 

We created several disagreement measures of building count estimates (ratios) from different sources at three levels to measure building count agreements including (a) between the complete 2020 version with and without construction year (BUPL-ALL-2020-compl) and the number of buildings in the Microsoft Building Footprint data from 2020 (MS-2020), which we call Level 1 agreement, (b) between building counts in 2020 with constructions year (BUPL-ALL-2020) and BUPL-ALL-2020-compl (Level 2 agreement) as well as (c) between the BUPL-ALL tract-level summaries (1990–2020) and census-based data on housing units of the respective years (Level 3 agreement). We also include an exemplary flag for tracts that indicates tracts with high incompleteness in building data and should be excluded from analysis due to data quality issues. The data user can reproduce these calculations and adjust the thresholds used for exclusion as appropriate for their application. Details of the above calculations and queries are provided in the next section, and while the provided data product covers the whole CONUS, the presented results are based on the data covering the CONUS except those tracts carrying the exemplary flag. 

## **Technical Validation** 

We conduct our evaluation in two steps. First, we compared the BUPL data layers, which are the main new input for the WUI classification, for different years with other data representing built-up environments. This instructs the user about the agreement between different related data sources in addition to the thorough evaluations of HISDAC-US layers<sup>18–20</sup> . Second, we compared the created WUI time series to other existing WUI classifications to provide the user with information about the level of agreement between these different data products. 

### **Agreement and completeness of building layers** 

The building count agreement measures are calculated at three different levels. To quantify uncertainty more efficiently, we resampled the building count rasters from 30 m to 250 m and then aggregated them to the census tract level to derive three different agreement indicators. 

#### **Level 1 agreement:** 

We computed the proportional agreement in tract level building counts between the complete BUPL data in 2020 and Microsoft Open Building Footprints (lvl1_ratio = BUPL-ALL-2020-compl / MS-2020). Level 1 agreement can be understood as a comparison between the most recent complete BUPL count record (all 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

buildings with and without construction year) and the MS-2020 record, considered to be a highly complete remote-sensing based building record (Fig. 4a). It should be noted that OpenCityModel is based on the 2018 release of the Microsoft Building footprint dataset and thus MS-2020 used here is not an entirely independent dataset for comparison. Thus, we view this comparison as a consistency check to confirm that these two datasets are very similar. Differences are due to MS-2020 records that remain unmatched to records in the other input data, BUPL records that are not matched with an MS-2020 entry, or possible duplicates in BUPL during the HISDAC-US data production. 

#### **Level 2 agreement:** 

We also computed the ratio of tract-level building count between BUPL-ALL-2020 and BUPL-ALL-2020compl to quantify the number of missing built-year records per tract (lvl2_ratio = BUPL-ALL-2020 / BUPLALL-2020-compl). Level 2 agreement quantifies how much completeness is inherent to the building records used for the creation of the time series of BUPL (those that have a construction year indicated) as shown in Fig. 4b. It can be regarded as the level of minimum missingness in historical BUPL layers. 

#### **Level 3 agreement:** 

We also added a comparative analysis between tract-level BUPL summaries (all structures and residential structures) and U.S. Decennial Census-block-level housing unit counts (BLKHU, hereafter), aggregated to tracts (e.g., BLKHU-2020 for the year 2020, originally available at the block-level) as shown in Fig. 4c,d. These tractlevel ratios were computed for different points in time (e.g., lvl3_all_ratio_2020 = BUPL-ALL-2020 / BLKHU2020 for all structures in 2020 and accordingly for the other points in time as well as for residential units only). Level 3 agreement is important because Census housing unit data were used to produce the Block-level WUI data products for the different decadal points in time 1990–2020, and the semantics between these attributes (building locations vs. housing units) are expected to be different with some consequences for the final WUI classification. 

As mentioned above, using an exemplary query, a number of tracts were flagged for exclusion when they met either of the following conditions: (1) BUPL-ALL-2020-compl contained less than 30% of the building counts represented in MS-2020 (lvl1_ratio <0.3), or (2) BUPL-ALL-2020 contained less than 10% of the records represented in BUPL-ALL-2020-compl (lvl2_ratio <0.1). In other words, tracts were excluded if they showed either very low agreement with the MS-2020 building layer or very low completeness in terms of BUPL records with built-year information. Tracts that did not meet either exclusion criterion were retained for subsequent analysis hereafter. Excluded tracts are called tracts with extreme missingness hereafter (labeled in the data tables with extreme_uncer_1). 

Based on this example query, 5,932 out of 72,539 tracts were excluded, representing 8.18% of all tracts and approximately 20% of the total tract area. We used the OR logic because either source of uncertainty may compromise the robustness of time-series WUI classification: low agreement with MS-2020 suggests potential underrepresentation in the BUPL building record, while low built-year completeness limits the reliability of historical building representations. While relatively few tracts showed very low agreement with MS-2020, missing built-year information represented a more common source of uncertainty. The combined exclusion criterion therefore provides a conservative way to identify tracts with high uncertainty before subsequent analysis. Because tolerance for incompleteness may vary across applications, we provide this threshold combination as an example and encourage users to adjust the thresholds, or to use alternative combinations of lvl1_ratio and lvl2_ratio, depending on the sensitivity of their analysis to uncertainty in the building data. 

Figure 5 illustrates the relationships between different building count datasets at the census tract level (excluding the selected tracts with extreme missingness), highlighting both their similarities and important 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 



**Fig. 4** Spatial patterns of tract-level agreement measures for Agreement Levels 1–3 with ( **a** ) Level 1 agreement between BUPL-ALL-2020-compl and MS-2020 (lvl1_ratio = BUPL-ALL-2020-compl/ MS-2020) ( **b** ) Level-2 agreement between BUPL-ALL-2020 and BUPL-ALL-2020-compl (lvl2_ratio = BUPL-ALL-2020 / BUPL-ALL-2020-compl) and ( **c** ) and ( **d** ) temporal comparison for Level 3 agreement (1990 and 2020) between BUPL-ALL and BLKHU (lvl3_all_ratio_2020 = BUPL-ALL-YEAR / BLKHU-YEAR with YEAR = 1990 and 2020, respectively), across the conterminous United States (CONUS). 

differences. As shown in Fig. 5a, BUPL-ALL-2020-compl and MS-2020 exhibit a strong linear relationship (r = 0.962), indicating a high degree of consistency between the two datasets at the tract level. This agreement is expected, as both BUPL and MS-2020 are derived from building- or structure-based spatial data (i.e., building footprints or locations). The spatial association between BUPL-ALL-2020, which includes only buildings with recorded construction years, and BUPL-ALL-2020-compl, which includes all buildings regardless of built-year availability, is strong (r = 0.861; Fig. 5b). This indicates that buildings with built-year information broadly reproduce the spatial distribution of the complete 2020 building inventory. Overall, approximately 70% of BUPL-ALL records contain valid built-year information. The tract-level lvl2_ratio further characterizes spatial variation in the availability of these records and provides a more direct measure of data completeness for constructing the historical time series. Across time, the correlation between BUPL-ALL and BLKHU remains relatively low (r = 0.547 in 1990 and r = 0.654 in 2020), indicating substantial discrepancies between the two measures when aggregated to the census tract level (Fig. 5 c,d). These correlations suggest that the datasets capture and summarize aspects of the built environment in different ways, rather than representing directly comparable quantities. 

Overall, these results demonstrate that differences between building count layers are primarily driven by their underlying data sources and methodologies, rather than temporal variation alone. Figures 4 and 5 highlight that while BUPL-ALL differs systematically from census-based housing unit estimates, it aligns closely with building-based datasets (e.g. MS-2020 based on Microsoft building footprint) but lacks a portion of built-up 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 



**Fig. 5** Building count per tract correlations between: ( **a** ) BUPL-ALL-2020-compl and MS-2020, ( **b** ) BUPL-ALL-2020 and BUPL-ALL-2020-compl, ( **c** ) BUPL-ALL-1990 and BLKHU-1990 and ( **d** ) BUPL-ALL-2020 and BLKHU-2020. Data shown are queried as described in text, excluding tracts with extreme missingness and zero land area tracts. 

locations in the BUPL time series due to missing construction year records. Overall, this supports the suitability of the building input data used in constructing time series of WUI classification layers as part of the HistoWUIUS data collection and suggests that our data product effectively fills a critical gap by extending structure-based building information into a consistent spatio-temporal framework. While the effect of missing construction year information is assessed by the level 2 agreement as described above, the user should also be aware of the presence of survivorship bias in the underlying building density layer, which occurs when built structures are demolished without being recorded in the data. A recent case study indicates that about 1.1% (or 0.11% per year on average) of the building stock was demolished in Colorado between 2008 and 2017<sup>27</sup> , although demolition rates can vary notably across states and should be quantified whenever the information becomes available. To put this in context, buildings without construction-year information are excluded from every time step. Thus, building density and WUI extent can be underestimated in the time steps in which these buildings existed, and trends can be distorted where the share of such records differs between older and newer buildings. In contrast, structures that were demolished or replaced before the date of the property data assessment can be missing from the time steps in which they still existed, so earlier WUI extent may be underestimated, and WUI growth overstated. The Colorado case study covers only one decade, and demolition rates may differ in earlier parts of the study period. The effect of survivorship bias remains mostly hidden since the existence of a built structure demolished prior to the date of a property data assessment is often unknown and can only be measured or quantified if historical records are available. 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

### **Agreement between different WUI classifications** 

To evaluate the HistoWUI-US time series, we conducted correlation and regression analyses comparing HistoWUI-ALL with the block-level WUI product (BKWUI) for 1990, 2000, 2010, and 2020. For the contemporary comparison, we compared HistoWUI-ALL-2020-compl, derived from BUPL-ALL-2020-compl, with MSWUI-2020 and two global WUI products, the gridded global WUI dataset by Chen _et al_ .<sup>28</sup> (Chen-WUI, hereafter) and Schug _et al_ .<sup>16</sup> (Schug-WUI, hereafter). Chen-WUI is a global gridded dataset (400 m resolution) consisting of a 2020 baseline layer, based on building footprints from Meta’s 30 m High Resolution Population Density maps and 10 m ESA WorldCover land cover, and a time series at five-year intervals from 1985 to 2020, based on the 30 m Global Land Cover with a Fine Classification System (GLC-FCS) and 100 m built-up layers from the Global Human Settlement program (GHS-BUILT-S). Schug-WUI is a global gridded WUI layer for 2020 (10 m resolution), based on ESA WorldCover land cover data (2020) and GHS-BUILT-S built-up surface (2018), with a 500-m neighborhood radius. MSWUI-2020 is a building-based WUI product derived from Microsoft Building Footprints using a 500-m neighborhood radius. While the building-footprint inventory has an average observation year of approximately 2015, it incorporates footprints extracted from satellite imagery acquired during the years prior to 2020<sup>11</sup> representing the most complete remote-sensing based building inventory whose temporal currency is sufficiently similar to BUPL-ALL-2020-compl. We therefore refer to the product as MSWUI-2020. For each product, we calculated the total WUI area across CONUS and the proportions of individual WUI classes within census tracts and counties to evaluate patterns of agreement and disagreement at national, regional, and local scales. 

Figure 6 compares the extent of intermix and interface WUI mapped by HistoWUI-ALL and other WUI products after excluding tracts with extreme missingness or zero land area. From 1990 to 2020, HistoWUI-ALL and BKWUI exhibit similar temporal increases in total WUI area; however, BKWUI generally assigns a larger proportion of the mapped area to intermix WUI. In contrast, the Chen-WUI time-series product consistently maps substantially greater WUI extents, with total WUI area approximately 2.2 to 2.9 times larger than for HistoWUI-ALL and BKWUI. This difference is driven primarily by intermix WUI, for which the Chen-WUI estimates are approximately 2.3 to 3.6 times larger. Among the contemporary 2020 products, HistoWUI-ALL2020-compl, MSWUI-2020, the Chen-WUI-2020-baseline, and Schug-WUI-2020 produce comparable total WUI area estimates, ranging from approximately 0.95 to 1.05 million km<sup>2</sup> . MSWUI-2020 maps the largest total WUI area, whereas Schug-WUI-2020 maps the largest intermix area and the smallest interface area. The ChenWUI-2020 time-series layer maps approximately 50% more total WUI area than the Chen-WUI-2020-baseline, while, contrarily, the HistoWUI-ALL-2020-compl layer maps approximately 50% more WUI area than the corresponding HistoWUI-ALL time-series product, a trend that would be expected. 

We carried out a sensitivity test to examine how similar MSWUI-2020 (500 m radius) and HistoWUI-ALL2020-compl are if the classification scheme is as consistent as possible. We applied a 17-grid cell radius (510 m) and the same thresholds as used in Carlson _et al_ . (2022) for the same study area. We found high levels of similarity between the two data layers: HistoWUI-ALL-2020-compl (510 m radius) had a slightly smaller total WUI area (by 27,948.0 km<sup>2</sup> , or 2.66%) compared to MSWUI-2020 (500 m radius) with very similar class compositions of intermix and interface. Subtle differences persist due to differences in land cover and building input data. In this study, we retain the 570 m neighborhood, which resulted in similar area estimates (969,212 km<sup>2</sup> of total WUI, compared to 1,021,083 km<sup>2</sup> with the 510 m radius, and similar intermix and interface proportions), to create the primary HistoWUI-US data collection for reasons given in Methods section (Building density). We advise the user to make use of the provided tools to adjust and customize the classification as they see fit for their application. We do not interpret 570 m as an optimal neighborhood size. For this reason, neighborhood radius is a configurable parameter in the released workflow so that users can evaluate sensitivity for applications in which WUI boundary placement is consequential. 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 



**Fig. 6** CONUS Wildland–Urban Interface (WUI) tract area distributions by WUI class and data source for different points in time (1990–2020). Data shown are queried as described in the main text, excluding tracts with extreme missingness and zero land area tracts. 

Figure 6 illustrates that the time series of HistoWUI-ALL in 2020 backwards is based on around 33% less area classified as WUI which can be seen as the compromise of having unique fine-scale spatial WUI layers over more than 30 years. Below, we will examine the differences between the WUI layers at the tract- and county level to better understand the spatial variation and nuances of (dis)agreement. 

### **Spatial distributions of WUI data differences** 

The spatial distribution of differences between WUI fractions at the tract level (Fig. 7) reveals distinct datasetand time-dependent patterns of variation across the conterminous United States. Differences between HistoWUI-ALL-2020-compl and MSWUI-2020 are generally small in magnitude and spatially sparse, with most areas clustered near zero but also localized patches of positive (red) and negative (blue) deviations (Fig. 7a). This pattern suggests overall consistency between the two data products, with no strong, spatially coherent bias in either direction, but some notable spread across the CONUS. 

The comparison between HistoWUI-ALL-2020-compl and HistoWUI-ALL-2020, primarily reflects the effects of building records with missing construction year information that are present in BUPL-ALL-2020compl, but absent in the time series of the resulting WUI classification (Fig. 7b). Consequently, differences between the resulting WUI classifications are predominantly positive and spatially extensive, particularly across the eastern United States, indicating higher estimated WUI fractions in the HistoWUI-ALL-2020-compl data layer due to more complete representation of the built environment. These positive differences are not distributed uniformly across space but are concentrated in regions with more fragmented development patterns and higher proportions of buildings with missing construction year information. This pattern, which appears less prominent in the West, highlights the sensitivity of the HistoWUI-US framework to input data completeness. This suggests that variations in building inventory coverage - rather than actual landscape change - can substantially influence WUI estimates in contemporary and thus in historical datasets. 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 



The comparisons between HistoWUI-ALL and BKWUI for 1990 and 2020 exhibit pronounced regional contrasts (Fig. 7c,d). Negative differences (blue) are more prevalent in the eastern U.S., including the Great Lakes and Appalachian regions, indicating that HistoWUI-US tends to estimate lower WUI fractions than BKWUI in these more densely developed and fragmented landscapes. This is likely a result of whole block units being classified as WUI while HistoWUI-US refines those block areas, spatially. In contrast, positive differences 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

**Fig. 7** Spatial distributions comparing tract-level WUI fractions derived from different data products across the conterminous United States (CONUS), expressed as differences between WUI proportions derived from: ( **a** ) HistoWUI-ALL2020-compl and MSWUI-2020; ( **b** ) HistoWUI-ALL-2020-compl and HistoWUI-ALL-2020; ( **c** ) HistoWUI-ALL-1990 and BKWUI-1990; and ( **d** ) HistoWUI-ALL-2020 and BKWUI-2020; ( **e** ) HistoWUI-ALL-1990 and Chen-WUI-1990; ( **f** ) HistoWUI-ALL-2020 and Chen-WUI-2020; ( **g** ) HistoWUI-ALL-2020-compl and Chen-WUI-2020-baseline; ( **h** ) HistoWUI-ALL-2020-compl and Schug-WUI-2020. Positive values (red) indicate higher WUI fractions in the WUI data product on the left side of the subtraction, while negative values (blue) indicate lower values; white indicates near-zero differences; dark grey indicates tracts that were excluded due to extreme missingness, based on the example query described in the main text. 

(red) appear more frequently in parts of the western U.S. and in less densely populated regions, suggesting higher WUI fractions of HistoWUI-US under conditions of sparse and dispersed development, compared to block-level classifications. Compared to 1990, the 2020 pattern appears more spatially heterogeneous, reflecting increasing complexity in how the two datasets represent evolving settlement patterns. 

Comparisons with the Chen-WUI time-series product reveal more systematic differences (Fig. 7e,f). In both 1990 and 2020, negative differences are widespread across the central and eastern United States, indicating that HistoWUI-ALL generally maps lower tract-level WUI fractions than the corresponding Chen-WUI time-series layers. The persistence of this regional pattern at both time points is consistent with the national-area comparison in Fig. 6, in which the Chen-WUI time series maps substantially more total WUI area, particularly intermix WUI. Differences are generally less pronounced and less spatially continuous in the western United States. Because the two products use different representations of human settlement and wildland vegetation, as well as different spatial resolutions and mapping procedures, the observed differences probably reflect methodological and input-data effects rather than temporal change. 

The contemporary comparisons of HistoWUI-ALL-2020-compl with the Chen-WUI-2020-baseline and Schug-WUI-2020 layer show a more spatially divergent pattern (Fig. 7g,h). Positive and negative differences occur in close proximity, particularly across the eastern United States, indicating that HistoWUI-ALL maps higher WUI fractions in some tracts and lower fractions in neighboring tracts. Differences are generally smaller or more spatially isolated across much of the western United States. Although these contemporary products produce broadly similar CONUS-wide WUI totals (Fig. 6), their contrasting tract-level patterns demonstrate that agreement at the CONUS level does not necessarily imply agreement in the spatial allocation of WUI. These localized differences likely arise from variation in settlement inputs, vegetation data, spatial resolution, and the operational implementation of WUI criteria among the products. 

Across all data comparisons, the spatial clustering of positive and negative differences indicates that discrepancies among datasets are not random but are strongly structured by regional development characteristics, by differences in data quality and in how each dataset defines and captures the interaction between built environments and surrounding vegetation. 

#### **Statistical distributions of WUI data differences** 

While the spatial patterns reveal important regional deviations, regression analyses can be used to complement such interpretations (Fig. 8). The relatively strong relationship between HistoWUI-ALL-2020-compl and MSWUI-2020 at the tract level can be confirmed, especially for the larger tracts (4<sup>th</sup> quartile, Fig. 8a) but the plot also shows notable, somewhat unexpected differences given the strong correlation between building densities (Fig. 5a), especially for smaller tracts (1<sup>st</sup> and 2<sup>nd</sup> quartiles). 

To better understand these local disagreements, it is important to examine differences in the mapping process for MSWUI-2020 and HistoWUI-US in more detail. First, they are using different neighborhood sizes (500 m and 570 m, respectively). Second, they are based on building data that represent different temporal epochs (ca. 2015 vs. around 2020, respectively)<sup>11,29</sup> . More importantly, the vegetation layers used in local WUI class 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 



definition stem from different NLCD versions. While MSWUI-2020 is based on the Legacy NLCD 2016, HistoWUI-US is based on the annual NLCD product. These three differences between input data and criteria can be seen as main reasons for the differences observed in Fig. 8a. These disagreements in class definitions appear to be a rather local issue, most relevant for small census tracts. The same analysis at the county level as shown in Fig. 9a shows a much stronger relationship between MSWUI-2020 and HistoWUI-US (R<sup>2</sup> = 0.9) indicating that 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

**Fig. 8** WUI products cross-comparison. Scatterplots show pairwise comparisons of WUI fraction estimates at the census tract level. Panels ( **a** ) and ( **b** ) compare HistoWUI-ALL-2020-compl with MSWUI-2020 and HistoWUI-ALL-2020, respectively; Panels ( **c** ) and ( **d** ) compare HistoWUI-ALL with BKWUI estimates for 1990 and 2020, respectively; Panels ( **e** ) and ( **f** ) compare HistoWUI-ALL with the Chen-WUI time-series layers for 1990 and 2020, respectively; Panels ( **g** ) and ( **h** ) compare HistoWUI-ALL-2020-compl with the Chen-WUI-2020-baseline and Schug-WUI-2020 layer, respectively. Each point represents a census tract and is colored by tract area quartile. The dashed red line denotes the 1:1 line, and the solid blue line shows the fitted linear regression. Reported statistics include R<sup>2</sup> , slope, intercept, Pearson’s r, and sample size (n). Data shown are queried as described in the main text, excluding tracts with extreme missingness. The plots also exclude those tracts where both data layers have WUI proportion = 0. 

the WUI class disagreements are very local phenomena and classification agreement becomes much higher across coarser spatial units such as counties. The systematic lower estimates in HistoWUI-ALL-2020 compared to HistoWUI-ALL-2020-compl can be seen for both the tract- and the county-level (Figs. 8b and 9b). 

Comparing HistoWUI-ALL layers with BKWUI (Fig. 8c,d) confirms that regional landscape structure plays a crucial role. Overall, there is a general trend of smaller WUI proportions in BKWUI at the tract level, but there is notable spread in the data, especially for smaller census tracts (1<sup>st</sup> quartile in red). For larger tract sizes (4<sup>th</sup> quartile in darker blue), the WUI proportions appear to be more balanced between HistoWUI-US and BKWUI but still show notable spread and grouping effects near the zero point. At the county level, the HistoWUI-ALL and BKWUI estimates show much stronger and more balanced relationships with less but still existing spread along the 1:1 line (Fig. 9c,d). These observations are consequences of spatial disaggregation effects in our local WUI classification that can result in locally higher (if the block is not WUI-classified) or lower (if the block is classified as WUI) WUI proportions, depending on density and dispersal of the underlying development patterns that are reflected very differently in block units compared to structure-level built-up layers. Given these trends, Figs. 8 and 9 underscore the interpretations made based on the spatial distributions in Fig. 7. 

Comparisons with the Chen-WUI time-series product showed substantially weaker tract-level agreement than those between HistoWUI-ALL and BKWUI and MSWUI-2020. The coefficients of determination were 0.264 for 1990 and 0.307 for 2020 (Fig. 8e,f). In both years, the fitted regressions had positive intercepts and slopes below one, indicating that the Chen-WUI time-series product layers generally assigned higher WUI fractions to tracts with low-to-moderate HistoWUI-ALL fractions. This pattern is consistent with the substantially larger CONUS-wide WUI area reported for the Chen-WUI time-series product and with the predominantly negative HistoWUI-ALL minus Chen-WUI differences across the central and eastern United States in Fig. 7e,f. Agreement increased after aggregation to counties, with R<sup>2</sup> values of 0.505 and 0.554 for 1990 and 2020, respectively (Fig. 9e,f), although the Chen-WUI estimates generally remained higher. 

Comparisons of HistoWUI-ALL-2020-compl with the contemporary Chen-WUI-2020-baseline and SchugWUI products revealed particularly weak tract-level relationships. The corresponding R<sup>2</sup> values were 0.120 for the Chen-WUI-2020-baseline and 0.069 for Schug-WUI (Fig. 8g,h), despite the relatively similar CONUS-wide WUI areas estimated by these products. At the county level, agreement increased to R<sup>2</sup> = 0.532 for the ChenWUI-2020-baseline and R<sup>2</sup> = 0.403 for Schug-WUI (Fig. 9g,h). The positive intercepts and slopes below one indicate that the direction of the differences varied with local WUI fraction: the comparison products often mapped higher fractions where HistoWUI-ALL fractions were low, but lower fractions where HistoWUI-ALL fractions were high. These crossing relationships explain the spatially mixed positive and negative differences observed in Fig. 7g,h and demonstrate that similar national totals can conceal substantial disagreement in the local allocation of the WUI. The stronger county-level relationships further indicate that part of this disagreement occurs at local spatial scales and is reduced through spatial aggregation. 

The user needs to be aware of an additional source of uncertainty in the NLCD relevant for the HistoWUI-US classification. NLCD classes can be ambiguous; for example, distinguishing between grassland/herbaceous, pasture/hay, and cultivated-crop classes often results in misclassifications<sup>30</sup> . This uncertainty is important for HistoWUI-US because grassland/herbaceous is included as wildland vegetation, whereas cultivated crops are 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 



excluded. Misclassification among these classes may therefore affect estimated vegetation coverage and lead to differences in the assigned WUI class. Apparent temporal transitions involving agricultural and grassland classes should consequently be interpreted with caution, as they may partly reflect uncertainty in the input land-cover classifications rather than actual vegetation change. 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

**Fig. 9** WUI products cross-comparison at the county level. Scatterplots show pairwise comparisons of WUI fraction estimates at the county level. Panels ( **a** ) and ( **b** ) compare HistoWUI-ALL-2020-compl with MSWUI-2020 and HistoWUIALL-2020, respectively; Panels ( **c** ) and ( **d** ) compare HistoWUI-ALL with BKWUI estimates for 1990 and 2020, respectively; Panels ( **e** ) and ( **f** ) compare HistoWUI-ALL with the Chen-WUI time-series layers for 1990 and 2020, respectively; Panels ( **g** ) and ( **h** ) compare HistoWUI-ALL-2020-compl with the Chen-WUI-2020-baseline and Schug-WUI2020 layer, respectively. Each point represents a county and is colored by county quartile. The dashed red line denotes the 1:1 line, and the solid blue line shows the fitted linear regression. Reported statistics include R<sup>2</sup> , slope, intercept, Pearson’s r, and sample size (n). Data shown are queried as described in the main text, excluding tracts with extreme missingness. The plots also exclude those units where both data layers have WUI proportion = 0. 

Furthermore, HistoWUI-US includes woody and emergent herbaceous wetland in the wildland vegetation class even though the burnability of the wetland classes can vary from region to region depending on the regional ecosystems and climatic/weather conditions. Such sensitivities have been mentioned in the recent literature, but no clear guidelines have been articulated concerning inclusion or exclusion of wetland classes in the mapping process<sup>11,12,14,16,31</sup> . This issue is especially relevant in states with extensive wetlands, such as Florida, Louisiana, North Carolina, and Minnesota, where wetlands can range from seasonally inundated marshes and forested swamps to shrub- or peat-dominated systems. Depending on these circumstances, wetlands may function as barriers to fire spread under wet conditions, but they may also support surface fire or smoldering combustion when vegetation and organic soils dry during droughts. Wetlands should not be treated as uniformly fire-insulating areas, as their role in fire behavior may vary depending on vegetation type, moisture conditions, seasonality, and local landscape context<sup>32–35</sup> . 

This hints at a general limitation of existing WUI classifications regarding the static definition of WUI classes across different regions despite the fact that the underlying potential exposure to wildfire could vary significantly depending on ecoregion, climate and other environmental factors. Future efforts to produce WUI classifications should focus on such regional variations to further improve the usability and relevance of such data. The HistoWUI-US data product has been created using customizable classification tools. The released Python workflow exposes key classification parameters, including neighborhood radius, and building-density and vegetation thresholds, allowing users to reproduce the published classification or evaluate alternative classifications (see Code Availability). This flexibility is particularly useful for sensitivity analyses and for research examining whether nationally uniform WUI criteria adequately represent building-vegetation interactions across different ecological, climatic, or settlement contexts. 

The reported limitations and shortcomings in this section provide critical guidance on the potential of the data in various applications but also on how to use the data product responsibly. HistoWUI-US is intended for analyses of spatial and temporal patterns in neighborhood-scale building–vegetation interactions. Its interpretation should account for uncertainty inherited from both HISDAC-US<sup>18–20</sup> and NLCD<sup>17</sup> . Lower buildingdata completeness in some rural and low-density areas is particularly consequential because these landscapes commonly contain dispersed development characteristic of intermix WUI. Undercounting structures can therefore shift cells between low-building, intermix, and other classes. Construction-year missingness can additionally affect apparent temporal change. We recommend that users examine the accompanying tract-level uncertainty indicators before interpreting local or regional WUI patterns and conduct sensitivity analyses where conclusions depend strongly on exact WUI boundaries or class assignments. Comparisons presented above also demonstrate that agreement among WUI products varies spatially, and users should therefore consider differences in input data, spatial support, and WUI implementation when comparing HistoWUI-US with alternative products. 

**Data availability** The HistoWUI-US v1.0 collection contains three datasets: 1. Time series of gridded maps of the Wildland-Urban Interface across the conterminous United States (1985-2020) (HistoWUI-US v1.0 Time-Series): https:// doi.org/10.7910/DVN/0UASLU 2. Gridded maps of the Wildland-Urban Interface across the conterminous United States based on complete building records in 2020 (HistoWUI-US v1.0 2020 complete): https://doi.org/10.7910/DVN/ 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

ASCQAZ 3. HistoWUI-US tract-level building data completeness and uncertainty indicators across the conterminous United States (HistoWUI-US v1.0 Input Data Uncertainty): https://doi.org/10.7910/DVN/VBRXFI 

**Code availability** The associated processing codes are located on GitHub: https://github.com/YuyingRenCU/HistoWUI and archived on Zenodo (https://doi.org/10.5281/zenodo.23071396). 

**Acknowledgements** The content is solely the authors’ responsibility and does not necessarily represent the official views of NIH or CUPC. We gratefully acknowledge access to the Zillow Transaction and Assessment Dataset (ZTRAX) through a data use agreement between the University of Colorado Boulder and Zillow Group, Inc. The results and opinions are those of the authors and do not reflect the position of Zillow Group. Support by Zillow Group, Inc., is gratefully acknowledged. We would like to acknowledge ParcelAtlas Features© for their generous provision of parcel boundaries and linked attributes. The results and opinions presented herein are those of the authors and do not necessarily reflect the views or positions of ParcelAtlas Features©. 

**Author contributions** Y.R. and S.L. designed the study, planned the production process, defined the classification scheme and data product structure and developed the validation experiments. Y.R. processed the data and prepared figures. Y.R. wrote the script and prepared the datasets. S.L. and J.B. secured funding. V.I., A.B. and T.D. reviewed, revised and edited the manuscript and dataset readme files and reviewed and tested the data products. All authors reviewed and approved the manuscript. 

**Funding** Funding for this work was provided through the Humans, Disasters, and the Built Environment and the Human Networks and Data Science –Infrastructure programs of the US National Science Foundation (Award Numbers 1924670 and 2121976, respectively) to the University of Colorado Boulder. This research benefited from support provided to the University of Colorado Population Center (CUPC, Project 2P2CHD066613-06) from the Eunice Kennedy Shriver National Institute of Child Health and Human Development. 

**Data availability** The HistoWUI-US v1.0 collection contains three datasets: 1. Time series of gridded maps of the Wildland-Urban Interface across the conterminous United States (1985-2020) (HistoWUI-US v1.0 Time-Series): https:// doi.org/10.7910/DVN/0UASLU 2. Gridded maps of the Wildland-Urban Interface across the conterminous United States based on complete building records in 2020 (HistoWUI-US v1.0 2020 complete): https://doi.org/10.7910/DVN/ ASCQAZ 3. HistoWUI-US tract-level building data completeness and uncertainty indicators across the conterminous United States (HistoWUI-US v1.0 Input Data Uncertainty): https://doi.org/10.7910/DVN/VBRXFI 

##### **Declarations** 

**Competing interests** The authors declare no competing interests. 

## **References** 

1. Allen, C. D. _et al_ . Ecological Restoration of Southwestern Ponderosa Pine Ecosystems: A Broad Perspective. _Ecol. Appl._ **12** , 1418–1433 (2002). 

2. Hagmann, R. K. _et al_ . Evidence for widespread changes in the structure, composition, and fire regimes of western North American forests. _Ecol. Appl._ **31** , e02431 (2021). 

3. Stephens, S. L. _et al_ . The Effects of Forest Fuel-Reduction Treatments in the United States. _BioScience_ **62** , 549–560 (2012). 

4. Stephens, S. L. _et al_ . Drought, Tree Mortality, and Wildfire in Forests Adapted to Frequent Fire. _BioScience_ **68** , 77–88 (2018). 

5. Balch, J. K. _et al_ . Human-started wildfires expand the fire niche across the United States. _Proc. Natl. Acad. Sci._ **114** , 2946–2951 (2017). 

6. Bowman, D. M. J. S. _et al_ . The human dimension of fire regimes on Earth. _J. Biogeogr._ **38** , 2223–2236 (2011). 7. USDA & USDI. Urban Wildland Interface Communities Within the Vicinity of Federal Lands That Are at High Risk From Wildfire. Federal Register https://www.federalregister.gov/documents/2001/01/04/01-52/urban-wildland-interfa ce-communities-within-the-vicinity-of-federal-lands-that-are-at-high-risk-from (2001). 

8. Guo, Y., Wang, J., Ge, Y. & Zhou, C. Global expansion of wildland-urban interface intensifies human exposure to wildfire risk in the 21st century. _Sci. Adv._ **10** , eado9587 (2024). 

9. Bar-Massada, A., Stewart, S. I., Hammer, R. B., Mockrin, M. H. & Radeloff, V. C. Using structure locations as a basis for mapping the wildland urban interface. _J. Environ. Manage._ **128** , 540–547 (2013). 

https://doi.org/10.1038/s41597-026-08983-6 

Article in Press 

10. Berg, A. K., Connor, D. S., Kedron, P. & Frazier, A. E. Remapping California’s wildland urban interface: A propertylevel time-space framework, 2000–2020. _Appl. Geogr._ **167** , 103271 (2024). 

11. Carlson, A. R., Helmers, D. P., Hawbaker, T. J., Mockrin, M. H. & Radeloff, V. C. The wildland–urban interface in the United States based on 125 million building locations. _Ecol. Appl._ **32** , e2597 (2022). 

12. Radeloff, V. C. _et al_ . The Wildland–Urban Interface in the United States. _Ecol. Appl._ **15** , 799–805 (2005). 13. Ren, Y. Refining the Wildland-Urban Interface: Implications for Risk Exposure of the Built Environment for Colorado over 25 Years. (University of Colorado Boulder, 2021). 

14. Radeloff, V. C. _et al_ . Rapid growth of the US wildland-urban interface raises wildfire risk. _Proc. Natl. Acad. Sci._ **115** , 3314–3319 (2018). 

15. Openshaw, S. A million or so correlated coefficients: three experiment on the modifiable areal unit problem. _Stat. Appl. Spat. Sci_ . https://cir.nii.ac.jp/crid/1571135650655620224 (1979). 

16. Schug, F. _et al_ . The global wildland–urban interface. _Nature_ **621** , 94–99 (2023). 

17. United States Geological Survey. Annual National Land Cover Database (NLCD) Collection 1 Products (ver. 1.2, June 2026). U.S. Geological Survey https://doi.org/10.5066/P94UXNTS (2026). 

18. Ahn, Y., Leyk, S., Uhl, J. H. & McShane, C. M. An Integrated Multi-Source Dataset for Measuring Settlement Evolution in the United States from 1810 to 2020. _Sci. Data_ **11** , 275 (2024). 

19. Leyk, S. & Uhl, J. H. HISDAC-US, historical settlement data compilation for the conterminous United States over 200 years. _Sci. Data_ **5** , 180175 (2018). 

20. Uhl, J. H. _et al_ . Fine-grained, spatiotemporal datasets measuring 200 years of land development in the United States. _Earth Syst. Sci. Data_ **13** , 119–153 (2021). 

21. Zillow. Zillow Transaction and Assessment Database (ZTRAX), United States, 1940-2026. Inter-university Consortium for Political and Social Research https://doi.org/10.3886/ICPSR39652.v3 (2026). 

22. Johnston, L. M. & Flannigan, M. D. Mapping Canadian wildland fire interface areas. _Int. J. Wildland Fire_ **27** , 1 (2018). 23. Fleckenstein, R. _et al_ . A framework for integrating spatiotemporal deep learning methods with landsat for annual land cover and impervious surface mapping. _Remote Sens. Environ_ . **338** , (2026). 

24. Ren, Y. _et al_ . Gridded maps of the Wildland-Urban Interface across the conterminous United States based on complete building records in 2020 (HistoWUI-US v1.0 2020 complete). _Harvard Dataverse_ https://doi.org/10.7910/DVN/ ASCQAZ. 

25. Ren, Y. _et al_ . Time series of gridded maps of the Wildland-Urban Interface across the conterminous United States (1985-2020) (HistoWUI-US v1.0 Time-Series). _Harvard Dataverse_ https://doi.org/10.7910/DVN/0UASLU. 

26. Ren, Y. _et al_ . HistoWUI-US tract-level building data completeness and uncertainty indicators across the conterminous United States (HistoWUI-US v1.0 Input Data Uncertainty). _Harvard Dataverse_ https://doi.org/10.7910/DVN/VBRXFI. 

27. Mc Shane, C., Uhl, J. H. & Leyk, S. Gridded land use data for the conterminous United States 1940–2015. _Sci. Data_ **9** , 493 (2022). 

28. Chen, B. _et al_ . Wildfire risk for global wildland–urban interface areas. _Nat. Sustain_ . 1–11 https://doi.org/10.1038/ s41893-024-01291-0 (2024). 

29. microsoft/USBuildingFootprints: Computer generated building footprints for the United States. https://github.com/ microsoft/USBuildingFootprints. 

30. Wickham, J. _et al_ . Thematic accuracy assessment of the National Land Cover Database (NLCD2021) for the conterminous United States. _GIScience Remote Sens._ **63** , 2659490 (2026). 

31. Stewart, S. I., Radeloff, V. C., Hammer, R. B. & Hawbaker, T. J. Defining the Wildland–Urban Interface. https://doi. org/10.1093/jof/105.4.201 (2007). 

32. Garcia, L. C. _et al_ . Record-breaking wildfires in the world’s largest continuous tropical wetland: Integrative fire management is urgently needed for both biodiversity and humans. _J. Environ. Manage._ **293** , 112870 (2021). 

33. Watts, A. C. & Kobziar, L. N. Smoldering Combustion and Ground Fires: Ecological Effects and Multi-Scale Significance. _Fire Ecol._ **9** , 124–132 (2013). 

34. Platt, W. J., Orzell, S. L. & Slocum, M. G. Seasonality of Fire Weather Strongly Influences Fire Regimes in South Florida Savanna-Grassland Landscapes. _PLOS ONE_ **10** , e0116952 (2015). 

35. Kirkman, L. K. Impacts of fire and hydrological regimes on vegetation in depression wetlands of southeastern USA. _Proc. Tall Timbers Fire Ecol. Conf._ **19** , 10–20 (1995). 

**Publisher’s note** Springer Nature remains neutral with regard to jurisdictional claims in published maps and institutional affiliations. 

Article in Press 

https://doi.org/10.1038/s41597-026-08983-6 

## **Authors and Affiliations** 

## **Yuying Ren ]]]**<sup>**1,2**</sup> ● **Stefan Leyk ]]]**<sup>**1,2**</sup> ● **Jennifer K. Balch**<sup>**1,3**</sup> ● **Virginia Iglesias ]]]**<sup>**4,5**</sup> ● **Aleksander Berg ]]]**<sup>**1,2**</sup> ● **Tsimur Davydzenka ]]]**<sup>**1,2**</sup> 

- 1 Department of Geography, University of Colorado Boulder, Boulder, CO, USA 

- 2 Institute of Behavioral Science (IBS), University of Colorado Boulder, Boulder, CO, USA 

- 3 Environmental Data Science Innovation and Impact Lab (ESIIL), University of Colorado Boulder, Boulder, CO, USA 

- 4 Earth Lab, University of Colorado Boulder, Boulder, CO, USA 

- 5 Cooperative Institute for Research in Environmental Sciences (CIRES), University of Colorado Boulder, Boulder, CO, USA 




