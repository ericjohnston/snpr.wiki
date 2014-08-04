This page is split up into three parts: Information on users, information on phenotypes and information on SNPs. The entire API is still a work-in-progress, in some way it's inconsistent so over time we'll insert some more consistent paths while keeping the old ones available.

The API returns data in the popular JSON-format, so use Python's "json"-package or Ruby's "json"-gem to read the data. If you want to have a quick overview of the resulting JSON-object you can use various online parsers, like [this JSON parser](http://json.parser.online.fr/).

Note: This page is still under construction, you may imagine one of these spinning construction-site gifs from the 90s here.

# Users & Genotypes
There are several ways to access information on a user (or a range of users).

## Get all users
Use the following call to get a list of all openSNP users: 

    http://opensnp.org/users.json

This returns an array of users. Each item of the array includes the following attributes:
* _name_: The users name
* _id_: The user ID which can be used for further calls on phenotypes and genotypes
* _genotypes_: An array on the genotyping files this user has uploaded. **Each genotype item has it's own attributes**:

1. _id_: The ID of the genotyping file
1. _filetype_: the filetype of the genotyping file, e.g. _23andme_ 
1. _download_url_: The URL where the genotyping file can be downloaded

## Get all users who share a certain SNP, example for SNP with the name rs7903146

    http://opensnp.org/snps/rs7903146.json

This returns an array which includes the genotypes of all users at this SNP. Each item in the array has two main objects:
1. _snp_: This object has three attributes: __name__, the name of the SNP, __chromosome__, the chromosome the SNP is located on, __position__, the position of the SNP, relative to the NCBI36 build of the human genome. 
2. _user_: The object includes all the users __name__, his __genotype__ at this SNP and the users __id__

### Get only a subset of these users:

    http://opensnp.org/snps/json/rs7903146/1-8.json

This will give you the genotypes for rs7903146 for the user-IDs 1 to 8. If one of the users doesn't have any genotype information available the item in the array will only have __error__ as a key. Otherwise the object will have the same items as recorded above. 

### Get only a subset of certain user(-ID)s:

    http://opensnp.org/snps/json/rs7903146/1,6,8.json

This will give you the genotypes for the same SNP for user-IDs 1, 6 and 8. The return object works analog to _Get only a subset of these users_

# SNPs & Annotation

Get all SNPedia/PLos/Mendeley-annotations for a specific SNP

    http://opensnp.org/snps/json/annotation/rs7903146.json

This returns a _snp_ object which gives basic details for a SNP and the annotation we have listed for it. The attributes of the SNP object are:
* _name_: The name of the SNP
* _chromosome_: The chromosome the SNP is located on
* _position_: The position of the SNP, relative to the NCBI36 build of the human genome
* _genotype_frequency_: A hash with genotype frequencies, as in: {"CC":869,"CT":631,"TT":142}
* _allele_frequency_: A hash with allele frequencies, as in: {"A":0,"T":915,"G":0,"C":2369}
* _annotations_: A hash which has 3 keys: _mendeley_, _plos_ and _snpedia_. The value for each hash is an array of annotation-objects. 

You can do the same thing for several SNPs:

       http://opensnp.org/snps/json/annotation/rs7903146,rs9939609.json

This will return two objects with the same attributes to above, but instead of the object being named _snp_ the object has the name of the SNP in question.

## Attributes for the _mendeley_ objects: 
* _author_: First Author of the paper
* _title_: The title of the paper
* _publication_year_: the year in which the publication was made public
* _number_of_readers_: The number of readers the publication has on Mendeley
* _open_access_: Whether the publication is published as Open Access, can be _true_ or _false_
* _url_: The URL to the publication on Mendeley
* _doi_: Either the DOI of the publication or _none_

## Attributes for the _plos_ objects:
* _author_: First Author of the paper
* _title_: The title of the paper
* _publication_date_: the data on in which the publication was released in PLOS
* _number_of_readers_: The number of readers the publication has on PLOS
* _url_: The URL to the publication
* _doi_: Either the DOI of the publication 

## Attributes for the _snpedia_ objects:
* _url_: URL to the annotation on SNPedia
* _summary_: The summary of the SNPedia annotation

# Phenotypes

## Get all phenotypes entered

    http://opensnp.org/phenotypes.json

This returns an array of all phenotypes. Each phenotype has the following attributes:
* _id_: The phenotype-ID which can be used for further calls
* _characteristic_: Which trait this phenotype asks for
* _known_variations_: An array of all the variations users have entered so far
* _number_of_users_: How many users of openSNP have entered their variation on this phenotype so far

## Get all known variations and all users sharing that phenotype for one phenotype(-ID)

    http://opensnp.org/phenotypes/json/variations/12.json

Returns extensive information about a single phenotype. The results include the following attributes:
* _id_: The ID of the phenotype
* _characteristic_: Which trait this phenotype asks for
* _description_: A longer description of this phenotype
* _known_variation_: An array of all the variations users have entered so far
* _users_: A array of users which have entered their variation and the variation they have entered. 

Each item in the users-array includes:
* _user_id_: The users ID
* _variation_: The variation this user has entered for this phenotype  

## Get all phenotypes from a specific user(-ID)

    http://opensnp.org/phenotypes/json/1.json

Returns some details on the user as well as all his phenotypic variations. The result includes:
* _user_: This object has two attributes: The _name_ of the user and the _id_ of the user
* _phenotypes_: This object is a hash which includes the name of each phenotype as key and the _phenotype_id_ and the phenotypic _variation_ of this user at the requested phenotype.   

## Get all phenotypes for a range of user-IDs

    http://opensnp.org/phenotypes/json/1-10.json

Returns an array of objects as described in **Get all phenotypes from a specific user(-ID)**. Missing phenotypes are represented by including _error_ as a key in the _phenotypes_ hash.

## Get all phenotypes for certain user(ID)s 1, 3 and 10

    http://opensnp.org/phenotypes/json/1,3,10.json

Works analogous to **Get all phenotypes for a range of user-IDs**

