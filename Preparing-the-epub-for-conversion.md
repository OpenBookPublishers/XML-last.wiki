## Creating the InDesign documents
The instructions below must be followed closely for the conversion tool to function as expected.

The text must be organised into a collection of InDesign __documents__ (file extension: __ .indd__ ) listed in a specific order within a __book__ (file extension: __ .indb__ ). Each document corresponds to a section of text that is considered as a separate unit. From a technical standpoint, a document will correspond to a single input XHTML file in the epub and to a single output XML file. Documents must be named according to the following list of filenames. Their order within the book can differ from the one outlined below. Square brackets indicate that document may not occur within a book:

FILENAME | TYPE OF SECTION
--------------- | ---------------
half-title | Half title page
title | Title page
copyright | Copyright page
[dedication] | [Dedication page]
contents | Table of contents
[illustrations] | [List of illustrations]
[tables] | [List of tables]
[resources] | [List of resources]
[acknowledgments] | [Acknowledgments]
[contributors] | [Contributors’ short biographies]
[foreword] | [Foreword]
[preface] | [Preface]
[introduction] | [Introduction]
ch1 | Chapter 1
[ch2] | [Chapter 2]
[ch3] | [Chapter 3]
[chN] | [Chapter N]
[bibliography] | [Bibliography]
[index] | [Index]
back-page | Back page

Each document (encoded in a separate XHTML file) will be converted into one single XML TEI file featuring its own `<header>` and `<body>`. These files will then be merged into one single file that spans the entire book using the `<TEIcorpus>` element.

Although describing a book as a corpus may seem counter-intuitive, we find this approach particularly interesting. Not only it puts emphasis on the modular nature of academic publication (especially, but not solely, of edited books) but it also makes possible to retain all section-level metadata right at the start of the content they refer to. This is particular important as each section may be authored by a different group and may be licensed differently from other sections and from the book as a whole.

## Styling the InDesign documents

__ID-document-TEMPLATE.indt__ (see the 'documents and templates' folder) groups all the styles needed to format the majority of OBP humanities monographs. Style names have been chosen to be self-explanatory and easy to use. While style specifications can and should change to match the house style, their names must remain the same.

### Character Styles
CHARACTER STYLE | TEXT FEATURE
--------------- | ------------
italic | Italicised text
bold | Bolded text (keep to a minimum)
bolditalic | Bolded, italicised text
superscript | Superscript text (including footnote markers)
superscript-italic | Superscript, italicised text
subscript | Subscript text
smaller | Smaller text (for any reasons)
times-new-roman | Times New Roman font face (used for glyphs that do not exist in Palatino)
times-new-roman-italic | as above, italicised
underline | Underlined text
strikethrough | Strikethrough text
strikethrough-italic | Strikethrough, italicised text
line-number | Line numbers in poems 

### Paragraph Styles

