# SPS Full-Stack Software Engineer — Technical Preparation Handbook

**Assessment:** Monday, 23 November 2026, 10:00 AM (Mogadishu time), in person  
**Role:** Full-Stack Software Engineer — Somali Payment Switch (SPS)  
**Purpose:** A practical study guide for understanding, implementing, testing, and explaining the engineering concepts relevant to the vacancy.

> **Important:** This is a preparation handbook, not an official SPS assessment syllabus. The exact assessment format, permitted tools, venue, and scoring criteria have not been confirmed. Treat payment flows and examples as educational simulations, not descriptions of SPS's private production architecture or scheme rules.

---

## How to use this handbook

Do not try to memorize the entire document. Learn each idea by answering four questions:

1. **What problem does this concept solve?**
2. **How does it work?**
3. **What can go wrong?**
4. **How would I implement and test it?**

For each chapter:

- Read the explanation once without taking notes.
- Re-explain the concept in your own words.
- Trace the example.
- Implement the exercise.
- Run the tests.
- Explain one failure case and one design trade-off.

### Suggested priority

| Priority | Topics |
|---|---|
| Must practise deeply | Java, Spring Boot, REST, SQL, PostgreSQL, transactions, React/TypeScript, payment lifecycle, idempotency, testing |
| Understand and practise | ISO 20022 XML, XSD validation, ISO 8583 structure, integration adapters, RabbitMQ/Kafka, security, Docker |
| Understand at a high level | gRPC/Protobuf, webhooks, Jolt, CI/CD, monitoring, mobile architecture, cloud/container orchestration |

The job description is broad. A Level 1 engineer should be able to explain fundamentals clearly, implement a small feature safely, test it, and ask sensible questions when requirements are unclear.

---

# Part I — Understand the payment-switch domain

## 1. What is a payment switch?

A payment switch is infrastructure that receives payment instructions or transaction messages, validates them according to agreed rules, identifies where they should go, routes them to the appropriate participant or service, and tracks the outcome.

A switch is not necessarily the bank holding the customer's account. It may provide connectivity and transaction-routing capabilities between participating institutions.

### Participants and actors

- **Originating participant:** The institution that submits a payment instruction.
- **Receiving participant:** The institution expected to receive or process the instruction.
- **Payment switch:** The infrastructure that validates, routes, and tracks messages according to the relevant scheme.
- **Customer/payer:** The person or organization initiating a payment.
- **Beneficiary/payee:** The intended recipient.
- **Settlement institution/system:** The entity or system through which settlement obligations are discharged, depending on the arrangement.
- **Operations team:** Monitors services, incidents, queues, and exceptions.

### Simplified flow

```text
Payer
  |
  v
Originating institution
  |
  | payment instruction
  v
Payment switch
  |
  | validate -> identify destination -> route
  v
Receiving institution
  |
  | response/status
  v
Payment switch
  |
  v
Originating institution
```

This is a conceptual flow. Real schemes define exact message sequences, acknowledgements, timeouts, status semantics, clearing, settlement, and exception handling.

## 2. Payment initiation, processing, clearing, and settlement

These terms are related but not interchangeable.

### Payment initiation

A customer or system creates and submits an instruction to transfer value. The instruction usually identifies the payer, payee, amount, currency, and other required information.

### Payment processing

Systems validate, authorize where applicable, route, and handle the instruction. A payment switch may participate in this stage.

### Clearing

The process by which payment instructions and obligations are exchanged, validated, calculated, or prepared for settlement under the scheme's rules. The exact process depends on the arrangement.

### Settlement

The discharge of financial obligations between institutions using the designated settlement arrangement.

**Crucial distinction:** An application may record that a message was accepted or a payment instruction was processed, but that does not automatically prove final interbank settlement has occurred. Never use “processed,” “cleared,” and “settled” as synonyms unless the system's defined status model explicitly makes them equivalent.

### Exercise

Explain the difference between:
1. A payment request being received.
2. A payment being accepted for processing.
3. A receiving participant confirming an outcome.
4. Interbank settlement being completed.

## 3. Payment lifecycle and state machine

A payment should have an explicit lifecycle. Avoid scattered boolean flags such as `isProcessed`, `isFailed`, and `isReversed` that can contradict each other.

An educational lifecycle might be:

```text
RECEIVED
   |
   v
VALIDATING
   |--------------------|
   v                    v
REJECTED             ACCEPTED
                        |
                        v
                    ROUTING
                        |
                        v
                    SENT/PROCESSING
                     /    |     \
                    v     v      v
               COMPLETED UNKNOWN FAILED
                           |
                           v
                    STATUS_INQUIRY
                           |
                    +------+------+
                    |             |
                    v             v
                COMPLETED      FAILED
```

The exact statuses and transitions must be defined by business and scheme requirements.

### State-machine rules

- Define permitted transitions explicitly.
- Reject impossible transitions.
- Record who/what caused each transition.
- Record timestamps and reason codes.
- Do not overwrite history when a status changes.
- Distinguish a technical communication state from a financial/business outcome.
- Define how uncertain outcomes are resolved.

### Example

A payment in `COMPLETED` should not silently return to `PROCESSING`. A reversal or return should normally be represented by a separate, linked business operation according to the applicable rules, rather than erasing the original event.

### Exercise

Draw a state machine for:
- A valid payment.
- A validation rejection.
- A participant timeout.
- A status inquiry that later confirms success.
- A permitted reversal.

For every arrow, state which service or event causes the transition.

---

# Part II — Payment correctness and reliability

## 4. Idempotency

### The problem

A client submits a payment request. The server processes it, but the response is lost. The client cannot tell whether the payment was processed, so it retries.

Without duplicate protection, the retry could create a second payment.

### Definition

An operation is idempotent when repeating the same logical operation does not create additional effects beyond the first successful application.

In an API, an **idempotency key** identifies repeated attempts of the same logical request.

Example:

```http
POST /api/v1/payments
Idempotency-Key: client-request-7f31
Content-Type: application/json
```

```json
{
  "senderParticipant": "BANK_A",
  "receiverParticipant": "BANK_B",
  "amount": "100.00",
  "currency": "USD"
}
```

### A robust design

An `idempotency_records` table could contain:

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `participant_id` | Scope the key to an authenticated client/participant |
| `idempotency_key` | Client-provided unique key |
| `request_hash` | Detect reuse of a key with different content |
| `payment_id` | Link to the created payment |
| `state` | IN_PROGRESS, COMPLETED, or a defined error state |
| `created_at` | Creation timestamp |
| `expires_at` | Expiry policy, if applicable |

Enforce a database uniqueness constraint on the correct scope, for example `(participant_id, idempotency_key)`.

### Expected behavior

| Situation | Expected behavior |
|---|---|
| New key | Begin processing |
| Same key, same logical payload, completed | Return the stored result |
| Same key, different payload | Reject as a conflict |
| Same key, original request still processing | Return a documented in-progress response or safely coordinate |
| Two concurrent requests with same key | Database constraint/locking ensures only one logical operation is created |

A request hash should be computed from a canonical representation of the relevant business fields. Do not hash arbitrary JSON bytes if insignificant formatting or property ordering could change the hash.

### Important limitations

Idempotency does not magically make every external action exactly-once. It protects a defined operation within a defined scope. External participants, message brokers, and downstream systems need their own deduplication/correlation strategy.

### Exercise

Implement an endpoint that:
1. Requires an idempotency key.
2. Creates one payment for a new key.
3. Returns the existing payment for the same key and same payload.
4. Rejects the same key with a different payload.
5. Handles two concurrent submissions without creating two payments.

Write tests for all five cases.

## 5. Timeouts, retries, and uncertain outcomes

A timeout means a response was not received within the expected time. It does **not** prove that the remote participant did not process the request.

Example:

1. Switch sends a request to Bank B.
2. Bank B processes the request.
3. The response is delayed or lost.
4. Switch times out.

The switch now has an **uncertain outcome**.

### Safe response

