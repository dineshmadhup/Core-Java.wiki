&nbsp;
<h2>Title: How to use QAPlug with IntelliJ IDEA Java IDE to ANALYZE Java Code</h2>
<h4>Author: Dinesh Madhup</h4>
<h4>December 17, 2016</h4>
<br>

<h3>QAPlug: </h3>
<p>
Dealing with QAPlug for Java code, We learn three tools together which is <b>checkstyle</b>, <b>FindBugs</b> and <b>PMD</b>.
<b>Checkstyle:</b> Using this tool, your code is constantly inspected for coding standard deviations.
<b>FindBugs:</b> It is open source tool available to detect bugs in code and provide you suggestions for fix.
<b>PMD:</b> It is open source tool available to analyze the source code.
</p>
<br>
<h4>Without any further wait, lets make developers like us life easier. Lets Proceed...</h4>

<br>

<h2>Step by Step instructions:</h2>
<hr>

<h4>Step:1</h4>
<p>Open your pre-installed IntelliJ IDEA IDE then press CMD + Shift + A (For MAC) or Ctrl + Shift + A (For Windows) and hit enter. Type settings in "Enter Action: " box and hit enter again as shown in below diagram.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-1-300x274.png" alt="qaplug-1" width="300" height="274" class="aligncenter size-medium wp-image-322" />

<h4>Step:2</h4>
<p>After you hit in step-1, you will see following window In Plugins search box, type QAPLUG and hit Enter.If you see No plugins found as in below diagram, just click "Search in repositories" as shown in below screen capture. </p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-2-300x253.png" alt="qaplug-2" width="300" height="253" class="aligncenter size-medium wp-image-324" />

<h4>Step:3</h4>
<p>In this step, you can the list of plugins in which you click Install button one by one. You can ignore QAPlug-Hammurapi, which is not our topic of interest.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-3-1024x563.png" alt="qaplug-3" width="1024" height="563" class="aligncenter size-large wp-image-325" />

<p>As soon as you finish to install QAPlug, you select next, for example QAPlug-Checkstyle and Install. And So on...</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-4-1024x586.png" alt="qaplug-4" width="1024" height="586" class="aligncenter size-large wp-image-328" />

<h4> After you finish all four required plugins. Hit restart IntelliJ IDEA IDE. And you are done.</h4>
<br>

<h2>Analyzing the Code with QAPlug</h2>
<p>Open your project which you would like to analyze. Right click your project and select ANALYZE => ANALYZE CODE </p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-5-300x242.png" alt="qaplug-5" width="300" height="242" class="aligncenter size-medium wp-image-331" />

<h2>Select your project</h4>
<p>In this step, its your choice to select the project you would like to test. I recommend you to select "whole project".</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-6-300x269.png" alt="qaplug-6" width="300" height="269" class="aligncenter size-medium wp-image-337" />
<br>

<h3>Result: </h3>
<p>You will see the output after analyzing your complete code.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-7-1024x550.png" alt="qaplug-7" width="1024" height="550" class="aligncenter size-large wp-image-338" />

<br>

<p>If you see the analysis result on right side:
<b>Problem found: 1<b>
FindBugs: 0
Checkstyle: 1
PMD: 0
</p>
<h3>Let me show you how to fix this Reliability issue. </h3>
<p>The warning message is: Method 'home' is not designed for extension - needs to be abstract, final or empty. Let me make home method final and run the test again.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-8-1024x497.png" alt="qaplug-8" width="1024" height="497" class="aligncenter size-large wp-image-340" />

<h3>Result after final keyword: </h3>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/QAPLUG-9-1024x481.png" alt="qaplug-9" width="1024" height="481" class="aligncenter size-large wp-image-342" />
<br>
<p>You see...there is no problems at all now.
Thank you QAPlug for making our life easier.
Thank you.
</p>
