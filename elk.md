## ELK 相关组件介绍
#### Apache Lucene语法
1. terms(包含single terms和phrases)
   > single term: `"hello"` or `"test"` \
   > phrase: `"hello dolly"`
2. fields
   > `title:"The Right Way" AND text:go` \
   > `title:"Do it right" AND right`\
   > Note: The field is only valid for the term that it directly precedes, so the query `title:Do it right` Will only find "Do" in the title field. It will find "it" and "right" in the default field (in this case the text field).
3. Wildcard Searches
   - Lucene supports single and multiple character wildcard searches within single terms (not within phrase queries).
   - single character wildcard search use the "?" symbol.
 `te?t` is search for "text" or "test"
   - multiple character wildcard search use the "*" symbol.
  `test*` is search for "test","tests" or "tester"
   - Note: You cannot use a * or ? symbol as the first character of a search.
4. Fuzzy Searches
   - `roam~` will find terms like foam and roams
   - Starting with Lucene 1.9 an additional (optional) parameter can specify the required similarity. The value is between 0 and 1, with a value closer to 1 only terms with a higher similarity will be matched. For example:`roam~0.8`
5. Proximity Searches
   - `"jakarta apache"~10` search for a "apache" and "jakarta" within 10 words of each other in a document
6. Range Searches
   - `mod_date:[20020101 TO 20030101]` find documents whose mod_date fields have values between 20020101 and 20030101
   - `title:{Aida TO Carmen}` find all documents whose titles are between Aida and Carmen, but not including Aida and Carmen.
7. Boosting a Term
   - `jakarta^4 apache` or `"jakarta apache"^4 "Apache Lucene"`
8. Boolean Operators
   - `"jakarta apache" jakarta` or `"jakarta apache" OR jakarta`
   - `"jakarta apache" AND "Apache Lucene"`
   - `+jakarta lucene` must contain "jakarta" and may contain "lucene" 
   - `"jakarta apache" NOT "Apache Lucene"`
   - `"jakarta apache" -"Apache Lucene"`  contain "jakarta apache" but not "Apache Lucene"
9. Grouping
   - `(jakarta OR apache) AND website`  either "jakarta" or "apache" and "website"
   - `title:(+return +"pink panther")` a title that contains both the word "return" and the phrase "pink panther"
10. Escaping Special Characters
   - `+ - && || ! ( ) { } [ ] ^ " ~ * ? : \`