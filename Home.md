########################## A G R I C U L T U R A L    M A C H I N E R Y #######################################

##### PART I: AGRICULTURAL MACHINERY 07 MARCH 2016 (YET, COMTRADE DATA FOIR 2015 ARE ABOUT 35%)  ##############

## 00. PACKAGES NEEDED.
## 01. Importing the files downloaded from UN COMTRADE
## 02. Merging the files into one R  object.
## 03. Subsetting the variables we are interested in.
## 04. Creating two files from the orginal one containing, respectively, Import and Export in order to compare them.
## 05. Merging the two dataframes.

## OPTION 01. KEEPING THE HS REFERENCE  
## 06.a. Changing some variables' name for clarity.
## 07.a. Setting the differences between Import and Export flows, per Reporting Country, Partner Country, Year, Item, etc.

## OPTION 02. ELIMINATING THE HS VERSION REFERENCE FROM THE COMMODITY CODES. GO BACK AT POINT 05. AND RUN THIS.
## H0, H1, H2, H3, H4.
## 06.b. Changing some variables' name for clarity purposes.
## 07.b. Deleting useless variables
## 08.b. Setting the differences between Import and Export flows, per Reporting Country, Partner Country, Year, Item, etc.




############## P A R T II: A G R I C U L T U R A L      M A C H I N E R Y     M A P P I N G  ##################à

## 00. Packages needed
## 01. Country names on FAO's 'map.df' file (NOT TO BE RUN)
## 02. Creating a mapping file containing data on Agricultural Machinery and a copy of the map.df file
## 03. Changing Country names in Agricultural Machinery file (UN COMTRADE names) in order to render the two files mergeable  
## 04. Creation of two files including the sum of Import and Export values (the variable could be changed) according to Reporter and Year.
## 05. Changing the name of the variables in both files in order to render them mergeable.

## OPTION 01: EXPORT
## 06.a. Creating a fao_world copy in order to work easily keping the original file 'safe and sound'.
## 07.a. Merging the two files (data & coordinates).
## 08.a. Merging data and FAOSTATgis package.
## 09.a. Preparation of the map.
## 10.a. Adding a grid and refining both map colors and legenda. 

## OPTION 2: IMPORT
## 06.b. Creating a fao_world copy in order to work easily keping the original file 'safe and sound'.
## 07.b. Merging the two files (data & coordinates).
## 08.b. Merging data and FAOSTATgis package.
## 09.b. Preparation of the map.
## 10.b. Adding a grid and refining both map colors and legenda. 




## APPENDIX SECTION:

## SUBTOTALS FORMULA
## COMPARISON DIFFERENCES
## IMPORT COMPARISON
## EXPORT COMPARISON
## PLOTTING THE SUBTOTALS FILES





################################ P A R T  I: AGRICULTURAL MACHINERY 07 MARCH 2016 (YET, COMTRADE DATA FOIR 2015 ARE ABOUT 35%) ######################

****************************************************************************************************************************
  ****************************************************************************************************************************
  ****************************************************************************************************************************  
  
  ## 00. PACKAGES NEEDED.
  install.packages("dplyr")
library(dplyr)
install.packages("reshape2")
library(reshape2)
install.packages("tidyr")
library(tidyr)
install.packages("data.table")
library(data.table)
install.packages("DataCombine")
library(DataCombine)
install.packages("car")
library(car)
install.packages("plyr")
library(plyr)



## 01. Importing the files downloaded from UN COMTRADE
Machinery01 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_1988_1990_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery02 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_1991_1992_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery03 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_1993_1994_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery04 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_1995_1996_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery05 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_1997_1999_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery06 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2000_2001_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery07 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2002_2003_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery08 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2004_2005_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery09 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2006_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery10 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2007_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery11 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2008_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery12 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2009_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery13 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2010_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery14 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2011_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery15 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2012_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery16 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2013_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery17 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2014_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)
Machinery18 <- read.csv("/home/ileeo/Scrivania/Machinery/2016.1/AM_2010_21March2016.csv", header=T, na.strings="NA", stringsAsFactors = F)



## 02. Merging the files into one R  object.
AgriculturalMachinery <- Reduce(function(...) merge(..., all=TRUE), list(
  Machinery01, Machinery02, Machinery03, Machinery04, 
  Machinery05, Machinery06, Machinery07, Machinery08, 
  Machinery09, Machinery10, Machinery11, Machinery12, 
  Machinery13, Machinery14, Machinery15, Machinery16, 
  Machinery17,  Machinery18))    



## 03. Subsetting the variables we are interested in.
AgriculturalMachinerySub <- AgriculturalMachinery[, c("Commodity.Code", "Commodity.Description", "Period", "Trade.Value", "Trade.Flow", "Reporter", "Partner")]



## 04. Creating two files from the orginal one containing, respectively, Import and Export in order to compare them.
AMImport <-subset(AgriculturalMachinerySub, Trade.Flow=="Import")
AMExport <-subset(AgriculturalMachinerySub, Trade.Flow=="Export")                 



