[Models](https://github.com/rajeshrinet/pyross/wiki/FAQ-on-PyRoss#models) | [Inference](https://github.com/rajeshrinet/pyross/wiki/FAQ-on-PyRoss#inference) | [Prediction](https://github.com/rajeshrinet/pyross/wiki/FAQ-on-PyRoss#prediction) | [Control](https://github.com/rajeshrinet/pyross/wiki/FAQ-on-PyRoss#control) | [Installation](https://github.com/rajeshrinet/pyross/wiki/FAQ-on-PyRoss#installation) | [Reading](https://github.com/rajeshrinet/pyross/wiki/FAQ-on-PyRoss#reading) 
# Models

* **What kind of models does PyRoss support?** PyRoss is designed to simulate structured meta-population epidemiological compartment models. The basic variable in this class of models is a metapopulation labeled by its epidemiological state (susceptible, infectious, recovered, etc) and additional attributes like age, gender, geographic location and so on. The additional attributes are what comprise the "structure" of the model. Currently, PyRoss supports the models with susceptible (**S**), infectious (**I)**, exposed (**E**), asymptomatic (**A**), quarantined (**Q**) and recovered (**R**) epidemiological states. Additionally, the infectious class can be subdivided into **k-stages**. The progress of these variables in time are described by chemical master equations and, when compartmental fluctuations are small, by ordinary differential equations. Please see the [models documentation](https://github.com/rajeshrinet/pyross/blob/master/docs/models.pdf) for a complete list of available models. 

* **At what spatial and temporal scales does a compartment model resolve the epidemic?** The metapopulation aggregates individuals on a spatial scale where they can be assumed to be "well-mixed". This well-mixing assumption depends on time-scales. A population at a busy bazaar is well-mixed on the time scale of peak shopping. Populations in schools and workplaces are well-mixed during, respectively, school and work hours. The population of a city is well-mixed over the duration of days. Therefore, the well-mixing assumption is tied in a non-trivial way to the multiplicity of relaxation times in the transmission of infection. Compartment models, therefore, are also implicitly coarse-grained in time.  

* **Can compartment models be applied to model the spatial spread of an epidemic?** Compartment models can describe the spatial spread of an epidemic but the precise form of this description depends on spatial scales
that are required to be resolved. In particular, compartment models can be applied to any localized region where the well-mixed assumption holds. Transmission between these regions can be modeled by transport terms. 

* **Do compartment models include fluctuations?** Compartmental models do include fluctuations if they are formulated as chemical master equations. Fluctuations scaled by the mean typically vary as the inverse square-root of the compartment numbers. Therefore, fluctuations can be neglected near the peak of the epidemic, where numbers in all compartments are typically large. However, at the early and late stages of the epidemic, compartment numbers are small, and fluctuations are important. PyRoss can handle both these limits and has an efficient way of switching between the chemical master equation description (including fluctuations) and the ordinary differential equation description (excluding fluctuations) depending on the size of the fluctuations relative to mean occupation numbers. 

* **What is the simplest compartment model?** The simplest compartment model is the **SIR** model in which the population has no other attributes other than their epidemiological state. 

* **What limitations does the **SIR** model have?** The SIR model considers only three mutually exclusive epidemiological states: susceptibles (**S**), infectious (**I**) and recovered(**R**). This leads to an exponentially distributed residence time in the infectious state. Diseases typically have infectious periods that are distributed more sharply than an exponential distribution. Addition epidemiological states, like exposed (**E**), where the individual has contracted the diseases but is not infectious, or quarantined (**Q**), where the individual has contracted the disease, is infectious, but cannot spread contagion because of confinement, may be necessary for a better resolved description. Despite these limitations, the SIR model and its age-structured variant provide the most parsimonious description of infectious disease and provide a null model against which all others must be compared. 

* **How do you incorporate non-exponentially distributed infection times?** Within the compartment framework, the simplest way to do this is to use stages. These lead to non-exponentially distributed infectious periods. The number of states and their rates can be adjusted to match empirically observed infectious periods. 

# Inference

* **How do you estimate the model parameters from case data?** We use Gaussian progress regression, with kernels that are adapted to the dynamics of each epidemiological model under consideration. This is considerably faster that Markov chain Monte Carlo and provides estimates whose uncertainty is comparable to other contributions from both data and model uncertainties. Our method deals with incomplete information by marginalisation over latent 
and uncertainly observed compartment variables. Posterior estimates of parameters given the data are fed into the epidemiological model to obtain forecasts with Bayesian confidence intervals of morbidity, mortality and the efficacy  of social distancing measures. 


# Prediction

* **How do you quantify uncertainties in model forecasts?** The uncertainties in model forecasts have three sources: the uncertainty in the data to which the model is fit, the resulting uncertainty in the fitted parameters, and the intrinsic stochasticity in the progress of the epidemic. We are developing models that provide Bayesian imputations of the actual number of cases from the observed number of cases. These are then used to provide Bayesian estimates of the parameter uncertainties for a given model. The final uncertainty in the forecast combines both these sources of uncertainty and the intrinsic stochasticity of the progress of the epidemic. 

* **How do you quantify uncertainties due to demographic fluctuations?** This is relatively straightforward: we sample trajectories from the chemical master equation and obtain their mean and variance. We take the variance about the mean as a measure of uncertainty. 

* **How do you deal with latent variables?** We use model-adapted Gaussian processes to estimate latent variables from observations. 

# Control

* **How do you implement social distancing in compartment models?** Social distancing measures are implemented by altering social contact matrices. These are partitioned in contributions from the home, the workplaces, schools, and all other spheres of social contact. The closure of schools corresponds to setting the school social contact matrices to zero etc. Incomplete closures are implemented by reducing the contacts by a fraction between zero (complete closure) and one (absence of closure). The duration of the social distancing measures is reflected in the duration over which the matrices are altered from their default values. 

* **Can leaky social distancing be implemented in compartment models?** Yes. Public compliance with social distancing directives can be both delayed and incomplete. This "leaky" social distancing (we thank Professor Ashutosh Sharma for this terminology) can be implemented by suitably altering the control functions that alter each contribution to the social contact matrices. 

* **Why are the social contact matrices not symmetric?** The social contact matrix `C_{ij}` denotes the average number of contacts made per day by an individual in class `i` with an individual in class `j`. Clearly, the total number of contacts between group `i` to group `j` must equal the total number of contacts from group `j` to group `i`, and thus, `N_iC_{ij} = N_jC_{ji}`.  


# Installation 

* **What operating system is needed to install and run PyRoss?** PyRoss runs on all operating systems once all [requirements](https://github.com/rajeshrinet/pyross#installation) are installed. For Microsoft Windows, additional work may be required as described in [#14](https://github.com/rajeshrinet/pyross/issues/14).

# Reading

* **What reading material do you recommend for mathematical modeling of infectious diseases?** Mathematical epidemiology is a subject that traces its antecedents to the 18th century, at least to Bernoulli's study of the effects of inoculation on smallpox. [Bernoulli's work](https://www.nature.com/articles/35046270?) is prescient and a delight to read. Equally delightful, and full of drama (and poetry!), are the works of Sir Ronald Ross, after whom this library is named. Ross toiled in the tropical heat of Calcutta to find that the anopheles mosquito was the vector of malaria. [The Calcutta Chromosome](https://en.wikipedia.org/wiki/The_Calcutta_Chromosome) is a science-fiction novel centered around Ross's discovery. Standard texts in mathematical epidemiology are Bailey (1975), Anderson and May (1991), Diekmann and Heesterbeek (2000), and Keeling and Rohani (2008). 