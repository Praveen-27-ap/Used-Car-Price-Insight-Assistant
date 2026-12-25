# Working demonstration

## Sample input
Maruti Swift, 2015, 50,000 km, Petrol, Manual, First owner, Chennai, asking price ₹5.50 lakh.

## Actual prediction output
Produced by running the project code on 24 December 2026 (Python 3.12, scikit-learn 1.9.1). Other library versions may give slightly different numbers.

- Estimate: **₹4.74 lakh**
- Likely range: **₹3.57 to ₹6.19 lakh**
- Asking price verdict: within the estimated range

## AI response
**Actual AI output:** none. No live API call was made.

**Mock output:** the automated tests return the text `mock reply` from a local server to check the request format. It is not an AI answer.

## Screenshots
Existing screenshots, taken without an AI key and before the high-kilometre warning was added:

![Estimate](../screenshots/01-estimate.png)
![Market insights](../screenshots/02-insights.png)
![Assistant not configured](../screenshots/03-assistant-unconfigured.png)
![Model details](../screenshots/04-model.png)

## Market insights and advice (function output, not a screen capture)
- Listings: 201; median ₹4.75 lakh; range ₹1.30 to ₹8.65 lakh

**Buyer**
- The asking price is in line with similar cars. Buy only after an inspection.
- Treat ₹3.57 to ₹6.19 lakh as the negotiating range; start near the lower end.
- Always verify the RC, insurance and service history, and take a test drive.

**Seller**
- The asking price is realistic for this data.
- List around ₹4.74 to ₹6.19 lakh if the car is in good condition.
- Fix small faults and keep documents ready before showing the car.

## Invalid input (year 2025, km -1)
- Manufacturing year must be between 1998 and 2019. The model has no data outside this range.
- Kilometres driven must be between 0 and 500000. The model has no data outside this range.

**[PENDING]** Screenshot of this error in the running app.
