<div class="section">
<h3 id="table-of-contents">Table of Contents</h3>
<ul>
<li><a href="#todo">Todo</a></li>
<li><a href="#controller">Controller</a><ul>
<li><a href="#setview">setView</a></li>
<li><a href="#showall">showAll</a></li>
<li><a href="#showactive">showActive</a></li>
<li><a href="#showcompleted">showCompleted</a></li>
<li><a href="#additem">addItem</a></li>
<li><a href="#removeitem">removeItem</a></li>
<li><a href="#removecompleteditems">removeCompletedItems</a></li>
<li><a href="#togglecomplete">toggleComplete</a></li>
<li><a href="#toggleall">toggleAll</a></li>
<li><a href="#_updatecount">_updateCount</a></li>
<li><a href="#_filter">_filter</a></li>
<li><a href="#_updatefilterstate">_updateFilterState</a></li>
</ul>
</li>
<li><a href="#model">Model</a><ul>
<li><a href="#create">create</a></li>
<li><a href="#read">read</a></li>
<li><a href="#update">update</a></li>
<li><a href="#remove">remove</a></li>
<li><a href="#removeall">removeAll</a></li>
<li><a href="#getcount">getCount</a></li>
</ul>
</li>
<li><a href="#store">Store</a><ul>
<li><a href="#find">find</a></li>
<li><a href="#findall">findAll</a></li>
<li><a href="#save">save</a></li>
<li><a href="#remove-1">remove</a></li>
<li><a href="#drop">drop</a></li>
</ul>
</li>
<li><a href="#template">Template</a><ul>
<li><a href="#show">show</a></li>
<li><a href="#itemcounter">itemCounter</a></li>
<li><a href="#clearcompletedbutton">clearCompletedButton</a></li>
</ul>
</li>
<li><a href="#view">View</a></li>
</ul>
<h2 id="todo">Todo</h2>
<p>Sets up a brand new Todo list.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>name</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a></strong> The name of your new to do list.</li>
</ul>
<h2 id="controller">Controller</h2>
<p>Takes a model and view and acts as the controller between them</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>model</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The model instance</li>
<li><code>view</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The view instance</li>
</ul>
<h3 id="setview">setView</h3>
<p>Loads and initialises the view</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>locationHash</code>  </li>
<li><code>null</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a></strong> '' | 'active' | 'completed'</li>
</ul>
<h3 id="showall">showAll</h3>
<p>An event to fire on load. Will get all items and display them in the
todo-list</p>
<h3 id="showactive">showActive</h3>
<p>Renders all active tasks</p>
<h3 id="showcompleted">showCompleted</h3>
<p>Renders all completed tasks</p>
<h3 id="additem">addItem</h3>
<p>An event to fire whenever you want to add an item. Simply pass in the event
object and it'll handle the DOM insertion and saving of the new item.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>title</code>  </li>
</ul>
<h3 id="removeitem">removeItem</h3>
<p>By giving it an ID it'll find the DOM element matching that ID,
remove it from the DOM and also remove it from storage.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>id</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> The ID of the item to remove from the DOM and
    storage</li>
</ul>
<h3 id="removecompleteditems">removeCompletedItems</h3>
<p>Will remove all completed items from the DOM and storage.</p>
<h3 id="togglecomplete">toggleComplete</h3>
<p>Give it an ID of a model and a checkbox and it will update the item
in storage based on the checkbox's state.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>id</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> The ID of the element to complete or uncomplete</li>
<li><code>completed</code>  </li>
<li><code>silent</code> <strong>(<a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean">boolean</a> | <a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined">undefined</a>)</strong> Prevent re-filtering the todo items</li>
<li><code>checkbox</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The checkbox to check the state of complete
                             or not</li>
</ul>
<h3 id="toggleall">toggleAll</h3>
<p>Will toggle ALL checkboxes' on/off state and completeness of models.
Just pass in the event object.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>completed</code>  </li>
</ul>
<h3 id="95updatecount">_updateCount</h3>
<p>Updates the pieces of the page which change depending on the remaining
number of todos.</p>
<h3 id="95filter">_filter</h3>
<p>Re-filters the todo items, based on the active route.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>force</code> <strong>(<a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean">boolean</a> | <a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined">undefined</a>)</strong> forces a re-painting of todo items.</li>
</ul>
<h3 id="95updatefilterstate">_updateFilterState</h3>
<p>Simply updates the filter nav's selected states</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>currentPage</code>  </li>
</ul>
<h2 id="model">Model</h2>
<p>Creates a new Model instance and hooks up the storage.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>storage</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> A reference to the client side storage class</li>
</ul>
<h3 id="create">create</h3>
<p>Creates a new todo model</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>title</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a>?</strong> The title of the task</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a>?</strong> The callback to fire after the model is created</li>
</ul>
<h3 id="read">read</h3>
<p>Finds and returns a model in storage. If no query is given it'll simply
return everything. If you pass in a string or number it'll look that up as
the ID of&nbsp;the model to find. Lastly, you can pass it an object to match
against.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>query</code> <strong>(<a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a> | <a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a> | <a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a>)?</strong> A query to match models against</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a>?</strong> The callback to fire after the model is found</li>
</ul>
<p><strong>Examples</strong></p>
<pre><code class="javascript hljs">model.read(<span class="hljs-number">1</span>, func); <span class="hljs-comment">// Will find the model with an ID of 1</span>
model.read(<span class="hljs-string">'1'</span>); <span class="hljs-comment">// Same as above</span>
<span class="hljs-comment">//Below will find a model with foo equalling bar and hello equalling world.</span>
model.read({ foo: <span class="hljs-string">'bar'</span>, hello: <span class="hljs-string">'world'</span> });
</code></pre>

