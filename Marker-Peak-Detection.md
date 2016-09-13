# Matlab Functions


[findpeaks](http://de.mathworks.com/help/signal/ref/findpeaks.html)<br>
**``[pks,locs,w,p] = findpeaks(data)``**<br>
"Find Local Maxima"<br>
<br>
Possible output:<br>
*pks*<br>
Returns a vector with the local maxima (peaks) of the input signal vector, *data*. A local peak is a data sample that is either larger than its two neighboring samples or is equal to Inf. Non-Inf signal endpoints are excluded. If a peak is flat, the function returns only the point with the lowest index.<br><br>
*locs*<br>
additionally returns the indices at which the peaks occur.<br><br>
*w*<br>
Width of peaks<br><br>
*p*<br>
Prominence of peaks<br>
<br>
**``[___] = findpeaks(___,Name,Value)``**<br>
Specifies options using name-value pair arguments in addition to any of the input arguments in previous syntaxes.<br>
<br>
Used arguments:<br>
*'MinPeakHeight'* aka threshold<br>
*'MinPeakDistance'* aka grouping range<br>
*'MinPeakProminence'* aka minimum height of a peak to be detected<br>
<br>
<br>
[mean](http://de.mathworks.com/help/matlab/ref/mean.html)<br>
**``M = mean(A)``**<br>
"Average or mean value of array"<br>
M = mean(A)<br>
Returns the mean of the elements of *A* along the first array dimension whose size does not equal 1.<br>
<br>
<br>
[sum](http://de.mathworks.com/help/matlab/ref/sum.html)<br>
**``S = sum(A)``**<br>
"Sum of array elements"<br>
S = sum(A)<br>
Returns the sum of the elements of *A* along the first array dimension whose size does not equal 1.<br>
<br>
<br>
[max](http://de.mathworks.com/help/matlab/ref/max.html)<br>
**``M = max(A)``**<br>
"Largest elements in array"<br>
M = max(A)<br>
Returns the largest elements of A.<br>
<br>
<br>
[min](http://de.mathworks.com/help/matlab/ref/min.html)<br>
**``M = min(A)``**<br>
"Smallest elements in array"<br>
M = min(A)<br>
Returns the smallest elements of A, if *A* is a vector, then min(A) returns the smallest element of A.<br>
<br>
<br>
[size](http://de.mathworks.com/help/matlab/ref/size.html)<br>
**``m = size(X,dim)``**<br>
"Array dimensions"<br>
d = size(X) <br>
Returns the sizes of each dimension of array X in a vector, d, with ndims(X) elements.<br>
    * If X is a scalar, then size(X) returns the vector [1 1]. Scalars are regarded as a 1-by-1 arrays in MATLAB®.<br>
    * If X is a table, size(X) returns a two-element row vector consisting of the number of rows and the number of variables in the table. Variables in the table can have multiple columns, but size only counts the variables and rows.<br>
(_) = size(_,dim)<br>
<br>
<br>
[zeros](http://de.mathworks.com/help/matlab/ref/zeros.html)<br>
**``X = zeros(sz1,...,szN)``**<br>
"Create array of all zeros"<br>
X = zeros(sz1,...,szN) <br>
Returns an sz1-by-...-by-szN array of zeros where sz1,...,szN indicate the size of each dimension. For example, zeros(2,3) returns a 2-by-3 matrix.<br>
<br>
<br>
[sort](http://de.mathworks.com/help/matlab/ref/sort.html)<br>
**``B = sort(A) ``**<br>
"Sort array elements"<br>
B = sort(A)<br>
Sorts the elements of A in ascending order along the first array dimension whose size does not equal 1.<br>
<br>
<br>
[find](http://de.mathworks.com/help/matlab/ref/find.html)<br>
**``k = find(X)``**<br>
"Find indices and values of nonzero elements"<br>
k = find(X) <br>
Returns a vector containing the linear indices of each nonzero element in array *X*.<br>
<br>
<br>
[Inf](http://de.mathworks.com/help/matlab/ref/inf.html)<br>
**``I = Inf``**<br>
"Infinity"<br>
Inf <br>
Returns the IEEE® arithmetic representation for positive infinity. Infinity values result from operations like division by zero and overflow, which lead to results too large to represent as conventional floating-point values.<br>
<br>
<br>
## Procedure
1. Detection of all peaks
    * Basis threshold of 150 RFU is used, this is a fixed value.
2. Calculation of 'MinPeakDistance' aka grouping range for each file
    * The minimum amount of datapoints that must lay between two different peaks on the x-axis
3. Detection of all peaks
    * Basis threshold of 150 RFU is used, this is a fixed value.
    * grouping range according to calculated value for each file seperately is applied <br>``gRange = (locs(n)-locs(1)) / (ladderfragmentsize(n) - ladderfragmentsize(1))``
4. Check for quality of signal
    * Difference between the sum of all peaks, and the sum of all peaks except the strongest is calculated
    * Percentual difference of both values is calculated, if the value is higher than 5 % the strongest peak will be removed
5. Calculating adaptive threshold
    * Initialize a matrix X*X with 'X = amount of peaks' for each file
    * Subtraction of y-axis coordinate of every peak with each other
    * Addition of every row in matrix
    * Sorting ROWsum by size and cut off negative values
          * Negative values represent peaks that have a huge negative difference in height compared to other peaks > strong peaks have a negative height value when subtracted from lower peaks ("The stronger peaks)
          * Positive values represent peaks that have a huge positive difference in height compared to other peaks > low peaks have a positive height value when subtracted from stronger peaks ("The lower peaks")
    * Calculating derivative of posROWsum and locating local minimum > maximum of the antiderivative ("The strongest peak among low peaks")
    * The lowest peak will be compared to 300 RFU (double of basis threshold, this is a bit random and is actually 500 in compiled v0.9 and earlier, but a low enough value while noticeable above the basis threshold is needed for being able to adapt a new threshold), if it is lower than 300 RFU, the new threshold will be defined as ``threshold = maxLowerPeak + offset`` offset is a fixed value at 50, otherwise the userdefined value from the GUI will be used as new threshold
6. Detection of all peaks
    * Adaptive threshold is used for every file seperately.
    * Minimum peak prominence is adjusted to the same value as the threshold
    * new grouping range calculation: the smallest possible gap between two detectable fragments, (e.g. LIZ500: 10 bp) is divided by 3, multiplied by 2 and multiplied with the previously calculated grouping range for 1 bp
    * If the amount of detected peaks is lower or equal to fragmentcount in the size standard the adaptive threshold will be lowered by 10 Units and the detection rerunned
    * If the amount of detected peaks is equal or higher a check for quality as described in [4.] is done but with tolerance of 2.5%. If the check leads to a value below 2.5 % the analysis is finished, otherwise peaks will be removed till it's below 2.5% or the amount of peaks reaches the amount of fragmentcount. When the first check passes with below 2.5% the lowest peak will be removed, if no strong peak has been removed and the amount of found peaks is higher than fragmentcount. Possibly not the lowest, but the most left (lowest x-axis value) peak should be excluded assuming the signal quality ascends from left(first part of sample to pass the detector) to right.