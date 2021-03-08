# How much did you missed out by not investing?
This aplication lets you look back in time and find out how much you could have earned if you had invested in a Crypto Currency.
It uses <a href="https://www.alphavantage.co/">ALPHA VANTAGE</a> API to calculate the earnings.</p>
## Formula used:
First we find out what month you would have invested, the Cryto Currency you have chosen and the physical currency you manage.
**Eg. We want to look back 5 months and compare Bitcoins using New Zealand Dollar (NZD)</p>**
We find the closing price of the Crypto Currency you selected.
**Eg. NZD 9242 for a bitcoin as of Oct 2020 (5 months back)**
We find the amount of Cryto Currency your investment would have purchased.
**Eg. By investing NZD 000 and buying a bitcoin of value NZD 9242 as of Nov 2020 (5 months back) it would have bought you 0.051969 Bitcoin**
We then start to look at every month closing price from your selected purchase date to the present.
Based on your percentage earned of a bitcoin we can find out how much you have.
**Eg. In month 4 Bitcoin increased to NZD 8923. You own 0.051969 of a Bitcoin, which is NZD 503**
We then take this number and substract it from the inital investment.
**Eg. 503 - 000 = NZD 03 earned in the first month.**
This process gets repeated for everymonth a ploted in a line graph for better comprehension.