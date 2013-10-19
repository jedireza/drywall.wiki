The goal of this page is to explain how we (by default) help protect against user XSS injection. Surely there is more we can do to keep Drywall secure, so if you know of a vulnerability that has been overlooked please let us know by opening an issue.

### What is XSS injection?

 > Cross-site scripting (XSS) is a type of computer security vulnerability typically found in Web applications. XSS enables attackers to inject client-side script into Web pages viewed by other users.

Source: http://en.wikipedia.org/wiki/Cross-site_scripting

### Security is everyone's responsibility.

Luckily there are great people dedicating their time to create communities like OWASP (The Open Web Application Security Project). What does OWASP do? Well they say it best...

 > Our mission is to make software security visible, so that individuals and organizations worldwide can make informed decisions about true software security risks.

Relevant Reading: [XSS Filter Evasion Cheat Sheet](https://www.owasp.org/index.php/XSS_Filter_Evasion_Cheat_Sheet)

### Should we filter data on the way in or on the way out?

The short answer: it depends.

We found [an answer on StackOverflow](http://stackoverflow.com/a/4419541/1410672) and this part stuck with us:

> You're not supposed to filter input in order to protect HTML output. It will not work or will work by needlessly malforming the data. You're supposed to HTML-escape text in HTML output.

##### Speciality Data

With some data, like usernames and emails, Drywall (by default) is pretty strict on what is considers valid. Special characters are not allowed in usernames or emails. So it's unlikely that an XSS vulnerability would be found in either of those pieces of data. So we are more relaxed when we render those things.

##### Generic Data

There is a lot of other data however that we loosely validate (like the names of things) or don't validate at all (like notes). So that's where it's more likely that a user could inject something nasty. We like keeping things simple, so littering our code with validation logic or sanitization functions didn't seem like the best fit. For this kind of data we opted to filter on the way out.

### Escaping HTML in Templates

Drywall uses Jade templates for server-side templates and Underscore.js templates for client side templates. Both provide ways to render escaped and unescaped code.

Jade automatically escapes values for you. `p= 'This code is' + ' <escaped>!'` becomes `<p>This code is &lt;escaped&gt;!</p>`. You can use the `!=` modifier to render unescaped values. `p!= 'This code is <strong>not</strong> escaped!'` becomes `<p>This code is <strong>not</strong> escaped!</p>`.

Underscore.js templates render escaped values using `<%- value %>`. You can render unescaped values using a slight modification `<%= value %>`.

At first, we thought the only changes needed were to go and modify our templates and use the escaped syntax for displaying generic data. We were almost right.

### Bootstrapping Data for Models & Collections

Drywall uses Backbone.js on the client to handle the models and views. You can load data into a model by making an Ajax request to the server or by already having the data ready.

 > __Loading Bootstrapped Models__

 > When your app first loads, it's common to have a set of initial models that you know you're going to need, in order to render the page. Instead of firing an extra AJAX request to fetch them, a nicer pattern is to have their data already bootstrapped into the page.

 > ...

 > You have to escape </ within the JSON string, to prevent javascript injection attacks.

Source: http://backbonejs.org/#FAQ-bootstrap

So when we embed our data into the page we need to escape it too. That's where JavaScript's `escape` and `unescape` come in.