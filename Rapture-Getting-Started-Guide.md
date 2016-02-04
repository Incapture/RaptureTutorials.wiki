<ac:layout><ac:layout-section ac:type="single"><ac:layout-cell>
<h1><span style="color: rgb(0,0,0);">&nbsp;</span></h1>
<hr />
<h1>Introduction to your Rapture Information Manager</h1>
<p><span style="color: rgb(0,0,0);">This guide will introduce you to the Rapture Information Manager (RIM) application which is running on a cloud-based Rapture instance. &nbsp;The RIM is one part of Rapture Data &ndash; the data-lifecycle manager built on Rapture.&nbsp;&nbsp;You can interact with Rapture through the web interface, or though exposed APIs.</span></p>
<p><span style="color: rgb(0,0,0);">This guide will introduce you to the basic interactions with Rapture, and walk you through the Capture, Curate, Search and Distribute steps that the RIM supports. <span style="color: rgb(0,0,0);">To help you get started, sample data has been pre-loaded to your Rapture instance.&nbsp;</span></span></p>
<p><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">&nbsp;</span>Looking ahead, we intend to extend capabilities of the RIM to support additional functionality within each of these steps.&nbsp;</span></p>
<p><strong>Who is this for?</strong>&nbsp;</p>
<p><span><span>Retrieving data and making it available for subsequent access is a common data processing problem across industries.&nbsp;<span><span>The Data Lifecycle Manager built on Rapture makes this easy to achieve in a consistent, robust and visible way. This product will be of interest to users across various domains who are tasked with managing complex data in a controlled and audited manner.&nbsp;</span></span></span></span></p>
<p><span><span><span><span><strong>What are the goals of this Intro?&nbsp;</strong></span></span></span></span></p>
<ul style="list-style-type: square;">
<li>Develop an understanding of certain key concepts in Rapture, the underlying platform which powers the RIM application</li>
<li>Load and transform datasets in your RIM application; learn how to perform these operations in a few different ways:&nbsp;
<ul style="list-style-type: square;">
<li>Server-side Reflex, a powerful scripting language</li>
<li>Client-side Java API calls</li>
<li>Client-side Python API calls<strong style="line-height: 1.42857;"><br /></strong></li></ul></li></ul>
<p><strong style="line-height: 1.42857;">Additional Information</strong></p>
<p>For further reading on the underlying Rapture platform, please check out additional resources on our <a href="https://incapture.atlassian.net/wiki/display/PUB/Public">Public Wiki</a>.</p>
<p>For sales or other general inquiries, please contact sales@incapturetechnologies.com.</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<hr />
<h1><span>What is in your Rapture instance?</span></h1>
<ul>
<li><strong style="line-height: 1.42857;"><span style="color: rgb(0,0,0);">Rapture Information Manager</span></strong></li></ul>
<ul>
<li style="list-style-type: none;background-image: none;">
<ul>
<li>
<p class="_mce_tagged_br">Web-based user interface&nbsp;</p></li>
<li>
<p class="_mce_tagged_br">Basic CRUD operations on Rapture managed data (Documents, Series, Blobs)</p></li>
<li>
<p class="_mce_tagged_br">Reflex REPL (Rapture's server and client side scripting language)</p></li></ul></li>
<li>
<p><strong><span style="color: rgb(0,0,0);">Core Rapture API</span></strong></p>
<ul>
<li>Cloud-based instances of the Rapture API server</li>
<li>File based repositories: Document,&nbsp;Series, Blob, Sheet &nbsp;&nbsp;</li></ul></li></ul></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<hr />
<h1>Let's get started</h1>
<ol>
<li>
<p><span style="color: rgb(51,51,51);font-size: 14.0px;line-height: 1.42857;">Sign up (link to Etienne)</span></p></li>
<li>
<p><span style="color: rgb(51,51,51);">Receive email with URL, User, Pass</span></p></li>
<li>
<p><span><span style="color: rgb(0,0,0);">Login</span></span></p></li></ol>
<p>&nbsp;</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<hr />
<h1>Getting to know Rapture</h1>
<h3><span style="color: rgb(0,0,0);">Using Rapture Web to see Apps</span></h3>
<p><span style="color: rgb(0,0,0);">Browse to rapture using the link in the email provided.</span></p>
<p><span style="color: rgb(0,0,0);">Login using the login provided in the email provided.</span></p>
<p>&nbsp;</p><ac:structured-macro ac:macro-id="94eacc7d-ba70-4588-b158-e38778f6e31a" ac:name="info" ac:schema-version="1"><ac:parameter ac:name="title">Default Login</ac:parameter><ac:rich-text-body>
<pre>Username: { as you selected }</pre>
<pre>Password: { temporary password from email }</pre></ac:rich-text-body></ac:structured-macro></ac:layout-cell><ac:layout-cell>
<hr />
<p><ac:image><ri:attachment ri:filename="image2016-2-4 13:31:41.png" /></ac:image></p>
<p>&nbsp;</p>
<p>&nbsp;</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<hr />
<h3>Using Rapture Web to browse Data</h3>
<p><span style="color: rgb(0,0,0);">When you open RCM you will be presented with a list of all&nbsp;<strong>Repositories</strong>&nbsp;which hold all&nbsp;<em>Data</em>&nbsp;in&nbsp;<em>Rapture</em>.&nbsp;</span></p>
<p>As you browse this data, keep in mind a few key concepts.&nbsp;</p>
<p><strong>Repository</strong>: A<span style="color: rgb(49,49,63);">&nbsp;place to store information. A repository has a name (unique in a given Rapture instance) and an underlying implementation. The idea is that application developers interact with a repository using a consistent API and Rapture takes care of the details of how to manage the information in the underlying implementation. The&nbsp;</span><em>implementation</em><span style="color: rgb(49,49,63);">&nbsp;in this case refers to a database system and the systems supported currently cover a wide range of technologies from traditional relational databases to the newer &ldquo;distributed key-value stores&rdquo;.</span>&nbsp;There are a few major types of repositories:&nbsp;</p></ac:layout-cell><ac:layout-cell>
<hr />
<p><ac:image><ri:attachment ri:filename="image2016-2-4 13:37:6.png" /></ac:image></p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<p><strong>Document Repository</strong>: U<span style="color: rgb(49,49,63);">sed to store structured data indexed by a unique text key;&nbsp;</span><span>usually formatted as a JSON structure.&nbsp;</span>In this trial product, the document repository is implemented on MongoDB running on Amazon EC2.&nbsp;</p></ac:layout-cell><ac:layout-cell>
<p><ac:image><ri:attachment ri:filename="image2016-2-4 13:37:41.png" /></ac:image></p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<p><strong>Blob Repository</strong>: B<span>inary data without any other classifications. It is useful for storing items such as images or PDF data.</span></p></ac:layout-cell><ac:layout-cell>
<p>&nbsp;TBD</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<p><strong>Series Repository</strong>: A<span>&nbsp;keyed list of data points. In most applications, the key is a timestamp, and therefore the series represents how the data changes with time. The data points within a series can be simple types, such as numbers, or they can be data structures.&nbsp;</span></p></ac:layout-cell><ac:layout-cell>
<p>TBD</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<hr />
<h1>Your First Project</h1></ac:layout-cell><ac:layout-cell>
<hr />
<p>&nbsp;</p><ac:structured-macro ac:macro-id="6ef462f6-0d17-4f06-b8fb-4b62877741a4" ac:name="note" ac:schema-version="1"><ac:rich-text-body>
<p>Before beginning this demonstration of Rapture it is expected that your environment satisfies the following pre-requisites</p>
<ol>
<li>git (<a href="https://git-scm.com/downloads">https://git-scm.com/downloads</a>)</li>
<li>Java 8 (or later) runtime is installed and accessible</li>
<li>Python 2.7.10 (or later) is installed with the following python modules installed:
<ol>
<li>requests (<a href="https://pypi.python.org/pypi/requests">https://pypi.python.org/pypi/requests</a>)</li>
<li>numpy (<a href="https://pypi.python.org/pypi/numpy">https://pypi.python.org/pypi/numpy</a>)</li></ol></li></ol></ac:rich-text-body></ac:structured-macro></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<hr />
<p><strong>Download Files</strong></p></ac:layout-cell><ac:layout-cell>
<hr />
<p>TBD:</p>
<p>git pull incapture/rapturedemo or something.</p>
<p>&nbsp;</p>
<p>&nbsp;</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<hr />
<p>Create new Repo</p>
<p>&nbsp;</p>
<ol>
<li>Blob / Mongo</li>
<li>Doc &nbsp;/ Redis</li>
<li>Series / Cassandra</li></ol></ac:layout-cell><ac:layout-cell>
<hr />
<p><ac:image><ri:attachment ri:filename="image2016-2-4 13:42:46.png" /></ac:image><ac:image><ri:attachment ri:filename="image2016-2-4 13:40:21.png" /></ac:image></p>
<p>&nbsp; &nbsp; &nbsp;</p>
<p>For the Tutorial:</p>
<p>Blob: Mongo: turtorialBlob</p>
<p>Doc: Mongo: tutorialDoc</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<hr />
<p><u><strong>Language guides</strong></u></p>
<p>&nbsp;</p>
<p style="text-align: left;">Run upload script to load CSV into Blob</p>
<p style="text-align: left;">Run translate script to create Doc</p>
<div><span>Run analyze script to create/update Series</span></div>
<div><span><span>Run report script to create and view the report</span></span></div></ac:layout-cell><ac:layout-cell>
<hr />
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<th>Reflex/UI Instructions</th>
<th>Python Instructions</th>
<th>JAVA Instructions</th></tr>
<tr>
<td><ac:link><ri:page ri:content-title="Rapture Getting Started: REFLEX" ri:space-key="PDT" /></ac:link></td>
<td>
<p><ac:link><ri:page ri:content-title="Rapture Getting Started: Python" ri:space-key="PDT" /></ac:link></p></td>
<td><ac:link><ri:page ri:content-title="Rapture Getting Started: JAVA" ri:space-key="PDT" /></ac:link></td></tr>
<tr>
<td>
<pre>&nbsp;</pre></td>
<td>&nbsp;</td>
<td>&nbsp;</td></tr></tbody></table></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="two_left_sidebar"><ac:layout-cell>
<p><u><strong>Optional: Reset Data</strong></u></p></ac:layout-cell><ac:layout-cell>
<p>Steps to delete the added data so tutorials can be run from the beginning:</p>
<ol>
<li>
<p>Copy the following Reflex script code into the Reflex Repl screen. &nbsp;The Reflex Repl screen can be accessed by clicking the &quot;&gt;__&quot; icon in the top upper left of the RIM web-application (3 icons from the left).</p><ac:structured-macro ac:macro-id="9aef8104-c589-4492-94b9-a2b23dbdc0b9" ac:name="code" ac:schema-version="1"><ac:plain-text-body><![CDATA[// This is a reflex script that will clean up the extra data that is added by the tutorial scripts in
// the Getting Started guide.  It deletes from series, docs, and blobs.

// start date for the series column which we will be deleting from
startDateInclusive = "20141028";

// get a map from uri to RaptureFolderInfo object
uris = #series.listSeriesByUriPrefix("series://datacapture/HIST/Provider_1a", 3);
// convert it so we can access its fields
uriMap = fromjson(json(uris));
for k in keys(uriMap) do
    v = uriMap[k];
    // if its a folder, we skip it
    if v['folder'] == false do
        println("Cleaning series: " + k);
        // get the points after a starting point
        pts = #series.getPointsAfter(k, startDateInclusive, 10000);
        columnsToRemove = [];
        for pt in pts do
            ptMap = fromjson(json(pt));
            columnsToRemove += ptMap['column'];
        end
        // finally delete the series points using our list of column keys
        #series.deletePointsFromSeriesByPointKey(k, columnsToRemove);
    end
end

// delete the doc repo
#doc.deleteDocRepo("document://tutorialDoc");
// delete the blob repo
#blob.deleteBlobRepo("blob://turtorialBlob");
 
println("Done!");]]></ac:plain-text-body></ac:structured-macro></li></ol>
<p>2. Click return and everything will be reset back to its original starting point before the tutorials were run.</p></ac:layout-cell></ac:layout-section><ac:layout-section ac:type="single"><ac:layout-cell>
<div class="page" title="Page 6">
<div class="layoutArea">
<div class="column">
<p><span>Reflex is a scripting language developed at Incapture Technologies. It is designed for performing cloud-based data manipulation. Reflex takes very little resource overhead, and therefore handles the data interactions more efficiently than JRuby, Jython, or any other standard scripting tool. We will demonstrate how to perform various operations using Reflex; for those interested in learning more, please check out the <ac:link><ri:attachment ri:filename="Reflex Language Reference_v1pt10.pdf" /><ac:plain-text-link-body><![CDATA[Reflex Language Reference]]></ac:plain-text-link-body></ac:link>. &nbsp;</span></p></div></div></div></ac:layout-cell></ac:layout-section></ac:layout>