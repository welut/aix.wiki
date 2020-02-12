 <div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-markdown-content">
        <div class="markdown-body">
          <h2>
<a id="user-content-first-setup" class="anchor" href="#first-setup" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>First setup</h2>
<h3>
<a id="user-content-set-up-the-environment" class="anchor" href="#set-up-the-environment" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Set up the environment</h3>
<ol>
<li>
<p><a href="https://github.com/new">Create a new repository</a> for storing your extension's source files. You can make it <em>Public</em> or <em>Private</em>.</p>
</li>
<li>
<p>Create a folder called <code>src</code> (in GitHub or locally), and create another 2 folders according to your extension's package name.
For example, if your extension's package name is <code>com.yusufcihan.maths</code> then your directory tree must be like this:</p>
</li>
</ol>
<pre><code>/src/com/yusufcihan/Maths/
</code></pre>
<ol start="3">
<li>Lastly, add your Java source code to the inner folder.</li>
</ol>
<p>If you created the folders in your computer, upload the <code>src</code> folder with all subdirectories to the GitHub, you can do that by using drag-drop upload feature or with GitHub Desktop.</p>
<h3>
<a id="user-content-install-the-github-action" class="anchor" href="#install-the-github-action" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Install the GitHub action</h3>
<ol start="4">
<li>Create a new GitHub actions file called <code>build.yml</code> in the <code>/.github/workflows/</code> directory by typing <code>.github/workflows/build.yml</code> in the file name text box. GitHub will automatically create directories for slashes.</li>
</ol>
<p><img src="https://camo.githubusercontent.com/e89cf2cba12ab265cc349ca2fb41042b38d3ea14/68747470733a2f2f7975737566636968616e2e636f6d2f7475746f7269616c732f6169782d616374696f6e2f332e706e67" alt="Creating Actions file" data-canonical-src="https://yusufcihan.com/tutorials/aix-action/3.png"></p>
<ol start="5">
<li>Now copy this snippet and paste to the your new <code>build.yml</code> file.</li>
</ol>
<div class="highlight highlight-source-yaml"><pre><span class="pl-ent">on</span>: <span class="pl-s">push</span>
<span class="pl-ent">name</span>: <span class="pl-s">Build my extension</span>
<span class="pl-ent">jobs</span>:
  <span class="pl-ent">buildAIX</span>:
    <span class="pl-ent">name</span>: <span class="pl-s">Build AIX</span>
    <span class="pl-ent">runs-on</span>: <span class="pl-s">ubuntu-18.04</span>
    <span class="pl-ent">steps</span>:
    - <span class="pl-ent">uses</span>: <span class="pl-s">actions/checkout@master</span>
    - <span class="pl-ent">name</span>: <span class="pl-s">Build AIX</span>
      <span class="pl-ent">id</span>: <span class="pl-s">build_aix</span>
      <span class="pl-ent">uses</span>: <span class="pl-s">ysfchn/appinventor-aix-action@master</span>
      <span class="pl-ent">with</span>:
          <span class="pl-ent">source</span>: <span class="pl-s"><span class="pl-pds">'</span>https://github.com/mit-cml/appinventor-sources.git<span class="pl-pds">'</span></span>
    - <span class="pl-ent">name</span>: <span class="pl-s">Upload Artifact</span>
      <span class="pl-ent">id</span>: <span class="pl-s">upload-artifact</span>
      <span class="pl-ent">uses</span>: <span class="pl-s">actions/upload-artifact@v1.0.0</span>
      <span class="pl-ent">with</span>:
        <span class="pl-ent">name</span>: <span class="pl-s">${{ steps.build_aix.outputs.file }}</span>
        <span class="pl-ent">path</span>: <span class="pl-s">appinventor-sources/appinventor/components/build/extensions/${{ steps.build_aix.outputs.file }}</span>
