# REQUEST to make in Callar tracker

a request to be successfull has to made with this 2 headers

# Cookie
(omitted for security reason)

# User-Agent
User-Agent: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36"

## Get the all inventory list
https://www.cellartracker.com/classic/list.asp?Table=List

## GET a Wine
each wine is saved inside cellar tracker DB with a number 
GET HTTP/1.1 https://www.cellartracker.com/classic/wine.asp?iWine=5808199

where 5808199 is the id for the wine, **(not for the bottle)**
