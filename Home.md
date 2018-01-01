## About
There is an interest in doing online [IBIS](https://en.wikipedia.org/wiki/Issue-based_information_system) conversations not unlike those at [Debategraph](http://debategraph.org/). This repo is a simple exploration of one kind of UX which satisfies that opportunity.  It is a pivot browser which allows a particular question to anchor a conversation, and be views at the top. Beneath that question are four columns, one for each kind of response:<br/>
* Question
* Answer
* Pro argument
* Con argument
* Notes
* References

Plus one added column
* Tags

Columns are scrollable right and left. Individual response node columns scroll vertically.

Clicking on any node in any column pivots the view such that the chosen node is presented at the top, and any responses it may have are displayed below.

Data is stored in tiny JSON text files, one for each node.

## Prototype online
The prototype is online [here](http://www.topicquests.net:3333/) on a weak, possibly unreliable server.

## Authentication
The system now has a very simple authentication mechanism, precursor to a full Authentication system later.
This system uses user _handles_ and a _single secret password_. Valid handles are stored in the config.json file, along with the password.

As the platform is crafted now, no controls such as New Conversation, or Response buttons are available until a user is authenticated.  If authentication fails, there will be an _Authentication failed_ message. If authentication succeeded, three is no evidence of success other than visible controls. As I said, this is really simple system.

**It is strongly urged to set those config settings to something else when you install.**

## TODO
* Implement New Conversation--Done!
* Implement New Question--Done!
* Implement New Answer--Done!
* Implement New Pro--Done!
* Implement New Con--Done!
* Implement Notes--Done!
* Implement References--Done!
* Implement Tags --Done!

## Future
While this project started mostly as an exercise in learning HTML-CSS, for which it is yet to be a sterling example (lots of learning left), it could be turned into an online presence by adding user accounts, authentication, and a few other things. Nice to have features include:
* Full text search (probably means migrating the entire platform to Solr or ElasticSearch)
* Node cross-linking (wiring a spider's web of coherence relations among nodes in many conversations)
* Landing page display of recent changes -- Done!
* To make the columns more useful, make the column space be right-left scrollable: that adds more room for columns and those columns can be wider. -- Done!
* Add more columns for added features -- Done!
* Bookmarks -- Done!
* Rich-text editing -- Done!
* Consider adapting the code to Electron to make it a semantic desktop capable of synching with the web

## Steps to use
1. Clone this repo
2. npm install
3. npm start
4. visit http://localhost:3000

