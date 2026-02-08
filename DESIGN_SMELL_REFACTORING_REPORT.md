# Design Smell Analysis & Refactoring Report

**Target File:** `app/src/main/java/org/apache/roller/weblogger/business/jpa/JPAOAuthManagerImpl.java`

---

## Smell 1: Duplicated Code (Code Clones)

### Description

Two distinct duplication clusters were found in `JPAOAuthManagerImpl`:

1. **Token generation** — `generateRequestToken()` and `generateAccessToken()` both contained the identical inline expression:
   ```java
   String token_data = consumer_key + System.nanoTime();
   String token = DigestUtils.md5Hex(token_data);
   ```
   This was copy-pasted rather than extracted into a shared method.

2. **Record-to-consumer conversion** — `OAuthConsumer` objects were manually assembled from `OAuthConsumerRecord` fields in three separate locations:
   - `getConsumer()` (site-wide consumer lookup)
   - `getConsumerByUsername()` (per-user consumer lookup)
   - `consumerFromRecord()` (helper that existed but was not used by the above two)

   Each location created an `OAuthConsumer`, set `consumerKey`, `consumerSecret`, and conditionally set the `"userId"` property — but `getConsumer()` and `getConsumerByUsername()` did this inline instead of calling `consumerFromRecord()`.

### Proposed Refactoring Strategy

| Technique | Application |
|---|---|
| **Extract Method** | Create a single `generateToken(String seed)` method and call it from both `generateRequestToken()` and `generateAccessToken()` |
| **Consolidate Duplicate Code** | Remove inline consumer construction from `getConsumer()` and `getConsumerByUsername()`; route all conversion through a single path (moved to `OAuthConsumerRecord.toConsumer()` — see Smell 2) |

### Why This Refactoring Is Appropriate

- **Single Point of Change:** If the token generation algorithm needs to change (e.g., switching from MD5 to SHA-256), only one method needs updating instead of two.
- **Reduced Defect Risk:** Inline duplication invites inconsistency — one copy could be updated while the other is forgotten.
- **DRY Principle:** The original `consumerFromRecord()` helper already existed but was bypassed. Consolidating through one path eliminates the dead-code ambiguity.

### Affected Methods and Classes

| Class | Method | Change |
|---|---|---|
| `JPAOAuthManagerImpl` | `generateRequestToken()` | Now calls `generateToken(seed)` instead of inline MD5 |
| `JPAOAuthManagerImpl` | `generateAccessToken()` | Now calls `generateToken(seed)` instead of inline MD5 |
| `JPAOAuthManagerImpl` | `generateToken(String)` | **New** — extracted method containing the shared token logic |
| `JPAOAuthManagerImpl` | `getConsumer()` | Removed inline conversion; now calls `record.toConsumer()` |
| `JPAOAuthManagerImpl` | `getConsumerByUsername()` | Removed inline conversion; now calls `record.toConsumer()` |
| `JPAOAuthManagerImpl` | `getConsumerByKey()` | Removed inline conversion; now calls `record.toConsumer()` |
| `JPAOAuthManagerImpl` | `addConsumer(String, String)` | Now calls `record.toConsumer()` to return the result |
| `JPAOAuthManagerImpl` | `consumerFromRecord()` | **Removed** — superseded by `OAuthConsumerRecord.toConsumer()` |

---

## Smell 2: Feature Envy (Misplaced Responsibility)

### Description

Three methods in `JPAOAuthManagerImpl` were intensely coupled to the internal fields of the POJO record classes, exhibiting classic Feature Envy:

