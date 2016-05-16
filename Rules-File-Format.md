# Rules File Format

Note: I'm *really bad* at regular expressions, so the following examples may not be the best way to do things.  Definitely don't use these example to learn RE's.

### Structure

Lines have between 1 and 3 fields, separated by tabs:

Match ⇨ Replace ⇨ Processing Instruction

### Comments

Lines starting with # are ignored.

### Rules that just delete something

Example:
The following, which doesn't have anything except the Match expression, removes all Html Table elements:

`<TABLE.*>`

This "Match" expression is a regular expression as used by .net.