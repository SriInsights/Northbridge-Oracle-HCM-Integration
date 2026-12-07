# OIC Class 5: Mapping values, and a first outbound file integration

**HCM relevance:** very high. The second half of this class is the skeleton of **INT-01**: read records from Fusion, write a CSV, drop it on an SFTP server.

## What was covered

1. **Fixing Class 4:** the supplier was created once the values were set in the mapper. That confirms the Class 4 diagnosis: sample payloads define structure only.
2. **A complete outbound integration:** read suppliers from Fusion with REST GET, write them to a CSV file through the FTP adapter, save it on an SFTP server
3. Passing a file path and file name into the integration when it runs
4. Mapping a repeating list of records into a file
5. Two open issues for next class: only 25 rows came back, and the file had no header row

## Key concepts

**Mapping is where data actually moves.** The mapper shows the **source** (everything available so far: trigger input, earlier responses) on the left and the **target** (what the next action needs) on the right. You fill each target field by:
- dragging a source field onto it, or
- typing a fixed value: right-click the target, then *Create target node*. Text goes in single quotes, e.g. `'Fluke Corporation'`.

**Creation source tells you how a record got into Fusion.** The supplier created through OIC showed *Web Service* as its source, compared with *Manual* (entered in the UI) and FBDI (file-based data import). Useful when reconciling.

**Inbound vs. outbound:** inbound brings data *into* Fusion (Class 4's supplier creation); outbound takes data *out* (this class's file).

**Plan the connections before you build.** This integration needs three:

| Connection | Adapter | Role | Purpose |
| --- | --- | --- | --- |
| Trigger | REST | Trigger | Start the integration and accept the file path and name |
| Fusion | REST | Invoke | GET the suppliers |
| SFTP server | FTP | Invoke | Write the file |

The FTP connection needs host, port, SFTP selected, and username and password. Test, then Save. **WinSCP** (or any SFTP client) lets you browse the server and check the files.

**Taking input when the integration starts.** Set the trigger to **POST** with a request payload, e.g. `{"filePath":"","fileName":""}`. When you run it, you type the actual values into the request body. GET on a trigger only takes URL parameters; POST takes a body.

**GET invoke with a response sample.** A GET needs no request payload. You do define the response: start from the API's example and keep only the columns you want inside `items`, e.g. `SupplierName`, `SupplierNumber`, `Status`, `BusinessRelationshipCode`, `TaxOrganizationTypeCode`, `SupplierTypeCode`, `CreationDate`.

**Writing a file with the FTP adapter:**
- Operation: **Write File** (others: read, list, move, delete, download)
- Directory and file name can be left as placeholders and supplied later through mapping
- File type: CSV (others: XML schema, sample XML, JSON)
- A **sample CSV** with the column headings is required: it defines the file's structure
- Give the record and record set names; make columns optional, with at least one mandatory

**Repeating elements.** In the mapper, a stacked-pages icon marks a list (an array). Map the source list (`items`) onto the target list (the file's record) first. OIC then writes one file row per source record, which works like an automatic for-each loop. Then map the columns one by one.

**Header mapping for the file.** Before the FTP write, map the trigger's `filePath` and `fileName` into the adapter's header fields (directory and file name). The class forgot this on the first run.

## Correcting and extending the class

- **Only 25 rows:** this is the Fusion REST default page size, not a file or Postman limit (see Class 3). Fix it with `limit` and paging, through `offset` and `hasMore`.
- **No header row:** the sample file defines the columns, but writing a heading row is a separate setting or technique. Covered next class.
- **"It's not coding."** That's mostly true, but each mapping is XSLT and XPath underneath. Knowing that helps when you need conditions or functions later.

## Do it yourself: worker extract to SFTP (a mini INT-01)

1. **Sample CSV** `nb_worker_extract_sample.csv` with headings: `PersonNumber,PersonId,CreationDate,LastUpdateDate`
2. **Connections:** reuse `NB_REST_TRIGGER` and `NB_HCM_REST`; add `NB_SFTP` (FTP adapter, SFTP, the course's server). Test and Save.
3. **Integration `NB_LAB05_WORKER_EXTRACT`:** Application style
   - **Trigger:** POST, request `{"filePath":"","fileName":""}`
   - **Invoke:** GET `/hcmRestApi/resources/11.13.18.05/workers`. Response sample: copy one item from your Postman response (Class 3 lab) and trim it to the four fields above, wrapped in `items`.
   - **FTP write:** CSV, upload your sample, record name `Worker`, record set `Workers`
   - **Mapper:** `items` → `Worker`; then each column; `filePath` → directory; `fileName` → file name
4. Business identifier: `fileName`. Activate with Debug and run with your own folder, e.g. `/NB/`, and file name `nb_workers_20261207.csv`.
5. Open the file in WinSCP: you should see up to 25 rows and no header
6. **Stretch:** add `expand=names` to the GET, add first and last name to the sample, and map the name fields from the child list

Use your own folder on the shared SFTP server, and deactivate when done.

## Check yourself

1. **The sample payload had real supplier values, yet nothing was created until you used the mapper. Why?**
   Samples only define the structure. The values sent are whatever is mapped.
2. **How do you set a fixed value in the mapper?**
   Right-click the target field, choose Create target node, and enter the value (text in single quotes).
3. **Which connections does a "Fusion to CSV on SFTP" integration need?**
   A REST trigger, a REST invoke to Fusion, and an FTP adapter invoke to the SFTP server.
4. **What does mapping one repeating element onto another do?**
   It creates one target record per source record, like a for-each loop.
5. **The file has 25 rows but Fusion has 3,000 suppliers. Why, and how do you fix it?**
   That's the REST default page size. Use `limit`, and loop with `offset` until `hasMore` is false.
6. **The integration ran, but the file landed in the wrong folder with a default name. What did you miss?**
   Mapping the directory and file name into the FTP adapter's header fields.
7. **In INT-01, why use a BI Publisher report instead of this REST approach for the vendor file?**
   BIP can join many HCM tables in SQL and handle large volumes and change-only logic in one call. Paging REST for every worker and child record is slower. See ADR-002.

**Next class:** fetching all records, adding a header row, and filtering with parameters.
