# System Design: SQL vs NoSQL

Ye notes "SQL vs NOSQL: What, When, Why" lecture (System Design Free Course) se banaye gaye hain. Language wahi rakhi hai jo lecture mein thi: Hindi mein, technical terms English mein.

---

## Table of Contents

- [Database Kyun Chahiye?](#database-kyun-chahiye)
- [SQL Databases](#sql-databases)
- [SQL ke Faayde aur Nuksan](#sql-ke-faayde-aur-nuksan)
- [NoSQL Databases](#nosql-databases)
- [NoSQL ke Chaar Types](#nosql-ke-chaar-types)
- [ACID vs BASE](#acid-vs-base)
- [SQL vs NoSQL: Ek Nazar Mein](#sql-vs-nosql-ek-nazar-mein)
- [Kaunsa Use Karna Hai](#kaunsa-use-karna-hai)
- [Interview Mein Kya Bolna Hai](#interview-mein-kya-bolna-hai)
- [Recap](#recap)

---

## Database Kyun Chahiye?

Har application ko data store karna padta hai: users, orders, payments, messages. Database wo jagah hai jahan ye data rehta hai.

Database ka kaam chaar cheezon mein simplify hota hai: create (store), read (find), update, aur delete. Inme se store aur update dono write operations hain, aur find read operation hai.

Ye bhi yaad rakho ki koi ek database perfect nahi hota. Har database ke apne faayde hain aur apne nuksan hain. Isiliye interview mein sirf naam lena kaafi nahi, kyun aur kab wo chuna, ye samjhana padta hai.

Duniya mein 20 se zyada popular databases hain. Inko do bade categories mein baanta jaata hai: SQL aur NoSQL.

```mermaid
flowchart TD
    DB["Databases"] --> SQL["SQL (Relational)<br/>Tables mein data"]
    DB --> NOSQL["NoSQL (Non-relational)<br/>Alag alag structure"]
    SQL --> PG["PostgreSQL, MySQL"]
    NOSQL --> KV["Key-Value: Redis"]
    NOSQL --> DOC["Document: MongoDB"]
    NOSQL --> WC["Wide Column: Cassandra"]
    NOSQL --> GR["Graph: Neo4j"]
```

---

## SQL Databases

SQL ka full form hai Structured Query Language. SQL databases data ko tables mein store karte hain, jisme rows aur columns hote hain.

Ek school ka example lo. Ek table mein roll number, name, aur marks hain. Har student ek row hai, har attribute ek column hai.

| Roll No | Subject 1 | Subject 2 |
|---|---|---|
| 10010 | 80 | 60 |
| 10020 | 60 | 20 |

Ye table mein store karna bilkul sahi hai, kyunki har student ka data same shape ka hai.

Ab Flipkart ka example lo. Ek table banaya jisme iPhone ke features hain: RAM, CPU, camera. Phir shirt aata hai: length, width. Biscuit mein protein aur fat hota hai. Har product ka alag structure hai. Agar sab ke liye ek hi table banaoge toh bahut saare columns khaali rahenge.

```mermaid
flowchart LR
    P1["iPhone<br/>RAM, CPU, Camera"] --> T["Ek hi table mein<br/>5000 columns"]
    P2["Shirt<br/>Length, Width"] --> T
    P3["Biscuit<br/>Protein, Fat"] --> T
    T --> W["Zyadatar cells khaali<br/>(bekaar design)"]
```

Isiliye pehla decision ye hona chahiye ki data tables mein fit hota hai ya nahi.

---

## SQL ke Faayde aur Nuksan

SQL ke do bade faayde hain.

### 1. Joins aur complex queries

Tables ke beech relation banaya ja sakta hai, aur join karke complex sawaal pooche ja sakte hain.

School ka example. Ek table sports ka hai (kaun sa student kis sport mein medal laaya). Ek table marks ka hai. Ek table family ka hai (father ki income).

Query: Wo student dhoondo jo football mein achha hai, jiske marks 85% se zyada hain, aur jiske father ki income 6 lakh se kam hai, usko scholarship do.

```mermaid
flowchart LR
    S["Sports table<br/>football medal wale: Raj, Mohan, Sita"] --> M["Marks table<br/>85% se zyada: Raj, Sita"]
    M --> F["Family table<br/>income < 6 lakh: Raj"]
    F --> R["Result: Raj ko scholarship"]
```

Ye sab ek query mein ho sakta hai, joins ki wajah se. Ye time le sakta hai, lekin possible hai.

### 2. ACID properties

SQL databases ACID properties dete hain. Ye transaction ko safe rakhti hain.

- Atomicity: Ya toh pura transaction hoga, ya bilkul nahi. Agar aapke account se ₹5000 kat gaye aur dost ke account mein credit nahi hua, toh poora transaction rollback hoga. Aadha nahi hoga.
- Consistency: Database ke rules hamesha follow hone chahiye. Agar bank ka rule hai ki balance negative nahi hona chahiye, toh ₹200 wale account se ₹500 bhejne ka transaction reject ho jaayega.
- Isolation: Do transactions ek doosre ko disturb nahi karte. Agar do log ek hi second mein ₹200 bhejne ki koshish karein aur balance sirf ₹200 ho, toh sirf ek hi transaction chalega. Isko race condition se bachna bolte hain.
- Durability: Jo data commit ho gaya, wo save rehta hai. Line cut ho jaaye ya bijli chali jaaye, data wapas aa jaata hai, kyunki wo disk pe likha gaya hai.

```mermaid
sequenceDiagram
    participant A as Aap
    participant DB as SQL Database
    participant F as Dost ka Account
    A->>DB: ₹5000 bhejo
    DB->>DB: Aapke account se -₹5000
    DB->>F: Dost ke account mein +₹5000
    alt Dono step successful
        DB-->>A: Transaction complete (commit)
    else Koi ek step fail
        DB->>DB: Pura rollback (atomicity)
        DB-->>A: Transaction fail
    end
```

### Nuksan

Ek hi machine pe sab tables hon toh SQL achha chalta hai. Lekin jab data split karna padta hai (multiple machines pe), toh joins mushkil ho jaate hain. Agar tables do alag machines pe chale gaye, toh query ko data dono machines se laana padega. Ye kaam possible hai, lekin hard hai.

Aur jab data structure har row mein alag ho, tab table design ganda lagta hai aur space waste hota hai.

---

## NoSQL Databases

NoSQL ka matlab "non-relational" hai, jisme tables zaroori nahi hain. Structure alag alag ho sakta hai: key-value, documents, wide columns, ya graphs.

NoSQL ka matlab ye nahi ki wo hamesha faster hai. Isme trade-off hota hai. Kuch cheezon ko chhod kar wo speed aur scale deta hai.

---

## NoSQL ke Chaar Types

### 1. Key-Value Store

Ek locker room ki tarah socho. Har locker ki ek key hoti hai (jaise locker number 7), aur uske andar kuch bhi rakh sakte ho: shirt, JSON file, ya image.

Amazon cart ka example: "Pratyush_cart" ek key hai. Uske andar iPhone, laptop, aur socks ho sakte hain. Ye sab ek hi value ke andar rehta hai.

Famous example: Redis.

```mermaid
flowchart LR
    K1["Key: Pratyush_cart"] --> V1["Value: iPhone, Laptop, Socks"]
    K2["Key: Pratyush_address"] --> V2["Value: Address 1, Address 2"]
    K3["Key: session_abc123"] --> V3["Value: user=Pratyush, logged_in"]
```

Faayda: Bahut fast, aur scale karna easy.

Kamzori: Complex query nahi chalti. Aap "kis locker mein red shirt hai?" nahi pooch sakte. Sirf key se search hota hai, jaise hash map mein.

Session storage ke liye ye bahut achha hai, jaise pichle lecture mein cookie aur session ke discussion mein dekha tha.

### 2. Document Database

Har item ka saara data ek hi document mein rehta hai, aur ye JSON jaisa hota hai.

School ke students ka example. Har student ka ek document: naam, roll number, maths marks, science marks (agar science nahi liya toh field nahi), height, weight. Har student ka structure alag ho sakta hai.

Flipkart ka example bhi yahan fit hota hai. iPhone ka document alag fields ke saath, shirt ka document alag fields ke saath.

Famous example: MongoDB.

```mermaid
flowchart TD
    D1["Document: Student Raj<br/>{ name, roll, maths, science }"]
    D2["Document: Student Sita<br/>{ name, roll, maths, height, weight }"]
    D3["Document: Product Shirt<br/>{ length, width, color }"]
    D1 --> C["Ek collection<br/>alag structure allowed"]
    D2 --> C
    D3 --> C
```

Faayda: Ek item ka saara data ek read mein mil jaata hai. Har document independent hai, toh schema flexible hai.

Kamzori: Documents ke beech relation (joins) complex hota hai. Data duplicate ho sakta hai.

Use case: User profile, product catalog, car showroom ka catalog.

### 3. Wide Column Database

Ek register ki tarah. Ek page mein ek relation ka saara data likha jaata hai, aur naya data usi page mein add hota jaata hai.

WhatsApp chat ka example. Ek page "Rahul aur Priya ka chat" hai. Uske baad jo bhi messages aayein, wo usi page mein likhe jaate hain. Phir "Priya aur Aman ka chat" ka alag page, aur aise hi.

Famous example: Cassandra.

```mermaid
flowchart TD
    W["Wide Column Store"] --> P1["Row: Rahul_Priya<br/>msg1, msg2, msg3, ..."]
    W --> P2["Row: Priya_Aman<br/>msg1, msg2, ..."]
    W --> P3["Row: Mohit_Suri<br/>msg1, msg2, ..."]
```

Kab use karte hain: Jab ek application mein bahut zyada writes hote hain. WhatsApp messages, Uber ke delivery updates, logs, sensor data. Har second naya data aata hai aur wo turant likhna hota hai.

Cassandra write-heavy kaam ke liye bahut achha hai, aur isska mechanism indexing wale lecture mein detail mein dekhenge.

### 4. Graph Database

Nodes (log ya entities) aur edges (unke beech ke relations) se data store hota hai.

LinkedIn ka example: Pratyush, Divya, aur Aman. Pratyush ka Divya se connection hai, Divya ka Aman se. Toh Divya Pratyush ki first connection hai, aur Aman second connection. Ye graph se nikalta hai.

Famous example: Neo4j.

```mermaid
flowchart LR
    P["Pratyush"] ---|first connection| D["Divya"]
    D ---|first connection| A["Aman"]
    A -.->|second connection| P
    P ---|works at| AK["Akamai"]
    A ---|works at| AK
```

Use case: Friends of friends (People You May Know), recommendation engine (Netflix jaise), social graph.

Kamzori: Bahut bade graph ko distribute karna mushkil ho sakta hai, kyunki relations har jagah phaile hote hain.

---

## ACID vs BASE

SQL ACID deta hai. NoSQL aksar BASE deta hai, jo trade-off ke saath aata hai.

- Basically Available: Agar kuch part down ho jaaye, system chalta rehta hai. Jaise gaadi ka ek tyre puncture ho jaaye, toh bhi gaadi chalti hai.
- Soft State: Data ki copies kuch time ke liye out of sync ho sakti hain. Jaise tumhe Instagram pe 100 likes dikh rahe hain aur mere phone pe 102.
- Eventually Consistent: Thodi der baad sab copies same ho jaati hain. Ek ghante mein ya do ghante mein.

```mermaid
sequenceDiagram
    participant U1 as User 1 (copy A)
    participant U2 as User 2 (copy B)
    participant DB as Database
    Note over U1,U2: Shuru mein dono ko 100 likes dikh rahe hain
    DB->>U1: Naya like, ab 102
    U2->>DB: Likes kitne hain?
    DB-->>U2: Abhi 100 (stale)
    Note over DB: Thodi der baad sync
    DB-->>U2: Ab 102 (eventually consistent)
```

Ye UPI ya bank transaction ke liye chalega nahi. Wahan ACID chahiye. Lekin Instagram likes ke liye thodi der ka delay chal jaata hai.

---

## SQL vs NoSQL: Ek Nazar Mein

| Point | SQL | NoSQL |
|---|---|---|
| Structure | Tables (rows aur columns) | Key-value, document, wide column, graph |
| Schema | Fixed | Flexible |
| Complex queries (joins) | Achha | Mushkil ya possible nahi |
| Transaction guarantee | ACID | Aksar BASE |
| Scaling | Mushkil (data split karna hard) | Easy (data split karna simple) |
| Speed | Achha, lekin scale pe slow | Fast, kyunki trade-offs hain |
| Examples | PostgreSQL, MySQL | Redis, MongoDB, Cassandra, Neo4j |

Ek galat-fehmi clear karo: NoSQL automatically fast nahi hai. Wo kuch cheezon ko trade karke fast aur scalable banta hai. Complex queries aur strict consistency ko chhodta hai.

---

## Kaunsa Use Karna Hai

Pehle ye socho ki tumhara application kis tarah ka data handle karega aur kaunsi queries chahiye. Phir decide karo.

Ye sawaal khud se pooch sakte ho:

1. Mujhe ACID chahiye ya BASE chalega? Payment ke liye ACID zaroori hai. Likes ke liye BASE chalta hai.
2. Mujhe complex queries (joins) chahiye ya simple key-based lookup?
3. Data ka structure fixed hai ya har row alag hai?
4. Application read-heavy hai ya write-heavy?
5. Scaling vertical se chalegi ya horizontal?

Ek hi app mein alag alag databases ho sakte hain. Zomato ka example lo:

- Orders aur payments: SQL (kyunki risk nahi le sakte)
- User sessions: Key-value (Redis) jaise cookie ke session ID ka lookup
- Restaurant menu: Document DB (har restaurant ka menu alag structure)
- Delivery location updates: Wide column (bahut zyada fast writes)
- Customer recommendation: Graph DB

```mermaid
flowchart TD
    Z["Zomato"] --> O["Orders & Payments"] --> SQL[("SQL<br/>PostgreSQL")]
    Z --> S["User Sessions"] --> KV[("Key-Value<br/>Redis")]
    Z --> M["Restaurant Menu"] --> DOC[("Document<br/>MongoDB")]
    Z --> L["Delivery Location Updates"] --> WC[("Wide Column<br/>Cassandra")]
    Z --> R["Recommendations"] --> GR[("Graph<br/>Neo4j")]
```

---

## Interview Mein Kya Bolna Hai

Interview mein ye bolna ki "mai Redis use karunga" kaafi nahi hai. Interviewer ye check karta hai ki tum samajhte ho ya nahi.

Achha jawab aisa dikhta hai: "Ye data relational hai aur payment ke liye ACID chahiye, isliye SQL. Session ke liye simple key lookup hai, toh Redis. Advantage ye hai, aur disadvantage ye bhi hai." Jab tum trade-offs ke saath bolte ho, interviewer samajh jaata hai ki tumhe concept aata hai.

Ek aur baat: interviewer correct answer nahi dhoondh raha. Wo ye dekhna chahta hai ki tum reason de sakte ho ya nahi.

---

## Recap

| Type | Example | Best For | Trade-off |
|---|---|---|---|
| SQL | PostgreSQL, MySQL | Payments, orders, joins | Scale karna mushkil |
| Key-Value | Redis | Cache, sessions | Complex query nahi |
| Document | MongoDB | Catalog, profile | Relations complex |
| Wide Column | Cassandra | Chat, logs, sensor data | Read thoda slow |
| Graph | Neo4j | Friends, recommendations | Bade graph ka distribution mushkil |

Ye notes foundation hain. Agle lectures mein indexing aur sharding detail mein dekhenge.
