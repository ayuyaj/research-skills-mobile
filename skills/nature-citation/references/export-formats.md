# Export Formats: RIS, EndNote ENW, Zotero RDF

Give exactly one export file in the format the student chose (RIS if they didn't choose). Use only fields actually seen in Crossref, PubMed or the publisher page. Leave out any tag whose value is unknown; never invent one.

## Author-integrity gate (before any export)

1. The author list comes from a structured, ordered source (Crossref, PubMed, publisher page).
2. Every personal author has a family name **and** a given name or initials.
3. Suffixes (Jr., III), name particles (van, de) and collective authors are kept.
4. One author line per source author, in source order. Never shorten to "et al.".
5. If Crossref lacks given names, look the record up by PMID on PubMed or on the publisher page.

If the gate fails, do not describe the file as ready to import. Mark the record with a note such as `N1  - WARNING: author list incomplete, check publisher page`, list it under risks and gaps, and ask the student to supply the full author list.

Bad:

```text
AU  - Chaudhuri
AU  - Schapira
```

Ready:

```text
AU  - Chaudhuri, K Ray
AU  - Schapira, Anthony H V
```

## RIS (default)

Plain text, widely supported, easy to check. One record per paper:

```text
TY  - JOUR
TI  - Article title
AU  - Family, Given
AU  - Consortium Name,
T2  - Journal title
JO  - Journal title
PY  - Publication year
Y1  - YYYY/MM/DD (when available)
VL  - Volume
IS  - Issue
SP  - First page or article number
EP  - Last page
DO  - DOI
AN  - PMID:12345678
UR  - https://doi.org/DOI
SN  - ISSN
N2  - Short abstract or note, only when safely available
ER  -
```

Rules:

- `TY  - JOUR` for journal articles; end every record with `ER  -`.
- Personal names as `Family, Given` or `Family, Given, Suffix`.
- Corporate or consortium authors need a trailing comma (`AU  - NMSS Validation Group,`) so EndNote doesn't flip them. If the name contains a comma, double it before adding the trailing one.
- DOI in `DO`; the DOI link may also go in `UR`. Keep a known PMID in `AN`.
- Keep notes short; don't paste long abstracts unless the source allows it.

Import into EndNote: File > Import > File, choose the .ris file, Import Option "Reference Manager (RIS)". Menu labels vary by version.

## EndNote tagged (ENW)

```text
%0 Journal Article
%T Article title
%A Family, Given
%A Family, Given
%J Journal title
%V Volume
%N Issue
%P StartPage-EndPage
%D Year
%R DOI
%M PMID:12345678
%U https://doi.org/DOI
```

Leave a blank line between records. Same author rules as RIS.

## Zotero RDF

Use only when the student asks for Zotero RDF.

```xml
<rdf:RDF
 xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
 xmlns:z="http://www.zotero.org/namespaces/export#"
 xmlns:dcterms="http://purl.org/dc/terms/"
 xmlns:bib="http://purl.org/net/biblio#"
 xmlns:foaf="http://xmlns.com/foaf/0.1/"
 xmlns:dc="http://purl.org/dc/elements/1.1/"
 xmlns:prism="http://prismstandard.org/namespaces/1.2/basic/">
    <bib:Article rdf:about="https://doi.org/DOI">
        <z:itemType>journalArticle</z:itemType>
        <dcterms:isPartOf rdf:resource="urn:issn:XXXX-XXXX:vol:12:issue:3"/>
        <bib:authors>
            <rdf:Seq>
                <rdf:li>
                    <foaf:Person>
                        <foaf:surname>Family</foaf:surname>
                        <foaf:givenName>Given</foaf:givenName>
                    </foaf:Person>
                </rdf:li>
            </rdf:Seq>
        </bib:authors>
        <dc:title>Article title</dc:title>
        <dc:date>YYYY-MM-DD</dc:date>
        <dc:identifier>
            <dcterms:URI><rdf:value>https://doi.org/DOI</rdf:value></dcterms:URI>
        </dc:identifier>
        <dc:identifier>DOI 10.xxxx/xxxxx</dc:identifier>
        <bib:pages>StartPage-EndPage</bib:pages>
        <z:citationKey>FamilyFirstThreeTitleWordsYear</z:citationKey>
    </bib:Article>
    <bib:Journal rdf:about="urn:issn:XXXX-XXXX:vol:12:issue:3">
        <prism:volume>12</prism:volume>
        <dc:title>Journal title</dc:title>
        <prism:number>3</prism:number>
        <dc:identifier>ISSN XXXX-XXXX</dc:identifier>
    </bib:Journal>
</rdf:RDF>
```

Rules:

- One `bib:Article` per citation; authors as `foaf:Person` inside `rdf:Seq`, in order.
- One `bib:Journal` node per journal + volume + issue (reuse it, don't duplicate). Its ID is `urn:issn:<issn>` (or `urn:title:<journal-slug>`) followed by `:vol:<n>` and `:issue:<n>` when known.
- Citation key: first author's family name + the first three title words capitalized + year.
- Escape `&`, `<` and `>` in text as `&amp;`, `&lt;` and `&gt;`.
- Don't invent abstracts, attachments or missing fields.

Import into Zotero: File > Import, choose the .rdf file.
