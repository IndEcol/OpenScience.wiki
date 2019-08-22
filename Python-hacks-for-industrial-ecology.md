Here is a list of productivity and accuracy-boosting Python commands and functions for various types of IE research. Please add your own!

## General commands
### Element-wise division of two arrays, where the result is automatically set to 0 if the divisor has a 0 as an entry.
The equation C = A/B, where A, B, and C are n-dimensional arrays of the same shape, / denotes the element-wise division, and the constraint that for all zero entries of B a zero should be returned works as follows: 

`C = np.divide(A, B, out=np.zeros_like(B), where=B!=0) `

### np.einsum - Element-wise multiplication, summation, and reordering of dimensions. White magic!
The numpy implementation of the Einstein sum convention is a very powerful and versatile function that can save a lot of time and hassle. It works for any number of dimensions and can accept and return any order of indices.
Example: Suppose you have an in-use stock of passenger vehicles S broken down by year t, age-cohort c, region r, and vehicle segment: S = S(t,c,r,s). You want to calculate the total energy consumption of operating the vehicle fleet E with a full breakdown on time, region, and segment but not for age-cohorts (E=E(t,r,s)), and your additional information is the annual kilometrage K as function of time and region (K = K(t,r)), and the age-cohort and segment-specific energy consumption e = e(c,s).
The mathematical equations is E(t,r,s) = Sum(c) {S(t,c,r,s)*K(t,r)*e(c,s)}
Now, program this in Excel!
Using np.einsum in Python, the result is just

`E = np.einsum('trcs,tr,cs->trs',S,K,e)`

You want an age-cohort but no segment breakdown E_a(t,c,r)? No problem:

`E_a = np.einsum('trcs,tr,cs->tcr',S,K,e)`

(Note how the summation string was changed. You want the result to have the shape rtc instead? No problem:

`E_a = np.einsum('trcs,tr,cs->rtc',S,K,e)`