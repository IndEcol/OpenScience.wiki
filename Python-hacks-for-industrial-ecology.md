Here is a list of productivity and accuracy-boosting Python commands and functions for various types of IE research. Please add your own!

## General commands
### Element-wise division of two arrays, where the result is automatically set to 0 if the divisor has a 0 as an entry.
The equation C = A/B, where A, B, and C are n-dimensional arrays of the same shape, / denotes the element-wise division, and the constraint that for all zero entries of B a zero should be returned works as follows:
`C = np.divide(A, B, out=np.zeros_like(B), where=B!=0) `

### 