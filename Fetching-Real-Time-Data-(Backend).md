## Pseudocode and Lemma
* Use the PassioGo API to retrieve bus locations, occupancy, and stop data.
```
import requests

PASSIOGO_API_KEY = # api key we have
SYSTEM_ID = 1068 # ex. sys id

def fetch_bus_data():
    url = f"https://passiogo.com/api/v1/systems/{SYSTEM_ID}/buses" # -> from passiogo api
    headers = {"Authorization": f"Bearer {PASSIOGO_API_KEY}"}
    response = requests.get(url, headers=headers)
    return response.json()
```

* Storing Data for Analysis
```
from pymongo import MongoClient
from datetime import datetime

client = MongoClient("mongodb://localhost:27017") # mongodb info
db = client["bus_rewards"]
occupancy_collection = db["bus_occupancy"]

def store_bus_data():
    buses = fetch_bus_data() # fetching the bus data
    for bus in buses: # iterate through the bus list
        data = {
            "bus_id": bus["id"],
            "occupancy": bus["occupancy"],
            "timestamp": datetime.utcnow()
        }
        occupancy_collection.insert_one(data)
```

* Predicting Using a Model using Pandas
```
import pandas as pd

def get_peak_hours(): # define a function to get the peak hours
    data = list(occupancy_collection.find())
    df = pd.DataFrame(data)

    # Convert timestamps to hourly bins
    df["hour"] = df["timestamp"].dt.hour
    avg_occupancy = df.groupby("hour")["occupancy"].mean()

    # Set dynamic peak hours based on high occupancy
    threshold = avg_occupancy.mean() + avg_occupancy.std()
    peak_hours = avg_occupancy[avg_occupancy > threshold].index.tolist()

    return peak_hours
```