**Introduction**  
This page hosts several codes that are used for different processes. Some of them are more general and can be used for wider purposes.

**Cosmology Calculator**

An important and easy to use tool for cosmology related calculations/estimates. The code is available online at [Cosmology calculator](http://www.astro.ucla.edu/~wright/CosmoCalc.html). Cite properly in your paper or document by referring to the details on the webpage.

Here is the python file for the code from Wright (2006, PASP, 118, 1711)

[cosmocalc.py](GalaxyPairs/cosmocalc.py)

> Note : You should download this file and save this in the same directory as your main file that will call cosmocalc

Example usage of this calculator in your python interpreter is as follows  

``` python
import cosmocalc #imports the file as a module, don't have to mention .py
cosmology = cosmocalc.cosmocalc(redshift_host,70,WM=0.3,WV=0.7)
PS = cosmology['PS_kpc'] # Look at the code, you should find several estimates from the cosmology that you can call
```