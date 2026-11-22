# SPS Full-Stack Software Engineer: Complete Assessment Prep Guide

**Target:** Somali Payment Switch (SPS), in-person competency assessment, Monday 23 Nov 2026, 10:00 AM.
**Stack used in this guide:** Java 17+ / Spring Boot, PostgreSQL, Docker, RabbitMQ, React + TypeScript.
**Why this stack:** the posting accepts Java or C#, and you already know Spring Boot, Postgres and Docker.

> You said you cannot memorize everything. Good news: you do not need to. This guide is built so that you
> **understand a small number of ideas deeply** and then re-apply them everywhere. Section 0 gives you the
> ideas. Everything after it is explanation, examples and exercises that hang off those ideas.

---

## Table of contents

0. How to use this guide (triage plans + the 20 sentences)
1. What the assessment tests
2. Payment fundamentals
3. ISO 20022 (the modern standard)
4. ISO 8583 (the legacy card standard)
5. REST API design for payments
6. Database design and SQL
7. Idempotency, concurrency and locking (the most important section)
8. State machines, timeouts, reversals, reconciliation
9. Messaging and event-driven design
10. gRPC and Protocol Buffers
11. Automated testing
12. Secure design
13. System design (with worked designs)
14. Frontend: React + TypeScript
15. DevOps, observability and controlled change
16. Interview preparation
17. Exercises and the mock exam
18. Glossary
19. Exam-day checklist

---

## 0. How to use this guide

### 0.1 Pick your plan by the time you have

**Plan A: less than 24 hours (tonight + morning).** Read in this order, and stop reading to *type code* wherever you see an exercise:

1. Section 0.2 (the 20 sentences), read it three times.
2. Section 7 (idempotency/locking) and type the code yourself.
3. Section 6 (schema) and Section 8.1 (state machine).
4. Section 11 (testing): write the 5 key tests.
5. Section 12 (security checklist).
6. Section 13.1 (system design framework).
7. Sections 3.1 to 3.5 and 4.1 to 4.4 (ISO concepts only, skip the code).
8. Sleep. Do not study after midnight.

**Plan B: 3 days.** Day 1: sections 2, 3, 4, 5, 6. Day 2: sections 7, 8, 11, 12. Day 3: sections 9, 10, 13, 14, 15 and the mock exam.

**Plan C: 5+ days.** Everything in order, doing every exercise in Section 17.

### 0.2 The 20 sentences (memorize these, not the rest)

1. A payment switch receives, validates, routes and records payments between participants. It must **never lose, duplicate or lose track of money**.
2. **Clearing** = exchanging and accepting payment instructions. **Settlement** = the actual movement of funds.
3. **Idempotency** = the same request with the same key is processed once, and later repeats return the same result.
4. A **timeout is not a failure**. Check the status before retrying or reversing.
5. Store money as **integer minor units** or `BigDecimal`. Never `float` or `double`.
6. The ledger is **append-only and double-entry**. Debits and credits for a transfer sum to zero. Corrections are new entries.
7. Lock rows in a **consistent order** (for example lowest ID first) to avoid deadlocks.
8. **Optimistic** locking detects a conflict at commit time (version column). **Pessimistic** locking blocks up front (`SELECT ... FOR UPDATE`).
9. Validate in **three layers**: schema/syntax, business rules, duplicates.
10. In ISO 20022, **`EndToEndId` never changes** along the chain. `MsgId` is new for every message.
11. `pacs.008` = the payment. `pacs.002` = the status. `pacs.004` = the return. `pacs.028` = status request. `camt.053` = statement.
12. ISO 8583 = **MTI + bitmap + data elements**. `0200`/`0210` request/response, `0400` reversal, `0800` echo. DE39 `00` = approved.
13. **Outbox pattern:** write the business change and the event in the same DB transaction, publish the event afterwards.
14. **At-least-once** delivery means consumers must be **idempotent**.
15. Test pyramid: many unit tests, some integration tests, few end-to-end tests. Always test **duplicates, concurrency and failures**.
16. Never log secrets, tokens or full card numbers. Always log a **correlation ID**.
17. Authenticate at the edge (JWT/mTLS), **authorize per action** (RBAC/scopes), validate every input, use least privilege.
18. Use **parameterized queries**. Never build SQL by string concatenation.
19. Design flow: requirements, API, data model, main flow, failure modes, security, observability, scaling.
20. **Say your assumptions out loud.** Get a simple working solution first, then harden it.

---

## 1. What the assessment tests

The job posting describes a "structured competency assessment, including coding, API development, database use, automated testing, secure design, and system-design exercises". The posting also stresses:

- reliability and traceability of payment flows
- controlled change management, segregation of duties, no live data in test environments
- evidence of past work (code, repositories, summaries of confidential work)
- working with ISO 20022 / ISO 8583-style messaging, event-driven systems, gRPC

**What this means for you.** Examiners are not hunting for exotic algorithms. They want to see that you think like a payments engineer:

| They will look for | You show it by |
|---|---|
| Correctness with money | Integer amounts, transactions, ledger entries, no double processing |
| Defensive design | Validation, error handling, idempotency, timeouts |
| Testing mindset | Tests for happy path **and** duplicates, concurrency, failures |
| Security awareness | AuthN/AuthZ, input validation, safe logging, secrets handling |
| Clear communication | Stating assumptions, explaining trade-offs, small readable code |
| Operational maturity | Logging, correlation IDs, health checks, controlled releases |

**How to approach any exam task (the 6-step routine):**

1. Read the whole task twice. Underline inputs, outputs, constraints.
2. Ask clarifying questions, or write down assumptions at the top of your answer.
3. Build the **simplest working version** first.
4. Add validation and error handling.
5. Add tests (at least happy path, one failure, one duplicate).
6. Write a short README or comment: what you built, what you assumed, what you would do next.

If you run out of time, a smaller **working and tested** solution beats a bigger broken one.

---

## 2. Payment fundamentals

### 2.1 What a payment switch is

A **switch** sits in the middle of many participants (banks, mobile money operators, fintechs). Instead of every participant connecting to every other participant (N x N connections), each connects once to the switch (N connections). The switch:

- authenticates the sender
- validates the message
- finds the receiver and routes the message
- records the transaction
- reports the status back
- supports clearing and settlement, and reconciliation

### 2.2 Who is who

| Term | Meaning |
|---|---|
| Debtor | The payer |
| Creditor | The payee (receiver) |
| Debtor agent | The payer's bank or wallet provider |
| Creditor agent | The payee's bank or wallet provider |
| Participant | Any institution connected to the switch |
| Scheme | The rule book: message formats, cut-off times, fees, liability |

### 2.3 The lifecycle of one payment

Example: Ahmed at **Bank A** sends **USD 150.00** to Hawa at **Wallet B** through the **SPS switch**.

```
Ahmed -> Bank A ---(1) pacs.008 payment instruction---> SPS Switch
                                                           |
                       (2) validate: schema, rules, duplicates
                       (3) route to Wallet B
                                                           |
                                    (4) forward pacs.008 --> Wallet B
                                                           |
                                    (5) Wallet B credits Hawa
                                                           |
          Bank A <--(7) pacs.002 status: ACSC <--(6) pacs.002 status--- Wallet B
```

Step by step:

1. **Initiation:** Bank A's system sends the instruction to the switch.
2. **Validation:** XSD/schema check, business rules (amount > 0, valid currency, participant known and active, limits), duplicate check.
3. **Routing:** the switch looks at the creditor agent (BIC or participant ID) and picks the destination.
4. **Clearing:** the instruction is delivered and accepted. The switch records the obligation: Bank A owes Wallet B 150.00.
5. **Settlement:** the money actually moves between the participants' **settlement accounts** (often held at the central bank or a settlement bank).
6. **Notification:** status messages go back (`pacs.002`).
7. **Reconciliation:** each side compares its records with the switch's records (end of day).

### 2.4 Clearing vs settlement (examiners love this)

- **Clearing:** "I agree that you owe me X." Information moves. Nothing final yet.
- **Settlement:** "Money has actually moved." This is final.

Analogy: two shops swap IOUs all day (clearing). At closing time they cancel the IOUs against each other and one hands over the difference in cash (settlement).

### 2.5 Settlement models

| Model | How it works | Trade-off |
|---|---|---|
| **RTGS** (real-time gross) | Each payment settles individually and immediately | Safe and final, needs lots of liquidity |
| **DNS** (deferred net settlement) | Payments accumulate. At cut-off, positions are netted and only net amounts settle | Needs less liquidity, but introduces credit risk until settlement |

**Netting example.**
During the day: A pays B 100, B pays A 60, A pays C 30, C pays B 50.

| Participant | Sent | Received | Net position |
|---|---|---|---|
| A | 130 | 60 | -70 (owes) |
| B | 60 | 150 | +90 (is owed) |
| C | 50 | 30 | -20 (owes) |

Sum of net positions = 0, so it balances (-70 + 90 - 20 = 0). Gross settlement would need 4 transfers (total 240). Net settlement needs only 2: A pays B 70, C pays B 20.

### 2.6 Prefunding and limits

Many instant systems require participants to **prefund** (keep a balance at the switch). Before routing a payment, the switch checks that the sender's **available position** covers the amount (and respects per-transaction and daily limits). This is a business-rule validation and must be done **atomically** (see Section 7).

### 2.7 Charges (`ChrgBr` in ISO 20022)

| Code | Meaning |
|---|---|
| `DEBT` | Debtor bears all charges |
| `CRED` | Creditor bears all charges |
| `SHAR` | Shared |
| `SLEV` | Following service level (the scheme decides) |

### 2.8 Payment types you may hear

- **P2P:** person to person
- **P2M / C2B:** person/customer to merchant
- **Bulk/batch:** many payments in one file (payroll)
- **Instant:** confirmed within seconds, 24/7
- **Return/refund:** a refund is a **new payment** in the opposite direction. A **reversal/return** undoes the original through the scheme's defined flow.

### 2.9 Discussion questions (answer aloud in 60 seconds each)

1. Why is a switch better than direct bank-to-bank connections?
2. What is the difference between clearing and settlement?
3. Why does netting reduce liquidity needs, and what new risk does it introduce?
4. Why must the "does the sender have enough funds/position?" check and the debit be one atomic step?

### 2.10 Exercises

- **E2.1:** Net the following positions and list the minimum settlement transfers: A->B 200, B->C 80, C->A 120, B->A 50.
- **E2.2:** Draw (on paper) the lifecycle of a payment that is rejected at validation because the creditor agent is unknown. Which message goes back, and with what status?

*(Answers: E2.1 net: A sent 200, received 170 -> -30 owes. B sent 130, received 250 -> +120 is owed. C sent 120, received 80 -> -40 owes. Sum 0. Settlement: A pays B 30, C pays B 40. E2.2: a `pacs.002` with `RJCT` and a reason code, the payment never reaches clearing.)*

---

## 3. ISO 20022

### 3.1 What it is

ISO 20022 is a **standard for financial messages**. It defines:

- **business models** (what a payment is)
- **message definitions** (what fields exist and their meaning)
- a **syntax** (usually XML, sometimes JSON representations)

It is **rich and structured**: names, addresses, purpose codes, remittance info, and so on are separate fields, not one cramped text blob. Many national instant payment systems and cross-border schemes use it.

### 3.2 Reading a message name

`pacs.008.001.08`

| Part | Meaning |
|---|---|
| `pacs` | Business area: **Pa**yments **C**learing and **S**ettlement |
| `008` | Message number: FI-to-FI customer credit transfer |
| `001` | Variant |
| `08` | Version |

Business areas to recognize:

| Area | Meaning |
|---|---|
| `pain` | Payments initiation (customer to bank) |
| `pacs` | Payments clearing and settlement (bank to bank / via the switch) |
| `camt` | Cash management (statements, notifications, investigations) |
| `acmt` | Account management |
| `admi` | Administration (system events, acknowledgements) |

### 3.3 The important messages

| Message | Name | Purpose |
|---|---|---|
| `pain.001` | Customer Credit Transfer Initiation | Customer asks their bank to pay |
| `pacs.008` | FI to FI Customer Credit Transfer | **The main payment message** |
| `pacs.009` | FI Credit Transfer | Bank-to-bank own-account transfers (for example funding) |
| `pacs.002` | FI to FI Payment Status Report | Accepted / rejected / pending, with reason |
| `pacs.004` | Payment Return | Sends money back |
| `pacs.028` | FI to FI Payment Status Request | "What happened to this payment?" |
| `camt.056` | Payment Cancellation Request | "Please cancel this payment" |
| `camt.029` | Resolution of Investigation | Answer to a cancellation/inquiry |
| `camt.053` | Bank to Customer Statement | End-of-day statement, used for reconciliation |

If you remember only five: **`pacs.008`, `pacs.002`, `pacs.004`, `pacs.028`, `camt.053`**.

### 3.4 Structure of `pacs.008`

