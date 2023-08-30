# Fuzzy Moderated Moderated-Mediation Analysis

[![Conference](https://img.shields.io/badge/IFSA%202023-Daegu,%20Korea-5B3E96)](#talk)
[![Award](https://img.shields.io/badge/Best%20Presentation%20Award-F2A900)](#award)
[![Journal paper](https://img.shields.io/badge/Journal%20paper-IJFS%202026-0072B2)](https://doi.org/10.1007/s40815-025-02145-3)
[![Code](https://img.shields.io/badge/Code-Fuzzy--FMMA-24292F?logo=github)](https://github.com/kongshin/Fuzzy-FMMA)

Slides and proceeding paper of our talk at **IFSA 2023**, which received the **Best Presentation Award**.

**Fuzzy Moderated Moderated-Mediation Analysis and Its Neural Network-based Application**<br>
Beom Seok Kim, Kyung Jin Shin, Jin Hee Yoon

**[Slides](slides.pdf)** · **[Paper](paper.pdf)** · **[Award](award.pdf)**

[![Four slides of the talk: title, model, conditional indirect effects, neural network results](assets/slides_preview.png)](slides.pdf)

## Summary

Mediation and moderation models explain how and when one variable affects another. Weather readings or verbal ratings are vague, yet these models treat them as exact numbers. We write such values as triangular fuzzy numbers and extend the analysis to models with two moderators, including fuzzy versions of the *t*-test, the *F*-test and *R*².

The example uses daily data from solar panels in Antwerp, 2016 to 2019. Temperature affects the power output directly and through humidity, and sky cover and wind moderate the path from temperature to humidity.

## Results

| | Crisp analysis (CMMA) | Fuzzy analysis (FMMA) |
|---|---|---|
| Effect of sky cover on humidity, *a*₂ | −0.0035 (*p* = 0.793) | **0.0116** (*p* = 0.306) |
| Direct effect of temperature on power, *c*′ | 0.4950 | **0.5348** |
| *R*² | 0.662 | 0.645 |

The sign of *a*₂ changes, so more clouds go with higher humidity, as one would expect. The indirect effect of temperature also depends less on sky cover and wind in the fuzzy analysis:

![Conditional indirect effect of temperature on power at three levels of sky cover](assets/conditional_effects.png)

The same coefficients can be learned by a small neural network. After 1,000 epochs, Momentum and Adam reach the values of the closed-form solution (FLSE):

| | FLSE | SGD | Momentum | Adagrad | Adam |
|---|---|---|---|---|---|
| Fuzzy *R*² | 0.645 | 0.512 | 0.645 | 0.342 | 0.645 |
| FMSE | 0.062 | 0.085 | 0.062 | 0.115 | 0.062 |

## Talk

The 20th World Congress of the International Fuzzy Systems Association (IFSA 2023), August 20–23, 2023, EXCO, Daegu, Korea. Presented on August 21.

## Award

<img src="assets/award.png" alt="Best Presentation Award certificate of IFSA 2023" width="560">

## Related

- **Journal paper:** K. J. Shin, B. S. Kim, Z. W. Geem, G. H. Lee, S. W. Baik, J. H. Yoon, [Fuzzy Multiple Moderation and Moderated-Mediation Analysis Based on L1 and L2 Metrics with Evolutionary Algorithms and Neural-Networks](https://doi.org/10.1007/s40815-025-02145-3), *International Journal of Fuzzy Systems* 28(8), 3403–3429, 2026. Please cite this version.
- **Code:** [Fuzzy-FMMA](https://github.com/kongshin/Fuzzy-FMMA)
- **Earlier talk:** [KIIS-2023](https://github.com/kongshin/KIIS-2023)

---

*Original work: August 2023. Repository cleaned up in January 2027.*
