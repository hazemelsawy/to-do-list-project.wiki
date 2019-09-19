<div class="section">
<h3 id="table-of-contents">Table of Contents</h3>
<ul>
<li><a href="#introduction">Introduction</a></li>
<li><a href="#Program-specification">Program specification</a></li>
<li><a href="#Testing-results">Testing results</a></li>
<li><a href="#Bug-fixing">Bug fixing</a></li>
<li><a href="#Audit">Audit</a></li>
<li><a href="#Competitor-audit">Competitor audit</a></li>
<li><a href="#Competitor-comparison">Competitor comparison</a></li>
<li><a href="#Conclusions">Conclusions</a></li>
</ul>
<hr>
<h2 id="introduction">Introduction</h2>
<p>Todo-list-app is an application that allows to manage a list of tasks to do. It performs adding, updating, deleting and toggling state of each task. It has minimalistic design and basic functionality.
You can see it working here:</p>
<p><em><a href="http://www.elsawy.me/openclassrooms/p8/">http://www.elsawy.me/openclassrooms/p8/</a></em></p>
<p>The app repository is available here:</p>
<p><em><a href="https://github.com/hazemelsawy/to-do-list/">https://github.com/hazemelsawy/to-do-list/</a></em></p>
<p>App is a kind of model showing how to implement MVC approach in JavaScript. Model, Controller, View (MVC) methodology separates data logic (model) from display functionality (View) and manages them using separate entity (Controller).</p>
<p>The managing part of program (Controller) is responsible for:
1.  listening to user actions from View,
2.  calling Model to perform requested operations,
3.  calling View to display results from Model  </p>
<h2 id="program-specification">Program specification</h2>
<p>You can find detailed description of all functions in <a href="javascript/">file javascript.md</a>. It was generated automatically from JavaScript files using 'documentations' script.</p>
<h3 id="html-file"><strong>HTML</strong> file</h3>
<ul>
<li><strong>index.htm</strong> is the only HTML file in project. It is the application entry point.</li>
</ul>
<h3 id="css-files"><strong>CSS</strong> files</h3>
<ul>
<li><strong>index.css</strong> - defines all application CSS styles</li>
<li><strong><em>base.css</em></strong> - defines common styles</li>
</ul>
<h3 id="javascript-files"><strong>JavaScript</strong> files</h3>
<p>All the actions and user interactions are managed by JavaScript files.</p>
<h4 id="mvc-model">MVC model</h4>
<ul>
<li><strong>app.js</strong> creates an instance of program by initiating Model, View and Controller</li>
<li><strong>controller.js</strong> defines all user action listeners, delivers methods that connects View interactions with Model operations</li>
<li><strong>model.js</strong> defines data management methods</li>
<li><strong>view.js</strong> defines data displaying methods</li>
</ul>
<h4 id="additional-files">Additional files</h4>
<ul>
<li><strong><em>store.js</em></strong> delivers sample data storage solution</li>
<li><strong><em>template.js</em></strong> delivers template function to display list items, change button states, escape characters</li>
<li><strong><em>helpers.js</em></strong> deliver helper functions for DOM elements - querying, wrapping, delegating events  </li>
</ul>
<h2 id="testing-results">Testing results</h2>
<p>Two stages of testing were performed: <strong><em>manual</em></strong> testing and <strong><em>automatic Jasmine</em></strong> based testing</p>
<ol>
<li>
<p>During <strong>manual testing</strong> two bugs were found:</p>
<ul>
<li>misspelling function declaration "addItem"</li>
<li>risky random ID generating for list elements without checking its past occurrence</li>
</ul>
</li>
<li>
<p>Process of <strong>automatic Jasmine testing</strong> required writing additional test to already written ones. Basing on existing testing strategy new tests where added. Newly created tests were supposed to check following cases:</p>
<ul>
<li>should show entries on start-up</li>
<li>should show active entries</li>
<li>should show completed entries</li>
<li>should show the content block when todos exists</li>
<li>should highlight "All" filter by default</li>
<li>should toggle all todos to completed</li>
<li>should update the view</li>
<li>should add a new todo to the model</li>
<li>should remove an entry from the model</li>
</ul>
</li>
</ol>
<p>During test writing for styling of checkbox state another <strong>bug</strong> was found . There was impropriate ID declaration in <code>&lt;label&gt;</code> selector preventing proper element styling  </p>
<h2 id="bug-fixing">Bug fixing</h2>
<p>Following list presents <strong>bugs</strong> and the way they were corrected:</p>
<ul>
<li>in <strong><em>controller.js</em></strong></li>
</ul>
<p>found</p>
<pre><code class="javascript hljs">  Controller.prototype.adddItem
</code></pre>

