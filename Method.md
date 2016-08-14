The term "Galaxy Pairs" is as straight forward as it sounds. The conceptual idea behind it's consideration as a method for probing is simple, if two galaxies are in close physical proximity, they would interact due to gravity and coalesce over time to form one galaxy that is more massive and evolved than either of it's progenitors. 

#Conceptual Step-wise procedure towards finding galaxy pairs#
###Preparation###
Okay ! You have to get some things straight before diving into finding galaxy pairs. Here are some questions you need to ask yourself and have an answer ready in your mind.  

>An Advice : Make sure you nail these things before you dive into the analysis. You don't want to come back to this step after you realize some things are off.

**1. Types of merging, introduction to mass, luminosity and flux ratios** :

There are two kinds of galaxy merging, usually classified according to their importance and specific contribution towards evolution of galaxy properties. You have to decide what kind of merging do you want to probe. They are,

i. Major merging  
ii. Minor merging  

###i. Major merging :

If the merging process happens among two similar mass galaxies, then it is termed as major merging. It is thought to play an important role in the mass growth, morphological transformations of massive galaxies. They are also thought to induce extreme activities such as Starbursts and AGN activity. How would can one quantitatively measure the similarity in masses between the two galaxies? The answer is to use mass, luminosity or flux ratios. In literature, to probe/select major mergers, a range of these ratios (host : companion) are considered, i..e.. (1:2) to (1:4). For example a galaxy A has mass 2E10 Msun, then another galaxy that is merging with it can be called as major merger if it's mass is atleast 5E9 Msun. 

>Note  : If B is massive than A, then B becomes host galaxy. 

###ii. Minor merging : 

In contrary to above, if the process occurs among two galaxies where the companion galaxy is comparatively less massive than the host, it is termed as minor merger. This process is mostly thought to contribute towards building outer envelopes of galaxies, resulting in size growth. Since the companion is insignificant in terms of mass when compared to the host galaxy, it will not contribute towards mass increase. In literature, the mass ratio ranges >4, usually from 4 to 10 are considered to be minor mergers. For example, similar to the above example, if a galaxy is also merging with A, for it to be called as minor merger, it needs to have a mass atleast greater than 2E9 Msun and less than 5E9.

> Note : Some studies choose to study major merging or minor merging and sometimes they cover both. In such cases they term it as Total merging.

Depending on what you have chosen, the corresponding mass ratios bounds will be important in choosing a mass limit for your sample (In the next step).

**2. What is possible redshift range** :  

Choosing a redshift range in which you want to do the study is also a really important step. Again, there are many things that can lead to a proper decision. Some sub questions that you need to ask yourself are

1. What is the survey area coverage?  
2. What is the survey limiting magnitude ? or How deep is the survey ? (In a sense magnitude completeness)
3. What is the resolution of imaging (FWHM) ?

The volume probed (by your survey) at different redshifts is important. You don't want to go arbitrarily low redshifts as the volume probed can become small that sample variance effects can impact further analysis. Also, keeping in mind the FWHM, at lower redshifts, there can be an issue of a source being broken into multiples and can lead to blending issues. This should also be taken into consideration when considering the lower limit of redshift. The limiting magnitude, in a sense will limit the upper redshift limit beyond which you are not complete to objects beyond a certain brightness limit.

**3. Completeness** :  

This is what sample completeness or being "complete" means : Let us say you want to measure some property of galaxies with mass 2E10, and i say that my sample is complete. This means that in my survey, i have detected all the 2E10 Msun galaxies and did not miss any. If this is satisfied, say we are not complete, whatever property you are measuring is not taking into account the total possible sample, thereby causing a possible bias.

Another example, if let us say in a survey, you find it quoting that 1E10 Msun galaxies are 90% complete at a redshift z~1.5 . That means, your sample includes 90% of the total possible 1E10 Msun galaxies at z=1.5.

