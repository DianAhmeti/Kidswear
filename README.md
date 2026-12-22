# Kidswear

Kidswear is a children’s clothing catalog in Albanian. The React Native app uses Expo to run in a browser. You can explore the home page and try the collection controls without starting the separate Flask server.

![Kidswear home page with the Bebe, Vajza and Djem clothing categories](kidswear-home.jpg)

## Run the web app

The Expo project lives in `frontend1`. The web build was tested with Node.js 24 and npm.

```sh
git clone https://github.com/DianAhmeti/Kidswear.git
cd Kidswear/frontend1
npm ci
npm run web
```

Open the address printed by Expo, usually [localhost:8081](http://localhost:8081).

## Try the collection

Select **Koleksioni** in the top menu. Check **Bebe**, choose an age range and move the price slider. Open **Rendit sipas** to see the sorting options. Choose **Ballina** to return home.

![Collection screen with Bebe and Month 3-6 selected and the sorting menu open](kidswear-collection.jpg)

[App.js](frontend1/App.js) switches between the [home page](frontend1/screens/Homescreen.js) and the [collection](frontend1/screens/Koleksioni.js). The collection keeps checkbox, color, price and sort selections in React state. The product cards still use fixed sample data. Applying those selections to the product list and placing orders are pending.

## Run the optional Flask API

In a second terminal, start in the `Kidswear` repository root. [The server](backend/app.py) imports Flask-CORS, so install it alongside the packages in [requirements.txt](backend/requirements.txt). These commands use Python 3.12.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt Flask-CORS
python backend/app.py
```

On Windows PowerShell, replace the activation command with `.\.venv\Scripts\Activate.ps1`.

Open [GET /api/hello](http://127.0.0.1:5000/api/hello) to check that the server responds.

```json
{"message":"message from backend"}
```

The API allows browser requests from `http://localhost:8081`. The product function has no registered route yet.
