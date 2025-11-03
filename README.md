Download Link: https://assignmentchef.com/product/SOLVED-COMP9032-Lab-1-Microp

<p></p>
<p>
	<strong><span>COMP9032&nbsp;Lab&nbsp;1</span></strong> 
</p>
<p>
	<strong>Sept. 2025</strong> 
</p>

	<p>
		For this&nbsp;lab, you are required to work solo, and&nbsp;your work&nbsp;is&nbsp;assessed <b>individually</b>.
	</p>
	<p>
		1.&nbsp;Objectives
	</p>
	<p>
		In&nbsp;this&nbsp;lab, you&nbsp;will&nbsp;learn:
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AVR&nbsp;instructions, and
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;&nbsp;basic assembly&nbsp;programming.
	</p>
	<p>
		2.&nbsp;Programming Style.	</p>
	<p>
		The&nbsp;general&nbsp;practice,&nbsp;when&nbsp;you&nbsp;write&nbsp;an&nbsp;assembly&nbsp;program,&nbsp;is&nbsp;to&nbsp;maintain&nbsp;the&nbsp;readability&nbsp;and&nbsp;consistency of your code.&nbsp;For this&nbsp;reason, you are encouraged to adopt the following&nbsp;rules:
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;&nbsp;Starting each source code file with a&nbsp;heading that&nbsp;includes:
	</p>
	<p>
		o &nbsp;your name so that&nbsp;it&nbsp;is easy to&nbsp;see&nbsp;who&nbsp;is&nbsp;responsible for the file,&nbsp;the&nbsp;date&nbsp;of&nbsp;last&nbsp;modification and&nbsp;a version&nbsp;number, and
	</p>
	<p>
		o <b>a description of what the</b><b> </b><b>program does, possibly</b><b> </b><b>with</b><b> </b><b>a</b><b> </b><b>pseudo-code</b><b> </b><b>for a high-level</b><b> </b><b>abstraction.</b> 
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;&nbsp;Including&nbsp;appropriate&nbsp;comments&nbsp;that&nbsp;explain&nbsp;the&nbsp;“why",&nbsp;not&nbsp;just&nbsp;the <span>“</span>how"&nbsp;of&nbsp;the program throughout the source code.
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;&nbsp;Using a sensible&nbsp;layout for your code - to&nbsp;make&nbsp;it&nbsp;easy&nbsp;to&nbsp;see&nbsp;the&nbsp;code&nbsp;structure,&nbsp;instructions, and any&nbsp;labels.
	</p>
	<p>
		3. Tasks
	</p>
	<p>
		There are three tasks&nbsp;in this&nbsp;lab. Task&nbsp;1 will&nbsp;be assessed&nbsp;by your two&nbsp;lab&nbsp;tutors&nbsp;in&nbsp;Week&nbsp;2,&nbsp;and&nbsp;Tasks&nbsp;2&amp;3 will&nbsp;be&nbsp;assessed&nbsp;by&nbsp;both&nbsp;your&nbsp;peers&nbsp;and&nbsp;the&nbsp;tutors&nbsp;in&nbsp;Week&nbsp;3.
	</p>
	<p>
		<u>Task</u><u> </u><u>1</u> (30 marks, <b>due</b><b> </b><b>in</b><b> </b><b>your</b><b> </b><b>lab</b><b> </b><b>session</b><b> </b><b>in</b><b> </b><b>Week</b><b> </b><b>2</b>)
	</p>
	<p>
		1) &nbsp;&nbsp;Write an assembly&nbsp;program that&nbsp;converts&nbsp;a&nbsp;signed&nbsp;binary&nbsp;number from&nbsp;a&nbsp;register&nbsp;into&nbsp;its
	</p>
	<p>
		decimal representation and stores each character of the&nbsp;decimal&nbsp;string&nbsp;(including&nbsp;the&nbsp;sign)&nbsp;as&nbsp;its ASCII value&nbsp;in a sequence of registers. An example&nbsp;is&nbsp;shown&nbsp;in&nbsp;Figure&nbsp;1, where&nbsp;the <span>signed&nbsp;binary&nbsp;11111011&nbsp;in&nbsp;R3&nbsp;is&nbsp;converted&nbsp;into&nbsp;decimal&nbsp;-5 which&nbsp;is&nbsp;stored&nbsp;in&nbsp;the&nbsp;register&nbsp;pair R4:R5&nbsp;in&nbsp;the&nbsp;ASCII&nbsp;format&nbsp;(See&nbsp;the&nbsp;ASCII&nbsp;table&nbsp;given&nbsp;at&nbsp;the&nbsp;end&nbsp;of&nbsp;this&nbsp;document)&nbsp;.</span> 
	</p>
	<p>
		2) &nbsp;&nbsp;Assemble and simulate your program&nbsp;using&nbsp;Microchip&nbsp;Studio&nbsp;and&nbsp;demonstrate your work&nbsp;to&nbsp;your&nbsp;lab tutors.
	</p>

<p>
	 
</p>
<p>
	Figure&nbsp;1: Signed&nbsp;binary&nbsp;11111011&nbsp;is&nbsp;converted&nbsp;to&nbsp;decimal&nbsp;and&nbsp;stored&nbsp;in&nbsp;R4:R5&nbsp;in&nbsp;ASCII