- Keep the original transaction reference.
- Record the request, destination, timestamp, and correlation ID.
- Mark the technical outcome as unknown/pending investigation according to the defined state model.
- Use the approved status-inquiry procedure where available.
- Reconcile against participant records where required.
- Do not create a new logical payment just because the response was missing.
- Retry only according to the protocol and scheme rules, with deduplication protections.

### Retry design

A retry policy should define:
- Which errors are retryable.
- Maximum attempts.
- Backoff interval.
- Jitter to reduce synchronized retry storms.
- Overall deadline.
- Whether the operation is safe to repeat.
- Dead-letter/manual-review path.
- Metrics and alerting.

Do not blindly retry business declines or validation errors.

### Exercise

A participant returns no response after a request. Write down:
- What you know.
- What you do not know.
- What evidence you preserve.
- What status you expose to the client.
- What must happen before you declare the final outcome.

## 6. Reversals, returns, refunds, and cancellations

These words are not interchangeable. Their precise meanings and permitted timing depend on the payment scheme and message profile.

- **Reversal:** A process intended to undo or counteract a prior transaction under defined conditions.
- **Return:** A payment returned through a defined payment-return process.
- **Refund:** A business process that sends value back, often after an original purchase.
- **Cancellation request:** A request to cancel an instruction, subject to whether it can still be cancelled.

A safe model links the new operation to the original transaction and preserves both records.

Do not delete or rewrite the original payment to make it appear it never happened.

### Exercise

Design a `reversals` table with:
- Its own ID and reference.
- Original payment ID/reference.
- Requested amount and currency where partial operations are permitted.
- Reason code.
- Status.
- Created/updated timestamps.
- Participant response/reference.

Explain how you would prevent two concurrent reversal requests from exceeding the amount permitted by the scheme.

## 7. Reconciliation

Reconciliation compares records from different systems to identify missing, duplicated, mismatched, or differently classified transactions.

Example comparison:

| Switch reference | Switch amount | Participant amount | Result |
|---|---:|---:|---|
| TX-001 | 100.00 | 100.00 | Match |
| TX-002 | 50.00 | Missing | Switch-only |
| TX-003 | 75.00 | 70.00 | Amount mismatch |
| TX-004 | Missing | 20.00 | Participant-only |

A reconciliation process should:
1. Obtain authorized records from each source.
2. Normalize identifiers, dates, currencies, and formats.
3. Match using agreed keys and rules.
4. Classify unmatched or mismatched records.
5. Preserve source evidence.
6. Assign exceptions for investigation.
7. Track resolution and approvals.
8. Produce auditable reports.

Reconciliation is not simply “compare totals.” Totals can match while individual transactions are wrong.

---

# Part III — ISO financial messaging

## 8. What is ISO?

The International Organization for Standardization (ISO) publishes international standards. The standards relevant to this preparation include:

- **ISO 20022:** A framework and standard for financial-industry messaging, with a business model, dictionary, and message definitions.
- **ISO 8583:** A standard for interchange of card-originated financial transaction messages.

They are not programming languages, databases, payment gateways, or network transports.

A standard provides agreed meaning and structure. A real implementation also needs the applicable scheme rules, message version, implementation guide, transport, security, and operational procedures.

## 9. ISO 20022 from first principles

### What problem does it solve?

Different institutions need to exchange financial information. If each invents unrelated field names, structures, and meanings, integrations become difficult and error-prone.

ISO 20022 provides common business concepts and message definitions so institutions can exchange richer, more consistently structured information.

### What it is and is not

It is:
- A financial messaging standard.
- A common business vocabulary and model.
- A set of message definitions.
- Used in many payment, securities, trade, card, and other financial processes.

It is not:
- A single API.
- A transport protocol.
- A database schema.
- A guarantee that two implementations are automatically compatible.
- Merely “XML.”

XML is a common syntax used to represent ISO 20022 messages. The standard's business model is not limited to XML.

### Message identifiers

An identifier such as `pacs.008.001.08` is structured:

- `pacs`: business area, payments clearing and settlement.
- `008`: message definition.
- `001`: variant identifier.
- `08`: version.

Always check the exact official catalogue entry and implementation guide. Do not assume every market uses the same version or usage rules.

### Important business-area prefixes

| Prefix | Broad area |
|---|---|
| `pain` | Payments initiation |
| `pacs` | Payments clearing and settlement |
| `camt` | Cash management |
| `acmt` | Account management |
| `reda` | Reference data |

### High-value messages to recognize

| Message | Common business purpose |
|---|---|
| `pain.001` | Customer credit transfer initiation |
| `pain.002` | Customer payment status report |
| `pacs.008` | Financial institution-to-financial institution customer credit transfer |
| `pacs.002` | Financial institution-to-financial institution payment status report |
| `pacs.004` | Payment return |
| `pacs.007` | Financial institution-to-financial institution payment reversal |
| `pacs.028` | Payment status request |
| `camt.053` | Bank-to-customer statement |
| `camt.054` | Bank-to-customer debit/credit notification |
| `camt.056` | Payment cancellation request |

**Caution:** Message definitions and business meaning must be checked against the precise version and applicable scheme usage guidelines. The table is a recognition guide, not a substitute for the official catalogue.

### Simplified conceptual pacs.008-style example

The following is deliberately simplified teaching XML. It is **not** a complete, schema-valid ISO 20022 message.

```xml
<Document>
  <FIToFICstmrCdtTrf>
    <GrpHdr>
      <MsgId>MSG-001</MsgId>
      <CreDtTm>2026-11-19T09:00:00</CreDtTm>
      <NbOfTxs>1</NbOfTxs>
    </GrpHdr>

    <CdtTrfTxInf>
      <PmtId>
        <EndToEndId>PAY-001</EndToEndId>
      </PmtId>

      <IntrBkSttlmAmt Ccy="USD">100.00</IntrBkSttlmAmt>

      <Dbtr>
        <Nm>Customer A</Nm>
      </Dbtr>

      <Cdtr>
        <Nm>Customer B</Nm>
      </Cdtr>
    </CdtTrfTxInf>
  </FIToFICstmrCdtTrf>
</Document>
```

### Understand the elements

| Element | Meaning |
|---|---|
| `Document` | Root container in the message representation |
| `FIToFICstmrCdtTrf` | Financial-institution-to-financial-institution customer credit transfer |
| `GrpHdr` | Group header |
| `MsgId` | Message identifier |
| `CreDtTm` | Creation date/time |
| `NbOfTxs` | Number of transactions |
| `CdtTrfTxInf` | Credit-transfer transaction information |
| `PmtId` | Payment identification |
| `EndToEndId` | End-to-end identification |
| `IntrBkSttlmAmt` | Interbank settlement amount |
| `Ccy` | Currency attribute |
| `Dbtr` | Debtor |
| `Cdtr` | Creditor |

A real message contains exact namespaces, schema-defined hierarchy, cardinalities, code sets, identifiers, and other mandatory or optional fields. Never create a production parser based only on this simplified example.

## 10. ISO 20022 validation and transformation

The vacancy mentions XML, XSD, XPath, and XSLT. Understand the difference.

### XML

A structured text representation using elements, attributes, and a hierarchy.

### XSD — XML Schema Definition

Defines the permitted structure and data types of an XML document.

It can describe:
- Which elements are allowed.
- Which are required or optional.
- Element ordering.
- Data types and restrictions.
- Cardinality.
- Attributes.

XSD validation checks structural/schema conformance. It does not prove every business rule is satisfied.

### XPath

A language for selecting nodes in an XML document.

Example for the simplified XML above:

```xpath
/Document/FIToFICstmrCdtTrf/CdtTrfTxInf/IntrBkSttlmAmt
```

This selects the settlement amount in the teaching example.

Real ISO documents use namespaces. Namespace-aware XPath is necessary; an expression that ignores namespaces may return no results.

### XSLT

A language for transforming XML documents into another XML structure or output format.

Examples:
- Transform a participant's XML into an internal canonical XML structure.
- Produce a report format.
- Convert a legacy XML representation to another agreed format.

### Recommended message-ingestion pipeline

