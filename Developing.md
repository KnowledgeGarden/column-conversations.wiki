## Notes on Adding Applications
There are several issues related to adding applications. These issues arise because the platform is file-based and  the design decision was made to isolate node types into different directories. The directory structure looks like this:
<pre>
/data
  /bookmarks
  /connections
  /conversations
  /eventlog
  /journal
  /tags
</pre>
The /conversations directory contains the Map nodes, the anchor node for each conversation. All IBIS-type nodes, e.g. questions, answers, etc, will land in /data.
The primary issue is this:
* Knowing where to look to fetch a node, save it, list nodes of a particular type
### Database Issues
That issue drives the design of the database, the file /apps/drivers/file_database_driver.js
The Database needs to implement these methods, and include an appropriate directory. That is, adding a new App means adding a new directory and telling the database code about it, and writing these methods:
<code>
self.fetchMyAppData
self.saveMyAppData
self.listMyAppNodes
</code>
### Models
A new app may or may not need a model which couples routing with the database. In that case, this issue arises:
* Because of the Express router design, models must be created and initialized. If the model requires any other model, the class /apps/environment.js must inject the dependent models into that model. Use any model in the codebase as an example.

### Routing
Use any router, e.g. /routes/index.js as an example. This issue is in play:
* app.js must know about a new router.

It also creates an issue for UI planning in terms of routes:
* The UI cannot know which kind of node you are selecting. An example is the Tags index. Tags can be placed on many different kinds of nodes.

What that means is this:
* When nodes are painted on an index, you cannot generate an HREF to that node's app
The solution lies in the file /routes/index.js  where we have a method:
<code>
router.get('/fetch/:id/:type', function(req, res, next) {
</code>
which must know the node's type, which is passed in the HREF. From there, that method must include the ability to redirect to the appropriate app.

The known routers that must know about this issue are:
* index.js
* tag.js
