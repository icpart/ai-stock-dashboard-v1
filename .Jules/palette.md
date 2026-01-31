## 2026-01-31 - [Streamlit Action Feedback Pattern]
**Learning:** In Streamlit apps that use `st.rerun()` (or `st.experimental_rerun()`), transient notifications like `st.toast()` are lost if called immediately before the rerun.
**Action:** Use a flag in `st.session_state` to trigger the notification at the beginning of the next script execution, ensuring the user receives feedback for their action.
