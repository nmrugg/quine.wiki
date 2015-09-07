_Originally posted [here](http://nmrugg.wordpress.com/2014/01/18/the-king-of-quines/)._

I was reading a [speech](http://cm.bell-labs.com/who/ken/trust.html) by Ken Thompson yesterday, and I was reminded about [quines](https://en.wikipedia.org/wiki/Quine_%28computing%29). I had heard of quines before, but I had never attempted to write one myself. I liked the way he put it:

> In college, before video games, we would amuse ourselves by posing programming exercises. One of the favorites was to write the shortest self-reproducing program. [...] If you have never done this, I urge you to try it on your own. The discovery of how to do it is a revelation that far surpasses any benefit obtained by being told how to do it.

I thought it would be a fun learning experience, so I set out to write the shortest quine in JavaScript (and node.js in particular). And I think I succeeded, so thought I would post it here for [hackish amusement](http://www.nyx.org/~gthompso/quine.htm).

If you&#8217;ve never written a quine before, you owe it to yourself to stop now and try. Like Ken said, it&#8217;s better to discover how yourself.

I quickly came up with this simple quine:

<pre><span style="color:#000000;">(</span><span style="color:#092588;">function</span><span style="color:#000000;"> a()</span>
<span style="color:#000000;">{</span>
<span style="color:#000000;">    console.</span><span style="color:#dba716;">log</span><span style="color:#000000;">(</span><span style="color:#a20000;">"("</span><span style="color:#000000;"> + a.</span><span style="color:#800000;">toString</span><span style="color:#000000;">() + </span><span style="color:#a20000;">"())"</span><span style="color:#000000;">);</span>
<span style="color:#000000;">}())</span>

</pre>

Obviously, this can be improved upon to this:

<pre><span style="color:#000000;">(</span><span style="color:#092588;">function</span><span style="color:#000000;"> a(){console.</span><span style="color:#dba716;">log</span><span style="color:#000000;">(</span><span style="color:#a20000;">"("</span><span style="color:#000000;">+a.</span><span style="color:#800000;">toString</span><span style="color:#000000;">()+</span><span style="color:#a20000;">"())"</span><span style="color:#000000;">)}())</span>

</pre>

After some searching, I [discovered](http://www.2ality.com/2012/09/javascript-quine.html) it could be shortened slightly to something like this:

<pre><span style="color:#000000;">+</span><span style="color:#092588;">function</span><span style="color:#000000;"> a(){console.</span><span style="color:#dba716;">log</span><span style="color:#000000;">(</span><span style="color:#a20000;">"+"</span><span style="color:#000000;">+a.</span><span style="color:#800000;">toString</span><span style="color:#000000;">()+</span><span style="color:#a20000;">"()"</span><span style="color:#000000;">)}()</span>

</pre>

However, I wasn&#8217;t satisfied. That&#8217;s a whole 52 bytes, and look at all those long keywords like `function` and `console`. Clearly, I&#8217;m going about this the wrong way.<sup>1</sup>

Then I had an idea, but I couldn&#8217;t quite get it to work. But in bed late last night, it came to me (sometimes I think God programs for me in my sleep). It took some time to get it just right, but it works&#8230;with some caveats.

First, it only works in node.js on *nix systems, like Linux and OS X. Second, it has to have a specific, and rather odd, name and path. Third, by default, it prints it&#8217;s source code to `stderr` instead of `stdout`, so you may have to run it just right.

So, here it is, my 21 byte JavaScript quine:

<pre>

<span style="color:#555555;">/**/</span><span style="color:#004b00;">a:</span>3
<span style="color:#092588;">throw</span> 0
<span style="color:#000000;">^</span>
<span style="color:#000000;">0</span>

</pre>

It&#8217;s so ugly it&#8217;s beautiful. And yes, there&#8217;s a line break before and after.

If you don't understand what's going on, let me explain. Instead of writing a function that prints itself, I wrote some code that throws an error and mimics the error message. And even though it throws an error, the entire program is perfectly valid JavaScript.

However, like I said, it needs to be in a specific path. For this to work, you have to create a folder in the root directory called `**`. The file then needs to be inside `/**` and named `a`. (Did I mention you need root privileges?)

Simply running the program from the command line will display the source code, but if you want to get it to send the source to `stdout`, you need to run it like this:

<pre>node /**/a 2&gt;&amp;1</pre>

So if you want to confirm that this quine really works, you can just run the following:

<pre>node /**/a &gt; /**/out 2&gt;&amp;1
diff -s /**/a /**/out</pre>

It should reply with `Files /**/a and /**/out are identical`.

And if you&#8217;re wondering why `a:3` is valid JavaScript code, it&#8217;s because `a:` is a `label`, and `3` is merely a `number` primitive that JavaScript simply evaluates to it&#8217;s value. The `caret` (`^`) and final `0` are also valid; since line breaks are ignored, the code becomes `0^0`, which is simply an `XOR` bitwise operation that does absolutely nothing.

So, what do you think? Can you shorten it further?

I was first going for `//a:3` but couldn&#8217;t get that to work. Could you do something with a regular expression? `/a/;a:3` works too but doesn&#8217;t save you anything.

<blockquote><sup>1</sup> Yes, I know you can make it <a href="https://github.com/nmrugg/quine/blob/master/others/introspective.js">a little shorter</a>, but not short enought.</blockquote>