```text
Receive bytes
   |
   v
Check transport/authentication
   |
   v
Enforce size and content limits
   |
   v
Identify message type/version
   |
   v
Parse XML securely
   |
   v
Validate against correct XSD
   |
   v
Validate business and scheme rules
   |
   v
Map to internal domain model
   |
   v
Apply idempotency and processing rules
   |
   v
Persist and route
```

### XML security

When parsing untrusted XML:
- Disable external entity resolution (XXE).
- Disable external DTD loading where not required.
- Use secure parser configuration.
- Limit document size and nesting where appropriate.
- Avoid fetching schemas from arbitrary URLs.
- Use trusted, locally controlled schemas.
- Treat XML values as untrusted input.
- Log safely without exposing sensitive account data.

### Java XML exercise

Build a small parser that:
1. Reads a supplied teaching XML file.
2. Uses a namespace-aware parser.
3. Disables external entities and external DTD access.
4. Validates against a local XSD.
5. Extracts the message ID and amount.
6. Maps fields into an immutable Java record/DTO.
7. Returns clear validation errors.
8. Has tests for valid XML, missing fields, wrong data types, malformed XML, and an attempted external-entity reference.

Do not write a production parser from the simplified XML above. Obtain the precise official XSD and scheme usage guide first.

## 11. ISO 8583 from first principles

### What is it?

ISO 8583 is associated with card-originated financial transaction message interchange. It is widely encountered in card authorization and financial transaction networks.

A common ISO 8583 message representation has three major parts:

1. **MTI** — Message Type Indicator.
2. **Bitmap** — Indicates which data elements are present.
3. **Data elements** — Carry transaction information.

Actual wire formats vary by standard edition and network profile. Some use binary fields, packed numeric encodings, ASCII/other encodings, and network-specific headers.

### MTI

A commonly encountered four-digit MTI describes:
- Version.
- Message class.
- Message function.
- Message origin.

Common examples in familiar profiles:

| MTI | Common interpretation |
|---|---|
| `0100` | Authorization request |
| `0110` | Authorization response |
| `0200` | Financial transaction request |
| `0210` | Financial transaction response |
| `0400` | Reversal request |
| `0410` | Reversal response |

These are common interpretations, not universal guarantees. Always consult the applicable edition and network profile.

### Bitmap

The bitmap indicates which data elements are present. A primary bitmap covers fields 1–64; a secondary bitmap may indicate fields 65–128. The exact field definitions and encoding depend on the profile.

### Data elements to recognize

| Data element | Common meaning |
|---|---|
| DE 2 | Primary account number |
| DE 3 | Processing code |
| DE 4 | Transaction amount |
| DE 7 | Transmission date/time |
| DE 11 | System trace audit number |
| DE 12 | Local transaction time |
| DE 13 | Local transaction date |
| DE 37 | Retrieval reference number |
| DE 39 | Response code |
| DE 41 | Card acceptor terminal ID |
| DE 42 | Card acceptor identification code |
| DE 49 | Transaction currency code |

Field usage, length, format, and encoding must be checked against the specific profile.

### ISO 20022 versus ISO 8583

| Area | ISO 20022 | ISO 8583 |
|---|---|---|
| Broad scope | Many financial business processes | Card-originated financial transaction interchange |
| Structure | Rich, hierarchical message definitions | MTI, bitmap, data elements |
| Common representation | XML is widely used | Often packed/binary or text-based profile formats |
| Data model | Rich business semantics | Field-oriented transaction message |
| Implementation | Message version + scheme usage guide | Edition + network profile |
| Integration concern | Schema, namespaces, business rules | Field encoding, bitmap, profile-specific fields |

A strong interview explanation:

> ISO 20022 is a broad financial messaging standard with rich, structured business messages for processes such as credit transfers and payment status. ISO 8583 is commonly used for card transaction interchange and organizes messages around an MTI, bitmap, and data elements. A switch supporting both should isolate each format behind appropriate adapters and map them carefully into an internal domain model without losing important identifiers or semantics.

### Exercise

Without writing a full ISO 8583 parser, explain:
1. What MTI tells the receiver.
2. What the bitmap does.
3. Why DE 4 matters.
4. Why DE 11 and DE 37 can help trace a transaction.
5. Why a field number alone is not enough to determine every network's exact encoding.

---

# Part IV — Software engineering foundations

## 12. Java fundamentals

### Object-oriented programming

The four commonly taught OOP ideas are:

- **Encapsulation:** Keep state and behavior together; control access to internal state.
- **Abstraction:** Expose useful behavior while hiding implementation detail.
- **Inheritance:** Derive a type from another type when the relationship genuinely represents an “is-a” relationship.
- **Polymorphism:** Use a common contract while different implementations provide different behavior.

### Interfaces and composition

An interface defines a contract. Composition builds a class using collaborators rather than relying on deep inheritance.

For participant integrations:

```java
public interface ParticipantAdapter {
    IntegrationResult send(PaymentInstruction instruction);
}
```

```java
@Service
public class BankAAdapter implements ParticipantAdapter {
    @Override
    public IntegrationResult send(PaymentInstruction instruction) {
        // Bank A-specific integration logic
        return IntegrationResult.accepted("BANK-A-REF-1");
    }
}
```

```java
@Service
public class BankBAdapter implements ParticipantAdapter {
    @Override
    public IntegrationResult send(PaymentInstruction instruction) {
        // Bank B-specific integration logic
        return IntegrationResult.accepted("BANK-B-REF-1");
    }
}
```

This is an example of polymorphism: routing code can depend on the `ParticipantAdapter` contract rather than embedding every bank's protocol in one large method.

### SOLID

| Principle | Meaning | Payment example |
|---|---|---|
| S — Single Responsibility | A class should have one coherent reason to change | Separate routing from XML parsing |
| O — Open/Closed | Extend behavior without repeatedly modifying stable code | Add a new adapter behind an interface |
| L — Liskov Substitution | Implementations must honor their contract | Every adapter returns consistent result semantics |
| I — Interface Segregation | Prefer focused interfaces | Separate status inquiry from payment submission if appropriate |
| D — Dependency Inversion | High-level policy depends on abstractions | Routing depends on adapter interface |

SOLID is guidance, not a reason to create unnecessary classes or interfaces.

### Java collections

| Type | Characteristics | Example |
|---|---|---|
| `List` | Ordered, allows duplicates | Payment history |
| `Set` | Unique elements | Unique role names |
| `Map` | Key-value lookup | Participant adapters by code |
| `Queue` | Processing order abstraction | In-memory work queue |

Know the basic difference between `HashMap` and `ConcurrentHashMap`, and why ordinary mutable collections are not automatically safe for concurrent access.

### Equality

- `==` compares primitive values or object references.
- `.equals()` compares logical equality when properly implemented.
- If you override `equals`, you must maintain the `hashCode` contract.

### Exceptions

Use exceptions to represent exceptional conditions, not as a substitute for normal branching. Translate low-level errors into useful application errors at appropriate boundaries. Never expose stack traces, SQL details, secrets, or internal infrastructure information to API clients.

### Money

Use `BigDecimal` for monetary calculations in Java, and an appropriate fixed-precision numeric type in the database. Avoid `float` and `double` for money.

Example:

```java
BigDecimal amount = new BigDecimal("100.00");
BigDecimal fee = new BigDecimal("1.25");
BigDecimal total = amount.add(fee);
```

Use strings in JSON examples for decimal amounts where exact decimal representation matters, and define currency-specific precision and rounding rules from the business requirements.

## 13. Spring Boot architecture

A common layered architecture:

```text
HTTP request
    |
    v
Controller
    |
    v
Application/service layer
    |
    v
Domain/business rules
    |
    v
Repository interface
    |
    v
Database
```

### Controller

Responsible for HTTP concerns:
- Routes.
- Request/response mapping.
- Status codes.
- Validation trigger.
- Authentication context.

It should not contain the entire business process.

### Service

Coordinates business operations and transaction boundaries. It applies business rules or calls domain services.

### Repository

Provides persistence operations. Keep database access out of controllers.

### DTO

A Data Transfer Object defines the shape of data crossing a boundary. Do not automatically expose persistence entities directly as public API responses.

