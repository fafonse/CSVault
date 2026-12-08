## Test Stuff
2 pages of info (1 sheet double sided?)
- Async, threading
- Concurrency
	- Critical sections + race conditions
	- Locks
		- Deadlock, performance implications
	- Practical applications
- Networking
	- Protocols, ports
	- Client/server architecture
- Profiling
	- Basics of profiling
	- When, what, how to optimize
- Developing with AI
	- What makes a good prompt?
	- How can token use be reduced?
- MVC
- Debugging

## Code Standards
- Every method must have an XML comment
- Every member variable/attribute must have an XML comment
- Top of every class/file should have a header comment
- Properly formatted code/comments
- Complex code needs comments
- No repeated blocks of code
- No unnecessary logic
- No unnecessary complexity
- No non-private helper methods/member variables
- No debug/TODO/print statements in code

## Scores DB
- SQL uses 3 value logic, so when dealing with null we need to use the `is` keyword instead of equals/not equal.

Games:
- Game ID
- Start time
- End time

Players:
*Make the primary key a combination of both ID's* 
- Player ID
- Game ID
- Max Score
- ... (other stuff?)
- Leave time

```csharp
static void Main(string[] args)
{
	using (Library2Context db = new())
	{
		// SELECT Name FROM Patrons
		foreach (Patrons p in db.Patrons)
			Console.WriteLine(p.Name);
	}
}
```