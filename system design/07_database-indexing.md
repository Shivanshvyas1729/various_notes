# System Design: Database Indexing

Ye notes "Database Indexing" lecture (System Design Episode 7) se banaye gaye hain. Language wahi rakhi hai jo lecture mein thi: Hindi mein, technical terms English mein.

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
- [Index Update Ka Problem](#index-update-ka-problem)
- [LSM Tree aur Cassandra](#lsm-tree-aur-cassandra)
- [Index Kab Banana Chahiye](#index-kab-banana-chahiye)
- [Interview Mein Kya Bolna Hai](#interview-mein-kya-bolna-hai)
- [Recap](#recap)

---

## Problem: Bade Database Mein Search

Pichle lecture mein dekha tha ki database mein data kaise store hota hai. Ab ek aur problem aati hai: data bahut bada ho jaaye toh usme search kaise karein?

Instagram ka example lo. Login karte waqt email aur password match karna hota hai. Chhote database mein (jaise 1000 users) ye aasaan hai. Table mein ek-ek row dekhte jao aur match karo.

Lekin Instagram ke paas 100 crore users hain. Har login pe agar poori table scan karni padi, toh system ruk jaayega.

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

Index ke do faayde hain: fast read (search). Aur iska nuksaan: write slow ho jaata hai, aur extra storage lagti hai.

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

Linear search matlab ek-ek karke check karna. 10 books hain toh 10 check. 10 crore hain toh 10 crore check. Ye bahut slow hai.

Sorted list mein Binary Search use hota hai. Beech mein check karo, agar target uske upar hai toh upar wala half, neeche hai toh neeche wala half. Har step mein aadha search space kat jaata hai.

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

Index ko kai angles se categorize kiya jaata hai. Teen basic types samajhne chahiye.

Index ke liye ek column chunte hain. Kaun sa column? Jiske basis pe query aayegi. Iske alawa index types ye hain:

- Primary Index: Primary key pe banta hai.
- Secondary Index: Non-primary column pe banta hai.
- Composite Index: Ek se zyada columns pe banta hai.

```mermaid
flowchart TD
    I["Index"] --> P["Primary Index<br/>(primary key pe)"]
    I --> S["Secondary Index<br/>(kisi aur column pe)"]
    I --> C["Composite Index<br/>(multiple columns pe)"]
```

---

## Primary Index aur Clustered vs Non-Clustered

Primary key ek column hota hai jo har row ke liye unique hai. Jaise college mein roll number. Do students ka naam same ho sakta hai, lekin roll number alag hona chahiye.

Primary index primary key pe banta hai. Ab ye ek aur sawaal uthta hai: actual database mein data bhi primary key ke hisaab se sorted hai ya nahi?

Clustered index: Jab actual data bhi primary key ke order mein physically store hai. Jaise roll numbers CS01, CS02, CS03 order mein hain, aur actual records bhi waise hi hain.

Non-clustered index: Jab actual data kisi aur order mein hai, aur index sirf ek alag sorted list hai. Instagram mein email ke basis pe index banaya, lekin actual table ka order email ke hisaab se nahi hai.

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

Naam ki list sorted order mein: Aman, Ayan, Vineeta, Krish, Dog. Har naam ke saath roll number (ya row ka pointer) likha hai.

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

1. Kumar, Aman
2. Kumari, Riya
3. Sharma, Aman
4. Sharma, Riya

Ab "last name = Sharma" dhoondna easy hai. Aur "last name = Sharma, first name = Aman" ye bhi direct mil jaata hai.

Ye bhi dhyan rakho ki composite index mein order matter karta hai. Last name first rakha toh last name se search fast hoga, first name se nahi.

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

```mermaid
flowchart TD
    R["Root: Floor kaunsa?<br/>Fiction: F1, Non-fiction: F2, Education: F3"] --> F3["Floor 3<br/>CBSE: Section 1, ICSE: Section 2"]
    F3 --> S2["Section 2<br/>Physics: Shelf 1, Maths: Shelf 2"]
    S2 --> SH1["Shelf 1<br/>Class 9 Physics ICSE"]
```

Faayda: Har level pe bahut saari books eliminate ho jaati hain. 40 lakh books mein se ek floor 10 lakh pe aata hai, phir section 5 lakh, phir shelf 1 lakh. 4-5 steps mein kuch bhi mil jaata hai, chahe database kitna bhi bada ho.

Naya record add karna sorted list ke mukable bahut aasaan hai. Naya book aaya, toh bas uske sahi shelf pe daal do. Baaki structure same rehta hai.

B-Tree ka read fast hai, aur write bhi zyada expensive nahi hai.

---

## Index Update Ka Problem

Har naya record add ya update karne pe index bhi update karna padta hai. Isliye index se writes slow ho jaate hain.

Index jitne zyada hain, write utna slow hoga. Har index ko ek extra jagah (storage) bhi chahiye.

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

1. Naya data pehle ek rough copy (memory mein) mein likha jaata hai. Index ko abhi chhoda nahi jaata.
2. Jab rough copy bhar jaati hai, toh use ek temporary sorted index mein convert kar diya jaata hai.
3. Kabhi-kabhi (jab load kam ho), sab temporary indexes ko main index mein merge kar diya jaata hai. Ise compaction bolte hain.

Search karte waqt ye teeno jagah check karta hai: pehle rough copy, phir temporary index, phir main index.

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

Iska matlab hai ki read-heavy app ke liye B-Tree achha hai, aur write-heavy app ke liye LSM Tree.

---

## Index Kab Banana Chahiye

Ye sabse important sawaal hai. Har cheez pe index mat banao.

Pehle ye socho:

1. Kaunsi query sabse zyada aayegi? Instagram ko email aur username se login chahiye, toh wahan index. Instagram mein date of birth se koi search nahi karta, toh wahan index nahi.
2. Kya table bahut bada hai? Agar 100 rows hain, toh index ki zaroorat nahi. 100 rows mein search instant hai. Index tab banao jab 10 lakh ya 1 crore rows hon.
3. Application read-heavy hai ya write-heavy? Read-heavy hai toh index banao. Write-heavy hai toh LSM jaisa structure chuno jo har write pe index na chhede.

Ek aur example. IndiGo flight booking mein PNR aur last name se search hota hai. Toh unhi columns pe index hoga. First name pe index nahi hoga, kyunki koi wo use karke search nahi karta.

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
| Linear Search | Ek-ek check karna (slow) |
| Binary Search | Sorted list mein aadha-aadha kaat ke search (fast) |
| Primary Index | Primary key pe index |
| Clustered Index | Actual data bhi usi order mein (ek hi table pe ek) |
| Non-Clustered Index | Index alag, actual data alag order mein |
| Secondary Index | Non-primary column pe index |
| Composite Index | Multiple columns pe index, order matter karta hai |
| B-Tree | Tree structure, read-heavy ke liye achha |
| LSM Tree | Rough copy aur merge, write-heavy ke liye achha |
| Index ka nuksaan | Writes slow, extra storage |

Ye notes ek foundation hain. Agle lectures mein sharding aur replication detail mein dekhenge.