```
Document
 └─ FIToFICstmrCdtTrf
     ├─ GrpHdr                 <- header for the whole message
     │    ├─ MsgId             unique ID of THIS message
     │    ├─ CreDtTm           creation timestamp
     │    ├─ NbOfTxs           number of transactions inside
     │    └─ SttlmInf          settlement info (method)
     └─ CdtTrfTxInf (1..n)     <- each payment
          ├─ PmtId
          │    ├─ InstrId      instruction ID (between two parties)
          │    ├─ EndToEndId   ID from the originator, NEVER changes
          │    ├─ TxId         transaction ID (interbank)
          │    └─ UETR         UUID for global tracking
          ├─ IntrBkSttlmAmt    amount + currency attribute (Ccy)
          ├─ ChrgBr            charge bearer
          ├─ Dbtr / DbtrAcct / DbtrAgt     payer, payer account, payer's bank
          ├─ CdtrAgt / Cdtr / CdtrAcct     payee's bank, payee, payee account
          └─ RmtInf            remittance info (invoice number, note)
```

Sample (save as `sample-pacs008.xml`):

```xml
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:pacs.008.001.08">
  <FIToFICstmrCdtTrf>
    <GrpHdr>
      <MsgId>MSG-20261118-0001</MsgId>
      <CreDtTm>2026-11-18T09:30:00Z</CreDtTm>
      <NbOfTxs>1</NbOfTxs>
      <SttlmInf><SttlmMtd>CLRG</SttlmMtd></SttlmInf>
    </GrpHdr>
    <CdtTrfTxInf>
      <PmtId>
        <InstrId>INSTR-001</InstrId>
        <EndToEndId>E2E-ABC-123</EndToEndId>
        <TxId>TX-0001</TxId>
        <UETR>9f1c2e44-7b1e-4c51-9a0b-6d2f3e8a1c77</UETR>
      </PmtId>
      <IntrBkSttlmAmt Ccy="USD">150.00</IntrBkSttlmAmt>
      <ChrgBr>SLEV</ChrgBr>
      <Dbtr><Nm>Ahmed Ali</Nm></Dbtr>
      <DbtrAcct><Id><Othr><Id>100200300</Id></Othr></Id></DbtrAcct>
      <DbtrAgt><FinInstnId><BICFI>BANKSOMAXXX</BICFI></FinInstnId></DbtrAgt>
      <CdtrAgt><FinInstnId><BICFI>WALLSOMAXXX</BICFI></FinInstnId></CdtrAgt>
      <Cdtr><Nm>Hawa Nur</Nm></Cdtr>
      <CdtrAcct><Id><Othr><Id>700800900</Id></Othr></Id></CdtrAcct>
      <RmtInf><Ustrd>Invoice 4471</Ustrd></RmtInf>
    </CdtTrfTxInf>
  </FIToFICstmrCdtTrf>
</Document>
```

> Note: this is simplified. The exact mandatory fields and allowed values come from the **scheme's usage
> guidelines**. In the exam, SPS will define its own rules in the task. Follow their rules over general knowledge.

### 3.5 The identifiers (frequent question)

| ID | Set by | Changes along the chain? | Purpose |
|---|---|---|---|
| `MsgId` | Sender of each message | Yes, new for every message | Identify the envelope, detect duplicate messages |
| `InstrId` | Instructing party | Per hop | Reference between two parties |
| `EndToEndId` | Original sender | **Never** | The customer/originator's reference. Reaches the final receiver intact |
| `TxId` | First agent | Typically stays | Unique interbank transaction reference |
| `UETR` | Original bank | **Never** | UUID v4 for tracking across systems |

Mnemonic: *"**E2E** goes **E**nd to **E**nd."*

### 3.6 Status messages (`pacs.002`)

Transaction status codes:

| Code | Meaning |
|---|---|
| `ACCP` | Accepted customer profile |
| `ACSP` | Accepted, settlement in process |
| `ACSC` | Accepted, settlement completed |
| `PDNG` | Pending |
| `RJCT` | Rejected |

Common reason codes (used with `RJCT`):

| Code | Meaning |
|---|---|
| `AC01` | Incorrect account number |
| `AC04` | Closed account number |
| `AM04` | Insufficient funds |
| `AM05` | Duplication |
| `DT01` | Invalid date |
| `FF01` | Invalid file format |

### 3.7 The three validation layers

```
 Incoming XML
     │
     ▼
 1. SCHEMA validation (XSD)        malformed? wrong types?  -> reject early
     │
     ▼
 2. BUSINESS validation            amount > 0, currency allowed, participants known/active,
     │                              NbOfTxs matches count, limits, cut-off time
     ▼
 3. DUPLICATE detection            MsgId / TxId / UETR already seen? -> AM05 or return original result
     │
     ▼
 Process (idempotently)
```

Why in this order: cheap checks first, and you never touch the database for garbage input.

### 3.8 Mapping and versioning

Never let XML field names leak into your core code. Use an **adapter/anti-corruption layer**:

```
XML message --> [Pacs008Adapter v08] --> internal PaymentInstruction --> core logic
                                                                     --> [Pacs002Builder] --> XML status
```

If the scheme moves to version `09`, you add a new adapter and the core is untouched. Support multiple versions side by side during migration.

### 3.9 Working with XML in Java

**Security first: XXE.** XML parsers can be tricked into reading local files or calling URLs through external entities. Always disable DTDs:

```java
public final class SafeXml {
    public static DocumentBuilderFactory factory() throws ParserConfigurationException {
        DocumentBuilderFactory f = DocumentBuilderFactory.newInstance();
        f.setNamespaceAware(true);
        f.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
        f.setXIncludeAware(false);
        f.setExpandEntityReferences(false);
        return f;
    }
}
```

**Parsing with XPath** (using `local-name()` avoids namespace-context boilerplate):

```java
public record Tx(String endToEndId, String txId, BigDecimal amount, String currency,
                 String debtorAgent, String creditorAgent) {}
public record ParsedMessage(String msgId, int declaredCount, List<Tx> txs) {}

public class Pacs008Parser {
    public ParsedMessage parse(String xml) throws Exception {
        Document doc = SafeXml.factory().newDocumentBuilder()
                .parse(new InputSource(new StringReader(xml)));
        XPath xp = XPathFactory.newInstance().newXPath();

        String msgId = xp.evaluate("//*[local-name()='GrpHdr']/*[local-name()='MsgId']", doc);
        int declared = Integer.parseInt(
                xp.evaluate("//*[local-name()='GrpHdr']/*[local-name()='NbOfTxs']", doc).trim());

        NodeList nodes = (NodeList) xp.evaluate(
                "//*[local-name()='CdtTrfTxInf']", doc, XPathConstants.NODESET);
        List<Tx> txs = new ArrayList<>();
        for (int i = 0; i < nodes.getLength(); i++) {
            Node n = nodes.item(i);
            txs.add(new Tx(
                xp.evaluate("*[local-name()='PmtId']/*[local-name()='EndToEndId']", n).trim(),
                xp.evaluate("*[local-name()='PmtId']/*[local-name()='TxId']", n).trim(),
                new BigDecimal(xp.evaluate("*[local-name()='IntrBkSttlmAmt']", n).trim()),
                xp.evaluate("*[local-name()='IntrBkSttlmAmt']/@Ccy", n).trim(),
                xp.evaluate("*[local-name()='DbtrAgt']//*[local-name()='BICFI']", n).trim(),
                xp.evaluate("*[local-name()='CdtrAgt']//*[local-name()='BICFI']", n).trim()));
        }
        return new ParsedMessage(msgId, declared, txs);
    }
}
```

**Business validation returning a status:**

```java
public record ValidationResult(String status, String reasonCode, String detail) {
    static ValidationResult ok() { return new ValidationResult("ACSP", null, null); }
    static ValidationResult reject(String reason, String detail) {
        return new ValidationResult("RJCT", reason, detail);
    }
}

public class Pacs008Validator {
    private static final Set<String> CURRENCIES = Set.of("USD", "SOS");

    public ValidationResult validate(ParsedMessage m) {
        if (m.txs().size() != m.declaredCount())
            return ValidationResult.reject("FF01", "NbOfTxs does not match transaction count");
        for (Tx t : m.txs()) {
            if (t.endToEndId().isBlank())
                return ValidationResult.reject("FF01", "EndToEndId is blank");
            if (t.amount().signum() <= 0)
                return ValidationResult.reject("AM01", "Amount must be positive");
            if (!CURRENCIES.contains(t.currency()))
                return ValidationResult.reject("AM03", "Currency not allowed");
            if (t.debtorAgent().equals(t.creditorAgent()))
                return ValidationResult.reject("RC01", "Debtor and creditor agent must differ");
        }
        return ValidationResult.ok();
    }
}
```

(`AM01` zero amount, `AM03` not allowed currency, `RC01` bank identifier incorrect. Use whatever codes the exam gives you.)

**Schema validation with an XSD:**

```java
SchemaFactory sf = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
sf.setProperty(XMLConstants.ACCESS_EXTERNAL_DTD, "");
sf.setProperty(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
Schema schema = sf.newSchema(new File("pacs.008.001.08.xsd"));
Validator v = schema.newValidator();
v.validate(new StreamSource(new StringReader(xml)));   // throws SAXException if invalid
```

**XML technology cheat sheet:**

| Tech | Use |
|---|---|
| XSD | Defines the allowed structure/types. Used to validate |
| XPath | Query language to pick nodes out of XML |
| XSLT | Transform XML into other XML/text (for example mapping between versions) |
| JAXB (`jakarta.xml.bind`) | Map XML to Java classes (needs an explicit dependency on Java 11+) |

### 3.10 Discussion questions

1. Which ID would you use to detect a duplicate **message**, and which to detect a duplicate **payment**? (Answer: `MsgId` for messages; `TxId`/`UETR`/`EndToEndId` + sender for payments.)
2. Why does a switch send back `pacs.002` with `RJCT` instead of silently dropping bad messages?
3. A participant still sends version 08 while others moved to 09. How do you design for it?
4. Why must `NbOfTxs` be checked against the real count?

### 3.11 Exercises

- **E3.1:** Implement the parser and validator above. Write 5 JUnit tests: valid, zero amount, bad currency, wrong count, blank EndToEndId.
- **E3.2:** Add a **duplicate check**: keep processed `MsgId`s in a table with a unique constraint. A repeat returns the original result.
- **E3.3:** Write a `Pacs002Builder` that returns the XML status report for a given original `MsgId`, status and reason.
- **E3.4:** Make the parser reject any XML containing a `<!DOCTYPE`. Write a test with an XXE payload to prove it.

---

## 4. ISO 8583

### 4.1 What it is

ISO 8583 is an **older, compact message format** for card and ATM/POS transactions. It is not XML. A message is:

```
 [ MTI ][ Bitmap(s) ][ Data element 2 ][ Data element 3 ] ... (only the ones the bitmap says are present)
```

It is used for ATM withdrawals, card purchases, balance inquiries, and in many mobile-money or interbank switches.

### 4.2 The MTI (Message Type Indicator)

Four digits: **version, class, function, origin**.

Example `0200`:

| Digit | Position | Value | Meaning |
|---|---|---|---|
| 0 | Version | 0 | ISO 8583:1987 |
| 2 | Class | 2 | Financial transaction |
| 0 | Function | 0 | Request |
| 0 | Origin | 0 | Acquirer |

Class digit values: `1` authorization, `2` financial, `3` file actions, `4` reversal/chargeback, `5` reconciliation, `6` administrative, `7` fee collection, `8` network management.

Function digit: `0` request, `1` request response, `2` advice, `3` advice response.

The ones to remember:

| MTI | Meaning |
|---|---|
| `0100` / `0110` | Authorization request / response |
| `0200` / `0210` | Financial request / response (purchase, withdrawal, transfer) |
| `0400` / `0410` | Reversal request / response |
| `0420` / `0430` | Reversal advice / advice response |
| `0800` / `0810` | Network management request / response (sign-on, echo test) |

Rule: **a response MTI is the request MTI + 10.**

### 4.3 The bitmap

The bitmap says **which data elements (DE) are present**. It is 64 bits (8 bytes, 16 hex characters). If **bit 1** is set, a **secondary bitmap** follows (covering DE 65 to 128).

**How to decode:**

1. Write each hex byte as 8 bits.
2. Number bits left to right starting at 1.
3. Every `1` is a present field.

**Worked example:** `7220000000000000`

```
72 = 0111 0010   -> bits 2,3,4,7
20 = 0010 0000   -> bits 11   (bit 9 is the first bit of byte 2, so bit 11 is the third)
rest zeros
```
Present data elements: **2, 3, 4, 7, 11**. (Bit 1 is 0, so there is no secondary bitmap.)

**Second example:** `B238000000000000`

```
B2 = 1011 0010 -> bits 1,3,4,7   (bit 1 set: secondary bitmap present!)
38 = 0011 1000 -> bits 11,12,13
```
Present: secondary bitmap flag, DE **3, 4, 7, 11, 12, 13**.

**Code:**

```java
static List<Integer> presentFields(String hexBitmap) {
    byte[] bytes = HexFormat.of().parseHex(hexBitmap);   // Java 17+
    List<Integer> fields = new ArrayList<>();
    for (int bit = 0; bit < bytes.length * 8; bit++) {
        boolean set = (bytes[bit / 8] & (0x80 >> (bit % 8))) != 0;
        if (set) fields.add(bit + 1);
    }
    return fields;
}
```

