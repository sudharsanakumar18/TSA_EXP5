# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### Date: 25-11-2026
### Reg No ; 212223240162
### Dataset : Nvidia stock dataset


### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:
```

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose

# Load NVIDIA stock dataset
# Skip the extra Ticker row
data = pd.read_csv('NVIDIA_STOCK.csv', skiprows=[1])

# Convert Price column into datetime
data['Price'] = pd.to_datetime(data['Price'], errors='coerce')

# Remove invalid date rows
data = data.dropna(subset=['Price'])

# Set Price as index
data.set_index('Price', inplace=True)

# Sort data by date
data = data.sort_index()

# Convert Volume into numeric values
data['Volume'] = pd.to_numeric(data['Volume'], errors='coerce')

# Remove missing volume values
data = data.dropna(subset=['Volume'])

# Perform seasonal decomposition
decomposition = seasonal_decompose(
    data['Volume'],
    model='additive',
    period=7
)

# Create plots
plt.figure(figsize=(10, 12))

# Daily Volume
plt.subplot(411)
plt.plot(data.index, data['Volume'], label='Volume')
plt.xlabel('Date')
plt.ylabel('Volume')
plt.legend(loc='upper left')
plt.title('NVIDIA Daily Volume')

# Trend
plt.subplot(412)
plt.plot(decomposition.trend.index,
         decomposition.trend,
         label='Trend',
         color='orange')
plt.xlabel('Date')
plt.ylabel('Trend')
plt.legend(loc='upper left')
plt.title('Trend Plot')

# Seasonal
plt.subplot(413)
plt.plot(decomposition.seasonal.index,
         decomposition.seasonal,
         label='Seasonal',
         color='green')
plt.xlabel('Date')
plt.ylabel('Seasonal')
plt.legend(loc='upper left')
plt.title('Seasonality Plot')

# Residual
plt.subplot(414)
plt.plot(decomposition.resid.index,
         decomposition.resid,
         label='Residual',
         color='red')
plt.xlabel('Date')
plt.ylabel('Residual')
plt.legend(loc='upper left')
plt.title('Residual Plot')

plt.tight_layout()
plt.show()

```

















### OUTPUT:

DAILY VOLUME:
<img width="1262" height="383" alt="image" src="https://github.com/user-attachments/assets/f457efed-66f3-4be8-9804-9d125e04fc16" />



TREND:
<img width="1272" height="396" alt="image" src="https://github.com/user-attachments/assets/d76a68cc-afdb-4f6a-a305-368a83aa8f22" />


SEASONAL:
<img width="1273" height="375" alt="image" src="https://github.com/user-attachments/assets/4666dc0d-08ea-475f-9f31-51f551b8c0dd" />


RESIDUAL:
<img width="1267" height="393" alt="image" src="https://github.com/user-attachments/assets/6a0ed4d2-c053-41b9-971f-4ad4112cc0b0" />



### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
