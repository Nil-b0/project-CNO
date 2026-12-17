# Modelling hydrogen burning in the CNO-I cycle

*Numerical Methods Project · M1 Paris Physics Masters 2026-2027*

How can we follow millions of years of hydrogen burning when some nuclei decay in minutes? This project uses the CNO-I cycle to investigate how widely separated reaction timescales affect the stability, accuracy and computational cost of numerical integration.

## The physical model

We follow eight nuclear species in a homogeneous parcel of matter at a fixed density of 150 g/cm³. Four proton captures and two beta decays convert four protons into one helium-4 nucleus per completed cycle, regenerating carbon-12. We start with mass fractions of 70% hydrogen-1, 28% helium-4 and 2% carbon-12.

Each run holds temperature constant. We use 25 MK as the reference case and compare six temperatures from 15 to 70 MK. We define $t_{90}$ as the time when 10% of the initial hydrogen remains.

## Numerical approach

1. Build the stoichiometric matrix and evaluate the six reaction rates from REACLIB coefficients. Check the rates and abundance derivatives against `pynucastro`.
2. Derive the analytical Jacobian and remove the two conserved directions to estimate the initial stiffness from the six dynamical eigenvalues.
3. Integrate with adaptive BDF and compare the abundances against a tighter Radau solution. Track baryon number and the total abundance of catalyst nuclei.
4. Introduce a small oxygen-15 perturbation and compare forward Euler, fourth-order Runge–Kutta and adaptive BDF over 15,000 seconds.
5. Measure hydrogen depletion across the temperature sweep and compare the simulated nitrogen-14 fraction with a quasi-steady flow estimate.

## Key results

At 25 MK, the initial stiffness ratio is approximately $7.65 \times 10^{11}$. With a 600 s fixed step, Euler and RK4 conserve baryon number to machine precision while producing negative abundances. This experiment shows why we also check individual species against Radau.

The reference run reaches $t_{90}$ in **9.753 million years**. At that point **99.377% of the CNO nuclei are nitrogen-14**, consistent with the slow proton capture on nitrogen-14. At 15 MK the run ends before reaching the threshold, so we report a lower bound.

These depletion times apply to a fixed parcel of matter. The model omits mixing, thermal feedback, energy transport, screening, the proton–proton chain and competing CNO branches.

## Run the notebook

For convenience, we developed and ran [the notebook](main_cno.ipynb) in Google Colab. To run it locally, use [requirements.txt](requirements.txt), which lists the required Python packages and their exact versions. We used Python 3.12.16 for the reference run.

### Local Jupyter

From the repository directory, use a fresh Python 3.12 environment and run

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m jupyter lab main_cno.ipynb
```

Select the same Python environment as the kernel and run all cells in order.

### Google Colab

Open the notebook in Colab and upload `requirements.txt` to the runtime's Files panel. Run the following in a temporary cell before importing any packages.

```python
%pip install -r /content/requirements.txt
```

Restart the session if Colab has already loaded packages that changed. Remove the temporary cell and run the notebook from the top.

## Outputs

The notebook generates `CNO_Individual_Plots.zip` with 13 figures in both PNG and PDF, six CSV tables and a record of the package versions used. Colab starts a download in the final cell. Local runs save the archive in the working directory.

The short stability test reports measured errors. For the full $10^{16}$ s integration, explicit solver costs are estimates based on initial stability limits. BDF costs are measured. Adaptive step histories may vary across environments.

## Author contributions

| Author | Contribution |
| --- | --- |
| Nilanjana Bagchi Aurpa | Formulated the CNO-I reaction network,validated the reaction rates, derived the abundance equations. She formulated the research question and prepared the final project report. |
| Ayush Kumar | Implemented the numerical integration part including formulation of implicit and explicit methods. He also prepared the project presentation and contributed to report writing. |
| Maxelline Flora Njie | compared the numerical methods and interpreted the Jacobian and physical results, including the accumulation of nitrogen-14 and the temperature dependence of hydrogen burning and contributed to report writing. |