<p>replaced with</p>
<pre><code class="javascript hljs">  Controller.prototype.addItem
</code></pre>

<ul>
<li>in <strong><em>index.html</em></strong></li>
</ul>
<p>found</p>
<pre><code class="HTML hljs scala">  &lt;input <span class="hljs-class"><span class="hljs-keyword">class</span>=</span><span class="hljs-string">"toggle-all"</span> <span class="hljs-class"><span class="hljs-keyword">type</span>=</span><span class="hljs-string">"checkbox"</span>&gt;
</code></pre>

<p>replaced with</p>
<pre><code class="HTML hljs scala">  &lt;input <span class="hljs-class"><span class="hljs-keyword">class</span>=</span><span class="hljs-string">"toggle-all"</span> id=<span class="hljs-string">"toggle-all"</span> <span class="hljs-class"><span class="hljs-keyword">type</span>=</span><span class="hljs-string">"checkbox"</span>&gt;
</code></pre>

<ul>
<li>in <strong><em>store.js</em></strong></li>
</ul>
<p>found</p>
<pre><code class="javascript hljs">  <span class="hljs-keyword">for</span> (<span class="hljs-keyword">var</span> i = <span class="hljs-number">0</span>; i &lt; <span class="hljs-number">6</span>; i++) {
    newId += charset.charAt(<span class="hljs-built_in">Math</span>.floor(<span class="hljs-built_in">Math</span>.random() * charset.length));
  }
</code></pre>

<p>replaced with</p>
<pre><code class="javascript hljs">let length = 6;
let timestamp = +new Date;
var _getRandomInt = function (min, max) {
	return Math.floor(Math.random() * (max - min + 1)) + min;
}
var ts = timestamp.toString();
var parts = ts.split("").reverse();
var id = "";
for (var i = 0; i < length; ++i) {
	var index = _getRandomInt(0, parts.length - 1);
	id += parts[index];
}
return id;
</code></pre>

