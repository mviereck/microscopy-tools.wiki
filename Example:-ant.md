# Example: ant

Collection of some option sets that gave nice results on some stackshots of an ant that might be reused for other stackshots.
 - Option `--cutless` needs to be adjusted for different stacks.
 - The radius of `--cutmorph=r3,R1,Erode` often needs to be adjusted.
 - Option `--darkness=w25` sometimes needs to be adjusted.

## ant

The following examples are fused from a stack of 60 single images. [Download cropped ant stack](https://github.com/mviereck/microscopy-tools/raw/images/stackexample_ant.7z)

### ant #1
```
--background=enfuse
```
![--background=enfuse](https://github.com/mviereck/microscopy-tools/raw/images/ant01.jpg)

----------------

### ant #2
```
--wavelet=p5 --darkness=w25 \
--maskwave=p20 --maskblur=s2 --masklevel=t5 \
--cutless=p10 --cutwave=p100 --cutmorph=r3,R1,Erode
```
![--wavelet=p5 --darkness=w25 --maskwave=p20 --maskblur=s2 --masklevel=t5 --cutless=p10 --cutwave=p100 --cutmorph=r3,R1,Erode](https://github.com/mviereck/microscopy-tools/raw/images/ant02.jpg)

------------

### ant #3
```
--wavelet=p5 \
--maskwave=p50 --maskblur=s2 --maskstat=r6,Mean --maskmorph=r4,R4,Close \
--cutless=p7 \
--finalthreshold=s0,t5 \
--bg=enfuse
```
![--wavelet=p5 --maskwave=p50 --maskblur=s2 --maskstat=r6,Mean --maskmorph=r4,R4,Close --cutless=p7 --finalthreshold=s0,t5 --bg=enfuse
](https://github.com/mviereck/microscopy-tools/blob/images/ant03.jpg?raw=true)

----------

### ant #4
```
--wavelet=p5 --darkness=w25 \
--maskwave=p2 --maskblur=s2 --masklevel=t5 \
--cutless=p14 --cutwave=p100 --cutmorph=r1,R1,Erode
```
![--wavelet=p5 --darkness=w25 --maskwave=p2 --maskblur=s2 --masklevel=t5 --cutless=p14 --cutwave=p100 --cutmorph=r1,R1,Erode](https://github.com/mviereck/microscopy-tools/blob/images/ant04.jpg?raw=true)

-----------

### ant #5
```
--blur=s0.3,S0.6 --blur=s1,S2 --blur=s2,S3 --darkness=w25 \
--maskmorph=r2,R2,Close --maskblur=s2 --masklevel=t5 \
--cutless=p20 --cutwave=p75 --cutblur=s2 --cutmorph=r3,R1,Erode \
--finalblur2=r10,R1,t45
```
![--blur=s0.3,S0.6 --blur=s1,S2 --blur=s2,S3 --darkness=w25 \
--maskmorph=r2,R2,Close --maskblur=s2 --masklevel=t5 \
--cutless=p20 --cutwave=p75 --cutblur=s2 --cutmorph=r3,R1,Erode \
--finalblur2=r10,R1,t45](https://github.com/mviereck/microscopy-tools/blob/images/ant05.jpg?raw=true)