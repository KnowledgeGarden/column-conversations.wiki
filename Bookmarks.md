## Using the Bookmark App
An app is added which creates a node of type BookmarkNodeType. The app is driven by a browser bookmarklet, a short snippet of javascript.
## Bookmarklet
This code opens a tag edit form in the same window:
<pre>
javascript:location.href='http://localhost:3000/bookmark/new?url='+encodeURIComponent(location.href)+'&title='+encodeURIComponent(document.title)
</pre>
This code opens a tag edit form in a new window
<pre>
javascript:window.open('http://localhost:3000/bookmark/new?url='+encodeURIComponent(location.href)+'&title='+encodeURIComponent(document.title),'_blank')
</pre>
Steps
1. Copy and paste that javascript into your browser's new bookmark editor and give it the bookmark a name. Save it.
2. Login to your system.
3. Visit a website
4. Optionally, copy some content from the page for later pasting into the new bookmark editor that web clipping
5. Select your bookmark and fire it. You will be taken to a page which is a bookmark editor.
6. Fill in the webclip or type in notes to suit.
6. Save it.