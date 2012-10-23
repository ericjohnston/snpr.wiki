This page documents what each rake-task does (for internal reference).


```rake genotypes:update```  
    Iterates over all Genotype-files, creates md5sum and stores in the database-field for that genotype

```rake snpedia:clean```  
    Old - used to fix bug in the SNPedia parsing results with results having unnecessary "}"

```rake snpedia:update```  
    Resets all SNPedia-entries - sets SNPedia-time-parsed for all SNPs to a point in the past, deletes SNPedia-entry

```rake papers:update```  
    Manually update Mendeley, SNPedia, PLoS-annotation for all SNPs

```rake frequencies:update```    
    Manually update allele-frequencies for all SNPs

```rake phenotypes:update_known_phenotypes```    
    Old - used to fix empty/unused variations in known_phenotypes-array for all phenotypes, now handled automatically

```rake newsletter:send```  
    Used to send newsletter to all users. Maybe used once or twice. Remember to change the text of the newsletter in ```views/user_mail/newsletter.text.erb```.