<h3 id="update">update</h3>
<p>Updates a model by giving it an ID, data to update, and a callback to fire when
the update is complete.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>id</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> The id of the model to update</li>
<li><code>data</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The properties to update and their new value</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire when the update is complete.</li>
</ul>
<h3 id="remove">remove</h3>
<p>Removes a model from storage</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>id</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> The ID of the model to remove</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire when the removal is complete.</li>
</ul>
<h3 id="removeall">removeAll</h3>
<p>WARNING: Will remove ALL data from storage.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire when the storage is wiped.</li>
</ul>
<h3 id="getcount">getCount</h3>
<p>Returns a count of all todos</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>callback</code>  </li>
</ul>
<h2 id="store">Store</h2>
<p>Creates a new client side storage object and will create an empty
collection if no collection already exists.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>name</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a></strong> The name of our DB we want to use</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> Our fake DB uses callbacks because in
    real life you probably would be making AJAX calls</li>
</ul>
<h3 id="find">find</h3>
<p>Finds items based on a query given as a JS object</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>query</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The query to match against (i.e. {foo: 'bar'})</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire when the query has
    completed running</li>
</ul>
<p><strong>Examples</strong></p>
<pre><code class="javascript hljs">db.find({foo: <span class="hljs-string">'bar'</span>, hello: <span class="hljs-string">'world'</span>}, <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-params">(data)</span> </span>{
 <span class="hljs-comment">// data will return any items that have foo: bar and</span>
 <span class="hljs-comment">// hello: world in their properties</span>
});
</code></pre>

<h3 id="findall">findAll</h3>
<p>Will retrieve all data from the collection</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire upon retrieving data</li>
</ul>
<h3 id="save">save</h3>
<p>Will save the given data to the DB. If no item exists it will create a new
item, otherwise it'll simply update an existing item's properties</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>updateData</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The data to save back into the DB</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire after saving</li>
<li><code>id</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> An optional param to enter an ID of an item to update</li>
</ul>
<h3 id="remove_1">remove</h3>
<p>Will remove an item from the Store based on its ID</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>id</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> The ID of the item you want to remove</li>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire after saving</li>
</ul>
<h3 id="drop">drop</h3>
<p>Will drop all storage and start fresh</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>callback</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function">function</a></strong> The callback to fire after dropping the data</li>
</ul>
<h2 id="template">Template</h2>
<p>Sets up defaults for all the Template methods such as a default template</p>
<h3 id="show">show</h3>
<p>Creates an </p><li> HTML string and returns it for placement in your app.<p></p>
<p>NOTE: In real life you should be using a templating engine such as Mustache
or Handlebars, however, this is a vanilla JS example.</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>data</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object">object</a></strong> The object containing keys you want to find in the template to replace.</li>
</ul>
<p><strong>Examples</strong></p>
<pre><code class="javascript hljs">view.show({
id: <span class="hljs-number">1</span>,
title: <span class="hljs-string">"Hello World"</span>,
completed: <span class="hljs-number">0</span>,
});
</code></pre>

<p>Returns <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a></strong> HTML String of an </p></li><li> element<p></p>
<h3 id="itemcounter">itemCounter</h3>
<p>Displays a counter of how many to dos are left to complete</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>activeTodos</code> <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number">number</a></strong> The number of active todos.</li>
</ul>
<p>Returns <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a></strong> String containing the count</p>
<h3 id="clearcompletedbutton">clearCompletedButton</h3>
<p>Updates the text within the "Clear completed" button</p>
<p><strong>Parameters</strong></p>
<ul>
<li><code>completedTodos</code> <strong>[type]</strong> The number of completed todos.</li>
</ul>
<p>Returns <strong><a href="https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String">string</a></strong> String containing the count</p>
<h2 id="view">View</h2>
<p>View that abstracts away the browser's DOM completely.
It has two simple entry points:</p>
<ul>
<li>bind(eventName, handler)
    Takes a todo application event and registers the handler</li>
<li>render(command, parameterObject)
    Renders the given command with the options</li>
</ul>
<p><strong>Parameters</strong></p>
<ul>
<li><code>template</code>  </li>
</ul></li></div>