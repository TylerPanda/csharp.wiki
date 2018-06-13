# Reference: https://www.microsoft.com/net/learn/get-started/linux/ubuntu18-04

<ol class="p-0">
                        <li>
                            <h2 class="h3" id="install">Install the .NET SDK</h2>


<p>To start building .NET apps you just need to download and install the .NET SDK (Software Development Kit).</p>
<div class="os-toggle windows" style="display:none;">
    <p>
        <a onclick="recordDownload('.NET Core', 'dotnet-sdk-2.1.300-windows-x64-getstarted-installer')" href="https://download.microsoft.com/download/8/8/5/88544F33-836A-49A5-8B67-451C24709A8F/dotnet-sdk-2.1.300-win-gs-x64.exe" class="btn btn-primary">Download .NET SDK</a>
    </p>
</div>
<div class="os-toggle linux">

<p class="">Linux Distribution</p>
<div class="form-group" style="width: 200px;">
    <select class="form-control" id="distroSelect">
                <option value="ubuntu18-04">Ubuntu 18.04</option>
                <option value="ubuntu17-10">Ubuntu 17.10</option>
                <option value="ubuntu16-04">Ubuntu 16.04</option>
                <option value="ubuntu14-04">Ubuntu 14.04</option>
                <option value="debian9">Debian 9</option>
                <option value="debian8">Debian 8</option>
                <option value="fedora27">Fedora 27</option>
                <option value="fedora26">Fedora 26</option>
                <option value="centos">CentOS / Oracle</option>
                <option value="opensuse">openSUSE</option>
                <option value="sles">SLES</option>
    </select>
</div>

<div class="instructions rhel  hidden">
<h3 class="h5">Enable .NET channel</h3>
<p>In order to install .NET Core from Red Hat on RHEL, you first need to register using the Red Hat Subscription Manager. If this has not been done on your system, or if you are unsure, see the <a href="https://access.redhat.com/documentation/en-us/net_core/2.0/html/getting_started_guide/gs_install_dotnet#install_register_rehel" target="_blank">Red Hat Getting Started Guide</a>.</p>

<h3 class="h5">Install .NET SDK</h3>
<p>After registering with the Subscription Manager and enabling the .NET Core channel, you are ready to install and enable the .NET SDK.</p>
<p>In your command prompt, run the following commands:</p>
<pre><span class="prompt-unix">yum install rh-dotnet20 -y</span>
<span class="prompt-unix">scl enable rh-dotnet20 bash</span>
</pre></div>
<div class="instructions ubuntu18-04 visible">

<h3 class="h5">Register Microsoft key and feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<pre><span class="prompt-unix">wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor &gt; microsoft.asc.gpg</span>
<span class="prompt-unix">sudo mv microsoft.asc.gpg /etc/apt/trusted.gpg.d/</span>
<span class="prompt-unix">wget -q https://packages.microsoft.com/config/ubuntu/18.04/prod.list </span>
<span class="prompt-unix">sudo mv prod.list /etc/apt/sources.list.d/microsoft-prod.list</span>
<span class="prompt-unix">sudo chown root:root /etc/apt/trusted.gpg.d/microsoft.asc.gpg</span>
<span class="prompt-unix">sudo chown root:root /etc/apt/sources.list.d/microsoft-prod.list</span>
</pre>


<h3 class="h5">Install .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo apt-get install apt-transport-https</span>
<span class="prompt-unix">sudo apt-get update</span>
<span class="prompt-unix">sudo apt-get install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions ubuntu17-10 hidden">

<h3 class="h5">Register Microsoft key and feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<pre><span class="prompt-unix">wget -q https://packages.microsoft.com/config/ubuntu/17.10/packages-microsoft-prod.deb</span>
<span class="prompt-unix">sudo dpkg -i packages-microsoft-prod.deb</span>
</pre>


<h3 class="h5">Install .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo apt-get install apt-transport-https</span>
<span class="prompt-unix">sudo apt-get update</span>
<span class="prompt-unix">sudo apt-get install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions ubuntu16-04 hidden">

<h3 class="h5">Register Microsoft key and feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<pre><span class="prompt-unix">wget -q https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb</span>
<span class="prompt-unix">sudo dpkg -i packages-microsoft-prod.deb</span>
</pre>


<h3 class="h5">Install .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo apt-get install apt-transport-https</span>
<span class="prompt-unix">sudo apt-get update</span>
<span class="prompt-unix">sudo apt-get install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions ubuntu14-04 hidden">

<h3 class="h5">Register Microsoft key and feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<pre><span class="prompt-unix">wget -q https://packages.microsoft.com/config/ubuntu/14.04/packages-microsoft-prod.deb</span>
<span class="prompt-unix">sudo dpkg -i packages-microsoft-prod.deb</span>
</pre>


