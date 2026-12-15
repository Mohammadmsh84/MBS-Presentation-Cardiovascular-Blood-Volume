# Cardiovascular Blood-Volume Modeling Presentation

## Presentation scope

This 14-slide deck explains the coursework implementation of the blood-volume submodel from Chalumuri et al. in LTspice. The slide gallery preserves the equations, circuit, stimulus profiles, and output traces in presentation order.

| Slides | Content |
|---|---|
| 1–4 | Study context, role of the blood-volume block, and fluid exchange between intravascular and interstitial compartments. |
| 5–7 | Differential and algebraic equations, parameter selection, initial volume of 2.338 L, and behavioral-source implementation with 1 F integrators. |
| 8–11 | Piecewise-linear hemorrhage and infusion inputs and their signed reference-state responses. |
| 12–14 | Fluid-shift signal, aggregate blood-volume response, and assessment of the simplified model. |

The volume derivative adds the infusion input and subtracts the hemorrhage and modeled intercompartmental exchange. The run first applies a hemorrhage pulse, then a later infusion pulse. The deck shows the response of the single selected submodel. The companion LTspice project contains the executable schematic and saved RAW traces.

**Reference.** Chalumuri et al., “A Lumped-Parameter Model of the Cardiovascular System Response for Evaluating Automated Fluid Resuscitation Systems,” IEEE Access, 2024. [DOI](https://doi.org/10.1109/ACCESS.2024.3395008)

## Files

- [blood-volume-presentation.pptx](blood-volume-presentation.pptx) · Original 14-slide deck with personal identifier removed from cover
- [blood-volume-presentation.pdf](blood-volume-presentation.pdf) · Slide deck PDF

## Output gallery

**Presentation, slide 1**

![Presentation, slide 1](slide-01.jpg)

**Presentation, slide 2**

![Presentation, slide 2](slide-02.jpg)

**Presentation, slide 3**

![Presentation, slide 3](slide-03.jpg)

**Presentation, slide 4**

![Presentation, slide 4](slide-04.jpg)

**Presentation, slide 5**

![Presentation, slide 5](slide-05.jpg)

**Presentation, slide 6**

![Presentation, slide 6](slide-06.jpg)

**Presentation, slide 7**

![Presentation, slide 7](slide-07.jpg)

**Presentation, slide 8**

![Presentation, slide 8](slide-08.jpg)

**Presentation, slide 9**

![Presentation, slide 9](slide-09.jpg)

**Presentation, slide 10**

![Presentation, slide 10](slide-10.jpg)

**Presentation, slide 11**

![Presentation, slide 11](slide-11.jpg)

**Presentation, slide 12**

![Presentation, slide 12](slide-12.jpg)

**Presentation, slide 13**

![Presentation, slide 13](slide-13.jpg)

**Presentation, slide 14**

![Presentation, slide 14](slide-14.jpg)
