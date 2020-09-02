---
Draft for update to https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477

---

To organize where we are with this, and hopefully make some headway or gain some insight into the cause, I'm going to summarize what we know so far, and include some additional information that I learned recently:

- There are 5 different environments involved here (see descriptions below).  **Only one of those 5 environments** exhibits the anomalous behavior.  Obviously, the challenge is to figure out what is different about the "failing" environment.

- **In ***all*** cases, I have installed matplotlib from PyPi** (`pip install matplotlib`) and therefore, according to [Tom's comment](https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477/11?u=danielgoldfarb), _theoretically_ the issue ***cannot*** be a matter of multiple versions of **freetype**.

- The five environments are:
<br><br>&nbsp;&nbsp;**1. Red Hat Enterprise Linux Server 6.8 Santiago** `(x86_64 on Xeon E7-4890 v2 @ 2.80GHz)` **WORKS FINE**
<br><br>&nbsp;&nbsp;**2. Ubuntu 18.04.5 LTS Bionic Beaver** `(x86_64 Xeon E5-1620 0 @ 3.60GHz)` **WORKS FINE**
<br><br>&nbsp;&nbsp;**3. Travis: Ubuntu 16.04 Xenial** `(x86_64 on AMD64)` **WORKS FINE** (example: https://travis-ci.com/github/matplotlib/mplfinance/jobs/372575204)
<br><br>&nbsp;&nbsp;**4. WSL Ubuntu 18.04.5 LTS Current install** `(x86_64 on Xeon E5-1620 0 @ 3.60GHz)`  **THIS IS THE ONE NOT WORKING**
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Also tested with **Ubuntu 16** and **Ubuntu 20** with same results
<br><br>&nbsp;&nbsp;**5. WSL Ubuntu 18 Previous install** `(x86_64 on Xeon E5-1620 0 @ 3.60GHz)` **WORKED FINE, BUT THIS NO LONGER EXISTS**








---

- The five environments are:
<br>&nbsp;&nbsp;**1.** Red Hat Enterprise Linux Server release 6.8 (Santiago) (`uname -r`: 2.6.32-642.6.2.el6.x86_64) (on Intel(R) Xeon(R) CPU E7-4890 v2 @ 2.80GHz)
<br>&nbsp;&nbsp;**2.** Ubuntu 18.04.5 LTS (Bionic Beaver) (`uname -r`: 4.15.0-112-generic) (on Intel(R) Xeon(R) CPU E5-1620 0 @ 3.60GHz)
<br>&nbsp;&nbsp;**3.** Travis: travis-ci-language-archives/python/binaries/ubuntu/16.04/x86_64/python-3.8.tar.bz2 on AMD64
<br>&nbsp;&nbsp;**4.** Previous install of **WSL** Ubuntu 18 (exact version unknown) under Window 10 (Multiple Versions) (on Intel(R) Xeon(R) CPU E5-1620 0 @ 3.60GHz)
<br>&nbsp;&nbsp;**5.** Current install of **WSL** Ubuntu 18.04.5 LTS (`uname -r`: 4.4.0-17134-Microsoft) under Windows 10 (Multiple Versions) (latest clean build = Version 1803 (OS Build 17134.1)) (on Intel(R) Xeon(R) CPU E5-1620 0 @ 3.60GHz)
