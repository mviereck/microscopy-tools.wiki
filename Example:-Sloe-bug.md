# Example: Sloe bug

[Download link for source images](https://e1.pcloud.link/publink/show?code=XZTNMYZeIWzl6fcCshE0ArsitVn3fupaxK7)

## Sloe bug #1
```
--background=enfuse
```
![--background=enfuse](https://github.com/mviereck/microscopy-tools/blob/images/bug01.jpg?raw=true)

## Sloe bug #2
```
--wavelet=p5 --darkness=w25 \
--maskwave=p20 --maskblur=s2 --masklevel=t5 \
--cutless=p10 --cutwave=p100 --cutmorph=r3,R1,Erode
```
![--wavelet=p5 --darkness=w25 --maskwave=p20 --maskblur=s2 --masklevel=t5 --cutless=p10 --cutwave=p100 --cutmorph=r3,R1,Erode
](https://github.com/mviereck/microscopy-tools/blob/images/bug02.jpg?raw=true)

## Sloe bug #3
```
--blur=s0.3,S0.6 --blur=s1,S2 --blur=s2,S3 --saturation=w25,level=no \
--maskwave=p5 --maskstat=r6,Mean --masklevel=t5 \
--cutless=p20 --cutwave=p75 --cutmorph=r3,R1,Erode \
--finalblur=s5,S2,t20
```
![--blur=s0.3,S0.6 --blur=s1,S2 --blur=s2,S3 --saturation=w25 --maskwave=p5 --maskstat=r6,Mean --masklevel=t5 --cutless=p20 --cutwave=p75 --cutmorph=r3,R1,Erode --finalblur=s5,S2,t20](https://github.com/mviereck/microscopy-tools/blob/images/bug03.jpg?raw=true)

## Sloe bug #4
```
--blur=s0.3,S0.6 --blur=s1,S2 --blur=s2,S3 --saturation=w25,level=yes \
--maskwave=p5 --maskstat=r6,Mean --masklevel=t5 \
--cutless=p20 --cutwave=p75 --cutmorph=r3,R1,Erode \
--finalblur=s5,S2,t20
```
(Same as #3, but with leveled saturation.)

![--blur=s0.3,S0.6 --blur=s1,S2 --blur=s2,S3 --saturation=w25,level=yes --maskwave=p5 --maskstat=r6,Mean --masklevel=t5 --cutless=p20 --cutwave=p75 --cutmorph=r3,R1,Erode --finalblur=s5,S2,t20
](https://github.com/mviereck/microscopy-tools/blob/images/bug04.jpg?raw=true)