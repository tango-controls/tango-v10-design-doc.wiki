# How to generate .pdf

`$> mkdocs2pandoc > mydocs.pd`

`$> pandoc --toc -f markdown+grid_tables+table_captions -o tango-v10-design-doc-ver-0.9.pdf mydocs.pd`

See [mkdocs-pandoc](https://github.com/jgrassler/mkdocs-pandoc)

# How to insert page break

Add `\pagebreak` to the end of the page.
