## 2026-01-21 - Standardizing Metric Tooltips in Streamlit
**Learning:** For technical dashboards, providing descriptive tooltips via the `help` parameter in `st.metric` significantly improves accessibility and user confidence without cluttering the UI. It also provides automatic ARIA labels for screen readers.
**Action:** Always include the `help` parameter for technical metrics (RSI, Sharpe Ratio, etc.) and AI-generated results to explain the context and interpretation.

## 2026-01-21 - Streamlit Deprecation: use_container_width
**Learning:** Streamlit version 1.53.0+ deprecates `use_container_width=True` in favor of `width='stretch'`. Following these deprecations early improves the "polish" and longevity of the UX.
**Action:** Prefer `width='stretch'` over `use_container_width=True` for charts and dataframes in modern Streamlit apps.