## 05. Merging the two dataframes.
AMComp <- merge(AMImport, AMExport, by=c("Commodity.Code", "Commodity.Description", "Period", "Reporter", "Partner"), all=T)
AMComp <- AMComp[!AMComp$Partner=="World", ]     # Deleting 'World'  from partners, in order to avoid double countings.


############################################# OPTION 01. KEEPING THE HS REFERENCE  ############################.

## 06.a. Changing some variables' name for clarity.
setnames(AMComp, "Trade.Value.x", "Value.Import")
setnames(AMComp, "Trade.Flow.x", "Trade.Import")
setnames(AMComp, "Trade.Value.y", "Value.Export")
setnames(AMComp, "Trade.Flow.y", "Trade.Export")


## 07.a. Setting the differences between Import and Export flows, per Reporting Country, Partner Country, Year, Item, etc.
AMComp_NV <- mutate(AMComp,Trade.Difference = Value.Export-Value.Import) 
*****************************************************************************************************************************
  *****************************************************************************************************************************
  *****************************************************************************************************************************  
  
  ####################### OPTION 02. ELIMINATING THE HS VERSION REFERENCE FROM THE COMMODITY CODES. GO BACK AT POINT 05. AND RUN THIS #########

############################################################################# H0

AMComp$Commodity.Code <- mapvalues(AMComp$Commodity.Code, from=c(
  "H0-843210",  
  "H0-843340", 
  "H0-843610",
  "H0-843221",
  "H0-843351",
  "H0-843621",
  "H0-843229", 
  "H0-843352",
  "H0-843629",
  "H0-843230", 
  "H0-843353",
  "H0-843680",
  "H0-843240", 
  "H0-843410",
  "H0-843691",
  "H0-843280", 
  "H0-843420",
  "H0-843699",
  "H0-843290", 
  "H0-843490",
  "H0-870110",
  "H0-843311", 
  "H0-843510" ,
  "H0-870130",
  "H0-843319", 
  "H0-843590" ,
  "H0-870190"),
  to=c("843210",
       "843340", 
       "843610",
       "843221",
       "843351", 
       "843621",
       "843229",
       "843352", 
       "843629",
       "843230",
       "843353", 
       "843680",
       "843240",  
       "843410", 
       "843691",
       "843280",
       "843420", 
       "843699",
       "843290", 
       "843490",  
       "870110",
       "843311",  
       "843510",  
       "870130",
       "843319",  
       "843590",  
       "870190"))



#################################################################### H1

AMComp$Commodity.Code <- mapvalues(AMComp$Commodity.Code, from=c("H1-843210",  
                                                                 "H1-843340", 
                                                                 "H1-843610",
                                                                 "H1-843221",
                                                                 "H1-843351",
                                                                 "H1-843621",
                                                                 "H1-843229", 
                                                                 "H1-843352",
                                                                 "H1-843629",
                                                                 "H1-843230", 
                                                                 "H1-843353",
                                                                 "H1-843680",
                                                                 "H1-843240", 
                                                                 "H1-843410",
                                                                 "H1-843691",
                                                                 "H1-843280", 
                                                                 "H1-843420",
                                                                 "H1-843699",
                                                                 "H1-843290", 
                                                                 "H1-843490",
                                                                 "H1-870110",
                                                                 "H1-843311", 
                                                                 "H1-843510" ,
                                                                 "H1-870130",
                                                                 "H1-843319", 
                                                                 "H1-843590" ,
                                                                 "H1-870190"),
                                   to=c("843210",
                                        "843340", 
                                        "843610",
                                        "843221",
                                        "843351", 
                                        "843621",
                                        "843229",
                                        "843352", 
                                        "843629",
                                        "843230",
                                        "843353", 
                                        "843680",
                                        "843240",  
                                        "843410", 
                                        "843691",
                                        "843280",
                                        "843420", 
                                        "843699",
                                        "843290", 
                                        "843490",  
                                        "870110",
                                        "843311",  
                                        "843510",  
                                        "870130",
                                        "843319",  
                                        "843590",  
                                        "870190"))




########################################################## H2

AMComp$Commodity.Code <- mapvalues(AMComp$Commodity.Code, from=c("H2-843210",  
                                                                 "H2-843340", 
                                                                 "H2-843610",
                                                                 "H2-843221",
                                                                 "H2-843351",
                                                                 "H2-843621",
                                                                 "H2-843229", 
                                                                 "H2-843352",
                                                                 "H2-843629",
                                                                 "H2-843230", 
                                                                 "H2-843353",
                                                                 "H2-843680",
                                                                 "H2-843240", 
                                                                 "H2-843410",
                                                                 "H2-843691",
                                                                 "H2-843280", 
                                                                 "H2-843420",
                                                                 "H2-843699",
                                                                 "H2-843290", 
                                                                 "H2-843490",
                                                                 "H2-870110",
                                                                 "H2-843311", 
                                                                 "H2-843510" ,
                                                                 "H2-870130",
                                                                 "H2-843319", 
                                                                 "H2-843590" ,
                                                                 "H2-870190"), 
                                   to=c("843210",
                                        "843340", 
                                        "843610",
                                        "843221",
                                        "843351", 
                                        "843621",
                                        "843229",
                                        "843352", 
                                        "843629",
                                        "843230",
                                        "843353", 
                                        "843680",
                                        "843240",  
                                        "843410", 
                                        "843691",
                                        "843280",
                                        "843420", 
                                        "843699",
                                        "843290", 
                                        "843490",  
                                        "870110",
                                        "843311",  
                                        "843510",  
                                        "870130",
                                        "843319",  
                                        "843590",  
                                        "870190"))


