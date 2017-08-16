**To Do**
Add links to CDC dataset documentation 
Add links to CDC Wonder API help:  https://wonder.cdc.gov/wonder/help/WONDER-API.html  
Add capability for human readable labels  
Add radio buttons behind the scenes -- so user doesn't have to use O_ parameters  
Add note about advanced options  
Add agree default to FALSE, move to end  
Add import versions  
Add note to try query with codes instead of names if the query works on the CDC Wonder web interface  

**Problems**
compare label_to_code and process_item... why doesn't Gender appear for VM_D76.M6_D76.V7 in the codebook?  
Wny doesn't this work?  
> mylist <- list(list("And By", "Ten-Year Age Groups"))  
> getData(TRUE, "Detailed Mortality", mylist)  
mylist <- list(list("Month", "2", "3")) doesn't work  
