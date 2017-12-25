## About
There is an interest in doing online [IBIS](https://en.wikipedia.org/wiki/Issue-based_information_system) conversations not unlike those at [Debategraph](http://debategraph.org/). This repo is a simple exploration of one kind of UX which satisfies that opportunity.  It is a pivot browser which allows a particular question to anchor a conversation, and be views at the top. Beneath that question are four columns, one for each kind of response:<br/>
* Question
* Answer
* Pro argument
* Con argument

Clicking on any node in any column pivots the view such that the chosen node is presented at the top, and any responses it may have are displayed below.

Data is stored in tiny JSON text files, one for each node.

## TODO
* Implement New Conversation
* Implement New Question
* Implement New Answer
* Implement New Pro
* Implement New Con
* Add the ability to save new node files in conversation_model.js

## Steps to use
1. Clone this repo
2. npm install
3. npm start
4. visit http://localhost:3000

