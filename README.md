# Project Name
Poverty And Crime

# Contributors

Tin Tran
Abdullah Mian
Afsana Khayer

## Description
This website explores the correlation or lack thereof between crime and poverty in Montreal using charts and maps. Poverty rates can be filtered by age range, income and household. Users can enter their area to see the crime rate where they live.

## Screenshots
#### Header component
<img width="1689" height="416" alt="image" src="https://github.com/user-attachments/assets/6d6701f2-d727-45a7-8c42-e2b1648433e5" />

#### Poverty By Household chart
<img width="1250" height="846" alt="image" src="https://github.com/user-attachments/assets/563aa538-7b4a-4aa4-8daa-2ed142c2a871" />

#### Poverty By Age chart
<img width="1229" height="840" alt="image" src="https://github.com/user-attachments/assets/d44318f6-72e2-4ae8-bb6a-5a1300a48e36" />

#### Poverty By Age filtered by a neigbourhood
<img width="1199" height="843" alt="image" src="https://github.com/user-attachments/assets/95f1ddff-b361-4835-8558-980e90e8c4df" />

#### Poverty By Income chart
<img width="1245" height="785" alt="image" src="https://github.com/user-attachments/assets/177d29ed-7eb9-4e68-a372-24ea59260e7d" />

#### Crime graph
<img width="1245" height="763" alt="image" src="https://github.com/user-attachments/assets/c9cc10cc-4f6e-4185-bada-d9e4785b7178" />

#### Crime graph filtered by crime type
<img width="1245" height="759" alt="image" src="https://github.com/user-attachments/assets/15c295fa-cf4f-44c2-9ed4-5e3457ea5ea6" />

#### Map
<img width="1378" height="984" alt="image" src="https://github.com/user-attachments/assets/da0bcb0d-80c7-44e4-80d6-f76f1db890a5" />

#### Footer
<img width="1829" height="65" alt="image" src="https://github.com/user-attachments/assets/bcb46297-605a-4176-8954-8d6321f96bbd" />

## Structure
(Used ai for the structure)
```
client
|─ dist
|  |─ assets
|  |─ index.html
|  └─ vite.svg
|─ node_modules
|─ public
|  |─ logo.png
|  └─ vite.svg
|─ src
|  |─ data-charts
|  |  |─ AgeChart.jsx
|  |  |─ AgeChartDescription.jsx
|  |  |─ ChartSection.jsx
|  |  |─ CrimeGraph.jsx
|  |  |─ CrimeGraphD.jsx
|  |  |─ HouseholdChart.jsx
|  |  |─ IncomeChart.jsx
|  |  └─ IncomeChartD.jsx
|  |─ components
|  |  |─ Footer.jsx
|  |  |─ Header.jsx
|  |  └─ Map.jsx
|  |─ App.jsx
|  |─ App.css
|  |─ index.css
|  └─ main.jsx
|─ .eslintrc.js
|─ package-lock.json
|─ package.json
|─ index.html
|─ README.md
└─ vite.config.js

server
|─ bin
|  └─ www
|─ db
|  └─ db.js
|─ node_modules
|─ public
|  └─ index.html
|─ routes
|  |─ crimeRouter.js
|  └─ povertyRouter.js
|─ test
|  |─ crime.test.mjs
|  |─ loading.test.mjs
|  └─ poverty.test.mjs
|─ utils
|  |─ filereader.mjs
|  └─ seed.mjs
|─ api.mjs
|─ package-lock.json
|─ package.json
└─ .env

planning
└─ Proposal and Wire Frames


```

## Setup

```
npm run install
npm run build
```

###  To run the app

```
npm run dev 
```

### Just the client

```
cd client
vite
```

### Just the server

```
cd server
node bin/www
```

## Attributions
* **CSV-parse**: Converting CSV text into usable js arrays. Used for our data files
* **Express**: Node.js framework used to serve web routes
* **Mongodb**: NoSQL db used to store our data 
* **Xlsx**: Used to extract data from excel files
* **Chai**: Assertion library to write test cases
* **Mocha**: JS testing framework to run and organize our tests
* **Sinon**: Used for creating spies, mocks and stubs for testing purposes
* **Supertest**: Used to mock our express app
* **React-leaflet**: Displays interactive maps of Montreal with crime data.
* **Leaflet.heat**: Renders heatmaps on top of Leaflet maps.
* **Nominatim**: Converts addresses into coordinates for mapping.
* **Chart.js**: Generates interactive charts.
* **Supertest**: Used to mock our express app
* **react-chartjs-2**:React wrapper for Chart.js to use in components.
React-leaflet**: Used for the map showcasing the crime data around Montreal
* **Leaflet.heat**: Used alongside React-leaflet to display a heatmap
* **Nominatim**: Used to get coordinates given an address

