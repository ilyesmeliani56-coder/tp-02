import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# ==========================================
# PART 1: DONNEES METEOROLOGIQUES
# ==========================================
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

# Evolution de la temperature
plt.figure()
plt.plot(meteo['Date'], meteo['Temperature'])
plt.xlabel("Date")
plt.ylabel("Temperature (°C)")
plt.title("Evolution de la temperature")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# Precipitations enregistrees
plt.figure()
plt.bar(meteo['Date'], meteo['Precipitation'])
plt.xlabel("Date")
plt.ylabel("Precipitation (mm)")
plt.title("Precipitations enregistrees")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()


# ==========================================
# PART 2: ANALYSE PM2.5 PAR STATION ET TEMPERATURE
# ==========================================
df_pm = pd.DataFrame({
    'Station': [
        'Station_A', 'Station_A', 'Station_A', 'Station_A', 'Station_A',
        'Station_B', 'Station_B', 'Station_B', 'Station_B', 'Station_B',
        'Station_C', 'Station_C', 'Station_C', 'Station_C', 'Station_C'
    ],
    'Temperature': [18, 20, 23, 24, 25, 19, 21, 24, 26, 22, 17, 19, 22, 24, 25],
    'PM25':        [12, 16, 21, 18, 18, 10, 13, 18, 22, 15, 20, 25, 28, 32, 27]
})

print("\n--- Resume PM2.5 par station ---")
print(df_pm.groupby('Station')['PM25'].describe())

# Figure 1: Histogramme des concentrations PM2.5
plt.figure()
plt.hist(df_pm['PM25'], bins=6, edgecolor='black')
plt.xlabel("PM2.5 (µg/m³)")
plt.ylabel("Frequence")
plt.title("Distribution des concentrations PM2.5")
plt.tight_layout()
plt.show()

# Figure 2: Boxplot par station
plt.figure()
stations = ['Station_A', 'Station_B', 'Station_C']
valeurs_par_station = [df_pm[df_pm['Station'] == s]['PM25'] for s in stations]
plt.boxplot(valeurs_par_station, labels=stations)
plt.xlabel("Station")
plt.ylabel("PM2.5 (µg/m³)")
plt.title("Comparaison des PM2.5 par station")
plt.tight_layout()
plt.show()

# Figure 3: Scatter plot Temperature vs PM2.5 par station
plt.figure()
for s in stations:
    sous_df = df_pm[df_pm['Station'] == s]
    plt.scatter(sous_df['Temperature'], sous_df['PM25'], label=s)
plt.xlabel("Temperature (°C)")
plt.ylabel("PM2.5 (µg/m³)")
plt.title("Temperature et concentration PM2.5")
plt.legend(title="Station")
plt.tight_layout()
plt.show()

# Figure 4: Regression lineaire Temperature vs PM2.5
plt.figure()
plt.scatter(df_pm['Temperature'], df_pm['PM25'])
pente, ordonnee = np.polyfit(df_pm['Temperature'], df_pm['PM25'], 1)
x_vals = np.linspace(df_pm['Temperature'].min(), df_pm['Temperature'].max(), 100)
plt.plot(x_vals, pente * x_vals + ordonnee)
plt.xlabel("Temperature (°C)")
plt.ylabel("PM2.5 (µg/m³)")
plt.title("Regression lineaire : Temperature et PM2.5")
plt.tight_layout()
plt.show()
