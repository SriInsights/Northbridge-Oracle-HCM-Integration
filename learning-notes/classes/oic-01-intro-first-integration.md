# OIC Class 1: What OIC is, and a first integration

**Course position:** first OIC class, right after the Fusion technical module (P2P and O2C tables, security, value sets, flexfields, lookups, BI reports, OTBI, data migration).
**HCM relevance:** high. Every integration in this project starts with the steps covered here.

## What was covered

- Why companies need an integration tool at all
- What sits inside an OIC project
- Building and running a first integration: a REST trigger, variables, and an email notification
- Activation, tracing levels and deactivation on a shared training instance

## Key concepts

**Why integrations exist.** One company rarely runs one system. Finance might be in Oracle Fusion, supply chain in SAP, HR in Workday, plus custom apps. Data has to move between them: create in one, validate, act in another. From the Fusion team's point of view, every other system is a "legacy system".

**OIC is a tool, not a product.** Fusion is an application the business uses directly. OIC is what you use to *build* integrations that you hand over to the client to run. Competing tools: MuleSoft (now owned by Salesforce), Boomi, SAP Cloud Platform Integration.

**Project:** the container you create first. It holds:

| Component | What it is |
| --- | --- |
| Integrations | The flows themselves |
| Connections | Configured links to other systems (FTP, databases, SAP, Salesforce, REST endpoints…) |
| Lookups | Code-to-meaning tables, e.g. `INR` → "Indian Rupee" and ₹. The same idea as Fusion lookups, set up differently |
| Libraries | Your own JavaScript functions, for logic the mapper can't do |
| Events | Definitions used to trigger integrations when something happens |

A project can be shared so other developers can view, edit and monitor it.

**Adapters vs. generic APIs.** If Oracle provides an adapter for the target system, use it. If not, connect through the generic REST or SOAP adapter: almost any system with a URL and credentials can be reached this way.

**Connection roles:**
- **Trigger:** the connection that *starts* the integration (something calls OIC)
- **Invoke:** the connection OIC uses to *call another system*
- **Trigger and invoke:** the same connection can do both

**Three integration styles:**

| Style | Starts when | Northbridge example |
| --- | --- | --- |
| Application | Another system calls it | INT-02: the ATS posts a placement |
| Schedule | A clock says so (daily, weekly…) | INT-01: the daily benefits feed |
| Event | An event is published | INT-03: a termination event |

**Actions used in this class:**
- **Assign:** declares variables and sets their values. Text values go in single quotes, e.g. `'NB-E00001'`.
- **Notification:** sends an email. Variables can't be dropped straight into the email body: you first map each variable to a notification *parameter*, then reference the parameter as `{parameterName}` in the subject or body.

**Business identifier (tracking field).** OIC refuses to activate an integration until at least one primary business identifier is set. Integrations run thousands of times, and this is the value you search on in monitoring to find a specific run, e.g. a person number.

**Activation and tracing.** An integration goes from *Configured* to *Active* before it can run. Tracing levels:
- **Production:** minimal logging; normal for live use
- **Audit:** more detail on payloads
- **Debug:** every action's input and output is visible. Use it while building, not in production.

**Moving between environments.** Development → test → production is done by exporting and importing a single integration or a whole project as archive files. This is how integrations are "migrated".

## Do it yourself (once your OIC access is live)

Rebuild the class exercise with Northbridge data and naming. It also becomes the starting point for the email alert in EXT-01.

1. Create a project: **Northbridge HCM Integrations**
2. Create a REST connection named `NB_REST_TRIGGER` with the **Trigger** role. No URL or security needed yet.
3. Create an **Application** integration: `NB_LAB01_NEW_HIRE_EMAIL`. Configure the trigger as **POST** with a request payload sample of `{"personNumber":"NB-E00001"}`, so there's a field to track runs by (step 6).
4. Add an **Assign** action with three variables:
   - `fullName` = `'Jordan Lee'`
   - `hireDate` = `'2026-12-14'`
   - `department` = `'Finance'`
5. Add a **Notification** action: send it to your own email, subject `New hire {personNumber}`, and a body that uses `personNumber` from the trigger plus the three variables, each passed in as a parameter
6. Set the trigger's `personNumber` as the primary **business identifier**
7. Activate with **Debug** tracing, run it with the body `{"personNumber":"NB-E00001"}`, and confirm the email arrives (check spam)
8. Open the run in monitoring and look at each action's input and output
9. **Deactivate it.** The training instance is shared and has a cap on active integrations.

Save a screenshot of the canvas and the received email in `integrations/screenshots/lab01/`.

## Gotchas

- Text values in Assign need single quotes, or OIC reads them as a path or expression
- No business identifier → activation fails
- The shared instance caps active integrations (about 800). If you can't create one, deactivate your old ones. There's no bulk deactivate.
- Always deactivate after practicing, so other students can work

## Check yourself

1. **What's the difference between a trigger and an invoke connection?**
   A trigger starts the integration (an outside system calls OIC). An invoke is OIC calling out to another system.
2. **Why won't OIC activate an integration without a business identifier?**
   Every run needs a searchable key, like a person number, so a specific transaction can be found among thousands of runs.
3. **Which integration style would you use for a nightly vendor file, and which for a real-time new hire from an ATS?**
   Schedule for the nightly file; Application for the real-time new hire.
4. **How do you show a variable's value in a notification email?**
   Map the variable to a notification parameter, then reference it as `{parameterName}` in the subject or body.
5. **Which tracing level do you use in production, and why not Debug?**
   Production. Debug logs every payload, which is heavy and can expose sensitive data such as employee details.
6. **There's no prebuilt adapter for the system you need. What do you do?**
   Use the generic REST or SOAP adapter with the system's endpoint and credentials.
7. **How do you move an integration from development to production?**
   Export it (or its whole project) as an archive, import it into the next environment, then update the connections for that environment and activate.

**Next class:** REST vs. SOAP APIs, and why they matter.