### 4.4 The data elements to know

| DE | Name | Notes |
|---|---|---|
| 2 | PAN (card number) | Variable length. **Never log it in full**. Mask: `411111******1111` |
| 3 | Processing code | What is being done: `00xxxx` purchase, `01xxxx` withdrawal, `31xxxx` balance inquiry, `40xxxx` transfer |
| 4 | Transaction amount | 12 digits, minor units: `000000015000` = 150.00 |
| 7 | Transmission date/time | `MMDDhhmmss` |
| 11 | **STAN** | System Trace Audit Number: 6 digits, unique per terminal/sender per day |
| 12 / 13 | Local time / date | |
| 37 | **RRN** | Retrieval Reference Number: 12 chars, used to look up and match |
| 38 | Authorization ID | |
| 39 | **Response code** | `00` approved |
| 41 | Terminal ID | |
| 42 | Merchant/Card acceptor ID | |
| 49 | Currency code | ISO 4217 numeric (`840` USD, `706` SOS) |

### 4.5 Response codes (DE39)

| Code | Meaning |
|---|---|
| `00` | Approved |
| `05` | Do not honor |
| `12` | Invalid transaction |
| `14` | Invalid card number |
| `51` | Insufficient funds |
| `91` | Issuer or switch unavailable |
| `96` | System malfunction |

### 4.6 Flows you must be able to explain

**Normal purchase:**

```
POS/Acquirer --0200--> Switch --0200--> Issuer
POS/Acquirer <-0210--- Switch <-0210--- Issuer      (DE39 = 00)
```

**Timeout and reversal (the classic exam question):**

```
Acquirer --0200--> Switch --0200--> Issuer     ... no 0210 comes back before the timeout
Acquirer --0400 (same STAN/RRN, DE90 original data)--> Switch --> Issuer
Acquirer <-0410-- ...
```

Key rules:
- A timeout means the outcome is **unknown**. You do not assume failure.
- The reversal must reference the original transaction (STAN, RRN, original data in DE90).
- The reversal itself must be **idempotent**: a repeated `0400` for the same original must not reverse twice.
- If the original never arrived, the reversal is still answered "approved" (nothing to reverse) so the sender can stop retrying.
- Repeats of a reversal may use `0401` (repeat) depending on the scheme.

**Network management (`0800`):** sign-on, sign-off, and **echo test** (DE70 `301`) to check that the link is alive. Send periodically; if the echo fails, mark the link down and stop routing to it.

### 4.7 ISO 20022 vs ISO 8583

| Aspect | ISO 8583 | ISO 20022 |
|---|---|---|
| Format | Compact, bitmap + fixed/variable fields | XML (verbose, self-describing) |
| Data richness | Limited, narrow fields | Very rich, structured |
| Typical use | Cards, ATM, POS | Account-to-account, instant payments, cross-border |
| Extensibility | Hard (private-use fields) | Designed for extension and versioning |
| Validation | Manual, field by field | Schema (XSD) |
| Parsing cost | Cheap | Heavier |

### 4.8 Discussion questions

1. Why are STAN and RRN needed?
2. A `0200` times out, then a late `0210` approval arrives *after* you sent `0400`. What do you do?
3. Why is "response MTI = request MTI + 10" useful in code?
4. How would a switch translate an 8583 `0200` into an ISO 20022 `pacs.008`? What information might be missing?

### 4.9 Exercises

- **E4.1:** Decode these bitmaps by hand: `7020000000000000`, `F23C000000000000`. Then verify with your code.
  *(`7020...` -> 2,3,4,11. `F23C...`: F2 = 1111 0010 -> 1,2,3,4,7 and 3C = 0011 1100 -> 11,12,13,14; bit 1 means secondary bitmap present.)*
- **E4.2:** Write a function that builds a `0210` from a parsed `0200`: same STAN/RRN, `DE39 = 00` if amount <= available balance else `51`.
- **E4.3:** Implement an idempotent reversal handler keyed by (STAN, RRN, terminal). Test: send the reversal twice, balance restored once.
- **E4.4:** Write a masking function: `maskPan("4111111111111111")` returns `411111******1111`.

---

## 5. REST API design for payments

### 5.1 Principles

- **Resources are nouns:** `/api/v1/transfers`, `/api/v1/accounts/{id}`. Verbs live in the HTTP method.
- **Version in the URL** (`/v1`) so you can change things without breaking participants.
- **Never expose entities directly.** Use DTOs (request/response records). Entities change with the database; DTOs are your contract.
- **Validate at the boundary** with Bean Validation, then again in business logic where needed.
- **One error format** everywhere. Spring 6 has `ProblemDetail` (RFC 7807).
- **Be explicit about money:** amount as an integer in minor units plus a currency code, or a decimal **string**. Never a floating-point number in JSON.

### 5.2 HTTP methods and status codes

| Situation | Status |
|---|---|
| Created a transfer | `201 Created` (+ `Location` header) |
| Same idempotency key replayed, same body | `200 OK` (original result) |
| Same key, **different** body | `409 Conflict` or `422 Unprocessable Entity` |
| Validation failed | `400 Bad Request` (or `422`) |
| Not authenticated | `401 Unauthorized` |
| Authenticated but not allowed | `403 Forbidden` |
| Resource not found | `404 Not Found` |
| Insufficient funds (business rule) | `422` with a clear reason code |
| Rate limit exceeded | `429 Too Many Requests` |
| Unexpected error | `500` (never leak stack traces) |
| Downstream unavailable | `503 Service Unavailable` |

Idempotent HTTP methods by definition: `GET`, `PUT`, `DELETE`. `POST` is **not**, which is exactly why payment `POST`s need an `Idempotency-Key`.

### 5.3 A good transfer API contract

Request:

```http
POST /api/v1/transfers
Authorization: Bearer <jwt>
Idempotency-Key: 6f1b3a9e-2f2a-4c8e-9a77-2c9f0b1d4e55
X-Correlation-Id: 7c1d...      (optional; generate if missing)
Content-Type: application/json

{
  "endToEndId": "E2E-ABC-123",
  "fromAccountId": 1,
  "toAccountId": 2,
  "amountMinor": 15000,
  "currency": "USD"
}
```

Response `201`:

```json
{
  "transferId": "0b9c...-uuid",
  "status": "COMPLETED",
  "endToEndId": "E2E-ABC-123",
  "amountMinor": 15000,
  "currency": "USD",
  "createdAt": "2026-11-18T09:30:01Z"
}
```

Error `422`:

```json
{
  "type": "https://sps.example/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Account 1 does not have enough available balance",
  "reasonCode": "AM04",
  "correlationId": "7c1d..."
}
```

### 5.4 Spring Boot skeleton

```java
public record TransferRequest(
        @NotBlank @Size(max = 64) String endToEndId,
        @NotNull Long fromAccountId,
        @NotNull Long toAccountId,
        @Positive long amountMinor,
        @NotBlank @Pattern(regexp = "[A-Z]{3}") String currency) {}

public record TransferResponse(UUID transferId, String status, String endToEndId,
                               long amountMinor, String currency, Instant createdAt) {}

@RestController
@RequestMapping("/api/v1/transfers")
@Validated
class TransferController {
    private final TransferFacade facade;
    TransferController(TransferFacade facade) { this.facade = facade; }

    @PostMapping
    ResponseEntity<TransferResponse> create(
            @RequestHeader("Idempotency-Key") @NotBlank @Size(max = 80) String key,
            @RequestHeader(value = "X-Correlation-Id", required = false) String cid,
            @Valid @RequestBody TransferRequest req) {
        String correlationId = (cid == null || cid.isBlank()) ? UUID.randomUUID().toString() : cid;
        TransferResult r = facade.transfer(key, req, correlationId);
        return ResponseEntity
                .status(r.replayed() ? HttpStatus.OK : HttpStatus.CREATED)
                .header("X-Correlation-Id", correlationId)
                .body(r.response());
    }
}
```

Global error handling:

```java
@RestControllerAdvice
class ApiExceptionHandler {

    @ExceptionHandler(InsufficientFundsException.class)
    ProblemDetail insufficient(InsufficientFundsException e) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, e.getMessage());
        p.setTitle("Insufficient funds");
        p.setProperty("reasonCode", "AM04");
        return p;
    }

    @ExceptionHandler(IdempotencyConflictException.class)
    ProblemDetail conflict(IdempotencyConflictException e) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT,
                "Idempotency-Key was already used with a different request");
        p.setTitle("Idempotency conflict");
        return p;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail validation(MethodArgumentNotValidException e) {
        ProblemDetail p = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        p.setTitle("Validation failed");
        p.setProperty("errors", e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + ": " + f.getDefaultMessage()).toList());
        return p;
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception e) {            // never leak internals
        log.error("Unexpected error", e);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Internal error");
    }
}
```

### 5.5 Other API topics that appear in interviews

- **Pagination:** `GET /transfers?page=0&size=50&status=COMPLETED`. Prefer **keyset/cursor pagination** (`created_at < :cursor`) over `OFFSET` for large tables.
- **Rate limiting:** protect the switch from a misbehaving participant. Return `429` with `Retry-After`.
- **Timeouts:** every outbound call needs a timeout. No timeout means threads pile up and you take the whole system down.
- **Webhooks/callbacks:** sign them (HMAC), retry with backoff, make receivers idempotent.
- **OpenAPI:** document the API (`springdoc-openapi`), it doubles as your contract.

### 5.6 Exercises

- **E5.1:** Implement `POST /api/v1/transfers` and `GET /api/v1/transfers/{id}` with DTOs and validation. Return `ProblemDetail` for errors.
- **E5.2:** Add `GET /api/v1/transfers?status=&from=&to=&page=&size=`. Make sure the query uses an index (see Section 6).
- **E5.3:** Write 4 MockMvc tests: 201 happy path, 400 invalid currency, 400 missing `Idempotency-Key`, 422 insufficient funds.

---

## 6. Database design and SQL

### 6.1 Principles for payment data

1. **Constraints in the database, not just in code.** `CHECK (amount_minor > 0)`, `UNIQUE`, `FOREIGN KEY`, `NOT NULL`. The database is your last line of defense against bugs.
2. **Money as `BIGINT` minor units** (or `NUMERIC(19,4)`), never `FLOAT`.
3. **Append-only ledger.** No `UPDATE`/`DELETE` on ledger entries.
4. **Every row traceable:** `created_at`, `updated_at`, `correlation_id`, who/what created it.
5. **Migrations with Flyway/Liquibase**, never manual `ALTER TABLE` in production.

### 6.2 Schema (Flyway `V1__init.sql`)