<h3 class="h5">Install .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo apt-get install apt-transport-https</span>
<span class="prompt-unix">sudo apt-get update</span>
<span class="prompt-unix">sudo apt-get install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions debian9 hidden">

<h3 class="h5">Register Microsoft key and feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<pre><span class="prompt-unix">wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor &gt; microsoft.asc.gpg</span>
<span class="prompt-unix">sudo mv microsoft.asc.gpg /etc/apt/trusted.gpg.d/</span>
<span class="prompt-unix">wget -q https://packages.microsoft.com/config/debian/9/prod.list</span>
<span class="prompt-unix">sudo mv prod.list /etc/apt/sources.list.d/microsoft-prod.list</span>
<span class="prompt-unix">sudo chown root:root /etc/apt/trusted.gpg.d/microsoft.asc.gpg</span>
<span class="prompt-unix">sudo chown root:root /etc/apt/sources.list.d/microsoft-prod.list</span>
</pre>


<h3 class="h5">Install .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>

<pre><span class="prompt-unix">sudo apt-get update</span>
<span class="prompt-unix">sudo apt-get install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions debian8 hidden">

<h3 class="h5">Register Microsoft key and feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<pre><span class="prompt-unix">wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor &gt; microsoft.asc.gpg</span>
<span class="prompt-unix">sudo mv microsoft.asc.gpg /etc/apt/trusted.gpg.d/</span>
<span class="prompt-unix">wget -q https://packages.microsoft.com/config/debian/8/prod.list</span>
<span class="prompt-unix">sudo mv prod.list /etc/apt/sources.list.d/microsoft-prod.list</span>
<span class="prompt-unix">sudo chown root:root /etc/apt/trusted.gpg.d/microsoft.asc.gpg</span>
<span class="prompt-unix">sudo chown root:root /etc/apt/sources.list.d/microsoft-prod.list</span>

</pre>


<h3 class="h5">Install .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>

<pre><span class="prompt-unix">sudo apt-get update</span>
<span class="prompt-unix">sudo apt-get install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions fedora27 hidden">

<h3 class="h5">Add the dotnet product feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>
<pre><span class="prompt-unix">sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc</span>
<span class="prompt-unix">wget -q https://packages.microsoft.com/config/fedora/27/prod.repo</span>
<span class="prompt-unix">sudo mv prod.repo /etc/yum.repos.d/microsoft-prod.repo</span>
<span class="prompt-unix">sudo chown root:root /etc/yum.repos.d/microsoft-prod.repo</span>
</pre>

<h3 class="h5">Install the .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo dnf update</span>
<span class="prompt-unix">sudo dnf install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions fedora26 hidden">

<h3 class="h5">Add the dotnet product feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>
<pre><span class="prompt-unix">sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc</span>
<span class="prompt-unix">wget -q https://packages.microsoft.com/config/fedora/26/prod.repo</span>
<span class="prompt-unix">sudo mv prod.repo /etc/yum.repos.d/microsoft-prod.repo</span>
<span class="prompt-unix">sudo chown root:root /etc/yum.repos.d/microsoft-prod.repo</span>
</pre>

<h3 class="h5">Install the .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo dnf update</span>
<span class="prompt-unix">sudo dnf install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions fedora25 hidden">

<h3 class="h5">Add the dotnet product feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>

<h3 class="h5">Install the .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo dnf update</span>
<span class="prompt-unix">sudo dnf install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions centos hidden">

<h3 class="h5">Add the dotnet product feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>
<pre><span class="prompt-unix">sudo rpm -Uvh https://packages.microsoft.com/config/rhel/7/packages-microsoft-prod.rpm</span>
</pre>

<h3 class="h5">Install the .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo yum update</span>
<span class="prompt-unix">sudo yum install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions opensuse hidden">

<h3 class="h5">Add the dotnet product feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>
<pre><span class="prompt-unix">sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc</span>
<span class="prompt-unix">wget -q https://packages.microsoft.com/config/opensuse/42.2/prod.repo</span>
<span class="prompt-unix">sudo mv prod.repo /etc/zypp/repos.d/microsoft-prod.repo</span>
<span class="prompt-unix">sudo chown root:root /etc/zypp/repos.d/microsoft-prod.repo</span>
</pre>

<h3 class="h5">Install the .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo zypper update</span>
<span class="prompt-unix">sudo zypper install dotnet-sdk-2.1</span>
</pre>

</div>
<div class="instructions sles hidden">

