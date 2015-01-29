Here we can put down all the different types of rules we expect to need for iDR4, to ensure that the code is flexible enough to be able to perform them.

Then we can create the exact sequence of rules we wish to apply!


**RULES FOR VELOCITY OFFSET**
- offsets between setups (for all stars)
- offset of radial velocity depends on the spectral type


- offsets for metallicity


**[TODO] RULES NEED TO BE ABLE TO CREATE MEDIANS, AVERAGES, ETC OF A GROUP (e.g. for BENCHMARKS) **
**I guess this means a ``homogenisation.rule.UpdateDuplicateRows`` rule**


Steps
0) Check the CNAMEs in each WG against the master list (e.g., they should have the same #rows per WG)
1) Work on each WG to ensure unique CNAMEs in each WG with the best results.
- Propagate flags from WG14. What should we do about (for example) 10000A, 10000B?
- Rules for parameters of benchmarks: median/average, etc.
- Removing skymapper stars
2) Then create rules to prefer one CNAME over another, depending on the type of star, setup, etc.
3) Combine the result rows from each WG into a single file.
