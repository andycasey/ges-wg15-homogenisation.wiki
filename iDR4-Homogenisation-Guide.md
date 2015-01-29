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
> ['/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG10_Recommended.fits',
>  '/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG11_Recommended.fits',
>  '/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG12_Recommended.fits',
>  '/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG13_Recommended.fits',
>  '/Users/arc/research/ges/homogenisation/data/GES_iDR2iDR3_WG14_Recommended.fits']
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
> Number of OK results in WG10 is 15603
> Number of OK results in WG11 is 2009
> Number of OK results in WG12 is 4991
> Number of OK results in WG13 is 126
> Number of OK results in WG14 is 0
````

**[TODO] Find out where the master CNAME list is and show how to compare the number of rows in each WG against it.**

## Creating auxiliary files 

Before we combine all the data together, we might want to create tables containing rows from different WG files. The SkyMapper stars are one example. Here's how we do that:

### Create a file with all the SkyMapper stars in it from any WGs
````
# This query will find rows that have an 'OBJECT' name starting with 'U_skm_'
skymapper_stars = iDR4.select(filter_rows="row['OBJECT'].startswith('U_skm_')")

# Let's check that we only have SkyMapper stars in this table.
print skymapper_stars["OBJECT"]
> <Column name='OBJECT' unit=None format=None description=None>
> array(['U_skm_2655_23_82', 'U_skm_2769_27_28', 'U_skm_3165_1_165',
>        'U_skm_3073_29_28', 'U_skm_3168_12_10', 'U_skm_678_13_713',
>        'U_skm_2485_13_19', 'U_skm_2485_25_16', 'U_skm_837_3_695 ',
>        'U_skm_988_1_1107', 'U_skm_837_23_718', 'U_skm_2726_26_14',
>        'U_skm_2728_5_177', 'U_skm_2617_7_181', 'U_skm_2621_7_115',
>        'U_skm_2507_22_29'], 
>       dtype='|S16')

# Now let's write the table to a FITS file:
skymapper_stars.write("iDR4_skymapper_stars.fits")
````

### Create a file with all stars from two working groups

````
# We can select rows from multiple working groups
all_stars_in_wg10_or_wg11 = iDR4.select(working_groups=["WG10", "WG11"])

# And write these rows to a new filename.
all_stars_in_wg10_or_wg11.write("all_stars_in_wg10_or_wg11.fits")
````

### Create a file with just the stars common to two working groups

````
# This query will create a table with all of the stars common to two working groups.
# Stars are defined by their CNAME, so we will match on that.

# Note that this is the same query as above, but here we are using the match_by flag
# as well.
common_stars_in_wg10_and_wg11 = iDR4.select(working_groups=["WG10", "WG11"], match_by=["CNAME"])

# And write these rows to a new filename.
common_stars_in_wg10_and_wg11.write("common_stars_in_wg10_and_wg11.fits")
````

## Delete unnecessary rows

There are a few instances where we need to remove rows from certain WG files before combining the data together. Here's how we would remove the SkyMapper stars by using a `homogenisation.rules.DeleteRowsRule`:

````
# Although SkyMapper stars are only in WG11 (or at least, should only be in WG11!), let's apply this rule to all of the WGs
delete_skymapper_stars = homogenisation.rules.DeleteRowsRule(
    apply_to=("wg10", "wg11", "wg12", "wg13", "wg14"),
    filter_rows="row['OBJECT'].startswith('U_skm_')")

# Now that we have created this rule, let's apply it to the data.
rows_affected = iDR4.apply_rule(delete_skymapper_stars) # That's it! :)
````

And here's how we would delete the benchmark spectra from everything except WG11:
````
# This rule will apply to everything except WG11
delete_benchmarks = homogenisation.rules.DeleteRowsRule(
    apply_to=("wg10", "wg12", "wg13", "wg14"),
    filter_rows="row['TARGET'] in BENCHMARKS")

# Above we just said "is the target name a benchmark?", but we need to give some information about what we consider is a benchmark. Here's how we do that:
delete_benchmarks._default_env["BENCHMARKS"] = ["Solar", "HD140283", ... ]

# Now that we have created this rule, let's apply it to the data.
rows_affected = iDR4.apply_rule(delete_benchmarks) # That's it! :)
````

## Updating columns between WG files

One of the necessary steps will be to update columns (often in some complicated way) using data from another WG results

### Propagate unique flags

The obvious example is to take the flags from WG14 and apply them to all of the other working groups. The `homogenisation.rules.UpdateColumnsRule` allows us to set where the rule should ``apply_to``, and we can set some complex rules for which columns should be updated. The ``columns`` rule here is quite complex, but it is just to ensure that we do not end up having duplicate flags.

````
# Set up the rule.
propagate_flags = homogenisation.rules.UpdateColumnsRule(
    apply_to=("WG10", "WG11", "WG12", "WG13"),
    columns={
        "TECH": "'|'.join(set(map(str.strip, [row['TO_TECH'], row['FROM_TECH']]))).strip('|')"
    },
    match_by=["CNAME"],
    apply_from="WG14")

# Apply it!
rows_affected = iDR4.apply_rule(propagate_flags)
````


### Rename cluster targets (e.g., Br 81)

````
# This rule finds stars with TARGETs that start with "Br81/" (e.g., "Br81/181171") and rename the TARGET column to just "Br81".
rename_br81_targets = homogenisation.rules.UpdateColumnsRule(
    apply_to=("wg10", "wg11", "wg12", "wg13", "wg14"),
    columns={
        "TARGET": "Br81"
    },
    filter_rows="row['TARGET'].startswith('Br81/')")

# Apply the rule!
rows_affected = iDR4.apply_rule(rename_br81_targets)
````

## Removing multiple entries for a star
Let's say we wanted to remove duplicate entries for a given star (e.g., the benchmarks). We can create a rule to 'group' stars together, sort them by some columns (e.g., S/N), then remove the duplicate rows. Here's how we would remove the duplicates from WG11:

````
# Create a rule that will group stars with the same CNAME, sort them descending by S/N ratio
# This means for duplicate CNAME rows we will keep the row with the highest S/N ratio.
remove_benchmarks = homogenisation.rules.DeleteDuplicateRowsRule(
    group_by=["CNAME"],
    sort_by=["SNR"],
    order="desc",
    apply_to=("wg11", ))

# Apply the rule!
rows_affected = iDR4.apply_rule(remove_benchmarks)
````

## Removing rows if they exist in a different WG (e.g., prefer WG11 results over WG10)

**[TODO] We will need more examples of this type of operation**
````
# Let's make a list of star CNAMEs that are in WG11
# (We will supply this information to the '_env' as before.
wg11_cnames = iDR4.select("WG11")["CNAME"]

# Create the rule, and set the 'WG11' value in the rule 'environment'
delete_stars_in_wg10_that_are_in_wg11_too = homogenisation.rules.DeleteRowsRule(
    apply_to="WG10",
    filter_rows="row['CNAME'] in WG11")
delete_stars_in_wg10_that_are_in_wg11_too._default_env["WG11"] = wg11_cnames

# Apply the rule!
rows_affected = iDR4.apply_rule(delete_stars_in_wg10_that_are_in_wg11_too)
````
## Combining the data

Once all the rules are applied, creating the combined data set and writing it to file is easy:
````
combined_results = iDR4.combine()
combined_results.write("iDR4_test_run_WG15_Recommended.fits")
````