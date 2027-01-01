# Importing GEDCOM from obituaries and gravestones

Each MyGenoTree import needs one connected tree. When preparing a collection
for import, group people by documented relationships. Two people can appear
in the same document without belonging to the same tree.

## Try a fictional obituary

> Ada Vale was survived by her daughter June and her grandson Eli.

The [sample GEDCOM file](examples/obituary.ged) records Ada as June's mother
and leaves June's surname blank. The notice identifies Eli as Ada's grandson,
but it never says which of Ada's children is his parent. Keep that quote in
your research notes until you can place Eli. Adding him as June's son would
introduce a claim the notice never made.

From the repository root, set `BASE_URL` to your server origin and `TOKEN`
to your API bearer token. Inspect the file without creating a tree.

```sh
curl -H "Authorization: Bearer $TOKEN" \
  -F 'file=@docs/examples/obituary.ged' \
  "$BASE_URL/api/v1/tree-imports/inspect"
```

Expect two people and one family. Two warnings illustrate what the tree loses.

| Warning | Count | What triggered it |
| --- | ---: | --- |
| `unsupported_source` | 1 | The citation under Ada, including its page and quoted text |
| `unsupported_tag` | 1 | The separate source record (`0 @S1@ SOUR`) |

Inspection groups warnings by code and count. It does not identify affected
records. Keep the original file, source images, quotations and any review flags.
The importer also drops inline `NOTE` on an individual or family. Inline notes
on `BAPM`, `BURI`, `OCCU`, `RESI` and `EVEN` survive as event descriptions.

## Try a shared gravestone

Suppose a stone reads “Ada Vale 1910–1990 / Lee Vale 1908–1982”.
The inscription alone establishes neither a marriage nor a burial at that
location. Even the match to Ada in the obituary needs corroboration.

Insert these lines immediately before `0 TRLR` in a copy of the sample
and inspect the copy.

```gedcom
0 @I3@ INDI
1 NAME Lee /Vale/
```

Expect HTTP 422 with `TREE_IMPORT_DISCONNECTED`. A shared source cannot
connect Lee to Ada in the tree. Import unrelated groups separately or leave
Lee in the source collection until more evidence establishes a link.
