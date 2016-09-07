## Matlab Functions
<br>
<br>
http://de.mathworks.com/help/matlab/ref/size.html<br>
**``m = size(X,dim)``**<br>
"Array dimensions"<br>
d = size(X) <br>
Returns the sizes of each dimension of array X in a vector, d, with ndims(X) elements.<br>
    * If X is a scalar, then size(X) returns the vector [1 1]. Scalars are regarded as a 1-by-1 arrays in MATLAB®.<br>
    * If X is a table, size(X) returns a two-element row vector consisting of the number of rows and the number of variables in the table. Variables in the table can have multiple columns, but size only counts the variables and rows.<br>
(_) = size(_,dim)<br>
<br>
<br>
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
## Procedure