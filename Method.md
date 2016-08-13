The term "Galaxy Pairs" is as straight forward as it sounds. The conceptual idea behind it's consideration as a method for probing is simple, if two galaxies are in close physical proximity, they would interact due to gravity and coalesce over time to form one galaxy that is more massive and evolved than either of it's progenitors. 

#Conceptual Step-wise procedure towards finding galaxy pairs#
###Preparation###
Okay ! You have get some things straight before diving into finding galaxy pairs. Here are some questions you need to ask yourself and have an answer ready in your mind.  
**1. What is the sample among which you want to constrain merging ?** :    
Usually, the galaxy(galaxies) of interest are chosen to galaxy A (in above example). Usually studies employ a mass limit/magnitude limit above which they want to constrain the amount of merging happening (among these galaxies). Magnitude limit is usually representative of the most common (brightness wise) at a given redshift. It is also referred to as M* (See Schechter function). The mass or magnitude that can be chosen depends closely on the completeness limits of the survey. It is also closely linked to the kind of merging are you trying to probe. See below section.

###Finding Projected Pairs ###
Conceptually, how to find this? As a start, first step is to select galaxies that have companions within close projected proximity. For example, let us consider galaxy A and i look for another galaxy within a specified projected separation to this galaxy. Let us say galaxy A has galaxy B in its close projected proximity (say 20 kpc). 

Let me clarify few things before moving forward. 

Once you have the sample of galaxies, among which you want find the fraction of them having close projected companion, you do the following :   
1. Use the sample of interested galaxies (I) as main data, cross compare with the total galaxy sample (II)  
2. For each entry in  I and II you would have galaxy A and B (possible companion)  
3. Use the RA and DEC of galaxies A and B, find the angular separation (AS), preferred in arcsec  
4. Using the redshift of the galaxy A, find the scale (PS; kpc/arcsec).  
5. Product of AS and scale PS gives you the projected distance b/w galaxies A and B  
6. You would consider B to be a possible companion if it lies within the assumed projected separation (you need to decide, for additional details see below) 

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
To find the PS at any given redshift : 
Note : You can write your own code using basic cosmology  
The standard tool on the web is to use the cosmology calculator (python version). The following code is taken from  Wright (2006, PASP, 118, 1711) [Cosmology calculator](http://www.astro.ucla.edu/~wright/CosmoCalc.html). Go to the following page to get the code   
