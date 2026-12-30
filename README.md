# Rescue League

A weekly game that raises food money for rescue pets. Players pick one waiting pet. If it finds a home that week, they win points. If it does not, they can choose to pay for food. Pets that are hard to place are worth more points.

Built for the Kaggle hackathon [PetFinder.my - AI Fur Good](https://www.kaggle.com/competitions/petfinder-ai-fur-good).

## What is in here

| File | What it does |
|---|---|
| `index.html` | The whole game, including the page for judges |
| `model.json` | The trained model. It runs in the player's browser, so predictions cost nothing |
| `photos/` | Photos of the 90 past pets in the demo |
| `rescue-league-model.ipynb` | Trains and tests the model, and makes `model.json` |

## Run it

It is a plain website with no build step. In this folder, run `python3 -m http.server` and open http://localhost:8000.

To retrain, run the notebook on Kaggle with the competition data attached.

## The model

LightGBM, trained on 12,176 past listings and tested on 2,817 listings from rescuers it had never seen. Its AUC for "adopted within a week" is 0.69, against 0.67 for logistic regression and 0.61 for age alone.

## What is simulated

Payments, friends and the exact day of adoption are made up. The pets, their photos and how long they waited are real past listings.

## Credits and licence

Pet listings and photos are from PetFinder.my and are shown only to demonstrate the game. They are not covered by the licence. The code is under the MIT licence.