############################################################# H3

AMComp$Commodity.Code <- mapvalues(AMComp$Commodity.Code, from=c("H3-843210",  
                                                                 "H3-843340", 
                                                                 "H3-843610",
                                                                 "H3-843221",
                                                                 "H3-843351",
                                                                 "H3-843621",
                                                                 "H3-843229", 
                                                                 "H3-843352",
                                                                 "H3-843629",
                                                                 "H3-843230", 
                                                                 "H3-843353",
                                                                 "H3-843680",
                                                                 "H3-843240", 
                                                                 "H3-843410",
                                                                 "H3-843691",
                                                                 "H3-843280", 
                                                                 "H3-843420",
                                                                 "H3-843699",
                                                                 "H3-843290", 
                                                                 "H3-843490",
                                                                 "H3-870110",
                                                                 "H3-843311", 
                                                                 "H3-843510" ,
                                                                 "H3-870130",
                                                                 "H3-843319", 
                                                                 "H3-843590" ,
                                                                 "H3-870190"),
                                   to=c("843210",
                                        "843340", 
                                        "843610",
                                        "843221",
                                        "843351", 
                                        "843621",
                                        "843229",
                                        "843352", 
                                        "843629",
                                        "843230",
                                        "843353", 
                                        "843680",
                                        "843240",  
                                        "843410", 
                                        "843691",
                                        "843280",
                                        "843420", 
                                        "843699",
                                        "843290", 
                                        "843490",  
                                        "870110",
                                        "843311",  
                                        "843510",  
                                        "870130",
                                        "843319",  
                                        "843590",  
                                        "870190"))



##################################################### H4


AMComp$Commodity.Code <- mapvalues(AMComp$Commodity.Code, from=c(
  "H4-843210",  
  "H4-843340", 
  "H4-843610",
  "H4-843221",
  "H4-843351",
  "H4-843621",
  "H4-843229", 
  "H4-843352",
  "H4-843629",
  "H4-843230", 
  "H4-843353",
  "H4-843680",
  "H4-843240", 
  "H4-843410",
  "H4-843691",
  "H4-843280", 
  "H4-843420",
  "H4-843699",
  "H4-843290", 
  "H4-843490",
  "H4-870110",
  "H4-843311", 
  "H4-843510",
  "H4-870130",
  "H4-843319", 
  "H4-843590",
  "H4-870190"),
  to=c("843210",
       "843340", 
       "843610",
       "843221",
       "843351", 
       "843621",
       "843229",
       "843352", 
       "843629",
       "843230",
       "843353", 
       "843680",
       "843240",  
       "843410", 
       "843691",
       "843280",
       "843420", 
       "843699",
       "843290", 
       "843490",  
       "870110",
       "843311",  
       "843510",  
       "870130",
       "843319",  
       "843590",  
       "870190"))

## 06.b. Changing some variables' name for clarity purposes.
setnames(AMComp, "Trade.Value.x", "Value.Import")
setnames(AMComp, "Trade.Flow.x", "Trade.Import")
setnames(AMComp, "Trade.Value.y", "Value.Export")
setnames(AMComp, "Trade.Flow.y", "Trade.Export")

## 07.b. Deleting useless variables
AMComp$Trade.Import <- NULL
AMComp$Trade.Export <- NULL

## 08.b. Setting the differences between Import and Export flows, per Reporting Country, Partner Country, Year, Item, etc.
AMComp_NV <- mutate(AMComp,Trade.Difference = Value.Export-Value.Import) 


View(AMComp_NV)








##################### P A R T II: A G R I C U L T U R A L      M A C H I N E R Y     M A P P I N G ################


## 00. Packages needed #######################################
library(rgdal)
library(rgeos)
library(maptools)
library(dplyr)
library(tidyr)
library(tmap)
library(sp)
library(plyr)
library(dplyr)
install.packages("data.table")
install.packages("ggplot2")
library(data.table)
library(gisfao)
library(sp)
install.packages("devtools")
devtools::install_github("UNFAOstatistics/gisfao")
data(fao_world)
plot(fao_world)
data(fao_world_centroids)
plot(fao_world_centroids)
data(graticule)
plot(graticule)
library(ggplot2)



