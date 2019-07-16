* Data is collected every 6 months, starts with 第１期〜第１５期
* Order is Y, then X

This step may not be necessary starting 2018-10
* Change the rows labeled A-Z to numeric values from lookup table. Enter the following formula and hit **ctrl-shift-enter**
```
=INDEX('Lookup TAble'!$B$2:$B$35,MATCH(TRUE,EXACT(B2,'Lookup TAble'!$A$2:$A$35),0))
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
* copy and paste special/values to eliminate forumulas
* delete unnecessary columns. Should end up with: 
```
ID, Y, X, City, 1cm, 1cmyear, 100cm, 100cmyear, Date
```

* save as 2011-04.csv
* go to https://www.csvjson.com/csv2json
* convert to json, copy into Sublime
* add the variable name `todokedori.data["2011-04"]=`
* find all instances of `ID": [0-9]` (makes sure regex is on)
* add quotes around the ID values
* save as 2011-04.json


## For Namie data 9-14:

Open raw excel file. It should have multiple tabs at the bottom, one for each city:
- 南相馬
- 浪江町
- 富岡

Copy the columns from EW to 100cm microsieverts/hour

Insert a new sheet

Paste special, values


```
=CONCATENATE(A2,B2)

=INDEX(Lookup2!$P$5:$P$407,MATCH(TRUE,EXACT(C2,Lookup2!$M$5:$M$407),0))

=LEFT(D2,2)

=right(d2,2)
```

## For Namie data 2-8
```
=IF(LEN(A2)=1,CONCATENATE("0",A2),TEXT(A2,"0"))
=IF(LEN(C2)=1,CONCATENATE("0",C2),TEXT(C2,"0"))

=CONCATENATE(C2,E2)

=INDEX(Lookup2!$Q$5:$Q$407,MATCH(TRUE,EXACT(A2,Lookup2!$M$5:$M$407),0))

=LEFT(B2,2)
=RIGHT(B2,2)

```


