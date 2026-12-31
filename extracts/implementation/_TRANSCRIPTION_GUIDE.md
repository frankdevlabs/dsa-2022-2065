# Transcription guide — level 2 acts

Rules for the text versions in this folder. The text must be exact, so that a later version can be compared with it.

## Which documents

| Kind | Folder | How much |
|---|---|---|
| Delegated or implementing act under the DSA, and its corrections | here | whole text |
| Commission guidelines | [`../guidelines/`](../guidelines/) | the main paragraphs |
| EDPB guidelines, letters; EDPS opinions | [`../edpb/`](../edpb/) | the paragraphs on a DSA article |
| Decision with a fine or of non-compliance | [`../enforcement/`](../enforcement/) | operative part and the paragraphs that explain it |
| Judgment, question from a national court, action or appeal | [`../court/`](../court/) | questions, pleas, operative part, key paragraphs |
| Proposal that touches a DSA article | [`../proposals/`](../proposals/) | only those provisions, with the DSA article named |
| Dutch act, bill, test by a supervisor | [`../transposition-nl/`](../transposition-nl/) | the provisions on the DSA, in Dutch |

The text of the DSA itself belongs in [`../adopted/`](../adopted/). Reports, plans and statements stay as PDF or link in the
[register](../../sources/README.md).

## File names

Here: `<TYPE>-<year>-<number>_<topic>-art<NN>_final.md`, with the article of the DSA it is based on. `DR` is a delegated regulation, `IR`
an implementing regulation. A draft without a number: `<TYPE>-<topic>-art<NN>_draft.md`. In the other folders: the document number first,
then a short name.

## Making a text version

1. Get the Official Journal XHTML from Cellar: `http://publications.europa.eu/resource/celex/<CELEX>` with the headers
   `Accept: application/xhtml+xml` and `Accept-Language: eng`. No WAF. Get the PDF for `sources/implementation/` as well.
2. Run the script from the root of the repo:

   ```bash
   python3 -I .claude/skills/transcribe-council-extract/oj_extract.py <file.html> --list
   python3 -I .claude/skills/transcribe-council-extract/oj_extract.py <file.html> --articles 1-7 --recitals --annexes > /tmp/out.md
   ```

3. Add the header of the other files: title, source, status, hosted file, coverage, link to the analysis.
4. Check completeness: compare the words of the source with the words of the result; nothing may be missing or extra.
5. Formulas can be images in the source. Write them out from the page image and say so in the header (example: 2023/1127).
6. Run `linkcheck.py`. It must end with "0 broken".

## Faithfulness

- Copy the text word for word, with the document's **own** numbering. **Keep errors in the source.**
- Leave out only page headers, page numbers and footnotes; say so in the header.
- A correction goes into a separate file `corrigenda.md`, not into the act.
