## Message from the authors

This FAQ collects in one place the numerous queries we, the authors (Rajesh Singh and R. Adhikari), have received about our study  **Age-structured impact of social distancing on the COVID-19 epidemic in India**. 

The pre-print was submitted to the Arxiv ([arXiv:2003.12055](https://arxiv.org/abs/2003.12055)) and uploaded to [ResearchGate](https://www.researchgate.net/publication/340209224_Age-structured_impact_of_social_distancing_on_the_COVID-19_epidemic_in_India_Updates_at_httpsgithubcomrajeshrinetpyross) on 26th March 2020, two days after the [Prime Minister of India declared a nationwide lock down](https://www.youtube.com/watch?v=in6ixbi6LO8) of the world's largest democracy. 

The study is now amongst the **top five most read COVID-19 papers on** [Research Gate](https://www.researchgate.net/community/COVID-19) and  has **received wide coverage in the media** (partial list of [news items](https://github.com/rajeshrinet/pyross#news)). 

Given the number of queries we receive and our commitment to further mathematical modelling of the ongoing pandemic, we apologise that we are no longer able to answer email inquiries individually. This FAQ collects questions that have been asked often and provides answers to them. We hope you will find an answer to your query here. Thank you for your interest!

## Reuse

* *Can the figures from the paper and/or extracts from it be used in an article I am writing* ? The paper is released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license and you are free to use it in a manner that is compliant with the license. Practically, this means citing us appropriately. Please use the results of our paper in a responsible manner and, if you edit the figures, please clearly mention that they have been edited. 

## Main findings
* *Can you briefly explain the important findings from this study?* Our main findings are the importance of including age-structure and social-contact structure in modeling the covid19 epidemic in India. The first is necessary because both mortality and morbidity are strongly age-dependent. The second is necessary because transmission depends on the pattern of social contacts between age groups. Our study is the first (and to the best of our knowledge the only one yet) to include these essential aspects. With the most conservative model possible, we predicted on the second day of the lockdown, that 21 days of lockdown would be insufficient. The Prime Minister's announcement of extending the lockdown vindicates our analysis. 

* *What role does mathematical modeling play in fighting the spread of COVID-19*? Broadly speaking, mathematical modeling of the spread of infectious diseases helps us understand, both qualitatively and quantitatively, how the infection will spread through a population. A mathematical model abstracts the immense complexity of this process into equations. A mathematical model can aid in qualitative understanding and quantitative predictions on the spread of the COVID-19. The model predictions should be seen as a warning. But to inform policy, other perspectives, such as economic, medical, social and ethical ones need to be considered in our fight against the spread of COVID-19.

* *Can your model for COVID-19 in India be implemented for my country?* Yes, our model can be run for any demographics for which age distributions and contact matrices are available. Please visit the [repository](https://github.com/rajeshrinet/pyross) to have access to code and data. Please post any issues you might have on the [tracker](https://github.com/rajeshrinet/pyross/issues) in the repository. This will be of help to others with similar queries and free up our time to attend to newer queries.

 * *You concluded your paper with "Our principal conclusion is that the three-week lockdown will be insufficient." In this context, what are your primary observations?* Our paper constructs the best possible scenario, that the lockdown is instantaneous and complete, and finds that a 21-day lockdown will be insufficient. The Prime Minister's announcement of lockdown extensions vindicates our prediction. In reality, the lockdown has been leaky and thus a more sustained lockdown is needed than earlier thought. Since the epidemic is progressing at different rates in different parts of India, the lockdowns or, at least, social distancing measures have to be adapted to local conditions and applied at the district level after assessing local conditions. There are only two possible exit strategies at the present: sustained social distancing till herd immunity is reached or vaccine is found. The time horizon for either of these options is not less than a year. Mathematical models will become more important, as we have better case data and more testing is conducted, in using evidence-based reasoning to manage the exit strategy from this epidemic.


## Exit strategies
* *What are the possible exit strategies for India?* There are only two possible exit strategies at the present: sustained social distancing till herd immunity is reached or vaccine is found. The time horizon for either of these options is not less than a year. Mathematical models will become more important, as we have better case data and more testing is conducted, in using evidence-based reasoning to manage the exit strategy from this epidemic.

* *In your paper you choose 10 cases as manageable to stop the lockdown. Can you explain the rationale behind choosing that number?* As explained in the previous answers, social distancing is not a long term solution. It is a way to delay morbidity, mortality, and load on the healthcare system, while a vaccine is found or herd immunity is achieved. We choose the number 10 in our model to allow for the possibility of relaxing the lockdown as a manageable number of cases.

* *Can you model help inform policy?* Mathematical modeling is being used internationally to inform policy. Our model indicated on the second day of the lockdown that 21 days would be insufficient, which is now confirmed. In that sense, our model has already informed policy. 

## Reportage
* *There have been several media reports covering your study and explaining the lockdown extension, but without mentioning the limitations of the model. What is your comment on that?* Journalists who have communicated with us individually have clearly understood that we are providing bounds - that is, best-case scenarios. We cannot comment on reporting in which we were not consulted. 

## Technical details
* *I wonder if you are considering the incubation period of the virus?* In our paper on arXiv ([arXiv:2003.12055](https://arxiv.org/abs/2003.12055)), we used what is called the SIR model. Here **S** is the number of susceptible, **I**, the number of infectious, and **R**, the number of recovered or deceased individuals. This model does not include incubation. We have now also used SEIR (which does include the effect of incubation using the exposed class **E**) and we indeed see that the number of infectives grows beyond the lockdown.  A generalization of Figure 4 of our cases for these two models is now available as a gif in our [README](https://github.com/rajeshrinet/pyross/).

* *Why does the number of infected cases decreases instantly in SIR but not in SEIR?* In our paper, the best possible scenarios are considered where the lockdown is instantaneous and complete. In the SIR model, it implies that the basic reproductive ratio is now less than 1 and the number of cases starts decreasing instantly. 
SEIR has an additional exposed class E. For some infections, including COVID-19, there is an incubation period during which individuals have been infected but are not yet infectious. SEIR accounts for this. In SEIR, the cases literally have to go from these stages S->E->I->R. Since E->I have a typical N_E-day scale, the infection case will increase in this window. For SIR, there is no such intermediate stage, and thus, the cases start to decline immediately.