## 01. Country names on FAO's 'map.df' file (NOT TO BE RUN)
"Afghanistan"                                  
"Aksai Chin"                                   
"Albania"                                     
"Algeria"                                      
"Angola"                                       
"Antarctica"                                  
"Argentina"                                 
"Armenia"                                      
"Arunachal Pradesh"                           
"Australia"                                    
"Austria"                                      
"Azerbaijan"                                  
"Bahamas"                                     
"Bangladesh"                                   
"Belarus"                                     
"Belgium"                                      
"Belize"                                       
"Benin"                                       
"Bhutan"                                      
"Bolivia"                                     
"Bosnia and Herzegovina"                      
"Botswana"                                     
"Brazil"                                       
"Brunei Darussalam"                           
"Bulgaria"                                     
"Burkina Faso"                                 
"Burundi"                                     
"Cambodia"                                     
"Cameroon"                                     
"Canada"                                      
"Central African Republic"                     
"Chad"                                         
"Chile"                                       
"China"                                        
"China/India"                                  
"Colombia"                                    
"Congo"                                        
"Costa Rica"                                   
"Croatia"                                     
"Cte d'Ivoire"                                 
"Cuba"                                         
"Cyprus"                                      
"Czech Republic"                               
"Democratic Republic of the Congo"             
"Dem People's Rep of Korea"                   
"Denmark"                                      
"Djibouti"                                     
"Dominican Republic"                          
"Ecuador"                                      
"Egypt"                                        
"El Salvador"                                 
"Equatorial Guinea"                            
"Eritrea"                                      
"Estonia"                                     
"Ethiopia"                                     
"Falkland Islands (Malvinas)"                  
"Fiji"                                        
"Finland"                                      
"France"                                       
"French Guiana"                               
"French Southern and Antarctic Territories"    
"Gabon"                                        
"Gambia"                                      
"Georgia"                                      
"Germany"                                      
"Ghana"                                       
"Greece"                                       
"Greenland"                                    
"Guatemala"                                   
"Guinea"                                       
"Guinea-Bissau"                                
"Guyana"                                      
"Haiti"                                        
"Hala'ib triangle"                             
"Honduras"                                    
"Hungary"                                      
"Iceland"                                      
"Ilemi triangle"                              
"India"                                        
"Indonesia"                                    
"Iran  (Islamic Republic of)"                 
"Iraq"                                         
"Ireland"                                      
"Israel"                                      
"Italy"                                        
"Jamaica"                                      
"Japan"                                       
"Jordan"                                       
"Kazakhstan"                                   
"Kenya"                                       
"Kuril islands"                                
"Kuwait"                                       
"Kyrgyzstan"                                  
"Lao People's Democratic Republic"             
"Latvia"                                       
"Lebanon"                                     
"Lesotho"                                      
"Liberia"                                      
"Libya"                                       
"Lithuania"                                    
"Luxembourg"                                   
"Madagascar"                                  
"Malawi"                                       
"Malaysia"                                     
"Mali"                                        
"Martinique"                                   
"Ma'tan al-Sarra"                              
"Mauritania"                                  
"Mauritius"                                   
"Mexico"                                       
"Moldova, Republic of"                        
"Mongolia"                                     
"Montenegro"                                   
"Morocco"                                     
"Mozambique"                                   
"Myanmar"                                      
"Namibia"                                     
"Nepal"                                        
"Netherlands"                                  
"New Caledonia"                               
"New Zealand"                                  
"Nicaragua"                                    
"Niger"                                       
"Nigeria"                                      
"Norway"                                       
"Oman"                                        
"Pakistan"                                     
"Panama"                                       
"Papua New Guinea"                            
"Paraguay"                                     
"Peru"                                         
"Philippines"                                 
"Poland"                                      
"Portugal"                                     
"Puerto Rico"                                 
"Qatar"                                        
"Republic of Korea"                            
"Romania"                                     
"Runion"                                       
"Russian Federation"                           
"Rwanda"                                      
"Samoa"                                        
"Saudi Arabia"                                 
"Senegal"                                     
"Serbia"                                       
"Sierra Leone"                                 
"Slovakia"                                    
"Slovenia"                                     
"Solomon Islands"                              
"Somalia"                                     
"South Africa"                                 
"South Georgia and the South Sandwich Islands" 
"South Sudan"                                 
"Spain"                                        
"Sri Lanka"                                    
"Sudan"                                       
"Suriname"                                     
"Svalbard and Jan Mayen Islands"               
"Swaziland"                                   
"Sweden"                                       
"Switzerland"                                  
"Syrian Arab Republic"                        
"Tajikistan"                                   
"Thailand"                                     
"The former Yugoslav Republic of Macedonia"   
"Timor-Leste"                                  
"Togo"                                         
"Trinidad and Tobago"                         
"Tunisia"                                      
"Turkey"                                       
"Turkmenistan"                                
"Uganda"                                       
"U.K. of Great Britain and Northern Ireland"   
"Ukraine"                                     
"United Arab Emirates"                         
"United Republic of Tanzania"                  
"United States of America"                    
"Uruguay"                                      
"Uzbekistan"                                   
"Vanuatu"                                     
"Venezuela"                                    
"Viet Nam"                                     
"West Bank"                                   
"Western Sahara"                               
"Yemen"                                        
"Zambia"                                      
"Zimbabwe" 



## 02. Creating a mapping file containing data on Agricultural Machinery and a copy of the map.df file
AMmapping <- AMComp_NV
mapCoordinates.df <- map.df