### Entity

A persistence model mapped to database tables when using JPA.

### Dependency injection

Spring creates and manages beans and supplies their dependencies. Prefer constructor injection because it makes dependencies explicit and helps testing.

### Important annotations

| Annotation | Common purpose |
|---|---|
| `@SpringBootApplication` | Application configuration/bootstrapping |
| `@RestController` | REST controller |
| `@RequestMapping` | Base route mapping |
| `@GetMapping` | GET route |
| `@PostMapping` | POST route |
| `@Service` | Service component |
| `@Repository` | Persistence component |
| `@Entity` | JPA entity |
| `@Id` | Entity identifier |
| `@Transactional` | Transaction boundary |
| `@Valid` | Trigger validation |
| `@ControllerAdvice` | Centralized exception handling |

### Example request DTO

```java
public record CreatePaymentRequest(
    @NotBlank String senderParticipant,
    @NotBlank String receiverParticipant,
    @NotNull @DecimalMin("0.01") BigDecimal amount,
    @NotBlank @Pattern(regexp = "[A-Z]{3}") String currency
) {}
```

The DTO validates basic input shape. Business validation must still check whether participants are eligible, the currency is supported, and the request is permitted.

### REST response codes

| Code | Typical use |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 202 | Accepted for asynchronous processing |
| 204 | Successful request with no response body |
| 400 | Invalid request |
| 401 | Missing/invalid authentication |
| 403 | Authenticated but not authorized |
| 404 | Resource not found |
| 409 | Conflict, such as conflicting idempotency key |
| 422 | Semantically invalid request, if the API uses this convention |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |
| 502/503/504 | Gateway/upstream/service availability failures, as appropriate |

Status-code conventions should be consistent and documented.

## 14. REST API design

A good API should have:
- Clear resource names.
- Correct HTTP methods.
- Consistent response shapes.
- Input validation.
- Authentication and authorization.
- Pagination and filtering.
- Versioning strategy.
- Error format.
- Idempotency where needed.
- Documentation.

Example endpoints for a practice payment platform:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/v1/participants` | Create participant |
| `GET` | `/api/v1/participants` | List participants |
| `GET` | `/api/v1/participants/{id}` | Retrieve participant |
| `POST` | `/api/v1/payments` | Initiate payment |
| `GET` | `/api/v1/payments/{id}` | Retrieve payment |
| `GET` | `/api/v1/payments` | Search payments |
| `POST` | `/api/v1/payments/{id}/reversals` | Request reversal |
| `GET` | `/api/v1/reports/transactions` | Transaction report |

These are practice API designs, not confirmed SPS production endpoints.

### Error response example

```json
{
  "code": "INVALID_PAYMENT_AMOUNT",
  "message": "The amount must be greater than zero.",
  "correlationId": "corr-123",
  "timestamp": "2026-11-19T09:00:00Z"
}
```

Avoid returning internal stack traces or sensitive values.

## 15. JPA, Hibernate, and database persistence

- **JPA** is a Java persistence specification.
- **Hibernate** is a widely used JPA implementation/provider.
- **Spring Data JPA** provides repository abstractions that reduce repetitive persistence code.

Understand:
- Entity lifecycle.
- Primary and foreign keys.
- Lazy versus eager fetching.
- N+1 query problem.
- Cascades.
- Entity relationships.
- Optimistic locking using `@Version`.
- Transaction boundaries.

Do not use cascade operations indiscriminately. In financial systems, deleting or cascading changes through historical records can be dangerous.

---

# Part V — Database engineering

## 16. Relational database design

A relational database stores data in tables connected through keys and constraints.

A practice model:

```text
participants
------------
id (PK)
code (UNIQUE)
name
status
created_at

payments
--------
id (PK)
reference (UNIQUE)
sender_participant_id (FK)
receiver_participant_id (FK)
amount
currency
status
version
created_at

payment_events
--------------
id (PK)
payment_id (FK)
event_type
old_status
new_status
reason_code
created_at

idempotency_records
-------------------
id (PK)
participant_id (FK)
idempotency_key
request_hash
payment_id (FK)
state
created_at
```

### Primary key

Uniquely identifies a row.

### Foreign key

Ensures a referenced row exists, subject to the constraint.

### Unique constraint

Prevents duplicate values or duplicate combinations.

### Check constraint

Enforces a database-level condition, such as a positive amount.

### Normalization

Normalization reduces unnecessary duplication and update anomalies.

- **1NF:** Values are represented atomically within the chosen model; no repeating groups.
- **2NF:** 1NF plus non-key attributes depend on the whole candidate key.
- **3NF:** 2NF plus no inappropriate transitive dependency of non-key attributes on a key.

Normalization is not “make as many tables as possible.” Design according to the business model, consistency requirements, and query needs.

## 17. SQL essentials

### SELECT and WHERE

```sql
SELECT reference, amount, currency, status
FROM payments
WHERE status = 'COMPLETED'
ORDER BY created_at DESC
LIMIT 20;
```

### JOIN

```sql
SELECT
    p.reference,
    sender.name AS sender_name,
    receiver.name AS receiver_name,
    p.amount,
    p.currency
FROM payments p
JOIN participants sender
  ON sender.id = p.sender_participant_id
JOIN participants receiver
  ON receiver.id = p.receiver_participant_id;
```

### GROUP BY

```sql
SELECT status, COUNT(*) AS total
FROM payments
WHERE created_at >= CURRENT_DATE
GROUP BY status;
```

### HAVING

```sql
SELECT receiver_participant_id, COUNT(*) AS total
FROM payments
GROUP BY receiver_participant_id
HAVING COUNT(*) > 100;
```

### UPDATE

```sql
UPDATE participants
SET status = 'INACTIVE'
WHERE code = 'BANK_A';
```

### INSERT

```sql
INSERT INTO participants (code, name, status)
VALUES ('BANK_A', 'Example Bank A', 'ACTIVE');
```

Use parameterized queries or safe ORM binding. Do not concatenate untrusted input into SQL.

## 18. Indexes

An index helps the database find rows without scanning the entire table in many cases.

```sql
CREATE INDEX idx_payments_created_at
ON payments(created_at);
```

A composite index:

```sql
CREATE INDEX idx_payments_status_created
ON payments(status, created_at DESC);
```

An index is useful when it matches actual query predicates, joins, sorting, and selectivity.

Trade-offs:
- Extra storage.
- Slower inserts/updates/deletes.
- Maintenance overhead.
- Wrong indexes may not be used.

Use `EXPLAIN` and, where appropriate, `EXPLAIN ANALYZE` to inspect query plans. Be careful with `EXPLAIN ANALYZE` on statements that modify data.

## 19. ACID and transactions

ACID means:

- **Atomicity:** All changes in the transaction happen, or none do.
- **Consistency:** Constraints and business invariants remain valid.
- **Isolation:** Concurrent transactions are controlled to avoid unacceptable interference.
- **Durability:** Committed data is persisted according to database durability guarantees.

Example:

```sql
BEGIN;

INSERT INTO payments (...);

INSERT INTO payment_events (...);

INSERT INTO idempotency_records (...);

