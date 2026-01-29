## 2026-01-29 - [Streamlit Success Toast with Rerun]
**Learning:** In Streamlit apps that use `st.rerun()`, `st.toast()` calls triggered immediately before the rerun may be lost. Using `st.session_state` to store a success flag and checking it at the beginning of the script ensures the toast is visible to the user after the page refreshes.
**Action:** Always use a session state flag for transient notifications that must survive a script rerun.

## 2026-01-29 - [Tooltips for Technical Financial Metrics]
**Learning:** Financial dashboards with technical indicators (RSI, SMA, etc.) can be intimidating for non-expert users. Adding `help` parameters to `st.metric` and sidebar controls provides just-in-time education and improves accessibility without cluttering the interface.
**Action:** Standardize the use of the `help` parameter for all technical metrics and analysis options in Streamlit dashboards.
