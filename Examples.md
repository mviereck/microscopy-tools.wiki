# Examples

Collection of some option sets that gave nice results on some stacks.
 - Option `--cutless` often needs to be adjusted.

## ant
```
--wavelet=p5 --darkness=w25 --maskwave=p20 --maskblur=s2 --masklevel=t5 --cutless=p10 --cutwave=p100 --cutmorph=r2,R2,Erode
```

```
--wavelet=p5 --darkness=w25  --maskwave=p20 --maskblur=s2 --cutless=p12 --cutwave=100%
```
### ant 03
```
--wavelet=p5 \
--maskwave=p50 --maskblur=s2 --maskstat=r6,Mean --maskmorph=r4,R4,Close \
--cutless=p7 \
--finalthreshold=s0,t5 \
--bg=enfuse
```
![--wavelet=p5 --maskwave=p50 --maskblur=s2 --maskstat=r6,Mean --maskmorph=r4,R4,Close --cutless=p7 --finalthreshold=s0,t5 --bg=enfuse
](https://github.com/mviereck/microscopy-tools/blob/images/ant03.jpg?raw=true)
### ant #4
```
--wavelet=p5 --darkness=w25 \
--maskwave=p2 --maskblur=s2 --masklevel=t5 \
--cutless=p14 --cutwave=p100 --cutmorph=r1,R1,Erode
```
![--wavelet=p5 --darkness=w25 --maskwave=p2 --maskblur=s2 --masklevel=t5 --cutless=p14 --cutwave=p100 --cutmorph=r1,R1,Erode](https://github.com/mviereck/microscopy-tools/blob/images/ant04.jpg?raw=true)