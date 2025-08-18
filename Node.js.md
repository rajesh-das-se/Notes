---


---

<h2 id="what-is-node.js">1.  What is Node.js?</h2>
<p><strong>Node.js</strong> is a runtime environment that allows you to run <strong>JavaScript on the server-side</strong> (outside the browser). It’s built on <strong>Google Chrome’s V8 JavaScript engine</strong>, which makes it super fast and efficient.</p>
<ul>
<li>
<p><strong>Used for:</strong> Building scalable, high-performance backend services like APIs, web apps, real-time applications (like chat apps), and more.</p>
</li>
<li>
<p><strong>Why it’s popular:</strong></p>
<ul>
<li>
<p>Uses JavaScript (a language many developers already know)</p>
</li>
<li>
<p>Non-blocking and event-driven (great for handling many connections at once)</p>
</li>
<li>
<p>Has a rich ecosystem of packages via <strong>npm</strong> (Node Package Manager)</p>
</li>
</ul>
</li>
</ul>
<h2 id="how-does-node.js-work">2.  How does Node.js work?</h2>
<p>Node.js is a <strong>runtime environment</strong> that allows you to run JavaScript code on the server-side. Originally, JavaScript was designed only to run in the browser, but Node.js enables developers to use JavaScript outside the browser as well — for things like server-side APIs, backend systems, file operations, etc.</p>
<p>To understand how Node.js works in-depth, let’s break it down:</p>
<hr>
<h3 id="🧠-core-concepts-of-node.js">🧠 Core Concepts of Node.js:</h3>
<h4 id="v8-javascript-engine">1. <strong>V8 JavaScript Engine</strong></h4>
<ul>
<li>
<p>Node.js uses <strong>Google’s V8 engine</strong>, the same engine that powers Chrome.</p>
</li>
<li>
<p>V8 compiles JavaScript code directly to <strong>machine code</strong> using Just-In-Time (JIT) compilation, which makes it <strong>very fast</strong>.</p>
</li>
</ul>
<h4 id="single-threaded-event-loop">2. <strong>Single-Threaded Event Loop</strong></h4>
<ul>
<li>
<p>Node.js operates on a <strong>single-threaded</strong> model using the <strong>event loop</strong>.</p>
</li>
<li>
<p>Instead of creating multiple threads like traditional servers (e.g., Apache, Java), Node.js handles many connections <strong>concurrently</strong> using <strong>non-blocking I/O</strong>.</p>
</li>
</ul>
<hr>
<h3 id="🧩-architecture-step-by-step-flow">🧩 Architecture: Step-by-Step Flow</h3>
<h4 id="lets-say-a-node.js-server-handles-an-http-request">Let’s say a Node.js server handles an HTTP request:</h4>
<ol>
<li>
<p><strong>Incoming request received</strong></p>
<ul>
<li>Client makes a request (e.g., API call).</li>
</ul>
</li>
<li>
<p><strong>Event Loop</strong></p>
<ul>
<li>
<p>The request enters the <strong>event loop</strong>.</p>
</li>
<li>
<p>If the request is <strong>simple and synchronous</strong> (e.g., return a string), Node.js processes it directly.</p>
</li>
</ul>
</li>
<li>
<p><strong>Non-blocking Tasks → Libuv Thread Pool</strong></p>
<ul>
<li>
<p>If the request involves a <strong>time-consuming task</strong> (e.g., file system, database), it’s <strong>delegated</strong> to a separate thread in the <strong>libuv thread pool</strong> (Node.js uses a library called <strong>libuv</strong> for this).</p>
</li>
<li>
<p>Meanwhile, the event loop <strong>continues</strong> handling other requests.</p>
</li>
</ul>
</li>
<li>
<p><strong>Callback Queue</strong></p>
<ul>
<li>Once the async task is done, the <strong>callback</strong> is placed in the <strong>callback queue</strong>.</li>
</ul>
</li>
<li>
<p><strong>Event Loop (again)</strong></p>
<ul>
<li>The event loop picks the callback from the queue and executes it when the main stack is free.</li>
</ul>
</li>
</ol>
<hr>
<h3 id="📦-modules-system">📦 Modules System</h3>
<ul>
<li>
<p>Node.js uses <strong>CommonJS module system</strong>.</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// importing built-in module</span>
<span class="token keyword">const</span> myFunc <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./myModule'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// importing custom module</span>

</code></pre>
</li>
</ul>
<hr>
<h3 id="🛠-internal-components">🛠 Internal Components</h3>

<table>
<thead>
<tr>
<th>Component</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V8 Engine</strong></td>
<td>Executes JavaScript code</td>
</tr>
<tr>
<td><strong>Libuv</strong></td>
<td>Handles the thread pool, event loop, async I/O</td>
</tr>
<tr>
<td><strong>Event Loop</strong></td>
<td>Core mechanism for managing asynchronous operations</td>
</tr>
<tr>
<td><strong>C++ Bindings</strong></td>
<td>Connects JavaScript code to low-level system APIs</td>
</tr>
<tr>
<td><strong>Node APIs</strong></td>
<td>Built-in modules like fs, http, net, etc.</td>
</tr>
<tr>
<td><strong>Modules</strong></td>
<td>Reusable blocks of functionality (like <code>require</code>, <code>module.exports</code>)</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔁-event-loop-phases-internally">🔁 Event Loop Phases (Internally)</h3>
<p>Node.js event loop has different <strong>phases</strong>:</p>
<ol>
<li>
<p><strong>Timers</strong> → <code>setTimeout</code>, <code>setInterval</code></p>
</li>
<li>
<p><strong>Pending Callbacks</strong></p>
</li>
<li>
<p><strong>Idle, Prepare</strong></p>
</li>
<li>
<p><strong>Poll</strong> → Retrieve new I/O events</p>
</li>
<li>
<p><strong>Check</strong> → <code>setImmediate()</code></p>
</li>
<li>
<p><strong>Close Callbacks</strong> → <code>socket.on('close', …)</code></p>
</li>
</ol>
<hr>
<h3 id="🔥-why-is-node.js-fast">🔥 Why is Node.js Fast?</h3>
<ul>
<li>
<p><strong>Non-blocking I/O</strong>: Doesn’t wait for tasks to finish before continuing.</p>
</li>
<li>
<p><strong>Single-threaded</strong>: Avoids context-switching overhead.</p>
</li>
<li>
<p><strong>Event-driven</strong>: Efficient handling of thousands of concurrent connections.</p>
</li>
</ul>
<hr>
<h3 id="🛑-when-not-to-use-node.js">🛑 When NOT to use Node.js?</h3>
<ul>
<li>
<p>CPU-intensive tasks (like image processing or machine learning) can block the event loop.</p>
</li>
<li>
<p>In such cases, use <strong>worker threads</strong>, <strong>offloading to microservices</strong>, or use languages like Python/Java/C++.</p>
</li>
</ul>
<h2 id="what-are-the-main-features-of-node.js">3.  What are the main features of Node.js?</h2>
<h3 id="asynchronous-and-event-driven">1. <strong>Asynchronous and Event-Driven</strong></h3>
<ul>
<li>
<p>All APIs in Node.js are non-blocking (asynchronous).</p>
</li>
<li>
<p>Node uses an <strong>event-driven architecture</strong> to handle multiple requests simultaneously without waiting for any single operation to complete.</p>
</li>
<li>
<p>Example: File reading, DB queries, etc., happen in the background.</p>
</li>
</ul>
<hr>
<h3 id="single-threaded-but-highly-scalable">2. <strong>Single-Threaded but Highly Scalable</strong></h3>
<ul>
<li>
<p>Uses a <strong>single-threaded event loop</strong> model.</p>
</li>
<li>
<p>Handles thousands of concurrent connections without creating new threads for each one.</p>
</li>
<li>
<p>Great for building high-performance applications like chat servers and APIs.</p>
</li>
</ul>
<hr>
<h3 id="very-fast-thanks-to-v8-engine">3. <strong>Very Fast (Thanks to V8 Engine)</strong></h3>
<ul>
<li>
<p>Node.js is built on <strong>Google Chrome’s V8 JavaScript engine</strong>.</p>
</li>
<li>
<p>JavaScript code is compiled directly to machine code, making it super fast in execution.</p>
</li>
</ul>
<hr>
<h3 id="cross-platform">4. <strong>Cross-Platform</strong></h3>
<ul>
<li>
<p>Node.js works on Windows, macOS, and Linux.</p>
</li>
<li>
<p>You can build apps that run on any OS.</p>
</li>
</ul>
<hr>
<h3 id="huge-ecosystem-via-npm">5. <strong>Huge Ecosystem via npm</strong></h3>
<ul>
<li>
<p><strong>npm (Node Package Manager)</strong> provides access to thousands of open-source packages/modules.</p>
</li>
<li>
<p>Example: Express (for web servers), Mongoose (for MongoDB), <a href="http://Socket.io">Socket.io</a> (for real-time apps), etc.</p>
</li>
</ul>
<hr>
<h3 id="no-buffering">6. <strong>No Buffering</strong></h3>
<ul>
<li>
<p>Node.js applications <strong>never buffer data</strong>. They output data in chunks.</p>
</li>
<li>
<p>This is especially useful for streaming applications like video or audio streaming.</p>
</li>
</ul>
<hr>
<h3 id="built-in-libraries">7. <strong>Built-in Libraries</strong></h3>
<ul>
<li>Has built-in modules (like <code>http</code>, <code>fs</code>, <code>path</code>, <code>events</code>, etc.) for handling core functionalities like web server creation, file handling, and events.</li>
</ul>
<hr>
<h3 id="real-time-data-handling">8. <strong>Real-Time Data Handling</strong></h3>
<ul>
<li>
<p>Ideal for real-time applications like chat apps, gaming, and collaborative tools.</p>
</li>
<li>
<p>Combined with libraries like <strong><a href="http://Socket.io">Socket.io</a></strong>, Node.js excels at real-time, two-way communication between client and server.</p>
</li>
</ul>
<hr>
<h3 id="community-support">9. <strong>Community Support</strong></h3>
<ul>
<li>
<p>Massive and active developer community.</p>
</li>
<li>
<p>Tons of tutorials, packages, and tools are readily available.</p>
</li>
</ul>
<h2 id="what-is-the-difference-between-node.js-and-javascript">4.  What is the difference between Node.js and JavaScript?</h2>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>JavaScript</strong></th>
<th><strong>Node.js</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Type</strong></td>
<td>Programming Language</td>
<td>Runtime Environment</td>
</tr>
<tr>
<td><strong>Where it runs</strong></td>
<td>In the browser (e.g., Chrome, Firefox)</td>
<td>On the server (outside the browser)</td>
</tr>
<tr>
<td><strong>Purpose</strong></td>
<td>Mostly for client-side (frontend) tasks like DOM manipulation, form validation, etc.</td>
<td>Mostly for server-side tasks like handling HTTP requests, reading/writing files, accessing databases</td>
</tr>
<tr>
<td><strong>APIs available</strong></td>
<td>Has browser APIs (like <code>document</code>, <code>window</code>, <code>fetch</code>)</td>
<td>Has system-level APIs (like <code>fs</code> for file system, <code>http</code>, <code>os</code>)</td>
</tr>
<tr>
<td><strong>Examples</strong></td>
<td><code>document.getElementById()</code></td>
<td><code>fs.readFile('file.txt')</code></td>
</tr>
</tbody>
</table><p>👉 <strong>In short</strong>:</p>
<ul>
<li><strong>JavaScript</strong> is the language.</li>
<li><strong>Node.js</strong> is an environment that lets you run JavaScript <strong>outside the browser</strong>, on a server.</li>
</ul>
<h2 id="why-is-node.js-single-threaded">5.  Why is Node.js single-threaded?</h2>
<p>Node.js is <strong>single-threaded by design</strong> to support its <strong>non-blocking, event-driven architecture</strong>. Here’s why:</p>
<h3 id="🧠-key-reasons">🧠 Key Reasons:</h3>
<ol>
<li>
<p><strong>Simplicity</strong></p>
<ul>
<li>A single-threaded model is easier to manage.</li>
<li>No issues with thread locking or race conditions that happen in multi-threaded environments.</li>
</ul>
</li>
<li>
<p><strong>Event Loop Mechanism</strong></p>
<ul>
<li>Node.js uses an <strong>event loop</strong> and <strong>callback queue</strong> to manage multiple tasks asynchronously.</li>
<li>Even with a single thread, Node.js can handle <strong>thousands of concurrent requests</strong> using <strong>non-blocking I/O</strong>.</li>
</ul>
</li>
<li>
<p><strong>Use Case Suitability</strong></p>
<ul>
<li>Ideal for I/O-heavy apps (e.g., APIs, real-time apps), where waiting for data (like DB results) is common.</li>
<li>Not ideal for CPU-heavy tasks, which can block the thread.</li>
</ul>
</li>
<li>
<p><strong>Background Work via libuv</strong></p>
<ul>
<li>Node.js uses a library called <strong>libuv</strong>, which internally uses a thread pool to handle file system tasks, DNS lookups, etc.</li>
<li>So while your <strong>JavaScript code runs on a single thread</strong>, heavy work can still happen in the background.</li>
</ul>
</li>
</ol>
<hr>
<h3 id="🔁-summary">🔁 Summary:</h3>
<p>Node.js is single-threaded <strong>to efficiently handle async tasks</strong> using the event loop without the complexity of thread management — and it does this <strong>really well</strong> for most web-based backend needs.</p>
<h2 id="what-is-the-event-loop-in-node.js">6.  What is the event loop in Node.js?</h2>
<p>The <strong>event loop</strong> is a mechanism in Node.js that allows <strong>non-blocking</strong>, <strong>asynchronous</strong> operations — even though Node.js runs on a <strong>single thread</strong>.</p>
<p>It’s what lets Node.js handle <strong>many tasks at once</strong>, like reading files, handling HTTP requests, or querying databases — without getting stuck waiting for each one to finish.</p>
<hr>
<h3 id="🧠-why-it-matters">🧠 Why It Matters</h3>
<p>Without the event loop, Node.js would need to wait for one task to finish before starting the next — which would make it <strong>slow</strong> and <strong>inefficient</strong>.</p>
<p>But with the event loop:</p>
<ul>
<li>
<p>Long-running tasks are handed off to background workers (via <code>libuv</code>)</p>
</li>
<li>
<p>When they finish, their result is <strong>queued</strong></p>
</li>
<li>
<p>The event loop picks them up when ready and runs their <strong>callback functions</strong></p>
</li>
</ul>
<hr>
<h3 id="🕵️‍♂️-how-it-works-step-by-step">🕵️‍♂️ How It Works (Step by Step):</h3>
<ol>
<li>
<p><strong>Your JS code runs on the main thread</strong></p>
</li>
<li>
<p>When it hits an async task (like <code>setTimeout</code> or file read), it <strong>delegates</strong> that task</p>
</li>
<li>
<p>While that task runs in the background, Node keeps executing the rest of your code</p>
</li>
<li>
<p>Once the async task is done, its <strong>callback</strong> goes to a queue</p>
</li>
<li>
<p>The <strong>event loop</strong> checks:</p>
<ul>
<li>
<p>Is the call stack empty?</p>
</li>
<li>
<p>If yes, it pulls the callback from the queue and runs it</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2 id="🧪-example">🧪 Example:</h2>
<pre class=" language-js"><code class="prism  language-js">console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Start"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token function">setTimeout</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Timeout completed"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token number">1000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"End"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h3 id="🧾-output">🧾 Output:</h3>
<pre><code>Start
End
Timeout completed

</code></pre>
<blockquote>
<p>Even though the timeout is only 1 second, Node doesn’t wait. It moves on and comes back to it later — thanks to the <strong>event loop</strong>.</p>
</blockquote>
<hr>
<h2 id="📊-visualization-simplified">📊 Visualization (Simplified):</h2>
<pre><code>MAIN THREAD
 └── JS Code
 └── Async Task → Background (via libuv)
                 └── Done? → Queue → Event Loop → Run Callback

</code></pre>
<hr>
<h2 id="🧩-bonus-event-loop-phases-advanced">🧩 Bonus: Event Loop Phases (Advanced)</h2>
<ol>
<li>
<p><strong>Timers</strong> – Executes <code>setTimeout</code> and <code>setInterval</code> callbacks</p>
</li>
<li>
<p><strong>Pending Callbacks</strong> – Handles deferred I/O errors, etc.</p>
</li>
<li>
<p><strong>Idle / Prepare</strong></p>
</li>
<li>
<p><strong>Poll</strong> – Fetch new I/O events</p>
</li>
<li>
<p><strong>Check</strong> – Executes <code>setImmediate()</code> callbacks</p>
</li>
<li>
<p><strong>Close Callbacks</strong> – Handles things like <code>socket.on('close')</code></p>
</li>
</ol>
<h2 id="explain-the-role-of-the-v8-engine-in-node.js.">7.  Explain the role of the V8 engine in Node.js.</h2>
<ul>
<li><strong>V8</strong> is Google’s open-source JavaScript engine, used in Chrome.</li>
<li>It <strong>compiles JavaScript directly into machine code</strong> (using Just-In-Time Compilation or JIT), making it super fast.</li>
</ul>
<hr>
<h3 id="🧠-role-in-node.js">🧠 Role in Node.js:</h3>
<p>Node.js uses the V8 engine to:</p>

<table>
<thead>
<tr>
<th>Role</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>🧾 <strong>Execute JavaScript</strong></td>
<td>Runs your backend JavaScript code outside of a browser.</td>
</tr>
<tr>
<td>⚡ <strong>Fast Execution</strong></td>
<td>Converts JS into machine code for faster performance.</td>
</tr>
<tr>
<td>🧹 <strong>Memory Management</strong></td>
<td>Automatically manages memory and garbage collection.</td>
</tr>
<tr>
<td>📚 <strong>Standard JS Functions</strong></td>
<td>Provides built-in JS features like <code>JSON</code>, <code>Math</code>, etc.</td>
</tr>
</tbody>
</table><h3 id="🧩-summary">🧩 Summary:</h3>
<blockquote>
<p>The V8 engine is the <strong>brain</strong> behind executing your JavaScript in Node.js, making it <strong>fast</strong>, <strong>efficient</strong>, and <strong>powerful</strong>.</p>
</blockquote>
<h2 id="what-are-the-advantages-of-using-node.js">8.  What are the advantages of using Node.js?</h2>
<h3 id="🌐-1.-full-stack-javascript">🌐 1. <strong>Full-Stack JavaScript</strong></h3>
<ul>
<li>Use <strong>JavaScript on both frontend and backend</strong>, making development faster and easier.</li>
</ul>
<hr>
<h3 id="⚡-2.-high-performance">⚡ 2. <strong>High Performance</strong></h3>
<ul>
<li>Thanks to the <strong>V8 engine</strong>, Node.js executes JavaScript very quickly.</li>
<li>Non-blocking I/O and async execution make it great for scalable apps.</li>
</ul>
<hr>
<h3 id="🔁-3.-non-blocking-io--event-driven">🔁 3. <strong>Non-Blocking I/O &amp; Event-Driven</strong></h3>
<ul>
<li>Handles thousands of requests without creating a new thread for each one.</li>
<li>Ideal for building <strong>real-time apps</strong>, APIs, and streaming services.</li>
</ul>
<hr>
<h3 id="📦-4.-rich-ecosystem-npm">📦 4. <strong>Rich Ecosystem (npm)</strong></h3>
<ul>
<li>Over <strong>1 million packages</strong> available through <strong>npm</strong>.</li>
<li>Speeds up development — from logging libraries to full frameworks like <strong>Express.js</strong>.</li>
</ul>
<hr>
<h3 id="🔄-5.-cross-platform">🔄 5. <strong>Cross-Platform</strong></h3>
<ul>
<li>Build apps for Windows, macOS, and Linux.</li>
<li>Tools like <strong>Electron</strong> let you create desktop apps with JS.</li>
</ul>
<hr>
<h3 id="👨‍👩‍👧-6.-huge-community--support">👨‍👩‍👧 6. <strong>Huge Community &amp; Support</strong></h3>
<ul>
<li>Tons of learning resources, active GitHub repos, and Stack Overflow help.</li>
</ul>
<hr>
<h3 id="🧩-7.-great-for-microservices--apis">🧩 7. <strong>Great for Microservices &amp; APIs</strong></h3>
<ul>
<li>Lightweight and efficient, making it a good choice for building <strong>REST APIs</strong>, <strong>GraphQL APIs</strong>, and <strong>microservices</strong>.</li>
</ul>
<hr>
<h3 id="🔐-8.-json-everywhere">🔐 8. <strong>JSON Everywhere</strong></h3>
<ul>
<li>Works naturally with <strong>JSON</strong>, which is the common data format for APIs and web services.</li>
</ul>
<hr>
<h3 id="✅-summary-of-node.js-advantages">✅ Summary of Node.js Advantages:</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>Benefit</th>
</tr>
</thead>
<tbody>
<tr>
<td>🧠 Single Language (JS)</td>
<td>Simpler development</td>
</tr>
<tr>
<td>⚡ Fast &amp; Efficient</td>
<td>Handles many connections</td>
</tr>
<tr>
<td>🔁 Async &amp; Non-blocking</td>
<td>Scalable &amp; real-time capable</td>
</tr>
<tr>
<td>📦 npm Packages</td>
<td>Huge ecosystem</td>
</tr>
<tr>
<td>🌍 Cross-platform</td>
<td>Flexible deployment</td>
</tr>
<tr>
<td>🧑‍💻 Big Community</td>
<td>Easy to learn &amp; debug</td>
</tr>
</tbody>
</table><h2 id="what-is-npm-how-does-it-work">9.  What is NPM? How does it work?</h2>
<p><strong>NPM (Node Package Manager)</strong> is:</p>
<ul>
<li>The <strong>default package manager</strong> for Node.js.</li>
<li>A <strong>command-line tool</strong> + a massive <strong>online repository</strong> of open-source packages.</li>
<li>Helps you <strong>install</strong>, <strong>share</strong>, and <strong>manage dependencies</strong> in your Node.js projects.</li>
</ul>
<hr>
<h3 id="🧠-how-npm-works">🧠 How NPM Works:</h3>
<ol>
<li>You create a project (<code>npm init</code>) → generates a <code>package.json</code> file.</li>
<li>You install packages (e.g., <code>express</code>, <code>lodash</code>, etc.)</li>
<li>NPM downloads the package + its dependencies from the npm registry.</li>
<li>It stores them in a folder called <code>node_modules/</code> inside your project.</li>
</ol>
<hr>
<h3 id="📚-key-files">📚 Key Files:</h3>

<table>
<thead>
<tr>
<th>File</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>package.json</code></td>
<td>Lists all your app’s dependencies, scripts, and metadata</td>
</tr>
<tr>
<td><code>package-lock.json</code></td>
<td>Locks the exact versions of installed packages</td>
</tr>
<tr>
<td><code>node_modules/</code></td>
<td>Where all packages are installed locally</td>
</tr>
</tbody>
</table><h2 id="how-do-you-install-a-package-using-npm">10.  How do you install a package using NPM?</h2>
<p>Here’s how you install a package using NPM:</p>
<h3 id="✅-step-1-initialize-a-project-if-you-haven’t-already">✅ Step 1: Initialize a project (if you haven’t already)</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> init -y
</code></pre>
<blockquote>
<p>Creates a <code>package.json</code> file.</p>
</blockquote>
<hr>
<h3 id="📦-step-2-install-a-package">📦 Step 2: Install a package</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> <span class="token operator">&lt;</span>package-name<span class="token operator">&gt;</span>
</code></pre>
<p>Example:</p>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> express
</code></pre>
<blockquote>
<p>This installs <code>express</code> and adds it to your <code>package.json</code> under <code>"dependencies"</code>.</p>
</blockquote>
<hr>
<h3 id="🔧-other-useful-npm-commands">🔧 Other Useful NPM Commands:</h3>