## 03. Changing Country names in Agricultural Machinery file (UN COMTRADE names) in order to render the two files mergeable  
AMmapping$Reporter <- mapvalues(AMmapping$Reporter, from=c("Bosnia Herzegovina",               
                                                           "Côte d'Ivoire",
                                                           "Czech Rep.",
                                                           "Dominican Rep.",
                                                           "Rep. of Moldova",
                                                           "Rep. of Korea",
                                                           "Solomon Isds",
                                                           "TFYR of Macedonia",
                                                           "United Kingdom",
                                                           "United Rep. of Tanzania",
                                                           "USA"),
                                to= c("Bosnia and Herzegovina",
                                      "Cte d'Ivoire",
                                      "Czech Republic",
                                      "Dominican Republic",
                                      "Moldova, Republic of",
                                      "Republic of Korea",
                                      "Solomon Islands",
                                      "The former Yugoslav Republic of Macedonia",
                                      "U.K. of Great Britain and Northern Ireland",
                                      "United Republic of Tanzania",
                                      "United States of America"))


AMmapping$Partner <- mapvalues(AMmapping$Partner, from=c("Bosnia Herzegovina",               
                                                         "Côte d'Ivoire",
                                                         "Czech Rep.",
                                                         "Dominican Rep.",
                                                         "Rep. of Moldova",
                                                         "Rep. of Korea",
                                                         "Solomon Isds",
                                                         "TFYR of Macedonia",
                                                         "United Kingdom",
                                                         "United Rep. of Tanzania",
                                                         "USA"),
                               to= c("Bosnia and Herzegovina",
                                     "Cte d'Ivoire",
                                     "Czech Republic",
                                     "Dominican Republic",
                                     "Moldova, Republic of",
                                     "Republic of Korea",
                                     "Solomon Islands",
                                     "The former Yugoslav Republic of Macedonia",
                                     "U.K. of Great Britain and Northern Ireland",
                                     "United Republic of Tanzania",
                                     "United States of America"))





## 04. Creation of two files including the sum of Import and Export values (the variable could be changed) according to Reporter and Year.
AMmapping_Imp <- aggregate(data=AMmapping, Value.Import ~ Reporter + Period, FUN=sum)    
AMmapping_Exp <- aggregate(data=AMmapping, Value.Export ~ Reporter + Period, FUN=sum)




## 05. Changing the name of the variables in both files in order to render them mergeable.

setnames(AMmapping_Imp, "Period", "Year")
setnames(AMmapping_Exp, "Period", "Year")

setnames(AMmapping_Imp, "Reporter", "ADM0_NAME")
setnames(AMmapping_Exp, "Reporter", "ADM0_NAME")

setnames(mapCoordinates.df, "Year_NA", "Year2014")


############################################# OPTION 01: EXPORT ##################################################################

## 06.a. Creating a fao_world copy in order to work easily keping the original file 'safe and sound'.
fao_world_AgrMach_Exp <- fao_world



## 07.a. Merging the two files (data & coordinates).
MappingMachinery_Exp <- merge(AMmapping_Exp, fao_world_AgrMach_Exp, by="ADM0_NAME", all=T)  



## 08.a. Merging data and FAOSTATgis package.
fao_world_AgrMach_Exp <- spTransform(fao_world_AgrMach_Exp, CRS("+proj=robin"))                               ## Assigning coordinates reference system (CRS)

fao_world_AgrMach_Exp$id <- rownames(fao_world_AgrMach_Exp@data)                                              ## Assigning row names.

map.points_Exp <- fortify(fao_world_AgrMach_Exp, region="id")                                                 ## Fortifying. 

fao_world_AgrMach_Exp.df <- merge(map.points_Exp, fao_world_AgrMach_Exp, by = "id")                               ## Merging. 

MappingMachinery_Exp <- subset(MappingMachinery_Exp, select=c(ADM0_NAME, Year, Value.Export))                 ## Subseting variables we are interested in.

MappingMachinery_Exp$Year <- paste0("Year", MappingMachinery_Exp$Year)

MappingDataset_Exp <- merge(fao_world_AgrMach_Exp.df, MappingMachinery_Exp, by="ADM0_NAME", all.x=T)

MappingDataset_Exp <- dcast(MappingDataset_Exp, ADM0_NAME    +
                              id           +
                              long         +
                              lat          +
                              order        +
                              hole         +
                              piece        +
                              group        +
                              OBJECTID     +
                              STATUS       +
                              STR_YEAR     +
                              EXP_YEAR     +
                              DISP_AREA    +
                              ADM0_CODE    +
                              UN_CODE      +
                              FAO_CODE     +
                              Shape_Leng   +
                              Shape_Area   +
                              MaxSimpTol   +
                              MinSimpTol   +
                              FAOST_CODE   +
                              RAF          +
                              LAC          +
                              RAP          +
                              REU          +
                              RNE 
                            ~ Year, value.var="Value.Export")






## 09.a. Preparation of the map.
p <- ggplot(data=MappingDataset_Exp, aes(long,lat,group=group))                                                                 

p <- p + geom_polygon(aes(fill = Year2014),colour="white",size=.1)

p <- p + xlab("Longitude")                                                                               # Assigning names to x and y axes (optional)                                                                                            
p <- p + ylab("Latitude")


space <- function(x, ...) {                                                                              # Formatting number with '000  separator.
  format(x, ..., big.mark = ",", scientific = FALSE, trim = TRUE)
}