```sql
CREATE TABLE account (
    id             BIGSERIAL PRIMARY KEY,
    account_no     VARCHAR(34) NOT NULL UNIQUE,
    currency       CHAR(3)     NOT NULL,
    balance_minor  BIGINT      NOT NULL CHECK (balance_minor >= 0),
    status         VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    version        BIGINT      NOT NULL DEFAULT 0,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE transfer (
    id               UUID PRIMARY KEY,
    end_to_end_id    VARCHAR(64) NOT NULL,
    idempotency_key  VARCHAR(80) NOT NULL UNIQUE,
    request_hash     CHAR(64)    NOT NULL,
    from_account_id  BIGINT      NOT NULL REFERENCES account(id),
    to_account_id    BIGINT      NOT NULL REFERENCES account(id),
    amount_minor     BIGINT      NOT NULL CHECK (amount_minor > 0),
    currency         CHAR(3)     NOT NULL,
    status           VARCHAR(20) NOT NULL,
    reason_code      VARCHAR(10),
    correlation_id   VARCHAR(64) NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_diff_accounts CHECK (from_account_id <> to_account_id)
);
CREATE INDEX idx_transfer_status_created ON transfer(status, created_at);
CREATE INDEX idx_transfer_e2e ON transfer(end_to_end_id);

CREATE TABLE ledger_entry (
    id            BIGSERIAL PRIMARY KEY,
    transfer_id   UUID        NOT NULL REFERENCES transfer(id),
    account_id    BIGINT      NOT NULL REFERENCES account(id),
    direction     VARCHAR(6)  NOT NULL CHECK (direction IN ('DEBIT','CREDIT')),
    amount_minor  BIGINT      NOT NULL CHECK (amount_minor > 0),
    entry_type    VARCHAR(12) NOT NULL DEFAULT 'POSTING',   -- POSTING or REVERSAL
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ledger_account ON ledger_entry(account_id, created_at);
CREATE INDEX idx_ledger_transfer ON ledger_entry(transfer_id);

CREATE TABLE outbox_event (
    id            BIGSERIAL PRIMARY KEY,
    aggregate_id  UUID         NOT NULL,
    event_type    VARCHAR(60)  NOT NULL,
    payload       JSONB        NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    published_at  TIMESTAMPTZ
);
CREATE INDEX idx_outbox_unpublished ON outbox_event(created_at) WHERE published_at IS NULL;

CREATE TABLE audit_log (
    id             BIGSERIAL PRIMARY KEY,
    actor          VARCHAR(80)  NOT NULL,
    action         VARCHAR(60)  NOT NULL,
    entity_type    VARCHAR(40)  NOT NULL,
    entity_id      VARCHAR(64)  NOT NULL,
    correlation_id VARCHAR(64),
    details        JSONB,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Why each design choice (be ready to explain):**

- `UNIQUE(idempotency_key)`: the database enforces "process once" even if two app instances race.
- `request_hash`: detects the same key reused with a different body.
- `CHECK (balance_minor >= 0)`: even if your Java code has a bug, the DB refuses to create a negative balance.
- Partial index on `outbox_event WHERE published_at IS NULL`: tiny index containing only work still to do.
- Ledger has **no** update path: history is immutable, corrections are reversal entries.

**Integrity check you can run any time (should always return zero rows):**

```sql
-- every transfer must have balanced ledger entries
SELECT transfer_id
FROM ledger_entry
GROUP BY transfer_id
HAVING SUM(CASE WHEN direction = 'DEBIT' THEN amount_minor ELSE -amount_minor END) <> 0;
```

### 6.3 Transactions and ACID

| Letter | Meaning | Payment example |
|---|---|---|
| **A**tomicity | All or nothing | Debit and credit both happen or neither does |
| **C**onsistency | Constraints always hold | Balance never negative |
| **I**solation | Concurrent transactions do not corrupt each other | Two transfers from the same account do not both spend the same money |
| **D**urability | Committed data survives a crash | After `COMMIT`, a crash does not lose the transfer |

### 6.4 Isolation levels and anomalies

| Anomaly | What happens |
|---|---|
| Dirty read | You read another transaction's uncommitted data |
| Non-repeatable read | You read a row twice and it changed in between |
| Phantom read | A repeated query returns a different set of rows |
| Write skew | Two transactions each read overlapping data, then write disjoint rows, breaking an invariant |
| Lost update | Two transactions read the same value, both write, one overwrite is lost |

| Level | Prevents | Notes |
|---|---|---|
| Read Uncommitted | nothing | PostgreSQL treats it as Read Committed |
| **Read Committed** (PG default) | dirty reads | Each statement sees data committed before **that statement** started |
| Repeatable Read | + non-repeatable, phantom (in PG) | Snapshot for the whole transaction. May fail with serialization errors that you must retry |
| Serializable | everything | As if transactions ran one after another. Needs retry logic on failure |

**Practical rule:** default Read Committed + explicit row locks (`FOR UPDATE`) on the rows that matter is simple and robust. Use Serializable only when you can handle retries.

### 6.5 Locking in SQL

```sql
BEGIN;
SELECT id, balance_minor FROM account WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
-- ... business checks ...
UPDATE account SET balance_minor = balance_minor - 15000 WHERE id = 1;
UPDATE account SET balance_minor = balance_minor + 15000 WHERE id = 2;
INSERT INTO ledger_entry ... ;
COMMIT;
```

- `FOR UPDATE` blocks other writers on those rows until commit.
- `ORDER BY id` makes every transaction lock in the same order. This is what prevents deadlocks.
- `SELECT ... FOR UPDATE SKIP LOCKED` lets many workers pull jobs (for example the outbox) without waiting on each other.

**Deadlock:** T1 locks account 1 then waits for 2. T2 locks account 2 then waits for 1. Both wait forever, so Postgres kills one. The fix is a **consistent lock order** (always lowest ID first).

### 6.6 Optimistic vs pessimistic locking

| | Optimistic | Pessimistic |
|---|---|---|
| Idea | Assume no conflict, detect at write | Block others up front |
| Mechanism | `@Version` column, `UPDATE ... WHERE version = ?` | `SELECT ... FOR UPDATE` |
| Good when | Conflicts are rare | Conflicts are likely (hot accounts) |
| Cost | Retry on failure | Waiting, possible deadlocks |
| Payments | Fine for low-contention data (profiles, config) | **Preferred for balances** |

### 6.7 Indexes (what examiners ask)

- An index speeds reads but slows writes and takes space.
- Index columns you filter, join and sort on. Put the most selective/equality columns first in a composite index.
- Use `EXPLAIN ANALYZE` to see whether the query uses an index or does a sequential scan.
- Partial indexes (`WHERE published_at IS NULL`) are great for "pending work" queues.
- Avoid functions on indexed columns in `WHERE` (for example `WHERE date(created_at) = ...` defeats the index).

### 6.8 SQL you should be able to write from memory

```sql
-- Balance of an account from the ledger
SELECT SUM(CASE WHEN direction='CREDIT' THEN amount_minor ELSE -amount_minor END) AS balance
FROM ledger_entry WHERE account_id = :id;

-- Daily totals per status
SELECT date_trunc('day', created_at) AS day, status, COUNT(*) AS n, SUM(amount_minor) AS total
FROM transfer GROUP BY 1, 2 ORDER BY 1, 2;

-- Duplicate end-to-end IDs
SELECT end_to_end_id, COUNT(*) FROM transfer GROUP BY end_to_end_id HAVING COUNT(*) > 1;

-- Transfers stuck in PENDING for more than 5 minutes
SELECT id, created_at FROM transfer
WHERE status = 'PENDING' AND created_at < now() - interval '5 minutes';

-- Top 5 senders today (window/aggregate)
SELECT from_account_id, SUM(amount_minor) AS total
FROM transfer WHERE created_at >= date_trunc('day', now())
GROUP BY from_account_id ORDER BY total DESC LIMIT 5;

-- Running balance per account (window function)
SELECT account_id, created_at,
       SUM(CASE WHEN direction='CREDIT' THEN amount_minor ELSE -amount_minor END)
         OVER (PARTITION BY account_id ORDER BY created_at, id) AS running_balance
FROM ledger_entry;
```

### 6.9 JPA mapping essentials

```java
@Entity @Table(name = "account")
public class Account {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String accountNo;
    private String currency;
    private long balanceMinor;
    private String status;
    @Version private long version;       // optimistic locking safety net
    // getters; business methods instead of public setters
    public void debit(long amount) {
        if (balanceMinor < amount) throw new InsufficientFundsException(id);
        balanceMinor -= amount;
    }
    public void credit(long amount) { balanceMinor += amount; }
}
```

Prefer **business methods** (`debit`, `credit`) over raw setters: invariants live in one place.

SQL injection reminder: Spring Data/JPA parameter binding is safe. In native queries or JDBC, always use `?`/named parameters, never string concatenation.

### 6.10 Exercises

- **E6.1:** Create the schema with Flyway. Seed two accounts with 100000 minor units each.
- **E6.2:** Write the integrity query above and show it returns zero rows after 3 transfers.
- **E6.3:** Reproduce a deadlock deliberately in two `psql` sessions (lock 1 then 2, and 2 then 1), then fix it with `ORDER BY id FOR UPDATE`.
- **E6.4:** Run `EXPLAIN ANALYZE` on the stuck-PENDING query with and without `idx_transfer_status_created`. Note the difference.

---

## 7. Idempotency, concurrency and locking

This is the **single most important section**. If you can build and explain this well, you stand out.

### 7.1 The problem

```
Client ---POST transfer 150---> Server   (debits, commits)
Client <-- timeout (response lost) ---
Client ---POST transfer 150---> Server   (retry)   <- without protection: debited TWICE
```

Networks fail. Clients **will** retry. The server must make retries safe.

### 7.2 The idempotency pattern

1. The client generates a unique `Idempotency-Key` per **logical operation** (a UUID) and reuses it on retries.
2. The server stores: key, a **hash of the request body**, and the **result**.
3. On a request:
   - key unseen: process it and store the result
   - key seen with the **same** hash: return the stored result, do not process again
   - key seen with a **different** hash: reject with `409`/`422` (client bug or attack)
4. The "check, then insert" must be **atomic**, enforced by a `UNIQUE` constraint plus locking.

### 7.3 The race you must understand

Two identical requests arrive simultaneously on different threads/instances:

```
T1: find key -> none       T2: find key -> none      (both think it is new!)
T1: process, insert        T2: process, insert       (double spend, or a unique violation)
```

Defenses (use more than one):

1. **Lock the business rows first** (the accounts), *then* check the key. The second request blocks on the lock until the first commits, and after it wakes up its key lookup sees the committed row.
2. **Unique constraint on `idempotency_key`** as the safety net. If a race still slips through (different accounts, same key), the insert fails and you handle the exception by re-reading the stored result.
3. For hot paths, `INSERT ... ON CONFLICT DO NOTHING` then read back.

### 7.4 The service

```java
@Service
public class TransferService {

    private final AccountRepository accounts;
    private final TransferRepository transfers;
    private final LedgerRepository ledger;
    private final OutboxRepository outbox;
    private final ObjectMapper mapper;

    // constructor injection omitted for brevity

    @Transactional
    public TransferResult execute(String idemKey, TransferRequest req, String correlationId) {

        // 1. Lock BOTH accounts in a consistent order (lowest id first) to avoid deadlocks.
        long firstId  = Math.min(req.fromAccountId(), req.toAccountId());
        long secondId = Math.max(req.fromAccountId(), req.toAccountId());
        Account first  = accounts.lockById(firstId).orElseThrow(() -> new AccountNotFoundException(firstId));
        Account second = accounts.lockById(secondId).orElseThrow(() -> new AccountNotFoundException(secondId));
        Account from = first.getId().equals(req.fromAccountId()) ? first : second;
        Account to   = first.getId().equals(req.toAccountId())   ? first : second;

        // 2. Idempotency check AFTER taking locks (a concurrent duplicate waited above).
        String hash = RequestHasher.sha256(req);
        Optional<Transfer> existing = transfers.findByIdempotencyKey(idemKey);
        if (existing.isPresent()) {
            if (!existing.get().getRequestHash().equals(hash)) throw new IdempotencyConflictException();
            return TransferResult.replayed(existing.get());
        }

        // 3. Business validation
        if (!"ACTIVE".equals(from.getStatus()) || !"ACTIVE".equals(to.getStatus()))
            throw new AccountNotActiveException();
        if (!from.getCurrency().equals(req.currency()) || !to.getCurrency().equals(req.currency()))
            throw new CurrencyMismatchException();
        from.debit(req.amountMinor());          // throws InsufficientFundsException
        to.credit(req.amountMinor());

        // 4. Persist transfer + balanced ledger entries + outbox event, same transaction
        Transfer t = Transfer.completed(UUID.randomUUID(), idemKey, hash, req, correlationId);
        transfers.save(t);
        ledger.save(LedgerEntry.debit(t.getId(), from.getId(), req.amountMinor()));
        ledger.save(LedgerEntry.credit(t.getId(), to.getId(), req.amountMinor()));
        outbox.save(OutboxEvent.of(t.getId(), "TransferCompleted", toJson(t)));

        return TransferResult.created(t);
    }

    private String toJson(Object o) {
        try { return mapper.writeValueAsString(o); }
        catch (JsonProcessingException e) { throw new IllegalStateException(e); }
    }
}
```

Repository with the lock:

```java
public interface AccountRepository extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select a from Account a where a.id = :id")
    Optional<Account> lockById(@Param("id") Long id);
}
```

Request hashing (stable, so equal requests give equal hashes):

```java
final class RequestHasher {
    static String sha256(TransferRequest r) {
        String canonical = String.join("|", r.endToEndId(), String.valueOf(r.fromAccountId()),
                String.valueOf(r.toAccountId()), String.valueOf(r.amountMinor()), r.currency());
        try {
            byte[] d = MessageDigest.getInstance("SHA-256").digest(canonical.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(d);
        } catch (NoSuchAlgorithmException e) { throw new IllegalStateException(e); }
    }
}
```

A facade that handles the leftover race (unique violation) **outside** the failed transaction:

```java
@Service
public class TransferFacade {
    private final TransferService service;
    private final TransferRepository transfers;

