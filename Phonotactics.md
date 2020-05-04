The phonotactics field (coming probably two releases from now) will define two numeric fields, `max_initial` and `max_final`. But we'd like to do more, especially since the World Phonotactics Database no longer exists. (It's also disappeared from Zenodo for reasons unknown, but I have a backup.) WPD is probably a good model, although I think we'd also like to be able to mark things as marginal (some Papuan languages have CC# clusters only in one word), loans (some Papuan languages have #sC clusters only in loans from Tok Pisin), etc. The problem is that WPD had a lot of fields; filling them out would be tedious, time-consuming, and error-prone. So we'd like to have a specification language.

What should this specification language look like?

A table of WPD fields is [[here|WPD fields]]. Major points: 
- Are null onsets allowed? (So we can't just present maximal syllables; we have to have parentheses.)
- Do codas require onsets? (Is this a constraint that exists? Huh.)
- It's unclear what WPD meant by "preferentially". Should find that out.
- Handling mismatches between language-specific features and universal features could be hard. Hiw allows #wC, but /w/ in Hiw is in some sense a fricative.
- Morphophonological questions like cluster handling (epenthesis) are probably out of scope. Syntactic questions like word order are definitely out of scope.
- Many of these fields can be computed from inventories, but there are some tricky edge cases. Irish Gaelic doesn't have /p/ because it has /pʲ pˠ/, and that's not a gap, but an Oceanic language with /pʷ/ but no /p/ would probably have a /p/ gap.

See [[Phonotactics test cases]] for examples of languages with complex phonotactics that should be capturable with the specification language.