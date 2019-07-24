## Database

Currently, the only database used in production is [Nitrite](https://github.com/dizitart/nitrite-database). I was looking for a database that satisfies:
- First, it must be easily set up and used without the hassle of having to install MongoDB, SQL Server or something like that.
- Second, it must support saving database to a local directory.

Nitrite meets these criteria neatly, hence the choice. But make no mistake it is not an ideal choice, it is just a first choice among countless that just happened to hit my eyes first. There are some bugs that are annoying. For example, when using `NitriteDatabase#builder#openOrCreate` on an existing database it will tell you that user map found unexpectedly. I don't really know what to do with these information.

But anyway, in the simple use case it works. So I will keep working around it until Nitrite database operations become stable.

## Unit testing

The power of unit testing does not go over my head. However, being quiet inexperienced in unit testing, the current tests are pretty much hard-coded-scenario-that-I-want-to-test. I am sure there are advanced techniques and plannings, and I am trying to improve it everyday. 

## Markdown and other syntaxes

Like I said I use Trillium Notes to organize my own notes ( for now ) and the primary syntax it uses is Markdown, so you can see why I am biased for it. However, I have designed the Preview component so that other syntax renderer may be supported in the future. You can develop your own html renderer, advanced markdown renderer, even a new language renderer, there is no limitation. 
 