COMMIT;
```

If an operation fails before commit, the transaction can be rolled back.

### Isolation levels

| Level | General idea |
|---|---|
| Read Uncommitted | May permit dirty reads in systems that implement it |
| Read Committed | Each statement sees committed data as of its statement snapshot |
| Repeatable Read | Provides a stronger stable view within a transaction; exact behavior is database-specific |
| Serializable | Strongest isolation; transactions behave as if serialized, with possible retries |

PostgreSQL has its own documented behavior, including its implementation of Read Committed, Repeatable Read, and Serializable. Learn PostgreSQL's actual behavior rather than assuming all database products behave identically.

### Optimistic locking

A row has a version number. An update succeeds only if the version is still the expected version.

Useful when conflicts are relatively uncommon.

### Pessimistic locking

A transaction obtains a lock to prevent conflicting operations while it works.

Useful when the business operation requires serialized access, but locks can reduce throughput and contribute to deadlocks.

### Deadlocks

A deadlock occurs when transactions wait on each other's locks in a cycle.

Reduce risk by:
- Accessing rows in consistent order.
- Keeping transactions short.
- Avoiding unnecessary locks.
- Handling database deadlock errors with carefully bounded retry where safe.

## 20. Database migrations

Flyway or Liquibase can manage schema changes.

A migration should:
- Have a stable version.
- Be reviewed.
- Be repeatable in a controlled environment.
- Avoid accidental destructive changes.
- Be compatible with the deployment strategy.
- Have a rollback/recovery plan where possible.

For a live system, understand expand-and-contract migration:

1. Add backward-compatible schema.
2. Deploy code that can work with old and new structure.
3. Backfill or migrate data safely.
4. Switch reads/writes.
5. Remove obsolete schema in a later release.

---

# Part VI — React and TypeScript

## 21. React fundamentals

React builds interfaces from reusable components.

### Component

```tsx
type PaymentStatusProps = {
  status: string;
};

function PaymentStatus({ status }: PaymentStatusProps) {
  return <span>{status}</span>;
}
```

### Props

Props pass information from a parent to a child.

### State

State represents information that can change over time.

```tsx
const [loading, setLoading] = useState(false);
```

### useEffect

Used to synchronize a component with external systems, such as fetching data or subscribing to events. It is not a general replacement for event handlers or a place to put every calculation.

### Lists and keys

```tsx
{payments.map(payment => (
  <PaymentRow key={payment.id} payment={payment} />
))}
```

Keys help React identify items between renders. Use stable IDs rather than array indexes when records can be reordered or removed.

## 22. TypeScript fundamentals

TypeScript adds static types to JavaScript.

```tsx
interface Payment {
  id: string;
  reference: string;
  amount: string;
  currency: string;
  status: "PENDING" | "COMPLETED" | "FAILED" | "UNKNOWN";
}
```

Use discriminated unions for state models when useful.

```tsx
type ApiState<T> =
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };
```

Understand:
- `type` versus `interface`.
- Optional properties.
- Union types.
- Generics.
- Type narrowing.
- `unknown` versus `any`.
- Async/await.
- Promise error handling.

## 23. API integration in React

A transaction page should handle:
- Loading state.
- Success state.
- Empty state.
- Error state.
- Pagination.
- Search/filtering.
- Authentication expiry.
- Permission failures.

Example:

```tsx
async function fetchPayments(): Promise<Payment[]> {
  const response = await fetch("/api/v1/payments");

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return response.json();
}
```

Do not trust frontend validation as the security boundary. Validate again on the backend.

### Frontend exercise

Create a payment table with:
- Reference.
- Sender.
- Receiver.
- Amount/currency.
- Status.
- Created date.
- Search by reference.
- Filter by status.
- Loading/error/empty states.
- Detail view.

Use simulated data and never expose secrets or sensitive payment data in browser storage or logs.

---

# Part VII — Integration and messaging

## 24. REST, gRPC, and webhooks

### REST

Resource-oriented HTTP APIs, commonly JSON over HTTP.

Use when:
- A clear HTTP API is appropriate.
- Interoperability and simple tooling matter.
- Clients need request/response operations.

### gRPC

A remote procedure call framework often using HTTP/2 and Protocol Buffers.

Use when:
- Service contracts should be strongly defined.
- Efficient service-to-service communication is useful.
- Streaming or generated client/server code is beneficial.

Example `.proto`:

```protobuf
syntax = "proto3";

service PaymentService {
  rpc GetPaymentStatus(StatusRequest)
      returns (StatusResponse);
}

message StatusRequest {
  string reference = 1;
}

message StatusResponse {
  string status = 1;
}
```

### Webhooks

An HTTP callback sent when an event occurs.

Protect webhooks with:
- Authentication/signatures.
- Timestamp and replay checks.
- Unique event IDs.
- Idempotent receivers.
- Bounded retry policy.
- Delivery logs and monitoring.

## 25. RabbitMQ

RabbitMQ is a message broker.

Core concepts:
- **Producer:** Publishes a message.
- **Exchange:** Receives published messages and routes them.
- **Binding:** Connects an exchange to a queue using routing rules.
- **Queue:** Holds messages for consumers.
- **Consumer:** Processes messages.
- **Acknowledgement:** Tells the broker a message was handled.
- **Dead-letter exchange/queue:** Handles messages that cannot be processed under configured rules.

A payment event example:

```text
Payment service
    |
    | PaymentAccepted event
    v
RabbitMQ exchange
    |
    +------> notification queue
    |
    +------> reporting queue
```

A consumer must be idempotent because messages can be redelivered. Acknowledging too early risks losing work; acknowledging too late can cause redelivery. Define failure and retry handling.

## 26. Kafka

Kafka is a distributed event-streaming platform.

Core concepts:
- Producer.
- Topic.
- Partition.
- Record/key.
- Offset.
- Consumer group.
- Retention.

A topic is divided into partitions. Ordering is guaranteed within a partition, not globally across all partitions.

Kafka is useful for durable event streams, replay, and multiple independent consumers.

### RabbitMQ versus Kafka

| RabbitMQ | Kafka |
|---|---|
| Broker with exchanges and queues | Distributed event log/streaming platform |
| Routing and queue delivery | Topics and partitions |
| Consumer acknowledgements | Consumer offsets |
| Common work-queue patterns | Common event-streaming and replay patterns |

Neither automatically gives end-to-end exactly-once business processing. Design deduplication, transaction boundaries, and failure handling.

## 27. Transactional outbox pattern

Problem: A service updates a database, then publishes an event. The database commit succeeds but the broker is unavailable. The event is lost.

The outbox approach:
1. In one database transaction, update business data and insert an outbox row.
2. A separate publisher reads unsent outbox rows.
3. It publishes the event.
4. It marks the row as published after the required confirmation.
5. Consumers deduplicate by event ID.

This avoids the simple dual-write problem, though delivery is generally at least once and still needs idempotent consumers.

### Exercise

Implement:
- `outbox_events` table.
- Payment creation and outbox insert in one database transaction.
- A publisher that reads pending events.
- A consumer that records processed event IDs.
- A test for duplicate event delivery.

## 28. Jolt

Jolt is a JSON-to-JSON transformation library.

Input:

```json
{
  "payment": {
    "reference": "PAY-001",
    "amount": 100
  }
}
```

Desired output:

```json
{
  "transactionReference": "PAY-001",
  "transactionAmount": 100
}
```

A Jolt specification defines how the input structure maps to the output structure.

Understand its purpose: it is useful when integrating systems with different JSON shapes. Do not confuse it with XML XSLT.

---

# Part VIII — Security and DevSecOps

## 29. Authentication versus authorization

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?

A user can be authenticated but not authorized to perform a particular operation.

## 30. JWT

A JSON Web Token commonly consists of:
- Header.
- Payload/claims.
- Signature.

The signature allows the receiver to verify token integrity and authenticity according to the configured algorithm and key.

Important claims may include:
- `sub`: subject.
- `iss`: issuer.
- `aud`: audience.
- `exp`: expiration.
- `iat`: issued at.

Do not put secrets or sensitive personal/payment data in the payload. JWT payloads are typically readable unless separately encrypted.

Validate signature, issuer, audience, expiry, allowed algorithms, and other required claims.

## 31. OAuth 2.0 and OpenID Connect

- OAuth 2.0 is an authorization framework.
- OpenID Connect adds an identity/authentication layer on top of OAuth 2.0.

Understand the difference. Do not describe OAuth 2.0 alone as a complete authentication protocol.

## 32. OWASP API security

Important API risks include:
- Broken object-level authorization.
- Broken authentication.
- Broken object-property-level authorization.
- Unrestricted resource consumption.
- Broken function-level authorization.
- Security misconfiguration.
- Server-side request forgery.
- Unsafe consumption of APIs.

Example: A user changes `/payments/100` to `/payments/101`. The backend must verify that the authenticated user is permitted to access payment 101. Hiding the link in the frontend is not authorization.

## 33. Encryption and secrets

Understand:
- TLS protects data in transit.
- Encryption at rest protects stored data.
- Passwords should be stored using an appropriate password-hashing algorithm, not reversible encryption.
- API keys, certificates, database passwords, and private keys must not be committed to source control.
- Use managed secrets storage or protected environment configuration.
- Apply least privilege.
- Rotate credentials according to policy.
- Mask sensitive data in logs.

## 34. Testing

### Unit testing

Tests a small unit in isolation.

Example: payment amount validation.

### Integration testing

Tests collaboration between components, such as service + repository + PostgreSQL.

### API testing

Tests HTTP request/response behavior, status codes, authorization, and error formats.

### Contract testing

Checks whether two systems agree on request/response or message contracts.

### Regression testing

Confirms previously fixed defects do not reappear.

### Example JUnit test structure

```java
@Test
void shouldRejectNonPositiveAmount() {
    var request = new CreatePaymentRequest(
        "BANK_A",
        "BANK_B",
        new BigDecimal("0.00"),
        "USD"
    );

    assertThrows(
        IllegalArgumentException.class,
        () -> paymentValidator.validate(request)
    );
}
```

Use Mockito to isolate dependencies where appropriate, but do not mock everything. Integration tests are needed to verify real database constraints and transaction behavior.

### Minimum payment test matrix

| Scenario | Expected result |
|---|---|
| Valid request | Accepted according to defined processing flow |
| Zero/negative amount | Rejected |
| Unsupported currency | Rejected |
| Unknown participant | Rejected |
| Inactive participant | Rejected or handled by scheme rules |
| Duplicate key, same payload | Existing result |
| Duplicate key, different payload | Conflict |
| Concurrent duplicate requests | One logical payment |
| Participant timeout | Uncertain outcome handled safely |
| Participant decline | Actual decline recorded |
| Unauthorized access | 401/403 as appropriate |
| Missing resource | 404 |
| Invalid lifecycle transition | Rejected |
| Database failure | Appropriate rollback/error handling |

## 35. Docker and CI/CD

### Docker

Understand:
- Image versus container.
- Dockerfile.
- Port mapping.
- Environment variables.
- Volumes.
- Networks.
- Compose.
- Health checks.

A practice Compose setup may include:
- Spring Boot backend.
- PostgreSQL.
- RabbitMQ.
- React frontend.

Do not put production secrets directly into a committed Compose file.

### CI/CD

A typical pipeline:

```text
Commit
  |
  v
