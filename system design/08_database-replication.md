# System Design: Database Replication

Ye notes "Database Replication" lecture (System Design Episode 8) aur ek reference overview se banaye gaye hain. Language wahi rakhi hai jo lecture mein thi: Hindi mein, technical terms English mein.

---

## Table of Contents

- [Replication Kya Hai?](#replication-kya-hai)
- [Replication vs Sharding](#replication-vs-sharding)
- [Replication Kyun Karte Hain?](#replication-kyun-karte-hain)
- [Leader-Follower (Master-Slave)](#leader-follower-master-slave)
- [Synchronous vs Asynchronous](#synchronous-vs-asynchronous)
- [Semi-Synchronous](#semi-synchronous)
- [Replication Lag aur Stale Data](#replication-lag-aur-stale-data)
- [Back in Time Problem](#back-in-time-problem)
- [Multi-Leader Replication](#multi-leader-replication)
- [Leaderless aur Quorum (W + R > N)](#leaderless-aur-quorum-w--r--n)
- [Failover](#failover)
- [Trade-offs aur Caveats](#trade-offs-aur-caveats)
- [Kaunsa Topology Chunein?](#kaunsa-topology-chunein)
- [Interview Mein Kya Bolna Hai](#interview-mein-kya-bolna-hai)
- [Recap](#recap)

---

## Replication Kya Hai?

Replication ka matlab hai ek hi data ki copies alag-alag servers ya locations pe rakhna, taaki data safe rahe, app fast chale, aur ek machine band hone par bhi system chalta rahe.

Jab ek hi database machine tha, toh sab kuch wahin tha. Jab data bada hua aur horizontal scaling karna pada, toh data ko multiple machines pe copy karna padta hai. Isi ko replication bolte hain.

```mermaid
flowchart LR
    subgraph Before["Pehle: ek database"]
        DB1[("Database<br/>sara data")]
    end
    subgraph After["Ab: replication"]
        P[("Database A<br/>sara data")]
        Q[("Database B<br/>copy")]
        R[("Database C<br/>copy")]
        P -.-> Q
        P -.-> R
    end
    Before --> After
```

---

## Replication vs Sharding

Ye dono alag cheezein hain aur aksar confuse hoti hain.

| Point | Replication | Sharding |
|---|---|---|
| Kya karta hai | Same data ki copies banata hai | Data ko tukdon mein todta hai |
| Har machine pe | Poora data (ya ek hissa ki copy) | Alag-alag data |
| Main purpose | Availability, read scaling, backup | Write scaling aur bada data |
| Example | Attendance register ki photocopy har computer mein | A se P wale naam computer 1 mein, Q se Z computer 2 mein |

Dono aksar saath mein use hote hain. Ek shard ki bhi replicas hoti hain.

---

## Replication Kyun Karte Hain?

| Reason | Kya matlab hai | Example |
|---|---|---|
| High availability aur failover | Primary crash ho toh replica turant le le | Server band hua, user ko downtime nahi dikha |
| Disaster recovery | Doosre region ya data center mein copy | Power cut ya local disaster ke baad recovery |
| Read scaling | Reads replicas pe bhejo, primary ka load kam ho | Instagram pe 90% log reels dekhte hain, bahut reads |
| Low latency | Replica user ke paas ho toh response fast | India ka user Mumbai replica se padhe |
| Analytics | Heavy reports replica pe chalao | Live transactions slow nahi honge |
| Compliance | Regional ya filtered copies | Data country ke bahar na jaye |

```mermaid
flowchart TD
    W["Writes"] --> P[("Primary")]
    P -.-> R1[("Replica 1<br/>reads")]
    P -.-> R2[("Replica 2<br/>reads")]
    P -.-> R3[("Replica 3<br/>analytics")]
    U1["Users (reads)"] --> R1
    U2["Users (reads)"] --> R2
    AN["Analytics team"] --> R3
```

---

## Leader-Follower (Master-Slave)

Ye sabse common aur default approach hai. Purane documents mein ise master-slave bola jaata tha, lekin ab leader-follower bola jaata hai.

Rule simple hai:

1. Saare writes leader (primary) pe jaate hain.
2. Leader apne changes follower (replicas) ko bhejta hai.
3. Reads kisi bhi follower se ho sakte hain.

```mermaid
flowchart LR
    W["Write: naya account"] --> L[("Leader A")]
    L -->|change bhejo| F1[("Follower B")]
    L -->|change bhejo| F2[("Follower C")]
    L -->|change bhejo| F3[("Follower D")]
    R["Read: profile dekho"] --> F1
    R --> F2
```

Faayda: Simple hai, aur conflicts nahi hote, kyunki ek hi jagah pe write hota hai.

Nuksaan: Leader ek bottleneck ban sakta hai aur uska fail hona single point of failure hai (failover ke bina).

---

## Synchronous vs Asynchronous

Leader follower ko change kab bhejta hai, ye decide karta hai ki approach sync hai ya async.

### Synchronous

Leader tab tak client ko success nahi bolta jab tak sab followers confirm na kar dein.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: Reel upload karo
    L->>L: Apne log mein likho
    L->>F1: Change bhejo
    L->>F2: Change bhejo
    F1-->>L: Ack
    F2-->>L: Ack
    L-->>C: Success
```

Faayda: Data safe rehta hai. Agar leader gir jaaye, toh data follower ke paas pehle se hai.

Nuksaan: Slow hai. Ek slow ya dead follower poore write ko rok sakta hai.

### Asynchronous

Leader apne log mein likhte hi client ko success bol deta hai. Followers ko baad mein bhejta hai.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: Reel upload karo
    L->>L: Apne log mein likho
    L-->>C: Success (turant)
    L-)F1: Change baad mein bhejo
    L-)F2: Change baad mein bhejo
```

Faayda: Bahut fast. Koi follower slow ho toh bhi writes nahi rukte.

Nuksaan: Agar leader is beech mein crash ho jaaye, toh jo changes followers tak nahi pahunche woh kho sakte hain.

| Point | Synchronous | Asynchronous |
|---|---|---|
| Write speed | Slow | Fast |
| Data safety | High | Kam (changes kho sakte hain) |
| Stale reads | Nahi | Haan |
| Ek slow follower ka effect | Poore write ko rok sakta hai | Koi effect nahi |
| Best for | Bank, payments | Instagram likes, comments, posts |

---

## Semi-Synchronous

Ye dono ka beech ka rasta hai. Leader ek ya do followers ko sync mein bhejta hai aur unka confirm lekar success bolta hai. Baaki followers async mein update hote hain.

```mermaid
flowchart LR
    L[("Leader")] -->|sync, confirm lo| F1[("Follower 1")]
    L -->|async| F2[("Follower 2")]
    L -->|async| F3[("Follower 3")]
    F1 -.->|ack| L
```

Ye data safety bhi deta hai aur speed bhi. Ek follower slow ho toh doosra confirm karke kaam chal jaata hai. Kai systems (jaise MySQL ka semi-sync option) ise support karte hain, lekin har company ka default ye hi ho, ye zaroori nahi.

---

## Replication Lag aur Stale Data

Async mein followers thoda peeche hote hain. Ise replication lag bolte hain.

Example: Tumne apna profile picture update kiya. Ye write leader ko gaya. Tumne turant refresh kiya, aur request ek follower ke paas gayi jahan naya picture abhi nahi pahuncha tha. Tumhe purana picture dikha.

Solution: Read-your-writes consistency. Jis user ne abhi write kiya hai, uske reads kuch der (jaise 1 minute) tak leader se hi hon. Baaki users follower se padh sakte hain.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant F as Follower
    U->>L: Profile picture update
    L-->>U: Success
    U->>F: Refresh (follower pe gaya)
    F-->>U: Purana picture (lag)
    Note over U,L: Solution: is user ke reads 1 min tak leader se
    U->>L: Refresh (leader se)
    L-->>U: Naya picture
```

---

## Back in Time Problem

Maan lo tumne bio "Coder" se "Dancer" kiya. Write leader ko gaya, leader ne Follower B ko bhej diya, lekin Follower C ko abhi nahi.

Ab tum refresh karte ho aur C se padhte ho, toh bio "Coder" dikhta hai. Phir refresh karte ho aur B se padhte ho, toh "Dancer" dikhta hai. Yaani time peeche chala gaya.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant B as Follower B
    participant C as Follower C
    U->>L: Bio = Dancer
    L->>B: Bhej diya
    U->>C: Refresh
    C-->>U: Coder (purana)
    U->>B: Refresh
    B-->>U: Dancer (naya)
    Note over U,C: Time peeche jaata hua dikha
```

Solution: Ek user ke reads hamesha ek hi follower se karwao (sticky reads). Isse user ko ek consistent view milta hai.

Instagram ke liye ye kaafi hai. Bank ke liye aisa nahi chalta, wahan balance 1 lakh se 10000 dikhna panic karwa dega, isliye wahan sync ya leader reads chahiye.

---

## Multi-Leader Replication

Ek hi leader har jagah se writes handle nahi kar sakta, kyunki distance ki wajah se latency badh jaati hai. Isliye har region mein ek leader banaya jaata hai.

```mermaid
flowchart TD
    subgraph Asia["Asia Region"]
        LA[("Leader Asia")] --- FA[("Follower")]
    end
    subgraph US["US Region"]
        LU[("Leader US")] --- FU[("Follower")]
    end
    subgraph EU["Europe Region"]
        LE[("Leader EU")] --- FE[("Follower")]
    end
    LA <-->|changes sync karo| LU
    LU <-->|changes sync karo| LE
    LE <-->|changes sync karo| LA
```

User apne nearest leader pe write karta hai. Leaders aapas mein changes exchange karte hain.

Problem: Conflict. Ek hi bio ko do alag regions mein ek hi time pe change kiya, toh kaunsa sahi hai?

| Conflict resolution tarika | Kaise kaam karta hai | Problem |
|---|---|---|
| Last write wins (LWW) | Latest timestamp wala value rakho | Kuch changes silently kho sakte hain |
| User se poocho | Dono versions dikhao, user chune | UI aur logic complex |
| Merge | Dono ko combine karo | Har type ke data ke liye alag logic |

Ye bahut complex hai. Isliye bade global apps hi isse use karte hain. Interview mein agar ye design nahi karna, toh leader-follower bolna kaafi hai.

---

## Leaderless aur Quorum (W + R > N)

Is approach mein koi leader nahi hota. Client seedha kai nodes ko write aur read karta hai.

Terms:

| Term | Matlab |
|---|---|
| N | Total replicas (copies) |
| W | Kitne nodes ne write confirm kiye, tab write successful |
| R | Kitne nodes se read kiya, unmein se latest value lo |

Rule: W + R > N. Isse guarantee milti hai ki read mein kam se kam ek node latest value wala hoga.

Lecture ka example: N = 3, W = 2, R = 2. Yahan 2 + 2 = 4, jo 3 se bada hai.

```mermaid
flowchart TD
    C["Client"] -->|write| N1["Node A<br/>naya value"]
    C -->|write| N2["Node B<br/>naya value"]
    C -.->|write fail| N3["Node C<br/>purana value"]
    N1 -.->|W=2 confirm, write successful| OK["Write successful"]
    C2["Client read"] -->|read| N2
    C2 -->|read| N3
    N2 -.->|latest pakdo| RES["Naya value milega"]
```

Ek example: A, B, C ko pata tha ki exam 21 ko hai. Teacher ne bataya ki 23 ko hoga, lekin A ko pata nahi chala. Ab B aur C ke paas 23 hai, A ke paas 21 hai. Agar tum kisi bhi do se poochho, latest value (23) hi milegi, kyunki har do mein se kam se kam ek ke paas latest hai.

Agar 4 nodes hote aur W = 2, R = 2 hota, toh 2 + 2 = 4 > 4 nahi hai. Ek case mein dono nodes purane wale ho sakte hain. Isliye N odd rakhna aksar better hota hai, jaise 3 ya 5.

Ye sab Cassandra, DynamoDB jaise systems mein dekha jaata hai. Ye bhi complex hai, toh aam taur par interview mein sirf zaroorat padne par discuss karein.

---

## Failover

Failover ka matlab hai leader fail hone par ek follower ko naya leader banana.

Steps:

1. Leader ka heartbeat (health check) fail ho jaata hai.
2. Ek timeout ke baad, system leader ko dead maan leta hai.
3. Sabse up-to-date follower ko naya leader chuna jaata hai.
4. Clients ko naye leader ka address diya jaata hai.

```mermaid
flowchart TD
    L1[("Leader A<br/>DOWN")] -.->|heartbeat fail| M["Monitoring"]
    M -->|naya leader chuno| F[("Follower B<br/>sabse up-to-date")]
    F -->|ab leader| L2[("Leader B")]
    L2 --> C["Clients ko naya address"]
```

Problems:

| Problem | Kya ho sakta hai |
|---|---|
| Async mein data loss | Jo changes follower tak nahi pahunche, woh kho sakte hain |
| Split brain | Do nodes khud ko leader samajh lein |
| Timeout ka sahi value | Bahut chhota hua toh false failover, bahut bada hua toh downtime |

---

## Trade-offs aur Caveats

Replication se data safe nahi ho jaata, ye ek bahut important baat hai.

Replication backup ka replacement nahi hai. Agar koi table drop kar de ya data corrupt ho jaaye, toh wo change replicas mein bhi chala jaayega. Isliye alag se backup lena zaroori hai.

| Trade-off | Matlab |
|---|---|
| Extra storage | Har replica poora data store karta hai |
| Network cost | Changes bhejne ka bandwidth |
| Lag ya stale reads | Async mein purana data dikh sakta hai |
| Write conflicts | Multi-leader mein conflict resolution complex |
| Backup nahi hai | Galti bhi copy hoti hai |

---

## Kaunsa Topology Chunein?

Ye sawaal khud se pooch sakte ho:

1. Application read-heavy hai ya write-heavy?
2. Downtime kitna tolerate hota hai?
3. Data loss kitna acceptable hai?
4. Users kis region mein hain? Global hain toh multi-leader ka sochna.
5. Kya strict consistency chahiye (bank) ya thodi stale data chalegi (social media)?

| Use case | Recommended approach |
|---|---|
| Bank, payments | Synchronous ya semi-synchronous leader-follower |
| Instagram, YouTube views | Asynchronous leader-follower |
| Analytics, reporting | Read replica (async) |
| Global app with local writes | Multi-leader |
| Highly available key-value store | Leaderless with quorum |

```mermaid
flowchart TD
    Q1{"Strict consistency chahiye?"} -->|Haan, bank| SYNC["Sync / Semi-sync<br/>Leader-Follower"]
    Q1 -->|Nahi, social media| Q2{"Global writes?"}
    Q2 -->|Haan| MULTI["Multi-leader"]
    Q2 -->|Nahi| ASYNC["Async<br/>Leader-Follower"]
```

---

## Interview Mein Kya Bolna Hai

Achha jawab aisa hoga:

"Main default leader-follower use karunga, kyunki writes ek jagah jaate hain aur conflicts nahi hote. Reads ko replicas pe bhejunga taaki primary ka load kam ho. Consistency ke liye, bank jaise use case mein semi-synchronous rakhunga. Social media jaise use case mein async, aur thodi stale data accept karunga. Global writes ki zaroorat ho toh multi-leader, lekin conflict resolution ka kharcha samajh ke. Aur replication ko backup ka replacement nahi maanunga."

Ye jawab trade-offs ke saath hai, aur interviewer ko samajh aata hai ki tum concept samajhte ho.

---

## Recap

| Concept | Ek Line Mein |
|---|---|
| Replication | Same data ki copies alag machines pe |
| Leader-Follower | Writes leader pe, reads followers pe |
| Synchronous | Sab confirm karein tab success, safe lekin slow |
| Asynchronous | Turant success, fast lekin stale data aur loss ka risk |
| Semi-synchronous | Ek follower sync, baaki async |
| Replication lag | Followers ka thoda peeche hona |
| Back in time | Refresh pe alag-alag purana/naya data |
| Multi-leader | Har region mein leader, conflicts ka risk |
| Leaderless quorum | W + R > N se latest value guarantee |
| Failover | Leader fail hone par naya leader chunna |
| Backup | Replication backup ka replacement nahi hai |

Agle lecture mein sharding detail mein dekhenge.
