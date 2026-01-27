## 2026-01-27 - Streamlit Tooltips and Feedback
**Learning:** In technical dashboards, users often struggle with domain-specific metrics (RSI, Sharpe Ratio). Streamlit's `help` parameter provides an elegant way to include inline documentation without cluttering the UI. Additionally, `st.toast` provides necessary feedback for operations like data refreshes that trigger a rerun.
**Action:** Always include `help` parameters for technical metrics and use `st.session_state` flags to trigger `st.toast` after page reruns.
