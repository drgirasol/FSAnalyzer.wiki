## Matlab Functions
<br>
<br>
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
[isempty](http://de.mathworks.com/help/matlab/ref/isempty.html)<br>
**``TF = isempty(A)``**<br>
"Determine whether array is empty"<br>
TF = isempty(A) <br>
Returns logical 1 (true) if *A* is an empty array and logical 0 (false) otherwise. An empty array has at least one dimension of size zero, for example, 0-by-0 or 0-by-5.<br>
<br>
<br>

## Procedure
1. Check user threshold for avoid using to low threshold if signalstrength is different per sample
    * ``if (maxCpeak / 1000 > userThresh) -> ckThresh = 1`` > ckThresh can be logical 0,1
    * ``threshold = ckThresh * maxCpeak / 1000 + ~ckThresh * userThresh`` > ('~' is the logical invertion in matlab language)
2. Detection of all peaks
    * Adaptive threshold is used for every file seperately or user threshold.
    * Minimum peak distance is set to 1 bp resolution calculated in [marker peak detection](https://github.com/drgirasol/FSAnalyzer/wiki/Marker-Peak-Detection/)
    * Minimum peak prominence is adjusted to gRange * 3
    * ``'WidthReference'`` is set to ``'halfheight'`` and 'w' as width of peaks in output
    * If no peaks are found entry is set to zero to avoid crashes later 
3. Check width of peaks and remove "dyeblobs" **EXPERIMENTAL**
    * If width of peak is greater than gRange * 3 it will be discarded
4. Output