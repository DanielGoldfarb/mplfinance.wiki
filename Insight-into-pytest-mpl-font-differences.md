---
Draft for update to https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477

---

I'll summarize what we know so far, and include some additional information:

- I have 4 different environments; only one exhibits the problem.
- In **all** cases, matplotlib was installed from PyPi (`pip install matplotlib`) 
  - this suggests the issue ***is not*** with multiple versions of **freetype**. (See [Tom's comment](https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477/11?u=danielgoldfarb)) 
- The 4 environments are:
<br>&nbsp;&nbsp;**1.** Red Hat Enterprise Linux Server 6.8 Santiago `(x86_64 on Xeon E7-4890 v2 @ 2.80GHz)` **WORKS FINE**
<br>&nbsp;&nbsp;**2.** Ubuntu 18.04.5 LTS Bionic Beaver `(x86_64 Xeon E5-1620 0 @ 3.60GHz)` **WORKS FINE**
<br>&nbsp;&nbsp;**3.** Travis CI Ubuntu 16.04 Xenial `(x86_64 on AMD64)` **WORKS FINE** (example: https://travis-ci.com/github/matplotlib/mplfinance/jobs/372575204)
<br>&nbsp;&nbsp;**4.** WSL Ubuntu 18.04.5 LTS `(x86_64 on Xeon E5-1620 0 @ 3.60GHz)`  **THIS IS THE ONE NOT WORKING**
- My **original WSL** Ubuntu 18 install **WAS WORKING FINE**.  
(This is the environment that was used to generate the Reference Images on 2020-06-28.  
These same reference images work fine on the first three environments, but fail on the **WSL re-install**.)
- I am focusing on [one particular set of regression tests](https://github.com/matplotlib/mplfinance/blob/master/tests/test_addplot.py) just to keep the set small and manageable.  
Of the 10 tests in that set, 2 pass and 8 fail.  
**The 8 fail because the Test Image Axes Label fonts are bigger now** (in the WSL environment) **than they are in the Reference images or in the other environments** ([as can be seen in the images above](https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477?u=danielgoldfarb)).
- The 8 failed tests all use a style customization **that appears to be handled differently in the _new WSL environment_ than it is in all of the other environments.**
- I have narrowed down the potentially relevant style customizations to **one or more** of the following:

```python
  plt.style.use('seaborn-darkgrid')
  plt.rcParams.update( {'axes.labelsize'   : 'large',
                        'axes.labelweight' : 'semibold',
                        'font.weight'      :  'medium',
                        'font.size'        : 12.0      } )
```

- Although the 2 tests that succeed also have their own style customizations, 
none of _those_ customizations involve `axes.labelsize`, `axes.labelweight`, `font.weight`, nor `font.size`.
This lends credence to the idea that one (or more) of the above `rcParams` customizations is(are) handled dfferently in the re-installed WSL environment than in all of the other environments.  Furthermore ...
- By adding the following customizations, I was able to get half of the 8 failed tests to pass, and the remaining 4, upon visual inspection, appear closer to the Reference Images.  This further lends credence to the idea that the above rcParams customizations is(are) handled dfferently in the re-installed WSL environment than in all of the other environments.

```python
  plt.style.use('seaborn-darkgrid')
  plt.rcParams.update( {'axes.labelsize'   :  12.25,          # WAS 'large'
                        'axes.labelweight' : 'semibold',
                        'font.weight'      :  'medium',
                        'font.size'        :  12.0,      
                        'xtick.labelsize'  :  10.75,          # NEW
                        'ytick.labelsize'  :  10.75      } )  # NEW
```

- What I've done so far:
  - Multiple WSL and WSL-2 installs, with Ubuntu 16, 18, 20.  Results are all the same.
  - Clean partition re-install of Windows 10 (without Microsoft Insider build) followed by WSL Ubuntu 18 (no conda)  
This should match my original WSL install that was working; but this re-install still fails.
  - Downgrade system installed **`freetype`**.  **NO EFFECT**
  - Delete ~/.cache/matplotlib on both WORKING and NOT WORKING environments.  **NO EFFECT**  
(working keeps working, and not working keeps not working).
  - Try multiple versions of matplotlib (3.1, 3.2, 3.3) **NO EFFECT**  
(working keeps working, and not working keeps not working).
  - I have not verified (as Tom suggested) that test images that fail with different distos and other tweaks to the WSL environment _match each other_ other than a cursory visual inspection, **but** the fact that all tests continue to work in all other environments (with multiple versions of matplotlib), and the fact that matplotlib was always installed from PyPi, leads me to discount the idea that I am accessing different versions of **`freetype`**.  More likely, I think, is the idea that freetype, or something else, is accessing something in the environment that has changed **and that something is used somehow within the implementation the rcParams customizations that I have in the 8 failed tests.**


### Thanks once again to everyone reading this.  If you have an insights into the inner workings of matplotlib, and what I might suspect or look at to see what may be different in the one environment that is failing, I will greatly appreciate any guidance or suggestions you may give.





---

<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;
<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;
- environments in detail:
<br>&nbsp;&nbsp;**1.** Red Hat Enterprise Linux Server release 6.8 (Santiago) (`uname -r`: 2.6.32-642.6.2.el6.x86_64) (on Intel(R) Xeon(R) CPU E7-4890 v2 @ 2.80GHz)
<br>&nbsp;&nbsp;**2.** Ubuntu 18.04.5 LTS (Bionic Beaver) (`uname -r`: 4.15.0-112-generic) (on Intel(R) Xeon(R) CPU E5-1620 0 @ 3.60GHz)
<br>&nbsp;&nbsp;**3.** Travis CI: travis-ci-language-archives/python/binaries/ubuntu/16.04/x86_64/python-3.8.tar.bz2 on AMD64
<br>&nbsp;&nbsp;**4.** Previous install of **WSL** Ubuntu 18 (exact version unknown) under Window 10 (Multiple Versions) (on Intel(R) Xeon(R) CPU E5-1620 0 @ 3.60GHz)
<br>&nbsp;&nbsp;**5.** Current install of **WSL** Ubuntu 18.04.5 LTS (`uname -r`: 4.4.0-17134-Microsoft) under Windows 10 (Multiple Versions) (latest clean build = Version 1803 (OS Build 17134.1)) (on Intel(R) Xeon(R) CPU E5-1620 0 @ 3.60GHz)
