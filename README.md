# 🗳️ Blockchain Voting System – Spring Boot + JWT + SHA-256 + HMAC

A secure online voting backend built with **Java and Spring Boot**. Every vote is stored as a **block in a hash-linked chain**, so any change to a past vote breaks the chain and is detected straight away. Users sign in with **JWT**, passwords are **hashed**, and each block is signed with **HMAC-SHA256** so it can't be forged.

Built by **Vetrivel Balakrishnan** ([@Vetri-45](https://github.com/Vetri-45)).

## ✨ Features

- **Voter registration and login** with JWT authentication
- **Role-based access:** `ADMIN` and `VOTER`
- **Admin:** create elections, add candidates, start and end voting
- **One person, one vote:** each voter can vote only once per election
- **Blockchain ledger:** every vote becomes a block linked to the previous one by its SHA-256 hash
- **HMAC-SHA256 signature** on every block, using a server secret key
- **Chain validation:** an API checks the whole chain and reports any block that was changed
- **Results** counted from the blockchain itself
- **Voter privacy:** blocks store a hashed voter ID, not the voter's name or email
- Passwords stored with **BCrypt** hashing, never as plain text

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 3 | Application framework |
| Spring Security | Authentication and authorization |
| JWT (jjwt) | Stateless login tokens |
| SHA-256 | Block hashing (chain linking) |
| HMAC-SHA256 | Block signatures (tamper-proofing) |
| BCrypt | Password hashing |
| Spring Data JPA | Database access |
| MySQL / H2 | Database |
| Maven | Build tool |

## 🔐 How the Security Works

### 1. JWT authentication
1. The user logs in with email and password.
2. The server checks the password against the stored BCrypt hash.
3. If it matches, the server returns a signed **JWT** containing the user's ID and role.
4. Every protected request must send the token in the header:
   ```
   Authorization: Bearer <token>
   ```
5. A filter checks the token's signature and expiry before the request reaches the controller.

### 2. Blockchain with SHA-256
Each vote is stored as a block:

| Field | Description |
|---|---|
| index | Position in the chain (0 = genesis block) |
| timestamp | When the vote was cast |
| electionId | The election |
| candidateId | The chosen candidate |
| voterHash | SHA-256 of the voter ID + a salt (keeps the voter anonymous) |
| previousHash | Hash of the block before it |
| nonce | Number used for proof of work (optional) |
| hash | SHA-256 of all the fields above |
| signature | HMAC-SHA256 of `hash` with the server's secret key |

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Block 0      │     │ Block 1      │     │ Block 2      │
│ (Genesis)    │     │ vote: C2     │     │ vote: C1     │
│ prevHash: 0  │◄────│ prevHash: A1 │◄────│ prevHash: B7 │
│ hash: A1     │     │ hash: B7     │     │ hash: 9F     │
└──────────────┘     └──────────────┘     └──────────────┘
```

If someone edits the vote in Block 1, its hash changes. Block 2's `previousHash` then no longer matches, so the chain is reported as broken.

```java
String data = index + timestamp + electionId + candidateId + voterHash + previousHash + nonce;
String hash = sha256(data);
```

### 3. HMAC-SHA256 signatures
SHA-256 alone isn't enough. Someone with database access could change a vote **and recalculate every hash after it**. To stop this, each block's hash is also signed with **HMAC-SHA256** using a secret key that only the server knows:

```java
Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(secretKey.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
String signature = HexFormat.of().formatHex(mac.doFinal(hash.getBytes(StandardCharsets.UTF_8)));
```

Without the secret key, a forged block can't get a valid signature.

### 4. Chain validation
`GET /api/chain/validate` checks every block:
1. Recalculate its hash and compare it with the stored `hash`.
2. Check that `previousHash` equals the hash of the block before it.
3. Recalculate the HMAC and compare it with the stored `signature`.

Any failure is reported with the index of the bad block.

## 📁 Project Structure

```
blockchain-voting-system/
├── src/main/java/com/example/voting/
│   ├── VotingApplication.java
│   ├── config/
│   │   └── SecurityConfig.java
│   ├── security/
│   │   ├── JwtUtil.java
│   │   └── JwtAuthFilter.java
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── ElectionController.java
│   │   ├── VoteController.java
│   │   └── ChainController.java
│   ├── service/
│   │   ├── AuthService.java
│   │   ├── ElectionService.java
│   │   ├── VoteService.java
│   │   └── BlockchainService.java
│   ├── util/
│   │   └── HashUtil.java           SHA-256 and HMAC-SHA256 helpers
│   ├── repository/
│   │   ├── UserRepository.java
│   │   ├── ElectionRepository.java
│   │   ├── CandidateRepository.java
│   │   └── BlockRepository.java
│   └── model/
│       ├── User.java
│       ├── Election.java
│       ├── Candidate.java
│       └── Block.java
├── src/main/resources/
│   └── application.properties
└── pom.xml
```

## 🔗 API Endpoints

Base URL: `http://localhost:8080`

### Authentication (public)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a voter |
| POST | `/api/auth/login` | Log in and get a JWT |

### Elections

| Method | Endpoint | Role | Description |
|---|---|---|---|
| POST | `/api/elections` | ADMIN | Create an election |
| POST | `/api/elections/{id}/candidates` | ADMIN | Add a candidate |
| PUT | `/api/elections/{id}/start` | ADMIN | Open voting |
| PUT | `/api/elections/{id}/end` | ADMIN | Close voting |
| GET | `/api/elections` | ANY | List elections |
| GET | `/api/elections/{id}/candidates` | ANY | List candidates |

### Voting and blockchain

| Method | Endpoint | Role | Description |
|---|---|---|---|
| POST | `/api/vote` | VOTER | Cast a vote (adds a new block) |
| GET | `/api/elections/{id}/results` | ANY | Results counted from the chain |
| GET | `/api/chain` | ADMIN | View the full blockchain |
| GET | `/api/chain/validate` | ANY | Check that the chain hasn't been tampered with |

## 📬 Example Requests

**Login**: `POST /api/auth/login`
```json
{ "email": "voter1@example.com", "password": "Secret@123" }
```
```json
{ "token": "eyJhbGciOiJIUzI1NiJ9...", "role": "VOTER" }
```

**Vote**: `POST /api/vote` (header `Authorization: Bearer <token>`)
```json
{ "electionId": 1, "candidateId": 2 }
```
```json
{
  "message": "Vote recorded",
  "blockIndex": 5,
  "blockHash": "3f9a1c7e...b42d"
}
```

**Voting twice**
```json
{ "status": 409, "message": "You have already voted in this election" }
```

**Validate the chain**: `GET /api/chain/validate`
```json
{ "valid": true, "blocks": 6 }
```
After tampering:
```json
{ "valid": false, "brokenAt": 3, "reason": "Hash mismatch" }
```

## ⚙️ Setup and Run

### Prerequisites
- JDK 17 or newer
- Maven (or the included `mvnw` wrapper)
- MySQL (optional; H2 works without installing anything)

### 1. Clone
```bash
git clone https://github.com/Vetri-45/blockchain-voting-system.git
cd blockchain-voting-system
```

### 2. Configure
`src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/votingdb
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update

jwt.secret=${JWT_SECRET}
jwt.expiration-ms=3600000
hmac.secret=${HMAC_SECRET}
```

Set the secrets as environment variables. **Never** commit them to GitHub:
```bash
# Windows PowerShell
$env:DB_PASSWORD="your_db_password"
$env:JWT_SECRET="a-long-random-string-at-least-32-characters"
$env:HMAC_SECRET="another-long-random-string-at-least-32-chars"
```

### 3. Run
```bash
# Windows
mvnw.cmd spring-boot:run

# Linux / Mac
./mvnw spring-boot:run
```

## 🧪 Try the Tamper Detection

1. Cast a few votes.
2. Call `GET /api/chain/validate`. It returns `"valid": true`.
3. Open the database and change the `candidate_id` of any block.
4. Call `GET /api/chain/validate` again. It returns `"valid": false` and points to the changed block.

## ⚠️ Limitations

- This is a **single-server (centralized) blockchain** for learning. It shows hash-linking and tamper detection, but there's no peer-to-peer network or consensus between many nodes.
- Anyone who gets the HMAC secret key could re-sign forged blocks, so the key must be kept safe.
- Not intended for real government or public elections.

## 🔮 Future Improvements

- Multiple nodes with a consensus mechanism
- Smart contracts on Ethereum (Solidity) for voting
- OTP or email verification during registration
- Frontend with React
- Docker deployment
- Swagger / OpenAPI documentation

## 📄 License

This project is open source under the [MIT License](LICENSE).
