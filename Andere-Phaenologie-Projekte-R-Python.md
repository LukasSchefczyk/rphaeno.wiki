# R

### phenor 
https://github.com/bluegreen-labs/phenor

The phenor R package is a phenology modelling framework in R. The framework leverages measurements of vegetation phenology from four common phenology observation datasets combined with (global) retrospective and projected climate data (see below).

The package curently focusses on North America and Europe and relies heavily on Daymet and E-OBS climate data for underlying climate driver data in model optimization. The package supports global gridded CMIP5 forecasts for RCP4.5 and RCP8.5 climate change scenarios using the NASA Earth Exchange global downscaled daily projections.

### chillR:  Statistical Methods for Phenology Analysis in Temperate Fruit Trees
https://cran.r-project.org/web/packages/chillR/index.html
https://github.com/cran/chillR


The phenology of plants (i.e. the timing of their annual life phases) depends on climatic cues. For temperate trees and many other plants, spring phases, such as leaf emergence and flowering, have been found to result from the effects of both cool (chilling) conditions and heat. Fruit tree scientists (pomologists) have developed some metrics to quantify chilling and heat (e.g. see Luedeling (2012) <doi:10.1016/j.scienta.2012.07.011>). 'chillR' contains functions for processing temperature records into chilling (Chilling Hours, Utah Chill Units and Chill Portions) and heat units (Growing Degree Hours). Regarding chilling metrics, Chill Portions are often considered the most promising, but they are difficult to calculate. This package makes it easy. 'chillR' also contains procedures for conducting a PLS analysis relating phenological dates (e.g. bloom dates) to either mean temperatures or mean chill and heat accumulation rates, based on long-term weather and phenology records (Luedeling and Gassner (2012) <doi:10.1016/j.agrformet.2011.10.020>). As of version 0.65, it also includes functions for generating weather scenarios with a weather generator, for conducting climate change analyses for temperature-based climatic metrics and for plotting results from such analyses. Since version 0.70, 'chillR' contains a function for interpolating hourly temperature records.



### npphen: Vegetation Phenological Cycle and Anomaly Detection using Remote Sensing Data
https://cran.r-project.org/web/packages/npphen/index.html

Calculates phenological cycle and anomalies using a non-parametric approach applied to time series of vegetation indices derived from remote sensing data or field measurements. The package implements basic and high-level functions for manipulating vector data (numerical series) and raster data (satellite derived products). Processing of very large raster files is supported. For more information, please check the following paper: Estay, S., Chávez, R.O. (2018) <doi:10.1101/301143>.
 

### phenesse: Estimate Phenological Metrics using Presence-Only Data
https://cran.r-project.org/web/packages/phenesse/index.html

Generates Weibull-parameterized estimates of phenology for any percentile of a distribution using the framework established in Cooke (1979) <doi:10.1093/biomet/66.2.367>. Extensive testing against other estimators suggest the weib_percentile() function is especially useful in generating more accurate and less biased estimates of onset and offset (Belitz et al. 2020 <doi.org:10.1111/2041-210X.13448>. Non-parametric bootstrapping can be used to generate confidence intervals around those estimates, although this is computationally expensive. Additionally, this package offers an easy way to perform non-parametric bootstrapping to generate confidence intervals for quantile estimates, mean estimates, or any statistical function of interest.

### phenex: Auxiliary Functions for Phenological Data Analysis
https://cran.r-project.org/web/packages/phenex/index.html

Provides some easy-to-use functions for spatial analyses of (plant-) phenological data sets and satellite observations of vegetation.


### rnpn: Interface to the National 'Phenology' Network 'API'
https://cran.r-project.org/web/packages/rnpn/index.html

Programmatic interface to the Web Service methods provided by the National 'Phenology' Network (<https://usanpn.org/>), which includes data on various life history events that occur at specific times.



### springpheno: Spring Phenological Indices
https://cran.r-project.org/web/packages/springpheno/index.html

Computes the extended spring indices (SI-x) and false spring exposure indices (FSEI). The SI-x indices are standard indices used for analysis in spring phenology studies. In addition, the FSEI is also from research on the climatology of false springs and adjusted to include an early and late false spring exposure index. The indices include the first leaf index, first bloom index, and false spring exposure indices, along with all calculations for all functions needed to calculate each index. The main function returns all indices, but each function can also be run separately. Allstadt et al. (2015) <doi:10.1088/1748-9326/10/10/104008> Ault et al. (2015) <doi:10.1016/j.cageo.2015.06.015> Peterson and Abatzoglou (2014) <doi:10.1002/2014GL059266> Schwarz et al. (2006) <doi:10.1111/j.1365-2486.2005.01097.x> Schwarz et al. (2013) <doi:10.1002/joc.3625>.



# Python 

### phenodata : phenology data acquisition for humans
https://github.com/earthobservations/phenodata

phenodata is a data acquisition and manipulation toolkit for open access phenology data. It is written in Python.

Currently, it implements data wrappers for acquiring phenology observation data published on the DWD Climate Data Center (CDC) FTP server operated by »Deutscher Wetterdienst« (DWD).

Under the hood, it uses the fine Pandas data analysis library for data mangling, amongst others.