There are various parameters on which the completeness of the sample depends upon. Sersic index, magnitude, effective radius (size) etc. The sersic index comes into picture because of the surface brightness (mag/area). You can have galaxies whose light is concentrated and those that have larger area (lower surface brightness). These lower surface brightness galaxies can be hard to be detected than their counterparts, and hence completeness is often addressed in terms of sersic index (large - elliptical, concentrated ; small - discs, diffuse light profiles). 

There is another aspect of completeness that can play, especially when considering pairs of galaxies in close projected separations. The issue is that if you have sources close in projected separations, they can be blended and sometimes might not be fully recovered as a source. This causes a completeness issue as a function of projected separation. This is also partly because galaxies are not point sources but do have a size associated to them. Usually the minimum projected separation that can be probed depends on the redshift at which you want to test the completeness and the median sizes of the galaxies at that redshift. This estimate would just be a simple calculation. 

The proper way of estimating completeness is to drop fake sources with known magnitudes into the image and try to recover them using the same source extractor parameter file, and see what is the fraction of objects recovered. This can be done as a function of projected separation (see papers). This procedure can be quite extensive and might take a while to get to. If possible see if studies that used the same data set have quoted anything on the similar lines before you employ this. 

> Note to self : This is just a small explanation, maybe add more information.

**4. What is the sample among which you want to constrain merging ?** :    
Usually, the galaxy(galaxies) of interest are chosen to galaxy A (in above example). Usually studies employ a mass limit/magnitude limit above which they want to constrain the amount of merging happening (among these galaxies). Magnitude limit is usually representative of the most common (brightness wise) at a given redshift. It is also referred to as M* (See Schechter function). The mass or magnitude that can be chosen depends closely on the completeness limits of the survey. It is also closely linked to the kind of merging are you trying to probe (see above section). Here is how you figure out the limit : 

1. What is the maximum boundary of your mass ratios? This is based on your decision of merging being probed. Lets call this MR_upper.  
2. Figure out the stellar mass completeness M_c(z)of your survey/data. Usually this is as a function of redshift, from the above mentioned notes.     
3. Now, you want to choose your minimum mass limit to be M_c(z_max)x MR_upper. M_c(z_max) is the stellar mass completeness limit at the maximum of the chosen redshift range. This means that you are complete to M_c masses out to redshift of z_max. Hence you can probe merging of galaxies among M_c(z_max)x MR_upper mass galaxies that have mass ratios upto MR_upper.

**5. Deciding Max and Min probable projected separations** : 

Our main goal is to find amount of merging and estimate the merger rates. Finding the number of galaxies in pairs/number of pairs is an intermediate but important step. 

The maximum separation selection mostly depends on the time taken by galaxies separated by a certain separation to merge. If two galaxies have large separations, then the time for which they would merge would be larger. So, they would contribute less towards the merger rates. Hence, in literature, usually a decision is made on the max separation based a similar discussion as above. However, the minimum separation is decided using the completeness argument mentioned above, such that blending between sources in close projection is not an issue. Select min separation as twice the median size of galaxies at both ends of redshift limits (Have to properly phrase this).

>Note: Look for some papers that talk about this. eg., Man et al. 2014



###Finding Projected Pairs ###
Conceptually, how to find this? As a start, first step is to select galaxies that have companions within close projected proximity. For example, let us consider galaxy A and i look for another galaxy within a specified projected separation to this galaxy. Let us say galaxy A has galaxy B in its close projected proximity (say < max assumed separation), i select the A and B as host and companions involved in projected pair. 

Let me clarify few things before moving forward. 

Once you have the sample of galaxies, among which you want find the fraction of them having close projected companion, you do the following :   
1. Use the sample of interested galaxies (I) as main data, cross compare with the total galaxy sample (II)  
2. For each entry in  I and II you would have galaxy A and B (possible companion)  
3. Use the RA and DEC of galaxies A and B, find the angular separation (AS), preferred in arcsec  
4. Using the redshift of the galaxy A, find the scale (PS; kpc/arcsec).  
5. Product of AS and scale PS gives you the projected distance b/w galaxies A and B  
6. You would consider B to be a possible companion if it lies within the assumed projected separation (you need to decide, for additional details see below) 

