# Deep SSO ↔ Reputation Platform: End-to-End Flow

## Overview

This document describes the complete journey from an admin starting a reputation calculation to users having their final reputation scores.

---

## The Story

### Act 1: Setup & Configuration

The admin wants to calculate reputation scores for the community. They configure the parent algorithm, which depends on three child algorithms:

- Voting Engagement
- Portal Engagement
- Token Engagement

The admin starts the run, and the system creates a unique run ID.

---

### Act 2: Child Algorithms Execute (In Parallel)

Each child algorithm independently requests identity mappings from Deep SSO.

#### Voting Engagement Example

**Algorithm requests:**

> "I need to calculate scores. Give me a list of all users who consented to reputation calculation. For each user, give me their voting collection ID mapped to a temporary sub-ID."

**Deep SSO responds:**

1. Checks which users have consent enabled
2. For each consenting user, generates a brand new random sub-ID
3. Creates mappings like: `collection-user-12345 → sub-a7f3c9d2`
4. Returns the list to the algorithm
5. Keeps the mapping secret (stores it internally)

The algorithm now has ~1000 mappings but has no idea who these users actually are.

#### Algorithm Processing

The algorithm:

1. Takes the raw IDs (`collection-user-12345`, `user@gmail.com`, `0x1234`, etc.)
2. Uses them with external data sources (Excel sheet, Portal API, blockchain, etc.)
3. Calculates scores using the sub-IDs, not the raw IDs

Example: `sub-a7f3c9d2` gets score `12.0`

#### Encryption & Submission

Before sending scores back, the algorithm encrypts each score using a secret key only Reputation Platform knows:

- **Original:** `{ sub-id: "sub-a7f3c9d2", score: 12.0, metadata: { ... } }`
- **Encrypted:** `{ sub-id: "sub-a7f3c9d2", encrypted_blob: "8f3a9c2e...", metadata: { ... } }`

Deep SSO will store this but cannot read the `12.0` value.

The algorithm sends encrypted scores to Deep SSO with a signature proving "Reputation Platform created this data."

**Deep SSO:**
1. Verifies the signature (confirms authenticity)
2. Stores the encrypted scores in a database
3. Cannot decrypt them - the scores are locked

#### Other Child Algorithms

The same process happens for Portal Engagement and Token Engagement algorithms:

- **Portal Algorithm:** Gets `user@gmail.com → sub-x8k2d9f1`, calculates score `3.5`
- **Token Algorithm:** Gets `0x1234... → sub-m5n7p3q9`, calculates score `5.2`

Each child algorithm uses **different sub-IDs** for the same user, making them unlinkable.

---

### Act 3: Aggregation

The parent algorithm requests score data from Deep SSO for all consenting users.

**Deep SSO internally knows** that multiple sub-IDs belong to the same user:

```
Real User: john@example.com
  sub-a7f3c9d2 → encrypted score from voting
  sub-x8k2d9f1 → encrypted score from portal
  sub-m5n7p3q9 → encrypted score from blockchain
```

**Deep SSO generates a fourth sub-ID** for aggregation and returns:

```json
{
  "sub-agg-z9w4k7m2": {
    "algo-run-a1b2c3": "encrypted_blob_1",
    "algo-run-d4e5f6": "encrypted_blob_2",
    "algo-run-g7h8i9": "encrypted_blob_3"
  }
}
```

The aggregation algorithm:

1. Has the key to decrypt the values
2. Decrypts all three scores: `12.0`, `3.5`, `5.2`
3. Calculates weighted final score: `8.34`
4. Encrypts the final score
5. Sends it back to Deep SSO

---

### Act 4: Final Score Storage

**Deep SSO:**
1. Receives encrypted final score for `sub-z9w4k7m2`
2. Maps `sub-z9w4k7m2` back to `john@example.com` (internally)
3. Stores: `{ john@example.com: encrypted_final_score }`
4. Still cannot read the score value

---

### Act 5: Score Retrieval

When a user requests their score:

1. **Portal → Deep SSO:** "What's john@example.com's score?"
2. **Deep SSO → Portal:** Returns `{ encrypted_blob }`
3. **Portal → Reputation Platform:** "Decrypt this for john@example.com"
4. **Reputation Platform:** Validates user ownership, decrypts, and returns `8.34`
5. **User sees:** "Your reputation: 8.34"

Reputation Platform provides a public decryption endpoint that validates and decrypts scores on request.

---

## Privacy Model

### Different Sub-IDs Per Algorithm

For the same user in the same run:

- **Voting Algorithm sees:** `sub-a7f3c9d2`
- **Portal Algorithm sees:** `sub-x8k2d9f1`
- **Token Algorithm sees:** `sub-m5n7p3q9`
- **Aggregation sees:** `sub-z9w4k7m2`

These sub-IDs are **unlinkable** - even Reputation Platform teams cannot tell they belong to the same person.

### Separation of Knowledge

| System | Knows | Doesn't Know |
|--------|-------|--------------|
| **Deep SSO** | User identities, sub-ID mappings | Score values (encrypted) |
| **Reputation Platform** | Score values (can decrypt) | User identities (only sees sub-IDs) |
| **Child Algorithms** | Individual component scores | Other algorithms' sub-IDs for same user |

**Both systems must be compromised** to link identities to scores.

---

## Key Features

