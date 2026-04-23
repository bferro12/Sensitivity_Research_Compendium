# Predicting crAssphage Concentrations in Wastewater Using a Process-Based Model

*Brandon Ferro*

This repository contains the code to perform the prediction of crAssphage concentrations in wastewater using a process-based model that was previously defined by a separate wastewater surveillance group at Notre Dame. Please see the references below if you wish to review the source of the model.

Chen, W., Bibby, K., 2023a. A Model-Based Framework to Assess the Feasibility of Monitoring Zika Virus with Wastewater-Based Epidemiology. ACS EST Water 3, 1071–1081. https://doi.org/10.1021/acsestwater.2c00555
Chen, W., Bibby, K., 2023b. Making waves: Establishing a modeling framework to evaluate novel targets for wastewater-based surveillance. Water Research 245, 120573. https://doi.org/10.1016/j.watres.2023.120573
Chen, W., Bibby, K., 2022. Model-Based Theoretical Evaluation of the Feasibility of Using Wastewater-Based Epidemiology to Monitor Monkeypox. Environ. Sci. Technol. Lett. 9, 772–778. https://doi.org/10.1021/acs.estlett.2c00496
Crank, K., Chen, W., Bivins, A., Lowry, S., Bibby, K., 2022. Contribution of SARS-CoV-2 RNA shedding routes to RNA loads in wastewater. Science of The Total Environment 806, 150376. https://doi.org/10.1016/j.scitotenv.2021.150376

Please take a look at my thesis for further description of this project.

Ferro, B. (2024). Predicting Crassphage Concentrations in Wastewater Throughout New York State Using a Process-Based Model PRESENTATIONS (Order No. 31897746). Available from ProQuest Dissertations & Theses Global. (3214116473).

URL: https://www.proquest.com/docview/3214116473?pq- origsite=gscholar&fromopenview=true&sourcetype=Dissertations%20&%20Theses

### Overview of the repository

##### Code:

The code used to perform this analysis can be found in the files `crAssphage_prediction.Rmd`, `crass_model_performance.ipynb`, and `sars_prediction_sensivity.ipynb`. They should be run in the order listed in the previous sentence.
* The first, `crAssphage_prediction.Rmd`, can be performed in your preferred R GUI, but was designed in R Studio. The code will predict crAssphage concentrations in wastewater per sewershed and perform some model performance evaluation.
* The second, `crass_model_performance.ipynb`, was created using Jupyter and should be run using this GUI. However, if your preferred coding language is R, much of the code (not all) is in R, and all other Python code is relatively easy to translate to R for replication in R or R Studio. This notebook further evaluates the performance of the model predicting crAssphage concentrations.
* The third, `sars_prediction_sensitivity`, was also created using Jupyter, and the same comments on running and translating the code apply here as well. This notebook predicts concentrations of SARS-CoV-2 in wastewater and evaluates the sensitivity of Wastewater-Based Epidemiology to monitor SARS-CoV-2 at each sewershed.

*NOTE*: The conda environment used to perform the second and third files can be found in `sensitivity_conda_environment.yml`.

##### Model Outputs:

Within the code, a few files were saved for future use or general data checks. Please see this folder for the downloaded (some were downloaded using a coding function, others manually) tables and figures associated with the prediction of concentrations of crAssphage and SARS-CoV-2, respectively.

##### Raw Data:

Please see this folder for all of the raw data and shapefiles used in this assessment. General descriptors (i.e., NYSWSN data, Sewershed metadata) are given within the code. Many of the files are self-explanatory or are described in annotated code; however, please note that `media-2_data_only.csv` is the file containing crAssphage fecal shedding concentrations described in a previous study (see reference below).

Arts, P.J., Kelly, J.D., Midgley, C.M., Anglin, K., Lu, S., Abedi, G.R., Andino, R., Bakker, K.M., Banman, B., Boehm, A.B., Briggs-Hagen, M., Brouwer, A.F., Davidson, M.C., Eisenberg, M.C., Garcia-Knight, M., Knight, S., Peluso, M.J., Pineda-Ramirez, J., Sanchez, R.D., Saydah, S., Tassetto, M., Martin, J.N., Wigginton, K.R., 2023. Longitudinal and Quantitative Fecal Shedding Dynamics of SARS-CoV-2, Pepper Mild Mottle Virus and CrAssphage (preprint). Infectious Diseases (except HIV/AIDS). https://doi.org/10.1101/2023.02.02.23285391