<h2 id="audit">Audit</h2>
<p>Basing on audit analysis it can be stated that page loads fast, uses small amount of memory and displays content immediately. It is based only on <code>html</code>, <code>css</code> and <code>vanilla javascript</code> sources and doesn't require any media files, like images or video as well as fonts or heavy and complicated style files.</p>
<p>Audit was performed using <strong><em>Developer Tools</em></strong> in <strong><em>Chrome</em></strong> browser (v. 76.0.3809.132, 64-bit) on MacOS machine. Tested page was hosted on the following link <a href="http://www.elsawy.me/openclassrooms/p8/">http://www.elsawy.me/openclassrooms/p8/</a>.</p>
<h3 id="loading">Loading</h3>
<p><em>(The worst achieved result)</em></p>
<ul>
<li>Transferred: <strong>65.4 KB</strong></li>
<li>Transfer time: <strong>449ms</strong></li>
<li>DOM loads: <strong>288ms</strong></li>
<li>Page loads in: <strong>284ms</strong></li>
<li>JS memory heap: <strong>4.1 - 4.4MB</strong></li>
</ul>
<p>The majority of loading time is done by JS scripting - over <em>50%</em>, while rendering and painting take less then <em>10%</em>.</p>
<p>Memory required by application to start is lower then <em>6MB</em> which is more then suitable for majority of devices (even older ones).</p>
<p>Loading testing results are available on below:</p>
<table class="docutils">
<thead>
<tr>
<th><a href="https://www.elsawy.me/openclassrooms/p8/screens/part1/1.png"><img alt="Overview" src="https://www.elsawy.me/openclassrooms/p8/screens/part1/1.png"></a></th>
<th><a href="https://www.elsawy.me/openclassrooms/p8/screens/part1/2.png"><img alt="Performance" src="https://www.elsawy.me/openclassrooms/p8/screens/part1/2.png"></a></th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://www.elsawy.me/openclassrooms/p8/screens/part1/3.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part1/3.png"></a></td>
<td><a href="https://www.elsawy.me/openclassrooms/p8/screens/part1/4.png"><img alt="Scripting" src="https://www.elsawy.me/openclassrooms/p8/screens/part1/4.png"></a></td>
</tr>
</tbody>
</table>
<h3 id="operating">Operating</h3>
<p>During analysis basic operations on app were performed. Main conclusion is that app keeps memory, computing power and GPU load on constant level.  </p>
<ol>
<li>
<p>Operation of <strong>typing in, adding and deleting of two list elements</strong></p>
<ul>
<li>scripting: <strong>33ms</strong></li>
<li>rendering: <strong>31ms</strong></li>
<li>memory usage: <strong>+(&lt;1)%</strong></li>
</ul>
</li>
</ol>
<p><a href="https://www.elsawy.me/openclassrooms/p8/screens/part2/1.png"><img alt="Performance" src="https://www.elsawy.me/openclassrooms/p8/screens/part2/1.png"></a> <a href="https://www.elsawy.me/openclassrooms/p8/screens/part2/2.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part2/2.png"></a></p>
<ol>
<li>
<p>Operation of continuously <strong>switching three basic views</strong> between All, Active, Completed</p>
<ul>
<li>scripting: <strong>33ms</strong></li>
<li>rendering: <strong>48ms</strong></li>
<li>memory usage: <strong>-(&lt;1)%</strong></li>
</ul>
</li>
</ol>
<p><a href="https://www.elsawy.me/openclassrooms/p8/screens/part3/1.png"><img alt="Performance" src="https://www.elsawy.me/openclassrooms/p8/screens/part3/1.png"></a> <a href="https://www.elsawy.me/openclassrooms/p8/screens/part3/2.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part3/2.png"></a></p>
<ol>
<li>
<p>Operation of <strong>marking one task completed</strong></p>
<ul>
<li>scripting: <strong>13ms</strong></li>
<li>rendering: <strong>13ms</strong></li>
<li>memory usage: <strong>-(&lt;1)%</strong></li>
</ul>
</li>
</ol>
<p><a href="https://www.elsawy.me/openclassrooms/p8/screens/part4/1.png"><img alt="Performance" src="https://www.elsawy.me/openclassrooms/p8/screens/part4/1.png"></a> <a href="https://www.elsawy.me/openclassrooms/p8/screens/part4/2.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part4/2.png"></a></p>
<ol>
<li>
<p>Operation of <strong>clearing three completed tasks</strong></p>
<ul>
<li>scripting: <strong>14ms</strong></li>
<li>rendering: <strong>10ms</strong></li>
<li>memory usage: <strong>-(&lt;1)%</strong></li>
</ul>
</li>
</ol>
<p><a href="https://www.elsawy.me/openclassrooms/p8/screens/part5/1.png"><img alt="Performance" src="https://www.elsawy.me/openclassrooms/p8/screens/part5/1.png"></a> <a href="https://www.elsawy.me/openclassrooms/p8/screens/part5/2.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part5/2.png"></a></p>
<p>Operating fully loaded application requires minimum recourses. It shows low memory usage, short scripting and rendering times..</p>
<h2 id="competitor-audit">Competitor audit</h2>
<p>According recommendation competitors webpage <a href="http://todolistme.net/">todolistme.net</a> was examined too. It is much more sophisticated solution. In addition to todo-list-app it contains following functionalities:</p>
<ul>
<li>subpages with instructions, contact information and development options,</li>
<li>registration,</li>
<li>synchronizing,</li>
<li>printing,</li>
<li>commercials,</li>
<li>multiple lists,</li>
<li>sorting,</li>
<li>drag and drop reordering.</li>
</ul>
<p>As these two apps differ a lot and <strong>todolistme</strong> is far more developed solution only basic parameters comparison was analyzed.
There is results of basic audit for <strong>todolistme</strong> page beneath.</p>
<h3 id="loading-todolistme">Loading "todolistme"</h3>
<p><em>(The worst achieved result)</em></p>
<ul>
<li>Transferred: <strong>1000KB</strong></li>
<li>Transfer time: <strong>3870ms</strong></li>
<li>DOM loads: <strong>1320ms</strong></li>
<li>Page loads in: <strong>3300ms</strong></li>
<li>JS memory heap: <strong>15.8 - 28.4MB</strong></li>
</ul>
<p>The majority of loading time is done by JS scripting - over 60%, while rendering and sources loading, painting take less approximately 10%. Memory required by application to start is over 28MB.</p>
<p>Loading analysis results are available below:</p>
<table class="docutils">
<thead>
<tr>
<th><a href="https://www.elsawy.me/openclassrooms/p8/screens/part6/1.png"><img alt="Overview" src="https://www.elsawy.me/openclassrooms/p8/screens/part6/1.png"></a></th>
<th><a href="https://www.elsawy.me/openclassrooms/p8/screens/part6/2.png"><img alt="Performance" src="https://www.elsawy.me/openclassrooms/p8/screens/part6/2.png"></a></th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://www.elsawy.me/openclassrooms/p8/screens/part6/3.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part6/3.png"></a></td>
<td><a href="https://www.elsawy.me/openclassrooms/p8/screens/part6/4.png"><img alt="Scripting" src="https://www.elsawy.me/openclassrooms/p8/screens/part6/4.png"></a></td>
</tr>
<tr>
<td><a href="https://www.elsawy.me/openclassrooms/p8/screens/part6/5.png"><img alt="Memory" src="https://www.elsawy.me/openclassrooms/p8/screens/part6/5.png"></a></td>
</tr>
</tbody>
</table>
<h2 id="competitor-comparison">Competitor comparison</h2>
<p>Application comparison looks as follows:</p>
<table class="docutils">
<thead>
<tr>
<th>&nbsp;</th>
<th>todo-list-app</th>
<th>todolistme</th>
</tr>
</thead>
<tbody>
<tr>
<td>Transferred:</td>
<td><strong>65.4 KB</strong></td>
<td><strong>1000 KB</strong></td>
</tr>
<tr>
<td>Transfer time:</td>
<td><strong>449ms</strong></td>
<td><strong>3870ms</strong></td>
</tr>
<tr>
<td>DOM loads:</td>
<td><strong>288ms</strong></td>
<td><strong>1320ms</strong></td>
</tr>
<tr>
<td>Page loads in:</td>
<td><strong>284ms</strong></td>
<td><strong>3300ms</strong></td>
</tr>
<tr>
<td>JS memory heap:</td>
<td><strong>4.1 - 4.4MB</strong></td>
<td><strong>15.8 - 28.4MB</strong></td>
</tr>
</tbody>
</table>
<h3 id="summary">Summary</h3>
<h4 id="todolistme">todolistme</h4>
<p><strong><em>Pros (+)</em></strong></p>
<ul>
<li>Ready to use and sophisticated solution</li>
<li>Plenty of useful functionalities</li>
<li>Custom design</li>
<li>Number of well optimized images for better user experience and well optimized css</li>
<li>Well supported</li>
</ul>
<p><strong><em>Cons (-)</em></strong></p>
<ul>
<li>Loading time</li>
<li>Memory consumption</li>
<li>Overall performance strongly influenced by internal JavaScript</li>
<li>Number of third party scripts requests before and after DOM loaded</li>
<li>Commercial that delays loading and increases data transfer</li>
<li>large number of global variables</li>
</ul>
<h4 id="todo-list-app">todo-list-app</h4>
<p><strong><em>Pros (+)</em></strong></p>
<ul>
<li>Ready to use or develop as a module</li>
<li>Fast loading and operating</li>
<li>Low memory consumption</li>
<li>Low data transfer</li>
<li>Based on MVC model easy to understand and develop</li>
<li>Well commented code</li>
<li>Minimalistic design</li>
</ul>
<p><strong><em>Cons (-)</em></strong></p>
<ul>
<li>Limited functionality</li>
<li>Still requires remote storage functionality</li>
</ul>
<hr>
<h2 id="conclusions">Conclusions</h2>
<p>App <strong><em>todo-list-app</em></strong> performs very efficient comparing to competitor. There is a space for further developments with regards of keeping app small and quick. It would be optimal to use dedicated CSS and continuing using vanilla JavaScript.</p>
<p>To-do-app can be developed as a sole application as well as a very efficient module to be combined in a larger project. One of the key challenges is to chose appropriate storage solution, that will allow to maintain its biggest advantages:</p>
<ul>
<li>simplicity</li>
<li>speed</li>
<li>low recourses demand</li>
</ul>
</div>