p <- p + scale_fill_gradient(low = "white" , high='#FF0000',                                             # Assigning map colour and interval  breaks=seq(minimum value, maximum value, breaks)         
                             labels = space, limits=c(0, 9000000000), breaks=seq(0, 90000000000, 1800000000))


p



## 10.a. Adding a grid and refining both map colors and legenda. 

library(scales)
library(grid)
# Graticule
grat_robin <- spTransform(graticule, CRS("+proj=robin"))                                                  # Reprojecting graticule
grat_df_robin <- fortify(grat_robin)


p <- p + geom_path(data = grat_df_robin, aes(long, lat, group = group, fill = NULL),                     # Outlook of the grid. 
                   linetype = "solid", color = "Dim Grey", size = .5)
p <- p + geom_polygon(data = MappingDataset_Exp, aes(long,lat),fill=NA,colour="white",size = .7)
p <- p + geom_polygon(aes(fill = Year2014),colour="white",size=.2)
p <- p + scale_fill_gradient(values=c("Dim Grey","#edf8fb","#b2e2e2","#66c2a4","#2ca25f","#006d2c"))     # Legenda settings.  
p <- p + theme(legend.position = c(0.05,0.05), 
               legend.justification=c(0,0),
               legend.key.size=unit(6,'mm'),
               legend.direction = "vertical",
               legend.background=element_rect(colour=NA, fill=alpha("white", 2/3)),
               legend.text=element_text(size=12), 
               legend.title=element_text(size=12), 
               title=element_text(size=16), 
               panel.background = element_blank(), 
               plot.background = element_blank(),
               panel.grid.minor = element_blank(),
               panel.grid.major = element_blank(),
               axis.ticks = element_blank())

p <- p + guides(fill = guide_legend(title = "Agricultural Machinery - Export Value - Year: 2014",
                                    title.position = "top", 
                                    title.hjust=0))

p




############################################# OPTION 02: IMPORT ##################################################


## 06.b. Creating a fao_world copy in order to work easily keping the original file 'safe and sound'.
fao_world_AgrMach_Imp <- fao_world



## 07.b. Merging then two files (data & coordinates).
MappingMachinery_Imp <- merge(AMmapping_Imp, fao_world_AgrMach_Imp, by="ADM0_NAME", all=T)  



## 08.b. Merging data and FAOSTATgis package.
fao_world_AgrMach_Imp <- spTransform(fao_world_AgrMach_Imp, CRS("+proj=robin"))                               ## Assigning coordinates reference system (CRS)

fao_world_AgrMach_Imp$id <- rownames(fao_world_AgrMach_Imp@data)                                              ## Assigning row names.

map.points_Imp <- fortify(fao_world_AgrMach_Imp, region="id")                                                 ## Fortifying. 

fao_world_AgrMach_Imp.df <- merge(map.points_Imp, fao_world_AgrMach_Imp, by = "id")                               ## Merging. 

MappingMachinery_Imp <- subset(MappingMachinery_Imp, select=c(ADM0_NAME, Year, Value.Import))                 ## Subseting variables we are interested in.

MappingMachinery_Imp$Year <- paste0("Year", MappingMachinery_Imp$Year)

MappingDataset_Imp <- merge(fao_world_AgrMach_Imp.df, MappingMachinery_Imp, by="ADM0_NAME", all.x=T)

MappingDataset_Imp <- dcast(MappingDataset_Imp, ADM0_NAME    +
                              id           +
                              long         +
                              lat          +
                              order        +
                              hole         +
                              piece        +
                              group        +
                              OBJECTID     +
                              STATUS       +
                              STR_YEAR     +
                              EXP_YEAR     +
                              DISP_AREA    +
                              ADM0_CODE    +
                              UN_CODE      +
                              FAO_CODE     +
                              Shape_Leng   +
                              Shape_Area   +
                              MaxSimpTol   +
                              MinSimpTol   +
                              FAOST_CODE   +
                              RAF          +
                              LAC          +
                              RAP          +
                              REU          +
                              RNE 
                            ~ Year, value.var="Value.Import")




## 09.b. Preparation of the map.
p <- ggplot(data=MappingDataset_Imp, aes(long,lat,group=group))                                                                 

p <- p + geom_polygon(aes(fill = Year2014),colour="white",size=.1)

p <- p + xlab("Longitude")                                                                               # Assigning names to x and y axes (optional)                                                                                            
p <- p + ylab("Latitude")


space <- function(x, ...) {                                                                              # Formatting number with '000  separator.
  format(x, ..., big.mark = ",", scientific = FALSE, trim = TRUE)
}


p <- p + scale_fill_gradient(low = "white" , high='#FF0000',                                             # Assigning map colour and interval  breaks=seq(minimum value, maximum value, breaks)         
                             labels = space, limits=c(0, 9000000000), breaks=seq(0, 90000000000, 1800000000))


p


## 10.b. Adding a grid and refining both map colors and legenda. 

library(scales)
library(grid)
# Graticule
grat_robin <- spTransform(graticule, CRS("+proj=robin"))                                                  # Reprojecting graticule
grat_df_robin <- fortify(grat_robin)


