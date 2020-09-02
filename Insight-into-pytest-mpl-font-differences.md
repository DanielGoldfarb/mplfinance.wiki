---
Draft for update to https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477

---

To organize where we are with this, and hopefully make some headway or gain some insight into the cause, I'm going to summarize what we know so far, and include some additional information that I learned recently:

1. There are 5 different environments involved here (see descriptions below).  Only one of those 5 environments exhibits the problem.  Obviously, the challenge is to figure out what is different about the "failing" environment.

2. In ***all*** cases, I have installed matplotlib from PyPi (`pip install matplotlib`) and therefore, according to [Tom's comment](https://discourse.matplotlib.org/t/insight-into-pytest-mpl-font-differences/21477/11?u=danielgoldfarb), _theoretically_ the issue can ***not*** be a matter of multiple versions of **freetype**.

