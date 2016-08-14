#Introduction#

This page hosts several codes that are used for different processes. Some of them are more general and can be used for wider purposes.

##Cosmology Calculator##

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

##Angular Separation##

Here is a simple code that is used to find the angular separation, given the RA and DEC of galaxies.
```python
def angularSeparation(obj1, obj2):  
    '''  
    Outputs the angular separation (radians) between object 1 and 2.  
    '''  
    dRA = ((obj2[0] - obj1[0])**2)**(0.5)  
    dDEC = ((obj2[1] - obj1[1])**2)**(0.5)  
    avgDEC = (obj1[1] + obj2[1]) / 2.0  
    return ((dDEC**2 + (dRA * np.cos(avgDEC))**2)**(0.5))
```

##Pair Identification function
Link to the code [pair_identification_function.py](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/pair_identification_function.py)

>Note :  The galaxy.py file is key for the functioning of this file. Download this in the same folder as this function. Here is the link [galaxy.py](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/galaxy.py)

This code takes in two catalogs : 

1. A galaxy catalog of interest, for which you want to find projected pairs. Usually this is a sample of galaxies that are above a mass/mag limit.
2. A total galaxy sample, for the above sample to be cross compared against.
3. Destination of the pair catalog where the file should be created.

The code outputs :  
A pair catalog that contains projected pairs within 50 kpc of the galaxies in massive sample.

>Note :  You can change the 50 kpc to some other thing you want inside the code.

This code does some specific task in addition to the main goal. It can identify spectroscopic sample, ie.. it uses spec-z for those galaxies that have them and defines their redshift error as 0. Else, if they have phot-z then it uses it and uses the phot-z error.

The header of the output file is as follows :  
```python
['host_id', 'z_host', 'comp_id', 'z_comp', 'delta_z', 'mass_ratio', 'SEP', 'Mass_host', 'Mass_comp', 'Hmag_host', 'Hmag_comp', 'zhost_l68', 'zhost_u68', 'zcomp_l68', 'zcomp_u68']

#host and companion ids
# host and comp redshifts
# abs(zhost - zcomp)
# Mhost/Mcomp
# Separation in kpc
# host and comp H band magnitudes
# host and comp, lower and upper 68% limits (z errors)
```
In addition, it uses a writeCSVfile function to write a comma-separated-file. 

>Note : Please save the file pair_identification_function.py in the same folder as your file that will call this function. Also, included the writeCsvFile function internally so you dont have to download it. However, if you want to use it as a standalone, i suggest that it should also be in the same folder as whatever is calling it.

Usage of the function :  
```python
import pair_identification_function
pair_identification_function.identify_pairs(sample,CompareSample,destination)
```

>Note : I prefer using csv format and i know that some hate it. Please add whatever format writer you want independently in the code.

## WriteCsvFile
The link to the code is [WriteCsvFile](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/WriteCsvFile.py)

This is a short code that can be used to write arrays as csv files. It takes in the file name (inclusive of path) and the data to be written as csv file.

Here is an example of the data and how it should look like to be written successfully.

```python
data= [[albert,2],[stephen,4],[erwin,6],[subrahmanyan,8]]
WriteCsvFile.writeCsvFile(Users/something/something/file.csv, data)
```
##Galaxy function

This file/code has in build dependencies that are used to run the pair_identification.py file. I use the object oriented methodology, such that each galaxy is an object and it has several attributes such as ID, redshift, mass etc. This was mostly put in place by Joshua Cook, and i have double checked its usage.

Here is the code [galaxy.py](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/galaxy.py)