</pre></div>
<ol start="6">
<li>Commit changes, and wait for your extension to compile. When build finished successfully, you need to go "Actions" tab in your repository, find Artifacts button and get the your .aix file.</li>
</ol>
<p>Done!</p>
<h2>
<a id="user-content-extra-steps" class="anchor" href="#extra-steps" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Extra steps</h2>
<p>If you want to add additional JAR libraries to your extension, you can follow this guide.</p>
<h3>
<a id="user-content-adding-a-new-library" class="anchor" href="#adding-a-new-library" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Adding a new library</h3>
<ol>
<li>
<p>Fork <a href="https://github.com/mit-cml/appinventor-sources">mit-cml/appinventor-sources</a>. Skip this step if you already forked App Inventor sources before.</p>
</li>
<li>
<p>Open <code>appinventor</code> &gt; <code>lib</code> folder.</p>
</li>
<li>
<p>Create a folder in this directory (you can use the library name as folder name).</p>
</li>
<li>
<p>And upload JAR file in that folder.</p>
</li>
</ol>
<p>Example:
<img src="https://camo.githubusercontent.com/14c3fe3358ee4045bb698a427e40f805313d0723/68747470733a2f2f7975737566636968616e2e636f6d2f7475746f7269616c732f6169782d616374696f6e2f342e706e67" alt="Adding libraries" data-canonical-src="https://yusufcihan.com/tutorials/aix-action/4.png"></p>
<ol start="5">
<li>Go back to the parent directory, and open <code>components</code> &gt; <code>build.xml</code> file.</li>
</ol>
<p><img src="https://camo.githubusercontent.com/2e002002eb88cf2e13f0469abcdecd43d975aec6/68747470733a2f2f7975737566636968616e2e636f6d2f7475746f7269616c732f6169782d616374696f6e2f352e706e67" alt="Adding libraries" data-canonical-src="https://yusufcihan.com/tutorials/aix-action/5.png"></p>
<ol start="6">
<li>
<p>Edit the file and find <code>CopyComponentLibraries</code> section.</p>
</li>
<li>
<p>Copy this code and append to the <code>CopyComponentLibraries</code> section.</p>
</li>
</ol>
<div class="highlight highlight-text-xml"><pre>&lt;<span class="pl-ent">copy</span> <span class="pl-e">toFile</span>=<span class="pl-s"><span class="pl-pds">"</span>${public.deps.dir}/library.jar<span class="pl-pds">"</span></span> <span class="pl-e">file</span>=<span class="pl-s"><span class="pl-pds">"</span>${lib.dir}/folderName/library.jar<span class="pl-pds">"</span></span> /&gt;</pre></div>
<ol start="8">
<li>
<p>Replace <strong><code>library</code></strong> word with jar library's file name which you uploaded in step #4. (In this case, file name is <code>socket.io-client-1.0.0.jar</code>)</p>
</li>
<li>
<p>Replace <strong><code>folderName</code></strong> word with folder name which you created recently in step #3. (In this case, folder name is <code>socketio</code>)</p>
</li>
</ol>
<p>Example:</p>
<div class="highlight highlight-text-xml"><pre>&lt;<span class="pl-ent">copy</span> <span class="pl-e">toFile</span>=<span class="pl-s"><span class="pl-pds">"</span>${public.deps.dir}/socket.io-client-1.0.0.jar<span class="pl-pds">"</span></span> <span class="pl-e">file</span>=<span class="pl-s"><span class="pl-pds">"</span>${lib.dir}/socketio/socket.io-client-1.0.0.jar<span class="pl-pds">"</span></span> /&gt;</pre></div>
<ol start="10">
<li>
<p>Commit/save changes.</p>
</li>
<li>
<p>Go back to your <code>build.yml</code> file and replace App Inventor sources Git URL with your own fork's Git URL.</p>
</li>
</ol>
<h3>
<a id="user-content-referencing-the-library" class="anchor" href="#referencing-the-library" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Referencing the library</h3>
<p>To use libraries in your extension;</p>
<ol start="11">
<li>
<p>Go back to your extension's Java source.</p>
</li>
<li>
<p>Add library file name (.jar) to <code>@UsesLibraries</code> section.</p>
</li>
</ol>
<p><img src="https://camo.githubusercontent.com/0456e1fa8908b22aa9fc590e0f0927ddb7d130e4/68747470733a2f2f7975737566636968616e2e636f6d2f7475746f7269616c732f6169782d616374696f6e2f362e706e67" alt="Adding libraries" data-canonical-src="https://yusufcihan.com/tutorials/aix-action/6.png"></p>
<ol start="13">
<li>Commit changes and you now have an extension which packaged with this .jar file! Note that library name must be same with .jar file which you uploaded in step #4.</li>
</ol>
<hr>
<p>That's it! If you have any other questions, you can create an Issue.</p>
