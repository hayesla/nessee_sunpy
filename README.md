<img src="images/sunpy_logo.png" width="350"/>

# An overview of SunPy, with one solar flare

A 45-minute tour of [SunPy](https://sunpy.org) for first-year solar physics PhD students as part of the NESSE workshop.
We look at one flare (X1.3, 30 March 2022) with SDO/AIA, GOES, and Solar Orbiter (EUI and STIX).

Everything is in one notebook: `sunpy_tutorial.ipynb`. It ends with a cheat sheet.

## Setup

```bash
conda env create -f environment.yml
conda activate nesse_sunpy
jupyter lab sunpy_tutorial.ipynb
```

No conda? Use Python 3.12 or newer and run `pip install -r requirements.txt`.

It downloads about 70 MB, and later runs reuse those files. You still need internet for the searches.


### Option for in tutorial: Google Colab (nothing to install)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hayesla/nessee_sunpy/blob/main/sunpy_tutorial.ipynb)

1. Click the badge and sign in with a Google account.
2. Run the first code cell. It installs SunPy and takes a few minutes.
3. Click Runtime > Restart session, then run the notebook from the top.

## Credits

By Laura Hayes, building on earlier tutorials from the ESPD Summer School 2026, the
[PyHC Summer School 2024](https://github.com/heliophysicsPy/summer-school-24) (Will Barnes, Nabil Freij and the SunPy community) and the
[Solar Orbiter / PSP / DKIST workshop](https://github.com/SolarOrbiterWorkshop/solo_psp_dkist_workshop).
The STIX imaging follows the [stixpy](https://github.com/TCDSolar/stixpy) example.