<table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>npm install</code></td>
<td>Installs all dependencies listed in <code>package.json</code></td>
</tr>
<tr>
<td><code>npm install -g &lt;pkg&gt;</code></td>
<td>Installs a package <strong>globally</strong> (available anywhere on your system)</td>
</tr>
<tr>
<td><code>npm uninstall &lt;pkg&gt;</code></td>
<td>Removes a package</td>
</tr>
<tr>
<td><code>npm update</code></td>
<td>Updates all packages</td>
</tr>
<tr>
<td><code>npm list</code></td>
<td>Shows installed packages</td>
</tr>
</tbody>
</table><hr>
<h3 id="🧩-bonus-tip-install-a-dev-only-package">🧩 Bonus Tip: Install a dev-only package</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> nodemon --save-dev
</code></pre>
<blockquote>
<p>Useful for tools needed only during development (like test runners, linters, etc.)</p>
</blockquote>
<h2 id="what-is-the-difference-between-dependencies-and-devdependencies-in-package.json">11.  What is the difference between <code>dependencies</code> and <code>devDependencies</code> in package.json?</h2>
<h3 id="✅-dependencies">✅ <code>dependencies</code>:</h3>
<ul>
<li>Packages your <strong>application needs to run in production</strong>.</li>
<li>Example: <code>express</code>, <code>mongoose</code>, <code>cors</code></li>
</ul>
<pre class=" language-json"><code class="prism  language-json"><span class="token string">"dependencies"</span><span class="token punctuation">:</span> <span class="token punctuation">{</span>
  <span class="token string">"express"</span><span class="token punctuation">:</span> <span class="token string">"^4.18.2"</span>
<span class="token punctuation">}</span>
</code></pre>
<blockquote>
<p>These are essential for the app to <strong>function</strong>.</p>
</blockquote>
<hr>
<h3 id="🛠-devdependencies">🛠 <code>devDependencies</code>:</h3>
<ul>
<li>Packages only needed <strong>during development</strong>, not in production.</li>
<li>Example: <code>nodemon</code>, <code>eslint</code>, <code>jest</code></li>
</ul>
<pre class=" language-json"><code class="prism  language-json"><span class="token string">"devDependencies"</span><span class="token punctuation">:</span> <span class="token punctuation">{</span>
  <span class="token string">"nodemon"</span><span class="token punctuation">:</span> <span class="token string">"^3.0.1"</span>
<span class="token punctuation">}</span>
</code></pre>
<blockquote>
<p>These help you <strong>build</strong>, <strong>test</strong>, or <strong>debug</strong>, but aren’t needed once deployed.</p>
</blockquote>
<hr>
<h3 id="💡-summary">💡 Summary:</h3>

<table>
<thead>
<tr>
<th>Type</th>
<th>Used in</th>
<th>Installed on Production?</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>dependencies</code></td>
<td>Runtime</td>
<td>✅ Yes</td>
<td><code>express</code></td>
</tr>
<tr>
<td><code>devDependencies</code></td>
<td>Development</td>
<td>❌ No</td>
<td><code>nodemon</code></td>
</tr>
</tbody>
</table><h2 id="what-is-the-purpose-of-package-lock.json">12.  What is the purpose of <code>package-lock.json</code>?</h2>
<h3 id="📘-what-it-does">📘 What It Does:</h3>
<ul>
<li><strong>Locks the exact version</strong> of every installed package (and its sub-dependencies).</li>
<li>Ensures your app behaves <strong>the same way on every machine</strong>.</li>
<li>Automatically created/updated when you run <code>npm install</code>.</li>
</ul>
<hr>
<h3 id="🧠-why-it’s-important">🧠 Why It’s Important:</h3>
<p>Without <code>package-lock.json</code>:</p>
<ul>
<li>You might install slightly <strong>different versions</strong> of dependencies every time.</li>
<li>Could lead to <strong>bugs</strong> or unexpected behavior in different environments.</li>
</ul>
<p>With <code>package-lock.json</code>:</p>
<ul>
<li>Your project is <strong>more stable and predictable</strong>.</li>
</ul>
<h2 id="how-do-you-update-a-package-in-node.js">13.  How do you update a package in Node.js?</h2>
<h3 id="🧰-option-1-update-a-specific-package">🧰 Option 1: Update a Specific Package</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> <span class="token operator">&lt;</span>package-name<span class="token operator">&gt;</span>@latest
</code></pre>
<p>Example:</p>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> express@latest
</code></pre>
<blockquote>
<p>Updates <code>express</code> to the newest version and updates your <code>package.json</code> + <code>package-lock.json</code>.</p>
</blockquote>
<hr>
<h3 id="🔧-option-2-update-all-packages-at-once">🔧 Option 2: Update All Packages at Once</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> update
</code></pre>
<blockquote>
<p>Updates all your project’s dependencies to the version ranges listed in <code>package.json</code>.</p>
</blockquote>
<hr>
<h3 id="🧪-bonus-check-for-outdated-packages">🧪 Bonus: Check for outdated packages</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> outdated
</code></pre>
<p>This shows:</p>
<ul>
<li>Current version</li>
<li>Wanted version (based on your version range)</li>
<li>Latest available version</li>
</ul>
<h2 id="how-do-you-create-a-simple-http-server-in-node.js">14.  How do you create a simple HTTP server in Node.js?</h2>
<h3 id="📁-1.-create-a-file-named-server.js">📁 1. Create a file named <code>server.js</code></h3>
<h3 id="✏️-2.-add-the-following-code">✏️ 2. Add the following code:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Import the built-in HTTP module</span>
<span class="token keyword">const</span> http <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'http'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Define the server port</span>
<span class="token keyword">const</span> PORT <span class="token operator">=</span> <span class="token number">3000</span><span class="token punctuation">;</span>

