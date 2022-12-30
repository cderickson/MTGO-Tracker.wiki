# Overview
The ALL_DECKS utility file for MTGO-Tracker is required for 'Best Guess Deck Name' functionality. This file is updated monthly.

# How to Update 
* **[Download](https://github.com/cderickson/MTGO-Tracker/blob/main/ALL_DECKS_2022-12?raw=true)** the most recent <b>ALL_DECKS_YYYY-MM</b> file.
* Copy it to the root MTGO-Tracker folder. The older file can be deleted.
* Confirm the file is up-to-date in the <b>'Best Guess Deck Name'</b> update window.
<p><img src="https://github.com/cderickson/MTGO-Tracker/blob/main/readme_img2.png?raw=true"></p>

# Process to Generate File
Decklists are **[scraped](https://github.com/cderickson/Scripts/blob/main/mtg-goldfish-lists.py)** from **[MTG Goldfish](https://www.mtggoldfish.com/metagame/)** and stored as .txt files separated by Month and Format. These lists are then stored in a Python dictionary against which MTGO-Tracker can compare the cards it 'sees' being played in a match.

MTGO-Tracker will then calculate the 'most similar' decklist and update your database with that deck name.

# Accuracy
The 'Best Guess Deck Name' function can provide a decent first pass attempt at updating your recently imported Matches.

That being said, the accuracy of the deck names it comes up will depend on factors like:
- The number of cards played during a match
- Consistency of deck names (e.g. Izzet/UR, Storm/ANT/Ad Nauseum Tendrils)
- Consistency of MTG Goldfish formatting (e.g. 8-cast vs 8 Cast)

It is recommended to check and revise deck names for accuracy and consistency.
# Constructed vs. Limited Matches
Limited matches will simply be named according to the colors they play.

MTGO-Tracker can not distinguish between constructed and limited matches. Be sure to update the format of your limited matches before running 'Best Guess Deck Name' or your limited matches will likely get updated with Standard format deck names.
<p><img src="https://github.com/cderickson/MTGO-Tracker/blob/main/readme_img3.png?raw=true"></p>
