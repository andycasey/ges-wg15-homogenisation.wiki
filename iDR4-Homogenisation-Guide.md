On this page we will walk through the steps required to produce a final homogenisation file. 


## Creating the initial data release

Let's create a data release. This data release will contain all the information from the Working Group (WG) leads. Later on we will update columns, delete rows, and combine the WG information together to form a final data release. Here's how we create an initial data release:

````
# The name of this code package is just 'homogenisation'
import homogenisation

iDR4 = homogenisation.DataRelease(version="iDR4 test run")
````

Now let's load some recommended results from the WG leads.

## Loading in the Working Group results
````
from glob import glob # This just makes it easy to find files.

WG_filenames = glob("GES_*_WG*_Recommended.fits")
````

The variable `WG_filenames` now contains a list of all the WG files.
````
print WG_filenames

['/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG10_Recommended.fits',
'/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG11_Recommended.fits',
'/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG12_Recommended.fits',
'/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG13_Recommended.fits',
'/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG14_Recommended.fits']
````

Let's ingest them into our data release and perform some basic validation checks on the data:
````
iDR4.ingest(WG_filenames)
````

## Checking the data

This code allows you to delete rows, update columns with fancy rules, as well as select and combine data together in complex ways. Before we do any of that, we might want to do some counts on the number of valid results. Here's how we could count for the number of "reasonable" results in a given WG:

````
for wg in ("WG10", "WG11", "WG12", "WG13", "WG14"):
    reasonable_results = iDR4.select(working_groups=[wg], filter_rows="200000 > row['TEFF'] > 2000")
    print("Number of OK results in {0} is {1}".format(wg, len(reasonable_results)))
````

Returns:
````
Number of OK results in WG10 is 15603
Number of OK results in WG11 is 2009
Number of OK results in WG12 is 4991
Number of OK results in WG13 is 126
Number of OK results in WG14 is 0
````

**[TODO] Find out where the master CNAME list is and show how to compare the number of rows in each WG against it.**

## Creating auxiliary files 

Before we combine all the data together, we might want to create tables containing rows from different WG files. The SkyMapper stars are one example. Here's how we do that:

### Find all SkyMapper stars in the data release and write them to a FITS file:
````
# This query will find rows that have an 'OBJECT' name starting with 'U_skm_'
In [14]: skymapper_stars = iDR4.select(filter_rows="row['OBJECT'].startswith('U_skm_')")

# Let's check that we only have SkyMapper stars in this table.
In [15]: skymapper_stars["OBJECT"]
Out[15]: 
<Column name='OBJECT' unit=None format=None description=None>
array(['U_skm_2655_23_82', 'U_skm_2769_27_28', 'U_skm_3165_1_165',
       'U_skm_3073_29_28', 'U_skm_3168_12_10', 'U_skm_678_13_713',
       'U_skm_2485_13_19', 'U_skm_2485_25_16', 'U_skm_837_3_695 ',
       'U_skm_988_1_1107', 'U_skm_837_23_718', 'U_skm_2726_26_14',
       'U_skm_2728_5_177', 'U_skm_2617_7_181', 'U_skm_2621_7_115',
       'U_skm_2507_22_29'], 
      dtype='|S16')

# Now let's write the table to a FITS file:
In [16]: skymapper_stars.write("iDR4_skymapper_stars.fits")
````

