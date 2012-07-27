This page is split up into three parts: Information on users, information on phenotypes and information on SNPs. The entire API is still a work-in-progress, in some way it's inconsistent so over time we'll insert some more consistent paths while keeping the old ones available.

The API returns data in the popular JSON-format, so use Python's "json"-package or Ruby's "json"-gem to read the data.

Note: This page is still under construction, you may imagine one of these spinning construction-site gifs from the 90s here.

# Users
There are several ways to access information on a user (or a range of users).

Get all users

    http://opensnp.org/users.json

Get all users who share a certain SNP, example for SNP with the name rs7903146:

    http://opensnp.org/snps/rs7903146.json

Get only a subset of these users:

    http://opensnp.org/snps/json/rs7903146/1-8.json

This will give you the genotypes for rs7903146 for the user-IDs 1 to 8.

Get only a subset of certain user(-ID)s:

    http://opensnp.org/snps/json/rs7903146/1,6,8.json

This will give you the genotypes for the same SNP for user-IDs 1, 6 and 8.

# Phenotypes

Get all phenotypes entered

    http://opensnp.org/phenotypes.json

Get all phenotypes from a specific user(-ID)

    http://opensnp.org/phenotypes/json/1.json

Get all phenotypes for a range of user-IDs

    http://opensnp.org/phenotypes/json/1-10.json

Get all phenotypes for certain user(ID)s 1, 3 and 10

    http://opensnp.org/phenotypes/json/1,3,10.json

Get all known variations and all users sharing that phenotype for one phenotype(-ID)

    http://opensnp.org/phenotypes/json/variations/12.json

# SNPs

Get all SNPedia/PLos/Mendeley-annotations for a specific SNP

    http://opensnp.org/snps/json/annotation/rs7903146.json

