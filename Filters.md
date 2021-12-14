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
### rainbow
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-wheel.jpg)
### grayscale
uses the output from SD+mean, and grayscales it
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-grayscale.jpg)
## brief explanation on the primary algorithms
faithful: sort colors by colors integer representation

balance: sort colors by hue when finding 5 color summary

zed: sort by z-score of colors

SD+mean: creates the 5 colors based on the mean +- multiples of the Standard Deviation of all colors in the image

plus: removes duplicates from the list of colors used to find 5 color summary

### faithful
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-faithful.jpg)
### faithful+
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-faithful+.jpg)
### balance
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-balance.jpg)
### balance+
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-balance+.jpg)
### SD+mean
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-SD+mean.jpg)
### zed
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-zed.jpg)
### zed+
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-zed+.jpg)

# K-Means color simplification

uses the k-means clustering algorithm to find n of the most prevalent color clusters
![ ](https://github.com/AnthonyMichaelTDM/Java-Image-Manipulation-Program/blob/master/Wiki-Images/BsSfa1-kmeans.jpg)