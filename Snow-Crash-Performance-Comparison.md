# Snow Crash Performance Comparison
Comparing Snow Crash performance before and after its architecture refactoring. Every fixture is parsed 1000 times. Total time, mean time and standard deviation are recorded.

> **NOTE:** This Wiki page is part of #114 

## Fixture 1 
- 175 lines, 5120 characters
- test/performance/fixtures/fixture-1.apib

### Pre-refactor

	total: 11.2356s mean: 0.0112356 +/- 0.000259528s

### Post-refactor

	total: 6.01682s mean: 0.00601682 +/- 0.00026836s

### Conclusion 
Snow Crash is **1.87x faster** after the refactor.

## Fixture 2
- 2456 lines, 61227 characters
- test/performance/fixtures/fixture-2.apib

### Pre-refactor

	total: 270.935s mean: 0.270935 +/- 0.0015481s

### Post-refactor

	total: 9.98349s mean: 0.00998349 +/- 0.000154583s

### Conclusion 
Snow Crash is **27.14x faster** after the refactor.

## Fixture 3
- 10364 lines, 367010 characters
- test/performance/fixtures/fixture-3.apib

### Pre-refactor

	total: 8880.93s mean: 8.88093 +/- 97.902s

### Post-refactor
	
	total: 272.966s mean: 0.272966 +/- 0.00145955s

### Conclusion 


---

## Results Overview

|           	| line count 	| character count 	| pre-refactor (s) 	| post-refactor (s) 	| **speed gain** 	|
|:---------:	|:----------:	|:---------------:	|:----------------:	|:-----------------:	|:--------------:	|
| fixture 1 	|     175    	|       5120      	|      11.2356     	|      6.01682      	|    **1.87x**   	|
| fixture 2 	|    2456    	|      61227      	|      270.935     	|      9.98349      	|   **27.14x**   	|
| fixture 3 	|    10364   	|      367010     	|      8880.93     	|      272.966      	|   **32.53x**   	|


> **NOTE:** Parse times are per 1000 parsings of the fixtures