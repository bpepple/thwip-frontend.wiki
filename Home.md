## Welcome to the Thwip-Frontend wiki!
### Goals
* Create a Frontend to [Thwip](https://github.com/bpepple/thwip) that allows the user to read his collection of comic archives.
* Make it easy to search for a series or issue.
* Make it easy for the user to know which issues's they have read, and the progress they have made on partially read issues.
* Take advantage of current web technologies.

### Roadmap
* Add support for refreshing json web tokens (jwt). Right now the tokens don't expire so obviously, Thwip isn't ready for production on the web, but should be fine for a local network. Eventually, I'll get around to adding this, but if someone wants to work on it sooner here's some documentation on refreshing tokens: [Django REST framework JWT](https://getblimp.github.io/django-rest-framework-jwt/#refresh-token)
* Once the base features are done, begin the refactoring to reduce payload size.
* Look into using lazy loading (or similar solution) when opening an issue to read (mainly for large comic archives like [Walter Simonson's Star Slammers Collection](https://www.comixology.com/Star-Slammers-The-Complete-Collection-by-Walter-Simonson/digital-comic/235882))
* **Possible Feature:** Look at posting to [Mastodon](https://joinmastodon.org/) when an issue is finished reading.
* ~~**Possible Feature:** Add Story Arcs to data, tho I'm not sure Comic Vine provides reading order so it would probably be sorted by Date then Alphabetically.~~

### Installation
* Thwip-Frontend is currently under heavy development so it's not recommended to install in production, but if you want to hack on the project you can find installation instructions [[here|Development-Installation]].

### Screenshots
#### Series List
![Series List](https://github.com/bpepple/thwip-frontend/blob/master/screenshots/thwip-series.jpg)
#### Issues List with detail modal
![Issues List](https://github.com/bpepple/thwip-frontend/blob/master/screenshots/thwip-issues-detail.jpg)
#### Comic Reader
![Comic Reader](https://github.com/bpepple/thwip-frontend/blob/master/screenshots/thwip-reader.jpg)

