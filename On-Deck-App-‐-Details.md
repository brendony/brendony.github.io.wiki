# Details

The _Details_ page is an Administrator user's most useful location during the running of a swim meet.

At the top of the page, a drop-down menu allows selection of a meet (and will default to the day's meet).
Below the drop-down, three tabs of information are provided.

## Upcoming races

![Screenshot from 2024-10-27 08-09-05](https://github.com/user-attachments/assets/ef836fc5-cdcb-419f-bf53-65c28e78781e)

All races are listed in this screen:
- Races that have been run (ie. the Timekeeper has entered times and places, and tapped `Complete Heat`) will be empty in this screen.
- Upcoming races are listed in order by Event/Heat.

This screen allows ad-hoc adjustment of a swimmer's handicap for just this race. Changing the `Handicap` value in this screen will not affect the saved value in the [_Handicaps_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Handicaps) page.

Additionally, using the :heavy_equals_sign: drag handles, the Administrator can drag-and-drop to:
- reorder swimmers within an event (ie. move swimmers to a different heat), and
- reorder the events in the meet (ie. move an event to be before or after another event).

## Config
![Screenshot from 2024-10-27 08-11-29](https://github.com/user-attachments/assets/de6a05c5-8dfb-44cc-8d19-a352676dcb34)
This screen allows selection of the available lanes to use in this meet. Currently, all lanes of the pool are not available to our club.

## Completed races

![Screenshot from 2024-10-27 08-09-20](https://github.com/user-attachments/assets/22dbc38f-af69-456f-b06d-e213f036a0a1)

This screen collects all completed results from the meet. The Administrator can change any of the values (`Start`, `Handicap`, `Time`, `Place`) from a swim. 

Extra columns show the `Adjusted Time` (ie. `Time` - `Start`) for comparison with the expected time (`Handicap`) and `+/-` to show whether a swim was slower or faster than the expected time, and by how much. These extra columns should show where gross errors in time entry have taken place - when the `+/-` value is large, the person has swum much faster or slower than expected.

Once all of the races are complete, and the Administrator is happy with the results, the `Publish Results` button at the top of the tab will make the results visible in the Calendar.