# Goal
- the rate should be get new value when the rate is empty or the age of the value is 10 menuts or more than 10 minute. 
- when the item quantity is 0. negative number, or a decimal number it shold show an error 

# context 
- the file is located in src/pricing/convertPrice.ts
- the test file os located in src/pricing/convertPrice.test.ts

# Behaviour 
- when the saved rate is empty or 10 or more minutes old it should update the rate  
- the quantity should be a whole number of 1 or more 

# Limit 
- Do not add libraries 
- only change the code in the files I give in the contxt above, and ask me before changing any other file is needed
- do not add extra code because you think it is better 

# Acceptance criteria 
- get the rate, then ask 10 minutes later, the new rate should be returned  
- get the rate, then ask 9 minutes later, the rate should be what is there, No new update  
- line lineTotalIqd with 0, negative number, or decimal number throws an error 

# Checks
- you can test with fake value to check everything
- if a test fails at any point tell me what happen and ask me for next step
- test with this command npm test 