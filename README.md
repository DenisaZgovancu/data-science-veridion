# README



**Part 1: The match.**

\*\*Sample:\*\* It is a coverage and difficulty sample (by information and country). I started with 100 licensees, grouped by how much information each has (0, 1 or 2 fields filled). I wanted the final output to be around 25% so I decided to get initially 30 so I have enough room to eliminate. I allocated them proportionally by information level, then by country inside each level - sometimes round up/down.

After I knew the number needed for each combination, I hand-picked inside each slot to cover different types: big and old, small, young, bank, brand, institute, group clusters and odd legal suffixes.

After checking where I could find information I kept 25 (but in the final output I eliminated one more because it had 0 turnover - so 24)



**Part 2: The estimate.**

**Route:** Quant. One Random Forest per target (log turnover, employees), trained on FY2024 financial filings joined to the company register on fiscal code. I selected a sample from this data with more weight on large and very large companies to match the size of companies I plan to predict in the end.

I choose this because I am familiar with machine learning and is the easiest one to scale if you are able to find the important features and hyperparameters.



**What you get:** For each company: an estimate plus a range built from the model's errors on a held-out 20%. Features are age, activity division, legal form, settlement type and web presence, because I assumed it will be easy to find them with the initial data for foreign companies too.

Turnover is in RON (I decided to keep for output as well, but can be converted in excel), FY2024.

Age is as of 2026, while the model learned on 2024 - I debated if I should choose the same year, but decided to keep 2026 because the model learns age, not year.

But this is an important note to make.



**Part 3: The call.**

**Would I ship it? No**

* The models barely beat a dummy model
* Training is almost all micro firms >90% have under 10 employees, 99% are limited companies, and 99.5% have no web flag
* The foreign companies are mostly large and foreign. Three Siemens entities get about 400-650k RON and a few employees, because the model cannot see size
* Resampling toward large firms cut the error on Large, but doubled it on Small and Medium. I used it because the licensees are large. The error on Large is still about 1.6M RON
* What I would do next: add more features, use full caen (not just first 2 digits), use other combinations of samples -> but all those will still not resolve the main problem: the range of employees and turnover for the Romanian data is still much smaller than many of the final companies. The best excercise is to try with the data from other countries like uk, de, usa etc



**Part 4: The room.'**

The companies lies reveals two possible opportunities:

1. Group level negotiations: there are ten Siemens entities across multiple countries -> instead of treating each entity as an independent buyer, you can negotiate a shared contract
2. Customer list consolidation: More than 10% of the companies in my sample were no longer operating. The sample was not selected based on company status, so this could indicate that the actual customer list is more compact than it appears. Checking which companies are still active could help get a clearer picture of the customer base.



**Part 5: The register.**

The dataset contains the same features used for training, so the model can make predictions for all companies that meet the initial data-cleaning criteria.

Starting with 4,116,148 companies, I eliminated 2,027 (0.05%) with missing values, 2,365 (0.06%) without a locality, and 286,434 (\~7%) duplicate CUIs, resulting in 3,825,322 companies (\~93% of the initial dataset).

After matching with the CAEN database and keeping only companies with a CAEN record, the dataset contains 1,693,158 companies (41.1% of the original 4,116,148 companies)



top three caens:

1\. 4941 (with 281545) - Transporturi rutiere de mărfuri

2\. 4791	(with 258292) - Intermedieri în comerțul cu amănuntul nespecializat

3\. 4711	(with 219405) - Comerț cu amănuntul nespecializat, cu vânzare predominantă de produse alimentare, băuturi și tutun

Since the third and forth ones are related to "comert" I searched for the next one as well: Lucrari de constructie a cladirilor rezidentiale si nerezidentiale

So, the top three sectors are Transport, Trade, and Construction.



**Cut list:**

I spend most of the time for the Sample selection and ML model. There are still multiple things I choose to spend less time on.

1. Tuning was a small grid (6 combinations) - I tried for a short time with multiple ones, but with verbose on I observed the value added was minimal, but consumed a lot of time
2. No group-level or consolidated figures. Each estimate is for one entity. This could be a next step after understanding what the company wants to do with those cases.
3. For the final evaluation I choose to search mostly the employee if could be the one predicted because I already had an estimated on LinkedIn for most companies.
4. Decided to keep everything in RON
5. Even if the data is wrong, I decided to just say why is wrong and not complete with correct ones via detective route



**Debate topics:**

1. You will almost certainly use AI tools on this challenge. Where in your own workflow would you not trust one, and how would you catch it being confidently wrong?
I use it to write code more efficient and validate some ideas before I implement them. I also used it to label some data, but only after I was sure I give them enough resources (website, LinkedIn, country, city etc.) and exactly the map and what it means (for localitate\_type, legal\_type, caen2). I ask for a reason and check the source. Will not trust AI to give me the numbers, because it ca confidently give false ones. But it can be of great help when you have an idea, but don't know how to implement it or give additional input on the process.
2. How would you know your dataset was wrong at scale, with nothing complete to compare it against?
I already now was wrong at scale because the values it could have predict are way bellow what I was expected. The ML model could not predict numbers outside the training range for both.
3. Suppose the client insists every figure comes with a range you would bet on, not a single number. How would you set the widths, and how could anyone tell, a year later, whether your ranges had been honest?

&#x20;  I already did this: measured how many times off the model was on companies it hadn't seen, kept the middle 80% of those errors, and applied to each prediction to get the range. If I was confident in my numbers, when the next year's filings are published, I would have look up the true values for companies I estimated and count how many fall inside their ranges.

