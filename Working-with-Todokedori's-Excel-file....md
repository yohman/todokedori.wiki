* Data is collected every 6 months, starts with 第１期〜第１５期
* Order is Y, then X
* Change the rows labeled A-Z to numeric values from lookup table
```
=LOOKUP(B2,'Lookup TAble'!$A$2:$A$35,'Lookup TAble'!$B$2:$B$35)
{=INDEX('Lookup TAble'!$B$2:$B$35,MATCH(TRUE,EXACT(B2,'Lookup TAble'!$A$2:$A$35),0))}
```
* Add a leading "0" in front of single digit coordinates: 
```
=IF(LEN(A2)=1,CONCATENATE("0",A2),TEXT(A2,"0"))
=IF(LEN(D2)=1,CONCATENATE("0",D2),TEXT(D2,"0"))
```
* concatenate the two character X with the the two character Y
```
=CONCATENATE(F2,C2)
```