<h3 class="h5">Add the dotnet product feed</h3>
<p>Before installing .NET, you'll need to register the Microsoft key, register the product repository, and install required dependencies. This only needs to be done once per machine.</p>
<p>Open a command prompt and run the following commands:</p>
<pre><span class="prompt-unix">sudo rpm -Uvh https://packages.microsoft.com/config/sles/12/packages-microsoft-prod.rpm</span>
</pre>

<h3 class="h5">Install the .NET SDK</h3>
<p>
    Update the products available for installation, then install the .NET SDK.
</p>
<p>
    In your command prompt, run the following commands:
</p>


<pre><span class="prompt-unix">sudo zypper update</span>
<span class="prompt-unix">sudo zypper install dotnet-sdk-2.1</span>
</pre>

</div>
</div>
<div class="os-toggle macos" style="display:none;">
    <p>
        <a onclick="recordDownload('.NET Core', 'dotnet-sdk-2.1.300-macos-x64-getstarted-installer')" href="https://download.microsoft.com/download/8/8/5/88544F33-836A-49A5-8B67-451C24709A8F/dotnet-sdk-2.1.300-osx-gs-x64.pkg" class="btn btn-primary">Download .NET SDK</a>
    </p>
</div>                        </li>
                        <li>
                            <h2 class="h3" id="create">Create your app</h2>

<p>Open a <strong>new</strong> command prompt and run the following commands:</p>
<div class="os-toggle windows" style="display:none;">
    <pre><code><span class="prompt-windows">dotnet new console -o myApp</span>
<span class="prompt-windows">cd myApp</span></code></pre>
</div>
<div class="os-toggle linux macos">
    <pre><code><span class="prompt-unix">dotnet new console -o myApp</span>
<span class="prompt-unix">cd myApp</span></code></pre>
</div>

<p>The <code>dotnet</code> command creates a <code>new</code> application of type <code>console</code> for you. The <code>-o</code> parameter creates a directory named <code>myApp</code> where your app is stored, and populates it with the required files. The <code>cd myApp</code> command puts you into the newly created app directory.</p>
<p>The main file in the <code>myApp</code> folder is&nbsp;<code>Program.cs</code>. By default, it already contains the necessary code to write "Hello World!" to the Console.</p>
<pre class="  language-csharp"><code class="  language-csharp"><span class="token keyword">using</span> System<span class="token punctuation">;</span>

<span class="token keyword">namespace</span> myApp
<span class="token punctuation">{</span>
    <span class="token keyword">class</span> <span class="token class-name">Program</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">static</span> <span class="token keyword">void</span> <span class="token function">Main</span><span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">[</span><span class="token punctuation">]</span> args<span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span><span class="token string">"Hello World!"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span></code></pre>
                        </li>
                        <li>
                            <h2 class="h3" id="run">Run your app</h2>

<p class="x-hidden-focus">In your command prompt, run the following command:</p>
<div class="os-toggle windows" style="display:none;">
    <pre><code><span class="prompt-windows">dotnet run</span></code></pre>
</div>
<div class="os-toggle linux macos">
    <pre><code><span class="prompt-unix">dotnet run</span></code></pre>
</div>
<p>Congratulations, you've built and run your first .NET app!</p>
                        </li>
                        <li>
                            <h2 class="h3" id="editor">Get an editor</h2>

<div class="os-toggle windows" style="display:none;">
    <p>Visual Studio is a fully-featured integrated development environment (IDE) for developing .NET apps on Windows.</p>
    <p><a class="btn btn-primary" target="_blank" onclick="recordDownload('Visual Studio', 'Visual Studio')" href="https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&amp;rel=15&amp;utm_medium=clickbutton&amp;utm_campaign=tailored_getStartDotNetCore&amp;rid=34357">Download .NET and Visual Studio</a></p>
</div>
<div class="os-toggle linux macos">
    <p>Visual Studio Code is a free, cross-platform code editor with support for .NET.</p>
    <p>
        <a class="btn btn-primary" target="_blank" onclick="recordDownload('Visual Studio', 'Visual Studio Code')" href="https://code.visualstudio.com/Download?wt.mc_id=DotNet_Home">Download Visual Studio Code</a>
    </p>
        <p>For full language support including smart code completion and debugging, get the C# extension for Visual Studio Code.</p>
        <p>
            <a class="btn btn-primary" target="_blank" href="https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp">Download the C# Extension</a>
        </p>
</div>                        </li>
                        <li>
                            <h2 class="h3" id="keep-learning">Keep learning</h2>
<p>Now that you've got the basics, you can keep learning with the .NET Quick Starts. In the first Quick Start you'll learn about collections.</p>
<p><a href="https://docs.microsoft.com/en-us/dotnet/csharp/quick-starts/arrays-and-collections" target="_blank" class="btn btn-default">Quick start: Collections</a></p>                        </li>
                </ol>