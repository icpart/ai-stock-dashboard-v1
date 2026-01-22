## 2025-05-15 - Enhancing Technical Clarity with Tooltips
**Learning:** In complex financial dashboards, technical metrics like RSI or Sharpe Ratio can be intimidating or confusing for non-expert users. Adding descriptive tooltips (using Streamlit's `help` parameter) significantly improves accessibility and user confidence without cluttering the UI.
**Action:** Always provide technical context for specialized financial or ML metrics via tooltips or helper text.

## 2025-05-15 - Streamlit 1.53.0 Deprecation: use_container_width
**Learning:** Streamlit 1.53.0 introduced a deprecation for `use_container_width=True` in favor of `width='stretch'`. Staying ahead of these deprecations prevents console warnings and ensures future-proofing of the dashboard components.
**Action:** Use `width='stretch'` for `st.plotly_chart` and `st.dataframe` in Streamlit 1.53.0+ projects.
