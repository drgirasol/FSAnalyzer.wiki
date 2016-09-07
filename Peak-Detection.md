# Matlab Functions


http://de.mathworks.com/help/signal/ref/findpeaks.html<br>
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
http://de.mathworks.com/help/matlab/ref/mean.html<br>
**``M = mean(A)``**<br>
"Average or mean value of array"<br>
M = mean(A)<br>
Returns the mean of the elements of *A* along the first array dimension whose size does not equal 1.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/sum.html<br>
**``S = sum(A)``**<br>
"Sum of array elements"<br>
S = sum(A)<br>
Returns the sum of the elements of *A* along the first array dimension whose size does not equal 1.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/max.html<br>
**``M = max(A)``**<br>
"Largest elements in array"<br>
M = max(A)<br>
Returns the largest elements of A.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/min.html<br>
**``M = min(A)``**<br>
"Smallest elements in array"<br>
M = min(A)<br>
Returns the smallest elements of A, if *A* is a vector, then min(A) returns the smallest element of A.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/size.html<br>
**``m = size(X,dim)``**<br>
"Array dimensions"<br>
d = size(X) <br>
Returns the sizes of each dimension of array X in a vector, d, with ndims(X) elements.<br>
☻ If X is a scalar, then size(X) returns the vector [1 1]. Scalars are regarded as a 1-by-1 arrays in MATLAB®.<br>
☻ If X is a table, size(X) returns a two-element row vector consisting of the number of rows and the number of variables in the table. Variables in the table can have multiple columns, but size only counts the variables and rows.<br>
(_) = size(_,dim)<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/zeros.html<br>
**``X = zeros(sz1,...,szN)``**<br>
"Create array of all zeros"<br>
X = zeros(sz1,...,szN) <br>
Returns an sz1-by-...-by-szN array of zeros where sz1,...,szN indicate the size of each dimension. For example, zeros(2,3) returns a 2-by-3 matrix.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/sort.html<br>
**``B = sort(A) ``**<br>
"Sort array elements"<br>
B = sort(A)<br>
Sorts the elements of A in ascending order along the first array dimension whose size does not equal 1.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/find.html<br>
**``k = find(X)``**<br>
"Find indices and values of nonzero elements"<br>
k = find(X) <br>
Returns a vector containing the linear indices of each nonzero element in array *X*.<br>
<br>
<br>
http://de.mathworks.com/help/matlab/ref/inf.html<br>
**``I = Inf``**<br>
"Infinity"<br>
Inf <br>
Returns the IEEE® arithmetic representation for positive infinity. Infinity values result from operations like division by zero and overflow, which lead to results too large to represent as conventional floating-point values.<br>
<br>
<br>
# Procedure

1. detect all peaks above 150 RFU
    * (old) maximum dist between peaks, peak prominence and threshold are adjusted
    * (old) the highest peak is removed if it is "far enough" away from the median of the other peaks
2. calculation of the difference between the median RFU of all peaks, and the mean RFU of all peaks except the biggest 
    * if the difference is more than 2.5%, the biggest peak will be removed
    * this is repeated until the difference is smaller than 2.5%
3. maximum dist between peaks, peak prominence and *threshold* are adjusted `
    * its not clear why or according to what these settings are adjusted?
4. detect all peaks above *threshold* RFU
5. if the number of detected peaks is less than or equal to the expected ladder fragments (ladder file), the *threshold* will be decreased by 10 RFU and another round of peak detection is initiated.
6. if the number of detected peaks is higher than the expected ladder fragments (ladder file), the lowest peak will be removed, because the *threshold* adjustment is done until there is a minimum of one more peak than preset by the ladder file.
    * this sounds like a logical flaw. What if only the correct number of peaks are initially detected?