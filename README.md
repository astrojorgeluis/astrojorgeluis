# Jorge Luis Guzmán Lazo

**Astrophysics student at Universidad de Santiago de Chile (USACH)**<br>
Protoplanetary disks · ALMA imaging · Scientific software

[Website](https://astrojorgeluis.github.io/) · [CV](https://astrojorgeluis.github.io/cv/) · [ORCID](https://orcid.org/0009-0006-0883-7659) · [Email](mailto:jorge.guzman.l@usach.cl)

I study the disks of gas and dust where planets form, and I write open-source software to measure them. I am in the final stage of a degree in Astrophysics with a specialization in Data Science, and I expect to graduate in 2027. My undergraduate thesis compares image reconstruction methods for ALMA observations of a protoplanetary disk.

## DISCO

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://astrojorgeluis.github.io/disco-astronomy/readme/disco-logo-dark.svg">
    <img src="https://astrojorgeluis.github.io/disco-astronomy/readme/disco-logo.svg" alt="DISCO" width="260">
  </picture>
</p>

**Deprojection Image Software for Circumstellar Objects** is my main project. Most disks around young stars look tilted, so their round rings appear as ellipses. DISCO measures the tilt with a neural network, shows the disk from above, and measures its rings, size, flux and dust mass.

On 18 disks of the DSHARP survey, its orientation agrees with the published values within 1.1° (median).

<a href="https://github.com/astrojorgeluis/disco-astronomy"><img src="https://img.shields.io/badge/View_the_repository-7a2fe0?style=for-the-badge&logo=github&logoColor=white" alt="View the DISCO repository" height="32"></a>

<a href="https://astrojorgeluis.github.io/disco-astronomy/">
  <img src="https://astrojorgeluis.github.io/disco-astronomy/readme/disco_demo.webp" alt="DISCO finding a disk, showing it from above and measuring its rings" width="720">
</a>

<sub>Images: DSHARP, <a href="https://doi.org/10.3847/2041-8213/aaf741">Andrews et al. 2018</a></sub>

```bash
pip install disco-astronomy
disco-start gui
```

[Documentation](https://astrojorgeluis.github.io/disco-astronomy/) · [Try it in your browser](https://astrojorgeluis.github.io/disco-astronomy/docs/start/demo/) · [PyPI](https://pypi.org/project/disco-astronomy/) · [Cite it](https://doi.org/10.5281/zenodo.19999239)

DISCO is developed under the supervision of Sebastián Pérez and Camilo González-Ruilova (USACH / YEMS Millennium Nucleus). I presented it in a contributed talk at the 2026 annual meeting of the Chilean Astronomical Society (SOCHIAS).

## Outreach

I am an ambassador of [Astrodiálogos](https://astrodialogos.cl), a Chilean foundation that connects astronomy with Indigenous knowledge through school visits, science fairs and community dialogues. [See the activities I have taken part in](https://astrojorgeluis.github.io/outreach/).

## Tools

- **Data and astronomy:** Python, NumPy, SciPy, pandas, Matplotlib, Astropy, Jupyter
- **Machine learning:** PyTorch, scikit-learn
- **Software:** FastAPI, React, Git, Linux
