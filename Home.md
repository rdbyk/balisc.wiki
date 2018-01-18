### Tips for Efficient Balisc/Scilab 6.x Coding
* Use `type` instead of `typeof`, whenever possible.
* Use `nargin`, `nargout` instead of `argn`.
* Use `x==[]` instead of `isempty(x)`, whenever possible.
* Use `x<>[]` instead of `~isempty(x)`, whenever possible.
* Use `issquare` instead of `size`, whenever possible.
* Use `length(x)` instead of `size(x,'*')`, whenever possible.
* Use `x(length(x))` or `x(size(x,'*')` instead of `x($)`, whenever possible.
* Use `&&`, `||` instead of `&`, `|`, whenever possible.