- **`consumerFromRecord(OAuthConsumerRecord)`** — Reached into `record.getConsumerKey()`, `record.getConsumerSecret()`, `record.getUserName()` to construct an `OAuthConsumer`.
- **`accessorFromRecord(OAuthAccessorRecord)`** — Reached into `record.getAccessToken()`, `record.getRequestToken()`, `record.getTokenSecret()`, `record.getAuthorized()`, `record.getUserName()` to construct an `OAuthAccessor`.
- **`addAccessor(OAuthAccessor)`** — Reached into `accessor.consumer.consumerKey`, `accessor.requestToken`, `accessor.accessToken`, `accessor.tokenSecret` and multiple `accessor.getProperty()` calls to construct an `OAuthAccessorRecord`.

These methods used more data from the record/accessor objects than from the manager itself, indicating the logic belongs with the data.

### Proposed Refactoring Strategy

| Technique | Application |
|---|---|
| **Move Method** | Move `consumerFromRecord()` logic into `OAuthConsumerRecord.toConsumer(OAuthServiceProvider)` |
| **Move Method** | Move `accessorFromRecord()` logic into `OAuthAccessorRecord.toAccessor(OAuthConsumer)` |
| **Move Method + Extract Factory** | Move the record-creation logic from `addAccessor()` into `OAuthAccessorRecord.fromAccessor(OAuthAccessor)` as a static factory method |

### Why This Refactoring Is Appropriate

- **Information Expert Principle:** The POJO records have direct access to their own fields — they are the natural home for conversion logic.
- **Reduced Coupling:** The manager no longer needs intimate knowledge of which record fields map to which OAuth object fields. It simply calls `record.toConsumer()` or `record.toAccessor()`.
- **Cohesion:** The record classes become more cohesive — they hold the data *and* know how to present it in domain terms. The manager stays focused on orchestration (queries, persistence, business rules).
- **Reusability:** If other classes ever need to convert records to OAuth objects, the logic is available on the POJO itself rather than locked inside the manager.

### Affected Methods and Classes

| Class | Method | Change |
|---|---|---|
| `OAuthConsumerRecord` | `toConsumer(OAuthServiceProvider)` | **New** — converts record to `OAuthConsumer` |
| `OAuthAccessorRecord` | `toAccessor(OAuthConsumer)` | **New** — converts record to `OAuthAccessor` |
| `OAuthAccessorRecord` | `fromAccessor(OAuthAccessor)` | **New** — static factory, creates record from `OAuthAccessor` |
| `JPAOAuthManagerImpl` | `consumerFromRecord()` | **Removed** — replaced by `OAuthConsumerRecord.toConsumer()` |
| `JPAOAuthManagerImpl` | `accessorFromRecord()` | **Removed** — replaced by `OAuthAccessorRecord.toAccessor()` |
| `JPAOAuthManagerImpl` | `addAccessor()` | Simplified to a one-liner: `OAuthAccessorRecord.fromAccessor(accessor)` |
| `JPAOAuthManagerImpl` | `getAccessorByKey()` | Now calls `record.toAccessor(consumer)` |
| `JPAOAuthManagerImpl` | `getAccessorByToken()` | Now calls `record.toAccessor(consumer)` |

---

## Smell 3: Deficient Encapsulation (Magic Strings)

### Description

The string literals `"userId"` and `"authorized"` were used as property keys for `OAuthConsumer.setProperty()` / `OAuthAccessor.setProperty()` / `getProperty()` calls scattered across **7 files**:

| File | Occurrences |
|---|---|
| `JPAOAuthManagerImpl.java` | `"userId"` x2, `"authorized"` x1 |
| `OAuthAccessorRecord.java` | (used in new conversion methods) |
| `OAuthConsumerRecord.java` | (used in new conversion methods) |
| `AccessTokenServlet.java` | `"authorized"` x1 |
| `AuthorizationServlet.java` | `"authorized"` x1, `"userId"` x1 |
| `RollerAtomHandler.java` | `"userId"` x1 |
| `JPAOAuthManagerTest.java` | `"userId"` x1 |

These "magic strings" are fragile — a typo (e.g., `"userid"` vs `"userId"`) silently fails at runtime with no compiler warning, producing null values that cause hard-to-trace bugs.

