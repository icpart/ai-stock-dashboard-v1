## 2025-05-15 - Toast visibility with st.rerun()
**Learning:** In Streamlit apps that trigger `st.rerun()` (like data refreshes), `st.toast()` calls made just before the rerun are lost. Using a flag in `st.session_state` allows triggering the toast at the beginning of the script execution after the rerun.
**Action:** Use a session state flag (e.g., `st.session_state.data_refreshed`) to persist and display transient notifications across reruns.
