# Product Tracking Updates

version.json and APK for app updates. The app checks here for a new version on open.

data.json holds the live price/stock data (Kolkata 700001) that the app
reads on open. It is refreshed by scheduled checks 3 times a day
(9 AM, 1 PM, 7 PM IST). Prices are exactly as shown on Blinkit, Instamart
and Zepto at check time; anything a site does not show is left null.
Instamart asks for login, so its prices are not available yet.
