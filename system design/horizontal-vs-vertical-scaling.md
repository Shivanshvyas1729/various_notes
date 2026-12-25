# System Design: Horizontal vs Vertical Scaling

Ye notes "Horizontal vs Vertical Scaling" lecture (System Design Free Course) se banaye gaye hain. Language wahi rakhi hai jo lecture mein thi: Hindi mein, technical terms English mein.

---

## Table of Contents

- [Scaling Kya Hai?](#scaling-kya-hai)
- [Vertical Scaling](#vertical-scaling)
- [Horizontal Scaling](#horizontal-scaling)
- [Vertical vs Horizontal: Ek Nazar Mein](#vertical-vs-horizontal-ek-nazar-mein)
- [Load Balancer](#load-balancer)
- [Stateful vs Stateless Server](#stateful-vs-stateless-server)
- [Load Balancing Algorithms](#load-balancing-algorithms)
- [Database Scaling](#database-scaling)
- [Interview Mein Kya Bolna Hai](#interview-mein-kya-bolna-hai)
- [Recap](#recap)

---

## Scaling Kya Hai?

Aapka system shuru mein ek laptop hota hai. Wo 10 users ke liye chal raha hai. Scaling ka matlab hai usko 10 users se 10 crore users tak le jaana.

Ghar ka example lo. Ek room mein 3 4 log reh sakte hain. 1000 logon ke liye apartment banana padta hai, jo rooms ka collection hai. Room ko scale karke apartment bana diya.

Scaling ke do tarike hote hain: vertical aur horizontal.

```mermaid
flowchart LR
    A["Scaling"] --> B["Vertical<br/>(bada machine)"]
    A --> C["Horizontal<br/>(zyada machines)"]
```

---

## Vertical Scaling

Vertical scaling mein ek hi machine ko bada karte hain. Matlab zyada CPU, zyada RAM, zyada disk.

Ek bachche ka example socho jo 20 kg utha sakta hai. Ab 40 kg chahiye. Ek tarika hai bachche ko gym bhejo aur usko strong banao. Ye vertical hai, kyunki bachche ka height aur strength upar ki taraf badha.

```mermaid
flowchart LR
    M1["Machine v1<br/>8 core, 16 GB RAM, 128 GB disk"] -->|upgrade| M2["Machine v2<br/>12 core, 32 GB RAM, 1 TB disk"]
    M2 -->|upgrade| M3["Machine v3<br/>Aur badi machine"]
```

Faayde:

- Code mein koi change nahi karna padta. Machine ko AWS ya kisi bhi cloud provider se upgrade karwa lo.
- Setup simple hai. Zyada dimaag nahi lagana padta, bas paisa lagta hai.

Problems:

- Ceiling hai. Ek limit ke baad isse bada machine exist hi nahi karta. 1 TB RAM tak ja sakte ho, uske aage nahi.
- Cost exponentially badhta hai. Linear nahi. Machine double karne par cost double nahi hota, usse kaafi zyada ho jaata hai.
- Downtime aata hai. Upgrade ke time pe code ko purani machine se band karke nayi machine pe copy karna padta hai. Us beech website down rehti hai.
- Single point of failure hai. Ek hi machine hai, wo gayi toh sab gaya.

---

## Horizontal Scaling

Horizontal scaling mein machine ko bada nahi karte, balki us jaisi aur machines add karte hain.

Bachche wale example mein, ek bachche ki jagah 2 3 4 aise hi bachche khade kar do. Ab sab milke weight uthaate hain.

```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer"]
    LB --> S1["Server 1<br/>(same code)"]
    LB --> S2["Server 2<br/>(same code)"]
    LB --> S3["Server 3<br/>(same code)"]
    S4["Server 4<br/>(naya add hua)"] -.->|add karo, koi downtime nahi| LB
```

Faayde:

- Cost linear badhta hai. Ek machine ₹10 ka hai toh do machine ₹20 ki. Simple math.
- Koi hard ceiling nahi hai. Machines jitni chahiye utni le sakte ho.
- Downtime nahi hota. Chaar machine chal rahi hain aur paanchva add karna hai, toh baaki chaar ko band karne ki zaroorat nahi.

Problems:

- Complex hai. Load balancer lagana padta hai, aur code ko stateless banana padta hai.
- Code change ho sakta hai. Stateful server ki problem solve karne ke liye design badalna padta hai.

---

## Vertical vs Horizontal: Ek Nazar Mein

| Point | Vertical | Horizontal |
|---|---|---|
| Matlab | Bada machine | Zyada machines |
| Setup | Simple | Complex |
| Code change | Usually nahi | Haan, stateless banana padta hai |
| Cost | Exponential | Linear |
| Limit | Hai (hardware ki ceiling) | Practically nahi |
| Downtime | Upgrade ke time hota hai | Nahi hota |
| Load Balancer | Zaroorat nahi | Zaroori |

---

## Load Balancer

Horizontal scaling mein sawaal ye aata hai ki user ki request kis machine pe jaayegi. Iska jawab Load Balancer deta hai.

Pehle samjho ki vertical scaling mein load balancer kyun nahi chahiye. Wahan ek hi machine hai, toh request wahin jaayegi. Horizontal mein multiple machines hain, toh koi ek decide karne wala chahiye.

Load balancer ke chaar kaam hain.

1. Traffic spread karna. Requests ko sabhi servers pe distribute karna.
2. Health check karna. Har server ko time-to-time poochna, "bhai tum theek ho?" Jawab na aaye toh server ko dead maan lena aur usko traffic na bhejna. Ye heartbeat ki tarah kaam karta hai, aur ye 5 ya 10 second ke gap pe hota hai.
3. Servers ko add ya remove karna. Naya server aaya toh use list mein daalna, purana gaya toh hatana.
4. Security. User seedha server se baat nahi karta. Wo load balancer (jo main gate ki tarah hai) se baat karta hai. Server ka private IP user ko pata hi nahi chalta.

```mermaid
flowchart TD
    U["User"] -->|sirf LB ka address pata| LB["Load Balancer<br/>(main gate)"]
    LB -->|private network| S1["Server 1<br/>(private IP)"]
    LB -->|private network| S2["Server 2<br/>(private IP)"]
    LB -.->|health check<br/>har 5 sec| S1
    LB -.->|health check| S2
```

---

## Stateful vs Stateless Server

Ye concept horizontal scaling ka sabse important part hai.

Ek example lo. Amazon pe tum account banate ho (Server C1 pe), phir cart mein product add karte ho (bhi C1 pe), phir payment karte ho. Agar payment request Server C2 pe chali gayi, toh C2 ko pata hi nahi ki tum kaun ho aur tumne kya add kiya tha. Ye reh-reh ke wahi problem hai jaise tumne ek hotel mein khana khaya aur doosre hotel mein ja ke bill maanga.

Jab har server apne andar user ki state (login, cart, session) rakhta hai, usko stateful server kehte hain. Ye horizontal scaling mein problem karta hai.

```mermaid
flowchart LR
    U["User"] -->|account banaya| C1["C1 (stateful)<br/>state yahin rakha"]
    U -->|payment| C2["C2 (stateful)<br/>kuch pata nahi"]
    C2 -->|Reject!| U
```

Solution: stateless server. Server apne andar state nahi rakhta. State ek shared store mein jaati hai (jaise Redis ya shared database), aur har server wahan se padh sakta hai.

```mermaid
flowchart LR
    U["User"] --> LB["Load Balancer"]
    LB --> C1["C1 (stateless)"]
    LB --> C2["C2 (stateless)"]
    LB --> C3["C3 (stateless)"]
    C1 <--> SS[("Shared Session Store<br/>Redis / DB")]
    C2 <--> SS
    C3 <--> SS
```

### Cookie aur Session ka Concept

Jab tum Instagram pe login karte ho, server ek session ID banata hai. Ye session ID ek lambi random string hoti hai jisme (indirectly) tumhari identity track hoti hai. Ye session ID browser ko bheji jaati hai, aur browser usko cookie ke roop mein save karta hai.

Agli baar tum Instagram kholte ho, browser wahi cookie server ko bhejta hai aur server samajh jaata hai ki ye user already logged in hai. Isiliye baar baar password nahi maanga jaata.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant SS as Shared Session Store
    B->>S: Login (username + password)
    S->>S: Credentials check karo
    S->>SS: Session ID save karo (user = Pratyush)
    S-->>B: Session ID cookie bhejo
    B->>S: Agli request (cookie ke saath)
    S->>SS: Session ID check karo
    SS-->>S: Ye Pratyush hai, logged in
    S-->>B: Response
```

Stateful mein problem ye hai ki session sirf C1 ke memory mein hai. Stateless mein session shared store mein hai, toh koi bhi server cookie padh ke user ko pehchaan sakta hai.

Ek aur approach hai sticky sessions, jisme load balancer ek user ki saari requests ek hi server pe bhejta hai. Ye kaam karta hai, lekin us server ke fail hone par user ka session khatam ho jaata hai aur load balancing bhi uneven ho sakti hai. Isliye shared store zyada better hai.

---

## Load Balancing Algorithms

Load balancer requests ko kis tarah baant te hain, uske kai tarike hain.

### Round Robin

Sabse simple. Pehli request Server 1 ko, doosri Server 2 ko, teesri Server 3 ko, chauthi phir Server 1 ko. Jaise taash ke patte baante jaate hain.

```mermaid
flowchart LR
    R["Requests<br/>1 2 3 4 5 6"] --> LB["Round Robin LB"]
    LB -->|1, 4| A["Server A"]
    LB -->|2, 5| B["Server B"]
    LB -->|3, 6| C["Server C"]
```

Problem: agar ek request bahut heavy hai (jaise payment ya video processing) aur usi server pe chali gayi, toh wo server overload ho sakta hai, chahe doosre khaali baithe hon.

### Weighted Round Robin

Har server ka weight alag rakhte hain, kyunki sab machines same nahi hoti. Maan lo C1 ka weight 1, C2 ka 2, C3 ka 3. Total 6. Har 6 requests mein se 1 C1 pe, 2 C2 pe, 3 C3 pe jaayengi.

### Least Connections (Load Based)

Jis server pe sabse kam load ya sabse kam active connections hain, request usi ko bheji jaati hai. Ye round robin wali problem solve karta hai. Jaise bhatiyare mein, jo chef sabse khaali hai usko next order diya jaata hai.

### Hash Based

Request ke kisi attribute ka hash nikaalte hain (jaise user ID, IP address, ya request type) aur uske basis pe server decide karte hain.

Simple example: modulus 10 se hash. Agar number 17 hai, toh 17 % 10 = 7. Agar 27 hai, toh bhi 7. Agar 13 hai, toh 3.

```mermaid
flowchart LR
    REQ["Request<br/>(user ID = 17)"] --> H["hash = 17 % 3 = 2"]
    H -->|hash 0| S0["Server 0"]
    H -->|hash 1| S1["Server 1"]
    H -->|hash 2| S2["Server 2"]
```

Hash based mein wahi user hamesha wahi server pe jaata hai, toh ye sticky behaviour bhi deta hai. Ek aur point: ek hi kaam ke liye ek hi type ki requests ek server pe bhejna (jaise video requests C1 pe, payment requests C2 pe) bhi isi se possible hai, ise rule based ya request-type based bhi bolte hain.

Consistent hashing bhi isi family ka topic hai. Ye Danny Lewin aur Tom Leighton ne discover kiya tha, aur iske upar Akamai company bani. Iska detail aage ke lectures mein aayega.

---

## Database Scaling

Code servers ki tarah database bhi scale hota hai, lekin yahan approach thodi alag hai.

Code servers ke liye horizontal scaling easy hai, kyunki har server same code chala sakta hai. Database ke liye ye mushkil hai, kyunki data ko divide karna padta hai. Ek server pe users 1 se 1000 ka data hai, doosre pe 1001 se 2000 ka, aur aise hi. Isko sharding ya splitting bolte hain.

Isiliye industry mein database ke liye preference ye hoti hai:

1. Jab tak possible ho, vertical scaling karo.
2. Jab vertical impossible ho jaaye (cost bahut zyada ho, ya machine hi na mile), tab sharding karo.

```mermaid
flowchart TD
    DB["Database load badh raha hai"] --> Q{"Vertical possible hai?"}
    Q -->|Haan| V["Bada database machine<br/>(preferred)"]
    Q -->|Nahi, limit aa gayi| SH["Sharding<br/>(data split)"]
    SH --> D1[("Shard 1<br/>users 1-1000")]
    SH --> D2[("Shard 2<br/>users 1001-2000")]
    SH --> D3[("Shard 3<br/>users 2001-3000")]
```

Ek point yaad rakhna: jo problems code servers mein hain (scaling, failover), wahi database mein bhi hain. Bas database ko split karna code ke copy karne se zyada complex hai.

---

## Interview Mein Kya Bolna Hai

Interview mein sawaal aata hai: "Scale karoge toh kya karoge, vertical ya horizontal?" Iska ek sahi jawab nahi hota. Aapko reasoning dikhani hai.

Ek achha structure:

1. Shuru mein vertical scaling try karna, kyunki simple hai aur zyadatar startups ke liye kaafi hota hai.
2. Jab limit aa jaaye ya cost bahut badh jaaye, tab horizontal pe jaana.
3. Horizontal ke liye load balancer lagana, code ko stateless banana, aur session ko shared store mein rakhna.
4. Database ke liye pehle vertical, phir sharding.

Bade companies (jaise Google, Amazon) dono use karti hain. Unke paas bade machines hote hain jo vertical scale ho chuke hain, aur phir aise hi bahut saare machines horizontally add kiye jaate hain.

---

## Recap

| Concept | Ek Line Mein |
|---|---|
| Scaling | System ko 10 users se 10 crore users tak le jaana |
| Vertical | Ek hi machine ko upgrade karna |
| Horizontal | Zyada machines add karna |
| Load Balancer | Requests ko machines mein distribute karna aur health check karna |
| Stateful | Server apne andar user ki state rakhta hai (problem) |
| Stateless | State shared store mein hoti hai (solution) |
| Round Robin | Ek-ek karke baant do |
| Least Connections | Jo sabse khaali ho usko do |
| Hash Based | Attribute ke hash se decide karo |
| Sharding | Database ko tukdon mein todna |

Ye notes ek foundation hain. Aage ke lectures mein consistent hashing, sharding aur failover ko detail mein dekhenge.
