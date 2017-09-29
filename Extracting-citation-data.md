[Extract-citations-from-book.xsl](https://github.com/OpenBookPublishers/XML-last/blob/master/Extract-citations-from-book.xsl) allows to automatically extract bibliographic data from a book content. This information is then encoded in a separate XML file and can be deposited to the CrossRef database as part of the Cited-by service (https://www.crossref.org/services/cited-by/).

The XSL transformation, which takes 'entire-book.xml' as its input file, can be run after the XML conversion has been completed and the result has been validated and audited. It individuates every element that has been tagged as a bibliographic entry (`<bibl>`), except when it is a child of the `<figure>` element.

After extracting and numbering the entries sequentially, it picks those containing a DOI and encodes them as eg:

    <citation key="ref1">
        <doi>10.1017/upo9781844652594</doi>
    </citation>

On the other hand, when `<bibl>` does not contain a DOI it is converted into a <unstructured_citation> element, as follows:

    <citation key="ref5">
        <unstructured_citation>Bentham, Jeremy, ‘An Introduction to the Principles of Morals and Legislation’, in Utilitarianism and Other Essays, ed. by Alan Ryan (London: Penguin Books, 2004).</unstructured_citation>
    </citation>

The element `<unstructured_citation>` has been chosen over `<structured_citation>` because the task of inferring structured information from text formatting is excessively error-prone.

See https://support.crossref.org/hc/en-us/articles/215578403 for more on adding references to a CrossRef's metadata record.