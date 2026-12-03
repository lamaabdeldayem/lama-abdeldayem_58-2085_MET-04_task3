# Task 3: Five questions, five charts

CSEN1095 Data Engineering · W26

- **Name:** Lama
- **ID:** _your ID_

`task3.ipynb` answers the clubs' five questions about their ticket bookings with pandas and Plotly: one chart and one or two sentences per question. Revenue is the sum of `total` over confirmed bookings; cancelled bookings are left out everywhere.

| # | Question | Chart |
|---|----------|-------|
| 1 | How did weekly revenue change? | Line (trend) |
| 2 | How far ahead do students book? | Histogram (distribution) |
| 3 | Which club brings in the most revenue? | Sorted bar (comparison) |
| 4 | Do earlier bookers spend more? | Scatter (relationship) |
| 5 | Each club's revenue by ticket type | 100% stacked bar (part-to-whole) |

`booked_at` is stored in UTC, so it is converted to Cairo time before weeks and lead times are computed.

## Run it

```bash
uv venv --python 3.12 --seed          # or: python3.12 -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `task3.ipynb`, select `.venv` as the kernel and run all cells.
