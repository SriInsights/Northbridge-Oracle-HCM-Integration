# OIC Class 4: Calling a Fusion REST API from an OIC integration

**HCM relevance:** high. This is the exact pattern INT-02 uses to create a worker: trigger → invoke the HCM REST API → map the data → read the response.

## What was covered

- Creating a REST **invoke** connection to Fusion (base URL plus Basic Auth), testing it and saving it
- Building an Application integration that POSTs to the Suppliers API
- Defining request and response samples for the invoke
- A first look at the mapper
- The demo ran "successfully", but **no supplier was created**. The instructor will revisit next class. Likely cause below.

## Key concepts

**Two connections for this pattern:**

| Connection | Role | Needs |
| --- | --- | --- |
| REST trigger | Trigger: starts the integration | Nothing; no URL or security |
| Fusion REST | Invoke: OIC calls Fusion | Base URL of the instance, security policy (Basic Auth with a user who has the right roles) |

One connection can be set to *Trigger and Invoke* if it's used both ways.

**Connection status:** after you enter the URL and credentials, the connection is still a *Draft* (85%). **Test** checks that OIC can reach the URL and log in. Then **Save**: only a saved, 100% connection can be used in an integration.

**Connection types on the REST adapter:**
- **REST API Base URL:** you give the host, and each invoke adds its own path. This is what the class used.
- **OpenAPI URL** (a student asked; the class skipped it): you point OIC at a machine-readable description of the API, formerly called Swagger, and OIC lists the operations and payloads for you instead of you typing them in.

**Configuring the invoke:**
1. **Relative resource URI:** the path after the base URL, e.g. `/fscmRestApi/resources/11.13.18.05/suppliers` (for HCM: `/hcmRestApi/resources/11.13.18.05/workers`)
2. **Method:** POST to create, GET to read, PATCH to update
3. **Request payload:** JSON, defined from a sample (the example body from the API documentation)
4. **Response payload:** a sample of what comes back. Include only the fields you need downstream (e.g. `SupplierName`, `SupplierNumber`).

**Security levels in connections:** Basic Auth (username and password) for training. Real clients often use OAuth tokens or other schemes, and they supply the details.

**Oracle-specific adapters.** The class used the generic REST adapter. OIC also has dedicated **ERP Cloud** and **HCM Cloud** adapters that browse Fusion's business objects for you, with no URI typing. Worth knowing both approaches for interviews.

## Why the supplier wasn't created

This is the most useful lesson of the class, even though it wasn't explained in it.

**The sample JSON you give an invoke only defines the *shape* of the payload, not the data sent.** OIC uses the sample to build a schema: which fields exist and their types. The values in the sample (supplier name, taxpayer ID) are thrown away. What actually gets sent is whatever you **map** into the request in the mapper before the invoke.

In class, the mapper was left empty, so the request went out with no data. That's why the run looked fine but no supplier appeared. A student pointed at this ("we are not parameterized…"), and the instructor started opening the mapper at the end of class.

The fix is one of these:
- In the mapper, set each request field to a fixed value (a literal), or
- Define a request on the **trigger** (e.g. `supplierName`, `taxpayerId`), pass the values in when running the integration, and map trigger fields to invoke fields. This is how real integrations work.

Then open the run in **monitoring** with Debug tracing on, and check the invoke's actual request and response, including the HTTP status. "Completed" on the integration doesn't mean the target accepted the data.

## Do it yourself (HCM worker, once OIC access is live)

Build it so it actually creates a worker, using the body that already worked for you in Postman (Class 2 lab).

1. **Connection `NB_HCM_REST`:** REST adapter, Invoke role, base URL of your lab, Basic Auth. Test, then Save (100%).
2. **Integration `NB_LAB04_CREATE_WORKER`:** Application style
3. **Trigger:** POST, with a request sample like
   `{"firstName":"Jordan","lastName":"NB-Lee","hireDate":"2026-12-14"}`
   and a response sample like `{"personNumber":"","status":""}`
4. **Invoke:** POST to `/hcmRestApi/resources/11.13.18.05/workers`. Request sample = your working Postman body. Response sample = `{"PersonId":0,"PersonNumber":""}`.
5. **Mapper before the invoke:** map trigger `firstName`, `lastName` and `hireDate` to the matching worker fields. Set the lab's legal employer and business unit as fixed values.
6. **Mapper before the end:** map the invoke's `PersonNumber` into the trigger response
7. Business identifier: `lastName`. Activate with Debug, run with your sample body.
8. In monitoring, open the invoke and confirm a **201** and a person number. Then find the worker in the HCM UI.
9. Deactivate it.

## Check yourself

1. **What two connections does a "trigger, then call Fusion" integration need, and what does each hold?**
   A REST trigger (no URL or security) and a REST invoke (Fusion base URL plus credentials).
2. **A connection shows 85% and Draft. What's missing?**
   It hasn't been tested and saved. Test proves OIC can reach the URL and log in; Save makes it usable.
3. **You pasted a full sample JSON into the invoke's request, ran the integration, and nothing was created. Why?**
   The sample only defines the schema. Values must be mapped into the request in the mapper.
4. **Why limit the response sample to a few fields?**
   Only those fields become available downstream, which keeps the mapping simple.
5. **The integration says Completed but the record isn't in Fusion. Where do you look?**
   Monitoring, with Debug tracing: open the invoke step and check the request actually sent, the response body and the HTTP status.
6. **What's the difference between using the generic REST adapter and the HCM Cloud adapter for Fusion?**
   With REST you supply URIs and payload samples yourself; the HCM Cloud adapter lets you browse Fusion business objects and builds the payloads for you.

**Next class:** fixing the supplier creation, then create, update and get, plus reading input from an Excel file.
