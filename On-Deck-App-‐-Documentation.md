# Introduction

On Deck App is designed to run an amateur swimming club:
- maintain a list of active _members_, and 
- their _handicaps_ for a series of events;
- plan and announce a swim _meet_ - this is a day's worth of swimming
- setup each _event_ in the meet (eg. a 50 metre freestyle event)
- run all administrative duties during the meet, including
  - registering a member to swim in an event
  - breaking the event into _heats_
  - maintaining a list of upcoming heats (so members can be marshalled efficiently)
  - time entry for each completed swim

Currently, On Deck App is used solely by the [North Ramsgate Amateur Swimming Club](https://nrasc.org) in Sydney, Australia.

# The user interface

Upon loading [On Deck App](http://on-deck-app-ng.web.app), you are greeted with the *Calendar of Events*, which can show:
- an upcoming meet
![Screenshot from 2024-10-13 08-09-20](https://github.com/user-attachments/assets/550c79a0-eda3-4452-ba9f-25fdc394e5bb) 
- or the results from a completed meets ![Screenshot from 2024-10-13 08-09-14](https://github.com/user-attachments/assets/9206c46e-fbb8-468c-9dca-708eaf636e6a).

The drop-down menu at the top of the page allows selection of the meet to view.

At the top-right of the page, a :bust_in_silhouette: user icon indicates whether the app has a recognised user or not. Hovering over this icon brings up a tooltip of the user name and their role:
![Screenshot from 2024-10-13 16-35-03](https://github.com/user-attachments/assets/3e2de81b-1522-4bea-8c55-3b41b8aee067)

The :camera: camera icon button takes a screenshot of the UI.

At the top-left of the page a :hamburger: hamburger menu allows navigation to other parts of the user interface: 
![Screenshot from 2024-10-13 08-12-37](https://github.com/user-attachments/assets/00ff451b-c66f-42dd-b1c0-431391738e3c)
Note that the items in the menu are dependent on the permissions of the user:
- a _guest_ (ie. someone who is not logged in) and a normal _member_ see:
  - the _Calendar of Events_
  - _log in_ or _log out_ entries
- a _starter_ can see:
  - the _Calendar of Events_
  - the [_Now and Next_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Now-and-Next) page
  - _log in_ or _log out_ entries
- a _time-keeper_ can see:
  - the _Calendar of Events_
  - the [_Time Entry_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Time-Entry) page
  - _log in_ or _log out_ entries
- an _administrator_ has access to all pages of the application
  - the _Calendar of Events_
  - the [_People_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-People) page for administrating members
  - the [_Handicaps_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Handicaps) page to keep track of the pace of each member in each event
  - the [_Registrations_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Registration) page so that members can register to swim in an event during a meet
  - the [_Overview_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Overview) page to sum up the meet as it is planned and run
  - the _Details_ page to:
    - re-organise heats and events during the meet
    - change the lanes used during the meet
    - double-check and confirm the entered times and results
  - the [_Now and Next_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Now-and-Next) page
  - the [_Time Entry_](https://github.com/brendony/brendony.github.io/wiki/On-Deck-App-%E2%80%90-Time-Entry) page
  - _log in_ or _log out_ entries

