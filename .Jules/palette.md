## 2026-02-01 - Streamlit Rerun Toast Pattern
**Learning:** Using `st.toast` immediately before `st.rerun` results in the toast being lost because the script execution is terminated and the UI state is reset.
**Action:** Use `st.session_state` to set a flag before `st.rerun`, then check and clear that flag at the beginning of the `main()` function to display the toast on the fresh load.

## 2026-02-01 - Educational Tooltips for Technical Dashboards
**Learning:** Users often feel overwhelmed by technical financial metrics (Sharpe Ratio, RSI, etc.). Providing inline education via tooltips reduces cognitive load without cluttering the UI.
**Action:** Always include the `help` parameter in `st.metric` and input components for technical or domain-specific terms.
