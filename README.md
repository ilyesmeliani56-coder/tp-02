import pandas as pd
import matplotlib.pyplot as plt

# 1. Chargement et exploration des données
data = pd.read_csv('donnees_meteo.csv')
print(data.head())
print(data.info())
print(data.describe())

# 2. Température et précipitations
print("Température moyenne:", data['Temperature'].mean())
print("Température max:", data['Temperature'].max())
print("Température min:", data['Temperature'].min())
print("Précipitations moyennes:", data['Precipitation'].mean())
print("Précipitations totales:", data['Precipitation'].sum())

# 3. Graphique de l'évolution de la température
plt.figure()
plt.plot(data['Date'], data['Temperature'])
plt.xlabel("Date")
plt.ylabel("Température (°C)")
plt.title("Évolution de la température")
plt.show()

# 4. Graphique des précipitations
plt.figure()
plt.bar(data['Date'], data['Precipitation'])
plt.xlabel("Date")
plt.ylabel("Précipitation (mm)")
plt.title("Précipitations enregistrées")
plt.show()# tp-02