Build
  |
  v
Unit tests
  |
  v
Static analysis/security checks
  |
  v
Integration tests
  |
  v
Build artifact/image
  |
  v
Deploy to test environment
  |
  v
Approval/release controls
  |
  v
Production deployment
  |
  v
Health checks and monitoring
```

Understand rollback, migration compatibility, deployment approvals, artifact versioning, and release evidence.

---

# Part IX — Production engineering

## 36. Logging, monitoring, and tracing

### Logging

Record meaningful events:
- Timestamp.
- Service.
- Environment.
- Correlation ID.
- Transaction reference where safe.
- Event type.
- Outcome.
- Error category.

Do not log passwords, tokens, full card numbers, private keys, or unnecessary sensitive customer data.

### Metrics

Useful metrics include:
- Request rate.
- Error rate.
- Latency percentiles.
- Queue depth.
- Consumer lag.
- Participant availability.
- Payment outcomes by status.
- Timeout count.
- Reconciliation exceptions.

### Distributed tracing

A trace follows a request through multiple services. Spans represent operations within the trace.

A correlation ID is useful for joining logs/events across components, but it is not automatically a full distributed trace.

## 37. Incident management

If payment processing fails:
1. Confirm the incident and scope.
2. Identify affected services and participants.
3. Protect transaction evidence.
4. Check metrics, logs, traces, and queues.
5. Determine whether outcomes are known or uncertain.
6. Follow the approved incident and communication process.
7. Avoid unsafe replay or manual data edits.
8. Recover service using approved procedures.
9. Reconcile affected transactions.
10. Document root cause and preventive actions.

A strong engineer does not “fix production” by editing financial records without authorization, evidence, and audit controls.

## 38. High availability and resilience

Know these concepts:

- **Redundancy:** More than one instance/component.
- **Failover:** Moving work to a healthy alternative.
- **Timeout:** Bound how long to wait.
- **Retry:** Repeat only when safe and appropriate.
- **Circuit breaker:** Temporarily stop calls to an unhealthy dependency.
- **Bulkhead:** Isolate resources so one failure does not exhaust everything.
- **Backpressure:** Prevent overloaded consumers from being overwhelmed.
- **Rate limiting:** Restrict request volume.
- **Disaster recovery:** Restore service/data after major failure.
- **RPO:** Maximum tolerable data-loss window.
- **RTO:** Target time to restore service.

Do not promise “100% availability.” Explain how reliability is measured and improved.

---

# Part X — Mobile architecture awareness

The vacancy mentions mobile architecture. Given the short preparation period, understand the main approaches rather than attempting to build a complete mobile app.

| Approach | Overview |
|---|---|
| Native Android | Kotlin/Java and Android platform APIs |
| Native iOS | Swift and Apple platform APIs |
| Cross-platform | Shared application code, e.g. Flutter or React Native |
| Mobile web/PWA | Browser-based experience with selected installable/offline capabilities |

A mobile client for a financial application should consider:
- Secure authentication.
- Token storage using platform-protected storage.
- TLS.
- Session expiry.
- Device security assumptions.
- Minimal sensitive local data.
- Backend authorization.
- Secure API error handling.
- Accessibility and poor-network behavior.

Never rely on the mobile client alone to enforce financial business rules.

---

# Part XI — Practical project: SahanSwitch payment simulation

Use your existing SahanSwitch repository if it is available and healthy. Do not discard working code just to match this example.

## 39. Project objective

Build a local educational payment-switch simulation that demonstrates:

- Participant management.
- Payment initiation.
- Validation.
- Idempotency.
- Routing.
- Simulated participant adapters.
- Payment lifecycle and events.
- Status inquiry.
- Reversal request modelling.
- ISO 20022 XML parsing and validation exercise.
- PostgreSQL persistence.
- React transaction dashboard.
- Automated tests.
- Logging and documentation.

It must not connect to real payment networks or move real money.

## 40. Suggested architecture

```text
React + TypeScript
        |
        | REST
        v
Spring Boot application
        |
        +-- participant module
        |
        +-- payment module
        |
        +-- routing module
        |
        +-- integration adapters
        |       +-- Mock Bank A
        |       +-- Mock Bank B
        |
        +-- messaging module
        |
        +-- reporting module
        |
        v
PostgreSQL
        |
        +-- Flyway migrations
        |
        +-- payments
        +-- participants
        +-- payment_events
        +-- idempotency_records
        +-- outbox_events
        +-- audit_logs
```

RabbitMQ can be added as an advanced exercise. Do not introduce it before the core transaction and database behavior is correct.

## 41. Suggested backend package structure

```text
com.sahanswitch
├── participant
│   ├── api
│   ├── application
│   ├── domain
│   └── persistence
├── payment
│   ├── api
│   ├── application
│   ├── domain
│   └── persistence
├── integration
│   ├── api
│   ├── application
│   └── adapter
├── messaging
├── security
├── reporting
├── audit
├── common
└── config
```

This is a suggested modular organization, not a mandatory universal architecture.

## 42. Suggested database tables

### participants

- `id`
- `code`
- `name`
- `status`
- `created_at`
- `updated_at`

### payments

- `id`
- `reference`
- `sender_participant_id`
- `receiver_participant_id`
- `amount`
- `currency`
- `status`
- `version`
- `created_at`
- `updated_at`

### payment_events

- `id`
- `payment_id`
- `event_type`
- `previous_status`
- `new_status`
- `reason_code`
- `correlation_id`
- `created_at`

### idempotency_records

- `id`
- `participant_id`
- `idempotency_key`
- `request_hash`
- `payment_id`
- `state`
- `created_at`
- `expires_at`

### outbox_events

- `id`
- `aggregate_type`
- `aggregate_id`
- `event_type`
- `payload`
- `created_at`
- `published_at`

### audit_logs

- `id`
- `actor_id`
- `action`
- `resource_type`
- `resource_id`
- `correlation_id`
- `created_at`

Define foreign keys, uniqueness, check constraints, indexes, and retention policies from the requirements.

## 43. Core practice APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/participants` | Register participant |
| GET | `/api/v1/participants` | List participants |
| GET | `/api/v1/participants/{id}` | Retrieve participant |
| POST | `/api/v1/payments` | Initiate payment |
| GET | `/api/v1/payments/{id}` | Retrieve payment |
| GET | `/api/v1/payments` | Search payments |
| POST | `/api/v1/payments/{id}/status-inquiries` | Simulate status inquiry |
| POST | `/api/v1/payments/{id}/reversals` | Request simulated reversal |
| GET | `/api/v1/reports/transactions` | Transaction report |