Here is a link to the code for finding angular separation (AS) [Angular Separation](https://github.com/AgentM-GEG/GalaxyPairs/wiki/Python-codes#angular-separation)

To find the PS at any given redshift : 

>Note : You can write your own code using basic cosmology
  
Or else, the standard tool on the web is to use the cosmology calculator (python version). The following code is taken from  Wright (2006, PASP, 118, 1711) [Cosmology calculator](http://www.astro.ucla.edu/~wright/CosmoCalc.html). 

Go to the following page to get the code   [Link to cosmocalc.py](https://github.com/AgentM-GEG/GalaxyPairs/wiki/Python-codes#cosmology-calculator)

If you have reached this step you should be able to have enough machinery to generate a pair catalog that contains projected pairs within a certain projected separation selection.

>Note : A galaxy can be paired to more than one galaxy, hence make arrangements to create multiple items for each galaxy. We will get to the issue of how to count them later. Also, make arrangements such that, if you have an entry A-B in your list of projected pairs, B-A is not included. A trick to make things easier is to make the host galaxy entry to be the massive one.

This information is at a sufficient level for you write your own code that does the task. Remember, at this point you will have, galaxy sample of interest (massive galaxies), total galaxy sample and a projected pair catalog generated using the first two.

>Note : Make sure you have thrown out bad galaxies or in other words, those that have bad data (using some flags etc.).

In case you want to test your results against mine. Follow to this function outputs the projected pairs withing 50 kpc, given the two aforementioned catalogs. [pair_identification_function.py](https://github.com/AgentM-GEG/GalaxyPairs/wiki/Python-codes#pair-identification-function)

##Counting Massive galaxies in Major Pairs : 

Okay ! To this point, we have a catalog of projected pairs within 50 kpc projected separations. Now, remember they are just "projected" pairs and not all of them are truly close. Also, they are not limited in mass ratios. 

Usually to spot the pairs that can be physically be close is to use a redshift proximity. It is a fancy way of saying that the two galaxies in close projected separation must also be close in redshift space. There are several implementations of this (read my paper lol !). Depending on your choice of mass ratio ranges you can select "major pairs".

You might have a question, why are we counting massive galaxies in major pairs? The answer is there are two definitions of pair fractions, that can be used towards finding merger rates. They are as follows :  

1. Fraction of massive galaxies in major pairs (N_c) : 
In this process, let us say A is a massive galaxy (>2E10 Msun) and it has B,C,D,E in close projected proximity. Let us say E has mass ratio>4, hence you throw that out of the calculation. Now among the others, D does not satisfy the redshift proximity, hence you throw that out. Now among let us say B is also massive and C is not. Overall, you count A and B as the massive galaxies involved in major pairs. Divide this with total number of massive galaxies in the sample to get the fractions.  
2. Fraction of major pairs (f_pairs) :  
In this process, you count the number of major paired systems instead of galaxies. To do so, you count the companions that meet the criteria. Usually, this works out to be half of that of the above definition. 

>Note : It is suggested that you include a process that flags galaxies with significantly large errors so that they don't satisfy due to their large errors.

The best way is to write a function that goes to each entry and asks the necessary questions and gives you back if this passes all the criteria or not.

>Note : Maintain a dynamic list that contains the galaxies that are counted. You can use this to make sure that a galaxy is not counted twice if it appears somewhere else in the list and satisfies all the criteria with another galaxy.

You are encouraged to write your own code, for comparison to mine you can use this following code link [gals_in_pairs.py](https://github.com/AgentM-GEG/GalaxyPairs/wiki/Python-codes#galaxies-in-pairs-function-)