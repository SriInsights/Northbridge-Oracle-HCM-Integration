# OIC Class 2: REST APIs and testing them in Postman

**HCM relevance:** high. INT-02 creates workers through the HCM REST API, and every REST call you build in OIC should be tested in Postman first.

## What was covered

- What an API is, and the request/response model
- Finding Oracle Fusion REST APIs in the documentation
- HTTP methods and status codes
- Creating a supplier and a payables invoice through REST in Postman, then checking them in the Fusion UI
- How APIs enforce the same security and validation as the screens

## Key concepts

**API (application programming interface):** a program another system can call to exchange data. Every integration is, underneath, one or more API calls plus logic around them. Modern products are expected to publish APIs; a product without them can't be integrated.

**Request and response:**
- **Request payload:** the data you send in (e.g. supplier name, type, country)
- **Response payload:** what comes back: the created record, or an error explaining what failed
- Before using any API, know three things: what it does, what request it expects, and what response it returns

**Where to find APIs:** Oracle publishes REST API guides per product family (Financials, SCM, HCM…). Each resource (suppliers, invoices, workers) lists its operations with example request and response bodies. Nobody memorises API names; you look them up.

**Fusion REST URL pattern:**

```
https://<your-instance>/<family>RestApi/resources/<version>/<resource>
```

| Family | Path prefix | Example resource |
| --- | --- | --- |
| Financials and supply chain | `fscmRestApi` | `suppliers`, `invoices` |
| HCM | `hcmRestApi` | `workers`, `emps` |

**HTTP methods:**

| Method | Does | Typical success code |
| --- | --- | --- |
| GET | Read records | 200 OK |
| POST | Create a record | 201 Created |
| PATCH | Update some fields of a record | 200 OK |
| PUT | Replace a record | 200 OK |
| DELETE | Remove a record | 204 No Content |

**Status codes worth knowing:**

| Code | Means | Usual cause |
| --- | --- | --- |
| 200 / 201 | Success / created | |
| 400 | Bad request | Invalid or missing data, broken JSON |
| 401 | Unauthorized | Wrong or missing username and password |
| 403 | Forbidden | User is logged in but lacks the role |
| 404 | Not found | Wrong URL or resource name |
| 415 | Unsupported media type | Missing or wrong `Content-Type` header; set `application/json` |
| 500 | Server error | Problem on the server side |

**The API enforces what the screen enforces.** The user behind the call needs the same roles and data access as in the UI. In class, a user who could only search invoices got refused when trying to create one through the API. Field validations apply too: a taxpayer ID already used by another supplier was rejected.

**Interface tables vs. base tables.** Some APIs only write to *interface* tables (a staging area), and a separate import process moves the data into the *base* tables the application uses. "Create an interface invoice" stages data; "Create an invoice" creates the real record. Read the API description to know which you're calling. HDL works the same way for HCM: files are staged, then loaded.

**One record vs. many.** A REST call creates one record per request. For a batch, the integration loops over the records and calls the API once per record. For large volumes in HCM, HDL is usually better (see ADR-001 in the decision log).

**Postman** is a free tool for testing APIs by hand. Developers use it to prove an API works with sample data before building it into OIC, where debugging is slower. Clients don't use it in production.

## REST vs. SOAP (my addition; the class deferred this)

| | REST | SOAP |
| --- | --- | --- |
| Data format | Usually JSON | XML only, wrapped in an envelope |
| Contract | Documentation and examples | A formal WSDL file describing every operation |
| Style | Resources plus HTTP methods (GET, POST…) | Named operations (e.g. `runReport`) |
| In Fusion today | Most create/read/update work | Older services, e.g. the BI Publisher report service used in INT-01 |

## Do it yourself (Postman with your HCM lab)

Do these in a **private** Postman workspace. Postman workspaces can be public, so never put lab credentials in a shared one.

1. Create a Postman **environment** with variables `baseUrl`, `username` and `password`, so credentials never sit inside requests
2. **GET** `{{baseUrl}}/hcmRestApi/resources/11.13.18.05/workers?limit=5` with Basic Auth. Read the response: find person numbers, names, and the `links` to child resources.
3. Add `&expand=names` to the same GET and compare the response
4. Find the `workers` resource in the HCM REST API guide and open the "Create a worker" example request body
5. **POST** one worker using that example, changed to Northbridge values: last name prefixed `NB-`, and the lab's existing legal employer and business unit. Expect **201 Created**.
6. Search for the worker in the HCM UI to confirm it exists
7. Break it on purpose: send it again without auth (expect 401), with a broken comma in the JSON (expect 400), and without the `Content-Type` header (expect 415). Note the exact error messages.
8. Save the collection to `integrations/postman/` in this repo **without credentials**, since the environment holds them

This worker POST is exactly what INT-02 will do from OIC.

## Gotchas

- Sending a POST with the method still set to GET: GET only reads, so nothing is created. Check the method first.
- A missing comma or bracket in JSON fails the whole request. Use a JSON formatter.
- Dates outside allowed ranges fail validation (the class invoice failed on a future date)
- Not every field in the example body is needed. Send the required ones plus any optional data the client provides.

## Check yourself

1. **What is a request payload, and what is a response payload?**
   The data sent to the API, and the result it returns: the created record or the error.
2. **Which HTTP method creates a record, and what status code confirms it?**
   POST, and 201 Created.
3. **You get a 401 from one user and a 403 from another. What's the difference?**
   401: the credentials are wrong or missing. 403: the user logged in fine but lacks the role or data access.
4. **Why test an API in Postman before building it into OIC?**
   You isolate the API from the integration logic, see exact errors immediately, and learn the request format with sample data.
5. **How would you create 10,000 suppliers through a REST API that creates one record per call?**
   Loop over the records in the integration and call the API per record, with error handling per record. For very large volumes, use a bulk tool (FBDI for Financials, HDL for HCM) instead.
6. **What's the difference between an interface table and a base table?**
   Interface tables stage incoming data; an import process validates it and moves it into the base tables the application uses.
7. **When would you still use SOAP in Fusion?**
   For services only offered as SOAP, such as running a BI Publisher report from an integration.

**Next class:** calling the same REST API from inside an OIC integration.
