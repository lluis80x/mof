
# Example

## Paragraphs and Text

Hello world!

This should be a paragraph.

*This* paragraph has **emphasis or bold** added to some ***words.***

This paragraph *has **strong** within emphasis*, and `a code span`.

Break lines \
without starting  
new paragraph  

Link to [[README]] file.

> quote block starts here
> continuation of quote block
> ### quote subtitle
> > subquote
>
> further continuation
> * List item in quote
> * List item 2
> 	* Sub-item 2.1

~~~
Fenced code

	lines of code should be presented as they are

> > > 2+2 (not a quote)
* not a list item
# not a header


respect line breaks
~~~

******

## Example using recursion

This is a paragraph
### This is a title

Despite incorrect formatting of the markdown text, the header causes the paragraph to be closed, then it gets rendered and added to the document.

 * * *

## Lists

### Unordered List

* Item 1
* Item 2
* Item 3

The following list should have nested lists:

* Item 1
* Item 2:
	* Nested item 2.1
	* **Nested item 2.2**
	* Nested item 2.3:
		* Sub-Nested *Item* 2.3.1

* Item 3:
	This is some extra info on the item 3, it shouldn't break the list or list item.
	This is still inside the list item, but a different paragraph.

* Item 4
* Item 5


* Item 6

This paragraph breaks the list.

* This is a new list.
* This unordered list has a sub-list that is ordered:
	1. Nested ordered item 1
	1. Nested ordered item 2
	1. Nested ordered item 3

### Ordered List

10000. Item 1
200. Item 2
2. Item 3

  ------------

## Image

Go to google: [google](https://google.com)

Nasa logo: ![alt text](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e5/NASA_logo.svg/290px-NASA_logo.svg.png "Test image, Nasa logo")

******

Setext Title
=========

Setext Subtitle
---------

#not a title

Some text

	tabbed text

* Item 1

* Item 2
	* Sub-item 2.1
	* Sub-item 2.2

1. Ordered item 1
	* Sub-item 1.1
	* Sub-item 1.2

2. Ordered item 2

******

> quote
> still in same quote
> > sub-quote

>another quote

	> quote inside tab

~~~~
code
~~~~

******

## HTML Blocks

Paragraph before HTML block.

<div class="box">
Raw html text line.<br>
<em>Raw html text with emphasis.</em>
</div>

Paragraph after HTML block.

<!-- comment block line 1
comment block line 2 -->

<script>
	// Note: the script should not executed by default
	console.log("SCRIPT WAS EXECUTED")
</script>

Inline control: this is <em>inline html</em> in paragraph text.

******

# Autolinks

* URI autolink: <https://google.com>
* Email autolink: <user@example.com>
