# Cosmological Impact of a Minimum Length
This project studies the possible cosmological impact a minimum length would have on the universe computationally and compares these effects to observational data of the Cosmic Microwave Background (CMB) to determine its feasibility.

> Status: Currently working on implementing inflation, all initial conditions have been implemented.

## Motivations
The Planck length describes the smallest meaningful length in the universe at `1.6 * 10^-35 m`, indicating when general relativity and quantum mechanics begin to clash. However, it is unclear whether or not the Planck length truly represents a discrete spacetime or if it is simply a limitation of measurement. If a minimum length does truly exist, it is predicted to have cosmological effects on the universe because of how small-scale distances would be amplified through inflation. Thus, these effects would be visible in the modern-era through its imprint on the CMB.

## Methodology
### Initial Conditions
The initial conditions for inflation were implemented with the Bunch-Davies Vacuum in `Powerbox`. Since the cosmological perturbations described by the Bunch-Davies Vacuum can inherently be described as Gaussian, this works out.

* The form of the Bunch-Davies Vacuum `1.0 / (2.0 * k)` is used in particular because of its computational convenience compared to the broader equation whilst maintaining accuracy. It still describes a valid quantum state of the universe without introducing unknown parameters because of how small-scale quantum fluctuations relative to the Hubble radius behave approximately as they would in Minkowski spacetime.

> More details and actual code can be found in [src/data_extraction.py](src/data_extraction.py).

---

### Minimum Length Implementation
Since minimum length can be interpreted as spatial resolution, it was implemented using `SciPy's` Gaussian blurring filter.

* Severity of the blurring filter, `sigma`, was chosen using the equation `sigma = l / (boxlength / n)`, where `l = minimum length imposed in box units`, `boxlength = length in box units per dimension`, and `n = number of points per dimension`. Thus, `sigma` values of `2 ` to `10` were used in order to suppress Nyquist frequency effects and to ensure that the field's own cutoff is less likely to impact final results. 

> More details and actual code can be found in [src/gaussian_blurring.py](src/gaussian_blurring.py).

---

### Inflation
Inflation was implemented both mathematically and simulationally.
1. **Mathematically:** Mukhanov-Sasaki (MS) Equation, the canonical equation used to describe the evolution of initial conditions through inflation. Since the equation is a harmonic oscillator directly dependent on conformal time in Fourier Space, the Friedmann and Klein-Gordon equations are also solved to properly account for both the universe's and the inflaton field's evolution across time.

2. **Simulationally:** W.I.P.

> More details and actual code can be found in [src/inflation.py](src/inflation.py)

---

### Post-Inflation
The end of inflation leaves the primordial power spectrum, which has to be evolved to modernity. How this is handled can be broken down into two steps:
1. **Data Extraction:** `Powerbox` has a `get_power` function that extracts the relevant data required in Fourier Space. Since our simulation has been based in `Powerbox`, this function is used.
2. **Evolution:** `CLASS` inherently evolves primordial power spectrum data to modernity, returning a prediction of the CMB as a result. To compare the simulation to Planck 2019 Observatory Data, this is thus required. 

> More details and actual code can be found in [src/gaussian_equation.py](src/gaussian_equation.py)

---

### Data Analysis
`COBAYA` is used for data analysis, given its compatibility with CLASS and how it tests for the feasibility of a given model to theory.
* Since it is a MCMC sampler, `COBAYA` is fed 7 parameters, 6 of which are the defined parameters used to describe the universe. The last one is a free parameter representing minimum length, which thus means we start using `COBAYA` by giving it data with an arbitrary minimum length imposed.

## Results
W.I.P

## Quick Start
```
git clone https://github.com/cchloelin/minimum_length.git
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Repository Layout
```
.
├── src
│   ├── blurring_script.py    minimum length without Gaussian blurring 
│   ├── bscript_equation.py   primordial power spectrum extraction without Gaussian blurring
│   ├── data_extraction.py    initial conditions for inflation: Bunch-Davies Vacuum
│   ├── gaussian_blurring.py  minimum length with Gaussian blurring
│   ├── gaussian_equation.py  primordial power spectrum extraction with Gaussian blurring
│   └── inflation.py          inflation
└── README.md
```
Environment: Python 3.13.9, Powerbox 0.9.0, SciPy 1.16.3, CLASS 3.3.4.0 

## References
1. Baumann, D. (2018). TASI Lectures on primordial cosmology (1807.03098v1). arXiv. [https://arxiv.org/abs/1807.03098v1](https://arxiv.org/abs/1807.03098v1)
2. Hossenfelder, S. (2012). Minimal length scale scenarios for quantum gravity (1203.6191v2). arXiv. [https://doi.org/10.12942/lrr-2013-2](https://doi.org/10.12942/lrr-2013-2)
3. Allahverdi, R., Brandenberger, R., Cyr-Racine, F.-Y., & Mazumdar, A. (2010). Reheating in inflationary cosmology: Theory and applications (1001.2600v3). arXiv. [https://doi.org/10.1146/annurev.nucl.012809.104511](https://doi.org/10.1146/annurev.nucl.012809.104511)
4. [Powerbox](https://powerbox.readthedocs.io/en/latest/), [CLASS](http://class-code.net/), [COBAYA](https://cobaya.readthedocs.io/en/latest/index.html) documentation.
