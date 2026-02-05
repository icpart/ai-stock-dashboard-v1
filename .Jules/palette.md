## 2025-05-22 - [Metric Tooltips for Technical Clarity]
**Learning:** In technical dashboards (like financial or AI apps), users often encounter technical terms (RSI, SMA, R-squared) that they might not fully understand. Providing inline tooltips using the native `help` parameter in Streamlit components is a high-impact, low-risk way to improve accessibility and educational value.
**Action:** Always check for technical metrics and add descriptive tooltips to `st.metric` calls. Condense multi-line calls to stay under PR line limits while maintaining standard Python linting.