✅ **Consent Enforced** - Only users who opted in are scored  
✅ **Privacy Preserved** - Multiple unlinkable sub-IDs per user  
✅ **Encrypted Storage** - Deep SSO cannot read score values  
✅ **Verifiable Integrity** - Signatures prove authenticity  
✅ **Defense in Depth** - Even internal teams cannot correlate data

## Flow Diagram
```mermaid
sequenceDiagram
    participant Admin
    participant RepPlatform as Reputation Platform
    participant VotingAlgo as Voting Algorithm
    participant PortalAlgo as Portal Algorithm
    participant TokenAlgo as Token Algorithm
    participant DeepSSO as Deep SSO
    participant AggAlgo as Aggregation Algorithm
    participant Portal
    participant User

    Note over Admin,User: ACT 1: Setup & Configuration
    Admin->>RepPlatform: Configure parent algorithm with 3 child algos
    Admin->>RepPlatform: Start reputation run
    RepPlatform-->>Admin: Run ID created

    Note over Admin,User: ACT 2: Child Algorithms Execute (Parallel)
    
    rect rgb(230, 240, 255)
        Note over VotingAlgo,DeepSSO: Voting Engagement Flow
        VotingAlgo->>DeepSSO: Request identity mappings<br/>(consenting users only)
        DeepSSO->>DeepSSO: Check consent status
        DeepSSO->>DeepSSO: Generate random sub-IDs<br/>(collection-user-12345 → sub-a7f3c9d2)
        DeepSSO-->>VotingAlgo: Return ~1000 mappings
        VotingAlgo->>VotingAlgo: Fetch external data using raw IDs
        VotingAlgo->>VotingAlgo: Calculate scores using sub-IDs<br/>(sub-a7f3c9d2 → 12.0)
        VotingAlgo->>VotingAlgo: Encrypt scores with RepPlatform key<br/>(12.0 → "8f3a9c2e...")
        VotingAlgo->>DeepSSO: Submit encrypted scores + signature
        DeepSSO->>DeepSSO: Verify signature
        DeepSSO->>DeepSSO: Store encrypted scores<br/>(cannot decrypt)
    end

    rect rgb(240, 255, 240)
        Note over PortalAlgo,DeepSSO: Portal Engagement Flow
        PortalAlgo->>DeepSSO: Request identity mappings
        DeepSSO->>DeepSSO: Generate different sub-IDs<br/>(user@gmail.com → sub-x8k2d9f1)
        DeepSSO-->>PortalAlgo: Return mappings
        PortalAlgo->>PortalAlgo: Calculate & encrypt scores<br/>(sub-x8k2d9f1 → 3.5)
        PortalAlgo->>DeepSSO: Submit encrypted scores
        DeepSSO->>DeepSSO: Store encrypted scores
    end

    rect rgb(255, 240, 240)
        Note over TokenAlgo,DeepSSO: Token Engagement Flow
        TokenAlgo->>DeepSSO: Request identity mappings
        DeepSSO->>DeepSSO: Generate different sub-IDs<br/>(0x1234 → sub-m5n7p3q9)
        DeepSSO-->>TokenAlgo: Return mappings
        TokenAlgo->>TokenAlgo: Calculate & encrypt scores<br/>(sub-m5n7p3q9 → 5.2)
        TokenAlgo->>DeepSSO: Submit encrypted scores
        DeepSSO->>DeepSSO: Store encrypted scores
    end

    Note over Admin,User: ACT 3: Aggregation
    
    AggAlgo->>DeepSSO: Request all scores for consenting users
    DeepSSO->>DeepSSO: Map same user's sub-IDs internally:<br/>john@example.com →<br/>  sub-a7f3c9d2 (voting)<br/>  sub-x8k2d9f1 (portal)<br/>  sub-m5n7p3q9 (token)
    DeepSSO->>DeepSSO: Generate aggregation sub-ID<br/>(sub-agg-z9w4k7m2)
    DeepSSO-->>AggAlgo: Return grouped encrypted scores<br/>{sub-agg-z9w4k7m2: {<br/>  algo-run-a1b2c3: "encrypted_blob_1",<br/>  algo-run-d4e5f6: "encrypted_blob_2",<br/>  algo-run-g7h8i9: "encrypted_blob_3"}}
    AggAlgo->>AggAlgo: Decrypt scores<br/>(12.0, 3.5, 5.2)
    AggAlgo->>AggAlgo: Calculate weighted final score<br/>(8.34)
    AggAlgo->>AggAlgo: Encrypt final score
    AggAlgo->>DeepSSO: Submit encrypted final scores

    Note over Admin,User: ACT 4: Final Score Storage
    
    DeepSSO->>DeepSSO: Map aggregation sub-ID to real user<br/>(sub-z9w4k7m2 → john@example.com)
    DeepSSO->>DeepSSO: Store encrypted final score<br/>(still cannot decrypt)

    Note over Admin,User: ACT 5: Score Retrieval
    
    User->>Portal: Request my reputation score
    Portal->>DeepSSO: Get score for john@example.com
    DeepSSO-->>Portal: Return encrypted_blob
    Portal->>RepPlatform: Decrypt score for john@example.com
    RepPlatform->>RepPlatform: Validate user ownership
    RepPlatform->>RepPlatform: Decrypt score (8.34)
    RepPlatform-->>Portal: Return decrypted score
    Portal-->>User: Your reputation: 8.34

    Note over Admin,User: Privacy Model: Same user has 4 unlinkable sub-IDs<br/>Deep SSO knows identities but not scores<br/>RepPlatform knows scores but not identities
```