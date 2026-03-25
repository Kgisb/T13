# AOP Streamlit App (v13)

Fixes:
- Resolved KeyError in Program Fee Analysis caused by mismatched column names
- Corrected `AOP Target` / `AOP GSV` handling for scatter source data
- Added guards so the fee scatter view won't crash if expected columns are missing

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
```