<span class="token comment">// Create the server</span>
<span class="token keyword">const</span> server <span class="token operator">=</span> http<span class="token punctuation">.</span><span class="token function">createServer</span><span class="token punctuation">(</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token comment">// Set the response header</span>
  res<span class="token punctuation">.</span><span class="token function">writeHead</span><span class="token punctuation">(</span><span class="token number">200</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> <span class="token string">'Content-Type'</span><span class="token punctuation">:</span> <span class="token string">'text/plain'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Send response content</span>
  res<span class="token punctuation">.</span><span class="token function">end</span><span class="token punctuation">(</span><span class="token string">'Hello, world! This is a Node.js server.'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Start listening on the defined port</span>
server<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span>PORT<span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`🚀 Server is running at http://localhost:</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>PORT<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="▶️-3.-run-the-server">▶️ 3. Run the server</h3>
<p>Open your terminal and run:</p>
<pre class=" language-bash"><code class="prism  language-bash">node server.js
</code></pre>
<hr>
<h3 id="🌍-4.-test-it">🌍 4. Test it</h3>
<p>Open your browser and go to:</p>
<pre><code>http://localhost:3000
</code></pre>
<p>You should see:</p>
<pre><code>Hello, world! This is a Node.js server.
</code></pre>
<hr>
<h3 id="💡-what’s-happening-here">💡 What’s Happening Here?</h3>

<table>
<thead>
<tr>
<th>Line</th>
<th>What It Does</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>require('http')</code></td>
<td>Loads Node.js’s built-in HTTP module</td>
</tr>
<tr>
<td><code>http.createServer(...)</code></td>
<td>Creates a new web server</td>
</tr>
<tr>
<td><code>res.writeHead(...)</code></td>
<td>Sets response headers</td>
</tr>
<tr>
<td><code>res.end(...)</code></td>
<td>Sends the response and ends the request</td>
</tr>
<tr>
<td><code>server.listen(...)</code></td>
<td>Starts the server and listens on a port</td>
</tr>
</tbody>
</table><h2 id="what-are-commonjs-modules-in-node.js">15.  What are CommonJS modules in Node.js?</h2>
<p><strong>CommonJS (CJS)</strong> is the default <strong>module system</strong> used by Node.js (especially in older projects).</p>
<p>It allows you to:</p>
<ul>
<li><strong>Export functions, objects, or values</strong> from one file</li>
<li><strong>Import</strong> them into another file using <code>require</code></li>
</ul>
<hr>
<h3 id="📁-example">📁 Example:</h3>
<h4 id="👉-math.js-module-file">👉 <code>math.js</code> (module file)</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">function</span> <span class="token function">add</span><span class="token punctuation">(</span>a<span class="token punctuation">,</span> b<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> a <span class="token operator">+</span> b<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

module<span class="token punctuation">.</span>exports <span class="token operator">=</span> add<span class="token punctuation">;</span> <span class="token comment">// Exporting using CommonJS</span>
</code></pre>
<h4 id="👉-app.js-main-file">👉 <code>app.js</code> (main file)</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> add <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./math'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Importing using require</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token function">add</span><span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Output: 5</span>
</code></pre>
<hr>
<h3 id="🧠-summary-of-commonjs">🧠 Summary of CommonJS:</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>File extension</td>
<td><code>.js</code></td>
</tr>
<tr>
<td>Import syntax</td>
<td><code>require()</code></td>
</tr>
<tr>
<td>Export syntax</td>
<td><code>module.exports</code> or <code>exports</code></td>
</tr>
<tr>
<td>Used in</td>
<td>Node.js (default)</td>
</tr>
<tr>
<td>Sync/Async</td>
<td><strong>Synchronous</strong></td>
</tr>
</tbody>
</table><h2 id="what-is-the-difference-between-require-and-import-in-node.js">16.  What is the difference between <code>require</code> and <code>import</code> in Node.js?</h2>
<h3 id="🆚-require-vs-import">🆚 <code>require</code> vs <code>import</code></h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><code>require</code> (CommonJS)</th>
<th><code>import</code> (ES Modules - ESM)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Syntax</td>
<td><code>const pkg = require('pkg')</code></td>
<td><code>import pkg from 'pkg'</code></td>
</tr>
<tr>
<td>Module System</td>
<td>CommonJS</td>
<td>ES Modules (ECMAScript Modules)</td>
</tr>
<tr>
<td>Execution</td>
<td>Synchronous</td>
<td>Asynchronous</td>
</tr>
<tr>
<td>Default in Node</td>
<td>Yes (for <code>.js</code> files)</td>
<td>No (requires <code>.mjs</code> or <code>type: "module"</code>)</td>
</tr>
<tr>
<td>Used in</td>
<td>Node.js (Classic style)</td>
<td>Modern JS (Browsers, modern Node.js)</td>
</tr>
<tr>
<td>File Extension</td>
<td><code>.js</code></td>
<td><code>.mjs</code> or <code>.js</code> with <code>"type": "module"</code></td>
</tr>
</tbody>
</table><hr>
<h3 id="💡-example-using-import-es-module">💡 Example using <code>import</code> (ES Module)</h3>
<p>In <code>package.json</code>, add:</p>
<pre class=" language-json"><code class="prism  language-json"><span class="token string">"type"</span><span class="token punctuation">:</span> <span class="token string">"module"</span>
</code></pre>
<p>Then in your files:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// math.js</span>
<span class="token keyword">export</span> <span class="token keyword">function</span> <span class="token function">add</span><span class="token punctuation">(</span>a<span class="token punctuation">,</span> b<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> a <span class="token operator">+</span> b<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// app.js</span>
<span class="token keyword">import</span> <span class="token punctuation">{</span> add <span class="token punctuation">}</span> <span class="token keyword">from</span> <span class="token string">'./math.js'</span><span class="token punctuation">;</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token function">add</span><span class="token punctuation">(</span><span class="token number">3</span><span class="token punctuation">,</span> <span class="token number">4</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-quick-tip">✅ Quick Tip:</h3>
<ul>
<li>Use <strong>CommonJS (<code>require</code>)</strong> for compatibility and simpler setups.</li>
<li>Use <strong>ES Modules (<code>import</code>)</strong> if you’re writing modern, browser-compatible JS or using TypeScript/modern tooling.</li>
</ul>
<h2 id="how-do-you-export-functions-or-variables-from-a-module">17.  How do you export functions or variables from a module?</h2>
<p>In Node.js, you export using <strong>CommonJS syntax</strong> (with <code>module.exports</code> or <code>exports</code>) or <strong>ES Module syntax</strong> (with <code>export</code>).</p>
<hr>
<h3 id="✅-using-commonjs-require--module.exports">✅ Using <strong>CommonJS</strong> (<code>require</code> / <code>module.exports</code>)</h3>
<h4 id="👉-example-exporting-a-function">👉 Example: Exporting a function</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// math.js</span>
<span class="token keyword">function</span> <span class="token function">add</span><span class="token punctuation">(</span>a<span class="token punctuation">,</span> b<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> a <span class="token operator">+</span> b<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

module<span class="token punctuation">.</span>exports <span class="token operator">=</span> add<span class="token punctuation">;</span> <span class="token comment">// Export a single function</span>
</code></pre>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// app.js</span>
<span class="token keyword">const</span> add <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./math'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token function">add</span><span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> <span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 5</span>
</code></pre>
<hr>
<h4 id="👉-exporting-multiple-values">👉 Exporting multiple values</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// utils.js</span>
<span class="token keyword">const</span> <span class="token function-variable function">greet</span> <span class="token operator">=</span> <span class="token punctuation">(</span>name<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token template-string"><span class="token string">`Hello, </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>name<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">;</span>
<span class="token keyword">const</span> age <span class="token operator">=</span> <span class="token number">25</span><span class="token punctuation">;</span>

module<span class="token punctuation">.</span>exports <span class="token operator">=</span> <span class="token punctuation">{</span> greet<span class="token punctuation">,</span> age <span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// app.js</span>
<span class="token keyword">const</span> <span class="token punctuation">{</span> greet<span class="token punctuation">,</span> age <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./utils'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token function">greet</span><span class="token punctuation">(</span><span class="token string">'Rajesh'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Hello, Rajesh</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>age<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 25</span>
</code></pre>
<hr>
<h3 id="✅-using-es-modules-import--export">✅ Using <strong>ES Modules</strong> (<code>import</code> / <code>export</code>)</h3>
<p>First, set <code>"type": "module"</code> in <code>package.json</code>.</p>
<pre class=" language-json"><code class="prism  language-json"><span class="token punctuation">{</span>
  <span class="token string">"type"</span><span class="token punctuation">:</span> <span class="token string">"module"</span>
<span class="token punctuation">}</span>
</code></pre>
<p>Then:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// math.js</span>
<span class="token keyword">export</span> <span class="token keyword">function</span> <span class="token function">add</span><span class="token punctuation">(</span>a<span class="token punctuation">,</span> b<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> a <span class="token operator">+</span> b<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// app.js</span>
<span class="token keyword">import</span> <span class="token punctuation">{</span> add <span class="token punctuation">}</span> <span class="token keyword">from</span> <span class="token string">'./math.js'</span><span class="token punctuation">;</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token function">add</span><span class="token punctuation">(</span><span class="token number">3</span><span class="token punctuation">,</span> <span class="token number">4</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 7</span>
</code></pre>
<h2 id="what-are-global-objects-in-node.js-give-examples.">18. What are global objects in Node.js? Give examples.</h2>
<h3 id="🔍-definition">🔍 Definition:</h3>
<p>Global objects in Node.js are available <strong>anywhere in your application</strong> — no need to import them.</p>
<hr>
<h3 id="🔧-common-global-objects-in-node.js">🔧 Common <strong>Global Objects</strong> in Node.js:</h3>

<table>
<thead>
<tr>
<th>Global Object</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>__dirname</code></td>
<td>Absolute path of the directory containing the current file</td>
</tr>
<tr>
<td><code>__filename</code></td>
<td>Full path of the current file</td>
</tr>
<tr>
<td><code>global</code></td>
<td>Global scope object (like <code>window</code> in the browser)</td>
</tr>
<tr>
<td><code>process</code></td>
<td>Provides info and control over the current Node.js process</td>
</tr>
<tr>
<td><code>setTimeout()</code></td>
<td>Runs code after a delay</td>
</tr>
<tr>
<td><code>setInterval()</code></td>
<td>Runs code repeatedly at intervals</td>
</tr>
<tr>
<td><code>Buffer</code></td>
<td>Used to work with binary data</td>
</tr>
</tbody>
</table><hr>
<h3 id="📌-example-using-__dirname-and-process">📌 Example: Using <code>__dirname</code> and <code>process</code></h3>
<pre class=" language-js"><code class="prism  language-js">console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>__dirname<span class="token punctuation">)</span><span class="token punctuation">;</span>     <span class="token comment">// Prints the current folder path</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>__filename<span class="token punctuation">)</span><span class="token punctuation">;</span>    <span class="token comment">// Prints full path to this file</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>process<span class="token punctuation">.</span>version<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Prints Node.js version</span>
</code></pre>
<h2 id="what-is-the-difference-between-process.nexttick-and-setimmediate">19.  What is the difference between <code>process.nextTick()</code> and <code>setImmediate()</code>?</h2>
<p>Both <code>process.nextTick()</code> and <code>setImmediate()</code> are used in Node.js to schedule <strong>callbacks</strong>, but they work in <strong>different phases of the event loop</strong>.</p>
<p>Let’s break it down clearly and step-by-step:</p>
<hr>
<h2 id="🔁-the-event-loop-simplified">🔁 The Event Loop (Simplified)</h2>
<pre class=" language-plaintext"><code class="prism  language-plaintext">┌──────────────┐
│  timers      │ ← setTimeout, setInterval
├──────────────┤
│  pending I/O │
├──────────────┤
│  idle, prepare
├──────────────┤
│  poll        │ ← gets new I/O events
├──────────────┤
│  check       │ ← setImmediate
├──────────────┤
│  close cb    │
└──────────────┘
↑
process.nextTick() runs BETWEEN phases (after current operation, before any other)
</code></pre>
<hr>
<h2 id="⚙️-process.nexttick">⚙️ <code>process.nextTick()</code></h2>
<ul>
<li>Runs <strong>before the event loop continues</strong> to the next phase.</li>
<li>Executes <strong>immediately after</strong> the current operation completes.</li>
<li><strong>Higher priority</strong> than <code>setImmediate()</code>.</li>
<li>Use it for <strong>microtasks</strong> or <strong>critical logic</strong> that must happen before the event loop continues.</li>
</ul>
<h3 id="example">Example:</h3>
<pre class=" language-js"><code class="prism  language-js">process<span class="token punctuation">.</span><span class="token function">nextTick</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'nextTick'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'main'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="output">Output:</h4>
<pre><code>main
nextTick
</code></pre>
<hr>
<h2 id="🕓-setimmediate">🕓 <code>setImmediate()</code></h2>
<ul>
<li>Executes a callback <strong>after</strong> the current event loop phase ends.</li>
<li>Runs during the <strong>check</strong> phase of the event loop.</li>
<li>Good for <strong>deferring</strong> heavy or non-critical logic to the next loop cycle.</li>
</ul>
<h3 id="example-1">Example:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token function">setImmediate</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'setImmediate'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'main'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="output-1">Output:</h4>
<pre><code>main
setImmediate
</code></pre>
<hr>
<h2 id="🧪-combined-example">🧪 Combined Example:</h2>
<pre class=" language-js"><code class="prism  language-js"><span class="token function">setImmediate</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'setImmediate'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

process<span class="token punctuation">.</span><span class="token function">nextTick</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'nextTick'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'main'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="output-2">Output:</h4>
<pre><code>main
nextTick
setImmediate
</code></pre>
<hr>
<h2 id="✅-summary-table">✅ Summary Table</h2>

<table>
<thead>
<tr>
<th>Feature</th>
<th><code>process.nextTick()</code></th>
<th><code>setImmediate()</code></th>
</tr>
</thead>
<tbody>
<tr>
<td>Executes in phase</td>
<td>Before the event loop continues</td>
<td>In the <strong>check</strong> phase</td>
</tr>
<tr>
<td>Priority</td>
<td>Higher</td>
<td>Lower</td>
</tr>
<tr>
<td>When it runs</td>
<td>After current stack</td>
<td>After I/O events (next loop)</td>
</tr>
<tr>
<td>Use case</td>
<td>Microtasks, critical logic</td>
<td>Defer work to avoid blocking</td>
</tr>
</tbody>
</table><h2 id="how-does-node.js-handle-asynchronous-operations">20.  How does Node.js handle asynchronous operations?</h2>
<h3 id="🛠️-example-code-for-reference">🛠️ Example Code for Reference</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Start'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

fs<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>err<span class="token punctuation">,</span> data<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>err<span class="token punctuation">)</span> <span class="token keyword">throw</span> err<span class="token punctuation">;</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'File data:'</span><span class="token punctuation">,</span> data<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'End'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🔁-step-by-step-process">🔁 Step-by-Step Process</h3>
<hr>
<h3 id="program-starts-execution"><strong>1. Program Starts Execution</strong></h3>
<ul>
<li>
<p>Node.js starts executing the code <strong>line by line</strong>.</p>
</li>
<li>
<p>It encounters <code>console.log('Start')</code> and prints:</p>
</li>
</ul>
<pre><code>Start

</code></pre>
<hr>
<h3 id="asynchronous-task-is-encountered"><strong>2. Asynchronous Task is Encountered</strong></h3>
<ul>
<li>
<p>It sees <code>fs.readFile(...)</code>, which is <strong>asynchronous</strong>.</p>
</li>
<li>
<p>Instead of waiting for the file read to complete:</p>
<ul>
<li>
<p>It <strong>registers</strong> the associated callback with <code>libuv</code>.</p>
</li>
<li>
<p>Passes the task to the <strong>Thread Pool</strong> (in libuv) to read the file in the background.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3 id="main-thread-continues-execution"><strong>3. Main Thread Continues Execution</strong></h3>
<ul>
<li>
<p>Node.js does <strong>not</strong> wait for the file to be read.</p>
</li>
<li>
<p>Moves on to the next line: <code>console.log('End')</code>, and prints:</p>
</li>
</ul>
<pre><code>End

</code></pre>
<hr>
<h3 id="background-thread-finishes-the-task"><strong>4. Background Thread Finishes the Task</strong></h3>
<ul>
<li>
<p>Meanwhile, libuv (thread pool) reads the file.</p>
</li>
<li>
<p>Once reading is done, it puts the callback into the <strong>event loop’s callback queue</strong>.</p>
</li>
</ul>
<hr>
<h3 id="event-loop-picks-up-the-callback"><strong>5. Event Loop Picks Up the Callback</strong></h3>
<ul>
<li>
<p>Once the main thread finishes executing all synchronous code, the <strong>event loop</strong> picks the callback from the queue.</p>
</li>
<li>
<p>The callback is then <strong>executed</strong>, printing:</p>
</li>
</ul>
<pre><code>File data: [file contents]

</code></pre>
<hr>
<h3 id="🎯-so-the-output-is">🎯 So the Output is:</h3>
<pre><code>Start
End
File data: [file contents]

</code></pre>
<hr>
<h3 id="🧠-why-this-is-powerful">🧠 Why This is Powerful?</h3>
<ul>
<li>
<p>Node.js can handle <strong>thousands of concurrent connections</strong> or file reads.</p>
</li>
<li>
<p>Because it doesn’t block the thread for each I/O operation.</p>
</li>
</ul>
<hr>
<p>Node.js handles async operations using:</p>
<h3 id="🧱-1.-event-loop">🧱 1. <strong>Event Loop</strong></h3>
<ul>
<li>The <strong>core mechanism</strong> that checks the queue and executes tasks.</li>
<li>Continuously runs, checking for completed operations and queued callbacks.</li>
</ul>
<hr>
<h3 id="🧵-2.-callback-queue">🧵 2. <strong>Callback Queue</strong></h3>
<ul>
<li>When you do something like <code>fs.readFile()</code>, Node:
<ul>
<li><strong>delegates</strong> the task to the <strong>libuv thread pool</strong></li>
<li>once done, <strong>queues the callback</strong> to be handled later.</li>
</ul>
</li>
</ul>
<hr>
<h3 id="🧰-3.-non-blocking-io">🧰 3. <strong>Non-blocking I/O</strong></h3>
<ul>
<li>Instead of waiting for tasks like file reads or HTTP calls to complete, Node <strong>continues execution</strong>.</li>
<li>The results come back <strong>later via callbacks, Promises, or async/await</strong>.</li>
</ul>
<hr>
<h3 id="✅-4.-async-patterns-supported-in-node.js">✅ 4. <strong>Async Patterns Supported in Node.js</strong></h3>

<table>
<thead>
<tr>
<th>Pattern</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>Callbacks</td>
<td><code>fs.readFile('file.txt', (err, data) =&gt; {})</code></td>
</tr>
<tr>
<td>Promises</td>
<td><code>fetch('url').then(res =&gt; res.json())</code></td>
</tr>
<tr>
<td>async/await</td>
<td><code>const res = await fetch('url')</code></td>
</tr>
<tr>
<td>Events</td>
<td><code>eventEmitter.on('done', callback)</code></td>
</tr>
</tbody>
</table><h2 id="explain-the-difference-between-synchronous-and-asynchronous-programming-in-node.js.">21.  Explain the difference between synchronous and asynchronous programming in Node.js.</h2>
<h3 id="🕓-1.-synchronous-programming">🕓 1. <strong>Synchronous Programming</strong></h3>
<ul>
<li>Tasks are executed <strong>one after another</strong>.</li>
<li>Each task <strong>blocks</strong> the next one until it finishes.</li>
<li>If a task takes time (like reading a file), everything else waits.</li>
</ul>
<h3 id="📦-example">📦 Example:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> data <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">readFileSync</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// blocking</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'End'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="🧾-output-1">🧾 Output:</h3>
<pre><code>[file contents]
End
</code></pre>
<blockquote>
<p>🛑 <code>readFileSync</code> blocks execution until the file is read.</p>
</blockquote>
<hr>
<h3 id="⚡-2.-asynchronous-programming">⚡ 2. <strong>Asynchronous Programming</strong></h3>
<ul>
<li>Tasks are executed <strong>without blocking</strong> the next task.</li>
<li>Long operations (like file read, API call) run in the <strong>background</strong>.</li>
<li>A <strong>callback, promise, or async/await</strong> handles the result later.</li>
</ul>
<h3 id="📦-example-1">📦 Example:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

fs<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>err<span class="token punctuation">,</span> data<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span> <span class="token comment">// non-blocking</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>err<span class="token punctuation">)</span> <span class="token keyword">throw</span> err<span class="token punctuation">;</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'End'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="🧾-output-2">🧾 Output:</h3>
<pre><code>End
[file contents]
</code></pre>
<blockquote>
<p>✅ The file is read in the background, and <code>console.log('End')</code> doesn’t wait.</p>
</blockquote>
<hr>
<h3 id="🔍-key-differences">🔍 Key Differences</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>Synchronous</th>
<th>Asynchronous</th>
</tr>
</thead>
<tbody>
<tr>
<td>Execution</td>
<td>Line-by-line, in order</td>
<td>Can skip and return later</td>
</tr>
<tr>
<td>Blocking</td>
<td>Blocks further code</td>
<td>Doesn’t block</td>
</tr>
<tr>
<td>Performance</td>
<td>Slower for I/O-heavy tasks</td>
<td>Faster and scalable</td>
</tr>
<tr>
<td>Code Style</td>
<td>Simple but less efficient</td>
<td>Requires callbacks/promises</td>
</tr>
<tr>
<td>Use in Node.js</td>
<td>Rare for production</td>
<td>Default/Recommended</td>
</tr>
</tbody>
</table><hr>
<h3 id="🎯-in-node.js">🎯 In Node.js:</h3>
<ul>
<li><strong>Synchronous</strong> is used when you must wait (e.g., during startup).</li>
<li><strong>Asynchronous</strong> is used <strong>most of the time</strong> for handling I/O, HTTP requests, database calls, etc.</li>
</ul>
<h2 id="what-are-streams-in-node.js-explain-their-types.">22.  What are Streams in Node.js? Explain their types.</h2>
<p><strong>Streams</strong> are objects that let you <strong>read</strong> data from a source or <strong>write</strong> data to a destination <strong>in chunks</strong> — instead of loading the entire data into memory.</p>
<p>They are <strong>event-driven</strong>, <strong>asynchronous</strong>, and perfect for handling large files, audio/video, etc.</p>
<hr>
<h3 id="🚚-why-use-streams">🚚 Why Use Streams?</h3>
<ul>
<li>Efficient memory usage</li>
<li>Faster processing</li>
<li>Ideal for big files or real-time data (e.g., video streaming, file uploads)</li>
</ul>
<hr>
<h3 id="📦-types-of-streams-in-node.js">📦 Types of Streams in Node.js</h3>
<p>There are <strong>4 main types</strong> of streams:</p>

<table>
<thead>
<tr>
<th>Type</th>
<th>Description</th>
<th>Example Use Case</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Readable</strong></td>
<td>Can be <strong>read</strong> from</td>
<td>Reading a file, HTTP request</td>
</tr>
<tr>
<td><strong>Writable</strong></td>
<td>Can be <strong>written</strong> to</td>
<td>Writing to a file, HTTP response</td>
</tr>
<tr>
<td><strong>Duplex</strong></td>
<td>Can be read from <strong>and</strong> written to</td>
<td>TCP sockets</td>
</tr>
<tr>
<td><strong>Transform</strong></td>
<td>Like Duplex, but can <strong>modify</strong> data</td>
<td>Compressing or encrypting data</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔄-visual-example">🔄 Visual Example:</h3>
<pre><code>Readable Stream  →  Transform Stream  →  Writable Stream
    (file)          (e.g. gzip/compress)       (file)
</code></pre>
<hr>
<h3 id="🧪-simple-examples">🧪 Simple Examples</h3>
<h3 id="readable-stream-reading-a-file">1. <strong>Readable Stream</strong> (Reading a file)</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> readStream <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createReadStream</span><span class="token punctuation">(</span><span class="token string">'input.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

readStream<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'data'</span><span class="token punctuation">,</span> chunk <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Received chunk:'</span><span class="token punctuation">,</span> chunk<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="writable-stream-writing-to-a-file">2. <strong>Writable Stream</strong> (Writing to a file)</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> writeStream <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createWriteStream</span><span class="token punctuation">(</span><span class="token string">'output.txt'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

writeStream<span class="token punctuation">.</span><span class="token function">write</span><span class="token punctuation">(</span><span class="token string">'Hello, world!\n'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
writeStream<span class="token punctuation">.</span><span class="token function">end</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="piping-streams-read--write">3. <strong>Piping Streams</strong> (Read + Write)</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> read <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createReadStream</span><span class="token punctuation">(</span><span class="token string">'input.txt'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> write <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createWriteStream</span><span class="token punctuation">(</span><span class="token string">'output.txt'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

read<span class="token punctuation">.</span><span class="token function">pipe</span><span class="token punctuation">(</span>write<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// pipes data from read stream to write stream</span>
</code></pre>
<hr>
<h3 id="transform-stream-e.g.-gzip-compression">4. <strong>Transform Stream</strong> (e.g., gzip compression)</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> zlib <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'zlib'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> read <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createReadStream</span><span class="token punctuation">(</span><span class="token string">'input.txt'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> write <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createWriteStream</span><span class="token punctuation">(</span><span class="token string">'input.txt.gz'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> gzip <span class="token operator">=</span> zlib<span class="token punctuation">.</span><span class="token function">createGzip</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

read<span class="token punctuation">.</span><span class="token function">pipe</span><span class="token punctuation">(</span>gzip<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">pipe</span><span class="token punctuation">(</span>write<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h2 id="what-is-the-difference-between-fs.readfile-and-fs.createreadstream">23.  What is the difference between <code>fs.readFile()</code> and <code>fs.createReadStream()</code>?</h2>
<p>Both <code>fs.readFile()</code> and <code>fs.createReadStream()</code> are used to read files in Node.js, but they work <strong>very differently</strong> and are suited to different use cases.</p>
<p>Let’s break it down clearly:</p>
<hr>
<h3 id="🆚-fs.readfile-vs-fs.createreadstream">🆚 <code>fs.readFile()</code> vs <code>fs.createReadStream()</code></h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><code>fs.readFile()</code></th>
<th><code>fs.createReadStream()</code></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Type</strong></td>
<td>Asynchronous function</td>
<td>Readable Stream</td>
</tr>
<tr>
<td><strong>Reads</strong></td>
<td>Entire file into memory</td>
<td>File in small chunks (streamed)</td>
</tr>
<tr>
<td><strong>Memory usage</strong></td>
<td>High for large files</td>
<td>Low – reads bit by bit</td>
</tr>
<tr>
<td><strong>Performance</strong></td>
<td>Slower for large files</td>
<td>Faster and efficient for big files</td>
</tr>
<tr>
<td><strong>Callback or Stream?</strong></td>
<td>Callback-based</td>
<td>Event-based (stream events like <code>data</code>, <code>end</code>)</td>
</tr>
<tr>
<td><strong>Best for</strong></td>
<td>Small files</td>
<td>Large files, real-time processing</td>
</tr>
</tbody>
</table><hr>
<h3 id="🧪-example-fs.readfile">🧪 Example: <code>fs.readFile()</code></h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

fs<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'largeFile.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>err<span class="token punctuation">,</span> data<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>err<span class="token punctuation">)</span> <span class="token keyword">throw</span> err<span class="token punctuation">;</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'File content:'</span><span class="token punctuation">,</span> data<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<ul>
<li>Loads the <strong>entire file</strong> into memory before printing.</li>
<li><strong>Not suitable</strong> for very large files (can crash your app).</li>
</ul>
<hr>
<h3 id="🧪-example-fs.createreadstream">🧪 Example: <code>fs.createReadStream()</code></h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> readStream <span class="token operator">=</span> fs<span class="token punctuation">.</span><span class="token function">createReadStream</span><span class="token punctuation">(</span><span class="token string">'largeFile.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

readStream<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'data'</span><span class="token punctuation">,</span> chunk <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Chunk:'</span><span class="token punctuation">,</span> chunk<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

readStream<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'end'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Done reading file.'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<ul>
<li>Reads the file in <strong>chunks</strong>.</li>
<li>Better for performance and memory.</li>
<li>Ideal for streaming video, large logs, etc.</li>
</ul>
<hr>
<h3 id="📌-summary">📌 Summary</h3>
<ul>
<li>
<p>Use <code>fs.readFile()</code> when:</p>
<ul>
<li>The file is small</li>
<li>You need the entire file content immediately</li>
</ul>
</li>
<li>
<p>Use <code>fs.createReadStream()</code> when:</p>
<ul>
<li>The file is large</li>
<li>You want to process data as it arrives (e.g., line-by-line, streaming)</li>
</ul>
</li>
</ul>
<h2 id="what-are-buffers-in-node.js">24.  What are buffers in Node.js?</h2>
<p>Buffers are a <strong>core concept</strong> in Node.js, especially when dealing with <strong>binary data</strong> (like files, streams, or network packets).</p>
<hr>
<h3 id="🧠-what-is-a-buffer">🧠 What is a Buffer?</h3>
<p>A <strong>Buffer</strong> is a temporary storage area for <strong>raw binary data</strong>.</p>
<ul>
<li>It’s like an array of bytes.</li>
<li>Used when handling binary data <strong>directly</strong> — without converting it to strings.</li>
<li>Especially useful with <strong>streams</strong>, <strong>file systems</strong>, and <strong>networking</strong>.</li>
</ul>
<p>Node.js uses the <code>Buffer</code> class to handle this.</p>
<hr>
<h3 id="🧪-example-1">🧪 Example</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> buffer <span class="token operator">=</span> Buffer<span class="token punctuation">.</span><span class="token keyword">from</span><span class="token punctuation">(</span><span class="token string">'Hello'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>buffer<span class="token punctuation">)</span><span class="token punctuation">;</span>         <span class="token comment">// &lt;Buffer 48 65 6c 6c 6f&gt;</span>
console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>buffer<span class="token punctuation">.</span><span class="token function">toString</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 'Hello'</span>
</code></pre>
<ul>
<li><code>'Hello'</code> is stored as a series of bytes in memory.</li>
<li><code>Buffer.from()</code> creates a buffer from the string.</li>
<li><code>buffer.toString()</code> converts it back to human-readable form.</li>
</ul>
<hr>
<h3 id="⚙️-why-buffers">⚙️ Why Buffers?</h3>
<ul>
<li>JavaScript doesn’t natively handle binary data well.</li>
<li>Node.js (built on top of C++) needed a way to work with binary streams (like images, videos, etc.).</li>
<li>That’s where the <strong>Buffer class</strong> comes in.</li>
</ul>
<hr>
<h3 id="📦-common-use-cases">📦 Common Use Cases</h3>

<table>
<thead>
<tr>
<th>Use Case</th>
<th>Why Buffer is Used</th>
</tr>
</thead>
<tbody>
<tr>
<td>File System (<code>fs</code>)</td>
<td>To read/write raw bytes</td>
</tr>
<tr>
<td>Network (TCP, HTTP, etc.)</td>
<td>For handling low-level data packets</td>
</tr>
<tr>
<td>Streams</td>
<td>To accumulate or transform chunks</td>
</tr>
<tr>
<td>Encoding/Decoding</td>
<td>Convert between base64, hex, etc.</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔧-buffer-methods">🔧 Buffer Methods</h3>

<table>
<thead>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Buffer.from(str)</code></td>
<td>Creates buffer from string or array</td>
</tr>
<tr>
<td><code>buffer.toString()</code></td>
<td>Converts buffer to string</td>
</tr>
<tr>
<td><code>Buffer.alloc(size)</code></td>
<td>Allocates empty buffer</td>
</tr>
<tr>
<td><code>buffer.length</code></td>
<td>Gets the size of buffer in bytes</td>
</tr>
<tr>
<td><code>buffer[index]</code></td>
<td>Access individual byte (like an array)</td>
</tr>
</tbody>
</table><hr>
<h2 id="📌-summary-1">📌 Summary</h2>
<ul>
<li>A <strong>Buffer</strong> is a way to deal with <strong>binary/raw data</strong> in memory.</li>
<li>Useful in scenarios like file handling, data streams, network sockets.</li>
<li>Efficient, fast, and crucial for low-level I/O operations in Node.js.</li>
</ul>
<h2 id="explain-how-promises-work-in-node.js.">25.  Explain how Promises work in Node.js.</h2>
<p>A <strong>Promise</strong> is a JavaScript object that represents the <strong>eventual result</strong> (or failure) of an <strong>asynchronous operation</strong>.</p>
<p>It’s like saying:<br>
<em>“I promise to return something in the future — either the value, or an error.”</em></p>
<hr>
<h3 id="🧱-promise-states">🧱 Promise States</h3>
<p>A Promise can be in <strong>one of three states</strong>:</p>

<table>
<thead>
<tr>
<th>State</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>pending</code></td>
<td>The operation is still ongoing</td>
</tr>
<tr>
<td><code>fulfilled</code></td>
<td>The operation completed successfully</td>
</tr>
<tr>
<td><code>rejected</code></td>
<td>The operation failed</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔗-basic-structure">🔗 Basic Structure</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> promise <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Promise</span><span class="token punctuation">(</span><span class="token punctuation">(</span>resolve<span class="token punctuation">,</span> reject<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token comment">// async code here</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token comment">/* success */</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">resolve</span><span class="token punctuation">(</span><span class="token string">'Result'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">else</span> <span class="token punctuation">{</span>
    <span class="token function">reject</span><span class="token punctuation">(</span><span class="token string">'Error'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="💥-using-.then-and-.catch">💥 Using <code>.then()</code> and <code>.catch()</code></h3>
<pre class=" language-js"><code class="prism  language-js">promise
  <span class="token punctuation">.</span><span class="token function">then</span><span class="token punctuation">(</span>result <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Success:'</span><span class="token punctuation">,</span> result<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>error <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Error:'</span><span class="token punctuation">,</span> error<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🧪-example-simulate-async-task">🧪 Example: Simulate Async Task</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> <span class="token function-variable function">getData</span> <span class="token operator">=</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">Promise</span><span class="token punctuation">(</span><span class="token punctuation">(</span>resolve<span class="token punctuation">,</span> reject<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    <span class="token function">setTimeout</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
      <span class="token keyword">const</span> success <span class="token operator">=</span> <span class="token boolean">true</span><span class="token punctuation">;</span>

      <span class="token keyword">if</span> <span class="token punctuation">(</span>success<span class="token punctuation">)</span> <span class="token function">resolve</span><span class="token punctuation">(</span><span class="token string">'Data received'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
      <span class="token keyword">else</span> <span class="token function">reject</span><span class="token punctuation">(</span><span class="token string">'Something went wrong'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token number">1000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token function">getData</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token function">then</span><span class="token punctuation">(</span>data <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">)</span>       <span class="token comment">// 'Data received'</span>
  <span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>err <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span>err<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>     <span class="token comment">// if error</span>
</code></pre>
<hr>
<h3 id="✅-real-life-example-reading-a-file-with-promises">✅ Real-Life Example: Reading a File with Promises</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fs <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'fs'</span><span class="token punctuation">)</span><span class="token punctuation">.</span>promises<span class="token punctuation">;</span>

fs<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token function">then</span><span class="token punctuation">(</span>data <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'File content:'</span><span class="token punctuation">,</span> data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>err <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Error reading file:'</span><span class="token punctuation">,</span> err<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<blockquote>
<p>🔥 <code>fs.promises</code> returns Promise-based versions of Node’s <code>fs</code> functions.</p>
</blockquote>
<hr>
<h3 id="✨-bonus-asyncawait-with-promises">✨ Bonus: <code>async/await</code> with Promises</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> fetchData <span class="token operator">=</span> <span class="token keyword">async</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> data <span class="token operator">=</span> <span class="token keyword">await</span> fs<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Async/Await:'</span><span class="token punctuation">,</span> data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">err</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Error:'</span><span class="token punctuation">,</span> err<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token function">fetchData</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="📌-summary-2">📌 Summary</h3>

<table>
<thead>
<tr>
<th>Concept</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Promise</code></td>
<td>A wrapper for future value or error</td>
</tr>
<tr>
<td><code>resolve()</code></td>
<td>Call this when the async task succeeds</td>
</tr>
<tr>
<td><code>reject()</code></td>
<td>Call this when it fails</td>
</tr>
<tr>
<td><code>.then()</code></td>
<td>Handles the success</td>
</tr>
<tr>
<td><code>.catch()</code></td>
<td>Handles the error</td>
</tr>
<tr>
<td><code>async/await</code></td>
<td>Cleaner way to use Promises</td>
</tr>
</tbody>
</table><h2 id="what-is-the-purpose-of-asyncawait-in-node.js">26.  What is the purpose of async/await in Node.js?</h2>
<p><code>async/await</code> is <strong>syntactic sugar</strong> introduced in ES2017 (ES8) that makes working with <strong>Promises</strong> easier and more readable.</p>
<p>It lets you write <strong>asynchronous code</strong> that <strong>looks and behaves like synchronous code</strong> — without <code>.then()</code> chains.</p>
<hr>
<h3 id="🧠-why-use-asyncawait">🧠 Why use <code>async/await</code>?</h3>
<p>✅ Cleaner syntax<br>
✅ Easier to read and write<br>
✅ Avoids deeply nested <code>.then()</code> chains (aka “callback hell”)<br>
✅ Better error handling with <code>try/catch</code></p>
<hr>
<h3 id="🧪-example-without-asyncawait-using-promises">🧪 Example: Without async/await (Using Promises)</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">function</span> <span class="token function">fetchData</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">Promise</span><span class="token punctuation">(</span>resolve <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    <span class="token function">setTimeout</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token function">resolve</span><span class="token punctuation">(</span><span class="token string">"Data received"</span><span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token number">1000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token function">fetchData</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token function">then</span><span class="token punctuation">(</span>data <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>err <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span>err<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✨-same-example-with-asyncawait">✨ Same Example: With <code>async/await</code></h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">fetchDataAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> data <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">fetchData</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// waits for Promise to resolve</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">err</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span>err<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token function">fetchDataAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>🧠 <code>await</code> pauses the function until the Promise is resolved — <strong>without blocking the main thread</strong>.</p>
<hr>
<h3 id="🔧-rules-for-using-asyncawait">🔧 Rules for Using <code>async/await</code></h3>
<ul>
<li>The function must be declared with <code>async</code>.</li>
<li>You can only use <code>await</code> <strong>inside</strong> an <code>async</code> function.</li>
<li><code>await</code> only works with <strong>Promises</strong>.</li>
</ul>
<hr>
<h3 id="📌-summary-3">📌 Summary</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>async</code> keyword</td>
<td>Marks a function that returns a Promise</td>
</tr>
<tr>
<td><code>await</code> keyword</td>
<td>Waits for the Promise to resolve inside an async fn</td>
</tr>
<tr>
<td>Use case</td>
<td>Simplifies working with asynchronous operations</td>
</tr>
<tr>
<td>Benefits</td>
<td>Cleaner code, easier error handling, more readable</td>
</tr>
</tbody>
</table><h2 id="what-is-the-difference-between-async-and-defer-in-javascript">27.  What is the difference between <code>async</code> and <code>defer</code> in JavaScript?</h2>
<p>The terms<code>async</code> and <code>defer</code>, when used in the context of &lt;script&gt; tags in HTML, control how external JavaScript files are loaded and executed, impacting webpage rendering and performance. They are not specific to Node.js but are relevant to client-side JavaScript execution in web browsers.</p>
<h3 id="async">async</h3>
<ul>
<li>Scripts with the async attribute are downloaded asynchronously, without blocking HTML parsing.</li>
<li>Once the download is complete, the script is executed immediately.</li>
<li>If multiple async scripts are present, they may execute in any order, depending on which finishes downloading first.</li>
<li>async is suitable for scripts that are independent and don’t rely on the DOM or other scripts.</li>
</ul>
<h3 id="defer">defer</h3>
<ul>
<li>Scripts with the defer attribute are also downloaded asynchronously, without blocking HTML parsing.</li>
<li>However, their execution is deferred until after the HTML document has been fully parsed.</li>
<li>defer scripts are executed in the order they appear in the HTML.</li>
<li>defer is appropriate for scripts that need to interact with the DOM or depend on other scripts.</li>
</ul>
<h3 id="key-differences-summarized">Key Differences Summarized</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>async</th>
<th>defer</th>
</tr>
</thead>
<tbody>
<tr>
<td>Download Behavior</td>
<td>Asynchronous, non-blocking</td>
<td>Asynchronous, non-blocking</td>
</tr>
<tr>
<td>Execution Timing</td>
<td>As soon as download completes</td>
<td>After HTML parsing is complete, before DOMContentLoaded event</td>
</tr>
<tr>
<td>Execution Order</td>
<td>Unpredictable, depends on download speed</td>
<td>In order of appearance in HTML</td>
</tr>
<tr>
<td>Use Cases</td>
<td>Independent scripts, analytics, ads</td>
<td>Scripts that manipulate the DOM, depend on other scripts</td>
</tr>
<tr>
<td>Impact on Rendering</td>
<td>Can potentially block rendering if download is fast and execution occurs during parsing</td>
<td>Minimizes blocking, ensures DOM is ready before execution</td>
</tr>
</tbody>
</table><h4 id="example-2">Example</h4>
<pre class=" language-html"><code class="prism  language-html"><span class="token doctype">&lt;!DOCTYPE html&gt;</span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>html</span><span class="token punctuation">&gt;</span></span>
	<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>head</span><span class="token punctuation">&gt;</span></span>
		<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>title</span><span class="token punctuation">&gt;</span></span>Async vs Defer<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>title</span><span class="token punctuation">&gt;</span></span>
	<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>head</span><span class="token punctuation">&gt;</span></span>
	<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>body</span><span class="token punctuation">&gt;</span></span>  
		<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span> <span class="token attr-name">async</span> <span class="token attr-name">src</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>script1.js<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript"></span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>  
		<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span> <span class="token attr-name">defer</span> <span class="token attr-name">src</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>script2.js<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript"></span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>  
		<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span> <span class="token attr-name">defer</span> <span class="token attr-name">src</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>script3.js<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript"></span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>
	<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>body</span><span class="token punctuation">&gt;</span></span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>html</span><span class="token punctuation">&gt;</span></span>
</code></pre>
<p>In this example, script1.js will download without blocking the parsing of the HTML. Once it’s downloaded, it will execute immediately, possibly interrupting the HTML parsing. script2.js and script3.js will also download in the background, but their execution will be delayed until after the HTML parsing is complete, and they will execute in the order they appear in the code.</p>
<h3 id="choosing-between-async-and-defer">Choosing Between async and defer</h3>
<ul>
<li>If the script is independent and doesn’t need to wait for anything else, async can be used.</li>
<li>If the script needs to interact with the DOM or relies on other scripts, defer is a better choice.</li>
<li>If neither async nor defer is present, the script will be downloaded and executed immediately, blocking HTML parsing.</li>
</ul>
<h2 id="how-does-error-handling-work-in-asyncawait">28.  How does error handling work in async/await?</h2>
<p>Error handling with <code>async/await</code> in JavaScript (and Node.js) is <strong>cleaner and more intuitive</strong> than with traditional Promises. Let’s break it down.</p>
<hr>
<h3 id="💥-how-error-handling-works-in-asyncawait">💥 How error handling works in <code>async/await</code></h3>
<p>You use a standard <code>try...catch</code> block to <strong>catch errors</strong> from any <code>await</code>-ed Promise.</p>
<hr>
<h3 id="🧪-basic-example">🧪 Basic Example</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">fetchData</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> result <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">someAsyncFunction</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// if it throws/rejects, jumps to catch</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Result:'</span><span class="token punctuation">,</span> result<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">error</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Error caught:'</span><span class="token punctuation">,</span> error<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<ul>
<li>If the Promise is <strong>resolved</strong>, it goes to <code>console.log</code>.</li>
<li>If it’s <strong>rejected</strong>, it jumps straight to the <code>catch</code>.</li>
</ul>
<hr>
<h3 id="✅-works-with-both-thrown-errors-and-rejected-promises">✅ Works with both thrown errors and rejected Promises</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">test</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">Error</span><span class="token punctuation">(</span><span class="token string">"Something went wrong"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token comment">// or: await Promise.reject("Failed async");</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">err</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"Caught error:"</span><span class="token punctuation">,</span> err<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h3 id="🔁-multiple-awaits-wrap-individually-if-needed">🔁 Multiple Awaits? Wrap individually if needed</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">processMultiple</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> user <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">getUser</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">const</span> posts <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">getPosts</span><span class="token punctuation">(</span>user<span class="token punctuation">.</span>id<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">const</span> comments <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">getComments</span><span class="token punctuation">(</span>posts<span class="token punctuation">[</span><span class="token number">0</span><span class="token punctuation">]</span><span class="token punctuation">.</span>id<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">error</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Something failed:'</span><span class="token punctuation">,</span> error<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p>Or, handle <strong>specific errors separately</strong>:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">try</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> user <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">getUser</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">e</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">"Failed to fetch user:"</span><span class="token punctuation">,</span> e<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">try</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> posts <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">getPosts</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">e</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">"Failed to fetch posts:"</span><span class="token punctuation">,</span> e<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h3 id="🔄-bonus-custom-error-throwing">🔄 Bonus: Custom Error Throwing</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">riskyOperation</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> response <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">fetch</span><span class="token punctuation">(</span><span class="token string">'/some-api'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>response<span class="token punctuation">.</span>ok<span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">Error</span><span class="token punctuation">(</span><span class="token string">'Network response was not OK'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
  <span class="token keyword">return</span> response<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p>Use <code>throw</code> to manually create errors when logic fails.</p>
<hr>
<h3 id="📌-summary-4">📌 Summary</h3>

<table>
<thead>
<tr>
<th>Concept</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>try...catch</code></td>
<td>Standard error handling with async/await</td>
</tr>
<tr>
<td><code>await</code> + error</td>
<td>Jumps to <code>catch</code> if the Promise is rejected</td>
</tr>
<tr>
<td>Clean syntax</td>
<td>Avoids <code>.catch()</code> chaining, more readable</td>
</tr>
<tr>
<td>Multiple awaits</td>
<td>Catch once (all together) or individually</td>
</tr>
</tbody>
</table><h2 id="how-do-you-handle-errors-in-node.js-applications">29.  How do you handle errors in Node.js applications?</h2>
<h3 id="💥-1.-synchronous-code-—-use-try...catch">💥 1. <strong>Synchronous Code</strong> — Use <code>try...catch</code></h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">try</span> <span class="token punctuation">{</span>
  <span class="token comment">// Synchrono	us code</span>
  <span class="token keyword">const</span> result <span class="token operator">=</span> JSON<span class="token punctuation">.</span><span class="token function">parse</span><span class="token punctuation">(</span><span class="token string">'invalid json'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">error</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Caught error:'</span><span class="token punctuation">,</span> error<span class="token punctuation">.</span>message<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p>This works <strong>only for synchronous</strong> operations.</p>
<hr>
<h3 id="⏳-2.-asynchronous-code-with-promises--asyncawait">⏳ 2. <strong>Asynchronous Code with Promises / async/await</strong></h3>
<p>Use <code>try...catch</code> with <code>async/await</code>:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">readFileAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> data <span class="token operator">=</span> <span class="token keyword">await</span> fs<span class="token punctuation">.</span>promises<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">err</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Error reading file:'</span><span class="token punctuation">,</span> err<span class="token punctuation">.</span>message<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p>If using <code>.then()</code>, attach <code>.catch()</code>:</p>
<pre class=" language-js"><code class="prism  language-js">fs<span class="token punctuation">.</span>promises<span class="token punctuation">.</span><span class="token function">readFile</span><span class="token punctuation">(</span><span class="token string">'data.txt'</span><span class="token punctuation">,</span> <span class="token string">'utf8'</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token function">then</span><span class="token punctuation">(</span>data <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">)</span>
  <span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>err <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Caught:'</span><span class="token punctuation">,</span> err<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🌊-3.-global-error-handling">🌊 3. <strong>Global Error Handling</strong></h3>
<h3 id="🔹-catch-uncaught-exceptions">🔹 Catch uncaught exceptions:</h3>
<pre class=" language-js"><code class="prism  language-js">process<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'uncaughtException'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>err<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Uncaught Exception:'</span><span class="token punctuation">,</span> err<span class="token punctuation">)</span><span class="token punctuation">;</span>
  process<span class="token punctuation">.</span><span class="token function">exit</span><span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// restart the app, don't let it hang in a broken state</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="🔹-catch-unhandled-promise-rejections">🔹 Catch unhandled promise rejections:</h3>
<pre class=" language-js"><code class="prism  language-js">process<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'unhandledRejection'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>reason<span class="token punctuation">,</span> promise<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Unhandled Rejection:'</span><span class="token punctuation">,</span> reason<span class="token punctuation">)</span><span class="token punctuation">;</span>
  process<span class="token punctuation">.</span><span class="token function">exit</span><span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>⚠️ Use these as a <strong>last resort</strong> — better to catch errors where they occur.</p>
<hr>
<h3 id="🔄-4.-error-handling-in-express-web-server">🔄 4. <strong>Error Handling in Express (Web Server)</strong></h3>
<h3 id="middleware-for-handling-errors">Middleware for handling errors:</h3>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>err<span class="token punctuation">,</span> req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">'Error:'</span><span class="token punctuation">,</span> err<span class="token punctuation">.</span>message<span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">500</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">{</span> error<span class="token punctuation">:</span> <span class="token string">'Something went wrong!'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>Throw or pass errors to <code>next(err)</code>:</p>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/route'</span><span class="token punctuation">,</span> <span class="token keyword">async</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> data <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">someAsyncOp</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    res<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">err</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">next</span><span class="token punctuation">(</span>err<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Pass to error handler middleware</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="📦-5.-use-custom-error-classes">📦 5. <strong>Use Custom Error Classes</strong></h3>
<p>For structured error types:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">class</span> <span class="token class-name">AppError</span> <span class="token keyword">extends</span> <span class="token class-name">Error</span> <span class="token punctuation">{</span>
  <span class="token function">constructor</span><span class="token punctuation">(</span>message<span class="token punctuation">,</span> statusCode<span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token keyword">super</span><span class="token punctuation">(</span>message<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">this</span><span class="token punctuation">.</span>statusCode <span class="token operator">=</span> statusCode<span class="token punctuation">;</span>
    <span class="token keyword">this</span><span class="token punctuation">.</span>isOperational <span class="token operator">=</span> <span class="token boolean">true</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p>Then:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">AppError</span><span class="token punctuation">(</span><span class="token string">'Not Found'</span><span class="token punctuation">,</span> <span class="token number">404</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-best-practices">✅ Best Practices</h3>

<table>
<thead>
<tr>
<th>Tip</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Catch early</td>
<td>Handle errors where they happen</td>
</tr>
<tr>
<td>Use <code>try...catch</code></td>
<td>In all async/await functions</td>
</tr>
<tr>
<td>Log appropriately</td>
<td>Use <code>console.error</code>, or logging tools like Winston</td>
</tr>
<tr>
<td>Don’t expose internals</td>
<td>Never send stack traces to users</td>
</tr>
<tr>
<td>Use centralized error middleware</td>
<td>For consistent responses in Express apps</td>
</tr>
<tr>
<td>Restart on fatal crashes</td>
<td>Use tools like <strong>PM2</strong> to auto-restart app</td>
</tr>
</tbody>
</table><h2 id="what-is-middleware-in-express.js">30.  What is middleware in Express.js?</h2>
<p>In <strong>Express.js</strong>, <strong>middleware</strong> refers to functions that have access to the <strong>request (<code>req</code>)</strong>, <strong>response (<code>res</code>)</strong>, and the <strong>next middleware function</strong> in the application’s request-response cycle. These functions can:</p>
<ul>
<li>Execute any code.</li>
<li>Modify the request and response objects.</li>
<li>End the request-response cycle.</li>
<li>Call the next middleware in the stack using <code>next()</code>.</li>
</ul>
<h3 id="syntax">Syntax:</h3>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token comment">// middleware logic</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// pass control to the next middleware</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="types-of-middleware-in-express">Types of Middleware in Express:</h3>
<ol>
<li><strong>Application-level middleware</strong> – bound to an instance of <code>express()</code>.</li>
<li><strong>Router-level middleware</strong> – bound to an instance of <code>express.Router()</code>.</li>
<li><strong>Built-in middleware</strong> – like <code>express.json()</code>, <code>express.static()</code>, etc.</li>
<li><strong>Third-party middleware</strong> – like <code>morgan</code>, <code>body-parser</code>, <code>cors</code>, etc.</li>
<li><strong>Error-handling middleware</strong> – defined with four parameters <code>(err, req, res, next)</code>.</li>
</ol>
<hr>
<h3 id="🧩-1.-application-level-middleware">🧩 1. <strong>Application-level Middleware</strong></h3>
<p>These are middleware functions <strong>bound to an instance of the Express app</strong> (<code>app</code>). They’re used across the entire app.</p>
<h4 id="✅-example">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`[</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>method<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">] </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>url<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Move to next middleware or route</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="📌-use-cases">📌 Use cases:</h4>
<ul>
<li>Logging</li>
<li>Setting CORS headers</li>
<li>Parsing body content</li>
<li>Authentication checks</li>
</ul>
<hr>
<h3 id="🛣️-2.-router-level-middleware">🛣️ 2. <strong>Router-level Middleware</strong></h3>
<p>Same as application-level, but bound to an <code>express.Router()</code> instance. Great for <strong>modularizing route logic</strong>.</p>
<h4 id="✅-example-1">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> router <span class="token operator">=</span> express<span class="token punctuation">.</span><span class="token function">Router</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

router<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Router-level middleware'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

router<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/hello'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Hello from router!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token string">'/api'</span><span class="token punctuation">,</span> router<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="📌-use-cases-1">📌 Use cases:</h4>
<ul>
<li>Adding middleware to specific route groups (e.g., <code>/admin</code>, <code>/api</code>)</li>
<li>Applying auth or validation only to certain modules</li>
</ul>
<hr>
<h3 id="🧰-3.-built-in-middleware">🧰 3. <strong>Built-in Middleware</strong></h3>
<p>Express comes with a few built-in middleware functions like:</p>

<table>
<thead>
<tr>
<th>Middleware</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>express.static</code></td>
<td>Serves static files (CSS, images, etc.)</td>
</tr>
<tr>
<td><code>express.json()</code></td>
<td>Parses incoming JSON payloads</td>
</tr>
<tr>
<td><code>express.urlencoded()</code></td>
<td>Parses URL-encoded bodies</td>
</tr>
</tbody>
</table><h4 id="✅-example-2">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token keyword">static</span><span class="token punctuation">(</span><span class="token string">'public'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🌐-4.-third-party-middleware">🌐 4. <strong>Third-party Middleware</strong></h3>
<p>Middleware provided by npm packages that you install and use.</p>
<h4 id="✅-example-morgan-for-logging">✅ Example: <a href="https://www.npmjs.com/package/morgan">morgan</a> for logging</h4>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> morgan
</code></pre>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">import</span> morgan <span class="token keyword">from</span> <span class="token string">'morgan'</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token function">morgan</span><span class="token punctuation">(</span><span class="token string">'dev'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="📌-popular-examples">📌 Popular examples:</h4>
<ul>
<li><code>cors</code> – handle Cross-Origin Resource Sharing</li>
<li><code>helmet</code> – security headers</li>
<li><code>body-parser</code> – parse request bodies (now integrated in Express)</li>
</ul>
<hr>
<h3 id="🧯-5.-error-handling-middleware">🧯 5. <strong>Error-handling Middleware</strong></h3>
<p>Special middleware for catching and handling errors. It has <strong>4 parameters</strong>: <code>(err, req, res, next)</code>.</p>
<blockquote>
<p>It should always be placed <strong>after all routes and other middleware</strong>.</p>
</blockquote>
<h4 id="✅-example-3">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>err<span class="token punctuation">,</span> req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span>err<span class="token punctuation">.</span>stack<span class="token punctuation">)</span><span class="token punctuation">;</span>
    res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">500</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">{</span> error<span class="token punctuation">:</span> <span class="token string">'Something broke!'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="📌-use-cases-2">📌 Use cases:</h4>
<ul>
<li>Handling unexpected errors</li>
<li>Sending custom error responses</li>
<li>Logging error stack traces</li>
</ul>
<hr>
<h3 id="tldr-summary-table">TL;DR Summary Table</h3>

<table>
<thead>
<tr>
<th>Type</th>
<th>Applied To</th>
<th>Use Case Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>Application-level</td>
<td><code>app.use()</code></td>
<td>Logging, auth, request parsing</td>
</tr>
<tr>
<td>Router-level</td>
<td><code>router.use()</code></td>
<td>Modular route middleware</td>
</tr>
<tr>
<td>Built-in</td>
<td>Provided by Express</td>
<td><code>express.json()</code>, <code>static()</code></td>
</tr>
<tr>
<td>Third-party</td>
<td>Installed from npm</td>
<td><code>morgan</code>, <code>cors</code>, <code>helmet</code></td>
</tr>
<tr>
<td>Error-handling middleware</td>
<td><code>app.use(err,...)</code></td>
<td>Catching &amp; handling errors</td>
</tr>
</tbody>
</table><h2 id="how-do-you-define-and-use-custom-middleware-in-express.js">31.  How do you define and use custom middleware in Express.js?</h2>
<p>Defining and using <strong>custom middleware</strong> in Express.js is simple and powerful. You can use it to perform tasks like logging, authentication, modifying requests/responses, etc.</p>
<hr>
<h3 id="✅-step-by-step-how-to-define-and-use-custom-middleware">✅ <strong>Step-by-step: How to define and use custom middleware</strong></h3>
<h4 id="define-the-middleware-function">1. <strong>Define the middleware function</strong></h4>
<p>A middleware function takes these three parameters:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">function</span> <span class="token function">customMiddleware</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token comment">// Do something with req or res</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Custom Middleware executed'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Pass control to the next middleware or route</span>
<span class="token punctuation">}</span>

</code></pre>
<h4 id="use-it-in-your-app">2. <strong>Use it in your app</strong></h4>
<p>You can use <code>app.use()</code> to apply it globally, or apply it to specific routes.</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Define the custom middleware</span>
<span class="token keyword">function</span> <span class="token function">customMiddleware</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`[</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span><span class="token keyword">new</span> <span class="token class-name">Date</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">toISOString</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">] </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>method<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string"> </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>url<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Use middleware globally</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>customMiddleware<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Define routes</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Home Page'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/about'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'About Page'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server started on http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🧠-use-it-for-things-like">🧠 Use it for things like:</h3>
<ul>
<li>
<p>Logging</p>
</li>
<li>
<p>Authentication</p>
</li>
<li>
<p>Parsing/modifying headers</p>
</li>
<li>
<p>Attaching data to <code>req</code> object (like <code>req.user</code>)</p>
</li>
</ul>
<hr>
<h3 id="🎯-example-middleware-only-for-specific-route">🎯 Example: Middleware only for specific route</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">function</span> <span class="token function">authMiddleware</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> token <span class="token operator">=</span> req<span class="token punctuation">.</span>headers<span class="token punctuation">[</span><span class="token string">'authorization'</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>token <span class="token operator">===</span> <span class="token string">'secret-token'</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">else</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">401</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Unauthorized'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/dashboard'</span><span class="token punctuation">,</span> authMiddleware<span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Welcome to your dashboard!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h2 id="what-is-the-difference-between-express.js-and-koa.js">32.  What is the difference between Express.js and Koa.js?</h2>
<p>Both <strong>Express.js</strong> and <strong>Koa.js</strong> are popular web frameworks for Node.js, but they have some important differences in <strong>design philosophy</strong>, <strong>features</strong>, and <strong>usage style</strong>.</p>
<hr>
<h3 id="🥊-express.js-vs-koa.js">🥊 <strong>Express.js vs Koa.js</strong></h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>Express.js</strong></th>
<th><strong>Koa.js</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Creator</strong></td>
<td>Developed by the Express team</td>
<td>Developed by the same team that built Express</td>
</tr>
<tr>
<td><strong>Middleware</strong></td>
<td>Uses callback-based middleware (<code>req</code>, <code>res</code>, <code>next</code>)</td>
<td>Uses modern async/await and promises</td>
</tr>
<tr>
<td><strong>Core Size</strong></td>
<td>Feature-rich, includes routing, middleware, etc.</td>
<td>Minimalistic by design — no routing or middleware included</td>
</tr>
<tr>
<td><strong>Context Object</strong></td>
<td>Uses separate <code>req</code> and <code>res</code> objects</td>
<td>Uses a unified <code>ctx</code> (context) object</td>
</tr>
<tr>
<td><strong>Async/Await Support</strong></td>
<td>Added later (in v5)</td>
<td>Built from the ground up with async/await in mind</td>
</tr>
<tr>
<td><strong>Performance</strong></td>
<td>Slightly slower (more overhead)</td>
<td>Leaner and potentially faster</td>
</tr>
<tr>
<td><strong>Error Handling</strong></td>
<td>Manual try/catch or error middleware</td>
<td>Native try/catch with async/await</td>
</tr>
<tr>
<td><strong>Learning Curve</strong></td>
<td>Easier for beginners</td>
<td>Slightly steeper due to minimalism</td>
</tr>
</tbody>
</table><hr>
<h3 id="🧪-code-comparison-example">🧪 <strong>Code Comparison Example</strong></h3>
<h4 id="🔹-express.js">🔹 Express.js</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Hello from Express!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="🔹-koa.js">🔹 Koa.js</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> Koa <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'koa'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Koa</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token keyword">async</span> ctx <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  ctx<span class="token punctuation">.</span>body <span class="token operator">=</span> <span class="token string">'Hello from Koa!'</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🎯-when-to-use-what">🎯 When to Use What?</h3>

<table>
<thead>
<tr>
<th>Use Express.js if:</th>
<th>Use Koa.js if:</th>
</tr>
</thead>
<tbody>
<tr>
<td>You want quick setup and more tools built-in</td>
<td>You prefer full control and modern async patterns</td>
</tr>
<tr>
<td>You’re building a traditional REST API</td>
<td>You’re building high-performance apps or want full customization</td>
</tr>
<tr>
<td>You’re a beginner in Node.js</td>
<td>You’re comfortable with async/await and lower-level setup</td>
</tr>
</tbody>
</table><h2 id="what-is-routing-in-express.js-how-do-you-define-a-route">33.  What is routing in Express.js? How do you define a route?</h2>
<h3 id="🚦-what-is-routing-in-express.js">🚦 What is <strong>Routing</strong> in Express.js?</h3>
<p><strong>Routing</strong> in Express.js refers to how your app responds to client requests to specific <strong>endpoints</strong> (URIs) using specific <strong>HTTP methods</strong> like <code>GET</code>, <code>POST</code>, <code>PUT</code>, <code>DELETE</code>, etc.</p>
<p>Each route is basically a path + HTTP method + handler function.</p>
<hr>
<h3 id="🔧-how-to-define-a-route-in-express.js">🔧 How to Define a Route in Express.js</h3>
<h4 id="✅-basic-syntax">✅ Basic Syntax:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">METHOD</span><span class="token punctuation">(</span>PATH<span class="token punctuation">,</span> HANDLER<span class="token punctuation">)</span>

</code></pre>
<ul>
<li>
<p><code>app</code> – the instance of Express</p>
</li>
<li>
<p><code>METHOD</code> – the HTTP method (<code>get</code>, <code>post</code>, <code>put</code>, etc.)</p>
</li>
<li>
<p><code>PATH</code> – the route path (<code>'/'</code>, <code>'/users'</code>, etc.)</p>
</li>
<li>
<p><code>HANDLER</code> – the callback function <code>(req, res) =&gt; { ... }</code></p>
</li>
</ul>
<hr>
<h3 id="🧪-example-basic-get-route">🧪 Example: Basic GET Route</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Welcome to the homepage!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server running at http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="✏️-defining-other-routes">✏️ Defining Other Routes</h3>
<h4 id="post-route">POST Route:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/login'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Login endpoint'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h4 id="route-with-parameters">Route with Parameters:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/user/:id'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`User ID: </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>params<span class="token punctuation">.</span>id<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h4 id="route-with-multiple-handlers-middleware-style">Route with Multiple Handlers (Middleware-style):</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">function</span> <span class="token function">logger</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Request received'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/dashboard'</span><span class="token punctuation">,</span> logger<span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Dashboard'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🧠-pro-tip-use-express.router-to-modularize-routes-for-large-apps">🧠 Pro Tip: Use <code>express.Router()</code> to modularize routes for large apps</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> router <span class="token operator">=</span> express<span class="token punctuation">.</span><span class="token function">Router</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

router<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/products'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'All products'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token string">'/api'</span><span class="token punctuation">,</span> router<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Now routes are prefixed with /api</span>

</code></pre>
<h2 id="what-is-the-difference-between-app.use-and-app.get-in-express.js">34.  What is the difference between <code>app.use()</code> and <code>app.get()</code> in Express.js?</h2>
<p>In <strong>Express.js</strong>, <code>app.use()</code> and <code>app.get()</code> are both used to handle requests, but they serve <strong>different purposes</strong>.</p>
<hr>
<h3 id="🔹-app.use-–-mounts-middleware">🔹 <code>app.use()</code> – <strong>Mounts middleware</strong></h3>
<ul>
<li>Used to register <strong>middleware</strong>.</li>
<li>Can apply to <strong>all HTTP methods</strong> (GET, POST, etc.).</li>
<li>Can be <strong>global</strong> (runs for every request) or <strong>path-specific</strong>.</li>
<li><strong>Doesn’t match the HTTP method</strong>, only the path.</li>
</ul>
<h4 id="👉-syntax">👉 Syntax:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>path<span class="token punctuation">,</span> middlewareFunction<span class="token punctuation">)</span>
</code></pre>
<h4 id="✅-example-4">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Logs every request</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>method<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string"> </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>url<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🔹-app.get-–-handles-get-requests-only">🔹 <code>app.get()</code> – <strong>Handles GET requests only</strong></h3>
<ul>
<li>Used to define a <strong>route handler</strong> for HTTP <strong>GET</strong> requests.</li>
<li>It’s for <strong>responding to clients</strong>, not just processing the request.</li>
</ul>
<h4 id="👉-syntax-1">👉 Syntax:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span>path<span class="token punctuation">,</span> handlerFunction<span class="token punctuation">)</span>
</code></pre>
<h4 id="✅-example-5">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/home'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Welcome to Home Page'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🧠-key-differences-at-a-glance">🧠 Key Differences at a Glance</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><code>app.use()</code></th>
<th><code>app.get()</code></th>
</tr>
</thead>
<tbody>
<tr>
<td>Purpose</td>
<td>Register middleware</td>
<td>Handle GET requests</td>
</tr>
<tr>
<td>Matches method?</td>
<td>❌ No – all methods</td>
<td>✅ Yes – only GET</td>
</tr>
<tr>
<td>Used for?</td>
<td>Logging, parsing, authentication, etc.</td>
<td>Handling routes like <code>/home</code>, etc.</td>
</tr>
<tr>
<td>Executes when?</td>
<td>On every request (if path matches)</td>
<td>Only on matching GET requests</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔄-example-together">🔄 Example Together:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Middleware – runs for all routes</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Middleware triggered'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Route – only for GET /about</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/about'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'About Page'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h2 id="what-is-cors-how-do-you-enable-it-in-a-node.js-application">35.  What is CORS? How do you enable it in a Node.js application?</h2>
<h3 id="🌐-what-is-cors">🌐 What is CORS?</h3>
<p><strong>CORS</strong> stands for <strong>Cross-Origin Resource Sharing</strong>.</p>
<p>It’s a <strong>browser security feature</strong> that restricts web pages from making requests to a different domain than the one that served the web page.</p>
<p>In simple terms, CORS controls whether a frontend running on one origin (e.g., <code>http://localhost:3000</code>) can access resources (like an API) on another origin (e.g., <code>http://localhost:5000</code>).</p>
<hr>
<h3 id="❌-without-cors">❌ Without CORS:</h3>
<p>The browser will <strong>block the request</strong> if the server doesn’t allow it.</p>
<hr>
<h3 id="✅-with-cors">✅ With CORS:</h3>
<p>The server includes special <strong>HTTP headers</strong> to allow specific origins to access its resources.</p>
<hr>
<h3 id="🛠️-how-to-enable-cors-in-a-node.js--express-app">🛠️ How to Enable CORS in a Node.js + Express App</h3>
<h4 id="🔸-step-1-install-the-cors-package">🔸 Step 1: Install the <code>cors</code> package</h4>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> cors

</code></pre>
<h4 id="🔸-step-2-use-it-in-your-app">🔸 Step 2: Use it in your app</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> cors <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'cors'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Enable CORS for all routes and origins</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token function">cors</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Sample route</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'CORS-enabled for all origins!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">5000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server is running on port 5000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🎯-enable-cors-for-specific-origins-only">🎯 Enable CORS for specific origins only:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> corsOptions <span class="token operator">=</span> <span class="token punctuation">{</span>
  origin<span class="token punctuation">:</span> <span class="token string">'http://localhost:3000'</span><span class="token punctuation">,</span> <span class="token comment">// only allow this origin</span>
  methods<span class="token punctuation">:</span> <span class="token punctuation">[</span><span class="token string">'GET'</span><span class="token punctuation">,</span> <span class="token string">'POST'</span><span class="token punctuation">]</span><span class="token punctuation">,</span>        <span class="token comment">// optional</span>
  credentials<span class="token punctuation">:</span> <span class="token boolean">true</span>                <span class="token comment">// optional, allows cookies/headers</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token function">cors</span><span class="token punctuation">(</span>corsOptions<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🧠-bonus-tip-preflight-requests">🧠 Bonus Tip: Preflight Requests</h3>
<p>For non-simple requests (like PUT, DELETE, or sending custom headers), browsers send a <strong>preflight</strong> OPTIONS request to check CORS permissions. The <code>cors</code> package handles this automatically for you.</p>
<h2 id="how-do-you-handle-file-uploads-in-node.js">36.  How do you handle file uploads in Node.js?</h2>
<p>Handling file uploads in Node.js is commonly done using middleware like <strong><code>multer</code></strong> — a popular, easy-to-use library for handling <code>multipart/form-data</code>, which is primarily used for uploading files.</p>
<hr>
<h3 id="📦-step-by-step-file-upload-with-multer-in-node.js">📦 Step-by-step: File Upload with Multer in Node.js</h3>
<hr>
<h3 id="✅-1.-install-required-packages">✅ 1. <strong>Install Required Packages</strong></h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> express multer
</code></pre>
<hr>
<h3 id="✅-2.-setup-express-and-multer">✅ 2. <strong>Setup Express and Multer</strong></h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> multer <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'multer'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> path <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'path'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Storage configuration</span>
<span class="token keyword">const</span> storage <span class="token operator">=</span> multer<span class="token punctuation">.</span><span class="token function">diskStorage</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  destination<span class="token punctuation">:</span> <span class="token keyword">function</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> file<span class="token punctuation">,</span> cb<span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">cb</span><span class="token punctuation">(</span><span class="token keyword">null</span><span class="token punctuation">,</span> <span class="token string">'uploads/'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// folder to save files (create it if it doesn't exist)</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
  filename<span class="token punctuation">:</span> <span class="token keyword">function</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> file<span class="token punctuation">,</span> cb<span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> uniqueSuffix <span class="token operator">=</span> Date<span class="token punctuation">.</span><span class="token function">now</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">+</span> <span class="token string">'-'</span> <span class="token operator">+</span> Math<span class="token punctuation">.</span><span class="token function">round</span><span class="token punctuation">(</span>Math<span class="token punctuation">.</span><span class="token function">random</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">*</span> <span class="token number">1E9</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token function">cb</span><span class="token punctuation">(</span><span class="token keyword">null</span><span class="token punctuation">,</span> file<span class="token punctuation">.</span>fieldname <span class="token operator">+</span> <span class="token string">'-'</span> <span class="token operator">+</span> uniqueSuffix <span class="token operator">+</span> path<span class="token punctuation">.</span><span class="token function">extname</span><span class="token punctuation">(</span>file<span class="token punctuation">.</span>originalname<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> upload <span class="token operator">=</span> <span class="token function">multer</span><span class="token punctuation">(</span><span class="token punctuation">{</span> storage<span class="token punctuation">:</span> storage <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token keyword">static</span><span class="token punctuation">(</span><span class="token string">'uploads'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// To serve uploaded files</span>

<span class="token comment">// Route to handle file upload</span>
app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/upload'</span><span class="token punctuation">,</span> upload<span class="token punctuation">.</span><span class="token function">single</span><span class="token punctuation">(</span><span class="token string">'myFile'</span><span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`File uploaded successfully! Filename: </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>file<span class="token punctuation">.</span>filename<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server started at http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🧪-form-to-upload-file-optional-html">🧪 Form to Upload File (Optional HTML)</h3>
<p>If you want to test it via browser:</p>
<pre class=" language-html"><code class="prism  language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>form</span> <span class="token attr-name">action</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>http://localhost:3000/upload<span class="token punctuation">"</span></span> <span class="token attr-name">method</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>post<span class="token punctuation">"</span></span> <span class="token attr-name">enctype</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>multipart/form-data<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span>
  <span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>input</span> <span class="token attr-name">type</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>file<span class="token punctuation">"</span></span> <span class="token attr-name">name</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>myFile<span class="token punctuation">"</span></span> <span class="token punctuation">/&gt;</span></span>
  <span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>button</span> <span class="token attr-name">type</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>submit<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span>Upload<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>button</span><span class="token punctuation">&gt;</span></span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>form</span><span class="token punctuation">&gt;</span></span>
</code></pre>
<hr>
<h3 id="🧠-bonus-handle-multiple-file-uploads">🧠 Bonus: Handle Multiple File Uploads</h3>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/uploads'</span><span class="token punctuation">,</span> upload<span class="token punctuation">.</span><span class="token function">array</span><span class="token punctuation">(</span><span class="token string">'files'</span><span class="token punctuation">,</span> <span class="token number">5</span><span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>files<span class="token punctuation">.</span>length<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string"> files uploaded successfully.`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="📁-uploaded-file-info">📁 Uploaded File Info</h3>
<p>After upload, you can access file info like:</p>
<pre class=" language-js"><code class="prism  language-js">req<span class="token punctuation">.</span>file<span class="token punctuation">.</span>originalname <span class="token comment">// original name</span>
req<span class="token punctuation">.</span>file<span class="token punctuation">.</span>filename     <span class="token comment">// renamed file</span>
req<span class="token punctuation">.</span>file<span class="token punctuation">.</span>path         <span class="token comment">// path to saved file</span>
</code></pre>
<h2 id="what-is-the-purpose-of-body-parser-in-express.js">37.  What is the purpose of <code>body-parser</code> in Express.js?</h2>
<p><code>body-parser</code> is a <strong>middleware</strong> that parses the <strong>incoming request body</strong> before your handlers receive it — especially useful when the body is sent as <strong>JSON</strong>, <strong>form data</strong>, or <strong>URL-encoded</strong>.</p>
<hr>
<h3 id="🧾-why-do-we-need-it">🧾 Why do we need it?</h3>
<p>By default, <strong>Node.js</strong> and <strong>Express</strong> don’t parse incoming request bodies (like <code>POST</code> or <code>PUT</code> requests). If you try to access <code>req.body</code>, you’ll get <code>undefined</code> unless you use <code>body-parser</code> or its built-in equivalent.</p>
<hr>
<h3 id="🚨-without-body-parser">🚨 Without <code>body-parser</code>:</h3>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/user'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>body<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ❌ undefined</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-with-body-parser">✅ With <code>body-parser</code>:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> bodyParser <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'body-parser'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Middleware to parse JSON body</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>bodyParser<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Middleware to parse URL-encoded form data</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>bodyParser<span class="token punctuation">.</span><span class="token function">urlencoded</span><span class="token punctuation">(</span><span class="token punctuation">{</span> extended<span class="token punctuation">:</span> <span class="token boolean">true</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/user'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>body<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ✅ Properly parsed object</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'User data received!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="💡-did-you-know">💡 Did you know?</h3>
<p>You <strong>don’t need to install <code>body-parser</code> separately</strong> in newer versions of Express (v4.16+). It’s already built-in!</p>
<h4 id="🔄-so-instead-of-this">🔄 So instead of this:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> bodyParser <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'body-parser'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>bodyParser<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="you-can-just-do">You can just do:</h4>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token function">urlencoded</span><span class="token punctuation">(</span><span class="token punctuation">{</span> extended<span class="token punctuation">:</span> <span class="token boolean">true</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🧪-example-sending-json-in-post-request">🧪 Example: Sending JSON in POST request</h3>
<pre class=" language-json"><code class="prism  language-json">POST <span class="token operator">/</span>user
Content<span class="token operator">-</span>Type<span class="token punctuation">:</span> application<span class="token operator">/</span>json

<span class="token punctuation">{</span>
  <span class="token string">"name"</span><span class="token punctuation">:</span> <span class="token string">"Rajesh"</span><span class="token punctuation">,</span>
  <span class="token string">"age"</span><span class="token punctuation">:</span> <span class="token number">25</span>
<span class="token punctuation">}</span>
</code></pre>
<p>➡️ You can access this as <code>req.body.name</code>, <code>req.body.age</code>, etc.</p>
<h2 id="what-are-websockets-how-are-they-used-in-node.js">38.  What are WebSockets? How are they used in Node.js?</h2>
<p><strong>WebSockets</strong> are a communication protocol that provides <strong>full-duplex</strong>, <strong>persistent</strong> communication between client and server over a <strong>single TCP connection</strong>.</p>
<p>In simple terms:</p>
<ul>
<li>
<p>Unlike HTTP, which is <strong>request-response</strong>,</p>
</li>
<li>
<p>WebSockets allow <strong>real-time</strong> data exchange — both sides can send messages <strong>anytime</strong>.</p>
</li>
</ul>
<hr>
<h3 id="🧠-why-use-websockets">🧠 Why Use WebSockets?</h3>
<p>Perfect for real-time applications like:</p>
<ul>
<li>
<p>🧑‍🤝‍🧑 Chat apps</p>
</li>
<li>
<p>🎮 Multiplayer games</p>
</li>
<li>
<p>📈 Live dashboards</p>
</li>
<li>
<p>🧾 Collaborative tools (e.g., Google Docs-style editors)</p>
</li>
</ul>
<hr>
<h3 id="⚙️-how-to-use-websockets-in-node.js">⚙️ How to Use WebSockets in Node.js</h3>
<p>You can use the <code>ws</code> package — a simple, efficient WebSocket library.</p>
<hr>
<h3 id="✅-step-by-step-setup">✅ Step-by-step Setup</h3>
<h4 id="install-ws">1. Install <code>ws</code>:</h4>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> ws

</code></pre>
<h4 id="basic-websocket-server-example">2. Basic WebSocket Server Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> WebSocket <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'ws'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> server <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">WebSocket<span class="token punctuation">.</span>Server</span><span class="token punctuation">(</span><span class="token punctuation">{</span> port<span class="token punctuation">:</span> <span class="token number">8080</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

server<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'connection'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>ws<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'New client connected'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Send a welcome message</span>
  ws<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Hello from server!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Handle incoming messages</span>
  ws<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'message'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>message<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`Received: </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>message<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    ws<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`You said: </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>message<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  ws<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'close'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Client disconnected'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h4 id="client-side-example-in-browser">3. Client-side Example (in browser):</h4>
<pre class=" language-html"><code class="prism  language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript">
  <span class="token keyword">const</span> socket <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">WebSocket</span><span class="token punctuation">(</span><span class="token string">'ws://localhost:8080'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  socket<span class="token punctuation">.</span><span class="token function-variable function">onopen</span> <span class="token operator">=</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Connected to server'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    socket<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Hi server!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">;</span>

  socket<span class="token punctuation">.</span><span class="token function-variable function">onmessage</span> <span class="token operator">=</span> <span class="token punctuation">(</span>event<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Message from server:'</span><span class="token punctuation">,</span> event<span class="token punctuation">.</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">;</span>
</span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>

</code></pre>
<hr>
<h3 id="🚀-real-use-case-example-chat-app">🚀 Real Use-Case Example: Chat App</h3>
<ul>
<li>
<p>Each client connects to the WebSocket server.</p>
</li>
<li>
<p>Server broadcasts received messages to all connected clients.</p>
</li>
<li>
<p>No need to refresh or poll the server — updates are <strong>instant</strong>.</p>
</li>
</ul>
<hr>
<h3 id="🔒-bonus-you-can-also-use-websocket-over-https-wss-for-secure-connections.">🔒 Bonus: You can also use WebSocket over HTTPS (WSS) for secure connections.</h3>
<h2 id="what-is-the-difference-between-http-and-websockets">39.  What is the difference between HTTP and WebSockets?</h2>
<h3 id="🌐-1.-communication-model">🌐 1. <strong>Communication Model</strong></h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>HTTP</strong></th>
<th><strong>WebSockets</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Type</td>
<td>Request/Response (half-duplex)</td>
<td>Full-duplex (bi-directional)</td>
</tr>
<tr>
<td>Client-server</td>
<td>Client sends, server responds</td>
<td>Both client and server can send anytime</td>
</tr>
<tr>
<td>Connection</td>
<td>New connection for each request</td>
<td>Single persistent connection</td>
</tr>
</tbody>
</table><hr>
<h3 id="⏱️-2.-use-case">⏱️ 2. <strong>Use Case</strong></h3>

<table>
<thead>
<tr>
<th><strong>HTTP</strong></th>
<th><strong>WebSockets</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Best for standard web browsing, APIs</td>
<td>Best for real-time apps (chat, live dashboards)</td>
</tr>
<tr>
<td>Ex: REST API, form submissions</td>
<td>Ex: Chat apps, stock tickers, multiplayer games</td>
</tr>
</tbody>
</table><hr>
<h3 id="⚙️-3.-protocol">⚙️ 3. <strong>Protocol</strong></h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>HTTP</strong></th>
<th><strong>WebSockets</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Protocol</td>
<td><code>http://</code> or <code>https://</code></td>
<td><code>ws://</code> or <code>wss://</code></td>
</tr>
<tr>
<td>Port</td>
<td>80 (HTTP), 443 (HTTPS)</td>
<td>80 (WS), 443 (WSS)</td>
</tr>
<tr>
<td>Headers</td>
<td>Heavy, full HTTP headers</td>
<td>Lightweight, small overhead</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔄-4.-connection-lifecycle">🔄 4. <strong>Connection Lifecycle</strong></h3>

<table>
<thead>
<tr>
<th><strong>HTTP</strong></th>
<th><strong>WebSockets</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Connect → Send Request → Wait for Response → Close</td>
<td>Connect once → Keep open → Real-time messaging</td>
</tr>
</tbody>
</table><hr>
<h3 id="📦-5.-data-transfer">📦 5. <strong>Data Transfer</strong></h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>HTTP</strong></th>
<th><strong>WebSockets</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Data Type</td>
<td>Mostly text/JSON</td>
<td>Text or binary (real-time)</td>
</tr>
<tr>
<td>Streaming Support</td>
<td>Not ideal</td>
<td>Excellent for streaming</td>
</tr>
</tbody>
</table><hr>
<h3 id="🧪-real-world-analogy">🧪 Real-world Analogy</h3>
<ul>
<li><strong>HTTP</strong> is like a walkie-talkie: you press, talk, release, wait.</li>
<li><strong>WebSocket</strong> is like a phone call: both parties can talk freely.</li>
</ul>
<hr>
<h3 id="🧠-tldr">🧠 TL;DR:</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>HTTP</th>
<th>WebSockets</th>
</tr>
</thead>
<tbody>
<tr>
<td>Direction</td>
<td>One-way</td>
<td>Two-way</td>
</tr>
<tr>
<td>Connection</td>
<td>Short-lived</td>
<td>Persistent</td>
</tr>
<tr>
<td>Use-case</td>
<td>APIs, loading pages</td>
<td>Real-time apps, chats, games</td>
</tr>
</tbody>
</table><h2 id="what-is-socket.io-and-how-does-it-work">40.  What is <a href="http://socket.io">socket.io</a>, and how does it work?</h2>
<p><strong><a href="http://Socket.IO">Socket.IO</a></strong> is a JavaScript library that enables <strong>real-time, bi-directional communication</strong> between <strong>web clients and servers</strong>.</p>
<p>It wraps <strong>WebSockets</strong> (and falls back to other techniques like long polling if needed), making real-time communication easier and more reliable.</p>
<hr>
<h3 id="🚀-features-of-socket.io">🚀 Features of <a href="http://Socket.IO">Socket.IO</a></h3>
<ul>
<li>Real-time communication (chat, notifications, live updates)</li>
<li>Auto-reconnection support</li>
<li>Works behind proxies/firewalls</li>
<li>Event-based communication (like <code>socket.emit()</code> and <code>socket.on()</code>)</li>
<li>Supports broadcasting messages to multiple clients</li>
</ul>
<hr>
<h3 id="⚙️-how-does-socket.io-work">⚙️ How Does <a href="http://Socket.IO">Socket.IO</a> Work?</h3>
<ol>
<li><strong>Client connects to server</strong></li>
<li>A WebSocket (or fallback) connection is established</li>
<li>Client and server exchange messages using <strong>custom events</strong></li>
</ol>
<hr>
<h3 id="🧑‍💻-basic-setup">🧑‍💻 Basic Setup</h3>
<h4 id="✅-1.-install-it">✅ 1. Install it</h4>
<p><strong>Server:</strong></p>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> socket.io
</code></pre>
<p><strong>Client:</strong></p>
<pre class=" language-html"><code class="prism  language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span> <span class="token attr-name">src</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>https://cdn.socket.io/4.7.2/socket.io.min.js<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript"></span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>
</code></pre>
<h4 id="✅-2.-server-side-node.js">✅ 2. Server-side (Node.js)</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> http <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'http'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> <span class="token punctuation">{</span> Server <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'socket.io'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> server <span class="token operator">=</span> http<span class="token punctuation">.</span><span class="token function">createServer</span><span class="token punctuation">(</span>app<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> io <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Server</span><span class="token punctuation">(</span>server<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// bind socket.io to server</span>

io<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'connection'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>socket<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'A user connected'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  socket<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'chat message'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>msg<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Message: '</span> <span class="token operator">+</span> msg<span class="token punctuation">)</span><span class="token punctuation">;</span>
    io<span class="token punctuation">.</span><span class="token function">emit</span><span class="token punctuation">(</span><span class="token string">'chat message'</span><span class="token punctuation">,</span> msg<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// broadcast to all clients</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  socket<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'disconnect'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'User disconnected'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

server<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server running on http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h4 id="✅-3.-client-side-html">✅ 3. Client-side (HTML)</h4>
<pre class=" language-html"><code class="prism  language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span> <span class="token attr-name">src</span><span class="token attr-value"><span class="token punctuation">=</span><span class="token punctuation">"</span>https://cdn.socket.io/4.7.2/socket.io.min.js<span class="token punctuation">"</span></span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript"></span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript">
  <span class="token keyword">const</span> socket <span class="token operator">=</span> <span class="token function">io</span><span class="token punctuation">(</span><span class="token string">'http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Send a message</span>
  socket<span class="token punctuation">.</span><span class="token function">emit</span><span class="token punctuation">(</span><span class="token string">'chat message'</span><span class="token punctuation">,</span> <span class="token string">'Hello from client!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Listen for messages</span>
  socket<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'chat message'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>msg<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Received:'</span><span class="token punctuation">,</span> msg<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>
</code></pre>
<hr>
<h3 id="🧠-quick-summary">🧠 Quick Summary</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Protocol</td>
<td>Uses WebSockets + fallbacks</td>
</tr>
<tr>
<td>Connection</td>
<td>Persistent + bi-directional</td>
</tr>
<tr>
<td>Use Cases</td>
<td>Chats, multiplayer games, notifications, etc.</td>
</tr>
<tr>
<td>API Style</td>
<td>Event-driven (<code>emit</code>, <code>on</code>)</td>
</tr>
</tbody>
</table><h2 id="how-do-you-handle-authentication-in-node.js">41.  How do you handle authentication in Node.js?</h2>
<p>Handling authentication in Node.js can be done in multiple ways depending on your application requirements (e.g., sessions, tokens, OAuth, etc.). Here are the most common methods and how they work:</p>
<hr>
<h3 id="✅-1.-using-jwt-json-web-tokens-–-common-for-apis">✅ 1. <strong>Using JWT (JSON Web Tokens)</strong> – Common for APIs</h3>
<p><strong>Best for</strong>: REST APIs, stateless auth</p>
<h4 id="libraries">Libraries:</h4>
<ul>
<li>
<p><code>jsonwebtoken</code></p>
</li>
<li>
<p><code>bcrypt</code> for password hashing</p>
</li>
</ul>
<h4 id="flow">Flow:</h4>
<ol>
<li>
<p>User logs in with email/password.</p>
</li>
<li>
<p>Server verifies credentials and generates a JWT.</p>
</li>
<li>
<p>Token is sent to the client and stored (usually in localStorage or cookies).</p>
</li>
<li>
<p>On future requests, the client sends the token in the <code>Authorization</code> header.</p>
</li>
<li>
<p>Server verifies the token using middleware.</p>
</li>
</ol>
<h4 id="example-3">Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Install: npm install jsonwebtoken bcryptjs</span>
<span class="token keyword">const</span> jwt <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">"jsonwebtoken"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> bcrypt <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">"bcryptjs"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> secretKey <span class="token operator">=</span> <span class="token string">"yourSecretKey"</span><span class="token punctuation">;</span>

<span class="token comment">// Hash password</span>
<span class="token keyword">const</span> hashPassword <span class="token operator">=</span> <span class="token keyword">async</span> <span class="token punctuation">(</span>password<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token keyword">await</span> bcrypt<span class="token punctuation">.</span><span class="token function">hash</span><span class="token punctuation">(</span>password<span class="token punctuation">,</span> <span class="token number">10</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Verify password</span>
<span class="token keyword">const</span> verifyPassword <span class="token operator">=</span> <span class="token keyword">async</span> <span class="token punctuation">(</span>password<span class="token punctuation">,</span> hashedPassword<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token keyword">await</span> bcrypt<span class="token punctuation">.</span><span class="token function">compare</span><span class="token punctuation">(</span>password<span class="token punctuation">,</span> hashedPassword<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Generate token</span>
<span class="token keyword">const</span> <span class="token function-variable function">generateToken</span> <span class="token operator">=</span> <span class="token punctuation">(</span>user<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">return</span> jwt<span class="token punctuation">.</span><span class="token function">sign</span><span class="token punctuation">(</span><span class="token punctuation">{</span> id<span class="token punctuation">:</span> user<span class="token punctuation">.</span>id<span class="token punctuation">,</span> email<span class="token punctuation">:</span> user<span class="token punctuation">.</span>email <span class="token punctuation">}</span><span class="token punctuation">,</span> secretKey<span class="token punctuation">,</span> <span class="token punctuation">{</span> expiresIn<span class="token punctuation">:</span> <span class="token string">"1h"</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token comment">// Middleware to protect routes</span>
<span class="token keyword">const</span> <span class="token function-variable function">authenticateToken</span> <span class="token operator">=</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> token <span class="token operator">=</span> req<span class="token punctuation">.</span>headers<span class="token punctuation">[</span><span class="token string">"authorization"</span><span class="token punctuation">]</span><span class="token operator">?</span><span class="token punctuation">.</span><span class="token function">split</span><span class="token punctuation">(</span><span class="token string">" "</span><span class="token punctuation">)</span><span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>token<span class="token punctuation">)</span> <span class="token keyword">return</span> res<span class="token punctuation">.</span><span class="token function">sendStatus</span><span class="token punctuation">(</span><span class="token number">401</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  jwt<span class="token punctuation">.</span><span class="token function">verify</span><span class="token punctuation">(</span>token<span class="token punctuation">,</span> secretKey<span class="token punctuation">,</span> <span class="token punctuation">(</span>err<span class="token punctuation">,</span> user<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>err<span class="token punctuation">)</span> <span class="token keyword">return</span> res<span class="token punctuation">.</span><span class="token function">sendStatus</span><span class="token punctuation">(</span><span class="token number">403</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    req<span class="token punctuation">.</span>user <span class="token operator">=</span> user<span class="token punctuation">;</span>
    <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="✅-2.-using-sessions-with-express-session-–-great-for-server-rendered-apps">✅ 2. <strong>Using Sessions with Express-Session</strong> – Great for server-rendered apps</h3>
<p><strong>Best for</strong>: Web apps with login forms and session cookies</p>
<h4 id="libraries-1">Libraries:</h4>
<ul>
<li>
<p><code>express-session</code></p>
</li>
<li>
<p><code>connect-mongo</code> (or other stores for persistence)</p>
</li>
</ul>
<h4 id="flow-1">Flow:</h4>
<ol>
<li>
<p>User logs in.</p>
</li>
<li>
<p>Server saves session ID in a cookie and stores session data on the server (or DB).</p>
</li>
<li>
<p>On future requests, the session ID is sent via cookies and looked up by the server.</p>
</li>
</ol>
<h4 id="example-4">Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Install: npm install express-session</span>
<span class="token keyword">const</span> session <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">"express-session"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token function">session</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  secret<span class="token punctuation">:</span> <span class="token string">'yourSecretKey'</span><span class="token punctuation">,</span>
  resave<span class="token punctuation">:</span> <span class="token boolean">false</span><span class="token punctuation">,</span>
  saveUninitialized<span class="token punctuation">:</span> <span class="token boolean">true</span><span class="token punctuation">,</span>
  cookie<span class="token punctuation">:</span> <span class="token punctuation">{</span> secure<span class="token punctuation">:</span> <span class="token boolean">false</span> <span class="token punctuation">}</span> <span class="token comment">// true if using HTTPS</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">"/login"</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token comment">// after verifying user</span>
  req<span class="token punctuation">.</span>session<span class="token punctuation">.</span>user <span class="token operator">=</span> <span class="token punctuation">{</span> id<span class="token punctuation">:</span> user<span class="token punctuation">.</span>id<span class="token punctuation">,</span> email<span class="token punctuation">:</span> user<span class="token punctuation">.</span>email <span class="token punctuation">}</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">"Logged in"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">"/dashboard"</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>req<span class="token punctuation">.</span>session<span class="token punctuation">.</span>user<span class="token punctuation">)</span> <span class="token keyword">return</span> res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">401</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">"Not authenticated"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">"Welcome to dashboard"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="✅-3.-oauth-google-facebook-github-–-for-social-logins">✅ 3. <strong>OAuth (Google, Facebook, GitHub)</strong> – For social logins</h3>
<p><strong>Best for</strong>: Apps that allow third-party logins</p>
<h4 id="libraries-2">Libraries:</h4>
<ul>
<li>
<p><code>passport</code></p>
</li>
<li>
<p><code>passport-google-oauth20</code>, <code>passport-facebook</code>, etc.</p>
</li>
</ul>
<h4 id="example-5">Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Install: npm install passport passport-google-oauth20</span>
<span class="token keyword">const</span> passport <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">"passport"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> GoogleStrategy <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">"passport-google-oauth20"</span><span class="token punctuation">)</span><span class="token punctuation">.</span>Strategy<span class="token punctuation">;</span>

passport<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">GoogleStrategy</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  clientID<span class="token punctuation">:</span> <span class="token string">'YOUR_CLIENT_ID'</span><span class="token punctuation">,</span>
  clientSecret<span class="token punctuation">:</span> <span class="token string">'YOUR_SECRET'</span><span class="token punctuation">,</span>
  callbackURL<span class="token punctuation">:</span> <span class="token string">"/auth/google/callback"</span>
<span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>accessToken<span class="token punctuation">,</span> refreshToken<span class="token punctuation">,</span> profile<span class="token punctuation">,</span> done<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token comment">// save user to DB or find existing</span>
  <span class="token function">done</span><span class="token punctuation">(</span><span class="token keyword">null</span><span class="token punctuation">,</span> profile<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">"/auth/google"</span><span class="token punctuation">,</span> passport<span class="token punctuation">.</span><span class="token function">authenticate</span><span class="token punctuation">(</span><span class="token string">"google"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> scope<span class="token punctuation">:</span> <span class="token punctuation">[</span><span class="token string">"profile"</span><span class="token punctuation">,</span> <span class="token string">"email"</span><span class="token punctuation">]</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">"/auth/google/callback"</span><span class="token punctuation">,</span> passport<span class="token punctuation">.</span><span class="token function">authenticate</span><span class="token punctuation">(</span><span class="token string">"google"</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> failureRedirect<span class="token punctuation">:</span> <span class="token string">"/login"</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
  <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">redirect</span><span class="token punctuation">(</span><span class="token string">"/dashboard"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="✅-4.-auth-with-firebase-auth0-or-cognito-3rd-party-auth">✅ 4. <strong>Auth with Firebase, Auth0, or Cognito</strong> (3rd-party auth)</h3>
<ul>
<li>
<p>Firebase: Easy for frontend integration.</p>
</li>
<li>
<p>Auth0: Offers JWT + OAuth + RBAC.</p>
</li>
<li>
<p>AWS Cognito: More powerful, but more complex.</p>
</li>
</ul>
<h2 id="what-are-jwts-and-how-are-they-used-in-authentication">42.  What are JWTs, and how are they used in authentication?</h2>
<p>JWTs (JSON Web Tokens) are a popular and secure way to <strong>handle authentication</strong> in modern web applications—especially for REST APIs and mobile apps.</p>
<hr>
<h3 id="🔐-what-is-a-jwt">🔐 What is a JWT?</h3>
<p>A <strong>JWT</strong> is a compact, URL-safe token that represents claims between two parties. It’s commonly used for <strong>authentication</strong> and <strong>information exchange</strong>.</p>
<p>A JWT looks like this:</p>
<pre><code>eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJ1c2VySWQiOiIxMjM0NTYiLCJyb2xlIjoiYWRtaW4ifQ.
dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk

</code></pre>
<hr>
<h3 id="🧩-jwt-structure">🧩 JWT Structure</h3>
<p>A JWT has <strong>three parts</strong>, separated by dots:</p>
<ol>
<li>
<p><strong>Header</strong>: Algorithm &amp; token type</p>
</li>
<li>
<p><strong>Payload</strong>: Claims/data (e.g., <code>userId</code>, <code>role</code>)</p>
</li>
<li>
<p><strong>Signature</strong>: Verifies that the token wasn’t tampered with</p>
</li>
</ol>
<h4 id="example-6">Example:</h4>
<pre class=" language-json"><code class="prism  language-json">Header<span class="token punctuation">:</span>
<span class="token punctuation">{</span>
  <span class="token string">"alg"</span><span class="token punctuation">:</span> <span class="token string">"HS256"</span><span class="token punctuation">,</span>
  <span class="token string">"typ"</span><span class="token punctuation">:</span> <span class="token string">"JWT"</span>
<span class="token punctuation">}</span>

Payload<span class="token punctuation">:</span>
<span class="token punctuation">{</span>
  <span class="token string">"userId"</span><span class="token punctuation">:</span> <span class="token string">"123456"</span><span class="token punctuation">,</span>
  <span class="token string">"role"</span><span class="token punctuation">:</span> <span class="token string">"admin"</span><span class="token punctuation">,</span>
  <span class="token string">"exp"</span><span class="token punctuation">:</span> <span class="token number">1712784000</span>
<span class="token punctuation">}</span>

</code></pre>
<hr>
<h3 id="🔄-how-jwt-is-used-in-authentication">🔄 How JWT Is Used in Authentication</h3>
<h4 id="✅-1.-user-logs-in">✅ 1. <strong>User Logs In</strong></h4>
<p>User sends email/password to <code>/login</code>.</p>
<h4 id="✅-2.-server-validates-credentials">✅ 2. <strong>Server Validates Credentials</strong></h4>
<p>Server checks the credentials and creates a JWT if valid.</p>
<h4 id="✅-3.-jwt-sent-to-client">✅ 3. <strong>JWT Sent to Client</strong></h4>
<p>Client stores the token (e.g., in <code>localStorage</code>, <code>sessionStorage</code>, or <code>cookie</code>).</p>
<h4 id="✅-4.-client-sends-jwt-on-requests">✅ 4. <strong>Client Sends JWT on Requests</strong></h4>
<p>Client includes the token in the <code>Authorization</code> header:</p>
<pre><code>Authorization: Bearer &lt;JWT_TOKEN&gt;

</code></pre>
<h4 id="✅-5.-server-verifies-token">✅ 5. <strong>Server Verifies Token</strong></h4>
<p>Server uses a secret key to verify the token. If valid, it extracts the user data and allows access.</p>
<hr>
<h3 id="✅-why-use-jwt">✅ Why Use JWT?</h3>
<ul>
<li>
<p>✅ <strong>Stateless</strong> – No need to store sessions on the server</p>
</li>
<li>
<p>✅ <strong>Scalable</strong> – Ideal for microservices and APIs</p>
</li>
<li>
<p>✅ <strong>Cross-platform</strong> – Works on web, mobile, etc.</p>
</li>
<li>
<p>✅ <strong>Secure</strong> – With proper implementation (e.g., HTTPS, token expiration)</p>
</li>
</ul>
<hr>
<h3 id="⚠️-jwt-security-tips">⚠️ JWT Security Tips</h3>
<ul>
<li>
<p>Always use <strong>HTTPS</strong></p>
</li>
<li>
<p>Set <strong>expiration time</strong> (<code>exp</code>)</p>
</li>
<li>
<p>Avoid storing sensitive data in the payload</p>
</li>
<li>
<p>Use <strong>short-lived tokens</strong> with refresh tokens for long sessions</p>
</li>
</ul>
<h2 id="how-do-you-implement-oauth-authentication-in-node.js">43.  How do you implement OAuth authentication in Node.js?</h2>
<p>Implementing <strong>OAuth authentication in Node.js</strong> is easiest and most flexible using the <strong>Passport.js</strong> library—it has ready-made strategies for providers like Google, GitHub, Facebook, etc.</p>
<p>Here’s a complete overview using <strong>Google OAuth 2.0</strong> as an example:</p>
<hr>
<h3 id="✅-step-by-step-google-oauth-with-node.js--express--passport">✅ Step-by-Step: Google OAuth with Node.js + Express + Passport</h3>
<hr>
<h3 id="📦-1.-install-required-packages">📦 1. Install Required Packages</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> express passport passport-google-oauth20 express-session

</code></pre>
<hr>
<h3 id="🧠-2.-configure-google-developer-console">🧠 2. Configure Google Developer Console</h3>
<ul>
<li>
<p>Go to <a href="https://console.cloud.google.com/">Google Cloud Console</a></p>
</li>
<li>
<p>Create a new project</p>
</li>
<li>
<p>Enable <strong>Google+ API / Google Identity</strong></p>
</li>
<li>
<p>Go to <strong>OAuth consent screen</strong> → Set up app name and scopes</p>
</li>
<li>
<p>Go to <strong>Credentials</strong> → Create <strong>OAuth 2.0 Client ID</strong></p>
<ul>
<li>
<p><strong>Redirect URI</strong>: <code>http://localhost:3000/auth/google/callback</code></p>
</li>
<li>
<p>Note down the <strong>Client ID</strong> and <strong>Client Secret</strong></p>
</li>
</ul>
</li>
</ul>
<hr>
<h3 id="🧩-3.-basic-express-setup">🧩 3. Basic Express Setup</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> session <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express-session'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> passport <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'passport'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> GoogleStrategy <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'passport-google-oauth20'</span><span class="token punctuation">)</span><span class="token punctuation">.</span>Strategy<span class="token punctuation">;</span>

<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Session middleware</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token function">session</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  secret<span class="token punctuation">:</span> <span class="token string">'yourSecretKey'</span><span class="token punctuation">,</span>
  resave<span class="token punctuation">:</span> <span class="token boolean">false</span><span class="token punctuation">,</span>
  saveUninitialized<span class="token punctuation">:</span> <span class="token boolean">false</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Passport middleware</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>passport<span class="token punctuation">.</span><span class="token function">initialize</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>passport<span class="token punctuation">.</span><span class="token function">session</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🔑-4.-set-up-passport-strategy">🔑 4. Set Up Passport Strategy</h3>
<pre class=" language-js"><code class="prism  language-js">passport<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">GoogleStrategy</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  clientID<span class="token punctuation">:</span> <span class="token string">'YOUR_GOOGLE_CLIENT_ID'</span><span class="token punctuation">,</span>
  clientSecret<span class="token punctuation">:</span> <span class="token string">'YOUR_GOOGLE_CLIENT_SECRET'</span><span class="token punctuation">,</span>
  callbackURL<span class="token punctuation">:</span> <span class="token string">"/auth/google/callback"</span>
<span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>accessToken<span class="token punctuation">,</span> refreshToken<span class="token punctuation">,</span> profile<span class="token punctuation">,</span> done<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token comment">// Save user to DB or session (for now just pass the profile)</span>
  <span class="token keyword">return</span> <span class="token function">done</span><span class="token punctuation">(</span><span class="token keyword">null</span><span class="token punctuation">,</span> profile<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Serialize/deserialize user to session</span>
passport<span class="token punctuation">.</span><span class="token function">serializeUser</span><span class="token punctuation">(</span><span class="token punctuation">(</span>user<span class="token punctuation">,</span> done<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token function">done</span><span class="token punctuation">(</span><span class="token keyword">null</span><span class="token punctuation">,</span> user<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
passport<span class="token punctuation">.</span><span class="token function">deserializeUser</span><span class="token punctuation">(</span><span class="token punctuation">(</span>obj<span class="token punctuation">,</span> done<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token function">done</span><span class="token punctuation">(</span><span class="token keyword">null</span><span class="token punctuation">,</span> obj<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🚪-5.-define-routes">🚪 5. Define Routes</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Trigger Google OAuth</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/auth/google'</span><span class="token punctuation">,</span>
  passport<span class="token punctuation">.</span><span class="token function">authenticate</span><span class="token punctuation">(</span><span class="token string">'google'</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> scope<span class="token punctuation">:</span> <span class="token punctuation">[</span><span class="token string">'profile'</span><span class="token punctuation">,</span> <span class="token string">'email'</span><span class="token punctuation">]</span> <span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Handle OAuth callback</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/auth/google/callback'</span><span class="token punctuation">,</span>
  passport<span class="token punctuation">.</span><span class="token function">authenticate</span><span class="token punctuation">(</span><span class="token string">'google'</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> failureRedirect<span class="token punctuation">:</span> <span class="token string">'/login'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
  <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">redirect</span><span class="token punctuation">(</span><span class="token string">'/profile'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Redirect after login</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Profile page (protected)</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/profile'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>req<span class="token punctuation">.</span>user<span class="token punctuation">)</span> <span class="token keyword">return</span> res<span class="token punctuation">.</span><span class="token function">redirect</span><span class="token punctuation">(</span><span class="token string">'/login'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`&lt;h1&gt;Hello </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>user<span class="token punctuation">.</span>displayName<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">&lt;/h1&gt;&lt;a href="/logout"&gt;Logout&lt;/a&gt;`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Logout route</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/logout'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  req<span class="token punctuation">.</span><span class="token function">logout</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">redirect</span><span class="token punctuation">(</span><span class="token string">'/'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'&lt;a href="/auth/google"&gt;Login with Google&lt;/a&gt;'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🧪-6.-run-your-app">🧪 6. Run Your App</h3>
<pre class=" language-bash"><code class="prism  language-bash">node index.js

</code></pre>
<p>Visit <code>http://localhost:3000</code> and click <strong>“Login with Google”</strong>.</p>
<hr>
<h3 id="🎯-summary">🎯 Summary</h3>
<ul>
<li>
<p>Use <strong>Passport.js</strong> with the appropriate OAuth strategy</p>
</li>
<li>
<p>Implement <code>serializeUser</code>/<code>deserializeUser</code> for session support</p>
</li>
<li>
<p>Secure your app using <code>HTTPS</code>, proper scopes, and validation</p>
</li>
</ul>
<h2 id="what-is-passport.js-how-does-it-work">44.  What is Passport.js? How does it work?</h2>
<h3 id="🛂-what-is-passport.js">🛂 What is Passport.js?</h3>
<p><strong>Passport.js</strong> is a popular <strong>authentication middleware</strong> for <strong>Node.js</strong>, designed to be <strong>simple</strong>, <strong>modular</strong>, and <strong>extensible</strong>.</p>
<p>It allows you to <strong>plug in different authentication strategies</strong> like:</p>
<ul>
<li>
<p>✅ Local (username/password)</p>
</li>
<li>
<p>🔐 OAuth (Google, Facebook, GitHub, etc.)</p>
</li>
<li>
<p>🧾 JWT (JSON Web Tokens)</p>
</li>
<li>
<p>📦 Custom strategies (if needed)</p>
</li>
</ul>
<blockquote>
<p>Think of Passport like a <strong>universal plug</strong> that fits all kinds of login methods into your app without having to reinvent the wheel.</p>
</blockquote>
<hr>
<h3 id="⚙️-how-passport.js-works">⚙️ How Passport.js Works</h3>
<p>Here’s the high-level flow:</p>
<ol>
<li>
<p><strong>User hits a login route</strong> (e.g., <code>/login</code>, <code>/auth/google</code>)</p>
</li>
<li>
<p>Passport uses a <strong>strategy</strong> to authenticate (e.g., Google OAuth)</p>
</li>
<li>
<p>If successful, it calls a <code>callback</code> with the user profile</p>
</li>
<li>
<p>You save the user info (usually to a session or database)</p>
</li>
<li>
<p>User info is attached to <code>req.user</code>, accessible on any protected route</p>
</li>
</ol>
<hr>
<h3 id="🔧-key-components">🔧 Key Components</h3>
<h4 id="✅-strategies">✅ Strategies</h4>
<p>Each login method is a “strategy”. Example:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> LocalStrategy <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'passport-local'</span><span class="token punctuation">)</span><span class="token punctuation">.</span>Strategy<span class="token punctuation">;</span>
<span class="token keyword">const</span> GoogleStrategy <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'passport-google-oauth20'</span><span class="token punctuation">)</span><span class="token punctuation">.</span>Strategy<span class="token punctuation">;</span>

</code></pre>
<h4 id="✅-passport.usestrategy">✅ <code>passport.use(strategy)</code></h4>
<p>You define how Passport authenticates users with a strategy.</p>
<h4 id="✅-passport.serializeuser--passport.deserializeuser">✅ <code>passport.serializeUser()</code> / <code>passport.deserializeUser()</code></h4>
<p>These tell Passport how to <strong>store user info in the session</strong> (e.g., just user ID) and <strong>retrieve it</strong> later.</p>
<h4 id="✅-passport.authenticate">✅ <code>passport.authenticate()</code></h4>
<p>Middleware that triggers the strategy:</p>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/login'</span><span class="token punctuation">,</span> passport<span class="token punctuation">.</span><span class="token function">authenticate</span><span class="token punctuation">(</span><span class="token string">'local'</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
  successRedirect<span class="token punctuation">:</span> <span class="token string">'/dashboard'</span><span class="token punctuation">,</span>
  failureRedirect<span class="token punctuation">:</span> <span class="token string">'/login'</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🔁-passport-session-flow-for-localoauth">🔁 Passport Session Flow (for Local/OAuth)</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token punctuation">[</span>Login Page<span class="token punctuation">]</span> → <span class="token punctuation">[</span>POST /login<span class="token punctuation">]</span>
    ↓
passport.authenticate<span class="token punctuation">(</span><span class="token string">'strategy'</span><span class="token punctuation">)</span>
    ↓
User verified? → Yes → serializeUser → save session
    ↓
User returns later → deserializeUser → fetch user
    ↓
Route gets req.user 🎉

</code></pre>
<hr>
<h3 id="✨-why-use-passport">✨ Why Use Passport?</h3>
<ul>
<li>
<p>🔌 Supports 500+ strategies out of the box</p>
</li>
<li>
<p>🔐 Secure and standardized</p>
</li>
<li>
<p>💼 Easy to integrate with session or token-based systems</p>
</li>
<li>
<p>🧱 Works great with Express and other Node.js frameworks</p>
</li>
</ul>
<h2 id="what-is-middleware-chaining-in-express.js">45.  What is middleware chaining in Express.js?</h2>
<p><strong>Middleware chaining</strong> in Express.js refers to calling <strong>multiple middleware functions</strong> in sequence during a request-response cycle.</p>
<p>Each middleware function:</p>
<ul>
<li>
<p>Has access to <code>req</code>, <code>res</code>, and <code>next</code></p>
</li>
<li>
<p>Can perform some logic (like logging, auth, validation, etc.)</p>
</li>
<li>
<p>Calls <code>next()</code> to pass control to the next middleware</p>
</li>
</ul>
<h4 id="✅-example-6">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> <span class="token function-variable function">logger</span> <span class="token operator">=</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>method<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string"> </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>req<span class="token punctuation">.</span>url<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Passes control to next middleware</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> <span class="token function-variable function">authenticate</span> <span class="token operator">=</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">,</span> next<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>req<span class="token punctuation">.</span>query<span class="token punctuation">.</span>token <span class="token operator">===</span> <span class="token string">'123'</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">else</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">401</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Unauthorized'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>logger<span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/secure'</span><span class="token punctuation">,</span> authenticate<span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'Access granted!'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<p>⏩ This creates a <strong>chain of middleware</strong>: <code>logger</code> → <code>authenticate</code> → route handler.</p>
<h2 id="how-do-you-serve-static-files-in-express.js">46.  How do you serve static files in Express.js?</h2>
<p>To serve static files like <strong>HTML, CSS, JS, images</strong>, etc., you use Express’s built-in <code>express.static</code> middleware.</p>
<h4 id="✅-example-7">✅ Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Serve static files from "public" directory</span>
app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token keyword">static</span><span class="token punctuation">(</span><span class="token string">'public'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server running on http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<p>If you have:</p>
<pre><code>public/
├── index.html
├── style.css
└── script.js

</code></pre>
<p>You can access:</p>
<ul>
<li>
<p><code>http://localhost:3000/index.html</code></p>
</li>
<li>
<p><code>http://localhost:3000/style.css</code></p>
</li>
<li>
<p><code>http://localhost:3000/script.js</code></p>
</li>
</ul>
<p>You can also set a <strong>virtual path prefix</strong>:</p>
<pre class=" language-js"><code class="prism  language-js">app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span><span class="token string">'/static'</span><span class="token punctuation">,</span> express<span class="token punctuation">.</span><span class="token keyword">static</span><span class="token punctuation">(</span><span class="token string">'public'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<p>Now you’d access <code>index.html</code> at:</p>
<pre><code>http://localhost:3000/static/index.html

</code></pre>
<h2 id="how-does-node.js-interact-with-databases">47.  How does Node.js interact with databases?</h2>
<p>In a Node.js app, interacting with databases is done using <strong>database drivers</strong> or <strong>ORMs (Object Relational Mappers)</strong> that allow you to send queries and retrieve results asynchronously.</p>
<hr>
<h3 id="🔌-common-ways-node.js-interacts-with-databases">🔌 Common Ways Node.js Interacts with Databases</h3>
<h4 id="using-native-drivers-low-level-control">1. <strong>Using Native Drivers (Low-level control)</strong></h4>
<p>Direct communication with the database using its official or third-party library.</p>
<p>✅ More control<br>
⚠️ More manual work</p>
<h5 id="examples">Examples:</h5>
<ul>
<li>
<p><strong>MongoDB</strong> → <code>mongodb</code> driver</p>
</li>
<li>
<p><strong>PostgreSQL</strong> → <code>pg</code></p>
</li>
<li>
<p><strong>MySQL</strong> → <code>mysql2</code></p>
</li>
</ul>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// MongoDB example</span>
<span class="token keyword">const</span> <span class="token punctuation">{</span> MongoClient <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongodb'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> client <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">MongoClient</span><span class="token punctuation">(</span><span class="token string">'mongodb://localhost:27017'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">run</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">await</span> client<span class="token punctuation">.</span><span class="token function">connect</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token keyword">const</span> db <span class="token operator">=</span> client<span class="token punctuation">.</span><span class="token function">db</span><span class="token punctuation">(</span><span class="token string">'testDB'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token keyword">const</span> users <span class="token operator">=</span> db<span class="token punctuation">.</span><span class="token function">collection</span><span class="token punctuation">(</span><span class="token string">'users'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token keyword">const</span> result <span class="token operator">=</span> <span class="token keyword">await</span> users<span class="token punctuation">.</span><span class="token function">findOne</span><span class="token punctuation">(</span><span class="token punctuation">{</span> name<span class="token punctuation">:</span> <span class="token string">'Alice'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>result<span class="token punctuation">)</span><span class="token punctuation">;</span>
  client<span class="token punctuation">.</span><span class="token function">close</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
<span class="token function">run</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h4 id="using-ormsodms-high-level-abstraction">2. <strong>Using ORMs/ODMs (High-level abstraction)</strong></h4>
<p>ORMS let you interact with the database using objects instead of raw queries. They simplify CRUD operations, validations, and relationships.</p>
<h5 id="popular-orms">Popular ORMs:</h5>
<ul>
<li>
<p><strong>Sequelize</strong> → for SQL databases (PostgreSQL, MySQL, etc.)</p>
</li>
<li>
<p><strong>TypeORM</strong> → also for SQL databases, works great with TypeScript</p>
</li>
<li>
<p><strong>Prisma</strong> → a modern ORM that supports PostgreSQL, MySQL, SQLite, MongoDB</p>
</li>
<li>
<p><strong>Mongoose</strong> → for MongoDB</p>
</li>
</ul>
<h5 id="example-using-mongoose-mongodb-odm">Example using Mongoose (MongoDB ODM):</h5>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> mongoose <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongoose'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

mongoose<span class="token punctuation">.</span><span class="token function">connect</span><span class="token punctuation">(</span><span class="token string">'mongodb://localhost:27017/testDB'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> User <span class="token operator">=</span> mongoose<span class="token punctuation">.</span><span class="token function">model</span><span class="token punctuation">(</span><span class="token string">'User'</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
  name<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  email<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> run <span class="token operator">=</span> <span class="token keyword">async</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> user <span class="token operator">=</span> <span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">create</span><span class="token punctuation">(</span><span class="token punctuation">{</span> name<span class="token punctuation">:</span> <span class="token string">'Rajesh'</span><span class="token punctuation">,</span> email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>user<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token function">run</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🔄-node.js--db-interaction-flow">🔄 Node.js + DB Interaction Flow:</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token punctuation">[</span>Client Request<span class="token punctuation">]</span> 
    ↓
<span class="token punctuation">[</span>Express Route Handler<span class="token punctuation">]</span>
    ↓
<span class="token punctuation">[</span>Database Query <span class="token punctuation">(</span>via driver or ORM<span class="token punctuation">)</span><span class="token punctuation">]</span>
    ↓
<span class="token punctuation">[</span>Return Response to Client<span class="token punctuation">]</span>

</code></pre>
<hr>
<h3 id="🧠-key-concepts">🧠 Key Concepts</h3>
<ul>
<li>
<p>Node.js is <strong>asynchronous</strong>, so DB operations use <strong>callbacks</strong>, <strong>Promises</strong>, or <strong>async/await</strong></p>
</li>
<li>
<p>Use <strong>connection pooling</strong> for efficiency</p>
</li>
<li>
<p>Handle <strong>errors</strong> properly with <code>try/catch</code> or <code>.catch()</code></p>
</li>
<li>
<p>Keep <strong>secrets/configs</strong> like DB URLs in <code>.env</code> files (use <code>dotenv</code> package)</p>
</li>
</ul>
<h2 id="what-is-the-difference-between-sql-and-nosql-databases">48.  What is the difference between SQL and NoSQL databases?</h2>
<h3 id="🆚-sql-vs-nosql">🆚 SQL vs NoSQL</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>SQL (Relational DB)</strong></th>
<th><strong>NoSQL (Non-relational DB)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Data Model</strong></td>
<td>Tables with rows and columns</td>
<td>Documents, key-value pairs, graphs, etc.</td>
</tr>
<tr>
<td><strong>Schema</strong></td>
<td>Fixed schema (defined upfront)</td>
<td>Dynamic schema (flexible structure)</td>
</tr>
<tr>
<td><strong>Query Language</strong></td>
<td>SQL (Structured Query Language)</td>
<td>No standard — uses APIs or query methods</td>
</tr>
<tr>
<td><strong>Examples</strong></td>
<td>MySQL, PostgreSQL, Oracle, SQL Server</td>
<td>MongoDB, Cassandra, Redis, CouchDB</td>
</tr>
<tr>
<td><strong>Joins</strong></td>
<td>Supports joins between tables</td>
<td>Generally avoids joins (denormalized data)</td>
</tr>
<tr>
<td><strong>Transactions</strong></td>
<td>Strong ACID compliance</td>
<td>Some support, but eventual consistency common</td>
</tr>
<tr>
<td><strong>Scalability</strong></td>
<td>Vertically scalable (scale up)</td>
<td>Horizontally scalable (scale out)</td>
</tr>
<tr>
<td><strong>Best For</strong></td>
<td>Structured data with complex relationships</td>
<td>Unstructured or semi-structured data</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔢-sql-database-example-postgresql--mysql">🔢 SQL Database Example (PostgreSQL / MySQL)</h3>
<pre class=" language-sql"><code class="prism  language-sql"><span class="token keyword">CREATE</span> <span class="token keyword">TABLE</span> users <span class="token punctuation">(</span>
  id <span class="token keyword">INT</span> <span class="token keyword">PRIMARY</span> <span class="token keyword">KEY</span><span class="token punctuation">,</span>
  name <span class="token keyword">VARCHAR</span><span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
  email <span class="token keyword">VARCHAR</span><span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">SELECT</span> <span class="token operator">*</span> <span class="token keyword">FROM</span> users <span class="token keyword">WHERE</span> email <span class="token operator">=</span> <span class="token string">'rajesh@example.com'</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🗂️-nosql-database-example-mongodb">🗂️ NoSQL Database Example (MongoDB)</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token punctuation">{</span>
  _id<span class="token punctuation">:</span> <span class="token function">ObjectId</span><span class="token punctuation">(</span><span class="token string">"..."</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
  name<span class="token punctuation">:</span> <span class="token string">"Rajesh"</span><span class="token punctuation">,</span>
  email<span class="token punctuation">:</span> <span class="token string">"rajesh@example.com"</span><span class="token punctuation">,</span>
  hobbies<span class="token punctuation">:</span> <span class="token punctuation">[</span><span class="token string">"gym"</span><span class="token punctuation">,</span> <span class="token string">"coding"</span><span class="token punctuation">]</span>
<span class="token punctuation">}</span>
</code></pre>
<pre class=" language-js"><code class="prism  language-js">db<span class="token punctuation">.</span>users<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span><span class="token punctuation">{</span> email<span class="token punctuation">:</span> <span class="token string">"rajesh@example.com"</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="🧠-when-to-use-what">🧠 When to Use What?</h3>

<table>
<thead>
<tr>
<th>Use SQL When…</th>
<th>Use NoSQL When…</th>
</tr>
</thead>
<tbody>
<tr>
<td>Data is structured and relational</td>
<td>Data is hierarchical, flexible, or evolving</td>
</tr>
<tr>
<td>You need complex queries &amp; transactions</td>
<td>You need high scalability and performance</td>
</tr>
<tr>
<td>Relationships and data integrity are key</td>
<td>Speed and scale are more important</td>
</tr>
<tr>
<td>App requirements are well defined</td>
<td>Schema needs to be flexible</td>
</tr>
</tbody>
</table><hr>
<h3 id="🔧-in-real-life">🔧 In Real Life:</h3>
<ul>
<li><strong>SQL</strong>: Banking systems, CRMs, ERP software</li>
<li><strong>NoSQL</strong>: Real-time apps, IoT, analytics dashboards, product catalogs</li>
</ul>
<h2 id="how-do-you-connect-a-node.js-application-to-mongodb">49.  How do you connect a Node.js application to MongoDB?</h2>
<p>Connecting a Node.js application to <strong>MongoDB</strong> is easy and efficient using the official <strong>MongoDB Node.js Driver</strong> or the popular <strong>ODM (Object Data Modeling) library</strong> called <strong>Mongoose</strong>.</p>
<p>I’ll show you both ways. Let’s go 👇</p>
<hr>
<h2 id="🟢-method-1-using-mongoose-most-popular">🟢 Method 1: Using Mongoose (Most Popular)</h2>
<h3 id="✅-step-1-install-mongoose">✅ Step 1: Install Mongoose</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> mongoose

</code></pre>
<h3 id="✅-step-2-connect-to-mongodb">✅ Step 2: Connect to MongoDB</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// db.js</span>
<span class="token keyword">const</span> mongoose <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongoose'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

mongoose<span class="token punctuation">.</span><span class="token function">connect</span><span class="token punctuation">(</span><span class="token string">'mongodb://localhost:27017/myapp'</span><span class="token punctuation">,</span> <span class="token punctuation">{</span>
  useNewUrlParser<span class="token punctuation">:</span> <span class="token boolean">true</span><span class="token punctuation">,</span>
  useUnifiedTopology<span class="token punctuation">:</span> <span class="token boolean">true</span><span class="token punctuation">,</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span>
<span class="token punctuation">.</span><span class="token function">then</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"MongoDB connected ✅"</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>err <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">error</span><span class="token punctuation">(</span><span class="token string">"Connection error ❌"</span><span class="token punctuation">,</span> err<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h3 id="✅-step-3-define-a-schema-and-model">✅ Step 3: Define a Schema and Model</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// models/User.js</span>
<span class="token keyword">const</span> mongoose <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongoose'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> userSchema <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">mongoose<span class="token punctuation">.</span>Schema</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  name<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  email<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  age<span class="token punctuation">:</span> Number
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

module<span class="token punctuation">.</span>exports <span class="token operator">=</span> mongoose<span class="token punctuation">.</span><span class="token function">model</span><span class="token punctuation">(</span><span class="token string">'User'</span><span class="token punctuation">,</span> userSchema<span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h3 id="✅-step-4-use-the-model-in-your-app">✅ Step 4: Use the Model in Your App</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// index.js</span>
<span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> User <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./models/User'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./db'</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// connect to MongoDB</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/users'</span><span class="token punctuation">,</span> <span class="token keyword">async</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> user <span class="token operator">=</span> <span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">create</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>body<span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span>user<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'Server running on port 3000'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h2 id="🟡-method-2-using-native-mongodb-driver">🟡 Method 2: Using Native MongoDB Driver</h2>
<h3 id="✅-step-1-install-mongodb-driver">✅ Step 1: Install MongoDB Driver</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> <span class="token function">install</span> mongodb

</code></pre>
<h3 id="✅-step-2-connect-and-query">✅ Step 2: Connect and Query</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> <span class="token punctuation">{</span> MongoClient <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongodb'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> url <span class="token operator">=</span> <span class="token string">'mongodb://localhost:27017'</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> client <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">MongoClient</span><span class="token punctuation">(</span>url<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">run</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">await</span> client<span class="token punctuation">.</span><span class="token function">connect</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">"MongoDB connected ✅"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">const</span> db <span class="token operator">=</span> client<span class="token punctuation">.</span><span class="token function">db</span><span class="token punctuation">(</span><span class="token string">'myapp'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">const</span> users <span class="token operator">=</span> db<span class="token punctuation">.</span><span class="token function">collection</span><span class="token punctuation">(</span><span class="token string">'users'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token comment">// Insert a user</span>
    <span class="token keyword">await</span> users<span class="token punctuation">.</span><span class="token function">insertOne</span><span class="token punctuation">(</span><span class="token punctuation">{</span> name<span class="token punctuation">:</span> <span class="token string">'Rajesh'</span><span class="token punctuation">,</span> email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token comment">// Find users</span>
    <span class="token keyword">const</span> allUsers <span class="token operator">=</span> <span class="token keyword">await</span> users<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">toArray</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span>allUsers<span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token punctuation">}</span> <span class="token keyword">finally</span> <span class="token punctuation">{</span>
    <span class="token keyword">await</span> client<span class="token punctuation">.</span><span class="token function">close</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
<span class="token function">run</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token keyword">catch</span><span class="token punctuation">(</span>console<span class="token punctuation">.</span>error<span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h2 id="🧪-mongodb-uri-format-for-local-or-cloud">🧪 MongoDB URI Format (for local or cloud)</h2>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token comment"># Local</span>
mongodb://localhost:27017/myapp

<span class="token comment"># MongoDB Atlas (cloud)</span>
mongodb+srv://<span class="token operator">&lt;</span>username<span class="token operator">&gt;</span>:<span class="token operator">&lt;</span>password<span class="token operator">&gt;</span>@cluster0.mongodb.net/myapp?retryWrites<span class="token operator">=</span>true<span class="token operator">&amp;</span>w<span class="token operator">=</span>majority

</code></pre>
<hr>
<h2 id="🚀-recap">🚀 Recap</h2>
<p>Approach</p>
<p>Best For</p>
<p><strong>Mongoose</strong></p>
<p>Rapid dev with schema/model structure</p>
<p><strong>MongoDB Driver</strong></p>
<p>Lightweight, low-level control</p>
<h2 id="what-is-mongoose-how-does-it-help-in-mongodb-interactions">50.  What is Mongoose? How does it help in MongoDB interactions?</h2>
<p><strong>Mongoose</strong> is a popular <strong>ODM (Object Data Modeling)</strong> library for <strong>MongoDB</strong> and <strong>Node.js</strong>.</p>
<p>It acts as a <strong>bridge between MongoDB and your application</strong> by allowing you to:</p>
<ul>
<li>
<p>Define <strong>schemas</strong> (structure for your documents)</p>
</li>
<li>
<p>Use <strong>models</strong> to interact with collections</p>
</li>
<li>
<p>Handle <strong>validations</strong>, <strong>relationships</strong>, and <strong>middleware</strong></p>
</li>
<li>
<p>Abstract MongoDB queries into easy-to-use methods</p>
</li>
</ul>
<hr>
<h4 id="✅-benefits-of-using-mongoose">✅ Benefits of Using Mongoose:</h4>
<ul>
<li>
<p><strong>Schema enforcement</strong> → ensures your documents follow a consistent structure</p>
</li>
<li>
<p><strong>Data validation</strong> → automatic field checks before saving to the DB</p>
</li>
<li>
<p><strong>Built-in methods</strong> → like <code>.save()</code>, <code>.find()</code>, <code>.updateOne()</code></p>
</li>
<li>
<p><strong>Middleware</strong> support → run logic before/after DB operations</p>
</li>
<li>
<p><strong>Population</strong> → simulate joins using <code>.populate()</code></p>
</li>
</ul>
<h2 id="how-do-you-define-a-schema-in-mongoose">51.  How do you define a schema in Mongoose?</h2>
<p>A <strong>schema</strong> defines the structure of a document (like a table schema in SQL).</p>
<h4 id="✅-step-by-step">✅ Step-by-step:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> mongoose <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongoose'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Define a schema</span>
<span class="token keyword">const</span> userSchema <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">mongoose<span class="token punctuation">.</span>Schema</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  name<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    type<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
    required<span class="token punctuation">:</span> <span class="token boolean">true</span><span class="token punctuation">,</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
  email<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    type<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
    unique<span class="token punctuation">:</span> <span class="token boolean">true</span><span class="token punctuation">,</span>
    required<span class="token punctuation">:</span> <span class="token boolean">true</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
  age<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    type<span class="token punctuation">:</span> Number<span class="token punctuation">,</span>
    min<span class="token punctuation">:</span> <span class="token number">18</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
  isActive<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    type<span class="token punctuation">:</span> Boolean<span class="token punctuation">,</span>
    <span class="token keyword">default</span><span class="token punctuation">:</span> <span class="token boolean">true</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
  createdAt<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    type<span class="token punctuation">:</span> Date<span class="token punctuation">,</span>
    <span class="token keyword">default</span><span class="token punctuation">:</span> Date<span class="token punctuation">.</span>now
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Create a model from the schema</span>
<span class="token keyword">const</span> User <span class="token operator">=</span> mongoose<span class="token punctuation">.</span><span class="token function">model</span><span class="token punctuation">(</span><span class="token string">'User'</span><span class="token punctuation">,</span> userSchema<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Export the model</span>
module<span class="token punctuation">.</span>exports <span class="token operator">=</span> User<span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="✨-using-the-schema">✨ Using the Schema:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> User <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'./models/User'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Create a new user</span>
<span class="token keyword">const</span> newUser <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">User</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  name<span class="token punctuation">:</span> <span class="token string">'Rajesh'</span><span class="token punctuation">,</span>
  email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span><span class="token punctuation">,</span>
  age<span class="token punctuation">:</span> <span class="token number">25</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">await</span> newUser<span class="token punctuation">.</span><span class="token function">save</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Saves to MongoDB 🎉</span>

</code></pre>
<h2 id="what-is-the-purpose-of-.populate-in-mongoose">52.  What is the purpose of <code>.populate()</code> in Mongoose?</h2>
<p><code>.populate()</code> is used to <strong>automatically replace referenced document IDs</strong> in one collection with the <strong>actual documents</strong> from another collection.</p>
<p>It mimics a <strong>JOIN</strong> in SQL databases.</p>
<hr>
<h4 id="🧠-example">🧠 Example:</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token comment">// Post model references the User model</span>
<span class="token keyword">const</span> postSchema <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">mongoose<span class="token punctuation">.</span>Schema</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  title<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  content<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  author<span class="token punctuation">:</span> <span class="token punctuation">{</span> type<span class="token punctuation">:</span> mongoose<span class="token punctuation">.</span>Schema<span class="token punctuation">.</span>Types<span class="token punctuation">.</span>ObjectId<span class="token punctuation">,</span> ref<span class="token punctuation">:</span> <span class="token string">'User'</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> Post <span class="token operator">=</span> mongoose<span class="token punctuation">.</span><span class="token function">model</span><span class="token punctuation">(</span><span class="token string">'Post'</span><span class="token punctuation">,</span> postSchema<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="✅-using-.populate">✅ Using <code>.populate()</code></h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> posts <span class="token operator">=</span> <span class="token keyword">await</span> Post<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">populate</span><span class="token punctuation">(</span><span class="token string">'author'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>🔍 This replaces the <code>author</code> ObjectId in each post with the full User document.</p>
<hr>
<h3 id="🧪-output-without-.populate">🧪 Output <strong>without</strong> <code>.populate()</code>:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token punctuation">{</span>
  title<span class="token punctuation">:</span> <span class="token string">"Hello"</span><span class="token punctuation">,</span>
  content<span class="token punctuation">:</span> <span class="token string">"Post body..."</span><span class="token punctuation">,</span>
  author<span class="token punctuation">:</span> <span class="token string">"6543aa9d70b0b23d0e6dabc2"</span> <span class="token comment">// just the ID</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="✅-output-with-.populate">✅ Output <strong>with</strong> <code>.populate()</code>:</h3>
<pre class=" language-js"><code class="prism  language-js"><span class="token punctuation">{</span>
  title<span class="token punctuation">:</span> <span class="token string">"Hello"</span><span class="token punctuation">,</span>
  content<span class="token punctuation">:</span> <span class="token string">"Post body..."</span><span class="token punctuation">,</span>
  author<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    _id<span class="token punctuation">:</span> <span class="token string">"6543aa9d70b0b23d0e6dabc2"</span><span class="token punctuation">,</span>
    name<span class="token punctuation">:</span> <span class="token string">"Rajesh"</span><span class="token punctuation">,</span>
    email<span class="token punctuation">:</span> <span class="token string">"rajesh@example.com"</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h3 id="🔧-use-case">🔧 Use Case:</h3>
<p>Perfect for user-post, comment-user, order-customer relationships where you want the full data without making multiple manual queries.</p>
<h2 id="how-do-you-perform-crud-operations-in-mongodb-using-mongoose">53.  How do you perform CRUD operations in MongoDB using Mongoose?</h2>
<p>Here’s a quick example using a simple <code>User</code> model:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> mongoose <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'mongoose'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> User <span class="token operator">=</span> mongoose<span class="token punctuation">.</span><span class="token function">model</span><span class="token punctuation">(</span><span class="token string">'User'</span><span class="token punctuation">,</span> <span class="token keyword">new</span> <span class="token class-name">mongoose<span class="token punctuation">.</span>Schema</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
  name<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  email<span class="token punctuation">:</span> String<span class="token punctuation">,</span>
  age<span class="token punctuation">:</span> Number
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h4 id="🔸-create-insert">🔸 Create (Insert)</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> user <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">User</span><span class="token punctuation">(</span><span class="token punctuation">{</span> name<span class="token punctuation">:</span> <span class="token string">'Rajesh'</span><span class="token punctuation">,</span> email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span><span class="token punctuation">,</span> age<span class="token punctuation">:</span> <span class="token number">25</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">await</span> user<span class="token punctuation">.</span><span class="token function">save</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h4 id="🔸-read-find">🔸 Read (Find)</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">const</span> users <span class="token operator">=</span> <span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// All users</span>
<span class="token keyword">const</span> singleUser <span class="token operator">=</span> <span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">findOne</span><span class="token punctuation">(</span><span class="token punctuation">{</span> email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h4 id="🔸-update">🔸 Update</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">updateOne</span><span class="token punctuation">(</span><span class="token punctuation">{</span> email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span> <span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> $<span class="token keyword">set</span><span class="token punctuation">:</span> <span class="token punctuation">{</span> age<span class="token punctuation">:</span> <span class="token number">26</span> <span class="token punctuation">}</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>Or using <code>findByIdAndUpdate</code>:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">findByIdAndUpdate</span><span class="token punctuation">(</span><span class="token string">'USER_ID_HERE'</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> age<span class="token punctuation">:</span> <span class="token number">30</span> <span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token punctuation">{</span> <span class="token keyword">new</span><span class="token punctuation">:</span> <span class="token boolean">true</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h4 id="🔸-delete">🔸 Delete</h4>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">deleteOne</span><span class="token punctuation">(</span><span class="token punctuation">{</span> email<span class="token punctuation">:</span> <span class="token string">'rajesh@example.com'</span> <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p>Or:</p>
<pre class=" language-js"><code class="prism  language-js"><span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">findByIdAndDelete</span><span class="token punctuation">(</span><span class="token string">'USER_ID_HERE'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-summary-table-1">✅ Summary Table:</h3>

<table>
<thead>
<tr>
<th>Operation</th>
<th>Method</th>
</tr>
</thead>
<tbody>
<tr>
<td>Create</td>
<td><code>new User().save()</code></td>
</tr>
<tr>
<td>Read</td>
<td><code>User.find()</code>, <code>findOne()</code></td>
</tr>
<tr>
<td>Update</td>
<td><code>updateOne()</code>, <code>findByIdAndUpdate()</code></td>
</tr>
<tr>
<td>Delete</td>
<td><code>deleteOne()</code>, <code>findByIdAndDelete()</code></td>
</tr>
</tbody>
</table><h2 id="how-do-you-connect-a-node.js-application-to-mysql">54.  How do you connect a Node.js application to MySQL?</h2>
<h2 id="what-is-knex.js-and-how-does-it-help-with-sql-databases">55.  What is Knex.js, and how does it help with SQL databases?</h2>
<h2 id="what-is-database-connection-pooling">56.  What is database connection pooling?</h2>
<h2 id="how-do-you-implement-pagination-in-node.js">57.  How do you implement pagination in Node.js?</h2>
<p>Pagination in Node.js is implemented to limit the number of results returned from a database query and divide them into pages. This helps in improving performance and user experience, especially when dealing with large datasets.</p>
<p>Here’s how to implement pagination in Node.js using <strong>Express</strong> and <strong>MongoDB (Mongoose)</strong> as an example:</p>
<hr>
<h3 id="✅-basic-pagination-logic">✅ Basic Pagination Logic:</h3>
<pre class=" language-javascript"><code class="prism  language-javascript"><span class="token comment">// Example: GET /users?page=2&amp;limit=10</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/users'</span><span class="token punctuation">,</span> <span class="token keyword">async</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> page <span class="token operator">=</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>query<span class="token punctuation">.</span>page<span class="token punctuation">)</span> <span class="token operator">||</span> <span class="token number">1</span><span class="token punctuation">;</span> <span class="token comment">// Default to page 1</span>
  <span class="token keyword">const</span> limit <span class="token operator">=</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>query<span class="token punctuation">.</span>limit<span class="token punctuation">)</span> <span class="token operator">||</span> <span class="token number">10</span><span class="token punctuation">;</span> <span class="token comment">// Default to 10 items per page</span>

  <span class="token keyword">const</span> skip <span class="token operator">=</span> <span class="token punctuation">(</span>page <span class="token operator">-</span> <span class="token number">1</span><span class="token punctuation">)</span> <span class="token operator">*</span> limit<span class="token punctuation">;</span>

  <span class="token keyword">try</span> <span class="token punctuation">{</span>
    <span class="token keyword">const</span> users <span class="token operator">=</span> <span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
      <span class="token punctuation">.</span><span class="token function">skip</span><span class="token punctuation">(</span>skip<span class="token punctuation">)</span>
      <span class="token punctuation">.</span><span class="token function">limit</span><span class="token punctuation">(</span>limit<span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">const</span> total <span class="token operator">=</span> <span class="token keyword">await</span> User<span class="token punctuation">.</span><span class="token function">countDocuments</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    res<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">{</span>
      total<span class="token punctuation">,</span>
      page<span class="token punctuation">,</span>
      pages<span class="token punctuation">:</span> Math<span class="token punctuation">.</span><span class="token function">ceil</span><span class="token punctuation">(</span>total <span class="token operator">/</span> limit<span class="token punctuation">)</span><span class="token punctuation">,</span>
      data<span class="token punctuation">:</span> users
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">err</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">500</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">{</span> error<span class="token punctuation">:</span> err<span class="token punctuation">.</span>message <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🔁-key-concepts">🔁 Key Concepts:</h3>
<ul>
<li>
<p><strong><code>limit</code></strong>: Number of results per page.</p>
</li>
<li>
<p><strong><code>skip</code></strong>: Number of results to skip based on the page number.</p>
</li>
<li>
<p><strong><code>countDocuments()</code></strong>: To get total number of documents for pagination metadata.</p>
</li>
</ul>
<hr>
<h3 id="🛠-pagination-with-sql-mysql--postgresql">🛠 Pagination with SQL (MySQL / PostgreSQL):</h3>
<p>If you’re using SQL instead of MongoDB, you’d write something like:</p>
<pre class=" language-sql"><code class="prism  language-sql"><span class="token keyword">SELECT</span> <span class="token operator">*</span> <span class="token keyword">FROM</span> users <span class="token keyword">LIMIT</span> <span class="token number">10</span> <span class="token keyword">OFFSET</span> <span class="token number">20</span><span class="token punctuation">;</span>
<span class="token comment">-- For page 3 with 10 results per page: OFFSET = (3 - 1) * 10 = 20</span>

</code></pre>
<p>And in Node.js:</p>
<pre class=" language-javascript"><code class="prism  language-javascript"><span class="token keyword">const</span> page <span class="token operator">=</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>query<span class="token punctuation">.</span>page<span class="token punctuation">)</span> <span class="token operator">||</span> <span class="token number">1</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> limit <span class="token operator">=</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>query<span class="token punctuation">.</span>limit<span class="token punctuation">)</span> <span class="token operator">||</span> <span class="token number">10</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> offset <span class="token operator">=</span> <span class="token punctuation">(</span>page <span class="token operator">-</span> <span class="token number">1</span><span class="token punctuation">)</span> <span class="token operator">*</span> limit<span class="token punctuation">;</span>

connection<span class="token punctuation">.</span><span class="token function">query</span><span class="token punctuation">(</span><span class="token string">'SELECT * FROM users LIMIT ? OFFSET ?'</span><span class="token punctuation">,</span> <span class="token punctuation">[</span>limit<span class="token punctuation">,</span> offset<span class="token punctuation">]</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>err<span class="token punctuation">,</span> results<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>err<span class="token punctuation">)</span> <span class="token keyword">throw</span> err<span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span>results<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<p>Let me know if you’re using a different DB like PostgreSQL, Firestore, or need cursor-based pagination (for infinite scroll).</p>
<h2 id="what-is-an-orm-name-some-orms-for-node.js.">58.  What is an ORM? Name some ORMs for Node.js.</h2>
<h2 id="what-is-a-rest-api-how-do-you-create-one-using-express.js">59.  What is a REST API? How do you create one using Express.js?</h2>
<p>A <strong>REST API</strong> (Representational State Transfer Application Programming Interface) is a set of rules that allows different systems to communicate over HTTP using standard methods like:</p>
<ul>
<li>
<p><strong>GET</strong> – Retrieve data</p>
</li>
<li>
<p><strong>POST</strong> – Create data</p>
</li>
<li>
<p><strong>PUT/PATCH</strong> – Update data</p>
</li>
<li>
<p><strong>DELETE</strong> – Remove data</p>
</li>
</ul>
<p>A REST API exposes data as <strong>resources</strong> (like <code>users</code>, <code>products</code>, <code>orders</code>, etc.), each accessible through a URL (endpoint). The server responds with data in formats like JSON or XML (mostly JSON today).</p>
<hr>
<h3 id="✅-example-create-a-rest-api-using-express.js">✅ Example: Create a REST API using <strong>Express.js</strong></h3>
<h4 id="setup">1. <strong>Setup</strong></h4>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> init -y
<span class="token function">npm</span> <span class="token function">install</span> express

</code></pre>
<h4 id="basic-rest-api-code">2. <strong>Basic REST API Code</strong></h4>
<pre class=" language-javascript"><code class="prism  language-javascript"><span class="token comment">// server.js</span>
<span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> port <span class="token operator">=</span> <span class="token number">3000</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">use</span><span class="token punctuation">(</span>express<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Middleware to parse JSON</span>

<span class="token keyword">let</span> users <span class="token operator">=</span> <span class="token punctuation">[</span>
  <span class="token punctuation">{</span> id<span class="token punctuation">:</span> <span class="token number">1</span><span class="token punctuation">,</span> name<span class="token punctuation">:</span> <span class="token string">'Alice'</span> <span class="token punctuation">}</span><span class="token punctuation">,</span>
  <span class="token punctuation">{</span> id<span class="token punctuation">:</span> <span class="token number">2</span><span class="token punctuation">,</span> name<span class="token punctuation">:</span> <span class="token string">'Bob'</span> <span class="token punctuation">}</span>
<span class="token punctuation">]</span><span class="token punctuation">;</span>

<span class="token comment">// GET all users</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/users'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span>users<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// GET user by ID</span>
app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/users/:id'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> user <span class="token operator">=</span> users<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span>u <span class="token operator">=&gt;</span> u<span class="token punctuation">.</span>id <span class="token operator">===</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>params<span class="token punctuation">.</span>id<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  user <span class="token operator">?</span> res<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span>user<span class="token punctuation">)</span> <span class="token punctuation">:</span> res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">404</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'User not found'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// POST a new user</span>
app<span class="token punctuation">.</span><span class="token function">post</span><span class="token punctuation">(</span><span class="token string">'/users'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> newUser <span class="token operator">=</span> <span class="token punctuation">{</span>
    id<span class="token punctuation">:</span> users<span class="token punctuation">.</span>length <span class="token operator">+</span> <span class="token number">1</span><span class="token punctuation">,</span>
    name<span class="token punctuation">:</span> req<span class="token punctuation">.</span>body<span class="token punctuation">.</span>name
  <span class="token punctuation">}</span><span class="token punctuation">;</span>
  users<span class="token punctuation">.</span><span class="token function">push</span><span class="token punctuation">(</span>newUser<span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">201</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span>newUser<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// PUT to update a user</span>
app<span class="token punctuation">.</span><span class="token function">put</span><span class="token punctuation">(</span><span class="token string">'/users/:id'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> user <span class="token operator">=</span> users<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span>u <span class="token operator">=&gt;</span> u<span class="token punctuation">.</span>id <span class="token operator">===</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>params<span class="token punctuation">.</span>id<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token keyword">if</span> <span class="token punctuation">(</span>user<span class="token punctuation">)</span> <span class="token punctuation">{</span>
    user<span class="token punctuation">.</span>name <span class="token operator">=</span> req<span class="token punctuation">.</span>body<span class="token punctuation">.</span>name<span class="token punctuation">;</span>
    res<span class="token punctuation">.</span><span class="token function">json</span><span class="token punctuation">(</span>user<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span> <span class="token keyword">else</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">404</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token string">'User not found'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// DELETE a user</span>
app<span class="token punctuation">.</span><span class="token keyword">delete</span><span class="token punctuation">(</span><span class="token string">'/users/:id'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  users <span class="token operator">=</span> users<span class="token punctuation">.</span><span class="token function">filter</span><span class="token punctuation">(</span>u <span class="token operator">=&gt;</span> u<span class="token punctuation">.</span>id <span class="token operator">!==</span> <span class="token function">parseInt</span><span class="token punctuation">(</span>req<span class="token punctuation">.</span>params<span class="token punctuation">.</span>id<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">status</span><span class="token punctuation">(</span><span class="token number">204</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">send</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span>port<span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`Server running at http://localhost:</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>port<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="🛠-key-points">🛠 Key Points:</h3>
<ul>
<li>
<p>Use <strong><code>express.json()</code></strong> to parse incoming JSON.</p>
</li>
<li>
<p>REST endpoints are organized by resource (<code>/users</code>, <code>/posts</code>, etc.)</p>
</li>
<li>
<p>HTTP methods define the type of operation (CRUD).</p>
</li>
<li>
<p>Responses are usually sent in <strong>JSON</strong>.</p>
</li>
</ul>
<hr>
<p>Would you like me to show how to connect this API to a real database like MongoDB or PostgreSQL?</p>
<h2 id="what-is-graphql-and-how-does-it-differ-from-rest">60.  What is GraphQL, and how does it differ from REST?</h2>
<p>Great question! Let’s break it down.</p>
<hr>
<h3 id="🧠-what-is-graphql">🧠 What is <strong>GraphQL</strong>?</h3>
<p><strong>GraphQL</strong> is a <strong>query language</strong> for APIs and a runtime for executing those queries. It was developed by Facebook to make API interactions more <strong>efficient</strong>, <strong>flexible</strong>, and <strong>precise</strong> than traditional REST.</p>
<p>In GraphQL, the <strong>client specifies exactly what data it needs</strong>, and the server responds with just that.</p>
<hr>
<h3 id="🔁-rest-vs-graphql-–-key-differences">🔁 REST vs GraphQL – Key Differences</h3>

<table>
<thead>
<tr>
<th>Feature</th>
<th>REST</th>
<th>GraphQL</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Data Fetching</strong></td>
<td>Fixed endpoints return fixed data</td>
<td>Flexible queries return only requested data</td>
</tr>
<tr>
<td><strong>Over-fetching</strong></td>
<td>Common (you may get extra data)</td>
<td>Avoided (only request what you need)</td>
</tr>
<tr>
<td><strong>Under-fetching</strong></td>
<td>Requires multiple requests</td>
<td>All data can be fetched in one request</td>
</tr>
<tr>
<td><strong>Versioning</strong></td>
<td>Uses <code>/v1</code>, <code>/v2</code> versions</td>
<td>No need for versioning, evolve schema</td>
</tr>
<tr>
<td><strong>Transport</strong></td>
<td>Usually HTTP</td>
<td>Usually HTTP (but flexible)</td>
</tr>
<tr>
<td><strong>Request Type</strong></td>
<td>Multiple endpoints with GET, POST, etc.</td>
<td>Single endpoint with <code>query</code> or <code>mutation</code></td>
</tr>
</tbody>
</table><hr>
<h3 id="📦-example-2">📦 Example:</h3>
<h4 id="rest">REST:</h4>
<pre class=" language-http"><code class="prism  language-http">GET /users/1
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com",
  "posts": [/* all post data */]
}
</code></pre>
<p>You might:</p>
<ul>
<li>Get too much data (<code>posts</code> when you only wanted <code>name</code>)</li>
<li>Need multiple requests (e.g., <code>/users/1</code>, then <code>/users/1/posts</code>)</li>
</ul>
<h4 id="graphql">GraphQL:</h4>
<pre class=" language-graphql"><code class="prism  language-graphql"><span class="token keyword">query</span> <span class="token punctuation">{</span>
  user<span class="token punctuation">(</span><span class="token attr-name">id</span><span class="token punctuation">:</span> <span class="token number">1</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    name
    email
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p>You get <strong>exactly</strong> what you ask for:</p>
<pre class=" language-json"><code class="prism  language-json"><span class="token punctuation">{</span>
  <span class="token string">"data"</span><span class="token punctuation">:</span> <span class="token punctuation">{</span>
    <span class="token string">"user"</span><span class="token punctuation">:</span> <span class="token punctuation">{</span>
      <span class="token string">"name"</span><span class="token punctuation">:</span> <span class="token string">"Alice"</span><span class="token punctuation">,</span>
      <span class="token string">"email"</span><span class="token punctuation">:</span> <span class="token string">"alice@example.com"</span>
    <span class="token punctuation">}</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h3 id="💡-summary-1">💡 Summary</h3>

<table>
<thead>
<tr>
<th>REST</th>
<th>GraphQL</th>
</tr>
</thead>
<tbody>
<tr>
<td>Multiple endpoints</td>
<td>Single endpoint</td>
</tr>
<tr>
<td>Fixed responses</td>
<td>Dynamic responses</td>
</tr>
<tr>
<td>May over-fetch or under-fetch</td>
<td>Fetches exactly what is needed</td>
</tr>
<tr>
<td>Separate requests for related data</td>
<td>Nested queries for related data</td>
</tr>
</tbody>
</table><h2 id="how-do-you-set-up-a-graphql-api-in-node.js">61.  How do you set up a GraphQL API in Node.js?</h2>
<p>Setting up a <strong>GraphQL API in Node.js</strong> is simple using the <strong>Apollo Server</strong> and <strong>Express</strong>. Here’s a quick step-by-step guide to get you up and running.</p>
<hr>
<h3 id="✅-1.-install-dependencies">✅ 1. <strong>Install Dependencies</strong></h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token function">npm</span> init -y
<span class="token function">npm</span> <span class="token function">install</span> express graphql apollo-server-express

</code></pre>
<hr>
<h3 id="✅-2.-create-basic-server-index.js">✅ 2. <strong>Create Basic Server (index.js)</strong></h3>
<pre class=" language-javascript"><code class="prism  language-javascript"><span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> <span class="token punctuation">{</span> ApolloServer<span class="token punctuation">,</span> gql <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'apollo-server-express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// 1️⃣ Define GraphQL Schema</span>
<span class="token keyword">const</span> typeDefs <span class="token operator">=</span> gql<span class="token template-string"><span class="token string">`
  type User {
    id: ID!
    name: String!
    email: String!
  }

  type Query {
    users: [User]
    user(id: ID!): User
  }

  type Mutation {
    addUser(name: String!, email: String!): User
  }
`</span></span><span class="token punctuation">;</span>

<span class="token comment">// 2️⃣ Sample Data</span>
<span class="token keyword">let</span> users <span class="token operator">=</span> <span class="token punctuation">[</span>
  <span class="token punctuation">{</span> id<span class="token punctuation">:</span> <span class="token string">"1"</span><span class="token punctuation">,</span> name<span class="token punctuation">:</span> <span class="token string">"Alice"</span><span class="token punctuation">,</span> email<span class="token punctuation">:</span> <span class="token string">"alice@example.com"</span> <span class="token punctuation">}</span><span class="token punctuation">,</span>
  <span class="token punctuation">{</span> id<span class="token punctuation">:</span> <span class="token string">"2"</span><span class="token punctuation">,</span> name<span class="token punctuation">:</span> <span class="token string">"Bob"</span><span class="token punctuation">,</span> email<span class="token punctuation">:</span> <span class="token string">"bob@example.com"</span> <span class="token punctuation">}</span>
<span class="token punctuation">]</span><span class="token punctuation">;</span>

<span class="token comment">// 3️⃣ Define Resolvers</span>
<span class="token keyword">const</span> resolvers <span class="token operator">=</span> <span class="token punctuation">{</span>
  Query<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    users<span class="token punctuation">:</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> users<span class="token punctuation">,</span>
    user<span class="token punctuation">:</span> <span class="token punctuation">(</span>_<span class="token punctuation">,</span> <span class="token punctuation">{</span> id <span class="token punctuation">}</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> users<span class="token punctuation">.</span><span class="token function">find</span><span class="token punctuation">(</span>user <span class="token operator">=&gt;</span> user<span class="token punctuation">.</span>id <span class="token operator">===</span> id<span class="token punctuation">)</span><span class="token punctuation">,</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
  Mutation<span class="token punctuation">:</span> <span class="token punctuation">{</span>
    addUser<span class="token punctuation">:</span> <span class="token punctuation">(</span>_<span class="token punctuation">,</span> <span class="token punctuation">{</span> name<span class="token punctuation">,</span> email <span class="token punctuation">}</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
      <span class="token keyword">const</span> newUser <span class="token operator">=</span> <span class="token punctuation">{</span>
        id<span class="token punctuation">:</span> <span class="token function">String</span><span class="token punctuation">(</span>users<span class="token punctuation">.</span>length <span class="token operator">+</span> <span class="token number">1</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        name<span class="token punctuation">,</span>
        email
      <span class="token punctuation">}</span><span class="token punctuation">;</span>
      users<span class="token punctuation">.</span><span class="token function">push</span><span class="token punctuation">(</span>newUser<span class="token punctuation">)</span><span class="token punctuation">;</span>
      <span class="token keyword">return</span> newUser<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token comment">// 4️⃣ Create Apollo Server</span>
<span class="token keyword">async</span> <span class="token keyword">function</span> <span class="token function">startServer</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
  <span class="token keyword">const</span> server <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">ApolloServer</span><span class="token punctuation">(</span><span class="token punctuation">{</span> typeDefs<span class="token punctuation">,</span> resolvers <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token keyword">await</span> server<span class="token punctuation">.</span><span class="token function">start</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  server<span class="token punctuation">.</span><span class="token function">applyMiddleware</span><span class="token punctuation">(</span><span class="token punctuation">{</span> app <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">4000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`🚀 Server ready at http://localhost:4000</span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span>server<span class="token punctuation">.</span>graphqlPath<span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token function">startServer</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h3 id="✅-3.-test-it-out">✅ 3. <strong>Test It Out</strong></h3>
<p>Visit:<br>
<strong><a href="http://localhost:4000/graphql">http://localhost:4000/graphql</a></strong></p>
<p>Use the built-in GraphQL Playground to run queries:</p>
<pre class=" language-graphql"><code class="prism  language-graphql"><span class="token comment"># Get all users</span>
<span class="token keyword">query</span> <span class="token punctuation">{</span>
  users <span class="token punctuation">{</span>
    id
    name
    email
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment"># Add a new user</span>
<span class="token keyword">mutation</span> <span class="token punctuation">{</span>
  addUser<span class="token punctuation">(</span><span class="token attr-name">name</span><span class="token punctuation">:</span> <span class="token string">"Charlie"</span><span class="token punctuation">,</span> <span class="token attr-name">email</span><span class="token punctuation">:</span> <span class="token string">"charlie@example.com"</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    id
    name
  <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

</code></pre>
<hr>
<h3 id="🧠-summary">🧠 Summary:</h3>
<p>Step</p>
<p>Task</p>
<p>1️⃣</p>
<p>Install Express + Apollo Server</p>
<p>2️⃣</p>
<p>Define <code>typeDefs</code> (schema)</p>
<p>3️⃣</p>
<p>Add <code>resolvers</code> (handlers)</p>
<p>4️⃣</p>
<p>Run server + test on <code>/graphql</code></p>
<hr>
<p>Want to connect it to a real database like MongoDB or PostgreSQL next?</p>
<h2 id="what-is-the-difference-between-put-and-patch-in-rest-apis">62.  What is the difference between <code>PUT</code> and <code>PATCH</code> in REST APIs?</h2>
<ol start="63">
<li>What is rate limiting, and how do you implement it in Node.js?</li>
</ol>
<h2 id="what-are-worker-threads-in-node.js">64.  What are worker threads in Node.js?</h2>
<ol start="65">
<li>How does child process work in Node.js?</li>
<li>What is clustering in Node.js, and how does it improve performance?</li>
<li>What is PM2, and how does it help manage Node.js applications?</li>
<li>How do you implement logging in a Node.js application?</li>
<li>What is Winston, and how is it used for logging in Node.js?</li>
</ol>
<h2 id="how-do-you-handle-environment-variables-in-node.js">70.  How do you handle environment variables in Node.js?</h2>
<h2 id="what-is-dotenv-and-how-is-it-used-in-node.js-applications">71.  What is dotenv, and how is it used in Node.js applications?</h2>
<h2 id="how-do-you-deploy-a-node.js-application">72.  How do you deploy a Node.js application?</h2>
<ol start="73">
<li>What is the difference between PM2 and Docker?</li>
</ol>
<h2 id="how-do-you-use-docker-with-a-node.js-application">74.  How do you use Docker with a Node.js application?</h2>
<h2 id="what-is-a-microservices-architecture-and-how-is-it-implemented-in-node.js">75.  What is a microservices architecture, and how is it implemented in Node.js?</h2>
<h2 id="what-is-event-driven-programming-in-node.js">76.  What is event-driven programming in Node.js?</h2>
<h2 id="how-does-node.js-handle-concurrency">77.  How does Node.js handle concurrency?</h2>
<h2 id="explain-the-role-of-libuv-in-node.js.">78.  Explain the role of libuv in Node.js.</h2>
<h2 id="what-is-the-difference-between-process-based-and-thread-based-multitasking">79.  What is the difference between process-based and thread-based multitasking?</h2>
<h2 id="how-does-garbage-collection-work-in-node.js">80.  How does garbage collection work in Node.js?</h2>
<ol start="81">
<li>How do you prevent memory leaks in a Node.js application?</li>
</ol>
<h2 id="how-do-you-debug-a-node.js-application">82.  How do you debug a Node.js application?</h2>
<ol start="83">
<li>What are the different debugging tools available for Node.js?</li>
<li>What is the difference between <code>console.log()</code> and a logging framework?</li>
</ol>
<h2 id="how-does-error-handling-work-in-express.js-middleware">85.  How does error handling work in Express.js middleware?</h2>
<h2 id="how-do-you-secure-a-node.js-application">86.  How do you secure a Node.js application?</h2>
<ol start="87">
<li>What is the difference between CSRF and XSS?</li>
<li>How do you prevent SQL injection in Node.js?</li>
<li>How do you prevent NoSQL injection attacks?</li>
</ol>
<h2 id="how-do-you-handle-session-management-in-node.js">90.  How do you handle session management in Node.js?</h2>
<h2 id="what-are-http-cookies-how-do-you-manage-them-in-node.js">91.  What are HTTP cookies? How do you manage them in Node.js?</h2>
<ol start="92">
<li>What is the Same-Origin Policy (SOP)?</li>
<li>How do you use Redis in a Node.js application?</li>
<li>What are message queues, and how do you use RabbitMQ with Node.js?</li>
</ol>
<h2 id="how-do-you-handle-background-jobs-in-node.js">95.  How do you handle background jobs in Node.js?</h2>
<h2 id="how-do-you-implement-caching-in-node.js">96.  How do you implement caching in Node.js?</h2>
<h2 id="what-is-the-difference-between-client-side-and-server-side-rendering">97.  What is the difference between client-side and server-side rendering?</h2>
<h2 id="what-is-server-sent-events-sse-in-node.js">98.  What is Server-Sent Events (SSE) in Node.js?</h2>
<p><strong>Server-Sent Events (SSE)</strong> is a standard allowing a server to <strong>push real-time updates to the client (usually a web browser) over HTTP</strong>. It’s a one-way communication from server to client, unlike WebSockets which are bi-directional.</p>
<h3 id="🔧-how-it-works-in-node.js">🔧 How it works in Node.js:</h3>
<ol>
<li>
<p>The client makes an HTTP request to a specific endpoint.</p>
</li>
<li>
<p>The server responds with a stream of events (<code>Content-Type: text/event-stream</code>).</p>
</li>
<li>
<p>The connection remains open, and the server can continuously send messages.</p>
</li>
</ol>
<h3 id="🧠-key-features">🧠 Key Features:</h3>
<ul>
<li>
<p>One-way communication (server ➝ client)</p>
</li>
<li>
<p>Automatically reconnects if the connection drops</p>
</li>
<li>
<p>Lightweight compared to WebSockets</p>
</li>
<li>
<p>Built-in support in most modern browsers via <code>EventSource</code> API</p>
</li>
</ul>
<hr>
<h3 id="📦-basic-example-in-node.js">📦 Basic Example in Node.js</h3>
<pre class=" language-javascript"><code class="prism  language-javascript"><span class="token comment">// server.js</span>
<span class="token keyword">const</span> express <span class="token operator">=</span> <span class="token function">require</span><span class="token punctuation">(</span><span class="token string">'express'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">const</span> app <span class="token operator">=</span> <span class="token function">express</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token keyword">get</span><span class="token punctuation">(</span><span class="token string">'/events'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span>req<span class="token punctuation">,</span> res<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
  res<span class="token punctuation">.</span><span class="token function">setHeader</span><span class="token punctuation">(</span><span class="token string">'Content-Type'</span><span class="token punctuation">,</span> <span class="token string">'text/event-stream'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">setHeader</span><span class="token punctuation">(</span><span class="token string">'Cache-Control'</span><span class="token punctuation">,</span> <span class="token string">'no-cache'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  res<span class="token punctuation">.</span><span class="token function">setHeader</span><span class="token punctuation">(</span><span class="token string">'Connection'</span><span class="token punctuation">,</span> <span class="token string">'keep-alive'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Send an event every 5 seconds</span>
  <span class="token keyword">const</span> interval <span class="token operator">=</span> <span class="token function">setInterval</span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    res<span class="token punctuation">.</span><span class="token function">write</span><span class="token punctuation">(</span><span class="token template-string"><span class="token string">`data: </span><span class="token interpolation"><span class="token interpolation-punctuation punctuation">${</span><span class="token keyword">new</span> <span class="token class-name">Date</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">toLocaleTimeString</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token interpolation-punctuation punctuation">}</span></span><span class="token string">\n\n`</span></span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span> <span class="token number">5000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

  <span class="token comment">// Clean up if client disconnects</span>
  req<span class="token punctuation">.</span><span class="token function">on</span><span class="token punctuation">(</span><span class="token string">'close'</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    <span class="token function">clearInterval</span><span class="token punctuation">(</span>interval<span class="token punctuation">)</span><span class="token punctuation">;</span>
    res<span class="token punctuation">.</span><span class="token function">end</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

app<span class="token punctuation">.</span><span class="token function">listen</span><span class="token punctuation">(</span><span class="token number">3000</span><span class="token punctuation">,</span> <span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'SSE server running on http://localhost:3000'</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

</code></pre>
<h3 id="🧑‍💻-client-side-htmljs">🧑‍💻 Client-side (HTML/JS):</h3>
<pre class=" language-html"><code class="prism  language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>script</span><span class="token punctuation">&gt;</span></span><span class="token script language-javascript">
  <span class="token keyword">const</span> eventSource <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">EventSource</span><span class="token punctuation">(</span><span class="token string">'/events'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
  eventSource<span class="token punctuation">.</span><span class="token function-variable function">onmessage</span> <span class="token operator">=</span> <span class="token keyword">function</span> <span class="token punctuation">(</span>event<span class="token punctuation">)</span> <span class="token punctuation">{</span>
    console<span class="token punctuation">.</span><span class="token function">log</span><span class="token punctuation">(</span><span class="token string">'New message:'</span><span class="token punctuation">,</span> event<span class="token punctuation">.</span>data<span class="token punctuation">)</span><span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">;</span>
</span><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>script</span><span class="token punctuation">&gt;</span></span>

</code></pre>
<hr>
<h3 id="✅-when-to-use-sse">✅ When to Use SSE:</h3>
<ul>
<li>
<p>Real-time notifications (chat, stock prices, etc.)</p>
</li>
<li>
<p>Live feeds or dashboards</p>
</li>
<li>
<p>Monitoring/log streaming</p>
</li>
</ul>
<h2 id="what-is-grpc-and-how-is-it-used-in-node.js">99.  What is gRPC, and how is it used in Node.js?</h2>
<ol start="100">
<li>How do you optimize the performance of a Node.js application?</li>
<li>What is a reverse proxy? How does Nginx help with Node.js applications?</li>
</ol>
<h2 id="how-does-node.js-handle-multi-threading-with-worker-threads">102.  How does Node.js handle multi-threading with worker threads?</h2>
<h2 id="what-is-the-child_process-module-in-node.js">103.  What is the <code>child_process</code> module in Node.js?</h2>
<h2 id="what-is-the-purpose-of-cluster-in-node.js">104.  What is the purpose of <code>cluster</code> in Node.js?</h2>
<h2 id="how-do-you-implement-load-balancing-in-a-node.js-application">105.  How do you implement load balancing in a Node.js application?</h2>
<h2 id="how-do-you-use-kubernetes-to-manage-a-node.js-application">106.  How do you use Kubernetes to manage a Node.js application?</h2>
<h2 id="how-do-you-test-a-node.js-application">107.  How do you test a Node.js application?</h2>
<h2 id="what-is-jest-and-how-is-it-used-for-testing-node.js">108.  What is Jest, and how is it used for testing Node.js?</h2>
<ol start="109">
<li>What is Mocha, and how does it compare to Jest?</li>
<li>What is Cypress, and how is it used in Node.js testing?</li>
<li>What is the purpose of Supertest in Node.js?</li>
<li>How do you write unit tests for a Node.js API?</li>
<li>How do you mock a database in a Node.js test?</li>
</ol>
<h2 id="what-is-continuous-integration-ci-and-how-does-it-apply-to-node.js">114.  What is Continuous Integration (CI), and how does it apply to Node.js?</h2>
<h2 id="how-do-you-monitor-the-performance-of-a-node.js-application">115.  How do you monitor the performance of a Node.js application?</h2>

