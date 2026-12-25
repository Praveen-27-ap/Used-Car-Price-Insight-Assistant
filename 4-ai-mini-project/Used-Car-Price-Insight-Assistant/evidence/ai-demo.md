# Live AI demonstration

**Status: PENDING.** No API key or network access was available. No AI answer is recorded.

## Setup
1. In the project folder, copy `.env.example` to `.env`.
2. Set `AI_PROVIDER=gemini`, `GEMINI_API_KEY` to your own key and `GEMINI_MODEL` to a model your key can use. The default `gemini-3.8-flash` is listed in Google's model documentation but has not been called from this project.
3. Run `streamlit run app.py`, estimate a car, then open **AI assistant**.

Never commit `.env` or show the key in a screenshot.

## Question to ask
> Based on the selected used car details, explain whether this vehicle is a reasonable purchase and what factors should I verify before buying it.

## Actual AI response
This 2015 Maruti Swift (Manual, Petrol, First Owner) is located in Chennai with 50,000 km on the odometer.

Price Analysis
Our machine-learning model (trained on data up to 2019) estimates a value of ₹4.74 lakh, with a likely range between ₹3.57 lakh and ₹6.20 lakh.

Important: Please note that these figures are based on historical data up to 2019 and do not reflect current market prices. You should compare this against real-time listings in your area.

Valuation Factors
The price is influenced by several variables:

Fuel Type: As a petrol vehicle, it is valued ₹0.95 lakh lower than a comparable diesel model.
Location: Being in Chennai lowers the estimate by ₹0.53 lakh compared to Hyderabad.
Year & Mileage: Its 2015 manufacturing date adds ₹0.28 lakh in value compared to 2014 models, and the 50,000 km mileage adds a marginal ₹0.06 lakh compared to higher-mileage vehicles.
Recommendations
Since I cannot physically inspect the vehicle, you must take the following steps before finalizing your purchase:

Mechanical Check: Hire a trusted local mechanic to inspect the engine, transmission, suspension, and overall condition of the car.
Document Verification: Verify the registration certificate (RC), insurance history, service records, and ensure there are no pending legal issues or hypothecations on the vehicle.
Missing Information: I do not have details regarding the car's current condition, accident history, or specific maintenance records. Ensure you request these from the seller.

## Screenshot
[PENDING: save as `../screenshots/05-assistant-live.png` and link it here]

## Verification notes
- [PENDING] Do the numbers match the app's estimate?
- [PENDING] Does it say prices are not current?
- [PENDING] Did it claim anything it cannot know, such as the car's condition?
