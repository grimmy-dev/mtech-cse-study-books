# Advanced Cloud Native Systems and Distributed Computing - CIE 1 Study Book

M.Tech CSE · Semester 1 · Course MCE314TA (4 credits, 3:1:0)
**CIE 1 scope:** Unit I (distributed system models and cloud computing foundations) and Unit II (service-oriented and cloud-native application architectures), both complete.

## Sources

| Tag | Source | Type |
|---|---|---|
| [H p.N] | K. Hwang, G. C. Fox, J. Dongarra, *Distributed and Cloud Computing*, Morgan Kaufmann 2012 (syllabus ref. 1); printed page N = PDF page − 23 | Textbook |
| [B p.N] | R. Buyya, J. Broberg, A. Goscinski (eds.), *Cloud Computing: Principles and Paradigms*, Wiley 2011 (syllabus ref. 2), Ch. 1 by Voorsluys, Broberg, Buyya; printed page N = PDF page − 28 | Textbook |
| [SL sN] | `ACNS-unit-1.pdf`, slide N | Facilitator slides, Unit I |
| [U2 sN] | `ACNS-unit-2.pdf` (Dr. Srividya M S, RVCE), slide N | Facilitator slides, Unit II |
| [MF] | J. Lewis, M. Fowler, "Microservices", martinfowler.com, 25 March 2014 | Authors' site |
| [GR] | grpc.io: "Introduction to gRPC" and "Core concepts, architecture and lifecycle" | Official docs |
| [CN] | CNCF Serverless Working Group, *CNCF Serverless Whitepaper v1.0* (github.com/cncf/wg-serverless) | Official |

Files are in `resources/cloud_native_distributed_computing/`. The Unit II slides cite Hwang, Kleppmann, Newman, Richardson, Davis and Jonas et al.; where the slides give a fact, the book cites the slide. gRPC details come from grpc.io, because the slides only name gRPC.

## Contents

