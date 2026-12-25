# Privacy Policy for SimpleNutritionAI

**Effective Date:** January 1, 2026  
**Developer:** Francisco Pageo  
**Contact Email:** [pageodeveloper@gmail.com](mailto:pageodeveloper@gmail.com)

---

## 1. Overview
At **SimpleNutritionAI**, your privacy is our highest priority. This Privacy Policy explains how SimpleNutritionAI handles your information, data storage, and third-party services.

By using SimpleNutritionAI, you agree to the collection and use of information in accordance with this policy.

---

## 2. Information We Handle & Storage

### A. Local Storage (100% On-Device)
* **Meal Logs & Nutrient Tracking:** All your logged meals, ingredient breakdowns, timestamps, and custom nutrition targets are stored **100% locally on your device** using an encrypted local Room Database and SharedPreferences.
* **No User Profiles or Accounts:** SimpleNutritionAI does not require account creation, logins, or cloud synchronization. We do not maintain external database servers storing your personal health or dietary logs.

### B. Camera & Image Processing
* **Camera Access:** SimpleNutritionAI requests camera permission solely to capture photos of meals or package nutrition facts tables for AI food recognition.
* **AI Analysis:** Captured photos are transmitted securely via HTTPS to Google Gemini AI (`gemini-3.5-flash-lite`) and USDA FoodData Central APIs strictly to extract nutritional values. Photos are not saved to external cloud servers or used to build user behavioral profiles.

### C. Voice & Text Inputs
* **Speech Dictation:** Voice inputs use your device's native Android Speech Recognizer (`RecognizerIntent`) or Google Speech Services to convert speech to text locally.
* **Text Descriptions:** Typed descriptions are sent to Google Gemini AI strictly to parse ingredient names and portion weights.

---

## 3. Third-Party Services & AdMob Advertising

SimpleNutritionAI integrates third-party software development kits (SDKs) and APIs to deliver core functionalities and advertisements:

### A. Google AdMob (Advertisements)
* SimpleNutritionAI uses **Google AdMob** to display banner advertisements.
* Google AdMob may collect and process device identifiers (such as the Android Advertising ID), IP address, and app interaction metrics to serve contextual or personalized advertisements in accordance with [Google's Privacy Policy](https://policies.google.com/privacy) and [AdMob Policies](https://support.google.com/admob/answer/6128543).

### B. USDA FoodData Central API
* Ingredient query terms are sent to the United States Department of Agriculture (USDA) FoodData Central API to fetch laboratory-analyzed ingredient nutrients.

### C. Google Gemini AI API
* Image and text prompts are sent securely to Google's Gemini AI service to decompose meals into ingredients.

---

## 4. Children's Privacy
SimpleNutritionAI does not knowingly collect or solicit personal information from children under the age of 13. If you believe a child has provided us with personal information, please contact us at `pageodeveloper@gmail.com` so we can take immediate action.

---

## 5. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. Any changes will be reflected by updating the "Effective Date" at the top of this policy and publishing the updated document within the app.

---

## 6. Contact Us
If you have any questions, suggestions, or concerns regarding this Privacy Policy, please contact us at:
* **Developer:** Francisco Pageo
* **Email:** [pageodeveloper@gmail.com](mailto:pageodeveloper@gmail.com)
