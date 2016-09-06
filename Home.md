Welcome to the FSAnalyzer wiki!

# Peak Detection

* detect all peaks above 150 RFU
old
* maximum dist between peaks, peak prominence and threshold are adjusted
** the highest peak is removed if it is "far enough" away from the median of the other peaks
new
* calculation of the difference between the median RFU of all peaks, and the mean of all peaks except the biggest 
** if the difference is more than 2.5%, the biggest peak will be removed
** this is repeated until the difference is smaller than 2.5%
* maximum dist between peaks, peak prominence and ****************threshold**************** are adjusted `
** its not clear why or according to what these settings are adjusted?
* detect all peaks above ****************threshold**************** RFU
* if the number of detected peaks is less than or equal to the expected ladder fragments (ladder file), the ****************threshold**************** will be decreased by 10 RFU and another round of peak detection is initiated.
* if the number of detected peaks is higher than the expected ladder fragments (ladder file), the lowest peak will be removed, because the ****************threshold**************** adjustment is done until there is a minimum of one more peak than preset by the ladder file.
** this sounds like a logical flaw. What if only the correct number of peaks are initially detected?