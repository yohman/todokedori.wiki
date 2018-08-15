* Data is collected every 6 months, starts with 第１期〜第１５期
* Order is Y, then X
* Change the rows labeled A-Z to numeric values from lookup table
```
=LOOKUP(C2,'Lookup TAble'!$A$2:$A$35,'Lookup TAble'!$B$2:$B$35)
```
* Add a leading "0" in front of single digit coordinates: 
```
=IF(LEN(A2)=1,CONCATENATE("0",A2),TEXT(A2,"0"))
=IF(LEN(E2)=1,CONCATENATE("0",E2),TEXT(E2,"0"))
```
* concatenate the two character X with the the two character Y