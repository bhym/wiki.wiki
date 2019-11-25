Function that returns the number of hours of daylight with arguments of latitude and day of the year(number between 1-356) (from [here](https://www.sciencedirect.com/science/article/pii/030438009400034F)):

```
Daylight(latitude,day){
    P = asin(0.39795 * cos(0.2163108 + 2 * atan(0.9671396 * tan(.00860 * (day - 186)))))
    pi = math.pi
    daylightamount = 24 - (24 / pi) * acos(
                                           (sin((0.8333 * pi / 180) + sin(latitude * pi / 180) * sin(P)) /
                                           (cos(latitude * pi / 180) * cos(P)))
                                          )
return(daylightamount)}
```