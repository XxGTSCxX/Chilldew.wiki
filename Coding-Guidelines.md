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

## Read-Only Strings [Soft Rule]
Use std::string_view for function parameters that are intended to be a read-only string. For example, if your function is taking a char const* or a std::string const&, likelihood is that you can replace it with std::string_view instead.

The main motivation for this is because std::string_view has useful interfaces such as substr, find, etc. that std::string has without all of the deep copying going on (so substr is an O(1) operation unlike std::string’s O(n)). It also allows the function to take in both char const* and std::string without any hassle.

For a more in-depth explanation, you can read it in [this article](https://www.modernescpp.com/index.php/c-17-avoid-copying-with-std-string-view).