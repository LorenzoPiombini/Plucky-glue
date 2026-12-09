# REQUEST to make in Callar tracker

a request to be successfull has to made with this 2 headers

# Cookie
Cookie: _gcl_au=1.1.1148870903.1796777547; _ga=GA1.1.1656521094.1796777547; _fbp=fb.1.1796777546884.484361207862977453; KP_UIDz-ssn=01d5Xh8tjCz15zzYRrcpk3tWDCwwhzprnuUdEQNw4LhsPxXiwPVDqqgsAS69Of4kp4nNFRjHdEN8gi2db9XX17i9R8PcUikCEPO8WfFRT4Jh8kmO3t6fcYVkZbM2hU0H3c74COzlXA2shN1v1KkypP3dH6yUIVq7GVYz57c7MRVuF3CoiemsZ0emI; KP_UIDz=01d5Xh8tjCz15zzYRrcpk3tWDCwwhzprnuUdEQNw4LhsPxXiwPVDqqgsAS69Of4kp4nNFRjHdEN8gi2db9XX17i9R8PcUikCEPO8WfFRT4Jh8kmO3t6fcYVkZbM2hU0H3c74COzlXA2shN1v1KkypP3dH6yUIVq7GVYz57c7MRVuF3CoiemsZ0emI; _ctv=20261209.c100063a263fe0a4b08c5f1c18605164b63efc9495e858ff2cc79c135a150085; _ga_DL6J2RSYTV=GS2.1.s1796777546$o1$g1$t1796777781$j60$l0$h0; aws-waf-token=6596a872-4a7c-4c8f-b48c-cd94b0b559c2:EQoAjRBqJbmHNQAA:PgQ296lRhJSlKsLAC125O9YkUvWOoifeSB2ya7dBVEaBHn/rk/zWe9bdWfq5MKA0C8JgZQOTZ9XpXZPangPYQhR/isd0/1Z6mk72FqDIDTMfrUPiwgjD1/xWvyw+9snA0n0mwQgbDbHW/jvDIRF9Ii1hsHq0WQFklTcyt3F5C/UOoij70yyupNn3q6ZvBNvHN02GIsUYsIuWX0UBJAXZNl03k0jLqsfBpgwhUeJQAOlXb193CFEKPCzb3IfOcHxZu/HgogcxP+828OJ/eXqBuWZRkTqvUZLJa3lsJl5CHrKBWhF7GVqbpOUZnBeyCMFfDPF+46xVWyCcDpzI2bNH/8TODYmclyPvdltX0f4cfU78kUo6ontmU7tk6EXH/52v+zTas3IAtF0Z85cvfB13NwzDcpz2ruJou40NrBrgpD7kmA==; PWHash=6567c00ba3c7122800b3589eb15f5460; User=Pluckemin+Inn"  
# User-Agent
 User-Agent: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36"

## Get the all inventory list
https://www.cellartracker.com/classic/list.asp?Table=List

## GET a Wine
each wine is saved inside cellar tracker DB with a number 
GET HTTP/1.1 https://www.cellartracker.com/classic/wine.asp?iWine=5808199

where 5808199 is the id for the wine, **(not for the bottle)**
