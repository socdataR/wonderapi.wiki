### Background  

There are three ways to get data from the CDC:  

1. Downloadable files ([for example](https://www.cdc.gov/nchs/data_access/vitalstatsonline.htm))  
2. [Wonder web application](https://wonder.cdc.gov/)  
3. [Wonder API](https://wonder.cdc.gov/wonder/help/WONDER-API.html)  x 
  
The data available in each is not identical. Geographical data is only available through the [Wonder web application](https://wonder.cdc.gov/), where it is suppressed in some cases for purposes of anonymity. It is not available through the API (see "More about WONDER API queries" [here](https://wonder.cdc.gov/wonder/help/WONDER-API.html) for more info), nor the downloadable files.  

There are many variables (such as paternity variables) in the downloadable files that are _not_ available through web application nor the Wonder API.

The [wondr](https://github.com/hrbrmstr/wondr) package makes life a little easier but does not remove the challenge of setting up the queries, and the documentation is very scant. The API queries closely match the web application, so understanding it is key to understanding how to set up a query.  

### Basic Structure of the Package (draft)

![flowchart](https://github.com/socdataR/natality/blob/develop/natalityflow/natalityflow.001.jpeg)