    public TransferResult transfer(String key, TransferRequest req, String cid) {
        try {
            return service.execute(key, req, cid);
        } catch (DataIntegrityViolationException dup) {
            // A concurrent request with the same key won the race. Read its committed result.
            Transfer t = transfers.findByIdempotencyKey(key).orElseThrow(() -> dup);
            if (!t.getRequestHash().equals(RequestHasher.sha256(req))) throw new IdempotencyConflictException();
            return TransferResult.replayed(t);
        }
    }
}
```

Why the facade is separate: once a statement fails inside a transaction, Postgres marks the whole transaction aborted. You must handle the exception **after** that transaction has rolled back, in a new one.

### 7.5 Explaining it in 60 seconds (practice this)

"The client sends an idempotency key. In one transaction I lock both accounts in ID order, so concurrent requests serialize and I avoid deadlocks. After the lock I look up the key: if it exists with the same request hash I return the stored result; with a different hash I return a conflict. Otherwise I validate, move the money using balanced ledger entries, and write an outbox event in the same transaction. A unique constraint on the key is the safety net and a facade turns a late unique violation into a replay of the stored result."

### 7.6 Other forms of idempotency

- **Natural idempotency:** `PUT /accounts/5/status {"status":"BLOCKED"}`. Doing it twice has the same effect.
- **Message idempotency (consumers):** record processed `messageId` in a table with a unique constraint, in the same transaction as the business effect.
- **Conditional updates:** `UPDATE transfer SET status='COMPLETED' WHERE id=? AND status='PENDING'` (affects 0 rows if already processed).

### 7.7 Discussion questions

1. Why take locks **before** checking the idempotency key?
2. What happens if two requests with the same key but different accounts arrive at once?
3. Why hash the request body at all?
4. How long should you keep idempotency records? (Typical: 24 hours to 7 days or more, per the scheme and client retry window.)
5. What would break if you used `double` for the amount?

### 7.8 Exercises

- **E7.1:** Implement the service above. Seed accounts, call it once, check balances and ledger.
- **E7.2:** Send the same request twice. Expect one transfer and the same response both times.
- **E7.3:** Send the same key with a different amount. Expect `409`.
- **E7.4:** Write the concurrency test (Section 11.5) with 10 threads sending the same key. Expect exactly one transfer.
- **E7.5:** Write a concurrency test with 10 *different* keys each sending 20 from an account with 100. Expect exactly 5 successes, 5 `InsufficientFunds`, final balance 0.
- **E7.6:** Run 50 concurrent transfers A->B and 50 B->A. Expect no deadlock and a correct final balance.

---

## 8. State machines, timeouts, reversals, reconciliation

### 8.1 Transaction state machine

Never let status be a free-form string that anyone can overwrite. Model **allowed transitions**.

```
            ┌────────────┐
 request -> │  RECEIVED  │
            └─────┬──────┘
          validate│            ┌──────────┐
         ┌────────▼──┐ reject  │ REJECTED │
         │ VALIDATED ├────────>└──────────┘
         └────────┬──┘
           send   │
         ┌────────▼──┐ timeout ┌───────────┐
         │  PENDING  ├────────>│ TIMED_OUT │──> query status / retry / manual review
         └───┬───┬───┘         └───────────┘
      success│   │failure
      ┌──────▼┐ ┌▼───────┐
      │COMPLETED│ │ FAILED │
      └──┬─────┘ └────────┘
 reversal│
      ┌──▼─────┐
      │REVERSED│
      └────────┘
```

```java
public enum TransferStatus {
    RECEIVED, VALIDATED, PENDING, COMPLETED, REJECTED, FAILED, TIMED_OUT, REVERSED;

    private static final Map<TransferStatus, Set<TransferStatus>> ALLOWED = Map.of(
        RECEIVED,  Set.of(VALIDATED, REJECTED),
        VALIDATED, Set.of(PENDING, REJECTED),
        PENDING,   Set.of(COMPLETED, FAILED, TIMED_OUT),
        TIMED_OUT, Set.of(COMPLETED, FAILED, REVERSED),
        COMPLETED, Set.of(REVERSED),
        REJECTED,  Set.of(), FAILED, Set.of(), REVERSED, Set.of());

    public TransferStatus to(TransferStatus next) {
        if (!ALLOWED.get(this).contains(next))
            throw new IllegalStateException("Illegal transition " + this + " -> " + next);
        return next;
    }
}
```

Terminal states (`REJECTED`, `FAILED`, `REVERSED`) accept no further transitions. Test every illegal transition.

Conditional update to make a transition safe under concurrency:

```sql
UPDATE transfer SET status = 'COMPLETED', updated_at = now()
WHERE id = :id AND status = 'PENDING';   -- 0 rows updated => someone else already moved it
```

### 8.2 Timeouts: the heart of payments

When you call a participant and get no answer:

1. You **do not know** whether they processed it.
2. Do **not** blindly resend (risk of double payment) and do **not** assume failure (risk of an unrecorded payment).
3. Mark the transfer `TIMED_OUT` (or keep `PENDING` with a deadline).
4. **Query the status** (`pacs.028` or your participant's inquiry API).
5. Based on the answer: `COMPLETED`, `FAILED`/`REVERSED`, or still unknown.
6. If still unknown after the policy window (for example N retries with exponential backoff), escalate to **manual review** and let **reconciliation** settle it.
7. Resends are safe only because the same `EndToEndId`/`TxId` lets the receiver deduplicate.

**Retry with exponential backoff and jitter:**

```java
long delayMs = (long) Math.min(30_000, 200 * Math.pow(2, attempt)) + ThreadLocalRandom.current().nextLong(0, 200);
```

Jitter prevents all clients from retrying at the same instant ("thundering herd").

**Circuit breaker (Resilience4j):** after repeated failures to a participant, stop calling it for a while ("open" state), fail fast, then probe ("half-open"). Protects both sides.

### 8.3 Reversals and returns

| Term | Meaning |
|---|---|
| Reversal | Undo a transaction that should not have happened (technical failure, duplicate, timeout) |
| Return | Receiver sends money back (wrong account, closed account) |
| Refund | A **new** payment from the merchant to the customer |

Rules:

- **Never delete or edit** the original ledger entries. Add **reversal entries** with opposite direction that reference the original transfer.
- A reversal must be **idempotent**: enforce with a unique constraint `(original_transfer_id, entry_type = 'REVERSAL')`.
- Only reverse transitions that are legal (`COMPLETED` or `TIMED_OUT` -> `REVERSED`).

```java
@Transactional
public void reverse(UUID transferId, String reason, String correlationId) {
    Transfer t = transfers.lockById(transferId).orElseThrow();
    if (t.getStatus() == TransferStatus.REVERSED) return;           // idempotent
    t.setStatus(t.getStatus().to(TransferStatus.REVERSED));
    // lock accounts in id order, then:
    ledger.save(LedgerEntry.reversalCredit(t.getId(), t.getFromAccountId(), t.getAmountMinor()));
    ledger.save(LedgerEntry.reversalDebit(t.getId(), t.getToAccountId(), t.getAmountMinor()));
    // adjust balances, write audit + outbox events
}
```

### 8.4 Reconciliation

**Reconciliation** = comparing two sets of records that should agree, to find differences. Typical sources: the switch's transactions vs each participant's `camt.053`/settlement file.

Categories of differences:

| Category | Meaning | Action |
|---|---|---|
| Matched | Same ID, amount, status | Nothing |
| Missing at participant | Switch has it, participant does not | Investigate, maybe reverse |
| Missing at switch | Participant has it, switch does not | Investigate, maybe a lost message |
| Amount mismatch | Same ID, different amount | Exception for manual review |
| Status mismatch | Switch says COMPLETED, participant says FAILED | Exception |

```sql
SELECT COALESCE(s.end_to_end_id, p.end_to_end_id) AS e2e,
       s.amount_minor AS switch_amount, p.amount_minor AS participant_amount,
       s.status AS switch_status, p.status AS participant_status,
       CASE
         WHEN p.end_to_end_id IS NULL THEN 'MISSING_AT_PARTICIPANT'
         WHEN s.end_to_end_id IS NULL THEN 'MISSING_AT_SWITCH'
         WHEN s.amount_minor <> p.amount_minor THEN 'AMOUNT_MISMATCH'
         WHEN s.status <> p.status THEN 'STATUS_MISMATCH'
         ELSE 'MATCHED'
       END AS result
FROM transfer s
FULL OUTER JOIN participant_file p ON p.end_to_end_id = s.end_to_end_id
WHERE s.created_at::date = :day OR s.end_to_end_id IS NULL;
```

Design points: reconciliation is a **batch job**, must be **idempotent/re-runnable**, produce an **exceptions report**, and never "fix" data silently. Every correction is a new, audited entry.

### 8.5 Discussion questions

1. A participant did not answer. Why is "just retry" dangerous? What makes retry safe?
2. Why a reversal entry instead of deleting the original?
3. What guarantees that a reversal cannot happen twice?
4. How do you make a reconciliation job safe to run twice?

### 8.6 Exercises

- **E8.1:** Implement `TransferStatus` with transitions and a test for **every** illegal transition.
- **E8.2:** Simulate a participant that times out. Implement: mark `TIMED_OUT`, query status, then either complete or reverse.
- **E8.3:** Implement `reverse()` and prove it is idempotent (call twice, balances change once).
- **E8.4:** Build the reconciliation query, load a small CSV of participant records with 1 missing, 1 amount mismatch, and check that each shows the right category.

---

## 9. Messaging and event-driven design

### 9.1 Why messaging

Instead of one service calling another and waiting, a service publishes an **event** ("TransferCompleted") to a **broker**. Other services react in their own time.

Benefits: **decoupling**, **resilience** (the consumer can be down and catch up), **load smoothing**, **auditability**, **multiple consumers** (notifications, reconciliation, fraud, reporting).
Costs: **eventual consistency**, **duplicates**, **ordering issues**, **harder debugging**.

### 9.2 Queue vs log: RabbitMQ vs Kafka

| | RabbitMQ | Kafka |
|---|---|---|
| Model | Smart broker, **queues**, exchanges, routing | Distributed append-only **log** with partitions |
| Message after consume | Removed (after ack) | Stays (retention), consumers track an offset |
| Replay | Not natural | Natural: re-read from an older offset |
| Ordering | Per queue (with one consumer) | Per partition (use a key, for example account ID) |
| Throughput | Good | Very high |
| Best for | Commands/tasks, routing, request flows, retries/DLQ | Event streams, audit trails, analytics, many consumers |

Short answer for an interview: "RabbitMQ for task-style messaging with routing and DLQ; Kafka when I need replayable, high-volume event streams and ordered partitions."

### 9.3 Delivery guarantees

| Guarantee | Meaning | Reality |
|---|---|---|
| At-most-once | Might be lost, never duplicated | Fire and forget |
| **At-least-once** | Never lost, **might be duplicated** | Most common. Requires idempotent consumers |
| Exactly-once | Processed once | Mostly an illusion across systems. Achieve it as *at-least-once + idempotent processing* |

### 9.4 The outbox pattern (very likely topic)

**Problem (dual write):** you update the DB and publish to the broker. If the app crashes between the two, you either lost the event or published an event for something that rolled back.

**Solution:**

1. In **one DB transaction**: update business tables **and** insert a row into `outbox_event`.
2. A separate **publisher** reads unpublished rows and sends them to the broker, then sets `published_at`.
3. Crashes between publish and marking cause a **re-publish**, which is fine because consumers are idempotent.

```java
@Component
class OutboxPublisher {
    private final OutboxRepository outbox;
    private final RabbitTemplate rabbit;

