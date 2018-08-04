<p>To download and install JUnit you currently have the following options.</p>

<h1>Plain-old JAR</h1>
<p>Download the following JARs and add them to your test classpath:</p>
<ul>
<li><a href="http://bit.ly/My9IXz" rel="nofollow"><code>junit.jar</code></a></li>
<li><a href="http://bit.ly/1gbl25b" rel="nofollow"><code>hamcrest-core.jar</code></a></li>
</ul>

<h1>Maven</h1>
<p>Add a dependency to <code>junit:junit</code> in <code>test</code> scope.  (Note: 4.12 is the latest stable version as of the latest edit on this page.)</p>
<pre><code>&lt;dependency&gt;
  &lt;groupId&gt;junit&lt;/groupId&gt;
  &lt;artifactId&gt;junit&lt;/artifactId&gt;
  &lt;version&gt;4.12&lt;/version&gt;
  &lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;
</code></pre>

<h1>Gradle</h1>
<p>See <a href="/junit-team/junit4/wiki/Use-with-Gradle">Use-with-Gradle</a></p>