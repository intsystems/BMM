# Bayesian multimodeling

[Talks](talks.md)

[Projects](projects.md), [schedule](schedule.md)

[Scores](https://disk.360.yandex.ru/i/e8kaVy6otYOKtw)

[Zoom link](https://m1p.org/go_zoom)

[TG Link](https://t.me/+Qj45JboSkM9jODdi)


[Form. Deadline: 9.11., 21.00](https://docs.google.com/forms/d/e/1FAIpQLSckwhIHOeTuhfCx5xmKcqSPm9_--iks7lgic9L7-ECJFr45nw/viewform?usp=dialog)

## Fall 2026

(tentative plan)

|Date|Topic|
| --- | --- |
| 8.09 | [Intro](slides/slides_0_intro.pdf) | 
| 15.09 | [Bayesian inference](slides/slides_1_inference.pdf) | 
| 22.09 | [Evidence](slides/slides_2_evidence.pdf)  | 
| 29.09 | Technical meeting 1: project discussion | 
| 7.10 | [Complexity](slides/slides_3_mdl.pdf) | 
| 13.10 | [Var. inference](slides/slides_4_var1.pdf) | 
| 21.10 | Technical meeting 2: proof of concept discussion   | 
| 28.10 |  -  | 
| 4.11 | [Var. inference 2 + Diffusion](slides/slides_5_var2.pdf)  | 
| 11.11 | -  | 
| 18.11 | [Graphical models](slides/slides_6_gendisc.pdf)  | 
| 25.11 |  Technical meeting 3: overview  | 
| 2.12 | Student talks  | 
| 9.12 | Technical meeting 4: final meeting, final scores | 



## Spring 2026

(tentative plan)

Gaussian processes and SSM , symbolic expressions, Hyperparameter optimization (SMBO, Gradients), Structure selection, meta-optimization, multi-task, inductive bias, ensembles, latent space 

# Results
## Talks and blog-posts
- Alexey Ponamarev: [Inconsistency of Bayesian Inference for Misspecified Linear Models, and a Proposal for Repairing It](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/BMM_26_Ponamarev_SafeBayes.pdf), [blog post](https://habr.com/ru/sandbox/320446/)
- Lina Gorbunova: [Weak Informativity and the Information in One Prior Relative to Another](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week_3_prior/BMM_unweak_presentation.pdf)
- Alexandr Udeneev: [Evolutionary MCMC Sampling and Optimization in Discrete Spaces](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week_2_evolutionary_mcmc/evolutionary_mcmc_presentation.pdf), [blog post](https://intsystems.github.io/materials/blog/evolutionary-mcmc/)
- Maksim Ivanov: [Is Gibbs Sampling Faster than Hamiltonian Monte Carlo on GLMs?](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week3_cggibbs/bmm_paper_review_1.pdf), [blog post](https://intsystems.github.io/materials/blog/gibbs-makes-a-comeback/)
- Alexey Kravatskiy: [From Entropy to Epiplexity: Rethinking Information for Computationally Bounded Intelligence](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week4_epiplexity/epiplexity_talk.pdf), [blog post](https://intsystems.github.io/materials/blog/epiplexity/)
- Vladimir Kurdyukov: [Getting Free Bits Back from Rotational Symmetries in LLMs](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/BMM_26_Kurdyukov_Free_Bits.pdf), [blog post](https://habr.com/ru/articles/1121350/)
- Pavel Alyabushev: [The Description Length of Deep Learning Models](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week%206/blier_ollivier_talk.pdf), [blog post](https://habr.com/ru/articles/1125228/)
- George Chirkov: [Functional Variational Bayesian Neural Networks](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week_5_fbnn/fbnn.pdf), [blog post](https://intsystems.github.io/materials/blog/functional-bayesian-neural-networks/)
- Sergey Dementiev: [Variational Learning of Fractional Posteriors](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/BMM_26_Dementiev_Fractional_Posteriors.pdf), [blog post](https://intsystems.github.io/materials/blog/fractional-posteriors/)
- Mark Ikonnikov: [Sample-efficient Evidence Estimation of Score-based Priors for Model Selection](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/DiME_lecture_EN.pdf), [blog post](https://intsystems.github.io/materials/blog/description-length/)
- Daniil Kazachkov: [Flow Matching and Something Around](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/BMM26_Kazachkov_Flow_matching.pdf), [blog post](https://intsystems.github.io/materials/blog/reinmax/)
- Lina Gorbunova: [Gradient Estimation with Discrete Stein Operators](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week%207/RODEO_presentation.pdf), [blog post](https://intsystems.github.io/materials/blog/rodeo/)
- Maksim Ivanov: [On the Unlikelihood of D-Separation](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week_10/On%20the%20Unlikelihood%20of%20D-Separation/main.pdf)
- George Chirkov: [Scalable Energy-Based Models via Adversarial Training: Unifying Discrimination and Generation](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/week_10_dat/dat.pdf)
- Danila Chernousov: [Transformers Can Do Bayesian Inference](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/BMM26_Chernousov_PFN.pdf), [blog post](https://intsystems.github.io/materials/blog/transformers-bayesian-inference/)
- Alexey Kravatskiy: [Phase Transitions in Bayesian Learning](https://github.com/intsystems/BMM/blob/main-26-27/student_talks/sem_1/statistical-physics.pdf)

## Libraries
* [remix](https://github.com/intsystems/remix): a PyTorch library for Monte Carlo gradient estimation with finite mixture distributions.
* [dl-complexity](https://github.com/intsystems/dl-complexity): a PyTorch library and experimental toolkit for comparing measures of deep learning model complexity.
* [episynth](https://github.com/intsystems/episynth): Epiplexity and transfer in synthetic time-series pretraining.
