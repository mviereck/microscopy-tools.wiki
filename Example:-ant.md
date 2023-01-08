# Example: ant

[Download link for source images](https://github.com/mviereck/microscopy-tools/raw/images/stackexample_ant.7z)

## ant #1
```
--background=enfuse
```
![--background=enfuse](https://github.com/mviereck/microscopy-tools/raw/images/ant01.jpg)

## ant #2
```
--wavelet=p5 --darkness=w25 \
--maskwave=p20 --maskblur=s2 --masklevel=t5 \
--cutless=p10 --cutwave=p100 --cutmorph=r3,R1,Erode
```
![--wavelet=p5 --darkness=w25 --maskwave=p20 --maskblur=s2 --masklevel=t5 --cutless=p10 --cutwave=p100 --cutmorph=r3,R1,Erode](https://github.com/mviereck/microscopy-tools/raw/images/ant02.jpg)

## ant #3
```
--wavelet=p5 \
--maskwave=p50 --maskblur=s2 --maskstat=r6,Mean --maskmorph=r4,R4,Close --masklevel=off \
--cutless=p7 \
--finalthreshold=s0,t5 \
--bg=enfuse
```
![--wavelet=p5 --maskwave=p50 --maskblur=s2 --maskstat=r6,Mean --maskmorph=r4,R4,Close --cutless=p7 --finalthreshold=s0,t5 --bg=enfuse
](https://github.com/mviereck/microscopy-tools/blob/images/ant03.jpg?raw=true)

## ant #4
```
--wavelet=p5 --darkness=w25 \
--maskwave=p2 --maskblur=s2 --masklevel=t5 \
--cutless=p14 --cutwave=p100 --cutmorph=r1,R1,Erode
```
![--wavelet=p5 --darkness=w25 --maskwave=p2 --maskblur=s2 --masklevel=t5 --cutless=p14 --cutwave=p100 --cutmorph=r1,R1,Erode](https://github.com/mviereck/microscopy-tools/blob/images/ant04.jpg?raw=true)

## ant #5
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

## ant #6
```
--fft=r11,R13,s5,p0 --darkness=w25 \
--maskmorph=r5,R5,Close --maskblur=s3 --maskwave=p100 --masklevel=t5 \
--cutless=p23 --cutwave=p100 \
--finalblur=s5,S2,t50
```
![--fft=r11,R13,s5,p0 --darkness=w25 --maskmorph=r5,R5,Close --maskblur=s3 --maskwave=p100 --masklevel=t5 --cutless=p23 --cutwave=p100 --finalblur=s5,S2,t50](https://github.com/mviereck/microscopy-tools/blob/images/211cbf_50e9d5--fft=r11,R13,s5,p0--darkness=w25--maskmorph=r5,R5,Close--maskblur=s3--maskwave=p100--masklevel=t5--cutless=p23--cutwave=p100--finalblur=s5,S2,t50.result.jpg?raw=true)