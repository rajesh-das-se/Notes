---


---

<h1 id="🌟-what-is-oop">🌟 <strong>What is OOP?</strong></h1>
<p>OOP stands for <strong>Object-Oriented Programming</strong>. It’s a programming <strong>paradigm</strong> (way of designing programs) that organizes/design software around <strong>objects</strong> rather than actions.</p>
<p>An <strong>object</strong> is a real-world entity having <strong>data (attributes)</strong> and <strong>functions (methods)</strong>.</p>
<hr>
<h2 id="✅-4-main-pillars-of-oop">✅ <strong>4 Main Pillars of OOP</strong>:</h2>

<table>
<thead>
<tr>
<th>Pillar</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td>1️⃣ Encapsulation</td>
<td>Binding data and functions into a single unit (class)</td>
</tr>
<tr>
<td>2️⃣ Abstraction</td>
<td>Hiding complex details and showing only necessary info</td>
</tr>
<tr>
<td>3️⃣ Inheritance</td>
<td>Acquiring properties and behaviors from another class</td>
</tr>
<tr>
<td>4️⃣ Polymorphism</td>
<td>Same function behaving differently in different contexts</td>
</tr>
</tbody>
</table><hr>
<h2 id="⚙️-basic-example-in-c">⚙️ <strong>Basic Example in C++</strong></h2>
<h3 id="️⃣-encapsulation">1️⃣ <strong>Encapsulation</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Employee</span> <span class="token punctuation">{</span>
<span class="token keyword">private</span><span class="token operator">:</span>
    <span class="token keyword">int</span> salary<span class="token punctuation">;</span> <span class="token comment">// private data</span>

<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">setSalary</span><span class="token punctuation">(</span><span class="token keyword">int</span> s<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        salary <span class="token operator">=</span> s<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    <span class="token keyword">int</span> <span class="token function">getSalary</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token keyword">return</span> salary<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Employee e1<span class="token punctuation">;</span>
    e1<span class="token punctuation">.</span><span class="token function">setSalary</span><span class="token punctuation">(</span><span class="token number">50000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Salary: "</span> <span class="token operator">&lt;&lt;</span> e1<span class="token punctuation">.</span><span class="token function">getSalary</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>👉 Encapsulation:</strong> <code>salary</code> is private, accessed via public methods only.</p>
<hr>
<h3 id="️⃣-abstraction">2️⃣ <strong>Abstraction</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Car</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">startCar</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Car Started."</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Car c<span class="token punctuation">;</span>
    c<span class="token punctuation">.</span><span class="token function">startCar</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Abstracts how engine starts internally</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>👉 Abstraction:</strong> User sees <code>startCar()</code> but doesn’t know internal engine logic.</p>
<hr>
<h3 id="️⃣-inheritance">3️⃣ <strong>Inheritance</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Animal</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Animal makes a sound"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Dog</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">bark</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Dog barks"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Dog d<span class="token punctuation">;</span>
    d<span class="token punctuation">.</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Inherited from Animal</span>
    d<span class="token punctuation">.</span><span class="token function">bark</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>👉 Inheritance:</strong> <code>Dog</code> inherits the <code>sound()</code> function from <code>Animal</code>.</p>
<hr>
<h3 id="️⃣-polymorphism-method-overriding">4️⃣ <strong>Polymorphism (Method Overriding)</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Animal</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Animal sound"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Dog</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> override <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Dog barks"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Animal<span class="token operator">*</span> a<span class="token punctuation">;</span>
    Dog d<span class="token punctuation">;</span>
    a <span class="token operator">=</span> <span class="token operator">&amp;</span>d<span class="token punctuation">;</span>
    a<span class="token operator">-</span><span class="token operator">&gt;</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Output: Dog barks (Runtime Polymorphism)</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>👉 Polymorphism:</strong> Same <code>sound()</code> function, behaves differently for <code>Dog</code>.</p>
<hr>
<h2 id="📌-summary-table">📌 <strong>Summary Table</strong></h2>

<table>
<thead>
<tr>
<th>Concept</th>
<th>C++ Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>Encapsulation</td>
<td>Private variables, public getter/setter methods</td>
</tr>
<tr>
<td>Abstraction</td>
<td>Showing necessary details only (e.g., <code>startCar()</code>)</td>
</tr>
<tr>
<td>Inheritance</td>
<td><code>class Dog : public Animal {}</code></td>
</tr>
<tr>
<td>Polymorphism</td>
<td>Function overriding + virtual functions</td>
</tr>
</tbody>
</table><hr>
<h1 id="✅-1️⃣-what-is-a-class">✅ <strong>1️⃣ What is a Class?</strong></h1>
<p>A <strong>class</strong> is a <strong>user-defined data type</strong> in C++ that represents a <strong>blueprint</strong> or <strong>template</strong> for creating <strong>objects</strong>.</p>
<ul>
<li><strong>Contains</strong>: <strong>data members (variables)</strong> + <strong>member functions (methods)</strong></li>
<li><strong>Purpose</strong>: To model <strong>real-world entities</strong> in code.</li>
</ul>
<h3 id="example">Example:</h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Car</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    string brand<span class="token punctuation">;</span>
    <span class="token keyword">int</span> year<span class="token punctuation">;</span>

    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> brand <span class="token operator">&lt;&lt;</span> <span class="token string">" - "</span> <span class="token operator">&lt;&lt;</span> year <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h1 id="✅-2️⃣-what-is-an-object">✅ <strong>2️⃣ What is an Object?</strong></h1>
<p>An <strong>object</strong> is an <strong>instance</strong> of a <strong>class</strong>.</p>
<ul>
<li>When a class is <strong>defined</strong>, no memory is allocated.</li>
<li>When an <strong>object</strong> is <strong>created</strong>, <strong>memory is allocated</strong>.</li>
</ul>
<h3 id="example-1">Example:</h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Car car1<span class="token punctuation">;</span>               <span class="token comment">// Object creation</span>
    car1<span class="token punctuation">.</span>brand <span class="token operator">=</span> <span class="token string">"Toyota"</span><span class="token punctuation">;</span>  <span class="token comment">// Accessing data members</span>
    car1<span class="token punctuation">.</span>year <span class="token operator">=</span> <span class="token number">2020</span><span class="token punctuation">;</span>
    
    car1<span class="token punctuation">.</span><span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>         <span class="token comment">// Calling member function</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="📌-3️⃣-difference-between-class-and-object">📌 <strong>3️⃣ Difference between Class and Object</strong></h2>

<table>
<thead>
<tr>
<th><strong>Aspect</strong></th>
<th><strong>Class</strong></th>
<th><strong>Object</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Definition</td>
<td>Blueprint/template</td>
<td>Instance of a class</td>
</tr>
<tr>
<td>Memory</td>
<td>No memory allocated</td>
<td>Takes memory space</td>
</tr>
<tr>
<td>Purpose</td>
<td>Define structure and behavior</td>
<td>To work with data and operations</td>
</tr>
<tr>
<td>Example</td>
<td><code>class Car { ... };</code></td>
<td><code>Car car1;</code></td>
</tr>
</tbody>
</table><hr>
<h2 id="✅-4️⃣-difference-between-class-and-struct-in-c">✅ <strong>4️⃣ Difference between <code>class</code> and <code>struct</code> in C++</strong></h2>

<table>
<thead>
<tr>
<th>Feature</th>
<th><strong>class</strong></th>
<th><strong>struct</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Default Access</td>
<td>Members of the class are private by default</td>
<td>Members of the structure are public by default.</td>
</tr>
<tr>
<td>Inheritance</td>
<td>When deriving a class from another class, default access specifiers are private</td>
<td>When deriving a struct from another struct, default access specifiers are public</td>
</tr>
<tr>
<td>Compatibility</td>
<td>More commonly used in <strong>OOP</strong></td>
<td>Preferred in <strong>C-like data structures</strong></td>
</tr>
<tr>
<td>Example</td>
<td><code>class Car { ... };</code></td>
<td><code>struct Car { ... };</code></td>
</tr>
</tbody>
</table><h3 id="example-2">Example:</h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">struct</span> Point <span class="token punctuation">{</span>
    <span class="token keyword">int</span> x<span class="token punctuation">,</span> y<span class="token punctuation">;</span>           <span class="token comment">// public by default</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">PointClass</span> <span class="token punctuation">{</span>
    <span class="token keyword">int</span> x<span class="token punctuation">,</span> y<span class="token punctuation">;</span>           <span class="token comment">// private by default</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h2 id="🎯-summary">🎯 <strong>Summary:</strong></h2>
<ul>
<li><strong>Class</strong> → Blueprint → Defines <strong>what</strong> and <strong>how</strong></li>
<li><strong>Object</strong> → Instance → Uses <strong>what</strong> is defined</li>
<li><strong>struct vs class</strong> → Only difference is <strong>default access modifier</strong> in C++</li>
</ul>
<hr>
<h1 id="✅-what-is-a-constructor">✅ <strong>What is a Constructor?</strong></h1>
<p>A <strong>constructor</strong> is a <strong>special member function</strong> of a class that is <strong>invoked automatically</strong> at the time of object creation. It is used to initialize the data members of new objects.</p>
<ul>
<li>Constructors have the same name as class or structure.</li>
<li>Constructors don’t have a return type. (Not even void)</li>
<li>Constructors are only called once, at object creation.</li>
</ul>
<h2 id="🏷-syntax-of-constructor">🏷 <strong>Syntax of Constructor</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">ClassName</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">ClassName</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token comment">// constructor body</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h2 id="✅-types-of-constructors-in-c">✅ <strong>Types of Constructors in C++</strong></h2>

<table>
<thead>
<tr>
<th>Type</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td>1️⃣ <strong>Default Constructor</strong></td>
<td>Takes <strong>no arguments</strong>. Initializes with default values.</td>
</tr>
<tr>
<td>2️⃣ <strong>Parameterized Constructor</strong></td>
<td>Takes <strong>parameters</strong> to initialize data with specific values.</td>
</tr>
<tr>
<td>3️⃣ <strong>Copy Constructor</strong></td>
<td>Creates a <strong>new object</strong> as a <strong>copy of an existing object</strong>.</td>
</tr>
</tbody>
</table><hr>
<h3 id="️⃣-defaultnon-parameterized-constructor">1️⃣ <strong>Default/Non-Parameterized Constructor</strong></h3>
<p>A constructor which does not have any parameters is known as a non-parameterized constructor(or default constructor). It is invoked at the time of creating an object. If we don’t create one then it is created by default by C++.</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Person</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Person</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Default Constructor Called"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Person p1<span class="token punctuation">;</span>  <span class="token comment">// Automatically calls constructor</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h3 id="️⃣-parameterized-constructor">2️⃣ <strong>Parameterized Constructor</strong></h3>
<p>A Constructor which has parameters is called a parameterized constructor.</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Person</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    string name<span class="token punctuation">;</span>
    <span class="token keyword">int</span> age<span class="token punctuation">;</span>

    <span class="token comment">// Parameterized Constructor</span>
    <span class="token function">Person</span><span class="token punctuation">(</span>string n<span class="token punctuation">,</span> <span class="token keyword">int</span> a<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        name <span class="token operator">=</span> n<span class="token punctuation">;</span>
        age <span class="token operator">=</span> a<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> name <span class="token operator">&lt;&lt;</span> <span class="token string">" - "</span> <span class="token operator">&lt;&lt;</span> age <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Person <span class="token function">p1</span><span class="token punctuation">(</span><span class="token string">"Alice"</span><span class="token punctuation">,</span> <span class="token number">25</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    p1<span class="token punctuation">.</span><span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h3 id="️⃣-copy-constructor">3️⃣ <strong>Copy Constructor</strong></h3>
<p>A Copy constructor is an overloaded constructor used to declare and initialize an object from another object of same type. There is only a user-defined copy constructor in Java(C++ has a default one too). A copy constructor is a member function that initializes an object using another object of the same class.</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Person</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    string name<span class="token punctuation">;</span>

    <span class="token function">Person</span><span class="token punctuation">(</span>string n<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        name <span class="token operator">=</span> n<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token comment">// Copy Constructor</span>
    <span class="token function">Person</span><span class="token punctuation">(</span><span class="token keyword">const</span> Person <span class="token operator">&amp;</span>p<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        name <span class="token operator">=</span> p<span class="token punctuation">.</span>name<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> name <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Person <span class="token function">p1</span><span class="token punctuation">(</span><span class="token string">"John"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Person p2 <span class="token operator">=</span> p1<span class="token punctuation">;</span>  <span class="token comment">// Copy constructor called</span>
    p2<span class="token punctuation">.</span><span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="✅-constructor-overloading">✅ <strong>Constructor Overloading</strong></h2>
<p>You can have <strong>multiple constructors</strong> in a class with <strong>different parameters</strong> (overloading):</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">Example</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Example</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span> cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Default"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token function">Example</span><span class="token punctuation">(</span><span class="token keyword">int</span> x<span class="token punctuation">)</span> <span class="token punctuation">{</span> cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Parameterized: "</span> <span class="token operator">&lt;&lt;</span> x <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h2 id="✅-what-is-a-destructor">✅ <strong>What is a Destructor?</strong></h2>
<p>A <strong>Destructor</strong> is a <strong>special member function</strong> of a class <strong>which is automatically called</strong> <strong>when an object is destroyed/goes out of the scope</strong>.</p>
<p><strong>Purpose:</strong></p>
<ul>
<li><strong>Free resources</strong> (memory, files, network connections, etc.) allocated to the object.</li>
<li><strong>Cleanup work</strong> before the object goes out of scope or program terminates.</li>
</ul>
<hr>
<h2 id="🏷-syntax-of-destructor">🏷 <strong>Syntax of Destructor</strong></h2>
<p>A destructor has the same name as the constructor (which is the same as the class name) but is preceded by a tilde</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token operator">~</span><span class="token function">ClassName</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token comment">// Destructor body</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>➡️ Note:</strong></p>
<ul>
<li><strong>No return type</strong></li>
<li><strong>No parameters</strong></li>
<li><strong>Cannot be overloaded</strong> (only one destructor per class)</li>
</ul>
<hr>
<h2 id="✅-when-is-destructor-called">✅ <strong>When is Destructor called?</strong></h2>
<ul>
<li><strong>When an object goes out of scope</strong> (like at the end of a function)</li>
<li><strong>When <code>delete</code> is used</strong> for objects created dynamically with <code>new</code></li>
</ul>
<hr>
<h2 id="⚙️-example-of-destructor">⚙️ <strong>Example of Destructor</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Demo</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Demo</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Constructor Called"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token operator">~</span><span class="token function">Demo</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Destructor Called"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Demo obj<span class="token punctuation">;</span>  <span class="token comment">// Constructor called here</span>
    cout <span class="token operator">&lt;&lt;</span> <span class="token string">"In main function"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
<span class="token punctuation">}</span>  <span class="token comment">// Destructor automatically called when `obj` goes out of scope</span>
</code></pre>
<p><strong>Output:</strong></p>
<pre><code>Constructor Called
In main function
Destructor Called
</code></pre>
<hr>
<h2 id="✅-destructor-with-dynamic-memory-important-use-case">✅ <strong>Destructor with Dynamic Memory (Important Use Case)</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Test</span> <span class="token punctuation">{</span>
    <span class="token keyword">int</span><span class="token operator">*</span> arr<span class="token punctuation">;</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Test</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        arr <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token keyword">int</span><span class="token punctuation">[</span><span class="token number">5</span><span class="token punctuation">]</span><span class="token punctuation">;</span>  <span class="token comment">// dynamically allocated array</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Memory Allocated"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token operator">~</span><span class="token function">Test</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token keyword">delete</span><span class="token punctuation">[</span><span class="token punctuation">]</span> arr<span class="token punctuation">;</span>      <span class="token comment">// Free allocated memory</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Memory Deallocated"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Test t1<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Output:</strong></p>
<pre><code>Memory Allocated
Memory Deallocated
</code></pre>
<p><strong>👉 Why important?</strong><br>
Without the destructor, the dynamically allocated memory would <strong>cause memory leaks</strong>.</p>
<hr>
<h2 id="✅-destructor-for-dynamically-created-object-using-new-keyword">✅ <strong>Destructor for Dynamically Created Object (using <code>new</code> keyword)</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Demo<span class="token operator">*</span> ptr <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token function">Demo</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Constructor called</span>
    <span class="token keyword">delete</span> ptr<span class="token punctuation">;</span>             <span class="token comment">// Destructor must be called manually for dynamic memory</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="✅-why-destructor-overloading-is-not-allowed">✅ <strong>Why Destructor Overloading is Not Allowed?</strong></h2>
<p>No destructor overloading is not possible. Destructors take no arguments, so there’s only one way to destroy an object. That’s the reason destructor overloading is not possible.</p>
<h1 id="✅-polymorphism-in-c">✅ <strong>Polymorphism in C++</strong></h1>
<h3 id="🔸-what-is-polymorphism-in-c">🔸 <strong>What is Polymorphism in C++?</strong></h3>
<p>Polymorphism in C++ means <strong>the same entity (function, operator, or object) behaves differently in different scenarios</strong>.</p>
<blockquote>
<p><strong>Polymorphism = Many Forms</strong></p>
</blockquote>
<p>It allows you to <strong>define one interface and have multiple implementations</strong>.<br>
This typically occurs <strong>when multiple classes are related through inheritance</strong>.</p>
<h3 id="example-real-world-analogy"><strong>Example (Real-World Analogy):</strong></h3>
<p>Imagine you have a <strong>base class called <code>Car</code></strong> that has a function called <code>carBrand()</code>.<br>
Derived classes could be <strong>Mercedes, BMW, Audi</strong>, etc., and they provide their <strong>own implementation</strong> of the same function.</p>
<hr>
<h3 id="example-in-c"><strong>Example in C++:</strong></h3>
<p>The <code>"+"</code> operator in C++ can perform <strong>two specific functions</strong> depending on <strong>context</strong>:</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">int</span> a <span class="token operator">=</span> <span class="token number">6</span><span class="token punctuation">,</span> b <span class="token operator">=</span> <span class="token number">6</span><span class="token punctuation">;</span>
<span class="token keyword">int</span> sum <span class="token operator">=</span> a <span class="token operator">+</span> b<span class="token punctuation">;</span>        <span class="token comment">// Performs Addition -&gt; sum = 12</span>

string firstName <span class="token operator">=</span> <span class="token string">"Great "</span><span class="token punctuation">;</span>
string lastName <span class="token operator">=</span> <span class="token string">"Learning"</span><span class="token punctuation">;</span>
string name <span class="token operator">=</span> firstName <span class="token operator">+</span> lastName<span class="token punctuation">;</span> <span class="token comment">// Performs Concatenation -&gt; "Great Learning"</span>
</code></pre>
<p>➡️ <strong>Same Operator, Different Behavior = Polymorphism</strong></p>
<hr>
<h1 id="✅-types-of-polymorphism-in-c">✅ <strong>Types of Polymorphism in C++</strong></h1>

<table>
<thead>
<tr>
<th><strong>Type</strong></th>
<th><strong>Also Known As</strong></th>
<th><strong>Occurs At</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>1️⃣ Compile-time</td>
<td>Static Binding / Early</td>
<td>Compile Time</td>
</tr>
<tr>
<td>2️⃣ Runtime</td>
<td>Dynamic Binding / Late</td>
<td>Run Time</td>
</tr>
</tbody>
</table><hr>
<h2 id="️⃣-compile-time-polymorphism-static-polymorphism">1️⃣ <strong>Compile-Time Polymorphism (Static Polymorphism)</strong></h2>
<ul>
<li>
<p>The Polymorphism that is Resolved <strong>at compile time</strong>.</p>
</li>
<li>
<p>Achieved by:</p>
<ol>
<li><strong>Function Overloading</strong></li>
<li><strong>Operator Overloading</strong></li>
</ol>
</li>
</ul>
<hr>
<h2 id="function-overloading"><strong>1.1 Function Overloading</strong></h2>
<p>Multiple functions with <strong>same name</strong> performs <strong>different functionality</strong> with <strong>different set of parameters</strong>.</p>
<h4 id="example-code"><strong>Example Code:</strong></h4>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Addition</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">int</span> <span class="token function">ADD</span><span class="token punctuation">(</span><span class="token keyword">int</span> X<span class="token punctuation">,</span> <span class="token keyword">int</span> Y<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token keyword">return</span> X <span class="token operator">+</span> Y<span class="token punctuation">;</span> <span class="token comment">// Add two integers</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">void</span> <span class="token function">ADD</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        string a <span class="token operator">=</span> <span class="token string">"HELLO"</span><span class="token punctuation">;</span>
        string b <span class="token operator">=</span> <span class="token string">"SAM"</span><span class="token punctuation">;</span>
        cout <span class="token operator">&lt;&lt;</span> a <span class="token operator">+</span> b <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span> <span class="token comment">// Concatenation</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Addition obj<span class="token punctuation">;</span>
    cout <span class="token operator">&lt;&lt;</span> obj<span class="token punctuation">.</span><span class="token function">ADD</span><span class="token punctuation">(</span><span class="token number">128</span><span class="token punctuation">,</span> <span class="token number">15</span><span class="token punctuation">)</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>  <span class="token comment">// Output: 143</span>
    obj<span class="token punctuation">.</span><span class="token function">ADD</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>                         <span class="token comment">// Output: HELLOSAM</span>
<span class="token punctuation">}</span>
</code></pre>
<p>➡️ <strong>Same Function Name → Different Tasks → Compile Time Polymorphism</strong></p>
<hr>
<h2 id="operator-overloading"><strong>1.2 Operator Overloading</strong></h2>
<p>Redefining the behavior of operators (<code>+</code>, <code>-</code>, <code>*</code>, etc.) for <strong>user-defined types</strong>.</p>
<h4 id="example-code-1"><strong>Example Code:</strong></h4>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
    string x<span class="token punctuation">;</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">A</span><span class="token punctuation">(</span>string i<span class="token punctuation">)</span> <span class="token operator">:</span> <span class="token function">x</span><span class="token punctuation">(</span>i<span class="token punctuation">)</span> <span class="token punctuation">{</span><span class="token punctuation">}</span>
    <span class="token keyword">void</span> <span class="token keyword">operator</span><span class="token operator">+</span><span class="token punctuation">(</span>A obj<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"The result of addition: "</span> <span class="token operator">&lt;&lt;</span> x <span class="token operator">+</span> obj<span class="token punctuation">.</span>x <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    A <span class="token function">a1</span><span class="token punctuation">(</span><span class="token string">"Welcome"</span><span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token function">a2</span><span class="token punctuation">(</span><span class="token string">"Back"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    a1 <span class="token operator">+</span> a2<span class="token punctuation">;</span>  <span class="token comment">// Output: The result of addition: WelcomeBack</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="another-example-complex-numbers"><strong>Another Example (Complex Numbers):</strong></h4>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">Complex</span> <span class="token punctuation">{</span>
<span class="token keyword">private</span><span class="token operator">:</span>
    <span class="token keyword">float</span> r<span class="token punctuation">,</span> i<span class="token punctuation">;</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Complex</span><span class="token punctuation">(</span><span class="token keyword">float</span> real<span class="token punctuation">,</span> <span class="token keyword">float</span> imag<span class="token punctuation">)</span> <span class="token operator">:</span> <span class="token function">r</span><span class="token punctuation">(</span>real<span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token function">i</span><span class="token punctuation">(</span>imag<span class="token punctuation">)</span> <span class="token punctuation">{</span><span class="token punctuation">}</span>

    Complex <span class="token keyword">operator</span><span class="token operator">+</span><span class="token punctuation">(</span>Complex c<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token function">Complex</span><span class="token punctuation">(</span>r <span class="token operator">+</span> c<span class="token punctuation">.</span>r<span class="token punctuation">,</span> i <span class="token operator">+</span> c<span class="token punctuation">.</span>i<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Real: "</span> <span class="token operator">&lt;&lt;</span> r <span class="token operator">&lt;&lt;</span> <span class="token string">", Imaginary: "</span> <span class="token operator">&lt;&lt;</span> i <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Complex <span class="token function">a</span><span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span><span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token function">b</span><span class="token punctuation">(</span><span class="token number">3</span><span class="token punctuation">,</span><span class="token number">4</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Complex c <span class="token operator">=</span> a <span class="token operator">+</span> b<span class="token punctuation">;</span>
    c<span class="token punctuation">.</span><span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Output: Real: 5, Imaginary: 7</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="❌-operators-that-cannot-be-overloaded-in-c">❌ <strong>Operators that Cannot Be Overloaded in C++:</strong></h3>

<table>
<thead>
<tr>
<th><strong>Operator</strong></th>
<th><strong>Reason</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><code>::</code></td>
<td><strong>Scope resolution</strong> – handled by compiler</td>
</tr>
<tr>
<td><code>.</code></td>
<td><strong>Member access</strong> – syntactic by compiler</td>
</tr>
<tr>
<td><code>.*</code></td>
<td><strong>Pointer to member access</strong></td>
</tr>
<tr>
<td><code>?:</code></td>
<td><strong>Ternary conditional operator</strong></td>
</tr>
<tr>
<td><code>sizeof</code></td>
<td><strong>Size calculation is done at compile-time</strong></td>
</tr>
<tr>
<td><code>typeid</code></td>
<td><strong>Used for RTTI (Run-Time Type Information)</strong></td>
</tr>
<tr>
<td><code>alignof</code></td>
<td><strong>Related to memory alignment</strong></td>
</tr>
<tr>
<td><code>noexcept</code></td>
<td><strong>Exception specification</strong></td>
</tr>
<tr>
<td><code>new</code>, <code>delete</code>, <code>new[]</code>, <code>delete[]</code></td>
<td>⚠️ <em>Special forms of these can be overloaded but not the operators themselves</em> for custom memory handling.</td>
</tr>
</tbody>
</table><h2 id="️⃣-runtime-polymorphism-dynamic-polymorphism">2️⃣ <strong>Runtime Polymorphism (Dynamic Polymorphism)</strong></h2>
<ul>
<li>Resolved <strong>at run time</strong>.</li>
<li>Achieved by <strong>Inheritance</strong> + <strong>Virtual Functions</strong>.</li>
<li>Useful when you don’t know which function to call until <strong>program execution</strong>.</li>
</ul>
<hr>
<h2 id="function-overriding"><strong>2.1 Function Overriding</strong></h2>
<p><strong>Function Overriding</strong> is a feature in <strong>Object-Oriented Programming (OOP)</strong> that allows a <strong>derived (child) class</strong> to provide its <strong>own specific implementation</strong> of a function that is already defined in its <strong>base (parent) class</strong>.</p>
<p>📌 <strong>In simple terms</strong>: <strong>When the base class and derived class have member functions with exactly the same name, same return type, and same arguments list, but different definitions then it is said to be function overriding</strong></p>
<h4 id="example-code-2"><strong>Example Code:</strong></h4>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Animal</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Animal Sound"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Dog</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Dog Barks"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Animal a<span class="token punctuation">;</span>
    Dog d<span class="token punctuation">;</span>
    a<span class="token punctuation">.</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Output: Animal Sound</span>
    d<span class="token punctuation">.</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Output: Dog Barks</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="virtual-function"><strong>2.2 Virtual Function</strong></h2>
<p>A <strong>virtual function</strong> is a member function <strong>declared using the <code>virtual</code> keyword in the base class</strong>, and <strong>overridden by derived classes</strong>.</p>
<p>It <strong>enables Runtime Polymorphism</strong> (also called <strong>Dynamic Polymorphism</strong> or <strong>Late Binding</strong>) — <strong>the function to be called is determined at runtime</strong> based on the type of the object being pointed to, not at compile time.</p>
<hr>
<h3 id="📌-syntax">📌 <strong>Syntax:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">Base</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Base class show() called"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

</code></pre>
<hr>
<h2 id="✅-why-use-virtual-functions">✅ <strong>Why Use Virtual Functions?</strong></h2>
<ul>
<li>
<p>To <strong>override</strong> functions in derived classes.</p>
</li>
<li>
<p>To achieve <strong>runtime polymorphism</strong>.</p>
</li>
<li>
<p>To allow <strong>base class pointers</strong> to call the <strong>derived class’s version</strong> of the function.</p>
</li>
</ul>
<hr>
<h2 id="📚-example-of-virtual-function-with-and-without-virtual">📚 <strong>Example of Virtual Function (With and Without Virtual)</strong></h2>
<h3 id="️⃣-without-virtual-function-compile-time-binding">1️⃣ <strong>Without Virtual Function (Compile-time Binding):</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Base</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Base class show()"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Derived</span> <span class="token operator">:</span> <span class="token keyword">public</span> Base <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Derived class show()"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Base<span class="token operator">*</span> ptr<span class="token punctuation">;</span>
    Derived d<span class="token punctuation">;</span>
    ptr <span class="token operator">=</span> <span class="token operator">&amp;</span>d<span class="token punctuation">;</span>
    ptr<span class="token operator">-</span><span class="token operator">&gt;</span><span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Output: Base class show()</span>
<span class="token punctuation">}</span>

</code></pre>
<p>⚠ <strong>Problem</strong>: Even though <code>ptr</code> points to <code>Derived</code>, it calls <strong>Base</strong> function — <strong>because binding happens at compile time</strong>.</p>
<hr>
<h3 id="️⃣-with-virtual-function-runtime-binding">2️⃣ <strong>With Virtual Function (Runtime Binding):</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Base</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Base class show()"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Derived</span> <span class="token operator">:</span> <span class="token keyword">public</span> Base <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Derived class show()"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Base<span class="token operator">*</span> ptr<span class="token punctuation">;</span>
    Derived d<span class="token punctuation">;</span>
    ptr <span class="token operator">=</span> <span class="token operator">&amp;</span>d<span class="token punctuation">;</span>
    ptr<span class="token operator">-</span><span class="token operator">&gt;</span><span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Output: Derived class show()</span>
<span class="token punctuation">}</span>

</code></pre>
<p>✅ <strong>Solution</strong>: With <code>virtual</code>, <strong>derived function is called at runtime</strong>.</p>
<hr>
<h2 id="✅-how-does-runtime-polymorphism-work-internally">✅ <strong>How Does Runtime Polymorphism Work Internally?</strong></h2>
<ul>
<li>
<p><strong>Virtual Table (vtable)</strong>: Compiler creates a table of function pointers for each class having virtual functions.</p>
</li>
<li>
<p><strong>Virtual Pointer (vptr)</strong>: Each object of the class stores a pointer (<strong>vptr</strong>) to the <strong>vtable</strong>.</p>
</li>
<li>
<p><strong>Dynamic Binding</strong>: At runtime, <strong>vptr</strong> is used to decide which function to invoke based on the object type.</p>
</li>
</ul>
<hr>
<h2 id="pure-virtual-function--abstract-classes"><strong>2.3 Pure Virtual Function &amp; Abstract Classes</strong></h2>
<p>A <strong>Pure Virtual Function</strong> is a <strong>virtual function with no definition</strong> in the base class. It is declared by assigning <strong><code>= 0</code></strong> at the end of its declaration.</p>
<p>🔔 <strong>Purpose</strong>:</p>
<ul>
<li>
<p>It forces derived classes to provide their own implementation of the function.</p>
</li>
<li>
<p>Used to achieve <strong>Runtime Polymorphism</strong>.</p>
</li>
<li>
<p>Makes the class <strong>abstract</strong>.</p>
</li>
</ul>
<h3 id="📌-syntax-1">📌 <strong>Syntax:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">Base</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>  <span class="token comment">// pure virtual function</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

</code></pre>
<p>A <strong>class that contains at least one pure virtual function</strong> is called an <strong>abstract class</strong>.</p>
<p>🔸 <strong>Characteristics</strong>:</p>
<ul>
<li>
<p>Cannot create <strong>objects</strong> of an abstract class.</p>
</li>
<li>
<p>Can have <strong>constructors</strong>, <strong>destructors</strong>, <strong>normal</strong> and <strong>pure virtual</strong> functions.</p>
</li>
<li>
<p>Used as a <strong>base class</strong> to enforce derived classes to implement certain functionality.</p>
</li>
</ul>
<hr>
<h2 id="📚-example">📚 <strong>Example:</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token comment">// Abstract class</span>
<span class="token keyword">class</span> <span class="token class-name">Animal</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>  <span class="token comment">// Pure virtual function</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Dog</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Dog barks"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token comment">// Animal a; ❌ // ERROR: Cannot instantiate abstract class</span>
    Dog d<span class="token punctuation">;</span>
    d<span class="token punctuation">.</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Output: Dog barks</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<hr>
<h2 id="✅-why-use-pure-virtual-functions">✅ <strong>Why Use Pure Virtual Functions?</strong></h2>
<ul>
<li>
<p>To create a <strong>common interface</strong> for a set of derived classes.</p>
</li>
<li>
<p>Enforces <strong>derived classes to implement specific behaviors</strong>.</p>
</li>
<li>
<p>Promotes <strong>polymorphism</strong>.</p>
</li>
</ul>
<hr>
<h2 id="✅-pure-virtual-function-vs-normal-virtual-function">✅ <strong>Pure Virtual Function vs Normal Virtual Function</strong></h2>

<table>
<thead>
<tr>
<th><strong>Aspect</strong></th>
<th><strong>Virtual Function</strong></th>
<th><strong>Pure Virtual Function</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Definition</strong></td>
<td>Can have body/definition in base class</td>
<td>No body in base class (<code>= 0</code>)</td>
</tr>
<tr>
<td><strong>Implementation</strong></td>
<td>Can override or not in derived class</td>
<td>Must override in derived class</td>
</tr>
<tr>
<td><strong>Class Type?</strong></td>
<td>Normal</td>
<td>Abstract</td>
</tr>
<tr>
<td><strong>Object Creation</strong></td>
<td>Allowed</td>
<td><strong>Not allowed</strong></td>
</tr>
</tbody>
</table><hr>
<h2 id="✅-real-world-example">✅ <strong>Real-World Example</strong></h2>
<p>Think of a <strong>Payment</strong> base class with a pure virtual function:</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">Payment</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">pay</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">CreditCard</span> <span class="token operator">:</span> <span class="token keyword">public</span> Payment <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">pay</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Paid with credit card."</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">UPI</span> <span class="token operator">:</span> <span class="token keyword">public</span> Payment <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">pay</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Paid with UPI."</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

</code></pre>
<p>Every type of payment <strong>must</strong> implement the <code>pay()</code> function in its own way.</p>
<h1 id="✅-compile-time-vs-run-time-polymorphism">✅ <strong>Compile Time vs Run Time Polymorphism</strong></h1>

<table>
<thead>
<tr>
<th>Feature</th>
<th>Compile-time Polymorphism</th>
<th>Run-time Polymorphism</th>
</tr>
</thead>
<tbody>
<tr>
<td>Binding Type</td>
<td>Early Binding (Static)</td>
<td>Late Binding (Dynamic)</td>
</tr>
<tr>
<td>Flexibility</td>
<td>Less flexible</td>
<td>More flexible</td>
</tr>
<tr>
<td>Examples</td>
<td>Function Overloading, Operator Overloading</td>
<td>Virtual Functions, Overriding</td>
</tr>
<tr>
<td>Speed</td>
<td>Faster</td>
<td>Slightly Slower</td>
</tr>
</tbody>
</table><hr>
<h2 id="✅-real-life-examples-of-polymorphism">✅ <strong>Real-life Examples of Polymorphism:</strong></h2>
<ul>
<li>📱 <strong>Mobile Phone</strong> → One device, many features (camera, music, call)</li>
<li>👨 <strong>Person</strong> → Plays role of son, husband, employee</li>
<li>💻 <strong>Programmer</strong> → Uses the same laptop to do coding, video editing, designing, etc.</li>
</ul>
<hr>
<h3 id="✅-can-we-call-a-virtual-function-from-a-constructor-in-c">✅ <strong>Can we call a virtual function from a constructor in C++?</strong></h3>
<p><strong>Yes, you <em>can</em> call a virtual function from a constructor, but it will not behave polymorphically.</strong></p>
<h3 id="⚙-why">⚙ <strong>Why?</strong></h3>
<p>When a constructor of a class is running, <strong>the object is still being constructed</strong>.</p>
<ul>
<li>
<p>The part of the object corresponding to the <em>derived</em> class <strong>hasn’t been constructed yet</strong>.</p>
</li>
<li>
<p>So <strong>if you call a virtual function from the constructor</strong>, <strong>the base class’s version of the function will always be called</strong>, <em>even if it’s overridden in a derived class</em>.</p>
</li>
</ul>
<p><strong>The same applies to destructors.</strong></p>
<hr>
<h3 id="📌-example">📌 <strong>Example:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Base</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Base</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Base Constructor\n"</span><span class="token punctuation">;</span>
        <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Calling virtual function</span>
    <span class="token punctuation">}</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Base display()\n"</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Derived</span> <span class="token operator">:</span> <span class="token keyword">public</span> Base <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token function">Derived</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Derived Constructor\n"</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> override <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Derived display()\n"</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Derived obj<span class="token punctuation">;</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<p><strong>Output:</strong></p>
<pre><code>Base Constructor
Base display()     // 👈 NOT Derived display()
Derived Constructor

</code></pre>
<hr>
<h3 id="⚠-why-doesnt-it-call-deriveddisplay">⚠ <strong>Why doesn’t it call <code>Derived::display()</code>?</strong></h3>
<ul>
<li>
<p>At the time <code>display()</code> is called inside the <strong>Base constructor</strong>, <strong>the Derived part of the object is not initialized yet.</strong></p>
</li>
<li>
<p>Therefore, the <strong>Base class version of <code>display()</code></strong> gets called.</p>
</li>
</ul>
<hr>
<h3 id="🏁-best-practice">🏁 <strong>Best Practice:</strong></h3>
<ul>
<li>
<p><strong>Avoid calling virtual functions in constructors or destructors</strong> unless absolutely necessary and you know the consequences.</p>
</li>
<li>
<p>Use <strong>regular functions</strong> or <strong>factory patterns</strong> if you want polymorphic behavior during object creation.</p>
</li>
</ul>
<p>Great! Let’s go step by step with a <strong>clear, detailed explanation</strong> of <strong>Inheritance in C++</strong> along with <strong>its types</strong> and <strong>examples</strong>:</p>
<hr>
<h2 id="✅-what-is-inheritance-in-c">✅ <strong>What is Inheritance in C++?</strong></h2>
<p>Inheritance is a feature of <strong>Object-Oriented Programming (OOP)</strong> where a <strong>new class (derived class)</strong> acquires the <strong>properties and behaviors (methods)</strong> of an <strong>existing class (base class)</strong>.</p>
<p>It helps in:</p>
<ul>
<li><strong>Code Reusability</strong>: You don’t have to rewrite common code.</li>
<li><strong>Extensibility</strong>: You can add new features by extending existing classes.</li>
<li><strong>Runtime Polymorphism</strong> (with virtual functions).</li>
</ul>
<hr>
<h2 id="📚-syntax-of-inheritance">📚 <strong>Syntax of Inheritance:</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">Base</span> <span class="token punctuation">{</span>
   <span class="token comment">// base class code</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Derived</span> <span class="token operator">:</span> access_specifier Base <span class="token punctuation">{</span>
   <span class="token comment">// derived class code</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<p>Where <code>access_specifier</code> is one of: <strong>public, protected, private</strong></p>
<hr>
<h2 id="📌-example-1">📌 <strong>Example:</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Animal</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">eat</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Eating..."</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Dog</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">bark</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Barking..."</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Dog d<span class="token punctuation">;</span>
    d<span class="token punctuation">.</span><span class="token function">eat</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>   <span class="token comment">// inherited from Animal</span>
    d<span class="token punctuation">.</span><span class="token function">bark</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// from Dog</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="✅-types-of-inheritance-in-c">✅ <strong>Types of Inheritance in C++:</strong></h2>

<table>
<thead>
<tr>
<th><strong>Type</strong></th>
<th><strong>Description</strong></th>
<th><strong>Example</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>1. Single Inheritance</strong></td>
<td>Derived class inherits from only one base class.</td>
<td>A → B</td>
</tr>
<tr>
<td><strong>2. Multiple Inheritance</strong></td>
<td>Derived class inherits from more than one base class.</td>
<td>A + B → C</td>
</tr>
<tr>
<td><strong>3. Multilevel Inheritance</strong></td>
<td>Derived class inherits from another derived class (forms a chain).</td>
<td>A → B → C</td>
</tr>
<tr>
<td><strong>4. Hierarchical Inheritance</strong></td>
<td>Multiple derived classes inherit from a single base class.</td>
<td>A → B, A → C, A → D</td>
</tr>
<tr>
<td><strong>5. Hybrid Inheritance</strong></td>
<td>Combination of two or more types of inheritance.</td>
<td>Mix of above</td>
</tr>
</tbody>
</table><hr>
<h3 id="✅-1️⃣-single-inheritance">✅ <strong>1️⃣ Single Inheritance</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayA</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class A"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayB</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class B"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-2️⃣-multiple-inheritance">✅ <strong>2️⃣ Multiple Inheritance</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayA</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class A"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayB</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class B"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">C</span> <span class="token operator">:</span> <span class="token keyword">public</span> A<span class="token punctuation">,</span> <span class="token keyword">public</span> B <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayC</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class C"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-3️⃣-multilevel-inheritance">✅ <strong>3️⃣ Multilevel Inheritance</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayA</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class A"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayB</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class B"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">C</span> <span class="token operator">:</span> <span class="token keyword">public</span> B <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">displayC</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class C"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-4️⃣-hierarchical-inheritance">✅ <strong>4️⃣ Hierarchical Inheritance</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Base class A"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">C</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h3 id="✅-5️⃣-hybrid-inheritance">✅ <strong>5️⃣ Hybrid Inheritance</strong></h3>
<p>Combination of multiple types:</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"A"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">C</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">display</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"C"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">D</span> <span class="token operator">:</span> <span class="token keyword">public</span> B<span class="token punctuation">,</span> <span class="token keyword">public</span> C <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<p>⚠ <em>Note</em>: Hybrid Inheritance may lead to <strong>ambiguity</strong> — solved using <strong>virtual inheritance</strong>.</p>
<hr>
<h2 id="✅-diamond-problem-in-multiple-inheritance">✅ <strong>Diamond Problem in Multiple Inheritance</strong></h2>
<p>The <strong>Diamond Problem</strong> occurs in <strong>C++</strong> when a class inherits from <strong>two classes</strong> that <strong>both inherit from a common base class</strong>.<br>
If both intermediate classes have a copy of the base class, the derived class ends up <strong>inheriting two copies</strong> of the base class.</p>
<p>This leads to <strong>ambiguity</strong> when trying to access members of the base class.</p>
<hr>
<h3 id="⚙️-structure-of-diamond-problem">⚙️ <strong>Structure of Diamond Problem:</strong></h3>
<pre><code>        A         ← Base Class
       / \
      B   C      ← Derived from A
       \ /
        D         ← Derived from B and C (Ambiguity here!)

</code></pre>
<hr>
<h3 id="📌-problem-example">📌 <strong>Problem Example:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class A show()"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">C</span> <span class="token operator">:</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">D</span> <span class="token operator">:</span> <span class="token keyword">public</span> B<span class="token punctuation">,</span> <span class="token keyword">public</span> C <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    D obj<span class="token punctuation">;</span>
    obj<span class="token punctuation">.</span><span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// ❌ Error: Ambiguous</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<p>👉 <strong>Error:</strong></p>
<pre><code>request for member 'show' is ambiguous

</code></pre>
<p>Why? Because <strong>D</strong> inherits <strong>two copies</strong> of <code>A::show()</code>, one from <code>B</code> and one from <code>C</code>.</p>
<hr>
<h2 id="✅-solution-→-virtual-inheritance">✅ <strong>Solution → Virtual Inheritance</strong></h2>
<p>C++ solves the <strong>Diamond Problem</strong> by using <strong>virtual inheritance</strong>.<br>
When the intermediate classes (<code>B</code> and <code>C</code>) inherit <strong>virtually</strong> from the base class (<code>A</code>), <strong>only one copy</strong> of <code>A</code> is shared.</p>
<h3 id="⚙️-solution-example-using-virtual">⚙️ <strong>Solution Example (Using <code>virtual</code>):</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Class A show()"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">virtual</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>  <span class="token comment">// 👈 virtual inheritance</span>
<span class="token keyword">class</span> <span class="token class-name">C</span> <span class="token operator">:</span> <span class="token keyword">virtual</span> <span class="token keyword">public</span> A <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>  <span class="token comment">// 👈 virtual inheritance</span>
<span class="token keyword">class</span> <span class="token class-name">D</span> <span class="token operator">:</span> <span class="token keyword">public</span> B<span class="token punctuation">,</span> <span class="token keyword">public</span> C <span class="token punctuation">{</span><span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    D obj<span class="token punctuation">;</span>
    obj<span class="token punctuation">.</span><span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// ✅ Works perfectly!</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<p>👉 <strong>Output:</strong></p>
<pre><code>Class A show()

</code></pre>
<p><strong>Now ambiguity is resolved. Only <strong>one</strong> copy of <code>A</code> exists for <code>D</code>.</strong></p>
<hr>
<h3 id="✅-real-life-example-conceptual">✅ <strong>Real-Life Example (Conceptual):</strong></h3>
<p>Imagine you inherit a <strong>Last Name</strong> from both your father’s and mother’s side, but <strong>it’s the same last name</strong>—you shouldn’t have two copies of it.<br>
Using <strong>virtual inheritance</strong> ensures you get <strong>only one</strong> common last name.</p>
<hr>
<h2 id="🏁-access-specifiers-in-inheritance">🏁 <strong>Access Specifiers in Inheritance:</strong></h2>

<table>
<thead>
<tr>
<th><strong>Access Specifier</strong></th>
<th><strong>Public Members of Base Class Become</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><code>public</code></td>
<td>Public</td>
</tr>
<tr>
<td><code>protected</code></td>
<td>Protected</td>
</tr>
<tr>
<td><code>private</code></td>
<td>Private</td>
</tr>
</tbody>
</table><p>Example:</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token keyword">class</span> <span class="token class-name">A</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">show</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span><span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">class</span> <span class="token class-name">B</span> <span class="token operator">:</span> <span class="token keyword">private</span> A <span class="token punctuation">{</span>
    <span class="token comment">// show() becomes private in B</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h2 id="📌-real-life-example-of-inheritance">📌 <strong>Real-life Example of Inheritance:</strong></h2>
<ul>
<li><strong>Vehicle (Base)</strong> → <strong>Car, Truck, Bike (Derived)</strong></li>
<li><strong>Person (Base)</strong> → <strong>Employee, Student (Derived)</strong></li>
</ul>
<hr>
<h1 id="✅-encapsulation">✅ <strong>Encapsulation</strong></h1>
<p>Encapsulation is the process of <strong>binding data (variables)</strong> and <strong>functions (methods)</strong> into a <strong>single unit</strong> (i.e., a class), and <strong>restricting access to the internal details of that object</strong> from outside the class.</p>
<h3 id="➔-purpose">➔ <strong>Purpose</strong>:</h3>
<ul>
<li><strong>Protects</strong> data from unauthorized access or modification.</li>
<li>Helps achieve <strong>data hiding</strong>.</li>
<li>Makes the <strong>code modular, maintainable, and secure</strong>.</li>
</ul>
<hr>
<h2 id="✅-how-to-achieve-encapsulation-in-c">✅ <strong>How to Achieve Encapsulation in C++?</strong></h2>
<p>1️⃣ <strong>Using Classes</strong> to group data and methods.<br>
2️⃣ <strong>Making data members <code>private</code> or <code>protected</code></strong> so they <strong>cannot be accessed directly</strong> from outside the class.<br>
3️⃣ Providing <strong>public getter/setter functions</strong> to access or modify the data safely.</p>
<hr>
<h2 id="📌-example-of-encapsulation-in-c">📌 <strong>Example of Encapsulation in C++</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Employee</span> <span class="token punctuation">{</span>
<span class="token keyword">private</span><span class="token operator">:</span>
    <span class="token comment">// Data is hidden from outside</span>
    string name<span class="token punctuation">;</span>
    <span class="token keyword">int</span> age<span class="token punctuation">;</span>

<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token comment">// Setter function to set data</span>
    <span class="token keyword">void</span> <span class="token function">setData</span><span class="token punctuation">(</span>string empName<span class="token punctuation">,</span> <span class="token keyword">int</span> empAge<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        name <span class="token operator">=</span> empName<span class="token punctuation">;</span>
        <span class="token keyword">if</span><span class="token punctuation">(</span>empAge <span class="token operator">&gt;</span> <span class="token number">0</span><span class="token punctuation">)</span>
            age <span class="token operator">=</span> empAge<span class="token punctuation">;</span>
        <span class="token keyword">else</span>
            age <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token comment">// Getter function to access data</span>
    <span class="token keyword">void</span> <span class="token function">getData</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Name: "</span> <span class="token operator">&lt;&lt;</span> name <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Age: "</span> <span class="token operator">&lt;&lt;</span> age <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Employee emp<span class="token punctuation">;</span>
    emp<span class="token punctuation">.</span><span class="token function">setData</span><span class="token punctuation">(</span><span class="token string">"Alice"</span><span class="token punctuation">,</span> <span class="token number">25</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Setting values via setter</span>
    emp<span class="token punctuation">.</span><span class="token function">getData</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>             <span class="token comment">// Accessing values via getter</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="✅-output">✅ <strong>Output</strong></h3>
<pre><code>Name: Alice
Age: 25
</code></pre>
<hr>
<h2 id="✅-why-encapsulation-is-important">✅ <strong>Why Encapsulation is Important?</strong></h2>

<table>
<thead>
<tr>
<th><strong>Benefit</strong></th>
<th><strong>Explanation</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Data Hiding</strong></td>
<td>Prevents accidental or unauthorized modification</td>
</tr>
<tr>
<td><strong>Modularity</strong></td>
<td>Class is self-contained and easy to maintain</td>
</tr>
<tr>
<td><strong>Flexibility</strong></td>
<td>Internal implementation can be changed without affecting outside code</td>
</tr>
<tr>
<td><strong>Control</strong></td>
<td>You can control how data is set or modified</td>
</tr>
</tbody>
</table><hr>
<h1 id="✅-abstraction">✅ <strong>Abstraction?</strong></h1>
<p><strong>Abstraction</strong> is the process of <strong>hiding unnecessary details</strong> from the user and <strong>showing only the essential features</strong> of an object.</p>
<p>➔ <strong>Goal</strong>: <strong>Reduce complexity</strong> and <strong>increase efficiency</strong> by exposing only what’s necessary to the outside world.</p>
<hr>
<h2 id="✅-real-life-example-of-abstraction">✅ <strong>Real-life Example of Abstraction:</strong></h2>
<ul>
<li><strong>Car Driving</strong>:
<ul>
<li>You know <strong>how to drive</strong> a car (start, accelerate, brake).</li>
<li>You <strong>don’t need to know</strong> how the engine works or how fuel combustion happens.<br>
➔ These internal details are <strong>hidden</strong> from the driver.</li>
</ul>
</li>
</ul>
<hr>
<h2 id="✅-how-to-achieve-abstraction-in-c">✅ <strong>How to Achieve Abstraction in C++?</strong></h2>
<p>1️⃣ <strong>Using Classes &amp; Objects</strong><br>
2️⃣ <strong>Access Specifiers</strong>:</p>
<ul>
<li><strong><code>private</code></strong> → Hide details (internal data/implementation)</li>
<li><strong><code>public</code></strong> → Expose necessary functionality to the outside<br>
3️⃣ <strong>Pure Virtual Functions (Abstract Classes)</strong> → For high-level abstraction</li>
</ul>
<hr>
<h2 id="📌-example-1-abstraction-using-access-modifiers">📌 <strong>Example 1: Abstraction using Access Modifiers</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">BankAccount</span> <span class="token punctuation">{</span>
<span class="token keyword">private</span><span class="token operator">:</span>
    <span class="token keyword">double</span> balance<span class="token punctuation">;</span>  <span class="token comment">// Hidden from outside</span>

<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">setBalance</span><span class="token punctuation">(</span><span class="token keyword">double</span> amount<span class="token punctuation">)</span> <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>amount <span class="token operator">&gt;=</span> <span class="token number">0</span><span class="token punctuation">)</span>
            balance <span class="token operator">=</span> amount<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">void</span> <span class="token function">displayBalance</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Current Balance: $"</span> <span class="token operator">&lt;&lt;</span> balance <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    BankAccount acc<span class="token punctuation">;</span>
    acc<span class="token punctuation">.</span><span class="token function">setBalance</span><span class="token punctuation">(</span><span class="token number">1000</span><span class="token punctuation">)</span><span class="token punctuation">;</span>     <span class="token comment">// We only interact with exposed behavior</span>
    acc<span class="token punctuation">.</span><span class="token function">displayBalance</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>     <span class="token comment">// Internal balance handling is hidden</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p>✅ <strong>Output</strong>:</p>
<pre><code>Current Balance: $1000
</code></pre>
<p><strong>→ The user only interacts with setBalance() and displayBalance(). Internal balance details are abstracted.</strong></p>
<hr>
<h2 id="📌-example-2-abstraction-using-abstract-classes-pure-virtual-functions">📌 <strong>Example 2: Abstraction using Abstract Classes (Pure Virtual Functions)</strong></h2>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token comment">// Abstract Class</span>
<span class="token keyword">class</span> <span class="token class-name">Shape</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">draw</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span> <span class="token comment">// Pure virtual function (No body)</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token comment">// Derived class</span>
<span class="token keyword">class</span> <span class="token class-name">Circle</span> <span class="token operator">:</span> <span class="token keyword">public</span> Shape <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">draw</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Drawing Circle"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Shape<span class="token operator">*</span> s <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token function">Circle</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    s<span class="token operator">-</span><span class="token operator">&gt;</span><span class="token function">draw</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p>✅ <strong>Output</strong>:</p>
<pre><code>Drawing Circle
</code></pre>
<p><strong>→</strong> We only know about the <code>draw()</code> function; how a Circle is actually drawn internally <strong>is abstracted</strong>.</p>
<hr>
<h2 id="✅-why-use-abstraction">✅ <strong>Why Use Abstraction?</strong></h2>

<table>
<thead>
<tr>
<th><strong>Feature</strong></th>
<th><strong>Benefit</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Simplifies code</strong></td>
<td>By hiding unnecessary details</td>
</tr>
<tr>
<td><strong>Improves Security</strong></td>
<td>Sensitive parts of code remain hidden</td>
</tr>
<tr>
<td><strong>Flexibility</strong></td>
<td>Implementation can change; interface remains</td>
</tr>
<tr>
<td><strong>Reduces Complexity</strong></td>
<td>Only essential things are exposed</td>
</tr>
</tbody>
</table><hr>
<h2 id="✅-abstraction-vs-encapsulation">✅ <strong>Abstraction vs Encapsulation</strong></h2>

<table>
<thead>
<tr>
<th><strong>Aspect</strong></th>
<th><strong>Abstraction</strong></th>
<th><strong>Encapsulation</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Definition</strong></td>
<td>Hides <strong>complexity</strong></td>
<td>Hides <strong>data</strong></td>
</tr>
<tr>
<td><strong>Purpose</strong></td>
<td><strong>Focus on what an object does</strong></td>
<td><strong>Focus on how data is protected</strong></td>
</tr>
<tr>
<td><strong>Achieved by</strong></td>
<td>Abstract classes, interfaces</td>
<td>Classes, access specifiers</td>
</tr>
<tr>
<td><strong>Example</strong></td>
<td>Driving a car without knowing engine logic</td>
<td>Private data in a class with setters</td>
</tr>
</tbody>
</table><h1 id="✅-what-are-access-specifiers-in-c">✅ <strong>What are Access Specifiers in C++?</strong></h1>
<p><strong>Access specifiers</strong> define the <strong>scope (visibility)</strong> and <strong>accessibility</strong> of <strong>data members (variables)</strong> and <strong>member functions</strong> in a <strong>class</strong>.</p>
<p>In <strong>C++</strong>, <strong>3 main access specifiers</strong> are used:</p>

<table>
<thead>
<tr>
<th>Access Specifier</th>
<th>Accessible within Class</th>
<th>Accessible by Derived Classes</th>
<th>Accessible Outside Class</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>private</strong></td>
<td>✅ Yes</td>
<td>❌ No</td>
<td>❌ No</td>
</tr>
<tr>
<td><strong>protected</strong></td>
<td>✅ Yes</td>
<td>✅ Yes</td>
<td>❌ No</td>
</tr>
<tr>
<td><strong>public</strong></td>
<td>✅ Yes</td>
<td>✅ Yes</td>
<td>✅ Yes</td>
</tr>
</tbody>
</table><h2 id="✅-1️⃣-static-variable-local-static-variable">✅ <strong>1️⃣ Static Variable (Local Static Variable)</strong></h2>
<h3 id="➔-what-is-it">➔ <strong>What is it?</strong></h3>
<p>A <strong>static variable inside a function</strong> retains its <strong>value between multiple function calls</strong>.<br>
It is <strong>initialized only once</strong> and <strong>persists</strong> throughout the program’s lifetime.</p>
<h3 id="📌-properties">📌 <strong>Properties:</strong></h3>
<ul>
<li>
<p>Scope: <strong>Local to the function</strong></p>
</li>
<li>
<p>Lifetime: <strong>Entire program</strong></p>
</li>
<li>
<p>Initialization: Only once, <strong>default initialized to 0</strong> if not explicitly initialized</p>
</li>
</ul>
<h3 id="⚙️-example">⚙️ <strong>Example:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">void</span> <span class="token function">showCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token keyword">static</span> <span class="token keyword">int</span> count <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>  <span class="token comment">// Static variable</span>
    count<span class="token operator">++</span><span class="token punctuation">;</span>
    cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Count = "</span> <span class="token operator">&lt;&lt;</span> count <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token function">showCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Count = 1</span>
    <span class="token function">showCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Count = 2</span>
    <span class="token function">showCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Count = 3</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<p><strong>Output:</strong></p>
<pre><code>Count = 1
Count = 2
Count = 3

</code></pre>
<hr>
<h2 id="✅-2️⃣-static-data-member-static-member-variable">✅ <strong>2️⃣ Static Data Member (Static Member Variable)</strong></h2>
<h3 id="➔-what-is-it-1">➔ <strong>What is it?</strong></h3>
<p>A <strong>static data member</strong> is <strong>shared by all objects of the class</strong>.<br>
It <strong>belongs to the class itself</strong>, not to any individual object.</p>
<h3 id="📌-properties-1">📌 <strong>Properties:</strong></h3>
<ul>
<li>
<p><strong>Single copy</strong> exists for the entire class.</p>
</li>
<li>
<p><strong>Declared inside the class, defined outside.</strong></p>
</li>
<li>
<p>Can be <strong>accessed without an object</strong> using <code>ClassName::Variable</code>.</p>
</li>
</ul>
<h3 id="⚙️-example-1">⚙️ <strong>Example:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Example</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">static</span> <span class="token keyword">int</span> count<span class="token punctuation">;</span> <span class="token comment">// Declaration of static member</span>
    <span class="token function">Example</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span> count<span class="token operator">++</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token comment">// Definition outside the class</span>
<span class="token keyword">int</span> Example<span class="token operator">::</span>count <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Example a1<span class="token punctuation">,</span> a2<span class="token punctuation">,</span> a3<span class="token punctuation">;</span>
    cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Number of objects created: "</span> <span class="token operator">&lt;&lt;</span> Example<span class="token operator">::</span>count <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<p><strong>Output:</strong></p>
<pre><code>Number of objects created: 3

</code></pre>
<hr>
<h2 id="✅-3️⃣-static-member-function">✅ <strong>3️⃣ Static Member Function</strong></h2>
<h3 id="➔-what-is-it-2">➔ <strong>What is it?</strong></h3>
<p>A <strong>static member function</strong> <strong>can access only static data members</strong> of the class.<br>
It <strong>does not need an object</strong> to be called and <strong>belongs to the class</strong>.</p>
<h3 id="📌-properties-2">📌 <strong>Properties:</strong></h3>
<ul>
<li>
<p>Cannot access <strong>non-static members</strong>.</p>
</li>
<li>
<p>Can be called using <strong>class name</strong> or <strong>object</strong>, but usually preferred using class name.</p>
</li>
</ul>
<h3 id="⚙️-example-2">⚙️ <strong>Example:</strong></h3>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Demo</span> <span class="token punctuation">{</span>
<span class="token keyword">private</span><span class="token operator">:</span>
    <span class="token keyword">static</span> <span class="token keyword">int</span> count<span class="token punctuation">;</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">static</span> <span class="token keyword">void</span> <span class="token function">displayCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Count = "</span> <span class="token operator">&lt;&lt;</span> count <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    <span class="token function">Demo</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span> count<span class="token operator">++</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token comment">// Definition outside the class</span>
<span class="token keyword">int</span> Demo<span class="token operator">::</span>count <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Demo d1<span class="token punctuation">,</span> d2<span class="token punctuation">,</span> d3<span class="token punctuation">;</span>
    Demo<span class="token operator">::</span><span class="token function">displayCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>  <span class="token comment">// Calling static member function</span>
    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

</code></pre>
<p><strong>Output:</strong></p>
<pre><code>Count = 3

</code></pre>
<h1 id="✅-what-is-an-interface">✅ <strong>What is an Interface?</strong></h1>
<p>An <strong>interface</strong> is a concept in object-oriented programming (OOP) that defines a <strong>contract</strong> of what a class <strong>must do</strong>, but <strong>not how</strong> it does it.</p>
<ul>
<li>
<p><strong>It defines only abstract methods (pure virtual functions).</strong></p>
</li>
<li>
<p>It <strong>does not contain any implementation</strong>.</p>
</li>
<li>
<p>A class that implements the interface <strong>must provide concrete definitions</strong> for all its methods.</p>
</li>
</ul>
<p>👉 <strong>Purpose:</strong> It allows <strong>polymorphism</strong> (one interface, many implementations) and <strong>decouples</strong> code structure.</p>
<hr>
<h3 id="✅-does-c-have-interfaces">✅ <strong>Does C++ Have Interfaces?</strong></h3>
<p><strong>C++ does not have a keyword <code>interface</code></strong> like Java or C#.<br>
BUT <strong>C++ achieves the same functionality</strong> using <strong>abstract classes</strong> with <strong>pure virtual functions</strong>.</p>
<hr>
<h3 id="✅-how-to-create-interface-in-c">✅ <strong>How to Create Interface in C++</strong></h3>
<p>In C++, an <strong>abstract class with all pure virtual functions</strong> behaves like an interface.</p>
<pre class=" language-cpp"><code class="prism  language-cpp"><span class="token macro property">#<span class="token directive keyword">include</span> <span class="token string">&lt;iostream&gt;</span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token comment">// Interface using abstract class</span>
<span class="token keyword">class</span> <span class="token class-name">Animal</span> <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">virtual</span> <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span> <span class="token comment">// Pure virtual function (no implementation)</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Dog</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> override <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Woof!"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">class</span> <span class="token class-name">Cat</span> <span class="token operator">:</span> <span class="token keyword">public</span> Animal <span class="token punctuation">{</span>
<span class="token keyword">public</span><span class="token operator">:</span>
    <span class="token keyword">void</span> <span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span> override <span class="token punctuation">{</span>
        cout <span class="token operator">&lt;&lt;</span> <span class="token string">"Meow!"</span> <span class="token operator">&lt;&lt;</span> endl<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    Dog d<span class="token punctuation">;</span>
    Cat c<span class="token punctuation">;</span>
    d<span class="token punctuation">.</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Output: Woof!</span>
    c<span class="token punctuation">.</span><span class="token function">sound</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Output: Meow!</span>
<span class="token punctuation">}</span>

</code></pre>
<ul>
<li>
<p><strong><code>Animal</code> is acting as an interface</strong>.</p>
</li>
<li>
<p><strong><code>sound()</code> is a pure virtual function.</strong></p>
</li>
<li>
<p>Derived classes <strong>must implement <code>sound()</code></strong>, or else they will remain abstract.</p>
</li>
</ul>
<hr>
<ol start="16">
<li>
<p>What is a <strong>friend function</strong>? How does it differ from a member function?</p>
</li>
<li>
<p>What is <strong>dynamic memory allocation</strong> in C++? How does it relate to OOP?</p>
</li>
<li>
<p>What is the <strong>difference between shallow copy and deep copy</strong>?</p>
</li>
<li>
<p>How does C++ handle <strong>destructors</strong> in an inheritance hierarchy?</p>
</li>
</ol>
<hr>
<h3 id="advanced-level-oops-questions"><strong>Advanced-Level OOPs Questions</strong></h3>
<ol start="21">
<li>
<p>What is <strong>RAII (Resource Acquisition Is Initialization)</strong>?</p>
</li>
<li>
<p>What is the role of <strong>smart pointers</strong> (unique_ptr, shared_ptr, weak_ptr) in C++?</p>
</li>
<li>
<p>Explain <strong>the rule of three, five, and zero</strong> in C++.</p>
</li>
<li>
<p>What is <strong>CRTP (Curiously Recurring Template Pattern)</strong> in C++?</p>
</li>
<li>
<p>What is <strong>function hiding</strong>, and how can you override a hidden function?</p>
</li>
<li>
<p>What is <strong>virtual inheritance</strong>, and when should you use it?</p>
</li>
<li>
<p>What are <strong>covariant return types</strong> in C++?</p>
</li>
<li>
<p>How does <strong>object slicing</strong> occur in C++? How can it be prevented?</p>
</li>
<li>
<p>What is <strong>vtable and vptr</strong>? How does dynamic dispatch work?</p>
</li>
</ol>

