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
    '''  initially coded by josh cook
    # obj1 or obj2 = (RA1,DEC1) or (RA2,DEC2) in radians by construction
    Outputs the angular separation (radians) between object 1 and 2.  
    '''  
    dRA = ((obj2[0] - obj1[0])**2)**(0.5)  # more straight forward to write abs()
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
data= [[albert,PE],[stephen,BH],[erwin,CAT],[subrahmanyan,SN]]
WriteCsvFile.writeCsvFile(Users/something/something/file.csv, data)
# get it? Lol :P
```
##Galaxy function

This file/code has in build dependencies that are used to run the pair_identification.py file. I use the object oriented methodology, such that each galaxy is an object and it has several attributes such as ID, redshift, mass etc. This was mostly put in place by Joshua Cook, and i have double checked its usage.

Here is the code [galaxy.py](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/galaxy.py)

## Galaxies in pairs function :  

Link to the file [gals_in_pairs.py](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/gals_in_pairs.py)

>Note : Store this file in the same file that calls this function

This function estimates the number of massive galaxies involved in major close pairs.

The input is  : An array of data that corresponds to one entry in the projected pair catalog. The order is as follows :  

```python
order =[id_host,z_host,id_comp,z_comp,delta_z,mass_ratio,mass_host,mass_comp,zhostl68,zhostu68,zcompl68,zcompu68,z_criteria,counted_id1,counted_id2,field] 
#Dont pass as an array, instead pass each element as an input, see below for example
# Most of them are trivial.
# z_criteria = 'Man' or 'B09' or 'Hybrid' (again read my paper :P)
#counted_id1 and counted_id2 = dynamic list to be passed into the function to keep track of counted ids
# field = 'UDS' or 'GDS' or etc.. see code. This is specific to mine, where the 3-sigma converged limits of the normalized redshift error distribution for each field are considered to flag galaxies with significantly large errors. You can do either of two things, firstly just give some field and ignore the raised flags or do the 3-sigma clipping on the specified distribution and use that here under a "custom" field.

```
The output is an array of boolean values that correspond to the following questions asked within the code :  

```python
bool_array = [is_host_massive,is_comp_massive,is_major,satisfy_redshift_proximity,which_redshift_host,which_redshift_comp,is_host_already_counted,is_comp_already_counted,id_host,id_comp,is_host_redshift_a_disaster,is_comp_redshift_a_disaster]

# most of the names should be pretty straight forward
# which_redshift is the redshift bin in which the host or companion reside (1-5) starting from z=0.5-1.0 to z= 2.5-3.0.
# is_redshift_a_disaster_host = is when sigma_z_host > 3sigma_lim*(1+redshift_host); similarly for companion.
```

Usage of the function call is as follows :  
```python
import gals_in_pairs
boolean_array = gals_in_pairs.gals_in_pair(id_host,z_host,id_comp,z_comp,delta_z,mass_ratio,mass_host,mass_comp,zhostl68,zhostu68,zcompl68,zcompu68,z_criteria,counted_id1,counted_id2,field)

```

>Note : If you want other detailed information, email me regarding this.

##CSV file handling and one liners

**1. Opening a csv file** :  
you can use numpy implementation called as genfromtxt to load a csv file.

Here is the example :  
```python
import numpy as np
data = np.genfromtxt(filename, dtype=None, names=True, delimiter =",")
# dtype is data type
# names = True/False indicate the presence of the header. Make sure this is appropriately set, otherwise can cause some trouble in you dependent codes.
#delimiter indicating that each element is separated by a "comma"
```

>Note : People might want to use astropy implementation of tables, which i think is also really good.

**2. Parsing through the data** :  

It is somewhat convenient that the delimiter is a "comma", and if your csv file has a header it is more straight forward to call stuff.  Lets say one of your columns is named "Mass", you can get the entire array of data by saying `data['Mass']`

In a for loop you can something like this :  

```python
data = np.genfromtxt(filename, dtype=None, names=True, delimiter =",")
for each in data:
if each['Mass']>2E10:
print each['ID']

```

There is another way of parsing through the data in a more fancy way using `numpy.where`. Here is a sample on how to do it :  

```python
hmag = info_data["Hmag"][np.where((info_data['zbest']>=z_lo) & (info_data['zbest']<=z_up) & (info_data['Hmag']!=99) & (np.log10(info_data['M_med'])<9.7))]
```

In the above example, you can get a subset of an array that contains magnitudes, by satisfying the conditions given inside the where() clause. 

>Note : This is mostly useful for plotting purposes. Do not do any sorting on the arrays. That will destroy the order and makes the plots meaningless.

**3. General one liners** :  

If you want to be fancy in writing your code, you might want to write a 4-5 line code in one line and feel like tony stark after blowing up the bad guys :P . Here is an example :  

```python
[ each if each['Mass']>2E10 else each['Hmag']<=24 for each in data ]

