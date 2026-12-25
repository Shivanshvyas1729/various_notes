# System Design: Ek App Kaise Grow Karta Hai

Ye notes "The Story of an App Growing Up" lecture (System Design Episode 4) se banaye gaye hain. Example Instagram ka hai, lekin concepts kisi bhi app pe lagte hain: WhatsApp, Uber, Zomato, sab.

Notes ki language wahi rakhi hai jo lecture mein thi, yani Hindi mein aur technical terms English mein.

---

## Table of Contents

- [Big Picture](#big-picture)
- [Teen Zaroori Terms](#teen-zaroori-terms)
- [Stage 0: Laptop Wala Instagram](#stage-0-laptop-wala-instagram)
- [Stage 1: Responsibilities Alag Karo](#stage-1-responsibilities-alag-karo)
- [Stage 2: Vertical Scaling](#stage-2-vertical-scaling)
- [Stage 3: Horizontal Scaling aur Load Balancer](#stage-3-horizontal-scaling-aur-load-balancer)
- [Stage 4: Caching](#stage-4-caching)
- [Stage 5: Database Replication](#stage-5-database-replication)
- [Stage 6: Object Storage](#stage-6-object-storage)
- [Stage 7: Message Queue](#stage-7-message-queue)
- [Stage 8: Sharding](#stage-8-sharding)
- [Stage 9: Microservices aur Final Picture](#stage-9-microservices-aur-final-picture)
- [Recap](#recap)

---

## Big Picture

Aapke hostel ke laptop se lekar `instagram.com` tak pahunchne mein 8 se 9 stages aate hain. Pura system design inhi stages pe ghoomta hai.

Is lecture ko ek preview ki tarah lo. Isme shading, caching, microservices, database, replication, load balancing, redundancy sab aayega. Har concept aage ke lectures mein detail mein khulega. Abhi ke liye bas itna samajhna hai ki system design ek journey hai, jisme ek simple setup dheere-dheere bada hota jaata hai.

```mermaid
flowchart LR
    S0["Stage 0<br/>Ek laptop"] --> S1["Stage 1<br/>Code aur DB alag"]
    S1 --> S2["Stage 2<br/>Vertical scaling"]
    S2 --> S3["Stage 3<br/>Horizontal scaling<br/>+ Load Balancer"]
    S3 --> S4["Stage 4<br/>Caching"]
    S4 --> S5["Stage 5<br/>DB Replication"]
    S5 --> S6["Stage 6<br/>Object Storage (S3)"]
    S6 --> S7["Stage 7<br/>Message Queue"]
    S7 --> S8["Stage 8<br/>Sharding"]
    S8 --> S9["Stage 9<br/>Microservices +<br/>Data Centers"]
```

---

## Teen Zaroori Terms

Ye teen terms har system design interview mein baar-baar aate hain.

### Bottleneck

Sochiye ek 8-lane highway hai. Beech mein ek patli gali aa gayi jahan se ek hi gaadi nikal sakti hai. Poora traffic wahin ruk jaayega. Ye patli gali hi bottleneck hai.

System mein bhi aisa hi hota hai. System kitna bhi bada ho, usmein ek weak part poori speed tay kar deta hai. Ek kehawat hai: "A team is only as good as its weakest member." Ya "A factory is only as fast as its slowest machine."

```mermaid
flowchart LR
    A["8 lane road"] --> B["Ek patli gali<br/>(BOTTLENECK)"] --> C["8 lane road"]
```

### Single Point of Failure (SPOF)

Zomato ka example lo. Zomato ke paas 500 restaurant hain aur 500 customers hain. Agar ek restaurant band ho jaaye, toh Zomato ko farq nahi padega, 499 chalte rahenge. Lekin agar Zomato ke paas sirf ek delivery partner hai aur wo beemar pad jaaye, toh poora Zomato ruk jaayega.

Wo ek delivery partner SPOF hai. Jis component ke fail hone se poora system gir jaaye, wo SPOF hai. System design mein SPOF ko sabse pehle solve karna hota hai.

```mermaid
flowchart TB
    subgraph Restaurants["500 Restaurants (safe)"]
        R1["R1"] --- R2["R2"] --- R3["...500"]
    end
    R1 --> D["Ek Delivery Partner<br/>(SPOF)"]
    R2 --> D
    R3 --> D
    D --> C["Customers"]
```

### Redundancy

Redundancy ka matlab hai extra copy rakhna jo abhi kaam nahi kar rahi, lekin zarurat padne par turant kaam aa jaaye. Gaadi ki stepni ka example socho. Gaadi ko chalne ke liye 4 tyre chahiye, 5th nahi. Phir bhi log stepni rakhte hain, kyunki ek tyre puncture hone par stepni lagakar gaadi chal jaati hai.

Zomato wala example mein bhi, ek extra delivery partner rakh do jo abhi kuch nahi kar raha. Jab main partner beemar padega, wo turant kaam sambhaal lega. SPOF ka solution aksar redundancy se hi hota hai.

---

## Stage 0: Laptop Wala Instagram

Shuruat mein poora Instagram ek hi laptop pe chalta hai.

Ek user ka request aata hai. Wo request aapke laptop pe chal rahe code tak jaati hai. Code ko data chahiye toh wo laptop pe hi chal rahe database se data uthata hai. Phir response user ko wapas bhej diya jaata hai.

Naam pe ek user ka account banta hai, phone number, date of birth wagaira database mein store hote hain. User ki uploaded photo bhi database mein jaati hai. Feed mein kiski photo dikhani hai, ye bhi database se hi aata hai.

```mermaid
flowchart LR
    U["User"] -->|request| L["Laptop<br/>(Code + Database)"]
    L -->|response| U
```

Ye hi Instagram ka "very small scale" version hai. Har nayi app ka starting point yahi hota hai.

---

## Stage 1: Responsibilities Alag Karo

Ab ek hi laptop pe code aur database dono chal rahe hain. Users badhte hain toh dono ek hi CPU, RAM aur disk ke liye lad-te hain. Code ko execute karne ke liye CPU chahiye aur database ko queries handle karne ke liye bhi CPU chahiye.

Solution simple hai: responsibilities alag karo. Ek laptop mein sirf code chalega. Doosre laptop mein sirf database rahega. Code wala laptop database wale ko call karega aur data le lega.

Ab dono ke paas apna CPU, apna RAM aur apna disk hai. Koi kisi ka resource nahi chura raha.

```mermaid
flowchart LR
    U["User"] --> L1["Laptop 1<br/>Sirf CODE"]
    L1 -->|query| L2["Laptop 2<br/>Sirf DATABASE"]
    L2 -->|data| L1
    L1 -->|response| U
```

Faayda ye hai ki har laptop ki spec alag tay ki ja sakti hai. Database ko zyada disk chahiye toh usko bade disk wala laptop de do. Code ko zyada CPU aur RAM chahiye toh usko powerful laptop do. Aisa karne se har cheez ka kharcha kam hota hai.

---

## Stage 2: Vertical Scaling

Users aur badhte hain. Code wala laptop hang hone lagta hai. CPU 100% pe, RAM khatam. Task Manager bol raha hai, "ruko bhai, kuch band karo."

Pehla solution hai vertical scaling. Matlab machine ko hi upgrade karo. 8 core CPU ki jagah 12 core CPU lagao, 16 GB RAM ko 32 GB karo, 128 GB disk ko 1 TB karo.

```mermaid
flowchart LR
    A["Machine v1<br/>8 core, 16 GB RAM"] -->|upgrade| B["Machine v2<br/>12 core, 32 GB RAM"]
    B -->|upgrade| C["Machine v3<br/>...aur badi"]
```

Faayde:

- Code mein koi change nahi karna padta.
- AWS, Google, Azure kisi se bhi upgrade karwa lo, kaafi jaldi ho jaata hai.
- Sab kuch waise hi chalta rehta hai.

Problems:

- Ek limit hoti hai. Ek din aisa aayega jab isse bada machine exist hi nahi karega. 3 4 TB RAM ka machine abhi tak bana hi nahi hai.
- Cost exponentially badhta hai, linearly nahi. 16 GB ka laptop 20,000 ka hai, 32 GB ka 4,000 mein nahi aayega, shayad 6,000 ka ho. 64 GB ke liye 2 lakh tak ja sakta hai.
- Ye bhi SPOF hai. Ek machine band hui toh poora app band.

---

## Stage 3: Horizontal Scaling aur Load Balancer

Vertical scaling ki limit aa gayi. Ab horizontal scaling karte hain. Matlab ek machine ko upgrade karne ki jagah, same jaise aur machines le aao.

Code ki 3 copies bana do: Laptop 1, Laptop 2, Laptop 3. Teeno pe same code chal raha hai. Cost ab linear badhega, kyunki 20,000 ke 3 laptop lene se 60,000 hi lagenge.

Lekin ab sawaal ye hai ki user ki request kis laptop pe jaayegi? Ye decide karne ke liye **Load Balancer** aata hai.

```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer"]
    LB --> C1["Code Copy 1"]
    LB --> C2["Code Copy 2"]
    LB --> C3["Code Copy 3"]
    C1 --> DB[("Database")]
    C2 --> DB
    C3 --> DB
```

Load balancer ke kaam:

- Load ke hisaab se request distribute karta hai. Jo laptop sabse khaali hai usko request bhejta hai.
- Health check karta hai. Har server ko time-to-time pucha jaata hai, "bhai tum sahi ho?" Agar jawab nahi aata toh wo server dead maan liya jaata hai aur us pe request nahi bheji jaati.

Ab horizontal scaling mein load balancer bhi ek machine hai. Agar wo band ho gaya toh poora system band. Isliye load balancer ka bhi backup rakha jaata hai. Ek active aur ek standby. Active fail hua toh standby turant kaam sambhaal leta hai. Isko failover kehte hain.

```mermaid
flowchart TD
    U["Users"] --> LB1["Load Balancer (Active)"]
    U -.->|failover| LB2["Load Balancer (Standby)"]
    LB1 --> C1["Code Copy 1"]
    LB1 --> C2["Code Copy 2"]
    LB1 --> C3["Code Copy 3"]
```

---

## Stage 4: Caching

Database ab bottleneck ban raha hai. Instagram pe zyadatar log content consume karte hain, create nahi karte. Matlab read operations zyada hote hain, write kam.

Ek user har 10 second mein refresh karke apne post ke likes check kar raha hai. Har baar database se wahi data maanga ja raha hai. Ye bekaar ka load hai.

Solution hai caching. Code wale laptop ki RAM mein data ka ek copy rakh lo. Pehli baar database se data laao aur RAM mein store kar lo. Agle 10 second mein wahi RAM se de do, database ko disturb mat karo.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Code Server (Cache)
    participant DB as Database
    U->>App: Likes kitne hain?
    App->>DB: Pehli baar query
    DB-->>App: 100 likes
    App-->>U: 100 likes (aur cache mein store)
    U->>App: 10 second baad refresh
    App-->>U: 100 likes (cache se, DB ko nahi pucha)
```

Is mein ek problem hai. Cache ko kab update karna hai? Agar 1 minute mein update karoge toh data thoda purana ho sakta hai. Agar 1 ghante mein karoge toh aur purana. Ye har design mein aane wala complex problem hai, aur ise aage detail mein padhenge.

Abhi ke liye itna samajh lo: cache se database ka bekaar read load kam hota hai. Thoda stale data milne ka risk hota hai, lekin zyadatar cases mein wo chalta hai.

---

## Stage 5: Database Replication

Caching se read load kam hua, lekin users itne badh gaye ki read aur write dono database pe bharpur ho gaye. Single database machine ab nahi sambhal sakti.

Yahan database ka replication kiya jaata hai. Ek **primary** database jahan sirf write hota hai. Kai **secondary** (replica) database jahan sirf read hota hai.

Primary database time-to-time apna poora data secondary mein copy karta rehta hai.

```mermaid
flowchart LR
    W["Write requests<br/>(post, comment, signup)"] --> P[("Primary DB")]
    P -.->|periodic copy| S1[("Replica 1")]
    P -.->|periodic copy| S2[("Replica 2")]
    R["Read requests<br/>(feed, likes, profile)"] --> S1
    R --> S2
```

Problem ye hai ki copy karne mein time lagta hai aur ye decide karna mushkil hai ki kitne time pe copy karna hai. Ye bhi aage ke lectures ka topic hai.

---

## Stage 6: Object Storage

Ab photos aur videos ka issue aata hai. Ek photo 100 MB ki ho sakti hai, kuch 500 MB ki bhi. Database ki disk limit hai. 1 crore users mein se 10 lakh log agar har din 500 MB ki photo daalein, toh database ki disk jaldi bhar jaayegi.

Solution hai object storage, jaise Amazon S3. Badi files database mein store nahi hoti. Wo S3 mein jaati hain, aur database mein sirf unka link store hota hai. Link sirf kuch KB ka hota hai.

S3 bahut sasta hai, aur practically "unlimited" space deta hai. User jab photo maangta hai, toh server database se link leta hai aur usi link se file user ko bhej deta hai.

```mermaid
flowchart LR
    U["User uploads photo (500 MB)"] --> APP["Code Server"]
    APP -->|file upload| S3[("Object Storage (S3)<br/>Badi files yahan")]
    APP -->|sirf link (KB mein)| DB[("Database")]
    U2["User photo dekhna chahta hai"] --> APP2["Code Server"]
    APP2 -->|link padho| DB
    APP2 -->|link se file| S3
```

Ye wahi concept hai jaise Google Drive mein file upload karke sirf share link lete hain. Apne laptop mein file nahi hoti, sirf link hota hai.

---

## Stage 7: Message Queue

YouTube pe video upload karte waqt teen kaam hote hain:

1. Upload: ye zaroori hai, turant hona chahiye.
2. Processing: HD ya 4K video ko process karna, isme time lagta hai.
3. Copyright check: ye heavy operation hai, lagbhag 20 minute. Ye turant nahi bhi ho toh chalega.

YouTube upload aur processing turant karta hai. Copyright check ko queue mein daal deta hai aur jab load kam ho tab process karta hai. Isi liye kai baar video ek din baad copyright claim ke saath "taken down" hoti hai.

Ye kaam ko queue mein rakhne ka concept hai, aur iske liye **Message Queue** use hota hai. Kafka aur aise dusre queues ki detail aage padhenge.

```mermaid
sequenceDiagram
    participant U as User
    participant S as Server
    participant Q as Message Queue
    participant W as Worker
    U->>S: Video upload karo
    S-->>U: Upload ho gaya
    S->>Q: Copyright check ka kaam daal do
    Note over Q: Load kam hone ka wait
    Q->>W: Jab load kam ho, kaam do
    W-->>W: Copyright check (20 min)
```

Faayda ye hai ki server peak time pe jam nahi hota. Agar 1 lakh users ek saath upload karein aur har kaam ek ke baad ek sync mein chale, toh aakhri user ka wait badhta hi jaayega. Queue ke saath har user ka wait kam rehta hai.

---

## Stage 8: Sharding

Ek time aayega jab poora data ek hi database machine mein nahi reh sakta. Chahe kitna bhi replication kar lo, data itna bada ho jaata hai ki ek machine mein fit nahi hota.

Solution hai sharding. Data ko tukdon (shards) mein todo. Shard 1 mein kuch users ka data, Shard 2 mein kuch users ka, Shard 3 mein kuch aur users ka. Har shard ka apna primary aur replica ho sakta hai.

```mermaid
flowchart TD
    APP["Code Server"] --> R{"Kis user ka data?"}
    R -->|User A to M| SH1[("Shard 1")]
    R -->|User N to S| SH2[("Shard 2")]
    R -->|User T to Z| SH3[("Shard 3")]
```

Sharding ko detail mein aage padhenge. Abhi ke liye ye samajhna kaafi hai ki sharding sabse aakhri zaroori step hai, jab baaki sab kuch karne ke baad bhi data ek machine mein nahi aata.

---

## Stage 9: Microservices aur Final Picture

Final stage mein app ko chhote-chhote services mein todte hain. Instagram pehle sirf photo ka app tha. Phir reels aaye, posts aaye, live stream aaya. Dheere-dheere Instagram photo ko ek alag service bana deta hai, reels ko alag, posts ko alag, live stream ko alag.

Har service ka apna code, apna database, apna cache aur apna object storage ho sakta hai. Ye services ek dusre se baat karti rehti hain. Isko **Microservices** kehte hain.

Iske saath data centers aur monitoring bhi aati hai. Lekin wo bahut baad ki baatein hain.

```mermaid
flowchart TB
    U["Users"] --> GW["API Gateway / Load Balancer"]
    GW --> PH["Photo Service"]
    GW --> RL["Reel Service"]
    GW --> PO["Post Service"]
    GW --> LS["Live Stream Service"]
    PH --> PHDB[("Photo DB")]
    RL --> RLDB[("Reel DB")]
    PO --> PODB[("Post DB")]
    LS --> LSDB[("Live DB")]
    PH --> OS[("Object Storage")]
    RL --> OS
    PH -.-> Q["Message Queue"]
    RL -.-> Q
```

---

## Final Architecture

Shuruat se lekar end tak ka poora flow ek jagah pe:

```mermaid
flowchart TD
    U["User"] --> LB["Load Balancer<br/>(+ standby)"]
    LB --> APP1["Code Server 1"]
    LB --> APP2["Code Server 2"]
    LB --> APP3["Code Server 3"]
    APP1 --> CACHE[("Cache")]
    APP2 --> CACHE
    APP3 --> CACHE
    APP1 --> PRI[("Primary DB")]
    APP2 --> PRI
    APP3 --> PRI
    PRI -.-> REP1[("Replica 1")]
    PRI -.-> REP2[("Replica 2")]
    APP1 --> OS[("Object Storage (S3)")]
    APP2 --> OS
    APP3 --> OS
    APP1 --> MQ["Message Queue"]
    APP2 --> MQ
    APP3 --> MQ
    MQ --> WK["Background Workers"]
```

---

## Recap

| Stage | Problem | Solution | Trade-off |
|---|---|---|---|
| 0 | Sab kuch ek laptop pe | Shuru mein theek hai | Scale nahi hota |
| 1 | Code aur DB resources ke liye lad rahe | Responsibilities alag karo | Do machines ka kharcha |
| 2 | Machine hang ho rahi hai | Vertical scaling | Limit hai, cost exponential, SPOF |
| 3 | Ek machine ka limit, SPOF | Horizontal scaling + Load Balancer | Load balancer bhi SPOF ban sakta hai, use redundancy se bachao |
| 4 | DB pe bekaar read load | Caching | Stale data ka risk, cache update kab kare |
| 5 | DB ek machine pe bharpur | Replication (primary + replicas) | Copy mein lag, sync kab kare |
| 6 | Photos/videos se disk bhar gaya | Object Storage (S3) | Link management |
| 7 | Heavy kaam se server jam | Message Queue | Kaam turant nahi hota |
| 8 | Data ek machine mein nahi aata | Sharding | Data split ki logic |
| 9 | App itna bada ki ek codebase sambhale nahi | Microservices | Services ke beech communication |

Ye notes ek preview hain. Har stage ko aage detail mein khola jaayega. Agar kuch samajh na aaye ya doubt ho, toh issues mein poochh sakte ho.
