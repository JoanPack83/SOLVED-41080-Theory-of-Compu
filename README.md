Download Link: https://assignmentchef.com/product/SOLVED-41080-Theory-of-Compu

<p></p>
<p>
	<strong><span>41080 Theory of Computing science</span></strong> 
</p>
<p>
	<strong><span>Assessment &nbsp;Task &nbsp;&nbsp;1-Individual&nbsp;&nbsp;Programming</span></strong> 
</p>
<p>
	<strong><span>Assignment [Code]</span></strong>
</p>
<p>
	<b>Format: </b>Program&nbsp;and&nbsp;short&nbsp;Report
</p>
<p>
	<b>Length: </b>&lt;500 Lines of code,3-4 pages for the report
</p>
<p>
	<b>Submission:</b><b> </b>Electronic via&nbsp;Ed.If you&nbsp;do&nbsp;not&nbsp;do&nbsp;the&nbsp;programming&nbsp;in&nbsp;Ed,make&nbsp;sure you&nbsp;upload&nbsp;and&nbsp;click&nbsp;the&nbsp;"mark"button.
</p>
<p>
	<b>Weighting: </b>20%
</p>
<p>
	<b>Type: </b>Individual
</p>
<p>
	<b>Preamble</b> 
</p>
<p>
	Finite&nbsp;automata&nbsp;are&nbsp;amongst the&nbsp;simplest&nbsp;useful&nbsp;computational&nbsp;models.Despite&nbsp;their&nbsp;limited&nbsp;power,&nbsp;many&nbsp;automated tasks&nbsp;can&nbsp;be&nbsp;understood&nbsp;as finite&nbsp;automaton&nbsp;operations—or&nbsp;more&nbsp;precisely,finite&nbsp;&nbsp;state transducers that&nbsp;produce&nbsp;output&nbsp;beyond&nbsp;simple&nbsp;accept/reject&nbsp;decisions.Event-driven&nbsp;systems&nbsp;(such&nbsp;as&nbsp;GUl&nbsp;event&nbsp;loops)are&nbsp;naturally&nbsp;expressed&nbsp;as&nbsp;finite&nbsp;automata,and&nbsp;digital&nbsp;electronics components often&nbsp;implement finite automata&nbsp;in&nbsp;hardware.
</p>
<p>
	Lexical&nbsp;analysis&nbsp;presents&nbsp;a&nbsp;particularly&nbsp;important&nbsp;application.Whether&nbsp;in&nbsp;compiler&nbsp;design,data&nbsp;processing,or&nbsp;natural&nbsp;language&nbsp;processing,lexical&nbsp;analysers&nbsp;typically&nbsp;use&nbsp;finite&nbsp;automata&nbsp;to&nbsp;recognise token&nbsp;patterns&nbsp;in&nbsp;input streams.
</p>
<p>
	This&nbsp;assignment&nbsp;introduces&nbsp;finite&nbsp;automata&nbsp;through&nbsp;practical&nbsp;implementation:you&nbsp;willbuild&nbsp;a&nbsp;lexical&nbsp;analyser for arithmetic expressions&nbsp;using finite&nbsp;automaton&nbsp;principles.
</p>
<p>
	<b>Your Task</b> 
</p>
<p>
	This&nbsp;assignment&nbsp;consists&nbsp;in&nbsp;two&nbsp;components,a&nbsp;program&nbsp;and&nbsp;a&nbsp;report.
</p>
<p>
	<b>The</b><b> </b><b>Program(Weighting:70%)</b> 
</p>
<p>
	You will implement a deterministic finite automaton that&nbsp;reads an&nbsp;arithmetic&nbsp;expression&nbsp;character-by-&nbsp;character and&nbsp;produces a sequence of tokens&nbsp;representing&nbsp;numbers&nbsp;and&nbsp;operators.Your&nbsp;program&nbsp;must&nbsp;explicitly&nbsp;represent state&nbsp;and&nbsp;process&nbsp;input&nbsp;one&nbsp;character at&nbsp;a time,following the&nbsp;finite automaton&nbsp;model.
