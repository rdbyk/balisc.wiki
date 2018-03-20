### Hints for Efficient Balisc/Scilab 6.x Coding
* Use `type` instead of `typeof`, whenever possible.
* Use `nargin`, `nargout` instead of `argn`.
* Use `x==[]` instead of `isempty(x)`, whenever possible.
* Use `x<>[]` instead of `~isempty(x)`, whenever possible.
* Use `issquare` instead of `size`, whenever possible.
* Use `length(x)` instead of `size(x,'*')`, whenever possible.
* Use `x(length(x))` or `x(size(x,'*')` instead of `x($)`, whenever possible.
* Use `&&`, `||` instead of `&`, `|`, whenever possible.
* Use `~(A || B)` instead of `~A && ~B` (cf. [De Morgan's Laws](https://en.wikipedia.org/wiki/De_Morgan%27s_laws)).
* Use `~(A && B)` instead of `~A || ~B` (cf. [De Morgan's Laws](https://en.wikipedia.org/wiki/De_Morgan%27s_laws)).
* Use `execstr` instead of `evstr`, whenever possible.
* Use `tokens` instead of `strsplit`, whenever possible.
* Use `matrix(A,length(A),1)` instead of `A(:)`, whenever possible.
* Use `A.B` instead of `A("B")`, whenever possible.
* Use `ones(m,n).*.A` instead of `repmat(A,m,n)`, whenever possible.
* Use `size(x)==1` instead of `isscalar(x)`, whenever possible.
* Use `A=[]` instead of `A(:)=[]`, whenever possible.
* Use `.*` and `./` instead `*` of `/` for integer types, whenever possible.
* Use `S.x` instead of `S("x")` or `getfield("x",S)`, whenever possible.

### Predefined (and Protected) Variables Unique to Balisc
- **`%balisc`**

   - Useful to check whether it is _Balisc_, e.g. use `exists("%balisc")`.
   - Returns a single integer (e.g. `0`), which indicates the version of _Balisc_

### Functions Unique to Balisc
- **`isprotected`**, **`protect`**, **`unprotect`**

   - Provide an interface to the protection mechanism of arbitrary variables
   - They supersede `predef` and are easy to use (cf. [#420](https://github.com/rdbyk/balisc/pull/420))