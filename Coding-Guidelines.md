Each guideline is classified under Hard or Soft rules. Soft rules are good to follow but won’t hurt too bad if it isn't followed whereas Hard rules will have performance/maintenance consequences if they aren't followed.

TODO: Maybe indicate which consequence type each rule has (whether it's for performance or maintenance).

**NOTE: This page is still a work in progress since I'm still not too familiar with working the formatting. You can refer to [this document](https://docs.google.com/document/d/1k1Y8Hw-IvDCQUF0Ai_bZVnbDdhqIceyuRM-hR4e5UQM/edit?usp=sharing) for more complete information but note that the project is still a work in progress. Feel free to comment on the document if you have any suggestions.**

***
# Coding Practices
## ``final`` Keyword [Hard Rule]
Use the final keyword for classes and structs that are not meant to be inherited. This is to prevent inheritance bugs (like missing virtual destructors, etc.).
### Example
`class Entity final
{
	// Class implementations here
};`


# Formatting
## Functions [Soft Rule]
Functions should use capital letters for the first letter in the word, and small letters for the remaining letters.

Example:	``void FunctionName();``