    @Scheduled(fixedDelay = 500)
    @Transactional
    public void publish() {
        // SELECT ... FOR UPDATE SKIP LOCKED LIMIT 100 WHERE published_at IS NULL
        List<OutboxEvent> batch = outbox.lockUnpublished(100);
        for (OutboxEvent e : batch) {
            rabbit.convertAndSend("transfer.exchange", "transfer.completed", e.getPayload(),
                    m -> { m.getMessageProperties().setMessageId(String.valueOf(e.getId())); return m; });
            e.markPublished();
        }
    }
}
```

`SKIP LOCKED` lets several publisher instances run without publishing the same row twice at the same time.

### 9.5 Idempotent consumer

```java
@RabbitListener(queues = "transfer.notifications")
@Transactional
public void on(Message msg, TransferEvent event) {
    String messageId = msg.getMessageProperties().getMessageId();
    // processed_message(message_id PRIMARY KEY)
    if (!processed.tryInsert(messageId)) return;          // already handled, ack and skip
    notificationService.send(event);                       // business effect, same transaction
}
```

### 9.6 Retries and dead-letter queues (DLQ)

```
 transfer.events  --(consume fails N times)--> transfer.dlx --> transfer.events.dead  (inspect/replay manually)
```

```java
@Bean Queue eventsQueue() {
    return QueueBuilder.durable("transfer.events")
            .withArgument("x-dead-letter-exchange", "transfer.dlx")
            .withArgument("x-dead-letter-routing-key", "transfer.events.dead")
            .build();
}
```

Spring config for limited retries before dead-lettering:

```properties
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.max-attempts=5
spring.rabbitmq.listener.simple.retry.initial-interval=1000ms
spring.rabbitmq.listener.simple.retry.multiplier=2
spring.rabbitmq.listener.simple.default-requeue-rejected=false
```

**Poison messages** (always fail) must not loop forever: they go to the DLQ, you alert, and a human fixes and replays.

### 9.7 Ordering

- Ordering across all messages is expensive and rarely needed.
- Order **per entity** (per account or per transfer) is usually enough: Kafka partition key = account ID, or one queue per shard.
- Make handlers tolerant: use version numbers or timestamps in events and ignore stale ones.

### 9.8 Sagas (for multi-step distributed flows)

When one business process spans services (reserve funds -> send to participant -> credit -> notify) and you cannot use one DB transaction, use a **saga**: a series of local transactions, each with a **compensating action** if a later step fails (for example "release reserved funds"). Two styles: **choreography** (services react to each other's events) and **orchestration** (a coordinator tells each step what to do). Orchestration is easier to reason about and monitor.

### 9.9 Exercises

- **E9.1:** Run RabbitMQ in Docker. Publish `TransferCompleted` from the outbox publisher and consume it in a listener.
- **E9.2:** Make the consumer idempotent. Publish the same message ID twice and prove the effect happens once.
- **E9.3:** Make the consumer throw on a specific payload and show it lands in the DLQ after 5 attempts.
- **E9.4:** Kill the app between "DB commit" and "publish" in a test (or simulate it). Show the event is still published after restart.

---

## 10. gRPC and Protocol Buffers

### 10.1 What it is

gRPC is an RPC framework. You define services and messages in a `.proto` file, generate client/server code, and communicate over **HTTP/2** with **binary Protocol Buffers**.

### 10.2 gRPC vs REST

| | REST (JSON/HTTP 1.1) | gRPC (Protobuf/HTTP 2) |
|---|---|---|
| Format | Text JSON | Binary, compact |
| Contract | OpenAPI (optional) | `.proto` (mandatory, strongly typed) |
| Speed | Fine | Faster, smaller |
| Streaming | Awkward | Built-in (server, client, bidirectional) |
| Browser support | Native | Needs gRPC-Web |
| Best for | Public/participant APIs, simple integrations | Internal service-to-service calls, low latency, streaming |

### 10.3 Example contract

```proto
syntax = "proto3";
package sps.payments.v1;
option java_multiple_files = true;

service PaymentService {
  rpc SubmitTransfer (TransferRequest) returns (TransferReply);          // unary
  rpc WatchStatus (StatusRequest) returns (stream StatusUpdate);          // server streaming
}

message TransferRequest {
  string idempotency_key = 1;
  string end_to_end_id   = 2;
  string from_account    = 3;
  string to_account      = 4;
  int64  amount_minor    = 5;     // integer minor units, never float
  string currency        = 6;
}

message TransferReply {
  string transfer_id = 1;
  Status status      = 2;
  string reason_code = 3;
}

enum Status { STATUS_UNSPECIFIED = 0; COMPLETED = 1; REJECTED = 2; PENDING = 3; }

message StatusRequest { string transfer_id = 1; }
message StatusUpdate  { string transfer_id = 1; Status status = 2; }
```

### 10.4 Rules worth knowing

- **Field numbers are the contract.** Never reuse or renumber a field. Add new fields with new numbers (backward compatible). Mark removed ones `reserved`.
- Use enums with a zero default (`..._UNSPECIFIED`).
- gRPC status codes: `OK`, `INVALID_ARGUMENT`, `NOT_FOUND`, `ALREADY_EXISTS`, `PERMISSION_DENIED`, `UNAUTHENTICATED`, `RESOURCE_EXHAUSTED`, `UNAVAILABLE`, `DEADLINE_EXCEEDED`.
- **Always set deadlines** (timeouts) on client calls.
- Secure with TLS or mTLS. Pass tokens in metadata (interceptors).
- Idempotency still applies: carry the idempotency key in the request.

### 10.5 Exercises

- **E10.1:** Write the `.proto` above for a transfer service and list which changes would be backward compatible (adding a field) and which would break clients (renumbering a field).
- **E10.2:** Explain, in 5 sentences, when you would pick gRPC over REST for SPS.

---

## 11. Automated testing

### 11.1 The test pyramid

```
        /\         few  End-to-end (whole system, slowest)
       /  \
      /----\       some Integration (DB, broker, HTTP layer with real components)
     /      \
    /--------\     many Unit (pure logic, mocks, fastest)
```

### 11.2 What to test in a payment service (checklist)

- Happy path
- Validation failures (bad input, null, negative, wrong currency)
- Business rule failures (insufficient funds, inactive account)
- **Idempotency:** same key twice, same key with different body
- **Concurrency:** many threads, one account
- **Failure paths:** downstream timeout, DB error, broker down
- **State machine:** every illegal transition
- **Security:** unauthenticated (401), unauthorized (403)
- **Data integrity:** ledger balances to zero, balance equals sum of ledger

### 11.3 Unit test (JUnit 5 + AssertJ)

```java
class TransferStatusTest {
    @Test void completedCanBeReversed() {
        assertThat(TransferStatus.COMPLETED.to(TransferStatus.REVERSED)).isEqualTo(TransferStatus.REVERSED);
    }
    @Test void rejectedIsTerminal() {
        assertThatThrownBy(() -> TransferStatus.REJECTED.to(TransferStatus.COMPLETED))
            .isInstanceOf(IllegalStateException.class);
    }
}

class AccountTest {
    @Test void debitBelowZeroFails() {
        Account a = Account.withBalance(100);
        assertThatThrownBy(() -> a.debit(101)).isInstanceOf(InsufficientFundsException.class);
        assertThat(a.getBalanceMinor()).isEqualTo(100);      // unchanged
    }
}
```

Mocking with Mockito (for the collaborator you do not want to hit):

```java
@ExtendWith(MockitoExtension.class)
class ParticipantClientTest {
    @Mock HttpClient http;
    @InjectMocks ParticipantClient client;

    @Test void timeoutMarksUnknownOutcome() {
        when(http.send(any())).thenThrow(new HttpTimeoutException("timeout"));
        assertThat(client.submit(sampleTx()).outcome()).isEqualTo(Outcome.UNKNOWN);
    }
}
```

### 11.4 Web layer test (MockMvc)

```java
@WebMvcTest(TransferController.class)
class TransferControllerTest {
    @Autowired MockMvc mvc;
    @MockBean TransferFacade facade;

    @Test void missingIdempotencyKeyIs400() throws Exception {
        mvc.perform(post("/api/v1/transfers").contentType(MediaType.APPLICATION_JSON)
                .content("{\"endToEndId\":\"E1\",\"fromAccountId\":1,\"toAccountId\":2,\"amountMinor\":100,\"currency\":\"USD\"}"))
           .andExpect(status().isBadRequest());
    }

    @Test void invalidCurrencyIs400() throws Exception {
        mvc.perform(post("/api/v1/transfers").header("Idempotency-Key", "k1")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"endToEndId\":\"E1\",\"fromAccountId\":1,\"toAccountId\":2,\"amountMinor\":100,\"currency\":\"usd\"}"))
           .andExpect(status().isBadRequest());
    }
}
```

### 11.5 Integration + concurrency tests (Testcontainers)

```java
@SpringBootTest
@Testcontainers
class TransferIntegrationTest {

    @Container
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", pg::getJdbcUrl);
        r.add("spring.datasource.username", pg::getUsername);
        r.add("spring.datasource.password", pg::getPassword);
    }

    @Autowired TransferFacade facade;
    @Autowired AccountRepository accounts;

    @Test
    void sameKeyConcurrentlyProcessedOnce() throws Exception {
        int n = 10;
        ExecutorService pool = Executors.newFixedThreadPool(n);
        CountDownLatch ready = new CountDownLatch(n), go = new CountDownLatch(1);
        TransferRequest req = new TransferRequest("E2E-1", 1L, 2L, 1_000, "USD");

        List<Future<TransferResult>> futures = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            futures.add(pool.submit(() -> {
                ready.countDown(); go.await();
                return facade.transfer("key-1", req, "cid");
            }));
        }
        ready.await(); go.countDown();

        Set<UUID> ids = new HashSet<>();
        for (Future<TransferResult> f : futures) ids.add(f.get().response().transferId());

        assertThat(ids).hasSize(1);                                       // one logical transfer
        assertThat(accounts.findById(1L).orElseThrow().getBalanceMinor()).isEqualTo(99_000);
        assertThat(accounts.findById(2L).orElseThrow().getBalanceMinor()).isEqualTo(101_000);
        pool.shutdown();
    }

    @Test
    void neverOverdrawsUnderContention() throws Exception {
        // account 3 has 100; 20 threads each try to send 20 with different keys
        // expect exactly 5 successes, 15 InsufficientFunds, final balance 0
    }
}
```

If Docker is unavailable at the exam, run the same tests against H2 in PostgreSQL mode, or against a local Postgres. `FOR UPDATE` behavior should be verified on a real Postgres when possible.

### 11.6 Test data and hygiene

- Each test creates its own data or uses a rollback/cleanup, tests must be independent and order-free.
- Name tests as behavior: `rejectsZeroAmount`, not `test1`.
- Arrange / Act / Assert structure.
- **No production data in tests.** Use generated or masked data (this is in the job posting).
- Keep tests fast; run them in CI on every push.

### 11.7 Code coverage and quality

Coverage is a signal, not a goal. 100 percent coverage with no assertions is worthless. Better: cover all branches of the money-moving code, and all error paths.

### 11.8 Exercises

- **E11.1:** Write the five key tests: happy path, insufficient funds, duplicate key (same body), duplicate key (different body), concurrent same key.
- **E11.2:** Write one test for each illegal state transition.
- **E11.3:** Write a property-style test: after 1000 random transfers among 5 accounts, total money in the system is unchanged and the ledger balances to zero.
- **E11.4:** Write a security test: a request without a token gets 401, a token without the `payments:write` scope gets 403.

---

## 12. Secure design

The posting names "secure design". Think in layers: **identity, input, data, transport, operations**.

### 12.1 OWASP Top 10 mapped to a payments API

| Risk | Payments example | Defense |
|---|---|---|
| Broken access control | User A reads or moves money from User B's account (IDOR) | Check **ownership/permission on every request**, never trust IDs from the client alone |
| Cryptographic failures | Card numbers or tokens stored/logged in plain text | TLS everywhere, encrypt sensitive data at rest, hash passwords (bcrypt/argon2), do not log secrets |
| Injection | SQL, command, XML (XXE), log injection | Parameterized queries, disable DTDs, validate input, encode output |
| Insecure design | No idempotency, no limits, no audit trail | Threat modeling, limits, state machines, audit logs |
| Security misconfiguration | Default creds, debug endpoints open, verbose errors | Hardened config, disable unused features, generic error messages |
| Vulnerable components | Old libraries with CVEs | Dependency scanning (OWASP Dependency-Check, Dependabot), keep updated |
| Identification/authentication failures | Weak tokens, no expiry, brute force | Short-lived JWTs, MFA for admin, rate limit logins, lockouts |
| Software/data integrity failures | Unsigned callbacks, untrusted deserialization | HMAC signatures, verify artifacts, avoid unsafe deserialization |
| Logging/monitoring failures | Cannot trace who did what | Audit log, correlation IDs, alerting |
| SSRF | Server fetches attacker-controlled URL (callbacks) | Allow-list destinations, block internal ranges |

### 12.2 Authentication vs authorization

- **Authentication:** who are you? (JWT, mTLS client certificate, API key)
- **Authorization:** what may you do? (roles, scopes, ownership)

For participant-to-switch traffic, **mTLS** (both sides present certificates) is common. For application APIs, **OAuth2/OIDC with JWT access tokens** and **scopes** such as `payments:write`, `payments:read`.

**JWT basics:** three parts (`header.payload.signature`). The server validates the signature, `exp` (expiry), `iss` (issuer), `aud` (audience). Keep access tokens short-lived (minutes), use refresh tokens carefully. JWTs are **signed, not encrypted**, so do not put secrets in them.

### 12.3 Spring Security (resource server)

```java
@Configuration
@EnableMethodSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
          .csrf(csrf -> csrf.disable())                       // stateless token API, no cookies
          .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
          .authorizeHttpRequests(a -> a
              .requestMatchers("/actuator/health/**").permitAll()
              .requestMatchers(HttpMethod.POST, "/api/v1/transfers").hasAuthority("SCOPE_payments:write")
              .requestMatchers(HttpMethod.GET,  "/api/v1/transfers/**").hasAuthority("SCOPE_payments:read")
              .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
              .anyRequest().authenticated())
          .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
        return http.build();
    }
}
```

Object-level authorization (prevents IDOR):

```java
@PreAuthorize("@accessPolicy.canDebit(authentication, #req.fromAccountId())")
public TransferResult transfer(String key, TransferRequest req, String cid) { ... }
```

If the exam asks you to hand-roll JWT without the resource-server starter: write a `OncePerRequestFilter` that reads `Authorization: Bearer`, validates signature/expiry (for example with `jjwt` or `nimbus-jose-jwt`), builds an `Authentication`, and puts it in the `SecurityContext`.

### 12.4 Input validation

- Validate **type, length, range, format, allow-list**. Prefer allow-lists to block-lists.
- Server-side always. Client-side validation is convenience only.
- Limit request body size, string lengths, collection sizes.
- Reject unknown JSON fields if strictness matters (`spring.jackson.deserialization.fail-on-unknown-properties=true`).

### 12.5 Message signing and replay protection

For callbacks and participant messages, sign them so the receiver knows they are authentic and untampered.

```java
public static String hmac(String secret, String payload) throws Exception {
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
    return HexFormat.of().formatHex(mac.doFinal(payload.getBytes(StandardCharsets.UTF_8)));
}

// verify in CONSTANT TIME, not with equals()
boolean ok = MessageDigest.isEqual(expected.getBytes(StandardCharsets.UTF_8),
                                   received.getBytes(StandardCharsets.UTF_8));
