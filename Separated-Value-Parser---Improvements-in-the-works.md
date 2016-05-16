## Totally Ambitious
I always thought my implementation for CSV was pretty original - I use an unbelievably complex regular expression to find the different tokens making up a record. There's some issues with this approach. For one, there is an up-front cost associated with building the regex the first time a `SeparatedValueReader` is created. Even after the regex is compiled, the generated code is no where near as fast as a custom parser would be.

I think I can write a custom parser that is not only ridiculously fast but also flexible and more correct. My ultimate goal is to write the fastest .NET CSV parser available.

## Bad Parser
My parser is wrong, today. If you have used this library for a while, you will realize it doesn't always comply with your expectations of CSV. I wish I could say it doesn't comply with some standard or another, but there's really no standard CSV format. There's just a general notion about how CSV should behave and that's good enough. Check out http://www.creativyst.com/Doc/Articles/CSV/CSV01.htm.

## The Plan
I spent a lot of my downtime thinking about how to write a faster, more flexible parser. This is no small undertaking. In order to build an effective parser, I have dozens, if not hundreds, of unit tests to write. Even after I get a working code base, I have to performance tune it. I already have some ideas and code snippets to get me started. I need a solid block of time to just focus on my implementation. Let's hope that block of time comes soon while these ideas are still fresh in my mind.