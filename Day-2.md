# Day 2 summary (Python file Input/output)
## John Hopkins data center:
> 1. go to this link: https://github.com/CSSEGISandData/COVID-19/tree/master/csse_covid_19_data/csse_covid_19_daily_reports
> 2. chose the day of data
> 3. go to raw data to use data sets.
> 4. Cmd-F to search for keywords.
## collecting data set:
> 1. use .csv(comma separated values)
> 2. input data lines from JHU data set into a .csv file in IDLE
## When opening a python file:
> 1. write `fileobj = open("test.csv","r")`
> 2. never leave `fileobj` open for too long
## Code to convert csv to json:
CSV = comma separated values
json = JavaScript object notation
```
fileopen = open("06-15-2020.csv","r")
delfirst = fileopen.readline() # skip over titles
lines = fileopen.readlines()
fi.close()

conflist = []
for line in lines:
    templist = line.split(",")
    pname = templist[2]
    cname = templist[3]
    date = templist[4]
    lat = templist[5]
    lon = templist[6]
    conf = int(templist[7])
    conflist.append({"pname":pname,"cname":cname,"confirmed":conf, "lat":lat, "lon": lon})

conflist.sort(key=lambda s: s['confirmed'], reverse=True)
fo = open("06-15-2020.js","w")
fo.write("data = " + str(conflist))
fo.close()
```
https://github.com/mdjhoel/summercovid/blob/master/dashboard/js/readtest.py