### Proposed Refactoring Strategy

| Technique | Application |
|---|---|
| **Replace Magic Literal with Symbolic Constant** | Define `public static final String PROPERTY_USER_ID = "userId"` and `public static final String PROPERTY_AUTHORIZED = "authorized"` on `OAuthConsumerRecord` |
| **Update All References** | Replace every bare string occurrence across all 7 files with the constant reference |

The constants are placed on `OAuthConsumerRecord` because:
- It is the central domain POJO in the OAuth subsystem
- Both constants relate to OAuth property semantics, and `OAuthConsumerRecord` already imports `net.oauth.OAuthConsumer`
- `OAuthAccessorRecord` references `OAuthConsumerRecord` naturally (an accessor belongs to a consumer)

### Why This Refactoring Is Appropriate

- **Compile-Time Safety:** A misspelled constant name (e.g., `PROPRETY_USER_ID`) causes an immediate compilation error. A misspelled string (`"usreId"`) compiles silently and fails at runtime.
- **Single Source of Truth:** If the property key ever needs to change, there is exactly one place to update.
- **Discoverability:** IDE auto-complete surfaces `OAuthConsumerRecord.PROPERTY_` — developers don't need to grep for string patterns.
- **Cross-File Consistency:** The same semantic concept (user identity stored as an OAuth property) now has a single canonical representation across all 7 files.

### Affected Methods and Classes

| Class | Method/Location | Change |
|---|---|---|
| `OAuthConsumerRecord` | Class-level constants | **New** — `PROPERTY_USER_ID`, `PROPERTY_AUTHORIZED` |
| `OAuthConsumerRecord` | `toConsumer()` | Uses `PROPERTY_USER_ID` |
| `OAuthAccessorRecord` | `toAccessor()` | Uses `PROPERTY_AUTHORIZED`, `PROPERTY_USER_ID` |
| `OAuthAccessorRecord` | `fromAccessor()` | Uses `PROPERTY_USER_ID`, `PROPERTY_AUTHORIZED` |
| `JPAOAuthManagerImpl` | `markAsAuthorized()` | No longer sets string properties directly (handled by record) |
| `AccessTokenServlet` | `processRequest()` | `"authorized"` → `OAuthConsumerRecord.PROPERTY_AUTHORIZED` |
| `AuthorizationServlet` | `doGet()` | `"authorized"` → `OAuthConsumerRecord.PROPERTY_AUTHORIZED` |
| `AuthorizationServlet` | `doPost()` | `"userId"` → `OAuthConsumerRecord.PROPERTY_USER_ID` |
| `RollerAtomHandler` | `authenticationOAUTH()` | `"userId"` → `OAuthConsumerRecord.PROPERTY_USER_ID` |
| `JPAOAuthManagerTest` | `testCRUD()` | `"userId"` → `OAuthConsumerRecord.PROPERTY_USER_ID` |

---

## Summary of All Changed Files

| File | Smells Addressed | Nature of Change |
|---|---|---|
| `JPAOAuthManagerImpl.java` | 1, 2, 3 | Extracted `generateToken()`; removed `consumerFromRecord()`, `accessorFromRecord()`; delegated conversion to POJOs |
| `OAuthConsumerRecord.java` | 2, 3 | Added `toConsumer()` method and `PROPERTY_USER_ID` / `PROPERTY_AUTHORIZED` constants |
| `OAuthAccessorRecord.java` | 2, 3 | Added `toAccessor()` and `fromAccessor()` methods; uses shared constants |
| `AccessTokenServlet.java` | 3 | Replaced `"authorized"` magic string with constant |
| `AuthorizationServlet.java` | 3 | Replaced `"authorized"` and `"userId"` magic strings with constants |
| `RollerAtomHandler.java` | 3 | Replaced `"userId"` magic string with constant |
| `JPAOAuthManagerTest.java` | 3 | Replaced `"userId"` magic string with constant |