# this will basically create a subset of your main data with given conditions.
```

##Binomial confidence intervals :  

Let us say for you task, you are counting something. Lets say there are M apples in a basket. Among these there can be good or bad apples. Lets say you have counted and found "n" apples that are bad. You would say that n/M fraction of the total apples can be bad. But there is a certain random uncertainty associated to it. Usually you can find Poisson errors for the "n" and define error. Another method is to use binomial errors, which is basically a coin flip methodology. Here is a code that gives you X% confidence intervals for the number fractions.

```python
def confidenceInterval(x, n, confidence):
    '''
    see http://www.statisticshowto.com/how-to-find-a-confidence-interval/

    z for given sigma levels:
    1-sig = 68% z = 0.994
    2-sig = 95% z = 1.960
    '''
    fraction = (x * n**-1)
    standard_error = ((fraction * (1 - fraction))**0.5 * (n**-0.5))

    # what confidence do you want? 0.68 corresponds to 68% confidence and so on. 
    # see the above mentioned link to go look at tables for other confidence levels. 
    if confidence == 0.68:
        z = 0.994
    elif confidence == 0.95:
        z = 1.960

    error = z * standard_error
    return error
```
> Note the error is symmetric. However you will see in some papers that they have upper and lower errors that are usually asymmetric. These are usually Poisson errors, and will be covered next

##Fits image manipulation :  

Fits image manipulation is a powerful tool to have under your belt, especially in astronomy related research. Well defined modules have been designed in python to handle and manipulate the fits images. One such module is in `astropy`
Here are some useful stuff that can be helpful while playing with a fits file.

###1.Load a fits file :  

Here is how you can load a fits file. 

```python
from astropy.io import fits
image_data = fits.getdata(image_file,memmap=True)

# if you are loading a big *** image file from a huge survey, then you might want to turn on your memory mapping to TRUE instead of loading the entire image into the RAM (Unless you have JARVIS ;) ).
# Your image_data is a 2D array.
```  

###2. Header, WCS of the fits image :  

The header and the World Coordinate system (WCS) are two really important aspects of a science FITS image that you want to use. It has important information that you want to use.

Here is how you can get the header and the WCS object :  
```python
from astropy.wcs import WCS
from astropy.io.fits import getheader

wcs_image = WCS(image_file)
header=getheader(image_file)

```

###3. Convert sky RA and DEC to pixel coordinates :  

It is more appropriate to work in pixel system for some cases. In order to do that you need a conversion from one to the other. You use the information in the WCS object (you use the transformation matrix) for the conversion. Here is how you can code it up simply.

```python
wcs_image = WCS(image_file)
x, y = wcs_image.wcs_world2pix(ra, dec,0) 

# the '0' is the pixel offset to account for the indexing in different languages etc.
```
###4. Cut out small images :  
This is a powerful tool to have knowledge of and probably can be used to make fancy images for you paper that are not from DS9. In here you just have a single line code that describes the cut out process. But on a whole you can write a wrapper, which will be introduced to you in separate section.

Here is the code :  
```python
from astropy.nddata import Cutout2D
cutout = Cutout2D(image_data, position,size,wcs_image)
# position of the object in pixel coordinates
#size (x,y) size in pixels of both length and breadth. 
```
###5. Okay ! Now how do i write a fits file :  

You might say, cool ! how am i supposed to write this into a fits file that i want to open in DS9 or something? The answer is a short code which is as follows :  

```python
fits.writeto(cutout_save_location, cutout.data,clobber=True,header=cutout.wcs.to_header())

#cutout.data is how you access the data of the cutout if you want to manipulate it.
#clobber = True will overwrite if the file already exists. Good if you are trying to figure stuff out with a test file. Bad if you accidentally overwrite the original file (If you didn't read this ahead... ssshhh.. sorry :/ ).
# cutout.wcs.to_header() is how you put the header information into the cutout so that whenever you reload it all the information about transformation matrices are preserved (otherwise python and DS9 wouldn't know jack when displaying)
```

##Sigma Clipping

Let us say you dealing with some data and you have some items that have values lying too high or low in comparison to the median value. You don't want your results or data to be skewed by these outliers and might want to use that are in an acceptable deviation from the median or the mean value. To do so, the idea is basically to get rid of the crazy outliers that are certain standard deviations away from the median or mean values using an iterative process, hence calling itself as sigma clipping process. 

Usually, if you are doing a 3sigma clipping, you sort the list you have from low to high (or other way round). 3sigma corresponds to 99.7%, hence you want to ~0.15% of the high end and 0.15% on the low end of your total sample. This process is repeated till you converge (on what? not sure entirely... someone needs to fill in, also check the explanation).

I have a sample code that i found after some github searching. I will share it here. It works fine.

The code can be found in this file [remove_outliers.py](https://github.com/AgentM-GEG/GalaxyPairs/blob/master/remove_outliers.py)

The code is well written with comments. It should be pretty straight forward. Save this file in same folder as the calling file. You can call this function as follows

```python
import remove_outliers as ro
sigma_clipped=ro.removeoutliers(np.array(to_be_clipped_data),nsigma=7, remove='both', center='median', niter=np.Inf, retind=False, verbose=False)
 ```

>Note : Have to properly cite the source
