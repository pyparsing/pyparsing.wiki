The previous website for pyparsing was hosted on the Wikispaces free wiki. This page replicates content archived from that site.

[2006-05-17 08:01:32 - knguyen - Grammar Suggestion](Wikispaces-Content#2006-05-17-080132---knguyen---grammar-suggestion)  
[2006-05-31 00:26:48 - ideefixe - Parse actions return values](Wikispaces-Content#2006-05-31-002648---ideefixe---parse-actions-return-values)  
[2006-06-04 02:51:18 - prologic - Wiki Parser](Wikispaces-Content#2006-06-04-025118---prologic---wiki-parser)  
[2006-06-16 05:22:10 - peter21081944 - Exceptions](Wikispaces-Content#2006-06-16-052210---peter21081944---exceptions)  
[2006-07-19 10:29:15 - lenx - bug report: wrong pos when strings contain '\t'](Wikispaces-Content#2006-07-19-102915---lenx---bug-report-wrong-pos-when-strings-contain-\t)  


---
## 2006-05-17 08:01:32 - knguyen - Grammar Suggestion
I am trying to come up with a grammar that describes the following:



record = f1,f2,...,fn END_RECORD

All the fi has to be in that order.

Any fi can be absent (e.g. f1,,f3,f4,,f6 END_RECORD)

Number of fi's can vary. For example, the following are allowed:

f1,f2 END_RECORD

f1,f2,,f4,,f6 END_RECORD



Any suggestions?



Thanks,

Khoa

#### 2006-05-18 21:45:28 - ptmcg
In the discussion on c.l.py, you indicated that not all fi's are created equal, that each has a different matching expression.  You might try building up a list of expressions and then construct an And with the list.  Something like:



f1 = (whatever this matches, for instance, if f1 is an integer:

f1 = Word(nums).setResultsName('F1')

f2 = ...

f3 = ...

...



expr = And( [ Optional(',') + Optional(f) for f in (f1,f2,f3,f4,f5,f6) ] ) + 'END_RECORD'



Use setResultsName to help keep track of which items have been included in the input list.



-- Paul

---
## 2006-05-31 00:26:48 - ideefixe - Parse actions return values
Hi!



First of all, thank you for your cute and witty pyparsing module. I'm using it to parse the output of fluid (fltk) designer.



During parsing I have to turn lists of paired tokens (eg 'name1 val1 name2 val2 name3 val3') into python dicts. So some of my grammar rules are stuff like:



prop = name + val

props = ZeroOrMore(prop)

props.setParseAction(lambda s,l,t: dict(t.asList()))

props.setResultsName('properties')



(here I'm using dict(iter_of_pairs) to build the dict)



When trying to parse properties using these rules an exception is thrown. That's because of pyparsing trying to index a dict (line 215 in version 1.4.2):



try:

self[name] = toklist[0]

except TypeError:

self[name] = toklist



The raised exception is KeyError instead of TypeError, so it's not catched by the except clause.



Anyway, I'm not sure about what a parse action is expected to return. Since I'm implementing the action as a lambda, I'm not able to modify the received ParseResults; so I must return something. I guess a returned list would be handled by pyparsing just as if it were a ParseResults. From the examples, it's crystal clear that simple scalars (as floats or ints) would be taken as 'atomic' results. But what about returning tuples, dicts or other indexable objects? Should these be avoided? Should I rewrite the action as:



props.setParseAction(lambda s,l,t: [dict(t.asList())])



?



Could you clarify the above in the reference documentation? I think the doc is a bit vague in this respect as of today.



Thank you in advance.

Regards,

Carlos

#### 2006-05-31 01:23:53 - ideefixe
It's me again.



Just to make it a bit more juicy, a couple of troublesome cases follow:



1) returning a tuple from a parse action. Pyparsing moans when:



  if isinstance(tokens,tuple):

     tokens = tokens[1]

     warnings.warn('Returning loc from parse actions is deprecated...')



2) returning a dict from a parse action. It's just the case described on my previous post. Pyparsing groans when trying to index the dict, which leads to piteux failure announced by the raising of a KeyError exception.



So I'm stucked here. I need to return both tuples and dicts. Perhaps it would be better to handle every returned object as a 'scalar', despite of its type and/or sequence/map protocol implementation, wouldn't it?



Nevertheless I'd like to get this right just for now, even if by means of an eye-injuring patch. Could you help me?



Thank you again.

Best regards.
#### 2006-05-31 04:36:19 - ideefixe
I've written a patch to allow the creation of ParseResults from common python objects (as tuples or dicts) avoiding the problems described above.



I tried to be the less intrusive I could. Briefly, any python object is handled as an scalar (ie. single-token) by ParseResults, being lists the only exception. If you pass a list, its items would become the tokens in <u>toklist. How do you pass a list as a single-token then? You wrap it inside a OneToken (more on this in a minute).





    
    <span class="kw1">class</span> OneToken<span class="br0">&#40;</span><span class="kw2">tuple</span><span class="br0">&#41;</span>:
        <span class="kw1">def</span> <span class="kw4">__new__</span><span class="br0">&#40;</span>cls<span class="sy0">,</span> tok<span class="sy0">,</span> off <span class="sy0">=</span> <span class="nu0">0</span><span class="br0">&#41;</span>:
            <span class="kw1">return</span> <span class="kw2">tuple</span>.<span class="kw4">__new__</span><span class="br0">&#40;</span>cls<span class="sy0">,</span> <span class="br0">&#40;</span>tok<span class="sy0">,</span> off<span class="br0">&#41;</span><span class="br0">&#41;</span>
    
    <span class="kw1">class</span> ParseResults:
        <span class="kw1">def</span> <span class="kw4">__init__</span><span class="br0">&#40;</span><span class="kw2">self</span><span class="sy0">,</span> toklist<span class="sy0">,</span> ...<span class="br0">&#41;</span>:
           <span class="br0">&#91;</span>...<span class="br0">&#93;</span>
           <span class="kw1">if</span> <span class="kw2">isinstance</span><span class="br0">&#40;</span>toklist<span class="sy0">,</span> <span class="kw2">list</span><span class="br0">&#41;</span>:
               <span class="kw2">self</span>.__toklist <span class="sy0">=</span> toklist<span class="br0">&#91;</span>:<span class="br0">&#93;</span>
           <span class="kw1">elif</span> <span class="kw2">isinstance</span><span class="br0">&#40;</span>toklist<span class="sy0">,</span> OneToken<span class="br0">&#41;</span>:
               <span class="kw2">self</span>.__toklist <span class="sy0">=</span> <span class="br0">&#91;</span>toklist<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span><span class="br0">&#93;</span>
           <span class="kw1">else</span>:
               <span class="kw2">self</span>.__toklist <span class="sy0">=</span> <span class="br0">&#91;</span>toklist<span class="br0">&#93;</span>
    



Even so if you try to pass a tuple it would be remorselessly dismembered by </u>getitem<u>/</u>setitem__:





    
    <span class="kw1">def</span> <span class="kw4">__setitem__</span><span class="br0">&#40;</span> <span class="kw2">self</span><span class="sy0">,</span> k<span class="sy0">,</span> v <span class="br0">&#41;</span>:
        <span class="kw1">if</span> <span class="kw2">isinstance</span><span class="br0">&#40;</span>v<span class="sy0">,</span><span class="kw2">tuple</span><span class="br0">&#41;</span>:
           <span class="kw2">self</span>.__tokdict<span class="br0">&#91;</span>k<span class="br0">&#93;</span> <span class="sy0">=</span> <span class="kw2">self</span>.__tokdict.<span class="me1">get</span><span class="br0">&#40;</span>k<span class="sy0">,</span><span class="kw2">list</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span> + <span class="br0">&#91;</span>v<span class="br0">&#93;</span>
        <span class="br0">&#91;</span>...<span class="br0">&#93;</span>
    
    <span class="kw1">def</span> <span class="kw4">__getitem__</span><span class="br0">&#40;</span> <span class="kw2">self</span><span class="sy0">,</span> i <span class="br0">&#41;</span>:
        <span class="br0">&#91;</span>...<span class="br0">&#93;</span>
        <span class="kw1">return</span> ParseResults<span class="br0">&#40;</span><span class="br0">&#91;</span> v<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span> <span class="kw1">for</span> v <span class="kw1">in</span> <span class="kw2">self</span>.__tokdict<span class="br0">&#91;</span>i<span class="br0">&#93;</span> <span class="br0">&#93;</span><span class="br0">&#41;</span>
    



So for the same price you just get more from petty OneToken. As it stands out, a second optional argument allows the caller to specify an offset. Being a dummy tuple subclass, OneToken is no more, but no less, that our (tok, off) fellow in disguise. Since the subclass act as a tag, you retain the ability to put tuples into another more mundane uses:





    <span class="kw1">def</span> <span class="kw4">__setitem__</span><span class="br0">&#40;</span> <span class="kw2">self</span><span class="sy0">,</span> k<span class="sy0">,</span> v <span class="br0">&#41;</span>:
       <span class="kw1">if</span> <span class="kw2">isinstance</span><span class="br0">&#40;</span>v<span class="sy0">,</span>OneToken<span class="br0">&#41;</span>:
          <span class="kw2">self</span>.__tokdict<span class="br0">&#91;</span>k<span class="br0">&#93;</span> <span class="sy0">=</span> <span class="kw2">self</span>.__tokdict.<span class="me1">get</span><span class="br0">&#40;</span>k<span class="sy0">,</span><span class="kw2">list</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span> + <span class="br0">&#91;</span>v<span class="br0">&#93;</span>



There are another changes here and there, mainly makeover for turning (tok, off) into OneToken(tok, off). And that's all. The distributed examples seem to have worked out fine after the change.



If you're interested in the patch, I could send you the diffs.



Best regards,

Carlos.
#### 2006-06-01 20:28:44 - ptmcg
Carlos -



Thanks for your detailed comments (and compliments, of course!).  I will take a look at your proposed enhancements to ParseResults - I actually have some nagging problems with ParseResults, which I've not gotten to look at in a while, so I appreciate your comments and suggestions.



Early in pyparsing's life, parse actions would return a pair of values: a modified parse location, and modified parse tokens.  At the time, I had in mind that parse actions could not only return modified tokens, but could also reposition the parse location before parsing would continue.  Since a pair of values was returned, Python wraps these as a tuple.  This idea never really went anywhere, so I deprecated this behavior (after warning about it about 2 years ago).  The biggest problem with this 'in-between' backwards-compatbility state is that parse actions can return lists, dicts, ints, ParseResults - but *not* tuples!  So as of the next release, I am removing the backwards-compatibility support, so that parse actions can return tuples and they will be treated as tuples (and not unpacked into a location and list of tokens).



But except for this tuple issue, my intent is that parse actions should be able to return just about anything, even custom application objects (like the Command objects created in my adventure game presentation, which now ships with pyparsing).



An alternative approach might be to try using the pyparsing Dict class (shown here being created with the dictOf helper factory method).  For your data, I think this would look something like:





from pyparsing import *



data = 'name1 val1 name2 val2 name3 val3'



key = Word(alphanums)

value = Word(alphanums)

proplist = dictOf(key, value)



props = proplist.parseString(data)



print props.items()

for k in sorted(props.keys()):

    print k,'-\>',props[k]



Giving:



[('name2', 'val2'), ('name3', 'val3'), ('name1', 'val1')]

name1 -\> val1

name2 -\> val2

name3 -\> val3





I hope to get the next release out sometime in June, if work will just let up for a few days!



-- Paul
#### 2006-06-01 23:06:18 - ideefixe
Oh, thank you for your support. No doubt that I'll put that dictOf() goody to proper use.



\>backwards-compatbility state is that parse actions can

\>return lists, dicts, ints, ParseResults - but *not* 

\>tuples! So as of the next release, I am removing the



Regarding parse actions returning dicts, if you let me repeat myself, there is at least a problem when they are named, which shows off at ParseResults construction time:





    try:
      self[name] = toklist[0]
    except TypeError:
      self[name] = toklist



(a KeyError but not a TypeError is raised)



Nice to hear that you would get a new release out about June.



Best regards,

Carlos
#### 2006-06-04 17:33:53 - ptmcg
Yes, this is very good, I've got a placeholder fix in my code, so this fix will be included in 1.4.3.



(Do you mind if I delete your discussion comment on the Feedback page?  It looks like a duplicate of this comment.)



-- Paul

---
## 2006-06-04 02:51:18 - prologic - Wiki Parser
Hi all,



Thanks for such a great library :) I've been looking at PyParsing to build a Wiki Parser for quite a while not, but unfortunately I don't quite know enough about how it works to do this, I keep getting stuck :/



Was wondering if someone would be so kind as to provide a simple example ?



cheers

James

#### 2006-06-04 17:26:07 - ptmcg
Pyparsing can quickly crank out a *simple* Wiki parser, such as bold, or italic, or http URL link.  Things get trickier and more ambiguous when you have something that is both bold *and* italic, unless you define your own wiki emphasis syntax for this.



Here is a *very* crude wiki marker-upper.



-- Paul





    from pyparsing import *
    
    wikiInput = '''
    Here is a simple Wiki input:
      *This is in italics.*
      **This is in bold!**
      ***This is in bold italics!***
      Here's a URL to {{Pyparsing's Wiki Page-\>http://pyparsing.wikispaces.com}}
    '''
    
    def convertToHTML(opening,closing):
        def conversionParseAction(s,l,t):
            return opening + t[0] + closing
        return conversionParseAction
    
    italicized = QuotedString('*').setParseAction(convertToHTML('\<I\>','\</I\>'))
    bolded = QuotedString('**').setParseAction(convertToHTML('\<B\>','\</B\>'))
    boldItalicized = QuotedString('***').setParseAction(convertToHTML('\<B\>\<I\>','\</I\>\</B\>'))
    def convertToHTML_A(s,l,t):
        try:
            text,url=t[0].split('-\>')
        except ValueError:
            raise ParseFatalException(s,l,'invalid URL link reference: ' + t[0])
        return '\<A href='%s'\>%s\</A\>' % (url,text)
    
    urlRef = QuotedString('{{',endQuoteChar='}}').setParseAction(convertToHTML_A)
    
    wikiMarkup = urlRef | boldItalicized | bolded | italicized
    
    print wikiInput
    print
    print wikiMarkup.transformString(wikiInput)
    
    prints:
    
    
    Here is a simple Wiki input:
      *This is in italics.*
      **This is in bold!**
      ***This is in bold italics!***
      Here's a URL to {{Pyparsing's Wiki Page-\>http://pyparsing.wikispaces.com}}
    
    
    
    Here is a simple Wiki input:
      \<I\>This is in italics.\</I\>
      \<B\>This is in bold!\</B\>
      \<B\>\<I\>This is in bold italics!\</I\>\</B\>
      Here's a URL to \<A href='http://pyparsing.wikispaces.com'\>Pyparsing's Wiki Page\</A\>


#### 2006-06-04 17:35:17 - prologic
Thank you for your response Paul.

I knew using PyParsing would be a good choice :) Ihmo, parsers that use traditional regex or custom built are too tedious to extend or modify for some other syntax.



Just a few thoughts though...

How would you handle such cases that you described above ? How about keeping track of depth (ie: headings) ? And table syntax ?



Thanks again, I'll keep hacking away till I understand PyParsing back-to-front :)



cheers

James
#### 2006-06-05 06:40:14 - ptmcg
Overall, I think transformString is the best way to do a Wiki, since it modifies only the matched text, and passes everything else through unharmed.



So when working with transformString, the general process is to layout the pattern you will search for, define the transformation, implement that in a parse action, and then attach the parse action to the pattern's corresponding parse expression.



Since you are doing your own wiki marker upper, you have the luxury/burden of designing your own markup patterns (much like I made up bold, italic, and URL link off the top of my head).  To keep track of depth for headings, you'll need to keep a stack of headings, and push and pop the stack as necessary in a parse action.  For tables, I would define a parse expression that matches the entire table, with nested expressions for table rows and column fields, and then build the appropriate HTML in that expression's parse action.  If you use Group to wrap the rows and column fields, then the tokens argument to the parse action will have the correct hierarchy to it, and you can just iterate through that, assembling \<TR\>, \<TD\>, etc. tags as you go.  Then emit the whole mess from the parse action, so that transformString will replace the marked-up table text with the HTML-ified table text.



-- Paul
#### 2006-06-05 06:44:57 - ptmcg
But as I mentioned earlier, things can get trickier the more elaborate your wiki becomes.  For instance, the next thing you will want to do is have bold text embedded in the headings of your table.  If you are going to get this from the markup, then the parser will have to handle nested constructs within the table - this is not impossible, just a bit more complex.  An alternative would be for your parser to implicitly bold table headings, without requiring **'s around the heading text.  This makes your wiki less flexible, but simple wiki users might very well appreciate it.



-- Paul
#### 2006-06-05 06:49:45 - prologic
Thanks Paul for your comments.



Just one question. Could you show

an example of handling a nexted construct ? (By hand I'd write a recursive parser!)



cheers

James
#### 2006-06-07 08:33:08 - ptmcg
James -



I'm a little short on time today, but look at the list parsing examples on slides 21-26 of my PyCon presentation, at .



This goes through the steps for parsing a stringified Python list back into a list, including a nested list of lists (of lists...).



Hope this helps,

-- Paul
#### 2008-07-31 13:28:38 - abalter
This link is dead:



    ptmcg re: Wiki Parser

James -



I'm a little short on time today, but look at the list parsing examples on slides 21-26 of my PyCon presentation, at .
#### 2008-07-31 15:30:53 - ptmcg
Sorry, try this one:







Note slides 21-26 on how to parse nested ()'s or []'s.



-- Paul

---
## 2006-06-16 05:22:10 - peter21081944 - Exceptions
In the  example below pyParsing fails to parse the input string with the error ' Expected 'value' (at char 12), (line:1, col:13)': 





```from pyparsing import *



A = Keyword('Quote') + QuotedString(''')

B = Word(alphas) + Literal('thing') + Literal('value')

S = A | B

print S.parseString('Quote thing here?')```



I have no problem with this as default behaviour but I have a use case where I want to fail the parse when the

QuotedString fails. What is the best way to do this? I was sort of looking for a SetFailAction to call when a match failed analogous to SetParseAction when it succeeded. 



Thanks for any help

#### 2006-06-16 06:21:58 - ptmcg
Hmm, SetFailAction sounds interesting.  Two things you can try:

- add a parse action to QuotedString, no wait, that wont work..., parse actions only fire when the expression matches (which it doesn't here)

- add a failure debug action to QuotedString (see setDebugActions) and throw ParseFatalException in the body of your debug method - ParseExceptions are routine, and signal when an alternative wont work.  ParseFatalExceptions will kill parsing immediately.



But it feels kind of hacky to use a debugging mechanism for handling of a functional use case.  Why not post a Feature Request on SF for me, describing setFailAction?  Do fail actions need to support chaining the way parse actions do now?



Thanks for using pyparsing!

-- Paul
#### 2006-06-16 07:47:07 - peter21081944
OK - I submitted a request. What I did for my use-case (which was to kill the parse if a quoted string with the wrong delimniters was enterd) was to subclass QuotedString and then call QuotedString.parseImpl(..) and catch the ParseException and then terminate with sys.exit(). 



BTW For my purposes it is <em>much</em> better than the other 'compiler' options. It is flexible, maintainable and convenient. So thanks for providing pyparsing!



--Peter
#### 2006-07-01 11:19:56 - peter21081944
I got the new release with setFailAction call which works fine. Many thanks. A couple of questions: what is the 'RetryFailedExpressionException' and where is the 'countedArray helper'? You mention these in your post on sourceforge  ()



Cheers

-- Peter
#### 2006-07-01 15:57:00 - ptmcg
'RetryFailedExpressionException' does not yet exist, but it is what I have in mind for how a fail action would signal that it wanted the parse to be reattempted.



countedArray exists today, it was released in 1.4.2, I think.  Here is my unit test for it:



    from pyparsing import Word,nums,OneOrMore,countedArray
    
    testString = '2 5 7 6 0 1 2 3 4 5 0 3 5 4 3'
    
    integer = Word(nums).setParseAction(lambda t: int(t[0]))
    countedField = countedArray(integer)
    
    r = OneOrMore(countedField).parseString( testString )
    print r.asList()

Which prints:

[[5,7],[0,1,2,3,4,5],[],[5,4,3]]
#### 2006-07-02 07:08:32 - peter21081944
Ah, I see. ```retryFailedExpressionException``` sounds a good idea. I found the ```countedArray``` as well,



Thanks



-- Peter

---
## 2006-07-19 10:29:15 - lenx - bug report: wrong pos when strings contain '\t'
sorry, I don't find a right place to report bug, so put it here...



pyparsing 1.4.2



<ul class="quotelist"><ul class="quotelist"><ul class="quotelist"><li>from pyparsing import *</li><li>pr = Word(alphas, alphanums)</li><li>str = '123 a1'</li><li>for r, start, end in pr.scanString(str):</li></ul></ul></ul>...     print str[start:end]

...     

a1

\>\>\>

<ul class="quotelist"><ul class="quotelist"><ul class="quotelist"><li>str= '\t123 a1 12345678'</li><li>for r, start, end in pr.scanString(str):</li></ul></ul></ul>...     print str[start:end]

...     

56

<ul class="quotelist"><ul class="quotelist"><ul class="quotelist"><li>

</li></ul></ul></ul>

#### 2006-07-24 11:58:10 - ptmcg
For the sake of column-sensitivity, pyparsing implicitly uses a copy of the input string, with expanded tabs. You can suppress this behavior by calling parseWithTabs, as in:



pr.parseWithTabs().scanString(str)



(Note, 'str' is not the greatest variable name, since it masks the built-in str type.)



-- Paul
#### 2006-07-24 18:08:06 - lenx
Thanks :)
#### 2011-03-17 22:18:22 - ahatchkins
I've also run into this problem.

This feature is not documented in the O'Reilly book. 

It is also sort of counter-intuitive, because grammar 'a\tb' doesn't parse 'a\tb'.

I would suggest either documenting it in the next version of 'Getting Started with Pyparsing' (near leaveWhitespace and Co) or disabling by default.

Thanks )






