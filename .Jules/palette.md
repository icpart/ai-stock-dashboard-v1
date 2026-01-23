## 2025-05-15 - [Added Tooltips and Toast for Improved Financial Dashboard UX]
**Learning:** In technical financial dashboards, users often need quick definitions of metrics (RSI, Sharpe Ratio, etc.). The Streamlit 'help' parameter provides a non-intrusive way to offer these definitions via tooltips, significantly improving accessibility for non-expert users.
**Action:** Always include 'help' tooltips for technical indicators and ML metrics in Streamlit applications.

**Learning:** Visual feedback for asynchronous operations (like data fetching/calculation) is crucial. Adding an 'st.toast' after successful data processing provides immediate confirmation to the user that the dashboard has refreshed.
**Action:** Use 'st.toast' for transient success notifications following data refreshes or successful form submissions.