Document the request/response, validation, status codes, authentication, and idempotency behavior for each endpoint.

## 44. Implementation sequence

1. Inspect and run the existing backend.
2. Run current tests and record the baseline.
3. Confirm the database connection.
4. Review existing Flyway migrations.
5. Review participant and payment entities.
6. Implement or verify participant APIs.
7. Implement payment validation.
8. Implement payment persistence and events.
9. Implement idempotency with a database constraint.
10. Implement routing through adapter interfaces.
11. Add mock participants.
12. Model timeout and uncertain outcomes.
13. Add status inquiry and reversal modelling.
14. Add XML parsing/XSD validation exercise.
15. Add unit and integration tests.
16. Build the React dashboard.
17. Add security and audit controls.
18. Add Docker/README/architecture documentation.

Do not add new migrations that conflict with the repository's existing Flyway version history. Inspect the current project first.

---

# Part XII — Assessment practice

## 45. Coding exercise A: Participant API

**Time target:** 30–40 minutes.

Implement:
- Create participant.
- List participants.
- Retrieve participant by ID.
- Validate unique participant code.
- Return suitable HTTP statuses.
- Write at least three tests.

Discussion questions:
1. Why should validation be in more than one layer?
2. Why should the controller not directly call the repository for all business logic?
3. How do you handle duplicate participant codes?
4. How do you test the service?

## 46. Coding exercise B: Payment initiation

**Time target:** 45–60 minutes.

Implement:
- Payment request DTO.
- Amount/currency validation.
- Sender/receiver participant validation.
- Payment entity and repository.
- Initial payment event.
- API response.
- Unit and integration tests.

Discussion:
1. Why use `BigDecimal`?
2. Why store a currency?
3. Why separate payment from payment events?
4. Which changes must be atomic?
5. What should happen when the database write fails?

## 47. Coding exercise C: Idempotency

**Time target:** 30–45 minutes.

Implement:
- Idempotency key.
- Request hash.
- Unique constraint.
- Existing-result lookup.
- Conflicting-payload response.
- Concurrency test.

Discussion:
1. Why isn't an in-memory map sufficient?
2. What happens if two requests arrive simultaneously?
3. What is the role of the unique constraint?
4. What happens if the original request is still processing?

## 48. Coding exercise D: SQL

**Time target:** 20 minutes.

Given `payments` and `participants`, write queries to:

1. List the most recent 20 payments.
2. Count payments by status.
3. Calculate total amount by currency and status.
4. Find payments for a given participant.
5. Find duplicate references.
6. Find payments created during a date range.
7. Explain which index might help the most common query.

## 49. Coding exercise E: React

**Time target:** 30–45 minutes.

Build a table with:
- Payment reference.
- Sender.
- Receiver.
- Amount.
- Currency.
- Status.
- Search.
- Status filter.
- Loading/error/empty states.

Discussion:
1. What is component state?
2. What are props?
3. What does `useEffect` do?
4. Why do list items need stable keys?
5. Why must backend authorization remain authoritative?

## 50. Integration exercise: ISO 20022

**Time target:** 30–45 minutes.

Given a simplified XML teaching message:
1. Parse XML.
2. Extract message ID.
3. Extract amount and currency.
4. Explain how XSD validation works.
5. Explain how namespaces affect XPath.
6. Map the extracted fields to a Java DTO.
7. Explain how you would validate against the exact production message definition.

Do not claim that the simplified teaching message is a valid production `pacs.008`.

---

# Part XIII — Technical interview question bank

Use these questions for verbal practice. Give a short answer, then an example, then a trade-off or failure scenario.

## Java and Spring Boot

1. Explain OOP and its four main principles.
2. What is the difference between an interface and an abstract class?
3. What is dependency injection?
4. What is a Spring Bean?
5. Explain `@Component`, `@Service`, and `@Repository`.
6. What does `@Transactional` do?
7. What is the difference between checked and unchecked exceptions?
8. What is the difference between `HashMap` and `ConcurrentHashMap`?
9. Why use DTOs?
10. What is the N+1 query problem?
11. What is optimistic locking?
12. What does SOLID mean?

## Database and SQL

13. Explain primary key and foreign key.
14. Explain normalization.
15. What is an index?
16. When can an index hurt performance?
17. Explain ACID.
18. What is a deadlock?
19. Compare optimistic and pessimistic locking.
20. Explain transaction isolation.
21. How would you prevent duplicate payment references?
22. What is a Flyway migration?
23. How would you investigate a slow query?

## Payments and financial messaging

24. What is a payment switch?
25. What is the difference between initiation, processing, clearing, and settlement?
26. What is idempotency?
27. What happens if a participant times out?
28. Why should a payment have a unique reference?
29. What is reconciliation?
30. What is the difference between a reversal, return, and refund?
31. What is ISO 20022?
32. What is `pacs.008`?
33. What is `pacs.002`?
34. What is `pacs.004`?
35. What is XSD?
36. What is XPath?
37. What is XSLT?
38. What is ISO 8583?
39. What is an MTI?
40. What is a bitmap?
41. Explain ISO 20022 versus ISO 8583.

## Frontend

42. What is React?
43. What are components and props?
44. What is state?
45. What does `useEffect` do?
46. What is TypeScript?
47. What is the difference between `type` and `interface`?
48. How do you handle API errors?
49. How do you protect a frontend route?
50. Why is frontend authorization insufficient?

## Integration and operations

51. REST versus gRPC?
52. RabbitMQ versus Kafka?
53. What is a message acknowledgment?
54. What is a dead-letter queue?
55. What is the transactional outbox pattern?
56. What is a webhook?
57. What is a correlation ID?
58. What is distributed tracing?
59. What is a circuit breaker?
60. How would you investigate a production incident?

---

# Part XIV — Model discussion answers

## 51. How would you design a payment switch?

A strong structured answer:

1. Clarify participants, message types, volumes, scheme rules, and availability requirements.
2. Identify the external interfaces and supported standards.
3. Define a canonical internal payment model without losing source identifiers or semantics.
4. Separate message parsing, validation, routing, and participant-specific adapters.
5. Store payment state and immutable event history.
6. Enforce idempotency and concurrency controls.
7. Define timeout, status-inquiry, reversal, and reconciliation behavior.
8. Secure communication and enforce participant authorization.
9. Add metrics, logs, traces, alerting, and audit evidence.
10. Define deployment, recovery, and operational procedures.

Explain trade-offs rather than claiming one architecture is always best.

## 52. How do you handle a duplicate payment?

A strong answer:

- Require an idempotency key or scheme-defined unique instruction identifier.
- Scope the key correctly to the authenticated participant/client.
- Store a request fingerprint.
- Enforce uniqueness in the database.
- Return the original result for a repeated equivalent request.
- Reject conflicting reuse.
- Handle simultaneous requests safely.
- Deduplicate downstream messages and external operations.
- Preserve the original reference and audit history.

## 53. How do you handle a participant timeout?

A strong answer:

- A timeout is not proof of failure.
- Preserve the original request and reference.
- Record the communication failure and correlation ID.
- Use status inquiry or reconciliation according to the scheme.
- Avoid a new logical payment.
- Retry only if the protocol makes it safe.
- Update the final business outcome only when sufficient evidence is available.