</p>
<p>
	The one&nbsp;permitted exception to the strict automaton&nbsp;model&nbsp;is&nbsp;maintaining&nbsp;a&nbsp;buffer to&nbsp;collect&nbsp;digits&nbsp;whilst&nbsp;building&nbsp;number tokens,as this&nbsp;is&nbsp;necessary for&nbsp;practical&nbsp;implementation.
</p>
<p>
	<b>Number</b><b> </b><b>Format:</b> 
</p>
<p>
	<span>·A</span> string&nbsp;of&nbsp;digits,optionally&nbsp;followed&nbsp;by&nbsp;a&nbsp;decimal&nbsp;point&nbsp;and&nbsp;a&nbsp;non-empty&nbsp;string&nbsp;of&nbsp;digits
</p>
<p>
	<span>·If</span> a&nbsp;decimal&nbsp;point&nbsp;is&nbsp;present,the&nbsp;digits&nbsp;before&nbsp;it&nbsp;must&nbsp;be&nbsp;"0"only
</p>
<p>
	<span>·Numbers</span> starting&nbsp;with&nbsp;"O"are&nbsp;either&nbsp;just&nbsp;"0"or&nbsp;"0.[digits]"
</p>
<p>
	<b>Expression</b><b> </b><b>Format:</b> 
</p>
<p>
	<span>·A</span> valid&nbsp;number&nbsp;is&nbsp;a&nbsp;valid&nbsp;expression
</p>
<p>
	<span>·Any</span> valid&nbsp;expression,followed&nbsp;by&nbsp;an&nbsp;operator,followed&nbsp;by&nbsp;a&nbsp;valid&nbsp;number
</p>
<p>
	·Operators:&nbsp;&nbsp;&nbsp;&nbsp;+, -, *, /
</p>
<p>
	·Whitespace&nbsp;is&nbsp;permitted&nbsp;only&nbsp;between&nbsp;numbers&nbsp;and&nbsp;operators <b>Error</b><b> </b><b>Handling: </b>Your program&nbsp;must detect and report:
</p>
<p>
	<span>·Malformed</span> numbers
</p>
<p>
	<span>·Invalid</span> expression structure
</p>
<p align="justify">
	<b>Implementation:</b><b> </b>Use&nbsp;the&nbsp;provided&nbsp;skeleton&nbsp;code&nbsp;in&nbsp;Java, Python, C++, Ruby, Rust&nbsp;or&nbsp;Haskell. The <u>analyse</u> method should take a string and&nbsp;return a&nbsp;list&nbsp;of <u>Token</u> s. Alternative&nbsp;languages&nbsp;require&nbsp;prior approval from&nbsp;the&nbsp;subject&nbsp;coordinator
</p>
<p>
	<b>Reflection:</b> 
</p>
<p>
	·What&nbsp;challenges&nbsp;or&nbsp;limitations&nbsp;did&nbsp;you&nbsp;encounter&nbsp;when&nbsp;translating&nbsp;theoretical&nbsp;concepts&nbsp;into&nbsp;working code?
</p>
<p>
	·How&nbsp;do&nbsp;the&nbsp;practical&nbsp;requirements&nbsp;(such&nbsp;as&nbsp;token&nbsp;generation)extend&nbsp;beyond&nbsp;pure&nbsp;automaton&nbsp;theory?
</p>
<p>
	<b>Marking</b> 
</p>
<p>
	Program&nbsp;marking&nbsp;is&nbsp;based&nbsp;on&nbsp;automated&nbsp;unit tests.Example tests will&nbsp;be&nbsp;provided,and you&nbsp;can&nbsp;run&nbsp;the&nbsp;full&nbsp;test&nbsp;suite&nbsp;by&nbsp;clicking&nbsp;the&nbsp;"Mark"button,which&nbsp;also&nbsp;registers&nbsp;your&nbsp;submission.
</p>
<p>
	<strong>Critical Requirement:</strong> Your&nbsp;program&nbsp;must&nbsp;use&nbsp;an&nbsp;automaton-based&nbsp;approach(with&nbsp;only the permitted&nbsp;number&nbsp;buffer exception).Programs that&nbsp;do&nbsp;not follow the&nbsp;finite&nbsp;automaton&nbsp;model&nbsp;will&nbsp;receive zero&nbsp;marks&nbsp;regardless of functional correctness.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com