## 2025-05-15 - Streamlit Refresh Feedback Pattern
**Learning:** In Streamlit apps, a simple `st.rerun()` after a cache clear provides no feedback to the user that the data has actually been updated. Using `st.session_state` to track a "refreshed" flag allows for a persistent `st.toast` notification that appears *after* the rerun, confirming the action was successful.
**Action:** Use the `st.session_state` + `st.toast` pattern for any action that triggers a script rerun in Streamlit to provide immediate visual confirmation.

## 2025-05-15 - Technical Metric Accessibility
**Learning:** Complex financial and ML dashboards are more accessible when technical terms (RSI, Sharpe Ratio, Model Confidence) are accompanied by tooltips. Streamlit's `help` parameter in `st.metric` is an ideal way to provide this context without cluttering the UI.
**Action:** Always include the `help` parameter for technical metrics to assist non-expert users in understanding the data.