p <- p + geom_path(data = grat_df_robin, aes(long, lat, group = group, fill = NULL),                     # Outlook of the grid. 
                   linetype = "solid", color = "Dim Grey", size = .5)
p <- p + geom_polygon(data = MappingDataset_Imp, aes(long,lat),fill=NA,colour="white",size = .7)
p <- p + geom_polygon(aes(fill = Year2014),colour="white",size=.2)
p <- p + scale_fill_gradient(values=c("Dim Grey","#edf8fb","#b2e2e2","#66c2a4","#2ca25f","#006d2c"))     # Legenda settings.  
p <- p + theme(legend.position = c(0.05,0.05), 
               legend.justification=c(0,0),
               legend.key.size=unit(6,'mm'),
               legend.direction = "vertical",
               legend.background=element_rect(colour=NA, fill=alpha("white", 2/3)),
               legend.text=element_text(size=12), 
               legend.title=element_text(size=12), 
               title=element_text(size=16), 
               panel.background = element_blank(), 
               plot.background = element_blank(),
               panel.grid.minor = element_blank(),
               panel.grid.major = element_blank(),
               axis.ticks = element_blank())

p <- p + guides(fill = guide_legend(title = "Agricultural Machinery - Import Value - Year: 2014",
                                    title.position = "top", 
                                    title.hjust=0))

p











################################################ A P P E N D I X  S E C T I O N #############################

##########################################################à SUBTOTALS FORMULA #################################
AMSubtot <- aggregate(cbind(Value.Import, Value.Export) ~ Reporter + Period, data=AMComp_NV, FUN=sum, na.rm=T)


AMSubtotDiff <- mutate(AMSubtot, 
                       Difference = Value.Import-Value.Export)

View(AMSubtotDiff)

write.table(AMComp_NV, file="AgriculturalMachinery_Extended.csv", sep=",")
write.table(AMSubtotDiff, file="AgriculturalMachinery_Subtotals.csv", sep=",")

**********************************************************************************************************************
  ################################### COMPARISON DIFFERENCES #######################################################

AMSubtotReporter <- AMSubtotDiff
setnames(AMSubtotReporter, "Difference", "Difference.Reporter")
AMSubtotReporter <- AMSubtotReporter[, c("Reporter", "Period", "Difference.Reporter")]


AMSubtotPartner <- aggregate(cbind(Value.Import, Value.Export) ~ Partner + Period, data=AMComp_NV, FUN=sum, na.rm=T)
AMSubtotPartner <- mutate(AMSubtotPartner, 
                          Difference = Value.Import-Value.Export)
setnames(AMSubtotPartner, "Difference", "Difference.Partner")
AMSubtotPartner <- AMSubtotPartner[, c("Partner", "Period", "Difference.Partner")]
View(AMSubtotPartner)

AMDifferencesComparison <- merge(AMSubtotReporter, AMSubtotPartner, by.x=c("Reporter", "Period"), by.y=c("Partner", "Period"), all=T) 
AMDifferencesComparison <- mutate(AMDifferencesComparison,
                                  Difference.ReporterMinusPartner=Difference.Reporter - Difference.Partner) 



################################################## IMPORT COMPARISON #########################################  


AMImportSubtotReporter <- AMSubtotDiff
setnames(AMImportSubtotReporter, "Value.Import", "Value.Import.Reporter")
AMImportSubtotReporter <- AMImportSubtotReporter[, c("Reporter", "Period", "Value.Import.Reporter")]


AMExportSubtotPartner <- aggregate(Value.Export ~ Partner + Period, data=AMComp_NV, FUN=sum, na.rm=T)
setnames(AMExportSubtotPartner, "Value.Export", "Value.Export.Partner")
AMExportSubtotPartner <- AMExportSubtotPartner[, c("Partner", "Period", "Value.Export.Partner")]


AMImportComparison <- merge(AMImportSubtotReporter, AMExportSubtotPartner, by.x=c("Reporter", "Period"), by.y=c("Partner", "Period"), all=T)  
AMImportComparison <- mutate(AMImportComparison,
                             Import.ReporterMinusPartner=Value.Import.Reporter - Value.Export.Partner) 



write.table(AMImportComparison, file="AM_Import.csv", sep=",")


############################################ EXPORT COMPARISON ################################################

AMExportSubtotReporter <- AMSubtotDiff
setnames(AMExportSubtotReporter, "Value.Export", "Value.Export.Reporter")
AMExportSubtotReporter <- AMExportSubtotReporter[, c("Reporter", "Period", "Value.Export.Reporter")]


AMImportSubtotPartner <- aggregate(Value.Import ~ Partner + Period, data=AMComp_NV, FUN=sum, na.rm=T)
setnames(AMImportSubtotPartner, "Value.Import", "Value.Import.Partner")
AMImportSubtotPartner <- AMImportSubtotPartner[, c("Partner", "Period", "Value.Import.Partner")]


AMExportComparison <- merge(AMExportSubtotReporter, AMImportSubtotPartner, by.x=c("Reporter", "Period"), by.y=c("Partner", "Period"), all=T)  
AMExportComparison <- mutate(AMExportComparison,
                             Export.ReporterMinusPartner=Value.Export.Reporter - Value.Import.Partner) 



