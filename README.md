
## Part 1: Donnees meteorologiques

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

meteo = pd.read_csv('donnees_meteo.csv')
print("--- Donnees meteorologiques ---")
print(meteo.head())
print(meteo.info())
print(meteo.describe())

print("Temperature moyenne:", meteo['Temperature'].mean())
print("Temperature max:", meteo['Temperature'].max())
print("Temperature min:", meteo['Temperature'].min())
print("Precipitations moyennes:", meteo['Precipitation'].mean())
print("Precipitations totales:", meteo['Precipitation'].sum())

plt.figure()
plt.plot(meteo['Date'], meteo['Temperature'])
plt.xlabel("Date")
plt.ylabel("Temperature (°C)")
plt.title("Evolution de la temperature")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

plt.figure()
plt.bar(meteo['Date'], meteo['Precipitation'])
plt.xlabel("Date")
plt.ylabel("Precipitation (mm)")
plt.title("Precipitations enregistrees")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
