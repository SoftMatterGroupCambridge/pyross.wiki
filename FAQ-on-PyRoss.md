# Models

* **What kind of models does PyRoss support** ?  PyRoss is designed to simulate structured meta-population epidemiological compartment models. The basic variable in this class of models is a metapopulation labelled by its epidemiological state (susceptible, infectious, recovered, etc) and additional attributes like age, gender, geographic location and so on. The additional attributes are what comprise the "structure" of the model. Currently PyRoss supports the models with susceptible (**S**), infectious (**I)**, exposed (**E**), asymptomatic (**A**), quarantined (**Q**) and recovered (**R**) epidemiological states. Additionally, the infectious class can be subdivided into  k **stages**. The progress of these variables in time are described by chemical master equations and, when compartmental fluctuations are small, by ordinary differential equations. Please see the [models documentation](https://github.com/rajeshrinet/pyross/blob/master/docs/models.pdf) for a complete list of available models. 

* **At what spatial and temporal scales does a compartment model resolve the epidemic** ? The metapopulation aggregates individuals on a spatial scale where they can  be assumed to be "well-mixed". This well-mixing assumption depends on time-scales. A population at a busy bazaar is well-mixed on the time scale of peak shopping. Populations in schools and workplaces are well-mixed during, respectively, school and work hours. The population of a city is well-mixed over the duration of days. Therefore, the well-mixing assumption is tied in a non-trivial way to the multiplicity of relaxation times in the transmission of infection. Compartment models, therefore, are also implicitly coarse-grained in time.  

* **Can compartment models be applied to model the spatial spread of an epidemic** ? Compartment models can describe the spatial spread of an epidemic but the precise form of this description depends on spatial scales
which are required to be resolved. In particular, compartment models can be applied to any localised region 
where the well-mixed assumption holds. Transmission between these regions can be modeled by transport terms. 

* **Do compartment models include fluctuations** ? Compartmental models do include fluctuations, if they are formulated as chemical master equations. Fluctuations scaled by the mean typically vary as the inverse square-root of the compartment numbers. Therefore, fluctuations can be neglected near the peak of the epidemic, where numbers in all compartments are typically large. However, at the early and late stages of the epidemic, compartment numbers are small, and fluctuations are important. PyRoss can handle both these limits and has an efficient way of switching between the chemical master equation description (including fluctuations) and the ordinary differential equation description (excluding fluctuations) depending on the size of the fluctuations relative to mean occupation numbers. 

* **What is the simplest compartment model** ? The simplest compartment model is the **SIR** model in which the population has no other attributes other than their epidemiological state. 

* **What limitations does the **SIR** model have** ? The SIR model considers only three mutually exclusive epidemiological states: susceptibles (**S**), infectious (**I**) and recovered(**R**). This leads to an exponentially distributed residence time in the infectious state. Diseases typically have infectious periods that are distributed more sharply than a exponential distribution. Addition epidemiological states, like exposed (**E**), where the individual has contracted the diseases but is not infectious, or quarantined (**Q**), where the individual has contracted the disease, is infectious, but cannot spread contagion because of confinement, may be necessary for a better resolved description. Despite these limitations, the SIR model and its age-structured variant provide the most parsimonious description of an infectious disease and provide a null model against which all others must be compared. 

* **How do you incorporate non-exponentially distributed infection times** ? Within the compartment framework, the simplest way to do this is to use stages. These lead to non-exponentially distributed infectious periods. The number of states and their rates can be adjusted to match empirically observed infectious periods. 

# Inference

* How do you estimate the model parameters from case data ? 

# Prediction

* How do you quantify uncertainties in model forecasts ? 

* How do you quantify uncertainties due to demographic fluctuations ? 

* How do you deal with latent variables ? 

# Control

* How do you implement social distancing in compartment models ? 

* Can leaky social distancing be implemented in compartment models ? 

# Installation 

* **What operating  system is needed to install and run PyRoss** ? PyRoss runs on all operating systems once all [requirements](https://github.com/rajeshrinet/pyross#installation) are installed. For Microsoft Windows, additional work may be required as described in [#14](https://github.com/rajeshrinet/pyross/issues/14).