**********************************************************************************************************************
qplot(Reporter, Value.Import.Partner, data=AMExportComparison, facets = . ~ Period) + geom_smooth()

plot.1 <- ggplot(AMExportComparison, aes(Reporter, Value.Export.Reporter, colour = Period)) + geom_point()
plot.1

plot.2 <- ggplot(AMExportComparison, aes(x = Reporter, y = Value.Export.Reporter))
plot.2 <- plot.2 + geom_point()
plot.2 <- plot.2 + geom_smooth()
plot.2



write.table(AMExportComparison, file="AM_Export.csv", sep=",")
######################################################################################################################

################################################# PLOTTING THE SUBTOTALS FILES #####################################


subset(AMExportComparison, "Reporter")

ggplot(AMExportComparison, aes(Reporter, Value.Export.Reporter, colour=cut))


AMRegion <- KI[, c("Country", "regioncode", "region2", "subregioncode", "subregion")]
setnames(AMRegion, "Country", "Reporter")


## Plotting IMPORTS

AMImportComparison$Reporter <- mapvalues(AMImportComparison$Reporter, from=c("Bosnia Herzegovina",               
                                                                             "Côte d'Ivoire",
                                                                             "Czech Rep.",
                                                                             "Dominican Rep.",
                                                                             "Rep. of Korea",
                                                                             "Solomon Isds",
                                                                             "TFYR of Macedonia",
                                                                             "United Kingdom",
                                                                             "United Rep. of Tanzania",
                                                                             "USA"),
                                         to= c("Bosnia and Herzegovina",
                                               "Cte d'Ivoire",
                                               "Czech Republic",
                                               "Dominican Republic",
                                               "Republic of Korea",
                                               "Solomon Islands",
                                               "The former Yugoslav Republic of Macedonia",
                                               "U.K. of Great Britain and Northern Ireland",
                                               "United Republic of Tanzania",
                                               "United States of America"))

AMImportForPlot <- merge(AMImportComparison, AMRegion, by="Reporter", all=T)



## Plot patterns Imports

qplot(Period, Value.Import.Reporter, data = AMImportForPlot, alpha = I(1/100)) + facet_grid(. ~ region2)

qplot(Period, Value.Import.Reporter, data = AMImportForPlot, log="xy", alpha = I(1/100)) + facet_grid(. ~ region2)

qplot(Period, Value.Import.Reporter, data = AMImportForPlot, log="xy") + geom_smooth(method="lm")

qplot(Period, Value.Export.Partner, data = AMImportForPlot, alpha = I(1/100)) + facet_grid(. ~ region2)

qplot(Period, Value.Export.Partner, data = AMImportForPlot, log="xy", alpha = I(1/100)) + facet_grid(. ~ region2)

## qplot(cty, hwy, data = mpg2) + facet_grid(. ~ .)
## qplot(cty, hwy, data = mpg2) + facet_grid(. ~ cyl)


* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 
    
  ## Plotting EXPORTS
  
  AMExportComparison$Reporter <- mapvalues(AMExportComparison$Reporter, from=c("Bosnia Herzegovina",               
                                                                               "Côte d'Ivoire",
                                                                               "Czech Rep.",
                                                                               "Dominican Rep.",
                                                                               "Rep. of Korea",
                                                                               "Solomon Isds",
                                                                               "TFYR of Macedonia",
                                                                               "United Kingdom",
                                                                               "United Rep. of Tanzania",
                                                                               "USA"),
                                           to= c("Bosnia and Herzegovina",
                                                 "Cte d'Ivoire",
                                                 "Czech Republic",
                                                 "Dominican Republic",
                                                 "Republic of Korea",
                                                 "Solomon Islands",
                                                 "The former Yugoslav Republic of Macedonia",
                                                 "U.K. of Great Britain and Northern Ireland",
                                                 "United Republic of Tanzania",
                                                 "United States of America"))


AMExportForPlot <- merge(AMExportComparison, AMRegion, by="Reporter", all=T)



## Plot patterns Exports

qplot(Period, Value.Export.Reporter, data = AMExportForPlot, alpha = I(1/100)) + facet_grid(. ~ region2)

qplot(Period, Value.Export.Reporter, data = AMExportForPlot, log="xy", alpha = I(1/100)) + facet_grid(. ~ region2)

qplot(Period, Value.Export.Reporter, data = AMExportForPlot, log="xy") + geom_smooth(method="lm")

qplot(Period, Value.Import.Partner, data = AMExportForPlot, alpha = I(1/100)) + facet_grid(. ~ region2)

qplot(Period, Value.Import.Partner, data = AMExportForPlot, log="xy", alpha = I(1/100)) + facet_grid(. ~ region2)


**********************************************************************************************************************
  
install.packages("ggplot2")
library(ggplot2)


qplot(Period, Reporter, data = AMSubtot, geom = c("point", "smooth"))  

qplot(Value.Import, data = AMSubtot, geom = "histogram", fill=color)  


qplot(Period, ..Reporter.., data = AMSubtot, facets = color ~ .,
      geom = "histogram", binwidth = 0.1, xlim = c(0, 1000000))