```

**Replay attack:** an attacker re-sends a valid captured request. Defenses: include a **timestamp** and **nonce** in the signed data, reject messages older than a short window, and remember recent nonces/idempotency keys.

### 12.6 Secrets and configuration

- Never commit secrets. Use environment variables, Docker/K8s secrets, or a vault.
- Different secrets per environment. Rotate regularly.
- `.gitignore` your `.env` files. Run a secret scanner in CI.

### 12.7 Data protection

- **Data minimization:** do not store what you do not need.
- Mask in logs and UIs (`411111******1111`). Encrypt sensitive columns or use tokenization.
- Card data brings **PCI DSS** obligations. In an interview, say you would avoid storing PAN/CVV and use tokens or an external vault.
- Backups encrypted and access-controlled.

### 12.8 Operational security

- **Least privilege:** the app's DB user cannot `DROP TABLE`. Separate migration user.
- **Segregation of duties:** the person who writes code is not the one who approves and deploys to production. (The posting mentions this.)
- **Audit log** of sensitive actions (who, what, when, from where, correlation ID), append-only.
- **Rate limiting** and **account lockout** to slow brute force and abuse.
- **Security headers** (for web UI): `Content-Security-Policy`, `X-Content-Type-Options`, `Strict-Transport-Security`.
- **Dependency hygiene** and image scanning.

### 12.9 Secure logging

```java
log.info("transfer received cid={} e2e={} amount={} currency={}", cid, req.endToEndId(), req.amountMinor(), req.currency());
// NOT: log.info("request: {}", req)      <- might include sensitive fields
// NOT: log.info("token: {}", jwt)
```

Strip CR/LF from user-supplied values before logging (log injection).

### 12.10 Quick threat modeling (STRIDE)

For any design question, walk through: **S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**enial of service, **E**levation of privilege. Ask "how could an attacker do each here, and what stops them?"

### 12.11 Exercises

- **E12.1:** Secure your transfer endpoint with JWT scopes. Test 401/403/201.
- **E12.2:** Demonstrate an IDOR: user A moves money from user B's account. Then fix it with an ownership check and add a test.
- **E12.3:** Implement HMAC signing for a callback and a verifier that rejects tampered bodies and messages older than 5 minutes.
- **E12.4:** Write a STRIDE table for the `POST /transfers` endpoint (6 rows, threat + control).

---

## 13. System design

### 13.1 The framework (use it for every design question)

1. **Clarify requirements.** Functional (what must it do?), non-functional (volume, latency, availability, consistency, security, compliance).
2. **Estimate scale.** Transactions per second (average and peak), data growth per day, number of participants.
3. **Define the API/contracts.** Main endpoints/messages.
4. **Design the data model.** Core tables, keys, indexes.
5. **Draw the high-level architecture.** Components and data flow.
6. **Walk through the main flow** step by step.
7. **Failure modes.** Timeouts, duplicates, crashes, partial failures, participant down.
8. **Security.** AuthN/AuthZ, signing, encryption, audit.
9. **Observability and operations.** Logs, metrics, traces, alerts, deployments.
10. **Scaling and trade-offs.** Where are the bottlenecks, what would you change at 10x?

State assumptions out loud. Mention trade-offs. Name what you would **not** build in the first version.

### 13.2 Worked design 1: a mini payment switch

**Requirements.**
- Functional: participants submit credit transfers; the switch validates, routes, records, and returns a status; supports reversal and inquiry; produces settlement and reconciliation reports.
- Non-functional: no lost or duplicate payments, traceability, high availability (instant payments 24/7), latency under about 1-2 seconds end to end, audit, security (mTLS + signing).

**Scale assumption (say it out loud):** average 50 TPS, peak 300 TPS, about 4 million transactions/day. At around 1 KB per transaction with ledger and audit rows, that is a few GB per day, so plan **partitioning/archiving**.

**Architecture:**

```
 Participants (banks, wallets)
        │  mTLS + signed messages (ISO 20022 / REST)
        ▼
 ┌──────────────┐
 │ API Gateway  │ authN, rate limit, TLS termination, correlation ID
 └──────┬───────┘
        ▼
 ┌──────────────────────┐      ┌─────────────────┐
 │ Message Adapter       │─────▶│ Validation      │ schema -> business -> duplicate
 │ (pacs.008 v08, 8583)  │      └───────┬─────────┘
 └──────────────────────┘              ▼
                              ┌──────────────────┐     ┌────────────────┐
                              │ Transaction       │────▶│ PostgreSQL      │
                              │ Processor         │     │ ledger+transfer │
                              │ (state machine,   │     │ +outbox+audit   │
                              │  idempotency)     │     └────────────────┘
                              └───────┬──────────┘
                                      │ routes
                                      ▼
                              ┌────────────────┐   ┌──────────────┐
                              │ Router +        │──▶│ Participant   │
                              │ Participant     │   │ connectors    │
                              │ Registry        │   │ (timeouts,    │
                              └────────────────┘   │ circuit break)│
                                                   └──────────────┘
 Outbox publisher ──▶ Broker (RabbitMQ/Kafka) ──▶ Notifications │ Settlement │ Reconciliation │ Reporting
```

**Main flow:**
1. Gateway authenticates (mTLS), assigns a correlation ID, rate limits.
2. Adapter parses to an internal model. Validation runs three layers.
3. Processor starts a DB transaction: idempotency check, limit/position check with locks, create transfer `PENDING`, ledger reservation entries, outbox event.
4. Router forwards to the creditor participant with a timeout.
5. Response: success moves the transfer to `COMPLETED` and posts final ledger entries; failure reverses reservations; timeout moves to `TIMED_OUT`, triggers status inquiry and eventually reconciliation.
6. A status message returns to the sender. Events fan out via the outbox.

**Failure modes (explain each):**

| Failure | Handling |
|---|---|
| Duplicate request | Idempotency key + unique constraint |
| Participant timeout | `TIMED_OUT`, status query, backoff retries, reconcile |
| Switch crashes mid-flow | State persisted in DB; on restart, a recovery job finds `PENDING` older than N seconds and queries status |
| Broker down | Outbox keeps events in DB; publisher catches up |
| DB failover | HA Postgres (primary + synchronous standby), client retries with idempotency |
| Poison message | DLQ + alert |
| Participant down | Circuit breaker, fast failure with clear reason code, optional queueing for deferred flows |

**Scaling:**
- Stateless app instances behind a load balancer.
- DB: indexes, partition the `transfer`/`ledger_entry` tables by month, archive old partitions, read replicas for reporting (never for money decisions).
- Hot accounts (like settlement accounts) are a contention point. Mitigate by splitting into sub-accounts or by processing sequentially per account.

**Trade-offs to mention:** strong consistency in the money path vs eventual consistency for notifications and reports. One database keeps correctness simple; sharding only when needed.

### 13.3 Worked design 2: reconciliation system

- **Inputs:** switch ledger, participant statements (`camt.053`/CSV) delivered by SFTP or API.
- **Flow:** ingest file (checksum, idempotent by file hash) -> parse -> normalize to a staging table -> match by `EndToEndId` + amount + date -> categorize (matched, missing, mismatched) -> exceptions queue -> manual resolution UI -> corrections as audited entries.
- **Properties:** re-runnable, deterministic, never silently modifies data, full audit.
- **Scale:** process in batches/streams, index staging tables on `end_to_end_id`.

### 13.4 Worked design 3: notification/webhook delivery

- Events from the outbox -> queue -> delivery worker.
- Sign payload (HMAC), include event ID for receiver idempotency.
- Retry with exponential backoff, cap attempts, then DLQ + alert.
- Per-participant queues so one slow receiver does not block others (bulkheads).
- Provide a "replay events" admin tool.

### 13.5 Typical follow-up questions and short answers

- **"What if the DB is the bottleneck?"** Check indexes and query plans first, shorten transactions, batch where safe, partition, add read replicas for reads, shard by participant/account range only as a last step.
- **"How do you ensure exactly-once?"** I do not; I do at-least-once plus idempotent processing, and unique constraints at the database.
- **"How do you deploy with no downtime?"** Rolling deployments, backward-compatible migrations (expand then contract), health checks, feature flags.
- **"How do you know it is healthy?"** Metrics (TPS, latency percentiles, error rates, queue depth), alerts, traces, synthetic transactions.

### 13.6 Exercises

- **E13.1:** On paper, design "an instant payment switch" using the 10 steps above in 20 minutes. Then explain it aloud in 5 minutes.
- **E13.2:** Design "daily settlement for deferred net settlement": inputs, netting algorithm, outputs, failure handling.
- **E13.3:** Design "a participant onboarding flow" (certificates, API keys, limits, test environment). Identify the security risks.

---

## 14. Frontend: React + TypeScript

You are stronger on the backend, so aim for **competent and clean**, not clever. The likely tasks: render a list from an API, a form, loading/error states.

### 14.1 Essentials

- **Components** are functions returning JSX. **Props** pass data down. **State** (`useState`) holds data that changes. **Effects** (`useEffect`) run side effects such as fetching.
- **TypeScript:** type your props, state and API responses. Prefer `interface`/`type` over `any`.
- **Keys** on list items, **controlled inputs** for forms, lift state up when siblings share data.

### 14.2 Types and a fetch hook

```tsx
export interface Transfer {
  transferId: string;
  status: "COMPLETED" | "REJECTED" | "PENDING" | "REVERSED";
  endToEndId: string;
  amountMinor: number;
  currency: string;
  createdAt: string;
}

function useTransfers(status?: string) {
  const [data, setData] = React.useState<Transfer[]>([]);
  const [loading, setLoading] = React.useState(true);
  const [error, setError] = React.useState<string | null>(null);

  React.useEffect(() => {
    const ctrl = new AbortController();
    setLoading(true);
    fetch(`/api/v1/transfers${status ? `?status=${status}` : ""}`, { signal: ctrl.signal })
      .then(r => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json(); })
      .then((json: Transfer[]) => { setData(json); setError(null); })
      .catch(e => { if (e.name !== "AbortError") setError(e.message); })
      .finally(() => setLoading(false));
    return () => ctrl.abort();                  // cleanup on unmount / dependency change
  }, [status]);

  return { data, loading, error };
}
```

### 14.3 A table component with all three states

```tsx
function formatMoney(minor: number, currency: string) {
  return new Intl.NumberFormat("en-US", { style: "currency", currency }).format(minor / 100);
}

