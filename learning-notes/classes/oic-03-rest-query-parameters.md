# OIC Class 3: Reading data with REST query parameters

**HCM relevance:** high. Every GET you make against HCM (looking up a worker, checking for duplicates before creating one) uses these parameters. A short class, done in Postman because the OIC instance was down.

## What was covered

- Q&A: file-based integrations with SAP, and where extensions fit
- Getting one record vs. all records
- Query parameters: `expand`, `fields`, `onlyData`, `limit`, `q`, `orderBy`, `totalResults`
- A preview of the AI Agent Studio module later in the course

## Key concepts

**Not every integration is a live API call.** Often the other system (e.g. SAP) exports a file (CSV, XML, JSON), and the integration picks it up, validates it and creates records in Fusion. The business logic lives in the integration, not in the source system.

**Extensions** is a broad term in Fusion: page personalizations and customizations through Visual Builder Studio, flexfields, and even integrations can all be called extensions.

**Path parameter vs. query parameter:**
- **Path parameter:** part of the URL itself, used to fetch one specific record: `.../suppliers/{SupplierId}`
- **Query parameter:** added after `?` to shape or filter the result; several are joined with `&`: `...?fields=SupplierName&limit=3`

**The query parameters:**

| Parameter | Does | Example |
| --- | --- | --- |
| `expand` | Includes child records in the response; comma-separated, dot for nested children, `all` for everything | `expand=addresses,contacts` |
| `fields` | Returns only the listed attributes | `fields=SupplierId,SupplierName` |
| `onlyData` | `true` drops the `links` sections and returns just the data. Case-sensitive. | `onlyData=true` |
| `limit` | Maximum records per response | `limit=3` |
| `offset` | Skips the first n records, used for paging | `offset=25` |
| `q` | Filters records, like a SQL WHERE clause | `q=BusinessRelationshipCode='SPEND_AUTHORIZED'` |
| `orderBy` | Sorts the results, `:asc` or `:desc` | `orderBy=SupplierName:asc` |
| `totalResults` | `true` adds a total count of matching records | `totalResults=true` |

**`q` filter operators:** `=`, `<>` (not equal), `>`, `<`, `>=`, `<=`, combined with `AND` / `OR`. Text values go in single quotes.

## Correction to the class

The class said Postman's free version limits results to about 25 records. That limit actually comes from **Fusion**, not Postman: a Fusion REST GET returns 25 rows by default unless you set `limit`, and the server caps how high `limit` can go. To get everything, page through the results: the response's `hasMore` flag tells you whether there are more, and you raise `offset` by your `limit` each call. In OIC, this becomes a loop that calls the API until `hasMore` is false.

## Do it yourself (HCM workers in Postman)

Using your private Postman environment from Class 2, against `{{baseUrl}}/hcmRestApi/resources/11.13.18.05/workers`:

1. `?limit=3`: note the `hasMore` value at the bottom of the response
2. `?limit=3&onlyData=true`: compare the size of the response with and without links
3. `?limit=3&fields=PersonId,PersonNumber&onlyData=true`: just the identifiers
4. `?limit=3&expand=names`: worker plus their name records; then try `expand=workRelationships.assignments` for a nested child
5. `?q=PersonNumber='<a number from step 1>'&expand=names`: look up one worker. This is the duplicate check INT-02 will run before creating a worker.
6. `?limit=5&offset=5`: the next page, which is how a loop pages through all workers
7. `?limit=1&totalResults=true`: how many workers are in the lab

The resource documentation lists which attributes each resource accepts in `q`, `fields` and `expand`. Check there when a filter is refused.

## Check yourself

1. **What's the difference between a path parameter and a query parameter?**
   A path parameter is part of the URL and identifies one record. A query parameter follows `?` and shapes or filters the results.
2. **How do you get a worker together with their names and assignments in one call?**
   Use `expand`, e.g. `expand=names,workRelationships.assignments`.
3. **Why use `fields` and `onlyData=true` in an integration?**
   Smaller responses: faster calls, simpler mapping, and less sensitive data passing through.
4. **A GET returns exactly 25 records, but you know there are 3,000. What's happening, and how do you get them all?**
   The default page size is 25. Page through with `limit` and `offset` until `hasMore` is false.
5. **How would you find all prospective (not spend-authorized) suppliers?**
   `q=BusinessRelationshipCode<>'SPEND_AUTHORIZED'`
6. **Before INT-02 creates a worker, how can it check the worker doesn't already exist?**
   GET `workers` with a `q` filter on a unique value (the person number or source key). Create only if no record comes back.

**Next class:** using GET and POST inside OIC, and FTP connections.