- Part I - Unit I
  - [1. Scalable computing over the Internet](#1-scalable-computing-over-the-internet) · [2. Technologies for network-based systems](#2-technologies-for-network-based-systems) · [3. System models](#3-system-models-for-distributed-and-cloud-computing) · [4. Cloud computing in a nutshell and its roots](#4-cloud-computing-in-a-nutshell-and-its-roots) · [5. Layers and types of clouds](#5-layers-and-types-of-clouds) · [6. Desired features of a cloud](#6-desired-features-of-a-cloud) · [7. Challenges and risks](#7-challenges-and-risks) · [8. The eight fallacies](#8-the-eight-fallacies-of-distributed-computing) · [9. CAP theorem](#9-cap-theorem-and-trade-offs) · [10. Cloud-native and the 12-factor app](#10-cloud-native-computing-and-the-12-factor-app)
- Part II - Unit II
  - [11. Services and SOA](#11-services-and-soa) · [12. Message-oriented middleware and EDA](#12-message-oriented-middleware-and-event-driven-architecture) · [13. Workflow in SOA](#13-workflow-in-soa) · [14. From monoliths to microservices](#14-from-monoliths-to-microservices) · [15. Inter-service communication](#15-inter-service-communication) · [16. Serverless computing and FaaS](#16-serverless-computing-and-faas) · [17. Cloud programming models](#17-cloud-programming-models-parallel-and-distributed-paradigms)
- [CIE practice paper](#cie-practice-paper) · [Revision appendix](#revision-appendix)

## Coverage map

| Syllabus topic | Sec. | Main source |
|---|---|---|
| Technologies for network-based systems | 1-2 | H Ch 1 |
| System models for distributed and cloud computing; grid vs cloud | 3 | H Ch 1 |
| Cloud computing in a nutshell; roots of cloud computing | 4 | B Ch 1 |
| Layers and types of clouds (IaaS/PaaS/SaaS) | 5 | B Ch 1, H Ch 1 |
| Desired features of a cloud | 6-7 | B Ch 1 |
| Eight fallacies of distributed computing | 8 | SL |
| CAP theorem and trade-offs | 9 | SL |
| Cloud-native computing and the 12-factor app | 10 | SL |
| Services and SOA | 11 | H Ch 5, U2 |
| Message-oriented middleware and event-driven architecture | 12 | H Ch 5, U2 |
| Workflow in SOA | 13 | H Ch 5, U2 |
| Monoliths to microservices: principles, decomposition | 14 | MF, U2 |
| Inter-service communication: REST, gRPC, message queues | 15 | H, GR, U2 |
| Serverless computing and FaaS | 16 | U2, CN |
| Parallel and distributed programming paradigms | 17 | H Ch 6, U2 |

---

# Part I - Unit I: Distributed System Models and Cloud Computing Foundations

## 1. Scalable Computing over the Internet

> **Key idea:** computing moved from one big machine to many networked machines. The goal changed from raw speed (HPC) to the number of tasks served per second (HTC).

### 1.1 Why distributed computing

For 60 years, computing changed in **machine architecture, OS platform, network connectivity and application workload**. A **parallel and distributed computing system** uses many computers to solve large-scale problems over the Internet, not one central computer. Thus distributed computing becomes **data-intensive and network-centric**. Billions of Internet users need service at the same time, so the Linpack benchmark for HPC is no longer the right measure: clouds need **high-throughput computing (HTC)** systems. [H p.4]

**Platform evolution: five generations**, each 10 to 20 years, overlapping by about 10 years: [H p.4-5]

| Period | Platform |
|---|---|
| 1950-1970 | mainframes (IBM 360, CDC 6400) |
| 1960-1980 | minicomputers (DEC PDP 11, VAX) |
| 1970-1990 | personal computers with VLSI microprocessors |
| 1980-2000 | portable computers and pervasive devices |
| since 1990 | HPC and HTC systems hidden in clusters, grids and Internet clouds |

![Fig 1.1 - Trend toward parallel, distributed and cloud computing](img/cndc_h1_1.png)
*Fig. 1.1 - Evolutionary trend toward parallel, distributed and cloud computing. Source: Hwang Fig. 1.1, p.5.*

**How to read it:** two branches start at the top. The **HPC** branch (right: homogeneous nodes, centralized control, high speed) leads to clusters and MPPs. The **HTC** branch (left: disparate nodes, distributed control, file sharing) leads to P2P networks. Both lead down to computational and data grids; then SOA, virtualization and RFID/sensors lead to Web 2.0 services, Internet clouds and the Internet of Things.

### 1.2 HPC and HTC

On the **HPC side**, supercomputers (**massively parallel processors, MPPs**) are replaced by **clusters** of cooperative computers: sets of **homogeneous** nodes, physically close. On the **HTC side**, **P2P networks** serve file sharing and content delivery. P2P, cloud and web service platforms focus on HTC. HPC measures **raw speed** (Gflops in the early 1990s to Pflops in 2010); fewer than 10% of users use supercomputers. HTC measures **throughput: tasks completed per unit of time**, and must also handle **cost, energy, security and reliability**. The market shifts **from HPC to HTC**. [H p.5-6]

| Parameter | HPC | HTC |
|---|---|---|
| workload | large, complex, compute-intensive tasks that need much memory | many small, independent tasks |
| goal | maximum speed for one large task | maximum tasks completed per unit time |
| resource management | job schedulers and resource managers | distributed resource management |
| fault tolerance | complex mechanisms against data loss | one task failure does not affect others |
| applications | engineering design, weather forecasting, drug discovery | bioinformatics, research applications, web search |

[SL s8]

### 1.3 Computing paradigm distinctions

Three new paradigms appeared: **SOA** brought **Web 2.0** services; **virtualization** brought **Internet clouds**; **RFID, GPS and sensors** brought the **Internet of Things (IoT)**. [H p.6]

| Paradigm | Definition [H p.7] |
|---|---|
| **Centralized** | all resources (processors, memory, storage) in **one physical system**, fully shared and **tightly coupled within one OS** |
| **Parallel** | processors **tightly coupled with shared memory** or **loosely coupled with distributed memory**; communication by **shared memory or message passing** |
| **Distributed** | **multiple autonomous computers, each with private memory**, communicating over a network by **message passing** only |
| **Cloud** | **centralized or distributed**; uses parallel or distributed computing or both; built with **physical or virtualized resources** over large data centers; a form of **utility or service computing** |
| **Ubiquitous / Internet** | pervasive devices at any place and time / all paradigms over the Internet |

Distributed computing is the **opposite of centralized computing**; parallel computing **overlaps** much with distributed computing; cloud computing overlaps with all three. [H p.6-7]

**Design objectives** for future HPC and HTC systems: [H p.8]
- **Efficiency:** resource use with massive parallelism (HPC); job throughput, data access, storage and power efficiency (HTC).
- **Dependability:** reliability and self-management from chip to application, with **QoS** even under failure.
- **Adaptation in the programming model:** support billions of requests over massive data sets and virtualized resources.
- **Flexibility in application deployment:** run well in both HPC (science) and HTC (business) work.

### 1.4 Scalable computing trends

**Moore's law:** processor speed doubles every 18 months. **Gilder's law:** network bandwidth doubled each year. [H p.8]

**Degrees of parallelism (DoP)**, from fine grain to coarse grain: [H p.9]

| Level | What runs in parallel |
|---|---|
| **Bit-level (BLP)** | bits of a word: bit-serial to 4, 8, 16, 32, 64-bit words |
| **Instruction-level (ILP)** | many instructions: pipelining, superscalar, VLIW, multithreading (needs branch prediction, dynamic scheduling, speculation, compiler support) |
| **Data-level (DLP)** | one operation on many data: SIMD and vector machines |
| **Task-level (TLP)** | tasks on multicore processors and chip multiprocessors (CMPs); hard to program well |
| **Job-level (JLP)** | jobs in distributed processing |

**Coarse-grain parallelism is built on top of fine-grain parallelism.**

**Innovative applications** want **transparency** in data access, resource allocation, process location, concurrency, job replication and failure recovery. Banking needs **consistency of replicated transaction records**. [H p.9-10]

**Utility computing** is a **business model in which customers receive computing resources from a paid service provider**. All grid and cloud platforms are utility providers; cloud computing is the **broader** concept. The utility paradigms share three attributes: **ubiquitous** (reliable, scalable), **autonomic** (self-organized, dynamic discovery) and **composable** (QoS, SLAs). [H p.10]

**Hype cycle (Gartner):** expectations rise from the **technology trigger** to the **peak of inflated expectations**, fall to the **trough of disillusionment**, climb the **slope of enlightenment** and reach the **plateau of productivity**. In August 2010 the cloud had just passed the peak and needed 2 to 5 more years to reach productivity. [H p.11]

### 1.5 IoT and cyber-physical systems

The **IoT** is the **networked interconnection of everyday objects, tools, devices or computers**, introduced at MIT in 1999. Each object carries RFID, a sensor or GPS. **IPv6 gives 2¹²⁸ addresses**. Each person may be surrounded by **1,000 to 5,000 objects**; the IoT must track **100 trillion objects**. Three communication patterns: **H2H** (human-to-human), **H2T** (human-to-thing), **T2T** (thing-to-thing). [H p.11-13]

A **cyber-physical system (CPS)** results from the interaction between computational processes and the physical world. It merges the **"3C": computation, communication and control** into an intelligent **closed feedback system**. **IoT** emphasizes networking among physical objects; **CPS** emphasizes **virtual reality (VR)** applications in the physical world. [H p.13]

---

## 2. Technologies for Network-Based Systems

> **Key idea:** clouds rest on multicore chips, fast networks, cheap storage and above all virtualization, which separates software from the hardware it runs on.

### 2.1 Multicore CPUs and multithreading

Processor speed grew from **1 MIPS (VAX 780, 1978)** to **1,800 MIPS (Pentium 4, 2002)** and **22,000 MIPS (Sun Niagara 2, 2008)**. Clock rate rose from 10 MHz (Intel 286) to 4 GHz (Pentium 4), then stopped: **few chips run above 5 GHz, because of heat and power limits**. Modern CPUs exploit **ILP and TLP**; GPUs exploit **DLP and TLP** with hundreds to thousands of simple cores. [H p.14]

In a **multicore CPU**, each core has a **private L1 cache**; an **on-chip L2 cache is shared** by all cores; L3 or DRAM is off chip. Example: **Niagara II = 8 cores × 8 threads = 64** maximum ILP and TLP. The CPU has reached its limit for massive DLP because of the **memory wall**, which led to **many-core GPUs**. [H p.15]

![Fig 2.1 - Five micro-architectures](img/cndc_h1_6.png)
*Fig. 2.1 - Five micro-architectures that assign instructions to functional units. Source: Hwang Fig. 1.6, p.16.*

**How to read it:** each grid is one processor; columns are four functional units, rows are clock cycles, and each shade is a different thread. **Blank cells are idle slots**: more blanks mean lower scheduling efficiency.

| Micro-architecture | How threads use the units [H p.16] |
|---|---|
| **4-issue superscalar** | one thread only |
| **Fine-grain multithreading** | switches thread **every cycle** |
| **Coarse-grain multithreading** | runs **several cycles of one thread**, then switches |
| **Dual-core CMP** | each core runs its own thread (two-way superscalar per core) |
| **SMT** (simultaneous multithreading) | issues instructions of **different threads in the same cycle** |

### 2.2 GPU computing [Brief]

A **GPU** is a graphics coprocessor with hundreds of cores. It has a **throughput architecture: many concurrent threads run slowly**, not one thread fast. The CPU is optimized for **latency** (caches); the GPU for **throughput**, with explicit on-chip memory. The CPU offloads data-intensive floating-point work to the GPU (CUDA model). Power: **CPU about 2 nJ per instruction, GPU about 200 pJ**; in 2010 a GPU core gave 5 Gflops/W, a CPU core less than 1. **Data movement dominates power.** [H p.17-20]

### 2.3 Memory, storage and networking

- **Memory:** DRAM capacity grew **4× every three years** (16 KB in 1976 to 64 GB in 2011), but **access time did not improve much**, so the **memory wall** (processor-memory gap) grows. [H p.20]
- **Disk:** about **10× capacity every eight years**; **7 orders of magnitude in 33 years**. An SSD block handles 300,000 to 1 million write cycles. Power grows **linearly with clock frequency and quadratically with voltage**. [H p.20-21]
- **WAN:** Ethernet grew from 10 Mbps (1979) to 1 Gbps (1999) and 40-100 GE (2011). Network performance doubles each year, **faster than Moore's law**. [H p.22]

![Fig 2.2 - LAN, SAN, NAS](img/cndc_h1_11.png)
*Fig. 2.2 - Three interconnection networks for a cluster or data center. Source: Hwang Fig. 1.11, p.22.*

**How to read it:** three circles show client hosts, servers and network storage; each overlap is one kind of network. The **LAN** (client hosts ∩ servers) links clients to big servers; the **SAN** (servers ∩ storage) links servers to disk arrays; the **NAS** (client hosts ∩ storage) links clients directly to disk arrays. [H p.21-22]

### 2.4 Virtual machines and virtualization middleware

**Need for VMs:** a conventional computer has a **single OS image**, which **tightly couples application software to one hardware platform**; software for one instruction set may not run on another. VMs solve **underutilized resources, application inflexibility, software manageability and security**. Clouds need virtualized processors, memory and I/O, aggregated as a **single system image**. [H p.22]

![Fig 2.3 - Three VM architectures](img/cndc_h1_12.png)
*Fig. 2.3 - Physical machine and three VM architectures. Source: Hwang Fig. 1.12, p.23.*

**How to read it:** each column is one stack from hardware at the bottom to applications at the top.

| Architecture | Where the VMM (hypervisor) runs [H p.23] |
|---|---|
| (a) **Physical machine** | no VMM: the OS runs directly on the hardware |
| (b) **Native (bare-metal) VM** | the VMM runs in **privileged mode directly on the hardware** (e.g. **Xen**); the guest OS runs on it |
| (c) **Hosted VM** | the VMM runs in **nonprivileged mode** on a host OS; **the host OS need not be modified** |
| (d) **Dual-mode VM** | **part of the VMM runs at user level and part at supervisor level**; the host OS may need modification |

A VM gives **hardware independence** of OS and applications. An application with its OS can be bundled as a **virtual appliance** that runs on any hardware. [H p.23]

![Fig 2.4 - VM primitive operations](img/cndc_h1_13.png)
*Fig. 2.4 - VM multiplexing, suspension, provision and migration. Source: Hwang Fig. 1.13, p.24.*

**How to read it:** with **full virtualization** the VMM exports a VM identical to the physical machine, so an unmodified OS runs (Rosenblum). [H p.23-24]
1. **Multiplexing:** VMs share hardware machines.
2. **Suspension:** a VM is suspended and stored in stable storage.
3. **Provision (resume):** a suspended VM resumes on a new platform.
4. **Live migration:** a running VM moves from one platform to another.

These operations let a VM run on any available hardware and **consolidate** many server functions on one machine: **VMware claimed server utilization rises from 5-15% to 60-80%**. [H p.24] **VM migration** moves a running VM between physical machines **without disconnecting the client**; memory, storage and network connectivity move to the destination. [SL s33] **Virtual infrastructure** is the **dynamic mapping of system resources to specific applications**. [H p.24]

### 2.5 Data center virtualization

Clouds use **commodity x86 servers, terabyte disks and Gigabit Ethernet**. Data center design values **performance/price over raw speed**. About **43 million servers** were in use in 2010. **Utility cost exceeds hardware cost after three years.** [H p.25]

```
Data center cost breakdown (IDC 2009)                           [H p.25]
IT equipment 30%  |  chiller 33%  |  UPS 18%  |  CRAC 9%  |  power distribution,
lighting, transformer 7%
→ about 60% of running cost is management and maintenance
→ electricity and cooling rose from 5% to 14% in 15 years
```

**Low-cost design:** high-end switches are too expensive, so **commodity switches and x86 servers** are used; **software handles traffic balancing, fault tolerance and expandability**. [H p.25-26] **Convergence that enabled clouds:** (1) hardware virtualization and multicore chips; (2) utility and grid computing; (3) SOA, Web 2.0 and mashups; (4) autonomic computing and data center automation. [H p.26]

---

## 3. System Models for Distributed and Cloud Computing

> **Key idea:** large systems come in four families (clusters, P2P networks, grids, clouds). They differ in who controls the nodes and whether resources are static or elastic.

Distributed and cloud systems are built from **many autonomous nodes** connected by **SANs, LANs or WANs in a hierarchy**. [H p.27]

| Feature | Computer clusters | P2P networks | Data/computational grids | Cloud platforms |
|---|---|---|---|---|
| architecture | compute nodes linked by SAN, LAN or WAN hierarchically | flexible network of client machines, logically connected by an overlay | heterogeneous clusters linked by high-speed links over selected sites | virtualized cluster of servers over data centers via SLA |
| control and resources | homogeneous nodes, distributed control, UNIX/Linux | autonomous client nodes, free in and out, self-organizing | centralized control, server-oriented, authenticated security | dynamic provisioning of servers, storage and networks |
| applications | HPC, search engines, web services | file sharing, content delivery, social networking | distributed supercomputing, global problem solving | web search, utility computing, outsourced services |
| examples | Google search engine, SunBlade, IBM Road Runner, Cray XT4 | Gnutella, eMule, BitTorrent, Napster, KaZaA, Skype, JXTA | TeraGrid, GriPhyN, UK EGEE, D-Grid, ChinaGrid | Google App Engine, IBM Bluecloud, AWS, Microsoft Azure |

[H p.27, Table 1.2] In 2009, **417 of the Top 500** supercomputers were clusters: **clusters laid the foundation for grids and clouds**. [H p.28]

### 3.1 Clusters of cooperative computers

A **cluster** is a set of **interconnected stand-alone computers that work together as a single integrated computing resource**. [H p.28]

![Fig 3.1 - Server cluster](img/cndc_h1_15.png)
*Fig. 3.1 - A cluster of servers connected to the Internet. Source: Hwang Fig. 1.15, p.28.*

**How to read it:** the servers (S0 ... Sn) sit on a low-latency, high-bandwidth network (SAN, LAN or NAS). The cluster reaches the Internet through a **gateway**, and the gateway's IP address locates the whole cluster.

- **Architecture:** SAN (Myrinet) or LAN (Ethernet); larger clusters use Gigabit Ethernet, Myrinet or InfiniBand switches in levels; a **VPN gateway** connects to the Internet. Most clusters are **loosely coupled**: each node has its own OS, so the cluster has **multiple system images**. [H p.28]
- **Single-system image (SSI):** an **illusion, made by software or hardware, that shows a collection of resources as one integrated, powerful resource**. Without SSI, a cluster is only a collection of independent computers. [H p.29]
- **Building blocks:** nodes (PCs, workstations, servers, SMP), communication software (**PVM, MPI**), a NIC per node, mostly **Linux**; middleware for **SSI or high availability (HA)**; **distributed shared memory (DSM)**. **Virtualization builds virtual clusters on demand.** [H p.29]

| Design issue | Implementation [H p.30, Table 1.3] |
|---|---|
| availability and support | failover, failback, checkpointing, rollback recovery, nonstop OS; no single point of failure |
| hardware fault tolerance | component redundancy, hot swapping, RAID, multiple power supplies |
| single system image | hardware/software support, middleware or OS extensions (DSM) |
| efficient communication | fast message passing, active messages, enhanced MPI library |
| cluster-wide job management | global job management (LSF, Codine) |
| dynamic load balancing | workload monitoring, process migration, job replication, gang scheduling |
| scalability and programmability | scalable interconnect, performance monitoring, distributed execution environment |

A cluster-wide OS for full sharing **is not available yet**; middleware gives SSI at selected levels. [H p.29-30]

### 3.2 Grid computing

**Telnet** connects a local computer to a remote one; **HTTP** gives remote access to web pages; **grids** let applications on distant computers **interact closely at the same time**. [H p.29]

A **computational grid**, like an electric power grid, **couples computers, software/middleware, special instruments, people and sensors** at regional, national or global scale. Organizations present it as an **integrated resource pool**: a **virtual platform for virtual organizations**. Nodes are workstations, servers, clusters and supercomputers; PCs, laptops and PDAs are access devices. [H p.30]

![Fig 3.2 - Computational grid](img/cndc_h1_16.png)
*Fig. 3.2 - A computational grid of resource sites on an IP broadband network. Source: Hwang Fig. 1.16, p.31.*

**How to read it:** each cloud of icons is a resource site of a different organization (special equipment, clusters, databases). The broadband IP network in the middle joins them into one grid that users reach from their access devices.

The grid integrates **computing, communication, contents and transactions as rented services**. Two families: **computational/data grids** (national scale: TeraGrid, ChinaGrid, e-Science) and **P2P grids** (from client machines; unreliable user resources). [H p.30-31]

### 3.3 P2P networks

In **client-server** systems, clients connect to a central server. In a **P2P system**, **every node is both client and server**. Peers **join and leave freely**: **no master-slave relationship, no central coordination, no global view**. The system is **self-organizing with distributed control**; the physical network is an **ad hoc network** over TCP/IP. [H p.32]

![Fig 3.3 - P2P physical network and overlay](img/cndc_h1_17.png)
*Fig. 3.3 - A P2P system built from a physical network and a logical overlay. Source: Hwang Fig. 1.17, p.32.*

**How to read it:** the lower layer is the physical IP network of peer machines. The upper layer is the **overlay network**: a virtual network formed by peer IDs, whose links do not need to match the physical links.

| Overlay type | Structure [H p.33] |
|---|---|
| **Unstructured** | a **random graph** with no fixed route; queries use **flooding** → heavy traffic, nondeterministic search results |
| **Structured** | fixed topology and rules for adding and removing nodes; routing uses the structure |

- **Application families:** file sharing (Gnutella, Napster, BitTorrent), collaboration (Skype, MSN), distributed computing (**SETI@home: 25 Tflops over 3 million hosts**), platforms (JXTA, .NET). [H p.33]
- **Challenges:** heterogeneity in **hardware, software and network**; scalability; data locality, network proximity, interoperability. **No single point of failure**, but management is hard, there is **no security**, and peers are not trusted: **P2P suits a small number of peers and low-security data**. [H p.33-34]

### 3.4 Cloud computing over the Internet

Bell, Gray and Szalay: science is data-intensive, so in future we **send the computation to the data**, not copy the data to workstations. [H p.34]

**IBM definition:** "A cloud is a pool of virtualized computer resources. A cloud can host a variety of different workloads, including batch-style backend jobs and interactive and user-facing applications." So a cloud: [H p.34]
- deploys and **scales out workloads quickly** by rapid provisioning of virtual or physical machines;
- supports **redundant, self-recovering, highly scalable** programming models;
- **monitors resource use in real time** to rebalance allocations.

![Fig 3.4 - Internet cloud](img/cndc_h1_18.png)
*Fig. 3.4 - Virtualized resources from data centers form an Internet cloud. Source: Hwang Fig. 1.18, p.35.*

**How to read it:** users at the left submit requests over the Internet. The cloud provisions hardware, software, storage, network and services from its data centers and returns the results.

The cloud ecosystem must be **secure, trustworthy and dependable**. Traditional on-premise systems suffer **constant maintenance, poor utilization and rising upgrade cost**; the on-demand cloud removes these. [H p.35]

![Fig 3.5 - Service models and providers](img/cndc_h1_19.png)
*Fig. 3.5 - IaaS, PaaS and SaaS with example providers. Source: Hwang Fig. 1.19, p.36.*

**How to read it:** three ovals, IaaS (top), PaaS (left) and SaaS (right), each with a short definition and the logos of example providers (for example Amazon Web Services near IaaS, Google near PaaS, Salesforce near SaaS). (Details in Sec. 5.)

**Deployment modes:** private, public, managed, hybrid. **Security responsibility is shared** among providers, consumers and third-party software providers. [H p.36]

**Eight reasons to adopt the cloud** [H p.36]: (1) protected locations with higher energy efficiency; (2) sharing of peak-load capacity among many users; (3) separation of infrastructure maintenance from application development; (4) much lower cost; (5) cloud programming and application development; (6) service and data discovery, content distribution; (7) privacy, security, copyright and reliability issues; (8) service agreements, business models and pricing.

### 3.5 Evolution of SOA

SOA applies to **grids, clouds, grids of clouds, clouds of grids, clouds of clouds (interclouds)** and systems of systems. [H p.39]

![Fig 3.6 - Evolution of SOA](img/cndc_h1_21.png)
*Fig. 3.6 - The evolution of SOA: grids of clouds and grids. Source: Hwang Fig. 1.21, p.39.*

**How to read it:** read left to right along the top arrow: **raw data → data → information → knowledge → wisdom → decisions**. On the left and bottom, **sensor services (SS)** (ZigBee, Bluetooth, WiFi, phones) collect raw data. **Filter services (fs)** remove unwanted data; groups of them form **filter clouds**. Compute, storage and discovery clouds process the data, and the results converge at the **portal** (upper right). [H p.39-40]

### 3.6 Grids versus clouds

[H p.40]
- The **boundary is blurred**.
- **A grid uses static resources; a cloud emphasizes elastic resources.**
- For some researchers the difference is only **dynamic resource allocation based on virtualization and autonomic computing**.
- **A grid can be built from many clouds**, and it can do better than a pure cloud because it **supports negotiated resource allocation**.
- Result: **systems of systems**: cloud of clouds, grid of clouds, cloud of grids, interclouds.

Buyya adds the grid problems that clouds solve: **no QoS guarantee, no performance isolation, and a portability barrier** from diverse software configurations. [B p.9]

---

## 4. Cloud Computing in a Nutshell and Its Roots

> **Key idea:** cloud computing sells computing like electricity: on demand, pay per use, with the machinery hidden behind a simple interface.

### 4.1 Cloud computing in a nutshell

**Analogy:** we plug a device into a socket without caring how the power is made. **Electricity is virtualized**: the socket hides the power stations and the grid. Computing is fully virtualized when it hides how its internal functions work. [B p.3]

**Utility computing** is a **business model for on-demand delivery of computing power; consumers pay providers by usage ("pay-as-you-go")**, like water, electricity, gas and telephone. [B p.3]

**Definitions** [B p.4]:
- **Buyya et al.:** "Cloud is a parallel and distributed computing system consisting of a collection of inter-connected and virtualised computers that are dynamically provisioned and presented as one or more unified computing resources based on service-level agreements (SLA) established through negotiation between the service provider and consumers."
- **NIST:** "a pay-per-use model for enabling available, convenient, on-demand network access to a shared pool of configurable computing resources (e.g. networks, servers, storage, applications, services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."
- **Berkeley (Armbrust et al.):** (1) the **illusion of infinite computing resources**; (2) **no up-front commitment**; (3) **pay for use as needed**.

**Common characteristics:** **pay-per-use**; **elastic capacity and the illusion of infinite resources**; **self-service interface**; **abstracted or virtualized resources**. [B p.4]

### 4.2 Roots of cloud computing

Clouds grew from four areas: **hardware** (virtualization, multicore chips), **Internet technologies** (web services, SOA, Web 2.0), **distributed computing** (clusters, grids) and **systems management** (autonomic computing, data center automation). [B p.5]

![Fig 4.1 - Convergence of technologies](img/cndc_b1_1.png)
*Fig. 4.1 - Convergence of technologies that gave rise to cloud computing. Source: Buyya Fig. 1.1, p.6.*

**How to read it:** four overlapping circles: hardware (top: hardware virtualization, multicore chips), Internet technologies (right: SOA, Web 2.0, web services, mashups), systems management (bottom: autonomic computing, data center automation) and distributed computing (left: utility and grid computing). Cloud computing sits where all four overlap, in the centre.

| Root | What it contributed [B p.5-13] |
|---|---|
| **From mainframes to clouds** | 1970s time-shared mainframes ran as utilities near 100% load; cheap microprocessors moved work to **dedicated commodity servers**, which were **underutilized**; fast fiber networks now allow sharing over distance. Consumers gain **lower IT cost**; providers gain **faster ROI and lower TCO** |
| **SOA, web services, Web 2.0, mashups** | web services **glue applications** across platforms on **HTTP and XML**; a service is a **well-defined, self-contained module with a standard business function, independent of the state or context of other services**; services combine into **mashups** (Google Maps + Flickr) |
| **Grid computing** | aggregates distributed resources with transparent access; **OGSA** standardizes it, **Globus Toolkit** implements it; problems: **no QoS or performance isolation**, **portability barrier**, fixed by **virtualization** |
| **Utility computing** | grid users had **no incentive** to be flexible; in utility environments users attach a **"utility" value** (deadline, importance, satisfaction) = what they will pay; providers maximize profit → a **marketplace** |
| **Hardware virtualization** | the **VMM** presents each guest OS a VM; enablers: multicore chips, paravirtualization, hardware-assisted virtualization, live migration; emphasis on **isolation, consolidation, migration** |
| **Virtual appliances and OVF** | a **virtual appliance** = application + its environment as a VM image; image formats are incompatible (AMI, XenServer, Hyper-V, VMware); **OVF** packages VMs portably |
| **Autonomic computing** | self-managing systems: **sensors**, **autonomic manager**, **effectors**; IBM properties **self-configuration, self-optimization, self-healing, self-protection**; control loop **MAPE-K** (Monitor, Analyze, Plan, Execute, Knowledge) |

| Hypervisor | Key point [B p.11-12] |
|---|---|
| **VMware ESXi** | **bare-metal**; memory **ballooning and page sharing** let it **overcommit memory** |
| **Xen** | open source; pioneered **paravirtualization** (a modified guest kernel talks to the hypervisor); base of Citrix XenServer, Oracle VM |
| **KVM** | a **Linux kernel subsystem** (since 2.6.20); the kernel does memory management and scheduling, so it is **simpler and smaller**; uses **hardware-assisted virtualization** and runs unmodified guests |

---

## 5. Layers and Types of Clouds

> **Key idea:** service models answer "what does the provider manage for me?" (IaaS, PaaS, SaaS); deployment models answer "who may use this cloud?" (public, private, community, hybrid).

### 5.1 Service models

Services are classed by **abstraction level**; higher layers can be **composed from lower layers**. [B p.13]

![Fig 5.1 - Cloud computing stack](img/cndc_b1_3.png)
*Fig. 5.1 - The cloud computing stack. Source: Buyya Fig. 1.3, p.14.*

**How to read it:** the bottom layer (IaaS) offers virtual infrastructure, the middle layer (PaaS) a development platform, the top layer (SaaS) finished applications. Each row lists the access tool, the content and an example service.

| Class | Access tool | Content | Example |
|---|---|---|---|
| **SaaS** | web browser | cloud applications: social networks, office suites, CRM | Salesforce.com |
| **PaaS** | cloud development environment | programming languages, frameworks, mashup editors, structured data | Google AppEngine |
| **IaaS** | virtual infrastructure manager | compute servers, storage, firewall, load balancer | Amazon EC2 |

- **IaaS:** **virtualized resources (computation, storage, communication) on demand**. On EC2, users start and stop servers, install software, attach virtual disks and set access permissions and firewall rules. **The user does not manage the infrastructure but chooses when to request and release resources.** [B p.13-14; H p.35]
- **PaaS:** developers build and deploy applications **without knowing how many processors or how much memory** they use. AppEngine uses Python or Java and a proprietary data store, with memcache, mail, XMPP, image service and Google Accounts. [B p.14-15]
- **SaaS:** applications used through **web portals**, replacing locally installed programs; **no upfront investment** and **no maintenance burden** for the customer. [B p.15; H p.35]

### 5.2 Deployment models

![Fig 5.2 - Types of clouds](img/cndc_b1_4.png)
*Fig. 5.2 - Types of clouds by deployment model. Source: Buyya Fig. 1.4, p.15.*

**How to read it:** three columns. Public/Internet clouds: third-party, multi-tenant, pay as you go. Private/enterprise clouds: run in the company's own data center. Hybrid/mixed clouds: private plus leased public capacity when the private cloud is not enough.

| Model | Definition [B p.15-16] |
|---|---|
| **Public** | "made available in a pay-as-you-go manner to the general public" |
| **Private** | "internal data center of a business or other organization, not made available to the general public"; built by adding virtualization and cloud interfaces to existing infrastructure |
| **Community** | "shared by several organizations and supports a specific community that has shared concerns (e.g., mission, security requirements, policy, and compliance considerations)" |
| **Hybrid** | a private cloud **supplemented with capacity from public clouds**; **cloud-bursting** = temporarily renting capacity to handle load spikes |

```
SCENARIO 5.1   (pick service and deployment models)             [B p.13-16]
(a) A 3-person start-up wants to ship a web app fast, without managing servers
    or operating systems.
(b) A bank keeps customer records on its own servers by law, but needs extra
    capacity for the year-end rush.
(c) A company wants email and office tools for its staff with no installation.

(a) build and deploy code only → PaaS (e.g. AppEngine) on a PUBLIC cloud
(b) sensitive data stays in a PRIVATE cloud; rent public capacity at peaks →
    HYBRID cloud with CLOUD-BURSTING
(c) ready-made applications through a browser → SaaS
```

---

## 6. Desired Features of a Cloud

> **Key idea:** a good cloud is self-service, metered, elastic and customizable. A virtual infrastructure manager is the "cloud OS" that delivers this.

| Feature | Meaning [B p.16-17] |
|---|---|
| **Self-service** | customers **request, customize, pay and use** services **without a human operator**; on-demand, nearly instant access |
| **Per-usage metering and billing** | **no up-front commitment**; short-term pricing (**by the hour**); metering per service type (storage, processing, bandwidth); prompt usage reports for **transparency** |
| **Elasticity** | the **illusion of infinite resources**; resources are **provisioned (possibly automatically) when load rises and released when load falls** |
| **Customization** | multi-tenant users differ: IaaS lets users **deploy special virtual appliances with root access**; PaaS and SaaS are less flexible but allow some customization |

### 6.1 Cloud infrastructure management (VIM)

The **virtual infrastructure manager (VIM)** **orchestrates** physical and virtual servers, storage and networks to **provision resources rapidly and dynamically**. It **resembles an OS but aggregates many computers**. Other names: **"cloud operating system", "infrastructure sharing software", "virtual infrastructure engine"**. [B p.17]

| VIM feature | What it does [B p.18-21] |
|---|---|
| virtualization support | multi-tenancy on one infrastructure; resources sized and resized |
| self-service, on-demand provisioning | users create and configure servers **without an administrator** |
| multiple backend hypervisors | one management layer with **pluggable drivers** (e.g. **libvirt**) |
| storage virtualization | logical storage separated from physical; SAN over **Fibre Channel, iSCSI, NFS** |
| interface to public clouds | borrow public capacity in demand spikes (hybrid cloud) |
| virtual networking | **VLAN** isolates traffic in one broadcast domain; **VPN** is a secure overlay on a public network |
| dynamic resource allocation | **consolidate VMs on fewer servers** to save energy; move load away from **hotspots**; remap VMs for SLAs |
| virtual clusters | manage groups of VMs (multi-tier applications) |
| reservation and negotiation | **advance reservations (AR)** vs **best-effort**; leases; renegotiation (**OpenPEX** offers and counter-offers) |
| high availability and data recovery | **failover** restarts VMs on healthy hosts (protects from **host** failure); **redundant synchronized VMs** for mission-critical work; **incremental backups** of VM images |

### 6.2 IaaS and PaaS provider features

[B p.26-28, 31-32]
- **Geographic presence:** AWS **availability zones** ("distinct locations ... insulated from failures in other availability zones", low-latency links within a region) and **regions** (separate geographic areas).
- **User interfaces:** GUI, CLI and web-service APIs.
- **Advance reservation:** most clouds give only best effort; **Amazon Reserved Instances** = pay a fixed amount in advance for **1 to 3 years**, then a discounted hourly rate.
- **Automatic scaling and load balancing:** rules on metrics (**transactions per second, simultaneous users, latency**); new servers receive traffic automatically.
- **SLA:** availability and performance guarantees, metrics and **penalties**. **Amazon EC2: if annual uptime drops below 99.95%, the customer gets a service credit of 10% of the bill.**
- **Hypervisor and OS choice:** IaaS began on customized **Xen**; turnkey platforms (**VMware vCloud, Citrix C3**) lowered the barrier.
- **PaaS programming models:** **MapReduce**, request-based web apps, **workflows**, high-performance distributed tasks. Languages: **Python and Java (AppEngine), .NET (Azure), Ruby (Heroku)**, **Apex** (Force.com).
- **PaaS persistence:** relational databases lack scalability to petabytes; **distributed, schema-less storage** (Amazon SimpleDB, AppEngine datastore) is automatically indexed and has **no joins**.

---

## 7. Challenges and Risks

[B p.34-37]

| Challenge | Key points |
|---|---|
| **Security, privacy, trust** | public clouds face more attacks; critical data sits with a third party, so **trust in the provider** is basic; **the data center's location decides which laws apply** (some cryptography is banned; patient records may have to stay in the country) |
| **Data lock-in, standardization** | **non-standard storage** makes data **not portable**; answers: **CCIF** and its **Unified Cloud Interface (UCI)**, **OVF** |
| **Availability, fault tolerance, disaster recovery** | users want a **warranty**: an **SLA with QoS** gives guarantees, metrics and penalties |
| **Resource management, energy efficiency** | slicing CPU, disk and bandwidth among VMs is a **multi-dimensional mapping** problem; migration questions: **when, which VM, where to**; **live migration cost vs benefit** |

```
PROBLEM 7.1   (energy cost of a data center)                    [B p.37]
HP: 100 racks use 1.3 MW, and cooling uses another 1.3 MW.
→ total 1.3 + 1.3 = 2.6 MW → about USD 2.6 million per year, plus CO2
Fix      consolidate the workload on fewer servers and turn off idle ones
```

---

## 8. The Eight Fallacies of Distributed Computing

> **Key idea:** code that works on one machine breaks on a network because developers assume the network is perfect. Each false assumption has a known failure and a known fix.

**Origin:** **L. Peter Deutsch** and colleagues at **Sun Microsystems (c. 1994)**; **James Gosling** added the eighth. A **fallacy** is a **plausible but false assumption** made when moving from one machine to a networked system. Each one later appears as **an outage, a slow page, a security breach or a costly redesign**. In microservices and clouds **every call is a network call**, so the fallacies matter more. [SL s87]

| # | Fallacy | Typical failure | Mitigation |
|---|---|---|---|
| 1 | **The network is reliable** | timeouts, duplicate requests, cascading failure | timeouts, **retries with exponential backoff and jitter**, **idempotency keys**, **circuit breakers and bulkheads**, queues |
| 2 | **Latency is zero** | slow chatty calls, **N+1** requests | **coarse-grained APIs, batching**, caching/CDN, asynchronous calls |
| 3 | **Bandwidth is infinite** | saturated links, oversized payloads | **pagination, compression, binary formats (Protocol Buffers)**, deltas, move compute to data |
| 4 | **The network is secure** | sniffing, spoofing, replay, insiders | **TLS / mutual TLS**, authenticate and authorize every request, least privilege, **zero trust** |
| 5 | **Topology doesn't change** | hard-coded IPs break (autoscaling, failover) | **DNS and service discovery**, load balancers with health checks |
| 6 | **There is one administrator** | version and policy conflicts across teams, vendors, clouds | **versioned, backward-compatible APIs**, SLAs, **infrastructure as code**, shared monitoring |
| 7 | **Transport cost is zero** | serialization CPU cost, **cloud egress bills** | efficient encoding, caching, data and compute in one region |
| 8 | **The network is homogeneous** | interoperability failures | **open standards (HTTP, gRPC, JSON, Protobuf)**, platform-neutral APIs, gateways |

[SL s88-92]

- **Fallacy 1:** a **slow peer looks the same as a dead peer**; the caller **cannot tell whether the request ran**, so **blind retries create duplicate orders or payments**. Retries need **idempotent operations**. [SL s88]
- **Fallacy 2:** a local call takes **nanoseconds**; a network call takes **about 0.5 ms inside a data center** and **tens to hundreds of ms across regions**. "One call per item" (N+1) multiplies the delay. [SL s89]
- **Fallacy 3:** **throughput is lower than raw link bandwidth**. [SL s89]

---

## 9. CAP Theorem and Trade-offs

> **Key idea:** when the network splits, a replicated system must choose: refuse requests (stay consistent) or answer with possibly old data (stay available).

### 9.1 Why CAP: replication

We **replicate** data to **survive node failures (availability)**, serve users from **nearby copies (latency)** and spread **read load (throughput)**. Every replica must get every update over the network, and the network is not reliable (Fallacy 1). So **replicas can disagree for a time**; CAP describes the behaviour then. [SL s93]

### 9.2 Definitions

| Property | Meaning [SL s94] |
|---|---|
| **C - Consistency** | every read returns the **most recent completed write, or an error**; all clients see one up-to-date copy (**linearizability**). **Not the C of ACID** (integrity constraints) |
| **A - Availability** | every request to a **non-failed node** gets a **non-error response**, not necessarily the latest data; **slow forever counts as unavailable** |
| **P - Partition tolerance** | the system keeps working when the network **drops or delays messages** between nodes; **in real networks partitions will happen** |

### 9.3 The theorem and its proof

**During a partition, a system cannot be both consistent and available.** [SL s95]

![Fig 9.1 - CAP partition argument](img/cndc_s95.png)
*Fig. 9.1 - The partition argument behind CAP. Source: slide [SL s95].*

**How to read it:** nodes N1 and N2 hold copies of x but cannot talk across the partition. A write reaches N1; a read reaches N2, which still holds the old value.

```
PROOF (by contradiction)                                        [SL s95]
1. Assume a system with both C and A.
2. Partition N1 and N2: no messages pass between them.
3. Write x = 1 goes to N1. A later read of x goes to N2, which still has x = 0.
4. By A, N2 must answer. It cannot know about the write.
5. → answers x = 0: breaks C   (the AP choice)
   → refuses or waits: breaks A (the CP choice)
6. Contradiction: C and A cannot both hold during a partition.
```

### 9.4 CP versus AP

![Fig 9.2 - CP vs AP](img/cndc_s96.png)
*Fig. 9.2 - CP and AP choices during a partition. Source: slide [SL s96].*

**How to read it:** a triangle with corners C, A and P; each edge is one choice. **CA:** only without partitions (single node or one LAN). **CP:** refuse requests during a partition. **AP:** keep serving, possibly stale data.

- **P is not optional**: real networks partition, so **the real choice is C vs A, and only while a partition lasts**.
- **CA** exists only **without partitions** (a single node or one LAN).
- **CAP is not "pick any two" forever**: with no partition, a system can give both C and A.
- **Choose per operation:** e.g. **payments CP, product catalog AP**. [SL s96]

| | CP systems | AP systems |
|---|---|---|
| during a partition | side **without quorum rejects or blocks** | every reachable node **keeps serving** |
| keeps | latest data, or an error | a response from every live node |
| gives up | availability | consistency (stale or conflicting reads) |
| examples | **ZooKeeper, etcd, HBase, Google Spanner, MongoDB (majority writes)** | **Cassandra, DynamoDB, Riak, CouchDB, DNS** |
| good for | payments, inventory, leader election, configuration | shopping carts, feeds, caches, telemetry |
| after healing | resumes when quorum returns | replicas **reconcile**: last-write-wins, vector clocks, **CRDTs** |

[SL s97] Many systems are **tunable** (Cassandra QUORUM, DynamoDB strongly consistent reads), so the class depends on configuration.

### 9.5 Consistency models and quorums

From **strongest** (higher latency, lower availability) to **weakest** (lower latency, higher availability): [SL s98]

| Model | Guarantee |
|---|---|
| **Linearizable** | behaves like one copy; reads see the latest write |
| **Sequential** | all clients see the **same order** of operations |
| **Causal** | **causes appear before their effects** |
| **Read-your-writes** | you always see **your own** updates |
| **Eventual** | replicas **converge if writes stop**; reads may be stale |

![Fig 9.3 - Consistency models and quorums](img/cndc_s98.png)
*Fig. 9.3 - Consistency spectrum and quorum overlap. Source: slide [SL s98].*

**How to read it:** the arrow row orders the five models from strongest (linearizable, left) to weakest (eventual, right): moving right lowers latency and raises availability. Below, the quorum box states R + W > N and the table lists the four (W, R) choices for N = 3 used in Problem 9.1.

```
Quorum rule                                                     [SL s98]
N = number of replicas;  W = replicas that must acknowledge a write;
R = replicas consulted by a read
R + W > N  →  every read set overlaps the latest write set  →  reads see the latest value
Writes tolerate N − W failed replicas;  reads tolerate N − R
```

```
PROBLEM 9.1   (quorums, N = 3)                                  [SL s98]
W, R      R + W > 3?    behaviour
2, 2      4 > 3 yes     consistent reads; tolerates one node failure
3, 1      4 > 3 yes     fast reads; writes fail if any node is down
1, 3      4 > 3 yes     fast writes; slow reads
1, 1      2 > 3 no      fastest; may read stale data (eventual)
```

```
PROBLEM 9.2   (quorums, N = 5)
→ W = 3, R = 3:  3 + 3 = 6 > 5 → consistent;  writes tolerate 5 − 3 = 2 failures,
                 reads tolerate 2 failures
→ W = 2, R = 2:  2 + 2 = 4, not > 5 → a read may miss the latest write (eventual);
                 tolerates 3 failures on each side
```

### 9.6 PACELC and designing for partitions

**PACELC (Abadi):** **if Partition, choose Availability or Consistency; Else, choose Latency or Consistency**. Even without a partition, **coordinating replicas costs latency**. [SL s99]

| Class | Examples |
|---|---|
| PA / EL | Cassandra, Dynamo, Riak |
| PA / EC | MongoDB (default settings) |
| PC / EC | VoltDB, Megastore |

**Designing for partitions** [SL s99]: detect failures with **timeouts and health checks**; **degrade gracefully** (read-only mode, cached data); make operations **idempotent**; reconcile conflicts (**last-write-wins, vector clocks, CRDTs**); use **sagas and compensating actions** instead of distributed transactions (Sec. 13.5); test with **failure injection (chaos engineering)**.

```
SCENARIO 9.1   (consistency or availability?)                   [SL s93-s99]
A ticket site sells seats; it also shows a "people interested" counter. Its data
centres in two cities lose their link for 10 minutes.

→ seat inventory: selling one seat twice is unacceptable → CP: the side without
  a quorum refuses sales until the link heals
→ "interested" counter: a slightly old number is harmless → AP: both sides keep
  serving and reconcile later
→ with 3 replicas, writes W = 2 and reads R = 2 (R + W > N) give consistent seat
  reads and survive one replica failure
Answer   choose per operation, not per system: payments/inventory CP, counters
         and feeds AP.
```

---

## 10. Cloud-Native Computing and the 12-Factor App

> **Key idea:** cloud-native software is built for the cloud from the start: small stateless services in containers, run by an orchestrator, released often, and designed to survive failure.

### 10.1 What cloud-native means

**Cloud-native (CNCF):** building and running applications that **exploit the cloud model: elastic, automated and resilient**. [SL s100]
- **Loosely coupled microservices** packaged in **containers**.
- **Orchestrators** manage them; **declarative APIs describe the desired state**.
- **Immutable infrastructure: replace, never patch.**
- **Automated CI/CD** for frequent, low-risk releases.
- **Designed for failure**, **observable by default**, **elastic**.

| | Cloud-hosted (lift and shift) | Cloud-native |
|---|---|---|
| architecture | monolith on a VM | microservices |
| packaging | VM images | containers |
| scaling | vertical, manual | **horizontal, automatic** |
| releases | infrequent, manual | frequent, CI/CD |
| failure | try to prevent it | **design for it** |

[SL s100]

![Fig 10.1 - Cloud-native building blocks](img/cndc_s101.png)
*Fig. 10.1 - Cloud-native building blocks. Source: slide [SL s101].*

**How to read it (bottom to top):** **cloud infrastructure (IaaS)** → **orchestration (Kubernetes)**: scheduling, self-healing, autoscaling, declarative desired state → **service mesh and API gateway** (Istio, Linkerd): discovery, load balancing, retries, mutual TLS → **containers (Docker/OCI)**: portable, immutable packages → **microservices**: small, independently deployable, API-first, each owns its data. **Cross-cutting:** observability (logs, metrics, traces), CI/CD and GitOps, zero-trust security. [SL s101]

### 10.2 The 12-factor app

| # | Factor | Principle | Cloud-native practice |
|---|---|---|---|
| I | **Codebase** | one codebase in version control, many deploys | one Git repo per service; same code in dev, staging, production |
| II | **Dependencies** | explicitly declare and isolate dependencies | manifests (pom.xml, requirements.txt) and a container image |
| III | **Config** | **store config in the environment, not in code** | environment variables, Kubernetes ConfigMaps and Secrets |
| IV | **Backing services** | treat databases, queues, caches as **attached resources** | swap a local DB for a managed one by changing a URL |
| V | **Build, release, run** | strictly separate the three stages | CI builds an image, tags a release, the platform runs it |
| VI | **Processes** | run as **stateless, share-nothing** processes | stateless pods; state in a database or cache |
| VII | **Port binding** | export services by binding to a port; the app is self-contained | container exposes a port; a Kubernetes Service routes to it |
| VIII | **Concurrency** | **scale out via the process model** | add replicas; Horizontal Pod Autoscaler |
| IX | **Disposability** | **fast startup and graceful shutdown** | handle SIGTERM; readiness and liveness probes |
| X | **Dev/prod parity** | keep dev, staging and production similar | same container image everywhere |
| XI | **Logs** | **treat logs as event streams** | write to stdout; Fluentd or ELK collects |
| XII | **Admin processes** | run admin tasks as one-off processes | Kubernetes Jobs and CronJobs for migrations |

[SL s102-103] **Beyond 12-factor** adds **API-first design, telemetry, and authentication and authorization**. Summary: assume the network will fail, decide consistency deliberately, keep services **stateless, disposable and observable**. [SL s104]

---

# Part II - Unit II: Service-Oriented and Cloud-Native Application Architectures

## 11. Services and SOA

> **Key idea:** a service is functionality behind a published contract. Consumers depend on the contract, not the code, so services built in different languages can work together.

### 11.1 From objects to services

| Building block | Coupling [U2 s20] |
|---|---|
| **Objects** | tight coupling: same process, same language |
| **Components** | binary packaging, still deployed together |
| **Distributed objects** (CORBA, DCOM, RMI) | remote calls hidden as if local |
| **Services** | network-addressable, platform-neutral, message-based; **interfaces become contracts**, independent of the implementation |

**Key idea:** a **service** is a unit of functionality exposed through a **published interface**; consumers depend on the **contract, not the code**. **Loose coupling and support for heterogeneous implementations make services more attractive than distributed objects.** [U2 s20; H p.272] Component models (**CORBA, DCOM**) build **tightly coupled** components inside one enterprise; SOA builds **loosely coupled** applications **across administrative domains** on common protocols (**HTTP, XML**). [H p.273]

### 11.2 SOA: definition, properties, principles

**SOA** is a style of building systems from **loosely coupled services** that are **discoverable, composable and reusable**, interact by **messages over standard protocols**, map to **business functions** and are **technology-neutral** (Java, .NET and Python services interoperate). [U2 s21] Characteristics: **loose coupling, location transparency, standard contracts, statelessness (preferred), composability**. [U2 s21]

**W3C properties of SOA** [H p.272-273]:
- **Logical view:** an abstract view of programs, databases and processes, defined by **what it does** (a business-level operation), in terms of **messages exchanged** between provider and requester.
- **Message orientation:** the internal structure (language, process, database) is **deliberately hidden**, so **legacy systems** can be wrapped as services.
- **Description orientation:** a service is described by **machine-executable metadata**; only public details.
- **Granularity:** **few operations with relatively large, complex messages**.
- **Network orientation:** used over a network (not required).
- **Platform-neutral:** messages in a standard, platform-neutral format (**XML**).

| SOA design principle | Meaning [U2 s22] |
|---|---|
| **Standard contract** | services share a formal interface |
| **Loose coupling** | minimal dependencies between services |
| **Abstraction** | hide logic behind the contract |
| **Reusability** | design for use in many processes |
| **Autonomy** | control own logic and runtime resources |
| **Statelessness** | defer state to reduce resource use |
| **Discoverability** | describe the service so others can find it |
| **Composability** | assemble services into larger services |

**SOA roles and operations** [U2 s23]: the **service provider** **publishes** its description to the **service registry (broker)**; the **service consumer** **finds** it there, then **binds and invokes** the provider directly. In practice the registry is optional: many systems bind to well-known endpoints configured at deploy time.

**Layered SOA reference architecture** [U2 s24] (top to bottom): consumers (web, mobile, partners) → **business process layer (orchestration)** → **composite services** → **atomic / basic services** → service components and operational systems (legacy, ERP, DB). **Cross-cutting:** security, governance, monitoring, QoS and SLAs.

### 11.3 Web services: SOAP, WSDL, UDDI

A **web service** (W3C) is "a software system designed to support interoperable machine-to-machine interaction over a network." Its interface is described in **WSDL**; other systems call it with **SOAP** messages, usually XML over HTTP. [H p.277]

![Fig 11.1 - Web service roles](img/cndc_h5_2.png)
*Fig. 11.1 - Provider, requester and UDDI registry. Source: Hwang Fig. 5.2, p.277.*

**How to read it:** (1) the provider **publishes** its WSDL to the UDDI registry; (2) the requester **finds** the service there and reads the WSDL; (3) the requester **calls** the provider with SOAP messages.

```
Web services technology stack (top to bottom)                   [U2 s25]
Discovery     UDDI
Description   WSDL
Messaging     SOAP / XML
Transport     HTTP, SMTP, JMS
Network       TCP/IP
→ everything is XML-based and vendor-neutral; each layer is replaceable;
  WS-* extensions add security, transactions and reliability
```

```xml
<!-- SOAP message structure [U2 s26] -->
<soap:Envelope xmlns:soap="...">
  <soap:Header>                      <!-- routing, security, transaction context -->
    <auth:Token>abc123</auth:Token>
  </soap:Header>
  <soap:Body>                        <!-- the actual call or response -->
    <m:GetPrice>
      <m:Item>Laptop</m:Item>
    </m:GetPrice>
  </soap:Body>
</soap:Envelope>
<!-- errors come back in a Fault element; SOAP works over HTTP, SMTP, JMS -->
```

| | WSDL (description) | UDDI (discovery) |
|---|---|---|
| what | **XML contract** of a service | **registry** of service descriptions |
| parts | **types** (data definitions); **messages and portType** (operations); **binding** (protocol and format); **service** (endpoint address) | **white pages** (business names); **yellow pages** (categories); **green pages** (technical bindings) |
| today | tools generate client stubs from it | rarely used publicly; replaced by internal catalogs |

[U2 s27; H p.278]

SOAP evolved from **XML-RPC** (1999). Web services are **standardized and language-neutral**, and HTTP passes through **firewalls and proxies**, unlike CORBA and J2EE. SOAP services ("**big web services**") can be **synchronous or asynchronous**. [H p.278]

![Fig 11.2 - WS-I protocol stack](img/cndc_h5_3.png)
*Fig. 11.2 - WS-I protocol stack. Source: Hwang Fig. 5.3, p.279.*

**How to read it (bottom to top):** transport (HTTP, SMTP, FTP, JMS, IIOP) → messaging (SOAP, WS-Addressing, WS-Transaction, WS-Coordination) → description (WSDL, UDDI, WS-Policy) → quality of service (WS-Security, WS-ReliableMessaging) → processes and composition (BPEL4WS, WS-Notification).

**Cost of SOAP:** XML tags are often **half or more of the bytes**; XML **increases data by a factor of 4 to 10**; parsing is CPU and memory heavy. There are **about 100 WS-\* specifications**; their number and complexity pushed users **toward REST**. Amazon S3 prefers REST, because SOAP handles large binary objects badly. [H p.279-281]

### 11.4 REST

**REST (Representational State Transfer)** is a **software architecture style** for distributed hypermedia systems such as the web, introduced by **Roy Fielding** in his **2000 doctoral dissertation**. **REST is not a standard; it is a design style.** [H p.273, 275; U2 s28]

![Fig 11.3 - REST interaction](img/cndc_h5_1.png)
*Fig. 11.3 - A simple REST interaction. Source: Hwang Fig. 5.1, p.273.*

**How to read it:** the client sends an HTTP request (GET, POST, PUT, DELETE) to a URI on the REST web server; the response carries a **representation** of the resource (HTML, XML, JSON, ...).

**Architectural constraints** [U2 s28]: **client-server** separation; **stateless** (each request carries all its context); **cacheable** responses; **uniform interface** (resources, representations, hypermedia); **layered system**; optional **code on demand**. REST won because it uses plain HTTP and URLs, lightweight JSON, is easy to cache and scale, and is simple for browsers and mobile.

**Hwang's four principles** [H p.273-274]:
1. **Resource identification through URIs:** any named information is a **resource** with a **URI**; URIs give a **global address space**.
2. **Uniform, constrained interface:** a small fixed set of HTTP verbs.
3. **Self-descriptive messages:** a message carries enough information to process it; resources are **decoupled from their representation** (HTML, XML, JSON, PDF, JPEG).
4. **Stateless interactions:** a message's meaning **does not depend on conversation state**. This improves **visibility**, **reliability** and **scalability**; the cost is more repeated data per request.

| Method | Example | Meaning | | Code | Meaning |
|---|---|---|---|---|---|
| GET | /orders/42 | read | | 200 | OK |
| POST | /orders | create | | 201 | Created |
| PUT | /orders/42 | replace | | 400 | Bad request |
| PATCH | /orders/42 | partial update | | 404 | Not found |
| DELETE | /orders/42 | remove | | 500 | Server error |

[U2 s29] **GET, PUT and DELETE are idempotent; POST is not.** This matters when clients retry (Fallacy 1).

> **Trap:** Hwang's book maps the verbs differently: **PUT creates** a resource and **POST transfers a new state** onto it. [H p.274] The slides use the modern mapping (POST creates, PUT replaces). Write the slide mapping and add one line about Hwang's.

- **Strengths:** cheap, easy to adopt, testable from a browser, scales with **caching, clustering and load balancing**. **Limits:** few toolkits; GET limited to about **4 KB** of data in the URI. Description language **WADL**; Java frameworks **Restlet, JAX-RS (JSR-311), Jersey**. [H p.274-275]
- **Amazon S3 example:** objects (data + metadata) in **buckets**, at `https://s3.amazonaws.com/{bucket}/{object}`. **GET** lists buckets or reads an object; **PUT** creates a bucket or stores an object; **DELETE** removes; **HEAD** reads metadata. Authentication uses the HTTP **Authorization** header (access key ID + signature). [H p.275-276]
- **Mashups** combine existing web applications (Flickr images on Google Maps). [H p.276-277]

| Aspect | SOAP | REST |
|---|---|---|
| style | protocol with a strict envelope | architectural style |
| format | XML only | JSON, XML, others |
| contract | WSDL | OpenAPI (optional) |
| security | WS-Security, message level | HTTPS, OAuth tokens |
| transactions | WS-Transaction | not built in |
| performance | heavier payloads (XML 4-10×) | lighter, cacheable |
| fit | mature enterprise systems | rapidly changing (Web 2.0) environments |

[U2 s30; H p.279-281]

### 11.5 Enterprise service bus, benefits and governance

An **enterprise service bus (ESB)** connects systems (CRM, ERP, billing, partner APIs, legacy, mobile, web, analytics) through one bus that does **routing, transformation and protocol bridging**. **Risk:** a central bus can become a **bottleneck and a single point of failure**; microservices prefer "**smart endpoints, dumb pipes**" (Sec. 14). [U2 s31] (Hwang's view of the bus: Sec. 12.1.)

| SOA benefits | SOA challenges [U2 s32] |
|---|---|
| reuse, interoperability, agility, legacy integration | service granularity, performance overhead, versioning and backward compatibility, distributed failures and testing |

**Governance** defines who may publish services and how they are versioned, secured and retired: policies, ownership, lifecycle, SLAs. [U2 s32]

### 11.6 Enterprise multitier architecture

**Multitier** = client/server where **presentation, application processing and data management are separate processes**. Two-tier systems make change hard. [H p.282-283; U2 s13-14]

![Fig 11.4 - Three-tier system](img/cndc_h5_4.png)
*Fig. 11.4 - A three-tier system. Source: Hwang Fig. 5.4, p.282.*

**How to read it:** clients talk to the **presentation layer**; it calls the **business/application logic layer** (middleware: operations, authentication, part of query processing); that layer reads and writes the **resource management (data) layer**. **N-tier** splits the data tier into data storage and data access tiers. **Each tier is managed and scaled independently**: reusability, simplicity, extensibility, clear separation.

### 11.7 Grid services and OGSA [Brief]

**OGSA** (Open Grid Forum) is a **service-oriented architecture for grids**: everything (registries, tasks, data) is a service. A **grid service** is "a web service that provides a set of well-defined interfaces, following specific conventions (expressed using WSDL)". Service categories: **infrastructure, execution management, data management, resource management, security, information, self-management**. Grid services are **transient and stateful** (factory pattern). [H p.283-285; U2 s15-16]

---

## 12. Message-Oriented Middleware and Event-Driven Architecture

> **Key idea:** with a message broker between them, sender and receiver need not run at the same time or know each other. Queues share work among consumers; topics copy events to every subscriber.

### 12.1 MOM and the enterprise bus

**Message-oriented middleware (MOM)** is infrastructure that **carries messages between applications**. Sender and receiver **need not run at the same time**; messages are **stored until consumed (store and forward)**; it supports **queues and topics**. Examples: IBM MQ, ActiveMQ, RabbitMQ, Kafka. **Benefits:** **temporal decoupling, load levelling, reliability, platform independence**. [U2 s33]

Hwang: MOM **abstracts the communication**, so a service author need not care about ports, firewalls or transport; wrappers let SOAP, REST and Java RMI services talk to each other. [H p.289-290]

![Fig 12.1 - Message bus](img/cndc_h5_6.png)
*Fig. 12.1 - (a) a message bus between services; (b) the bus as a network of distributed brokers. Source: Hwang Fig. 5.6, p.290.*

**How to read it:** in (a) every service plugs into one bus instead of opening a channel to each partner. In (b) the bus is really many **brokers** (servers that **receive, transform and route** messages); more brokers let the bus scale. Buses support **point-to-point, broadcast and selective multicast**. [H p.290]

### 12.2 Point-to-point queues and publish/subscribe

| | Point-to-point (queue) | Publish/subscribe (topic) |
|---|---|---|
| delivery | each message goes to **one** consumer | each message goes to **every** subscriber |
| pattern | **competing consumers** share the work; add consumers to scale throughput | publisher **does not know** its subscribers; new subscribers need no producer change |
| typical use | task queues, order processing | notifications, billing + inventory + analytics reacting to one event |

[U2 s34-35]

- **Master-worker (farm):** the master puts work items in a queue and workers take the next item: **dynamically load-balanced parallel execution**. [H p.290]
- In Hwang's pub-sub, the **publisher labels a message with topic names**, and **subscribers declare the topics they want**; the alternative is **content-based delivery** (a query on the content). Topic or content selection = **message filtering**; the relation is **many-to-many**. A message labelled with a topic **notifies** all subscribers: this is the basis of **notification and event-based programming**. [H p.291]

### 12.3 Brokers and standards

**A message broker** routes messages from producers to consumers, **persists** them for durability, handles **acknowledgements and redelivery**, supports **filtering, routing keys and topics**, and provides security, monitoring and clustering. Broker types: **queue-oriented** (RabbitMQ, ActiveMQ), **log-oriented** (Kafka, Pulsar), **cloud managed** (SQS, SNS, Pub/Sub). [U2 s36]

| Name | Type | Notes [U2 s37; H p.291] |
|---|---|---|
| **JMS** | Java **API** | queues and topics; **not a wire protocol** |
| **AMQP** | **wire protocol** | cross-platform, interoperable; used by RabbitMQ |
| **MQTT** | lightweight protocol | IoT, low bandwidth |
| **Kafka protocol** | log-based | high-throughput streams |
| cloud services | SQS, SNS, Pub/Sub, Service Bus | managed, pay per use |

Key properties of messaging systems: security, **delivery guarantees**, **time-decoupled delivery** (producer and consumer need not be present at the same time), **fault tolerance** (backup of messages). Older systems: Amazon Simple Queue, Azure Queue, MuleMQ, ActiveMQ, WebSphereMQ, NaradaBrokering (used for sensor data, Internet meetings and the QuakeSim GPS workflow). [H p.291-293]

**RabbitMQ: exchanges, queues, bindings** [U2 s38]: a producer sends to an **exchange**, which routes to queues by **bindings**.
- **Direct:** exact routing key.
- **Topic:** pattern match on the routing key.
- **Fanout:** copy to all bound queues.

![Fig 12.2 - Kafka concepts](img/cndc_u2_s39.png)
*Fig. 12.2 - Log-based broker: partitions and consumer offsets. Source: slide [U2 s39].*

**How to read it:** each **partition** is an **append-only log**; the numbers are message **offsets**. Consumer group A has read up to offset 5 of partition 0; group B is at offset 2 of partition 1. Brokers keep messages for a **retention period**, so consumers can **replay**; each group tracks **its own offset**, so adding groups does not affect others; partitions are **replicated** across brokers. [U2 s39]

| Aspect | Queue-style (AMQP/JMS, RabbitMQ) | Log-based (Kafka) |
|---|---|---|
| after consumption | message deleted | message retained |
| replay | not normally | yes, by offset |
| ordering | per queue; lost with parallel consumers | per partition |
| throughput | moderate | very high |
| best for | task queues, routing | event streams, analytics |

[U2 s40]

### 12.4 Events, commands and event-driven architecture

| | Command | Event |
|---|---|---|
| meaning | asks for something to happen | a **fact that already happened** |
| example | PlaceOrder | OrderPlaced (**past tense, immutable**) |
| receivers | **one** | **many** |

A **message** is the generic envelope that carries either one. **Publishing events lets new services react without changing the producer.** [U2 s41] In an **event-driven architecture**, producers emit events and consumers react without knowing each other. In serverless platforms, "functions are invoked as a result of an event triggered by an event source." [H p.291; CN]

---

## 13. Workflow in SOA

> **Key idea:** workflow is programming the interaction between services. One central orchestrator can run the steps, or the services can react to each other's events (choreography). Long processes use sagas instead of distributed transactions.

### 13.1 Basic concepts

A real system is many interacting services ("**grid of grids**"). **Workflow is "programming the interaction between services"**; other names are service orchestration, coordination, web or grid scripting, software bus. [H p.314-315]

**Two-level programming model** [H p.315-316]: each service is written in a traditional language (C, Java, Python); **workflow describes the coarse-grained interaction** between services. The idea is like **shell pipes** linking programs; in workflow, **TCP channels or pub-sub messaging replace pipes**.

| Term | Meaning [U2 s42] |
|---|---|
| **business process** | ordered activities that achieve a goal |
| **workflow** | the automated execution of a process: tasks, control flow, data flow, participants |
| **long-running** | minutes to months, so the state must be **persisted** |
| in SOA | a process is **composed from service calls** |

Example: **loan approval** = submit → credit check → risk review → approve or reject → notify. [U2 s42]

**Business workflow** (Workflow Management Coalition): "automation of a business process ... during which documents, information, or tasks are passed from one participant to another for action, according to a set of procedural rules" (often with human steps). **Grid workflow**: "the automation of the processes, which involves the orchestration of a set of Grid services, agents and actors that must be combined together to solve a problem or to define a new service." Roots: Linda, HeNCE, AVS, Khoros, shell scripts, **Petri nets**. [H p.279-280, 316]

### 13.2 Orchestration and choreography

![Fig 13.1 - Orchestration vs choreography](img/cndc_u2_s43.png)
*Fig. 13.1 - Orchestration and choreography. Source: slide [U2 s43].*

**How to read it:** left, an **orchestrator** calls services A, B and C and controls the flow. Right, services A, B and C pass **events** to each other with no central control.

| | Orchestration | Choreography |
|---|---|---|
| control | one party controls the flow | no central control; services react to events |
| pros | flow is visible; errors are easy to handle | services are decoupled |
| cons | central coupling | hard to see the whole flow |

[U2 s43]

### 13.3 Standards and WS-BPEL

Standards (2000-2005) from **OASIS, OMG, W3C** assumed interoperability through **complete specification**, which gave **heavyweight** architectures; today **lightweight** systems dominate. The key standard is **BPEL** (from **WSFL and XLANG**); others: WS-CDL (choreography), WS-Coordination, WS-AtomicTransaction, BPMN. **XML is poor at expressing loops and conditionals**. [H p.316-317]

**BPEL4WS** is an OASIS XML language that **composes web services into processes**. A BPEL **business process is a large-grained stateful service** whose steps **invoke partner services**: it **orchestrates** them. Tools: jBPM, Taverna. [H p.279-280]

```xml
<!-- WS-BPEL loan process [U2 s44] -->
<process name="Loan">
  <sequence>
    <receive operation="apply"/>
    <invoke operation="creditCheck"/>
    <if>
      <condition>score &gt; 650</condition>
      <invoke operation="approve"/>
      <else>
        <invoke operation="reject"/>
      </else>
    </if>
    <reply/>
  </sequence>
</process>
```

BPEL activities [U2 s44]: **basic** (receive, invoke, reply, assign); **structured** (sequence, if, while, **flow** = parallel); **partner links** to services; **fault and compensation handlers**; **correlation sets** for long-running instances.

**Workflow patterns** [U2 s45]: **sequence** (T1 → T2); **parallel split and join** (T1 → T2 and T3 at once → join); **exclusive choice** (XOR on a condition, then merge); **loop** (iteration).

### 13.4 Workflow architecture and execution engine

A workflow system has a **workflow specification** (the language) and a **workflow execution engine** (the runtime), linked by documents such as BPEL. Specification can be **scripting** or, most often, **graphical** (Microsoft **Trident**, **Taverna**). Example: **Pan-STARRS** astronomy Load and Merge workflows. [H p.317-318]

- **Functional vs data parallelism:** concurrency between different services is **functional parallelism** (fixed by the problem); dividing a large data set is **data parallelism** (its degree depends on the **number of cores**). [H p.319]
- Workflow has **weak performance constraints**: nodes run long, so overhead and latency matter less than in MPI. **BPEL specifies control flow, not data flow.** [H p.319-320]
- Structures: **pipeline**, **DAG** (directed, **no cycles**) and loops; **DAGMan (Condor)** and **Pegasus** schedule DAG workflows; most engines allow **hierarchical** sub-workflows. [H p.320]
- **Data transfer:** simplest = each node **reads and writes disk**, so each node is an **independent job** that runs when its inputs exist (simple fault tolerance). Two networks: **control** (small messages) and **data**. [H p.320-321]
- **Swift** is a **parallel scripting language**: applications are functions, variables map to files, and **all statements are implicitly parallel** (e.g. 100 BLAST searches on 100 processors). [H p.321]

### 13.5 The saga pattern

![Fig 13.2 - Saga pattern](img/cndc_u2_s46.png)
*Fig. 13.2 - A saga for an order. Source: slide [U2 s46].*

**How to read it:** the steps run left to right: create order → reserve stock → charge card. Here the payment fails, so the saga runs **compensating actions** for the completed steps in reverse: release stock, then cancel order.

- **No distributed lock or two-phase commit:** each service **commits locally**.
- If a step fails, run **compensating actions** for the completed steps **in reverse order**.
- Compensation is a **business undo** (a refund), **not a rollback**.
- Implemented by **orchestration** (a state machine) or **choreography** (events). [U2 s46]

---

## 14. From Monoliths to Microservices

> **Key idea:** split one big application into small services, each owning one business capability and its own data, so teams can change, deploy and scale each part alone. The price is distributed-system complexity.

### 14.1 The monolith and its limits

A **monolith** is "a single logical executable": one server application handles HTTP requests, runs the domain logic, uses the database and builds the HTML views. [MF; U2 s47]

| Strengths | Limits [U2 s47; MF] |
|---|---|
| one deployable unit (UI, business logic, data access); simple to develop, test and deploy at first | growth gives a large, tangled codebase; one bug or load spike can affect the whole app |
| | **"change cycles are tied together"**: a small change needs a rebuild and redeploy of everything |
| | **"scaling requires scaling of the entire application"**: cloning everything; technology locked in |
| | long build and release cycles slow teams; module boundaries decay |

> **Trap:** a monolith is not evil. A **well-structured modular monolith** is often the right start for a small team. [U2 s47]

### 14.2 What microservices are

Lewis and Fowler: "an approach to developing a single application as **a suite of small services, each running in its own process**", communicating with **lightweight mechanisms, often an HTTP resource API**. Services are **built around business capabilities** and are **"independently deployable by fully automated deployment machinery"**. There is no precise definition; central management is minimal, and services may use different languages and data stores. [MF; U2 s49]

The slides add: **each service owns its data**; small **autonomous teams** build and run it; it is **organised for failure** (expect and tolerate it). [U2 s49]

| Aspect | Classic SOA | Microservices |
|---|---|---|
| scope | enterprise-wide integration | a single application |
| middleware | heavy ESB | **smart endpoints, dumb pipes** |
| protocols | SOAP, WS-* | REST, gRPC, events |
| data | often a shared database | **database per service** |
| governance | central | decentralised, team-owned |
| deployment | shared app servers | independent containers |

[U2 s48; H p.279-290; MF]

### 14.3 Principles

| Slide principle | Meaning [U2 s50] |
|---|---|
| **Single responsibility** | one business capability per service |
| **Independent deployment** | release without coordinating with other teams |
| **Own your data** | no shared tables |
| **Smart endpoints** | logic in services, simple pipes |
| **Design for failure** | timeouts, retries, circuit breakers |
| **Decentralise** | teams choose their tools |
| **Automate** | CI/CD, infrastructure as code |
| **Observable** | logs, metrics, traces |

**Lewis and Fowler's nine characteristics** [MF]:
1. **Componentization via services:** a **component** is independently replaceable and upgradeable. A **library** is linked in and called **in memory**; a **service** is an **out-of-process** component called by **web request or RPC**. The main reason for services is **independent deployment**; remote calls cost more, so APIs must be **coarser-grained**.
2. **Organized around business capabilities:** **cross-functional teams** own a full stack for one business area, not one technology layer.
3. **Products not projects:** a team owns a product for its whole life ("**you build, you run it**", Amazon).
4. **Smart endpoints and dumb pipes:** services hold the logic and use simple RESTish protocols or a light message bus, not a smart ESB.
5. **Decentralized governance:** "the right tool for the job".
6. **Decentralized data management:** **each service manages its own database** (**polyglot persistence**); **distributed transactions are avoided** in favour of **eventual consistency with compensating operations**.
7. **Infrastructure automation:** continuous delivery, automated tests and deployment.
8. **Design for failure:** services must tolerate the failure of other services; clients **degrade gracefully** (Netflix Simian Army).
9. **Evolutionary design:** services are often **replaced, not evolved**; "drive modularity through the pattern of change".

| Benefits | Costs | Distributed monolith (anti-pattern) |
|---|---|---|
| independent scaling | network latency and failures | services must deploy together |
| fault isolation | distributed data consistency | shared database |
| technology freedom | operational complexity | chatty synchronous calls |
| faster, smaller releases | testing across services | the worst of both worlds |

[U2 s51]

### 14.4 Service decomposition

| Strategy | How [U2 s52-53; MF] |
|---|---|
| **By business capability** | identify what the business does (sales, inventory, billing); each capability becomes a service. Capabilities change slowly, so the services are **stable**, and teams align to business outcomes. **Avoid decomposing by technical layer** (UI, DB) |
| **By subdomain (DDD)** | domain-driven design splits the problem space into **core, supporting and generic subdomains**. A **bounded context** is a boundary where one model and language apply; the same word ("Customer") can mean different things in different contexts. **A service boundary usually follows a bounded context.** A **context map** defines the relations between contexts: upstream/downstream, shared kernel, anti-corruption layer |
| **By change** | things that **change together belong in one service**; if two services always change together, merge them |

- **Conway's law (1968):** an organization "will produce a design whose structure is a copy of the organization's communication structure". Teams by layer give layered systems; teams by capability give capability services. [MF]
- **Size:** no fixed rule; Amazon's **"two-pizza team"** (about a dozen people) is the largest reported. [MF]
- **Risk:** boundaries are hard to get right; **refactoring across service boundaries is harder** than in-process; one approach is to **start with a monolith and split later**. [MF]

```
PROBLEM 14.1   (decompose an e-commerce monolith)               [U2 s52, s54]
Monolith shop.war: catalog, cart, orders, payments, inventory, shipping, customer.

Step 1   list the business capabilities
         → Catalog, Cart, Orders, Payments, Inventory, Shipping (and Customer)
Step 2   one service per capability, each with its OWN database
Step 3   define the interactions
         → Orders calls Payments and Inventory (synchronous request)
         → Shipping reacts to the OrderPaid EVENT (asynchronous)
Step 4   choose what to extract first
         → the most volatile or scalability-critical capability
Answer   6-7 services split by capability, not by layer; data is private to
         each service; cross-service work uses calls and events
```

### 14.5 Data management: database per service

- Each service **owns its data**; others access it **only through its API**. This enables **independent schema changes and scaling**, and **polyglot persistence** (the best store per service). [U2 s55]
- **No ACID transaction across services:** use **sagas** (Sec. 13.5).
- **Cross-service queries:** **API composition** or **CQRS** views.
- **Trade-off:** autonomy is bought with **eventual consistency and duplicated data**. [U2 s55]

### 14.6 API gateway and service discovery

An **API gateway** is the single entry point for clients (web, mobile, partners). It does **routing, authentication, rate limiting, aggregation and TLS termination**. **Backend-for-frontend (BFF):** one gateway per client type shapes responses for that client. **Do not put business logic in the gateway.** [U2 s56]

| Client-side discovery | Server-side discovery |
|---|---|
| the client queries the registry and load-balances itself | the client calls a router; the router queries the registry |
| e.g. Eureka + Ribbon | e.g. Kubernetes Service, AWS ALB |

[U2 s57] Instances **self-register**, or the platform registers them (Kubernetes does). **Health checks** remove unhealthy instances. Registries: **Consul, etcd, Eureka, Kubernetes DNS**. Config stays external (12-factor). This answers Fallacy 5 (topology changes).

### 14.7 Resilience: timeouts, retries, circuit breakers, bulkheads

```
Retry policy                                                    [U2 s58]
→ every remote call needs a TIMEOUT
→ retry only IDEMPOTENT operations
→ exponential backoff: wait 1 s, 2 s, 4 s, 8 s   (wait = base × 2^attempt)
→ add random JITTER to avoid retry storms
→ cap the retries, then fail fast
```

![Fig 14.1 - Circuit breaker and bulkhead](img/cndc_u2_s59.png)
*Fig. 14.1 - Circuit breaker states and the bulkhead idea. Source: slide [U2 s59].*

**How to read it:** the breaker starts **CLOSED** (calls pass). When failures exceed a limit it goes **OPEN**: calls **fail fast** without reaching the failing service, which gets time to recover. After a wait it goes **HALF-OPEN** and lets a trial call through; if the trial succeeds it **closes** again. A **bulkhead** gives each dependency its own thread or connection pool, so **one slow service cannot exhaust all resources**. [U2 s59]

| | Monolith | Microservices |
|---|---|---|
| unit of deploy | one executable | many independent services |
| change | whole app rebuilt and redeployed | one service redeployed |
| scaling | whole app | only the service under load |
| data | one shared database | each service owns its data |
| calls | in-memory function calls | remote calls (the eight fallacies apply) |
| consistency | local ACID transactions | eventual consistency, sagas |
| failure | one process | partial failure; design for failure |

[MF; U2 s47-59]

```
SCENARIO 14.1   (the payment service is slow)                   [U2 s55-s59; MF]
In an e-commerce microservice system, Payments starts taking 30 s per call;
Orders threads pile up and the whole site slows down.

→ every call to Payments needs a TIMEOUT
→ retries only if the charge is IDEMPOTENT (idempotency key), with exponential
  backoff and jitter, so retries do not double-charge or flood Payments
→ a CIRCUIT BREAKER opens after repeated failures: Orders fails fast ("payment
  pending") instead of waiting
→ a BULKHEAD (separate connection pool for Payments) keeps catalog and cart
  working
→ longer term: Orders publishes OrderPlaced; Payments consumes it from a queue,
  and a SAGA cancels the order if the payment fails
```

---

## 15. Inter-Service Communication

> **Key idea:** services talk synchronously (REST, gRPC: the caller waits) or asynchronously (message queues: the caller does not wait). Every remote call meets the eight fallacies.

### 15.1 REST

Resources by URI, uniform HTTP verbs, self-descriptive messages, stateless, usually **JSON over HTTP**; simple, cacheable, testable from a browser (Sec. 11.4). [H p.273-275; U2 s28-29]

### 15.2 gRPC

In gRPC, "a client application can directly call a method on a server application on a different machine **as if it were a local object**". It is built around a **service definition** that lists methods with their parameters and return types. The **server** implements the methods and runs a gRPC server; the **client** has a local **stub** with the same methods. gRPC works **across languages** (a Java server with Go or Python clients). [GR]

**Protocol Buffers** are the default **IDL** "for describing both the service interface and the structure of the payload messages", and the **message interchange format**. A message is "a small logical record of information containing a series of name-value pairs called fields", defined in a `.proto` file; **protoc** generates the data-access classes. Recommended version: **proto3**. [GR]

```proto
// .proto example [GR]
message Person {
  string name = 1;
  int32 id = 2;
  bool has_ponycopter = 3;
}

// The greeter service definition.
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}
```

| Kind | Behaviour | Signature |
|---|---|---|
| **Unary** | one request, one response, "just like a normal function call" | `rpc SayHello(HelloRequest) returns (HelloResponse);` |
| **Server streaming** | one request; the client reads a **stream** of replies, in order | `rpc LotsOfReplies(HelloRequest) returns (stream HelloResponse);` |
| **Client streaming** | the client writes a stream, then waits for one response | `rpc LotsOfGreetings(stream HelloRequest) returns (HelloResponse);` |
| **Bidirectional streaming** | both sides send streams; the two streams are **independent** | `rpc BidiHello(stream HelloRequest) returns (stream HelloResponse);` |

[GR]

**Core concepts** [GR]:
- **Synchronous vs asynchronous:** blocking calls are "the closest approximation to the abstraction of a procedure call"; non-blocking calls are also offered.
- **Deadlines/timeouts:** the client sets how long it waits; if exceeded, the RPC ends with **DEADLINE_EXCEEDED**.
- **Cancellation:** client or server can cancel at any time; **"changes made before a cancellation are not rolled back"**.
- **Metadata:** key-value pairs about a call (e.g. authentication).
- **Channel:** "provides a connection to a gRPC server on a specified host and port"; used to create a stub.

### 15.3 Message queues

The sender puts a message on a **queue or topic**, and brokers route it (Sec. 12). Benefits: **time-decoupled delivery**, **load balancing** across workers, buffering of load spikes, **fault tolerance**. Standards: **JMS (API), AMQP (wire protocol)**. Assume **at-least-once** delivery and make consumers **idempotent**. [H p.290-291; U2 s33-40, s77]

### 15.4 Choosing a style

| | REST | gRPC | Message queue / pub-sub |
|---|---|---|---|
| pattern | synchronous request-response | synchronous or asynchronous RPC, with streaming | **asynchronous** |
| contract | URIs + HTTP verbs | `.proto` service definition (IDL) | message format + queue/topic name |
| payload | text (JSON, XML) | **binary** Protocol Buffers | any |
| coupling | caller waits for callee | caller waits (unless async) | **producer and consumer decoupled in time** |
| good for | public APIs, browsers | internal service-to-service, streams | events, background work, load levelling |

[H p.273-291; GR; SL s89, s92]

---

## 16. Serverless Computing and FaaS

> **Key idea:** you upload only a function; the provider runs, scales (down to zero) and bills it per invocation. You trade control and start-up latency for zero server management.

### 16.1 From IaaS to FaaS

| Model | You manage | Provider manages | Billing unit |
|---|---|---|---|
| IaaS (VMs) | OS, runtime, app | hardware | VM hour |
| PaaS | app and data | OS, runtime | instance hour |
| Containers / CaaS | image, app | orchestration, nodes | container time |
| **FaaS** | **function code** | **everything else** | **per invocation** |

[U2 s60]

### 16.2 Definitions

**Serverless computing** "refers to the concept of building and running applications that do not require server management". It **does not mean there are no servers**: the provider runs them. [CN]

| | FaaS | BaaS |
|---|---|---|
| what | run **short functions in response to events**; the provider scales and bills **per execution** | managed **backend services via API**: auth, databases, storage, queues |
| examples | AWS Lambda, Azure Functions, Google Cloud Functions | Firebase, DynamoDB, S3, Cognito |

[U2 s61; CN] **Serverless = FaaS + BaaS.** Key traits: **no server management**, **automatic elastic scaling (including to zero)**, **pay only for use**, **event-driven**. FaaS is "the most granular 'pay-as-you-go' computing model"; functions are **stateless and ephemeral**. [U2 s61; CN]

### 16.3 FaaS model and lifecycle

![Fig 16.1 - FaaS lifecycle](img/cndc_u2_s62.png)
*Fig. 16.1 - Cold start and warm start of a function. Source: slide [U2 s62].*

**How to read it:** top row, a **cold start**: an event arrives, the platform allocates a container, loads the code and runtime, initializes the handler, then executes it; the extra steps add latency (tens of ms to seconds). Bottom row, a **warm start**: the event reuses a live container and goes straight to the handler. Idle containers are reclaimed after a period; local disk and memory are **temporary**, so handlers must be **stateless**. [U2 s62]

| Trigger | Example [U2 s63] |
|---|---|
| HTTP | API Gateway request |
| storage | object uploaded to S3 |
| queue | SQS message |
| stream | Kafka or Kinesis record |
| timer | cron schedule |
| database | table change |

```python
# Handler signature (event, context): keep it stateless   [U2 s63]
def handler(event, context):
    # event: S3 upload notification
    rec = event["Records"][0]
    key = rec["s3"]["object"]["key"]
    thumb = make_thumbnail(key)
    return {"status": "ok", "thumb": thumb}
```

**CNCF processing model** [CN]:
- **Event sources** trigger or stream events into one or more **function instances**; a **FaaS controller** deploys, controls and monitors the instances and sources; **platform services (BaaS)** support them.
- **Trigger** = a request to execute a function; **invocation** = the act of executing it.
- **Lifecycle:** code + specification → **builder** makes an artifact (binary, package or container image) → the controller **deploys** it and scales instances by event load. **Publish** makes an **immutable version**; **aliases** ("beta", "production") route traffic, e.g. **90% stable, 10% beta (canary update)**.
- **Invocation types:** synchronous request/reply; **asynchronous message queue (pub/sub)**; message/record streams; batch jobs.
- **Function definition:** **execution timeout**, CPU and memory, **dead letter queue**, execution semantics (**at least once, at most once, exactly once**).

**Cold starts, scaling and limits** [U2 s64]: the cold start depends on the runtime, package size and VPC setup; mitigate with **smaller packages, provisioned concurrency, keep-warm**. Scale-out is automatic: **one instance per concurrent request**. Limits: execution time (for example **15 minutes**), memory, payload size; quotas change, so check the current platform documentation.

| Platform | Languages | Notable features | Type |
|---|---|---|---|
| AWS Lambda | many, custom runtimes | deep AWS integration | proprietary |
| Azure Functions | C#, JS, Python, Java | Durable Functions workflows | proprietary |
| Google Cloud Functions | Node, Python, Go, Java | Eventarc, Cloud Run base | proprietary |
| OpenFaaS / Knative | container based | runs on Kubernetes | open source |

[U2 s65]

### 16.4 When to use it

| Patterns | Good fit | Poor fit |
|---|---|---|
| function per endpoint | spiky, unpredictable load | long-running jobs |
| fan-out / fan-in | event processing | latency-critical, always hot |
| event pipeline | image and file processing | heavy state in memory |
| backend for frontend | scheduled jobs | predictable high load (VMs are cheaper) |
| Step Functions workflow | prototypes and APIs | specialised hardware |

[U2 s66] CNCF adds: a good fit is **asynchronous, concurrent, easy to parallelize, infrequent or sporadic, stateless and highly dynamic** work, e.g. multimedia processing, database change capture, IoT sensor messages, stream processing, chat bots, mobile backends, CI pipelines. [CN]

| Benefits | Drawbacks |
|---|---|
| no server operations | **cold starts** |
| scales to zero; no charge when idle | **vendor lock-in**, lack of standardization |
| fine-grained billing | execution limits; hard local testing and debugging |

[U2 s67; CN]

```
PROBLEM 16.1   (serverless cost)                                [U2 s67]
Approximate list prices: requests $0.20 per million; compute $0.0000166667 per GB-second.
A function runs 3 million times a month, 200 ms each, with 512 MB memory.

Step 1   GB-seconds = invocations × duration (s) × memory (GB)
                    = 3,000,000 × 0.2 × 0.5 = 300,000 GB-s
Step 2   compute    = 300,000 × 0.0000166667 = $5.00
Step 3   requests   = 3 (million) × $0.20 = $0.60
Answer   about $5.60 per month (prices are approximate; recheck current pricing)
```

| | Container orchestration (CaaS) | PaaS | Serverless (FaaS) |
|---|---|---|---|
| examples | Kubernetes, Docker Swarm, Mesos | Cloud Foundry, OpenShift, Heroku | AWS Lambda, Azure Functions |
| control | most | less (no OS control) | least |
| ops burden | **more**: OS patches, load balancing, scaling, monitoring | the platform does most | **"lowest requirement for infrastructure management"** |
| weakness | longer start-up | vendor lock-in | cold starts, debugging, lock-in |

[CN]

| Aspect | SOA | Microservices | Serverless |
|---|---|---|---|
| unit | enterprise service | small service | function |
| integration | ESB, SOAP | REST, gRPC, events | event triggers |
| deployment | app server | container | provider managed |
| scaling | per service | per service | per invocation |
| ops burden | high | medium-high | low |
| best for | enterprise integration | large evolving systems | event-driven, spiky load |

[U2 s76]

```
SCENARIO 16.1   (is serverless the right fit?)                  [U2 s60-s67; CN]
(a) Make a thumbnail each time a user uploads a photo; uploads are spiky.
(b) Transcode live video for 8 hours a day at a steady, high load.
(c) A nightly report job that runs for 3 minutes.

(a) event-driven, short, stateless, spiky → FaaS triggered by the storage event
(b) long-running, predictable high load, needs warm state → containers or VMs
    (cheaper and no execution time limit)
(c) scheduled, short → FaaS with a timer (cron) trigger
```

---

## 17. Cloud Programming Models: Parallel and Distributed Paradigms

> **Key idea:** a programming paradigm such as MapReduce lets the programmer write two small functions while the framework handles splitting, scheduling, communication and failures across thousands of machines.

### 17.1 Why parallel and distributed programming

Data and compute needs exceed a single machine. **Parallel:** multiple processors, shared memory or tightly coupled. **Distributed:** independent machines communicating over a network. Goals: **speedup, scalability, fault tolerance**; clouds offer elastic resources to exploit parallelism. [U2 s68]

```
Metrics                                                         [U2 s68, s74]
Speedup        S = T1 / Tp            T1 = time on 1 processor, Tp = time on p processors
Efficiency     E = S / p
Scalability    how S grows with p
Amdahl's law   S(p) = 1 / ((1 − f) + f / p)      f = parallelizable fraction
               limit as p → ∞:  1 / (1 − f)
```

| Symbol | Meaning |
|---|---|
| p | number of processors |
| f | fraction of the work that can run in parallel |
| 1 − f | serial fraction: it caps the speedup |

![Fig 17.1 - Amdahl's law](img/cndc_u2_s74.png)
*Fig. 17.1 - Amdahl speedup against processors for f = 0.5, 0.9, 0.99. Source: slide [U2 s74].*

**How to read it:** the x-axis doubles the processors from 1 to 128. With f = 0.5 the curve flattens near 2; with f = 0.9 it approaches 10; only with f = 0.99 does it keep climbing (about 56 at p = 128). The serial part, not the processor count, limits the speedup.

```
PROBLEM 17.1   (Amdahl's law)                                   [U2 s74]
f = 0.9.

→ p = 10:    S = 1 / (0.1 + 0.9/10)  = 1 / 0.19  = 5.26
→ p = 100:   S = 1 / (0.1 + 0.9/100) = 1 / 0.109 = 9.17
→ p → ∞:     S = 1 / 0.1 = 10
→ efficiency at p = 10:  E = 5.26 / 10 = 0.53
Answer   reduce the serial part, not just add nodes
```

| Model of parallelism | Idea | Example [U2 s69] |
|---|---|---|
| **data parallelism** | same operation on different data chunks | map over a dataset |
| **task parallelism** | different tasks run concurrently | independent services |
| **pipeline** | stages process a stream, each in parallel | ETL pipeline |

Choose by dependency structure: independent data suggests data parallelism; a staged flow suggests a pipeline. [U2 s69]

| Aspect | Shared memory | Message passing |
|---|---|---|
| communication | read/write shared variables | explicit send/receive |
| synchronization | locks, semaphores, barriers | implicit in messages |
| scalability | single machine, limited | clusters, thousands of nodes |
| examples | OpenMP, threads | MPI, actors, RPC |
| pitfalls | race conditions, deadlock | message overhead, deadlock |

[U2 s70]

### 17.2 System issues and the need for paradigms

A **parallel and distributed program** is a parallel program running on a distributed computing system. **Users gain lower response time; the system gains throughput and utilization.** [H p.343-344]

| System issue | Meaning [H p.344] |
|---|---|
| **partitioning** | **computation partitioning** (split the program into concurrent tasks) and **data partitioning** (split the input or intermediate data) |
| **mapping** | assign the parts to workers (the **resource allocator**) |
| **synchronization** | prevent **race conditions** and manage **data dependency** |
| **communication** | send intermediate data to workers |
| **scheduling** | when tasks outnumber workers, the **scheduler** picks the next task by a **policy** |

Handling this data flow by hand is slow and needs special skill, so **paradigms hide the data flow** behind an abstraction. Goals: (1) **programmer productivity**, (2) **shorter time to market**, (3) **efficient use of resources**, (4) **higher throughput**, (5) **higher abstraction**. Examples: **MapReduce, Hadoop, Dryad**; their **loose coupling** suits VMs and gives better fault tolerance and scalability. [H p.344-345]

### 17.3 MapReduce

**MapReduce** (Dean and Ghemawat, Google, 2004) is a framework for parallel and distributed computing on **large data sets**. The user writes only **two functions, Map and Reduce**; the framework **hides partitioning, mapping, synchronization, communication, scheduling and failure recovery**. The user fills a **Spec** object (input/output files, tuning parameters, function names) and calls **MapReduce(Spec, &Results)**. [H p.345-346; U2 s71]

![Fig 17.2 - MapReduce framework](img/cndc_h6_1.png)
*Fig. 17.2 - The MapReduce framework. Source: Hwang Fig. 6.1, p.345.*

**How to read it:** the user program supplies Map and Reduce; the framework splits the input among map workers, sorts and groups their output, and feeds each group to a reduce worker that writes the output files.

```
Logical data flow                                               [H p.346-348; U2 s71]
Map:     (key1, val1)       → List(key2, val2)     zero or more intermediate pairs
Shuffle: sort and group by key → (key2, List(val2))
Reduce:  (key2, List(val2)) → List(val2)
```

```
PROBLEM 17.2   (word count)                                     [H p.347-348, Fig. 6.3]
Line 1: "most people ignore most poetry"
Line 2: "most poetry ignores most people"

→ Map:     each word → (word, 1)
           (most,1) (people,1) (ignore,1) (most,1) (poetry,1)
           (most,1) (poetry,1) (ignores,1) (most,1) (people,1)
→ Sort:    pairs ordered by key
→ Group:   (ignore,[1]) (ignores,[1]) (most,[1,1,1,1]) (people,[1,1]) (poetry,[1,1])
→ Reduce:  sum each list
Answer   (ignore,1) (ignores,1) (most,4) (people,2) (poetry,2)

Slide version [U2 s72]: "to be or" / "not to be" → to:2, be:2, or:1, not:1
  def map(line):            for w in line.split(): emit(w, 1)
  def reduce(word, counts): emit(word, sum(counts))
```

![Fig 17.3 - Word-count data flow](img/cndc_h6_3.png)
*Fig. 17.3 - MapReduce data flow for word count. Source: Hwang Fig. 6.3, p.347.*

**How to read it:** the two input lines go to two map workers; their (word, 1) pairs are sorted, then grouped by word; the reducers add the 1s and output each word with its count.

**Strategy for MapReduce design questions:** after grouping, **each key is unique**, so **first choose the key**; the intermediate value follows. [H p.348]

| Problem | Unique key | Intermediate value |
|---|---|---|
| count each word | the word | 1 per occurrence |
| count words of the same size | the word (book's answer) | size of the word |
| count anagrams | **alphabetically sorted letters** (e.g. "listen" → "eilnst") | 1 per occurrence |

[H p.348]

> **Trap:** for "count words of the same size" the book prints key = word, value = size. To count words per size, the grouping key must be the **size** (key = word length, value = 1). Give the correct key and mention the book's version.

**Actual data and control flow (11 steps)** [H p.348-351]:
1. **Data partitioning:** split the input (in GFS) into **M pieces = M map tasks**.
2. **Computation partitioning:** implicit; the library **forks copies** of the user program.
3. **Master and workers:** one copy is the **master**; it assigns map and reduce tasks to **idle workers**.
4. **Read input:** each map worker reads its **input split**.
5. **Map function:** produces intermediate pairs.
6. **Combiner (optional):** runs the Reduce code **locally on each map worker** to **cut network traffic**.
7. **Partitioning function:** splits each map worker's output into **R regions** (R = reduce tasks), so that **identical keys go to the same region**, e.g. **Hash(key) mod R**.
8. **Synchronization:** reduce workers start only **when all map tasks finish**.
9. **Communication:** reduce worker i reads **region i of all map workers** by RPC: **all-to-all communication, a major bottleneck**.
10. **Sorting and grouping** on the reduce worker, by key.
11. **Reduce function** for each unique key; output to files.

![Fig 17.4 - Partitioning function](img/cndc_h6_4.png)
*Fig. 17.4 - The partitioning function links map workers to reduce workers. Source: Hwang Fig. 6.4, p.350.*

**How to read it:** each map worker splits its output into R regions with the partitioning function; reduce worker i collects region i from **every** map worker, which makes the all-to-all shuffle.

- **Compute-data affinity:** Google MapReduce runs on **GFS**, which stores files as **64 MB blocks**; the framework **sends the Map program to the nodes that hold the data**: "sending computation toward data rather than sending data toward computation". [H p.351]
- **Iterative MapReduce (Twister):** MapReduce communicates through **files** and sends full data each iteration; MPI sends only the **δ (change)**. Twister **streams data between steps without disk**, keeps **long-running processes**, separates **static data** from **dynamic δ data**; about **20× faster than Hadoop** on PageRank, with poorer fault tolerance. [H p.351-355]

### 17.4 Hadoop and beyond

**Hadoop** = Apache's open-source **Java** MapReduce on **HDFS** (instead of GFS). Two layers: the **MapReduce engine** (computation) over **HDFS** (storage). [H p.355]

![Fig 17.5 - HDFS and MapReduce in Hadoop](img/cndc_h6_11.png)
*Fig. 17.5 - HDFS and the MapReduce engine in Hadoop. Source: Hwang Fig. 6.11, p.357.*

**How to read it:** the top layer is the MapReduce engine (one JobTracker, many TaskTrackers); the bottom layer is HDFS (one NameNode, many DataNodes). Each worker node runs both a TaskTracker and a DataNode, so tasks can run where their data is.

**HDFS** [H p.355-357]:
- **Master/slave:** one **NameNode** (metadata, namespace, block-to-DataNode map) and many **DataNodes** (store and serve blocks). Files are split into **64 MB blocks**.
- **Fault tolerance:** **block replication** (default factor **3**); **replica placement**: one copy on the original node, one on another node **in the same rack**, one on a node **in a different rack**; **Heartbeat** (node alive) and **Blockreport** (list of blocks) messages to the NameNode.
- **High throughput over low latency:** built for **batch**; large blocks mean less metadata and fast streaming reads. **Security was not supported.**
- **Read:** the client asks the NameNode for block locations, then reads each block from the **closest DataNode**.
- **Write:** the client asks the NameNode to create the file → blocks go to a **data queue** → a **data streamer** gets a DataNode list → the block goes to the first DataNode, which **forwards it in a pipeline** until all replicas exist.

**MapReduce engine** [H p.357-359]: one **JobTracker** (master) and many **TaskTrackers**; each TaskTracker has **slots = N CPUs × M threads**; **one map task per data block**. Running a job: (1) **submission**: job ID, input splits, JAR and config copied, `submitJob()` (started by `runJob(conf)`); (2) **task assignment**: one map task per split, placed for **data locality**; reduce tasks placed without locality; (3) **execution** in a JVM; (4) **heartbeats** report that each TaskTracker is alive and free.

| System | Idea | Note [U2 s73] |
|---|---|---|
| Hadoop (HDFS + MapReduce) | disk-based batch on commodity nodes | fault tolerant, high latency |
| Spark | in-memory DAG of transformations | faster iterative jobs |
| Flink / Kafka Streams | stream processing | low-latency events |
| Pregel / GraphX | graph-parallel model | iterative graph algorithms |
| dataflow engines | general operator graphs | replace multi-job MapReduce chains |

**Dryad (Microsoft)** [Brief]: a job is a **DAG** (vertices = programs, edges = data channels), so the data flow is arbitrary, unlike the fixed MapReduce flow; **DryadLINQ** compiles LINQ queries to Dryad. **Sawzall** and **Pig Latin** are high-level languages on MapReduce. [H p.359-367]

| Environment | Model | Use [U2 s75] |
|---|---|---|
| Google App Engine | PaaS, auto-scaling web apps | stateless web services |
| AWS (EMR, Lambda, Batch) | managed Hadoop/Spark, FaaS, batch | data and event processing |
| Microsoft Azure | web/worker roles, Functions, HDInsight | enterprise apps |
| Aneka | .NET PaaS: thread, task, MapReduce models | academic and enterprise grids |
| GPU clouds | CUDA instances | ML and HPC |

---

# CIE Practice Paper

**Max marks 50 · Answer all questions.** Full answers are in the sections named.

| Q | Question | Marks | See |
|---|---|---|---|
| 1a | Distinguish centralized, parallel, distributed and cloud computing. Compare HPC and HTC. | 5 | Sec. 1.2-1.3 |
| 1b | Draw the three VM architectures and list the four VM primitive operations. | 5 | Sec. 2.4 |
| 2a | Draw the cloud stack and explain IaaS, PaaS and SaaS with examples. Explain the four deployment models. | 6 | Sec. 5 |
| 2b | List the eight fallacies with one mitigation each. | 4 | Sec. 8 |
| 3a | State and prove the CAP theorem. Compare CP and AP systems. | 6 | Sec. 9.3-9.4 |
| 3b | N = 5. Are (W = 3, R = 3) and (W = 2, R = 2) consistent? What failures does each tolerate? | 4 | Sec. 9.5 |
| 4a | Explain SOA roles, SOAP, WSDL and UDDI. Compare SOAP and REST. | 5 | Sec. 11 |
| 4b | Compare point-to-point queues with publish/subscribe, and queue-style with log-based brokers. | 5 | Sec. 12 |
| 5a | Explain microservice principles and decomposition by business capability with the e-commerce example. Explain the circuit breaker. | 6 | Sec. 14 |
| 5b | Explain the MapReduce word count for "most people ignore most poetry / most poetry ignores most people". Compute the Amdahl speedup for f = 0.9 at p = 10 and p = 100. | 4 | Sec. 17 |

```
Answer key (short)
3b   (3,3): 6 > 5 consistent, tolerates 2 failures;  (2,2): 4 ≤ 5 not consistent
5b   most 4, people 2, poetry 2, ignore 1, ignores 1;   S = 5.26 and 9.17
```

---

# Revision Appendix

## A. Formula and number sheet

```
HPC vs HTC         speed (flops) vs tasks per unit time
DoP                BLP → ILP → DLP → TLP → JLP
Niagara II         8 cores × 8 threads = 64
VM utilization     5-15% → 60-80% (VMware claim)
Data center cost   IT 30%, chiller 33%, UPS 18%, CRAC 9%, other 7%
EC2 SLA            < 99.95% annual uptime → 10% service credit
Energy (HP)        100 racks: 1.3 MW + 1.3 MW cooling ≈ USD 2.6 million / year
Quorum             R + W > N → reads see the latest write;  tolerate N − W, N − R
PACELC             if P: A or C;  else: L or C
Retry backoff      1 s, 2 s, 4 s, 8 s + jitter; retry only idempotent calls
Serverless cost    GB-s = invocations × seconds × GB;  3M × 0.2 × 0.5 = 300,000 → $5.00 + $0.60
Speedup            S = T1/Tp;  E = S/p
Amdahl             S(p) = 1/((1 − f) + f/p);  limit 1/(1 − f);  f = 0.9: 5.26, 9.17, 10
MapReduce          Map (k1,v1) → List(k2,v2);  Reduce (k2, List(v2)) → List(v2)
Partition          Hash(key) mod R
HDFS               64 MB blocks; replication 3 (node, same rack, other rack)
Hadoop slots       N CPUs × M threads
```

## B. Key terms

| Term | One-line meaning |
|---|---|
| HTC | high-throughput computing: many tasks per unit time |
| SSI | single-system image: a cluster seen as one machine |
| Hypervisor (VMM) | software that runs VMs on hardware |
| Live migration | moving a running VM without disconnecting clients |
| Utility computing | pay-as-you-go computing, like electricity |
| Elasticity | provision when load rises, release when it falls |
| Cloud-bursting | renting public capacity for load spikes |
| VIM | virtual infrastructure manager: the "cloud OS" |
| Fallacy | plausible but false assumption about the network |
| CAP | during a partition: consistency or availability |
| Quorum | R + W > N for consistent reads |
| 12-factor app | twelve rules for cloud-ready services |
| SOA | systems built from loosely coupled services with contracts |
| WSDL / UDDI | service contract / service registry |
| REST | stateless resources with uniform HTTP verbs |
| Idempotent | repeating the call gives the same result |
| ESB | central bus for routing, transformation, bridging |
| MOM | middleware that stores and forwards messages |
| Pub/sub | publisher sends to a topic; every subscriber gets it |
| Kafka offset | a consumer group's position in a partition log |
| Event vs command | fact that happened (many receivers) / request (one receiver) |
| Orchestration / choreography | central controller / services react to events |
| Saga | local commits + compensating actions instead of 2PC |
| Microservice | small, independently deployable service owning its data |
| Bounded context | boundary where one domain model applies |
| API gateway / BFF | single entry point / one gateway per client type |
| Circuit breaker | stop calling a failing service; closed → open → half-open |
| Bulkhead | separate resource pools per dependency |
| gRPC | RPC with Protocol Buffers and streaming |
| FaaS / BaaS | event-triggered functions / managed backend APIs |
| Cold start | first invocation must create a container |
| Amdahl's law | the serial fraction caps the speedup |
| MapReduce | map → shuffle (sort, group) → reduce |
| Combiner | local reduce on a map worker to cut traffic |
| NameNode / DataNode | HDFS metadata server / block storage server |

## C. Figure index

| Fig. | File | Topic | Source |
|---|---|---|---|
| 1.1 | `img/cndc_h1_1.png` | trend toward cloud computing | Hwang Fig. 1.1 |
| 2.1 | `img/cndc_h1_6.png` | five micro-architectures | Hwang Fig. 1.6 |
| 2.2 | `img/cndc_h1_11.png` | LAN, SAN, NAS | Hwang Fig. 1.11 |
| 2.3 | `img/cndc_h1_12.png` | VM architectures | Hwang Fig. 1.12 |
| 2.4 | `img/cndc_h1_13.png` | VM operations | Hwang Fig. 1.13 |
| 3.1 | `img/cndc_h1_15.png` | server cluster | Hwang Fig. 1.15 |
| 3.2 | `img/cndc_h1_16.png` | computational grid | Hwang Fig. 1.16 |
| 3.3 | `img/cndc_h1_17.png` | P2P overlay | Hwang Fig. 1.17 |
| 3.4 | `img/cndc_h1_18.png` | Internet cloud | Hwang Fig. 1.18 |
| 3.5 | `img/cndc_h1_19.png` | service models | Hwang Fig. 1.19 |
| 3.6 | `img/cndc_h1_21.png` | evolution of SOA | Hwang Fig. 1.21 |
| 4.1 | `img/cndc_b1_1.png` | convergence of technologies | Buyya Fig. 1.1 |
| 5.1 | `img/cndc_b1_3.png` | cloud stack | Buyya Fig. 1.3 |
| 5.2 | `img/cndc_b1_4.png` | types of clouds | Buyya Fig. 1.4 |
| 9.1 | `img/cndc_s95.png` | CAP partition argument | SL s95 |
| 9.2 | `img/cndc_s96.png` | CP vs AP | SL s96 |
| 9.3 | `img/cndc_s98.png` | consistency and quorums | SL s98 |
| 10.1 | `img/cndc_s101.png` | cloud-native building blocks | SL s101 |
| 11.1 | `img/cndc_h5_2.png` | web service roles | Hwang Fig. 5.2 |
| 11.2 | `img/cndc_h5_3.png` | WS-I stack | Hwang Fig. 5.3 |
| 11.3 | `img/cndc_h5_1.png` | REST interaction | Hwang Fig. 5.1 |
| 11.4 | `img/cndc_h5_4.png` | three-tier system | Hwang Fig. 5.4 |
| 12.1 | `img/cndc_h5_6.png` | message bus | Hwang Fig. 5.6 |
| 12.2 | `img/cndc_u2_s39.png` | Kafka partitions and offsets | U2 s39 |
| 13.1 | `img/cndc_u2_s43.png` | orchestration vs choreography | U2 s43 |
| 13.2 | `img/cndc_u2_s46.png` | saga | U2 s46 |
| 14.1 | `img/cndc_u2_s59.png` | circuit breaker, bulkhead | U2 s59 |
| 16.1 | `img/cndc_u2_s62.png` | FaaS cold and warm start | U2 s62 |
| 17.1 | `img/cndc_u2_s74.png` | Amdahl's law | U2 s74 |
| 17.2 | `img/cndc_h6_1.png` | MapReduce framework | Hwang Fig. 6.1 |
| 17.3 | `img/cndc_h6_3.png` | word-count data flow | Hwang Fig. 6.3 |
| 17.4 | `img/cndc_h6_4.png` | partitioning function | Hwang Fig. 6.4 |
| 17.5 | `img/cndc_h6_11.png` | HDFS and MapReduce in Hadoop | Hwang Fig. 6.11 |