export function TransfersTable() {
  const [status, setStatus] = React.useState<string>("");
  const { data, loading, error } = useTransfers(status || undefined);

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">Failed to load: {error}</p>;
  if (data.length === 0) return <p>No transfers found.</p>;

  return (
    <div>
      <select value={status} onChange={e => setStatus(e.target.value)} aria-label="Filter by status">
        <option value="">All</option>
        <option value="COMPLETED">Completed</option>
        <option value="REJECTED">Rejected</option>
      </select>
      <table>
        <thead><tr><th>End-to-end ID</th><th>Amount</th><th>Status</th><th>Date</th></tr></thead>
        <tbody>
          {data.map(t => (
            <tr key={t.transferId}>
              <td>{t.endToEndId}</td>
              <td>{formatMoney(t.amountMinor, t.currency)}</td>
              <td>{t.status}</td>
              <td>{new Date(t.createdAt).toLocaleString()}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

### 14.4 A safe form

```tsx
export function TransferForm({ onSubmitted }: { onSubmitted: () => void }) {
  const [amount, setAmount] = React.useState("");
  const [error, setError] = React.useState<string | null>(null);
  const [busy, setBusy] = React.useState(false);

  async function submit(e: React.FormEvent) {
    e.preventDefault();
    const minor = Math.round(Number(amount) * 100);
    if (!Number.isFinite(minor) || minor <= 0) { setError("Enter a positive amount"); return; }
    setBusy(true);
    try {
      const res = await fetch("/api/v1/transfers", {
        method: "POST",
        headers: { "Content-Type": "application/json", "Idempotency-Key": crypto.randomUUID() },
        body: JSON.stringify({ endToEndId: crypto.randomUUID(), fromAccountId: 1, toAccountId: 2, amountMinor: minor, currency: "USD" }),
      });
      if (!res.ok) throw new Error((await res.json()).detail ?? `HTTP ${res.status}`);
      setError(null); onSubmitted();
    } catch (err) { setError((err as Error).message); }
    finally { setBusy(false); }
  }

  return (
    <form onSubmit={submit}>
      <input value={amount} onChange={e => setAmount(e.target.value)} placeholder="Amount" inputMode="decimal" />
      <button disabled={busy}>Send</button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

Points to say aloud: the idempotency key is generated **once per user intent** (in a real app generate it when the form opens, and reuse it on retry, so a double-click or a retry cannot create two payments). Disable the button while sending. Never trust client-side validation alone. React escapes values by default, so avoid `dangerouslySetInnerHTML`. Do not keep tokens in `localStorage` if you can use secure `HttpOnly` cookies.

### 14.5 Exercises

- **E14.1:** Build the transactions table with a status filter, loading, error and empty states.
- **E14.2:** Add pagination (page and size) wired to your backend.
- **E14.3:** Build the form with validation and ensure that a double-click sends only one request (same idempotency key).
- **E14.4:** Write one test with React Testing Library: renders rows from a mocked fetch.

---

## 15. DevOps, observability and controlled change

### 15.1 Docker and Compose

```dockerfile
# Multi-stage build keeps the runtime image small
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd -r -u 1001 appuser            # do not run as root
COPY --from=build /app/target/*.jar app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

```yaml
services:
  db:
    image: postgres:16
    environment: { POSTGRES_DB: sps, POSTGRES_USER: sps, POSTGRES_PASSWORD: ${DB_PASSWORD} }
    volumes: [ "pgdata:/var/lib/postgresql/data" ]
    healthcheck: { test: ["CMD-SHELL","pg_isready -U sps"], interval: 5s, retries: 10 }
  rabbit:
    image: rabbitmq:3-management
    ports: ["5672:5672","15672:15672"]
  app:
    build: .
    depends_on: { db: { condition: service_healthy } }
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/sps
      SPRING_DATASOURCE_USERNAME: sps
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    ports: ["8080:8080"]
volumes: { pgdata: {} }
```

### 15.2 Configuration and the 12-factor mindset

Config in environment variables, one build for all environments, logs to stdout, stateless processes, disposable instances, dev/prod parity.

### 15.3 Observability: logs, metrics, traces

- **Logs:** structured (JSON), with `correlationId`, `transferId`, `endToEndId`. Put the correlation ID in MDC so every log line carries it:

```java
@Component
class CorrelationFilter extends OncePerRequestFilter {
    @Override protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String cid = Optional.ofNullable(req.getHeader("X-Correlation-Id")).orElse(UUID.randomUUID().toString());
        MDC.put("correlationId", cid);
        res.setHeader("X-Correlation-Id", cid);
        try { chain.doFilter(req, res); } finally { MDC.clear(); }
    }
}
```

- **Metrics (Micrometer + Prometheus):** TPS, latency percentiles (p50/p95/p99), error rate by reason code, queue depth, DB pool usage, outbox lag, number of `TIMED_OUT` transfers.
- **Tracing (OpenTelemetry):** follow one request across services.
- **Health:** Spring Actuator `/actuator/health` (liveness and readiness). Do not expose sensitive actuator endpoints publicly.
- **Alerts:** on symptoms people care about (error rate, latency, stuck transfers, DLQ growth), not only on CPU.

### 15.4 CI/CD and controlled change (the posting stresses this)

Pipeline stages: build -> unit tests -> static analysis (lint, SonarQube) -> dependency/secret scan -> integration tests -> package image -> deploy to test -> approval -> deploy to production.

Controlled-change principles:
- All changes via **version control + pull request + review**. No direct edits on production.
- **Segregation of duties:** the author is not the approver and not the sole deployer.
- **No live data in test environments.** Use synthetic or masked data.
- **Database migrations** versioned and reviewed. Use **expand then contract**: add new column (compatible), deploy code that uses both, backfill, then remove the old one later.
- **Rollback plan** for every release. **Feature flags** for risky changes.
- **Change record** and release notes. **Post-incident reviews** without blame.

### 15.5 Git habits

Small commits with meaningful messages (`feat: add idempotent transfer service`), feature branches, pull requests, a good `README` (how to run, test, design decisions). If the exam allows a repo, a clear README is part of the evaluation.

### 15.6 Exercises

- **E15.1:** `docker compose up` brings up app + Postgres + RabbitMQ with healthchecks. Verify from a clean state.
- **E15.2:** Add the correlation-ID filter and show the same ID in three log lines of one request.
- **E15.3:** Expose a Micrometer counter `transfers_total{status=...}` and view it at `/actuator/prometheus`.
- **E15.4:** Write a half-page "release checklist" for a database migration that renames a column with zero downtime.

---

## 16. Interview preparation

### 16.1 Tell-me-about-yourself template (60 seconds)

"I'm a full-stack and backend developer working on Spring Boot and FastAPI systems, currently studying cybersecurity at master's level. I build production services with PostgreSQL, Docker and asynchronous processing, and I care about reliability and security. I'm applying to SPS because payments combine the problems I enjoy most: correctness, resilience and security at scale."

Replace details with your real experience. Be specific about **your** contribution, scale, and one failure you handled.

### 16.2 STAR for behavioral questions

**S**ituation, **T**ask, **A**ction, **R**esult. Prepare 4 stories: a production incident you fixed, a performance improvement, a time you disagreed and resolved it, something you learned fast. Include numbers where honest (latency down, errors down).

### 16.3 Question bank with short answers

**Payments**
1. *Clearing vs settlement?* Clearing exchanges and accepts instructions; settlement moves final funds.
2. *Why `EndToEndId`?* Originator's reference, unchanged across the chain, so every party can trace the payment.
3. *What is a `pacs.002`?* The status report: accepted, pending or rejected with a reason code.
4. *8583 `0200` times out. What now?* Outcome unknown. Send `0400` reversal referencing STAN/RRN, idempotently; reconcile later.
5. *Prefunding?* Participants keep balance/position at the switch, checked atomically before routing.

**Backend/DB**
6. *Why not `double` for money?* Binary floating point cannot represent decimals exactly, errors accumulate. Use integer minor units or `BigDecimal`.
7. *Optimistic vs pessimistic locking?* Detect at commit vs block up front; use pessimistic for hot balances.
8. *How do you avoid deadlocks?* Consistent lock order, short transactions, timeouts.
9. *What is the outbox pattern?* Business change and event in one transaction, publish afterwards, solves the dual-write problem.
10. *Explain isolation levels.* Read Committed default, Repeatable Read snapshot per transaction, Serializable full isolation with retries.
11. *Why index, and what is the cost?* Faster reads, slower writes and more storage.
12. *How do you handle schema changes with zero downtime?* Expand/contract migrations.

**Reliability**
13. *Idempotency?* Same key, same result, processed once.
14. *How do you handle partial failure?* State machine, persisted state, status inquiry, compensating actions, reconciliation.
15. *Retries?* Exponential backoff with jitter, bounded attempts, only for idempotent operations.
16. *Circuit breaker?* Stop calling a failing dependency, fail fast, probe to recover.
17. *At-least-once delivery consequence?* Consumers must be idempotent.

**Security**
18. *IDOR?* Accessing another user's object by changing an ID; fix with per-object authorization.
19. *How do you protect an API?* TLS/mTLS, token auth, scopes/RBAC, validation, rate limiting, safe logging, secrets management.
20. *JWT pitfalls?* Not encrypted, must validate signature/exp/aud/iss, keep short-lived, protect from theft, no secrets inside.
21. *SQL injection prevention?* Parameterized queries, ORM binding, least-privilege DB user.
22. *XXE?* XML parser reads external entities; disable DTDs and external entities.
23. *Replay attacks?* Timestamps, nonces, idempotency keys, short validity windows.

**Architecture**
24. *REST vs gRPC?* REST for external/participant APIs, gRPC for low-latency internal calls and streaming.
25. *Kafka vs RabbitMQ?* Log with replay and partition ordering vs smart queue with routing and DLQ.
26. *Monolith vs microservices?* Start modular monolith, split on real scaling/team boundaries, because distributed systems add failure modes.
27. *How do you observe a system?* Structured logs with correlation IDs, metrics, traces, alerts.
28. *How do you ensure data integrity?* Constraints, transactions, balanced ledger, reconciliation, audit.

**Working style**
29. *How do you handle an unclear requirement?* Ask, state assumptions, deliver a small slice, confirm.
30. *Production incident approach?* Stabilize/mitigate first, communicate, find root cause with logs/metrics, fix, write a blameless postmortem, add tests/alerts.
31. *Why SPS?* Critical infrastructure, interest in reliable and secure payments, my skills match, I want to grow in enterprise-grade engineering.

### 16.4 Questions you can ask them

- What does the engineering team's release and change-control process look like?
- Which messaging standards and which settlement model does the platform use?
- How are incidents handled and reviewed?
- What would success look like in the first 6 months?

---

## 17. Exercises and the mock exam

### 17.1 Priority order for exercises

| Priority | Exercises |
|---|---|
| Must do | E7.1 to E7.6, E8.1, E8.3, E11.1, E12.1, E12.2 |
| Should do | E3.1, E4.1, E5.1, E6.1, E6.3, E9.1, E9.2, E13.1 |
| Nice to have | E10.x, E14.x, E15.x |

### 17.2 Mock exam (3 hours, closed notes if you want to be realistic)

**Task A: API + DB (60 min).** Build a mini wallet service with Spring Boot + Postgres (or H2):
- `POST /api/v1/transfers` with `Idempotency-Key`, validation, ledger entries, ProblemDetail errors.
- `GET /api/v1/transfers/{id}`.
- Rules: positive amount, same currency, active accounts, no overdraft, from != to.

**Task B: Testing (40 min).** Write: happy path, insufficient funds, duplicate key same body, duplicate key different body, concurrent same key (10 threads), and illegal state transition tests.

**Task C: Security (20 min).** Add JWT/scope protection (or a simple API-key filter if time is short) and an ownership check. Write a short list of 5 more controls you would add.

**Task D: ISO (20 min).** Parse the sample `pacs.008`, validate with 4 rules, and return an `ACSP` or `RJCT` with a reason code. Explain the identifiers in 5 sentences.

**Task E: System design (30 min, paper).** "Design a switch that routes payments between a bank and a mobile wallet." Use the 10-step framework. Cover timeouts and reconciliation.

**Task F: README (10 min).** Document how to run, test, assumptions, and next steps.

**Self-grading rubric (0-2 each, total 20):**

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Money as integers, atomic transfer | no | partly | yes |
| Idempotency correct under concurrency | no | sequential only | tested concurrent |
| Validation and error format | none | some | consistent |
| Ledger balanced and traceable | no | partly | yes + integrity check |
| Tests cover failures and duplicates | none | happy path | all key cases |
| Security basics | none | auth only | auth + authorization + safe logging |
| ISO knowledge applied | none | parsing | parsing + validation + status codes |
| System design structure | none | partial | all steps with failure modes |
| Code clarity | messy | okay | clean, small methods |
| Communication/README | none | brief | assumptions + trade-offs |

Score 16 or more: you are in good shape. Below 12: repeat Task A and B, they carry the most weight.

---

## 18. Glossary

| Term | Meaning |
|---|---|
| ACH | Automated clearing house, batch-style electronic payments |
| Acquirer | Merchant's bank in card transactions |
| Issuer | Cardholder's bank |
| BIC / BICFI | Bank Identifier Code (SWIFT code) |
| Clearing | Exchange and acceptance of payment instructions |
| Settlement | Final transfer of funds between participants |
| RTGS | Real-time gross settlement |
| DNS | Deferred net settlement |
| Netting | Offsetting obligations to settle only the difference |
| Ledger | Record of debits and credits |
| Double-entry | Every transaction has equal debits and credits |
| Idempotency | Repeating an operation has the same effect as doing it once |
| Outbox | Table of events written with the business change, published later |
| DLQ | Dead-letter queue for messages that cannot be processed |
| STAN | System Trace Audit Number (8583 DE11) |
| RRN | Retrieval Reference Number (8583 DE37) |
| MTI | Message Type Indicator (8583) |
| PAN | Primary Account Number (card number) |
| UETR | Unique End-to-end Transaction Reference (UUID) |
| XSD | XML Schema Definition |
| XXE | XML External Entity attack |
| IDOR | Insecure Direct Object Reference |
| mTLS | Mutual TLS, both sides authenticate with certificates |
| JWT | JSON Web Token |
| HMAC | Hash-based message authentication code |
| RBAC | Role-based access control |
| CQRS | Separate models for writes and reads |
| Saga | Sequence of local transactions with compensations |
| Circuit breaker | Pattern that stops calls to a failing dependency |
| Backoff and jitter | Increasing, randomized delay between retries |
| p95 / p99 | 95th / 99th percentile latency |
| SLA / SLO | Service level agreement / objective |
| RPO / RTO | Recovery point / time objective (how much data loss, how long downtime is acceptable) |
| PCI DSS | Security standard for card data |

---

## 19. Exam-day checklist

**The night before**
- [ ] Laptop charged, charger packed, ID packed, pen and paper
- [ ] JDK, Maven/Gradle, IDE, Docker (images pulled), Node, Postman/curl all working **offline**
- [ ] A warmed-up Spring Boot project with all likely dependencies cached
- [ ] Your snippet folder (idempotency, tests, security config, XML parsing)
- [ ] Sleep. Do not study late.

**On the day**
- [ ] Arrive early. Registration, seating, and Wi-Fi/power checks take time.
- [ ] Read all tasks first. Pick the order: highest weight and easiest first.
- [ ] Write assumptions at the top of your answer.
- [ ] Simple working solution first, then validation, then tests, then polish.
- [ ] Commit or save often.
- [ ] Reserve the last 10 minutes for a README and a final run of all tests.
- [ ] If stuck for more than 10 minutes, write down what you would do, move on, return later.
- [ ] For design questions: talk while you draw, name trade-offs and failure modes.

**Mindset**
- They are hiring someone who thinks carefully about money, failure and security. Demonstrating that thinking matters more than perfect syntax.
- A small, correct, tested, explained solution beats a large unfinished one.

Good luck. You already have most of the foundations (Spring Boot, Postgres, Docker, security). This guide is the bridge to payments-specific thinking.