## 54. How do you secure a payment API?

A strong answer:

- TLS for transport.
- Strong authentication.
- Participant-level authorization.
- Object-level authorization.
- Input validation.
- Rate limiting.
- Idempotency.
- Secure secret/key handling.
- Audit trails.
- Data minimization and masking.
- Dependency/security testing.
- Monitoring and incident response.

---

# Part XV — Final preparation and laptop checklist

## 55. Verify your local environment

Run the relevant checks in PowerShell:

```powershell
java -version
javac -version
node -v
npm -v
git --version
docker --version
psql --version
```

For your existing Maven project:

```powershell
cd backend
.\mvnw.cmd clean test
```

If the project uses a different Java version, use the project's configured version.

### Before assessment day

- [ ] Laptop boots reliably.
- [ ] Charger packed.
- [ ] IDE opens the project.
- [ ] JDK and Maven wrapper work.
- [ ] Node and npm work.
- [ ] PostgreSQL works.
- [ ] Docker works if required.
- [ ] Git works.
- [ ] Project dependencies are cached locally where possible.
- [ ] Existing project tests pass.
- [ ] Database backup exists.
- [ ] Practice project can run without internet if dependencies are already available.
- [ ] Valid ID packed.
- [ ] Venue and travel arrangements confirmed from the official email.

Do not assume the assessment permits AI assistants, internet access, prewritten code, or external references. Follow the organizers' instructions.

---

# Part XVI — Five-day study execution plan

The aim is focused learning and implementation, not memorization.

## 18 November — Payment domain and standards

- Understand payment switch architecture.
- Understand payment lifecycle.
- Learn ISO 20022 purpose and key messages.
- Understand XML, XSD, XPath, and XSLT.
- Learn ISO 8583's MTI, bitmap, and data elements.
- Draw the Bank A → switch → Bank B flow.

**Deliverable:** Explain the standards and trace a simulated transaction.

## 19 November — Java, Spring Boot, and PostgreSQL

- Review Java OOP and SOLID.
- Implement controller/service/repository layers.
- Build participant APIs.
- Practise SQL joins and aggregation.
- Understand ACID and isolation.
- Implement payment persistence.

**Deliverable:** Working APIs with database migrations and tests.

## 20 November — Payment correctness and integrations

- Implement idempotency.
- Handle concurrent duplicate requests.
- Model timeouts and uncertain outcomes.
- Implement mock participant adapters.
- Practise status inquiry and reversal modelling.
- Understand REST, gRPC, RabbitMQ, and Kafka.
- Implement XML parsing exercise.

**Deliverable:** A tested simulated payment flow.

## 21 November — Frontend, security, and quality

- Build transaction table in React.
- Integrate backend API.
- Add loading, empty, and error states.
- Add authentication/authorization.
- Write JUnit and Mockito tests.
- Review OWASP API risks.
- Review Docker and CI/CD.

**Deliverable:** A functioning full-stack application with a test suite.

## 22 November — Mock assessment

- Timed backend coding exercise.
- SQL exercise.
- Frontend exercise.
- ISO/XML question.
- Payment failure scenario.
- System-design question.
- Verbal explanation of your code.
- Review only weak areas.

**Deliverable:** Confidence in the complete workflow.

## 23 November — Assessment

Arrive early. Read the instructions carefully. Clarify requirements before coding. Implement the smallest correct solution first. Test it. Explain trade-offs honestly.

---

# Part XVII — Self-assessment tracker

Use this as a progress checklist. A topic is not complete just because you have read it.

## Backend

- [ ] I can explain OOP and SOLID.
- [ ] I can build a Spring Boot REST API.
- [ ] I can separate controller, service, and repository.
- [ ] I can validate DTOs.
- [ ] I can handle exceptions consistently.
- [ ] I understand JPA and Hibernate.
- [ ] I can write unit tests.

## Database

- [ ] I can design related tables.
- [ ] I can write joins and aggregation queries.
- [ ] I can explain normalization.
- [ ] I understand indexes.
- [ ] I can explain ACID.
- [ ] I understand isolation and locking.
- [ ] I can implement Flyway migrations.

## Payments

- [ ] I can explain a payment switch.
- [ ] I understand initiation, processing, clearing, and settlement.
- [ ] I can explain idempotency.
- [ ] I can handle timeout/unknown outcomes.
- [ ] I understand routing.
- [ ] I understand reversals, returns, and refunds.
- [ ] I understand reconciliation.

## Standards and integration

- [ ] I can explain ISO 20022.
- [ ] I recognize `pacs.008`, `pacs.002`, and `pacs.004`.
- [ ] I understand XML and XSD.
- [ ] I can explain XPath and XSLT.
- [ ] I can explain ISO 8583.
- [ ] I understand MTI, bitmap, and data elements.
- [ ] I can compare REST and gRPC.
- [ ] I can explain RabbitMQ and Kafka.

## Frontend

- [ ] I can build React components.
- [ ] I understand props and state.
- [ ] I can use `useEffect` appropriately.
- [ ] I can type API data with TypeScript.
- [ ] I can build a data table.
- [ ] I can handle API errors.

## Security and operations

- [ ] I understand authentication versus authorization.
- [ ] I understand JWT validation.
- [ ] I can identify common OWASP API risks.
- [ ] I know how to protect secrets.
- [ ] I can write unit and integration tests.
- [ ] I understand Docker basics.
- [ ] I can explain logs, metrics, and traces.
- [ ] I understand incident handling.

---

# Part XVIII — Official learning references

Use official documentation for implementation details. Standards catalogues and scheme usage guidelines take precedence over informal tutorials.

## ISO and financial messaging

- ISO 20022 official site: https://www.iso20022.org/
- ISO 20022 message definitions/catalogue: https://www.iso20022.org/iso-20022-message-definitions
- ISO 20022 archive and resources: https://www.iso20022.org/
- ISO 8583 standard catalogue: https://www.iso.org/standard/79451.html
- World Bank payment systems resources: https://www.worldbank.org/en/topic/financialinclusion

## Java and backend

- Java learning: https://dev.java/learn/
- Spring Boot reference: https://docs.spring.io/spring-boot/reference/
- Spring Framework transactions: https://docs.spring.io/spring-framework/reference/data-access/transaction.html
- Spring testing: https://docs.spring.io/spring-boot/reference/testing/
- JUnit 5: https://junit.org/junit5/docs/current/user-guide/

## Database

- PostgreSQL documentation: https://www.postgresql.org/docs/
- PostgreSQL transaction isolation: https://www.postgresql.org/docs/current/transaction-iso.html
- Flyway documentation: https://documentation.red-gate.com/flyway

## Frontend

- React Learn: https://react.dev/learn
- TypeScript handbook: https://www.typescriptlang.org/docs/handbook/intro.html

## Integration and operations

- RabbitMQ tutorials: https://www.rabbitmq.com/tutorials
- Apache Kafka documentation: https://kafka.apache.org/documentation/
- gRPC documentation: https://grpc.io/docs/
- Protocol Buffers: https://protobuf.dev/
- Docker getting started: https://docs.docker.com/get-started/

## Security

- OWASP API Security Top 10: https://owasp.org/API-Security/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- PCI Security Standards Council: https://www.pcisecuritystandards.org/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework

---

# Final advice

You do not need to recite every ISO message number or remember every Spring annotation. You need a working mental model.

When you see a technical problem, ask:

1. What is the business requirement?
2. What data enters the system?
3. How do I validate it?
4. What state changes?
5. What if two requests happen simultaneously?
6. What if a dependency fails?
7. How do I prevent duplicate effects?
8. How do I secure the operation?
9. How do I test it?
10. How will an operator investigate it later?

That way of thinking is more valuable than memorizing a list of definitions.

**Your primary goal for this assessment:** Be able to build a small, correct, testable full-stack feature, explain its data flow, handle failure cases, and justify your engineering decisions.

You are preparing to demonstrate engineering judgment—not to memorize an entire payment-industry standards library.