PARAGRAPH STYLE | TYPE OF TEXT BLOCK
--------------- | ------------------
running-title | Running headers in master pages
FM-half-title | Half-title
FM-title | Title page: book main title
FM-subtitle | Title page: book subtitle
FM-author | Title page: contributors’ names
FM-affiliation | Title page: contributors’ affiliation
CP-centered-para | Copyright page: centered text
CP-first-para | Copyright page: justified text, with space above
CP-other-para | Copyright page: justified text
TOC-chapter-title | Table of contents: chapter headings
TOC-part-title | Table of contents: part  headings
TOC-author | Table of contents: authors’ names
illustration-list | Any item in an illustration, table or resource list
dedication | Any dedicatory line or paragraph
signature | Author’s signature eg at the end of a preface
heading0 | Part heading
heading1 | Chapter heading
heading1-aut | Chapter heading (when author name follows)
author-name | Author name following chapter heading
heading2 | Section heading (level 1)
heading3 | Section heading (level 2)
heading4 | Section heading (level 3)
heading5 | Section heading (level 4)
first-para | Paragraph in main text, if occurring at the start of a chapter or after an image, table, poem, etc.
other-para | Any other paragraph in main text
footnote-first-para | First paragraph in footnote
footnote-other-para | Any other paragraph in footnote
endnote-first-para | First paragraph in endnote
endnote-other-para | Any other paragraph in endnote
quote-first-para | First paragraph in quote
quote-other-para | Any other paragraph in quote
quote-in-footnote-first-para | First paragraph of a quote in footnote
quote-in-footnote-other-para | Any other paragraph of a quote in footnote
short-ref | Short in-text reference following quoted text
numbered-list-lev1 | Each item in an ordered list
numbered-list-lev2 | Each item in an ordered list within another list’s item
bullet-list-lev1 | Each item in an unordered list
caption-centered | Short image captions (below image)
caption-justified | Longer image captions (below image)
image-centered | Paragraph return carrying an anchored object
table-centered | Paragraph return carrying a table
table-caption | Table captions (above table)
table-text-centered | Table text, aligned in the centre of the cell
table-text-left | Table text, aligned to the left of the cell
poem-first-para | First line in each stanza of a poem
poem-other-para | Any other line in a poem
poem-first-para-indented | Same as above, use only when a poem has two different indentation levels
poem-other-para-indented	
poem-in-footnote | Any line of poetry in footnote
stage-directions | Stage directions in a play
play-first-para | First paragraph in a play (prose)
play-other-para | Any other paragraph in a play (prose)
doi	Chapter-lev | DOI as printed on a section’s first page
bibliography-first-para | First entry in bibliography
bibliography-other-para | Any other entry in bibliography
index-lev1-spaced | First index entry for any given letter A-Z
index-lev1 | Any other main entry in index
index-lev2 | Sub-entry in index (level 1)
index-lev3 | Sub-entry in index (level 2)
index-lev4 | Sub-entry in index (level 3)
highlighted-first-para | The first and following paragraphs in a block that stands out from the surrounding text but is not described by any of the styles above 
highlighted-other-para	
break | Any sequence of characters (eg ****, or ~~~) that breaks the text flow without starting a new section
back-page-title | Back page: main heading
back-page-text | Back page: justified text
back-page-text-centered | Back page: centered text

The conversion to XML works by __inferring the nature of a text block from the style that has been used to format it__. Styles are recorded in the input XHTML as follows:

    <span class="italic">Some italicised text</span>
    <p class="quote-first-para">A blockquote</p>

These classes are then used to build the XML elements:

    <hi rendition="simple:italic">Some italicised text</hi>
    <quote>A blockquote</quote>

Note that two or more styles may be equivalent in terms of layout specifications (font face, font size, spacing, etc.) but record very different textual functions (and therefore be converted to very different XML elements):

    <p class="signature"> = <signed>
    <p class="short-ref">` = <label type="short-reference">

In many more instances, however, a formatting difference that is relevant when a text is prepared for a print or electronic display ceases to be relevant in the XML:

    <p class="first-para"> = <p>
    <p class="other-para"> = <p>

Even though formatting information has been programmatically discarded to make room for a functional view of the encoded text some particularly important presentational aspects of the XHTML have been retained in the XML. Very complex bits of poetry or drama are sometimes formatted using invisible tables –- when and only when maintaining a specific position or alignment is deemed central to the understanding of the text itself. These spurious tables are also retained in the XML on the assumption that discarding them would cause a loss of meaning.

Headings are used to infer the content structure thanks to the `<xsl:for-each-group>` instruction, which is new to XSLT 2.0.  The `group-starting-with` method makes the element hierarchy explicit by selecting all sibling elements that occur between two specific headings and grouping them within a parent `<div>` element. In the XML, each heading therefore becomes the starting point of a text division `<div>` whose `type` (“chapter”, “section-lev1”, “section-lev2”, etc.) is defined by the style that was applied to the heading in the XHTML; each lower-level division is of course nested within a higher-level one. An exception is represented by book parts, whose titles are formatted using the 'heading0' paragraph style. These have not been treated as structural divisions but rather as labels, allowing for the presence of book parts to be recorded without the need to aggregate different sections within larger units.

In a few instances the flat structure of the input XHTML files has been retained in the output. Captions, for example, are not nested within the `<figure>` element they refer to. The relationship is made explicit through the use of attributes instead: an automatically generated `xml:id` is added to the `<figure>` and a `corresp` attribute is included in the `<p>` element that encloses the caption. Similarly, two paragraphs belonging to the same blockquote are encoded as `<quote>` and `<quote type=“cont”>` respectively rather than being grouped within the same element.