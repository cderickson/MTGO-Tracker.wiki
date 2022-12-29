# Save/Delete Session Data
* **File => Save Data**
* **Data => Delete Saved Session**
<br><br>

All tabular data and setting information is saved to the **/save** folder.
# Previously Imported Files

All previously imported GameLog and DraftLog files are copied and saved to the **/gamelogs** folder and **/draftlogs** folder, respectively.

# Exporting Tables
* **Export -> Export to CSV/Excel -> Select Table to Export**
<br><br>

MTGO-Tracker creates (5) tables: 'Matches', 'Games', 'Plays', 'Drafts', 'Draft Picks'. Any or all of these tables can be saved as either .csv or .xlsx files. Filtered tables can also be exported.

Exported files are saved to the **/export** folder by default.

# Exporting Tables (Inverse Joined)
* **Export -> Export to CSV/Excel -> Any Inverse Join Option**
<br><br>

MTGO randomly sets each player to P1 or P2 at the beginning of each match. This makes it difficult to view data for specific players.

An Inverse Joined table will have a second row for each Match/Game with P1 and P2 reversed. This allows filtering on either the P1 or P2 columns to display all games involving a specific player. Keep in mind the tables exported with this option will be twice as large.

Exported files are saved to the **/export** by default.