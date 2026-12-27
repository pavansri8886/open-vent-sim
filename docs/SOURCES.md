# Sources, citation and credits

Moved unchanged from the original [Open Vent Sim](https://github.com/fedebarra/open-vent-sim) README (v3.12.0).

## How to cite

If you use Open Vent Sim in a course, a thesis, a poster or a paper, please cite the article that describes it:

> Barra FL, Ricci S, Moro E, Travěnec J, Costa A, Carenzo L, Rodella G, Vaschetto R. *Simulator development using natural language: clinician-led innovation through artificial intelligence.* Advances in Simulation. 2026;11(1). [doi:10.1186/s41077-026-00467-2](https://doi.org/10.1186/s41077-026-00467-2)

```bibtex
@article{barra2026openventsim,
  author  = {Barra, Federico Lorenzo and Ricci, Serena and Moro, Edoardo and Trav{\v{e}}nec, Ji{\v{r}}{\'i} and Costa, Alessandro and Carenzo, Luca and Rodella, Giovanna and Vaschetto, Rosanna},
  title   = {Simulator development using natural language: clinician-led innovation through artificial intelligence},
  journal = {Advances in Simulation},
  year    = {2026},
  volume  = {11},
  number  = {1},
  doi     = {10.1186/s41077-026-00467-2}
}
```

On GitHub the same reference is behind the **“Cite this repository”** button (file `CITATION.cff`).

---

### Data and sources

**What RAMIC-I is.** An open research dataset from the ICU of Parc Taulí University Hospital (Sabadell, Spain): 155 adults on invasive ventilation, followed for 8 days each between 2015 and 2019. Their breathing mechanics and their patient–ventilator asynchronies were recorded continuously and summarised every 10 minutes; the raw waveforms are not included. Open Vent Sim uses it for three things: asynchronies come and go in clusters with the transitions measured in those patients, and the *As in RAMIC-I* button gives the asynchronies typical of each mode, and the patient presets are checked against the mechanics measured there.

The dataset is licensed CC BY 4.0, so it can be reused with attribution:

> Santos-Pulpón V, Suñol F, López-Aguilar J, de Haro C, Fernández-Gonzalo S, Gomà G, Diaz Santos E, Huhle R, Wittenstein J, Blanch L, Sarlabous L. *Real-time Agnostic Monitoring for Intensive Care (RAMIC-I)*, version 3.0. CORA Repositori de Dades de Recerca, 2025. [doi:10.34810/data2509](https://doi.org/10.34810/data2509)

The 3.12 features draw on:

- Arnal J-M. *Monitoring Mechanical Ventilation Using Ventilator Waveforms.* Springer, 2018. [doi:10.1007/978-3-319-58655-7](https://doi.org/10.1007/978-3-319-58655-7)
- Lourens MS, van den Berg B, Hoogsteden HC, Bogaard JM. *Detection of flow limitation in mechanically ventilated patients.* Intensive Care Med 2001;27:1312–1320. [doi:10.1007/s001340101010](https://doi.org/10.1007/s001340101010)
- Junhasavasdikul D et al. *Expiratory flow limitation during mechanical ventilation: real-time detection and physiological subtypes.* Crit Care 2024;28:171. [doi:10.1186/s13054-024-04953-9](https://doi.org/10.1186/s13054-024-04953-9)

The 3.11 features also draw on:

- Castells-Tortosa G, Notó M, de Haro C, Sarlabous L, Blanch L. *From physiological signals to decisions: artificial intelligence in mechanical ventilation.* Med Clin 2026;166:107620.
- de Haro C et al. *Patient-ventilator asynchronies during mechanical ventilation: current knowledge and research priorities.* Intensive Care Med Exp 2019;7:43.
- Marchuk Y et al. *Predicting patient-ventilator asynchronies with hidden Markov models.* Sci Rep 2018;8:17614.
- Telias I et al. *Magnitude of synchronous and dyssynchronous inspiratory efforts during mechanical ventilation: a novel method.* Am J Respir Crit Care Med 2023;207:1239–1243.
- Sarlabous L et al. *Development and validation of a sample entropy-based method to identify complex patient-ventilator interactions during mechanical ventilation.* Sci Rep 2020;10:13911.
- Thille AW et al. *Patient-ventilator asynchrony during assisted mechanical ventilation.* Intensive Care Med 2006;32:1515–1522.
- Blanch L et al. *Asynchronies during mechanical ventilation are associated with mortality.* Intensive Care Med 2015;41:633–641.
- Vaporidi K et al. *Clusters of ineffective efforts during mechanical ventilation: impact on outcome.* Intensive Care Med 2017;43:184–191.
- Richman JS, Moorman JR. *Physiological time-series analysis using approximate entropy and sample entropy.* Am J Physiol Heart Circ Physiol 2000;278:H2039–H2049.

### Acknowledgements

Developed at Università del Piemonte Orientale, Novara, Italy. Clinical team: F.L. Barra MD, E. Moro MD, L. Carenzo MD, A. Costa MD, G. Rodella RN, R. Vaschetto MD PhD. Technical facilitators: S. Ricci PhD, J. Travenec MSc. Thanks to all the Anaesthesiology residents who gave feedback.

**Images for slides and articles:** [`docs/press/`](press) holds high-resolution screenshots (2880×1800) in English and Italian, free to use under the project licence.

**Support:** [Issues](https://github.com/fedebarra/open-vent-sim/issues) · federico.barra@med.uniupo.it

**Licence:** MIT. Icons are original drawings made for this project.
