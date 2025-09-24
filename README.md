RX Calculator - Poland climate-enabled version

How to run:
pip install -r requirements.txt
streamlit run rx_calculator.py

Notes:
- The app will attempt to list and download TMYx climate zip files from climate.onebuilding.org for Poland.
- Choose a station in the 'Klienci' panel (sidebar) or add a client with a station. The app parses EPW data (dry bulb) and computes a simple Cooling Degree Hours (CDD) based multiplier applied to cooling energy savings.

