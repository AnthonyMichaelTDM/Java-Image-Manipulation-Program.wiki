note, all demo's on this page show the respective filter applied to this image:
![wolf](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1.jpg)

# Edge Detection
### algorithm 1
tolerance of 10:

![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-edge-1.jpg)
### algorithm 2
tolerance of 10:

![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-edge-2.jpg)
### algorithm 3
auto-tolerance enabled, grayscale output disabled

![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-bolden.jpg)
# Brighten / Darken image
### brighten
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-bright.jpg)
### darken
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-dark.jpg)
# Simplify Colors
this filter can have wildly different results depending on the input image
### wheely balanced
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-wheel.jpg)
### grayscale
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-wheel-grayscale.jpg)
## brief explanation on the 4 faithful plus and balance filters
faithful : sort colors by colors integer representation
balance : sort colors by hue when finding 5 color summary
plus : removes duplicates from list of colors used to find 5 color summary
### faithful
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-faithful.jpg)
### faithful+
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-faithful+.jpg)
### balance
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-faithful-balance.jpg)
### balance+
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-faithful-balance+.jpg)