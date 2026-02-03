## 2025-05-15 - [Streamlit Toast Verification]
**Learning:** Streamlit toasts are transient (lasting ~4 seconds) and are often triggered after a script rerun. When verifying with Playwright, a short delay (1-2 seconds) is needed after the trigger action to capture the toast before it disappears.
**Action:** Use a 2-second timeout in Playwright scripts when specifically targeting st.toast verification.
