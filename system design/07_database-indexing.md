# System Design: Database Indexing

Ye notes "Database Indexing" lecture (System Design Episode 7) se banaye gaye hain. Language wahi rakhi hai jo lecture mein thi: Hindi mein, technical terms English mein.

**Indexing ki definition:** Index ek extra data structure hai jo ek ya zyada columns ki values ko sorted order mein rakhta hai, aur har value ko actual row ke location (pointer) se jodta hai. Iska kaam database mein search ko fast karna hai, bina poori table scan kiye. Kimat ye hai ki write slow hota hai aur extra storage lagti hai.

---

## Table of Contents

- [Problem: Bade Database Mein Search](#problem-bade-database-mein-search)
- [Index Kya Hai?](#index-kya-hai)
- [Library Ka Example](#library-ka-example)
- [Linear Search vs Binary Search](#linear-search-vs-binary-search)
- [Index Ke Types](#index-ke-types)
- [Primary Index aur Clustered vs Non-Clustered](#primary-index-aur-clustered-vs-non-clustered)
- [Secondary Index](#secondary-index)
- [Composite Index](#composite-index)
- [Index Kaise Store Hota Hai: B-Tree](#index-kaise-store-hota-hai-b-tree)
- [B-Tree Nodes Kaise Dikhte Hain](#b-tree-nodes-kaise-dikhte-hain)
- [B-Tree Example: Step by Step](#b-tree-example-step-by-step)
- [Index Update Ka Problem](#index-update-ka-problem)
- [LSM Tree aur Cassandra](#lsm-tree-aur-cassandra)
- [B-Tree vs LSM Tree](#b-tree-vs-lsm-tree)
- [Index Kab Banana Chahiye](#index-kab-banana-chahiye)
- [Interview Mein Kya Bolna Hai](#interview-mein-kya-bolna-hai)
- [Recap](#recap)

---

## Problem: Bade Database Mein Search

Pichle lecture mein dekha tha ki database mein data kaise store hota hai. Ab ek aur problem aati hai: data bahut bada ho jaaye toh usme search kaise karein?

Instagram ka example lo. Login karte waqt email aur password match karna hota hai. Chhote database mein (jaise 1000 users) ye aasaan hai. Table mein ek-ek row dekhte jao aur match karo.

Lekin Instagram ke paas 100 crore users hain. Har login pe agar poori table scan karni padi, toh system ruk jaayega.

| Users | Linear search mein max checks | Kya chalega? |
|---|---|---|
| 1,000 | 1,000 | Haan, chal jaata hai |
| 10 lakh | 10 lakh | Dheere chalega |
| 100 crore | 100 crore | Nahi chalega |

```mermaid
flowchart LR
    Q["Login request<br/>email = pratyush@gmail.com"] --> T["Table<br/>100 crore rows"]
    T --> S["Ek-ek row check karo<br/>(linear search)"]
    S --> R["Bahut slow"]
```

Isi problem ka solution index hai.

---

## Index Kya Hai?

Index ek extra structure hai jo ek column ke values ko sorted order mein rakhta hai, aur har value ko actual row se jodta hai.

Matlab index ke saath search ka kaam bahut chhota ho jaata hai. Pehle index mein dhoondo, phir seedha us row pe jao.

| Index ka faayda | Index ka nuksaan |
|---|---|
| Read (search) fast hota hai | Write slow ho jaata hai |
| Query ka kaam kam hota hai | Extra storage lagti hai |
| Sorting ka kaam asaan hota hai | Har index ko maintain karna padta hai |

Ye bhi yaad rakho ki har cheez pe index nahi banana chahiye. Kab banana hai, kis column pe banana hai, aur kahan banana hai, ye decide karna zaroori hai.

---

## Library Ka Example

Socho ek library mein 10 subjects ki books hain. Agar koi poochhe "Maths ki book kahan hai?", toh tum ek-ek shelf dekhoge. Bahut time lagega.

Ab tum ek chhoti list banate ho jisme subjects alphabetical order mein hain, aur har subject ke saamne shelf number likha hai.

| Subject | Shelf |
|---|---|
| Chemistry | 3 |
| Geography | 2 |
| History | 4 |
| Maths | 5 |
| Physics | 1 |

Ye list (ya index) ban gayi. Ab Maths dhoondna hai toh list mein dekho, Maths mil gaya, shelf 5. Seedha wahan jao.

```mermaid
flowchart LR
    Q["Query: Maths ki book kahan?"] --> IDX["Index (sorted list)<br/>Chemistry, Geography, History, Maths, Physics"]
    IDX -->|Maths = Shelf 5| SH["Shelf 5 pe jao"]
```

Ye list sorted hai subject name ke hisaab se, shelf number ke hisaab se nahi. Kyunki tumne socha ki log subject ke naam se poochhenge. Index hamesha wahi column pe banta hai jo query mein aata hai.

---

## Linear Search vs Binary Search

Linear search matlab ek-ek karke check karna. 10 books hain toh 10 check. 10 crore hain toh 10 crore check.

Sorted list mein Binary Search use hota hai. Beech mein check karo, agar target uske upar hai toh upar wala half, neeche hai toh neeche wala half. Har step mein aadha search space kat jaata hai.

| Point | Linear Search | Binary Search |
|---|---|---|
| Data sorted hona chahiye? | Nahi | Haan |
| Time complexity | O(n) | O(log n) |
| 10 items mein max checks | 10 | 4 |
| 10 crore items mein max checks | 10 crore | Lagbhag 27 |
| Index ke saath use hota hai? | Nahi | Haan |

Maths dhoondna hai. Beech mein History aaya. Maths History ke baad aata hai, toh neeche dekho. Physics mila. Maths Physics se pehle hai, toh upar dekho. Maths mil gaya. Teen-chaar steps mein.

```mermaid
flowchart TD
    S["Sorted list:<br/>Chemistry, Geography, History, Maths, Physics"] --> M["Beech dekho: History"]
    M -->|Maths > History| N["Neeche wala half"]
    N --> P["Beech: Physics"]
    P -->|Maths < Physics| U["Upar wala half"]
    U --> F["Maths mila"]
```

Isliye sorted index ke saath search fast hota hai.

---

## Index Ke Types

Index ke liye ek column chunte hain, jiske basis pe query aayegi. Index ke types ko teen angles se samajh sakte hain.

| Index Type | Kis column pe banta hai | Kitne ho sakte hain | Example |
|---|---|---|---|
| Primary Index | Primary key pe | Ek table mein ek | Roll number |
| Secondary Index | Non-primary column pe | Kai bhi | Naam, email |
| Composite Index | Do ya zyada columns pe | Kai bhi | Last name + First name |

```mermaid
flowchart TD
    I["Index"] --> P["Primary Index<br/>(primary key pe)"]
    I --> S["Secondary Index<br/>(kisi aur column pe)"]
    I --> C["Composite Index<br/>(multiple columns pe)"]
```

---

## Primary Index aur Clustered vs Non-Clustered

Primary key ek column hota hai jo har row ke liye unique hai. Jaise college mein roll number. Do students ka naam same ho sakta hai, lekin roll number alag hona chahiye.

Primary index primary key pe banta hai. Ab ek aur sawaal uthta hai: actual database mein data bhi primary key ke hisaab se sorted hai ya nahi?

| Point | Clustered Index | Non-Clustered Index |
|---|---|---|
| Actual data ka order | Index ke order mein | Index se alag order mein |
| Ek table pe kitne | Sirf ek | Kai bhi |
| Example | CS01, CS02, CS03 order mein records | Email ka index, records random order mein |
| Read speed | Range queries ke liye fast | Ek row ke liye fast, lekin extra jump lagta hai |

```mermaid
flowchart LR
    subgraph Clustered["Clustered Index"]
        CI["Index: CS01, CS02, CS03"] --> CD["Actual data bhi:<br/>CS01, CS02, CS03 order mein"]
    end
    subgraph NonClustered["Non-Clustered Index"]
        NI["Index: email sorted"] --> ND["Actual data:<br/>random order mein"]
    end
```

Clustered index ek table pe sirf ek hi ho sakta hai, kyunki data ek hi order mein physically store ho sakta hai. Ye interview ka common sawaal hai.

---

## Secondary Index

Maan lo primary key roll number hai. Lekin tumhe naam se search karna hai. Toh naam pe ek alag index banate ho.

| Naam (sorted) | Row pointer |
|---|---|
| Aman | Row 2 |
| Ayan | Row 5 |
| Krish | Row 1 |
| Vineeta | Row 4 |

Naam unique nahi hote, toh do Aman ho sakte hain. Isliye secondary index aam taur pe unique nahi hota.

```mermaid
flowchart LR
    SI["Secondary Index (naam)"] --> A["Aman -> row pointer"]
    SI --> B["Ayan -> row pointer"]
    SI --> C["Krish -> row pointer"]
    A --> D["Actual table row"]
```

---

## Composite Index

Ek se zyada columns pe index banana. Jaise pehle last name se sort karo, phir first name se.

Example students: Riya Sharma, Aman Sharma, Riya Kumari, Aman Kumar.

Composite index (last name, first name):

| Order | Last Name | First Name |
|---|---|---|
| 1 | Kumar | Aman |
| 2 | Kumari | Riya |
| 3 | Sharma | Aman |
| 4 | Sharma | Riya |

Ab "last name = Sharma" dhoondna easy hai. Aur "last name = Sharma, first name = Aman" ye bhi direct mil jaata hai.

Ye bhi dhyan rakho ki composite index mein order matter karta hai. Last name first rakha toh last name se search fast hoga, first name se nahi.

| Query | Composite (last, first) se fast? |
|---|---|
| Last name = Sharma | Haan |
| Last name = Sharma, First name = Aman | Haan |
| First name = Aman (alone) | Nahi, pura index scan hoga |

```mermaid
flowchart TD
    CI["Composite Index<br/>(last name, first name)"] --> K["Kumar, Aman"]
    CI --> KR["Kumari, Riya"]
    CI --> SA["Sharma, Aman"]
    CI --> SR["Sharma, Riya"]
```

Indigo ka example bhi yahi hai. Flight search mein PNR aur last name se search hota hai, toh unhi pe index banta hai, first name pe nahi.

---

## Index Kaise Store Hota Hai: B-Tree

Sorted list ka ek problem hai. Naya record aaye toh usko sahi jagah pe daalne ke liye baaki sabko shift karna padta hai. Ye bahut mehnga hai.

Isliye databases (PostgreSQL, MySQL) B-Tree (ya B+ Tree) use karte hain. B-Tree ek tree structure hai, jisme har node mein multiple keys hoti hain.

Library example mein: pehle level pe batao ki Fiction kaunse floor pe hai, Non-fiction kahan hai, Comics kahan hai. Floor 3 pe jaane ke baad, sections mein batao ki CBSE kahan hai, ICSE kahan hai. Phir shelf pe jaao, phir rack pe.

| Level | Kya batata hai | Example |
|---|---|---|
| Root | Kaunsa floor? | Education floor 3 pe |
| Level 2 | Kaunsa section? | ICSE section 2 pe |
| Level 3 | Kaunsa shelf? | Physics shelf 1 pe |
| Leaf | Actual book / row pointer | Class 9 Physics ICSE |

```mermaid
flowchart TD
    R["Root: Floor kaunsa?<br/>Fiction: F1, Non-fiction: F2, Education: F3"] --> F3["Floor 3<br/>CBSE: Section 1, ICSE: Section 2"]
    F3 --> S2["Section 2<br/>Physics: Shelf 1, Maths: Shelf 2"]
    S2 --> SH1["Shelf 1<br/>Class 9 Physics ICSE"]
```

Faayda: Har level pe bahut saari books eliminate ho jaati hain. 40 lakh books mein se ek floor 10 lakh pe aata hai, phir section 5 lakh, phir shelf 1 lakh. 4-5 steps mein kuch bhi mil jaata hai, chahe database kitna bhi bada ho.

Naya record add karna sorted list ke mukable bahut aasaan hai. Naya book aaya, toh bas uske sahi shelf pe daal do. Baaki structure same rehta hai.

---

## B-Tree Nodes Kaise Dikhte Hain

Pichle section mein B-Tree ko library ke floors se samjhaya tha. Ab asli B-Tree ke andar ke nodes dekhte hain. Har node ek box ki tarah hai jisme kuch keys hoti hain aur har key ke saath ya toh row ka pointer hota hai (leaf node mein) ya child node ka pointer hota hai (internal node mein).

Example ke liye keys simple numbers hain (jaise roll number). Har node mein maximum 2 keys rakhte hain, taaki samajhna aasaan ho.

| Node type | Kya hota hai | Example |
|---|---|---|
| Root node | Sabse upar wala node, search yahin se shuru hota hai | Keys: 30, 60 |
| Internal node | Beech ka node, sirf child ka rasta batata hai | Keys ke beech ke ranges |
| Leaf node | Sabse neeche, yahan actual row pointer hota hai | Key 10 -> Row A |

Ek tree aisa dikhega:

```mermaid
flowchart TD
    R["Root Node<br/>keys: 30 | 60"]
    R -->|"key 30 se chhota"| N1["Leaf Node<br/>10 -> Row A<br/>20 -> Row B"]
    R -->|"key 30 se 60 ke beech"| N2["Leaf Node<br/>40 -> Row C<br/>50 -> Row D"]
    R -->|"key 60 ya usse bada"| N3["Leaf Node<br/>70 -> Row E<br/>80 -> Row F<br/>90 -> Row G"]
```

Search walkthrough: key 50 dhoondni hai.

| Step | Node | Kya dekha | Result |
|---|---|---|---|
| 1 | Root (30, 60) | 50, 30 se bada aur 60 se chhota hai | Middle child pe jao |
| 2 | Leaf (40, 50) | 50 mil gaya | Row D pe jao |

Sirf 2 node visit karne pe kaam ho gaya. Poora tree scan nahi karna pada.

```mermaid
flowchart TD
    R["Root Node<br/>keys: 30 | 60<br/>(Step 1: 50 yahan se middle child mein)"] --> N2["Leaf Node<br/>40 -> Row C<br/>50 -> Row D<br/>(Step 2: 50 mila)"]
    N2 --> D["Row D"]
```

### Node Overflow aur Split

Jab node bhar jaata hai aur naya key aata hai, toh node split hota hai. Maan lo ek leaf node mein maximum 3 keys hain aur wo already [10, 20, 30] se bhara hai. Ab key 25 insert karni hai.

| Step | Node ka state | Kya hua |
|---|---|---|
| Before | [10, 20, 30] | Node full hai |
| Insert 25 | [10, 20, 25, 30] | Overflow, 4 keys ho gayi |
| Split | Beech ki key 20 upar parent mein jaati hai | Node do hisso mein toot jaata hai |
| After | Left: [10], Right: [25, 30], Parent mein 20 | Tree balanced rehta hai |

```mermaid
flowchart TD
    subgraph Before
        B1["[10, 20, 30]<br/>full node"]
    end
    subgraph After
        P["Parent: 20"] --> L["Left: 10"]
        P --> RR["Right: 25 | 30"]
    end
    Before -->|"25 insert, split"| After
```

Isi tarah B-Tree apna balance banaye rakhta hai, aur har search ka time lagbhag same rehta hai, chahe data kitna bhi badhe.

## B-Tree Example: Step by Step

Ek concrete example se B-Tree samajhte hain. Is example mein har node maximum 2 keys rakh sakta hai. Keys ko ek-ek karke insert karenge: **10, 20, 5, 6, 12, 30, 7, 17**.

Rule: jab node mein 3 keys ho jaayein, toh beech ki key upar parent mein jaati hai aur node do hisso mein toot jaata hai.

| Insert | Kya hua | Tree ka state |
|---|---|---|
| 10 | Pehla key, root bana | [10] |
| 20 | Same node mein add | [10, 20] |
| 5 | [5, 10, 20] overflow, 10 upar gaya | Root [10], children [5] aur [20] |
| 6 | Left leaf mein add | [5, 6] |
| 12 | Right leaf mein add | [12, 20] |
| 30 | [12, 20, 30] overflow, 20 upar gaya | Root [10, 20], children [5, 6], [12], [30] |
| 7 | [5, 6, 7] overflow, 6 upar gaya, root bhi overflow hua, 10 naya root bana | Root [10], left [6] (children 5, 7), right [20] (children 12, 30) |
| 17 | 17, 10 se bada aur 20 se chhota hai, toh [12] mein add | Final tree |

Final tree:

```mermaid
flowchart TD
    R["Root: 10"] --> L["Node: 6"]
    R --> RT["Node: 20"]
    L --> L1["Leaf: 5"]
    L --> L2["Leaf: 7"]
    RT --> R1["Leaf: 12, 17"]
    RT --> R2["Leaf: 30"]
```

Search example: key 17 dhoondni hai.

| Step | Node | Comparison | Next |
|---|---|---|---|
| 1 | Root [10] | 17 > 10 | Right child |
| 2 | Node [20] | 17 < 20 | Left child |
| 3 | Leaf [12, 17] | 17 mil gaya | Row pointer se row lo |

Sirf 3 nodes visit hue, aur total 8 keys mein se dhoondna pada. Data 8 ki jagah 8 crore bhi ho toh tree ki height kuch hi levels badhti hai.

Ye tree balanced rehta hai, kyunki saare leaves ek hi level par hain. Isi wajah se search ka time har baar lagbhag same rehta hai.

## Index Update Ka Problem

Har naya record add ya update karne pe index bhi update karna padta hai. Isliye index se writes slow ho jaate hain.

Index jitne zyada hain, write utna slow hoga. Har index ko ek extra jagah (storage) bhi chahiye.

| Operation | Bina index ke | Index ke saath |
|---|---|---|
| Insert | Table mein ek likhna | Table + har index update |
| Select (search) | Poori table scan | Index se seedha row |
| Storage | Sirf table | Table + har index ka space |

```mermaid
flowchart LR
    W["Naya record insert"] --> T["Table mein likho"]
    W --> I1["Index 1 update"]
    W --> I2["Index 2 update"]
    W --> I3["Index 3 update"]
```

Isliye index sochke lagana chahiye, har column pe nahi.

---

## LSM Tree aur Cassandra

Cassandra ko write-heavy application ke liye use kiya jaata hai (jaise WhatsApp chat, logs, sensor data). Iska index structure alag hai: LSM Tree (Log Structured Merge Tree).

Cassandra ka approach ek rough copy jaisa hai:

1. Naya data pehle ek rough copy (memory mein) mein likha jaata hai. Main index ko abhi chhoda nahi jaata.
2. Jab rough copy bhar jaati hai, toh use ek temporary sorted index mein convert kar diya jaata hai.
3. Kabhi-kabhi (jab load kam ho), sab temporary indexes ko main index mein merge kar diya jaata hai. Ise compaction bolte hain.

Search karte waqt ye teeno jagah check karta hai: pehle rough copy, phir temporary index, phir main index.

| Step | Kahan likha / dekha | Kab hota hai |
|---|---|---|
| Write | Rough copy (memory) | Har naye write pe |
| Flush | Temporary index | Rough copy bhar jaane pe |
| Merge (compaction) | Main index | Load kam hone pe |
| Read | Rough copy, temporary, main (is order mein) | Har search pe |

```mermaid
flowchart TD
    N["Naya write"] --> RC["Rough copy (memory)<br/>Index ko nahi chhuata"]
    RC -->|bhar gayi| TI["Temporary index 1"]
    TI -->|load kam hone pe| MI[("Main index<br/>merged")]
    Q["Search"] --> RC
    Q --> TI
    Q --> MI
```

Trade-off: Writes bahut fast hain, kyunki index turant update nahi hota. Lekin reads thode slow hain, kyunki teeno jagah dekhna padta hai.

---

## B-Tree vs LSM Tree

Dono ka kaam ek hi hai (index rakhna), lekin approach alag hai. Ye comparison interview mein bahut kaam aata hai.

| Point | B-Tree | LSM Tree |
|---|---|---|
| Read speed | Bahut fast | Thoda slow (kai jagah dekhna padta hai) |
| Write speed | Achha, lekin index update hota hai | Bahut fast |
| Best for | Read-heavy app | Write-heavy app |
| Example DB | PostgreSQL, MySQL | Cassandra, RocksDB |
| Use case | Login, product search | WhatsApp chat, logs, sensor data |

**Read-heavy ke liye B-Tree use karo.**

**Write-heavy ke liye LSM Tree use karo.**

Write-heavy mein B-Tree slow hai kyunki har write mein random disk I/O hota hai, page split hota hai, aur poora page rewrite hota hai. LSM writes ko memory mein le jaata hai aur sequential disk writes karta hai, isliye fast hai.

Read-heavy mein B-Tree better hai kyunki ek hi tree path mein lookup ho jaata hai. LSM mein read kai SSTables mein dekhna padta hai, bloom filter aur cache se kam hota hai par phir bhi extra kaam hai.

Dono heavy ho toh ek hi structure perfect nahi hota. Isliye real systems mein cache, read replicas, ya writes aur reads ko alag stores mein split karte hain.

---

## Index Kab Banana Chahiye

Ye sabse important sawaal hai. Har cheez pe index mat banao.

Pehle ye socho:

1. Kaunsi query sabse zyada aayegi? Instagram ko email aur username se login chahiye, toh wahan index. Instagram mein date of birth se koi search nahi karta, toh wahan index nahi.
2. Kya table bahut bada hai? Agar 100 rows hain, toh index ki zaroorat nahi. 100 rows mein search instant hai. Index tab banao jab 10 lakh ya 1 crore rows hon.
3. Application read-heavy hai ya write-heavy? Read-heavy hai toh index banao. Write-heavy hai toh LSM jaisa structure chuno jo har write pe index na chhede.

| Situation | Index banana chahiye? | Kyun? |
|---|---|---|
| Email se login, 100 crore users | Haan | Query bahut aati hai, table bahut bada |
| Date of birth se search, kabhi-kabhi | Nahi | Query rare hai, index ka kharcha faltu |
| 100 rows ki table | Nahi | Search already instant hai |
| Write-heavy logs | Minimal ya LSM | Har write pe index update slow karega |
| IndiGo ka PNR + last name | Haan | Yahi columns se flight search hota hai |
| IndiGo ka first name | Nahi | Koi isse search nahi karta |

```mermaid
flowchart TD
    Q1{"Query kis column pe?"} -->|Email, username| I1["Index banao"]
    Q1 -->|Date of birth, rarely| I2["Index mat banao"]
    Q2{"Table kitna bada?"} -->|100 rows| I3["Index ki zaroorat nahi"]
    Q2 -->|1 crore rows| I4["Index banao"]
    Q3{"App read-heavy ya write-heavy?"} -->|Read-heavy| I5["B-Tree"]
    Q3 -->|Write-heavy| I6["LSM Tree"]
```

Interview mein ye sawaal poochna: "Mera app kis cheez se zyada search karega? Read zyada hai ya write?" Phir decide karna.

---

## Interview Mein Kya Bolna Hai

Interviewer poochega: "Index kya hai aur kab banate ho?" Achha jawab aisa hoga:

"Index ek sorted structure hai jo search ko fast karta hai, lekin write slow karta hai aur storage leta hai. Main usi column pe index banaunga jo query mein sabse zyada aata hai. Read-heavy application ke liye B-Tree, write-heavy ke liye LSM jaisa structure. Chhote table pe index ki zaroorat nahi."

Ye jawab trade-off ke saath hai, aur interviewer ko samajh aata hai ki concept clear hai.

---

## Recap

| Concept | Ek Line Mein |
|---|---|
| Index | Sorted structure jo search fast karta hai |
| Linear Search | Ek-ek check karna (O(n), slow) |
| Binary Search | Sorted list mein aadha-aadha kaat ke search (O(log n), fast) |
| Primary Index | Primary key pe index, table mein ek |
| Clustered Index | Actual data bhi usi order mein (ek hi table pe ek) |
| Non-Clustered Index | Index alag, actual data alag order mein |
| Secondary Index | Non-primary column pe index |
| Composite Index | Multiple columns pe index, order matter karta hai |
| B-Tree | Tree structure, read-heavy ke liye achha |
| LSM Tree | Rough copy aur merge, write-heavy ke liye achha |
| Index ka nuksaan | Writes slow, extra storage |

Ye notes ek foundation hain. Agle lectures mein sharding aur replication detail mein dekhenge.