</p>
<p>
	<u>Task</u><u> 2</u> (35 marks, <b>due</b><b> </b><b>in</b><b> </b><b>your</b><b> </b><b>lab</b><b> </b><b>session</b><b> </b><b>in</b><b> </b><b>Week</b><b> </b><b>3</b>)
</p>
<p>
	<u> </u> 
</p>
<p>
	1) &nbsp;&nbsp;Write an assembly&nbsp;program to calculate&nbsp;a<span>√</span>a &nbsp;, where&nbsp;a&nbsp;is&nbsp;a&nbsp;one-byte&nbsp;unsigned&nbsp;number&nbsp;and&nbsp;the&nbsp;result&nbsp;is&nbsp;rounded&nbsp;down&nbsp;to&nbsp;the&nbsp;nearest&nbsp;integer,&nbsp;e.g.&nbsp;5√5&nbsp;= &nbsp;11.18&nbsp;→ 11.
</p>
<p>
	2) &nbsp;&nbsp;Create a demo video that&nbsp;shows&nbsp;how&nbsp;you verify&nbsp;your&nbsp;design with&nbsp;a&nbsp;set&nbsp;of testing&nbsp;cases.
</p>
<p>
	<u>Task</u><u> 3</u> (35&nbsp;marks, <b>due</b><b> </b><b>your</b><b> </b><b>lab</b><b> </b><b>session</b><b> </b><b>in</b><b> </b><b>Week</b><b> </b><b>3</b>)
</p>
<p>
	1) &nbsp;&nbsp;The greatest common divisor&nbsp;(GCD)&nbsp;of two&nbsp;integers&nbsp;can&nbsp;be calculated&nbsp;in&nbsp;a way&nbsp;as&nbsp;given&nbsp;in&nbsp;a&nbsp;C-like&nbsp;pseudo code shown&nbsp;in&nbsp;Figure 2.&nbsp;Based on this calculation approach,&nbsp;write&nbsp;an&nbsp;assembly&nbsp;program to obtain the GCD of an array&nbsp;of 8-bit&nbsp;unsigned&nbsp;integers.&nbsp;The&nbsp;size&nbsp;of the&nbsp;array&nbsp;is&nbsp;less&nbsp;than&nbsp;16 and&nbsp;is stored&nbsp;in&nbsp;register&nbsp;R0. The elements of the array are&nbsp;stored&nbsp;consecutively&nbsp;from&nbsp;register&nbsp;R1&nbsp;up&nbsp;to&nbsp;R15. &nbsp;For&nbsp;this&nbsp;task, you&nbsp;are&nbsp;required&nbsp;to&nbsp;use&nbsp;macros&nbsp;to&nbsp;improve&nbsp;your&nbsp;code.
</p>
<p>
	The concept of macro&nbsp;is&nbsp;discussed&nbsp;in Week&nbsp;2.
</p>
<p>
	2) &nbsp;&nbsp;Create a demo video that&nbsp;clearly&nbsp;demonstrates&nbsp;the&nbsp;correctness&nbsp;of your&nbsp;design&nbsp;using three&nbsp;test cases with different array&nbsp;sizes
</p>
<p>
	 
</p>
<p>
	Figure&nbsp;2: Pseudo&nbsp;Code&nbsp;GCD
</p>
<p>
	NOTE:
</p>
<p>
	• &nbsp;&nbsp;&nbsp;To&nbsp;simplify&nbsp;testing,&nbsp;we&nbsp;assume&nbsp;the&nbsp;input&nbsp;values&nbsp;of all&nbsp;tasks&nbsp;can&nbsp;be&nbsp;manually&nbsp;set&nbsp;in&nbsp;the&nbsp;&nbsp;registers&nbsp;before execution (See explanation on&nbsp;page 5&nbsp;of&nbsp;Lab&nbsp;0&nbsp;on&nbsp;how&nbsp;to&nbsp;set&nbsp;a&nbsp;register&nbsp;value).
</p>
<p>
	• &nbsp;&nbsp;&nbsp;You&nbsp;can&nbsp;put your&nbsp;code for&nbsp;each&nbsp;task&nbsp;in&nbsp;the&nbsp;same&nbsp;project&nbsp;in&nbsp;Microchip&nbsp;Studio&nbsp;for this&nbsp;lab.&nbsp;Run the program for each task&nbsp;by setting&nbsp;it as&nbsp;the&nbsp;entry&nbsp;file, which&nbsp;has&nbsp;been&nbsp;explained&nbsp;in&nbsp;Lab&nbsp;0.
</p>
<p>
	• &nbsp;&nbsp;&nbsp;All your&nbsp;programs&nbsp;should <b>be</b><b> </b><b>wel</b><b>l</b><b> </b><b>commented</b><b> </b><b>on</b><b> </b><b>and</b><b> </b><b>easy</b><b> </b><b>to</b><b> </b><b>read</b>.
</p>
<p>
	•&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;peer&nbsp;assessment&nbsp;form&nbsp;for&nbsp;Tasks&nbsp;2 &amp;&nbsp;3 will&nbsp;be&nbsp;available&nbsp;in&nbsp;Week&nbsp;3.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com