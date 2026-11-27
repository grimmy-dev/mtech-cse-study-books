# Advanced Cloud Native Systems and Distributed Computing - CIE 1 Study Book

**Scope:** Unit I and Unit II (complete).
**Course:** MCE314TA, 4 credits (3:1:0). Theory CIE: three tests of 50 marks (two regular, one improvement), best two reduced to 40. [Syllabus]
**Sources** (files in `resources/cloud_native_distributed_computing/` unless marked web):

| Tag | Source |
|---|---|
| [H p.N] | K. Hwang, G. C. Fox, J. Dongarra, *Distributed and Cloud Computing*, Morgan Kaufmann 2012 (prescribed ref. 1). Printed page = PDF page - 23. |
| [B p.N] | R. Buyya, J. Broberg, A. Goscinski (eds.), *Cloud Computing: Principles and Paradigms*, Wiley 2011 (prescribed ref. 2), Ch. 1 by Voorsluys, Broberg, Buyya. Printed page = PDF page - 28. |
| [SL sN] | Facilitator slides "ACNS Unit 1", slide N. |
| [MF] | J. Lewis, M. Fowler, "Microservices", martinfowler.com, 25 March 2014 (web, author's site). |
| [GR] | gRPC project docs, grpc.io: "Introduction to gRPC" and "Core concepts, architecture and lifecycle" (web, official). |
| [CN] | CNCF Serverless Working Group, *CNCF Serverless Whitepaper v1.0*, github.com/cncf/wg-serverless (web, official). |

Hwang and Buyya (2011-2012) do not cover microservices, gRPC or serverless. For these Unit II topics the book uses the three official web sources. Kleppmann and Davis (refs. 3, 4) are not in `resources/`. The eight fallacies, CAP and the 12-factor app come from the slides only. Figures are textbook figures or slide pages.

---

# Part I - Unit I: Distributed System Models and Cloud Computing Foundations

## 1. Scalable Computing over the Internet

### 1.1 Why distributed computing

For 60 years, computing changed in **machine architecture, OS platform, network connectivity and application workload**. A **parallel and distributed computing system** uses many computers to solve large-scale problems over the Internet, not one central computer. Thus distributed computing becomes **data-intensive and network-centric**. [H p.4]

Billions of Internet users need service at the same time. The Linpack benchmark for HPC is no longer the right measure. Clouds need **high-throughput computing (HTC)** systems. [H p.4]

**Platform evolution - five generations,** each 10 to 20 years, overlapping by about 10 years: [H p.4-5]

| Period | Platform |
|---|---|
| 1950-1970 | Mainframes (IBM 360, CDC 6400) |
| 1960-1980 | Minicomputers (DEC PDP 11, VAX) |
| 1970-1990 | Personal computers with VLSI microprocessors |
| 1980-2000 | Portable computers and pervasive devices |
| Since 1990 | HPC and HTC systems hidden in clusters, grids and Internet clouds |

![Hwang Fig. 1.1: trend toward parallel, distributed and cloud computing](img/cndc_h1_1.png)
*Fig. 1.1 [H p.5]: HPC branch (homogeneous nodes, centralized control) leads to clusters/MPPs; HTC branch (disparate nodes, distributed control) leads to P2P. Both lead to grids, then with SOA, virtualization and RFID/sensors to Web 2.0, Internet clouds and the IoT.*

### 1.2 HPC and HTC

On the **HPC side**, supercomputers (**massively parallel processors, MPPs**) are replaced by **clusters** of cooperative computers. A cluster is a set of **homogeneous** nodes, physically close. On the **HTC side**, **P2P networks** serve file sharing and content delivery. P2P, cloud and web service platforms focus on HTC. [H p.5]

HPC measures **raw speed** (Gflops in the early 1990s to Pflops in 2010). Fewer than 10% of users use supercomputers. HTC measures **throughput: the number of tasks completed per unit of time.** HTC must also fix **cost, energy, security and reliability.** The market shifts **from HPC to HTC.** [H p.5-6]

| Parameter | HPC | HTC |
|---|---|---|
| Workload | Large, complex, compute-intensive tasks that need much memory | Many small, independent tasks |
| Goal | Maximum speed for a large task | Maximum tasks completed per unit time |
| Resource management | Job schedulers and resource managers | Distributed resource management |
| Fault tolerance | Complex mechanisms against data loss | One task failure does not affect others |
| Applications | Engineering design, weather forecasting, drug discovery | Bioinformatics, research applications, web search |
[SL s8]

### 1.3 Computing paradigm distinctions

Three new paradigms appeared: **SOA** brought **Web 2.0** services; **virtualization** brought **Internet clouds**; **RFID, GPS and sensors** brought the **Internet of Things (IoT)**. [H p.6]

- **Centralized computing:** all resources (processors, memory, storage) are in **one physical system**, fully shared and **tightly coupled within one OS**. Many data centers and supercomputers are centralized. [H p.7]
- **Parallel computing:** processors are **tightly coupled with shared memory** or **loosely coupled with distributed memory**. Interprocessor communication uses **shared memory or message passing**. [H p.7]
- **Distributed computing:** **multiple autonomous computers, each with its own private memory**, communicate through a network. Information exchange uses **message passing** only. [H p.7]
- **Cloud computing:** an Internet cloud can be **centralized or distributed**. It applies parallel or distributed computing, or both. It is built with **physical or virtualized resources** over large data centers. Some authors call it a form of **utility computing or service computing.** [H p.7]
- **Ubiquitous computing:** pervasive devices at any place and time. **Internet computing** covers all paradigms over the Internet. [H p.7]

Distributed computing is the **opposite of centralized computing.** Parallel computing **overlaps** much with distributed computing. Cloud computing overlaps with all three. [H p.6-7]

**Design objectives** for future HPC and HTC systems: [H p.8]
- **Efficiency:** resource use with massive parallelism (HPC); job throughput, data access, storage and power efficiency (HTC).
- **Dependability:** reliability and self-management from chip to application, with **QoS** even under failure.
- **Adaptation in the programming model:** support billions of requests over massive data sets and virtualized resources.
- **Flexibility in application deployment:** run well in both HPC (science) and HTC (business) work.

### 1.4 Scalable computing trends

**Moore's law:** processor speed doubles every 18 months. **Gilder's law:** network bandwidth doubled each year. [H p.8]

**Degrees of parallelism (DoP),** from fine grain to coarse grain: [H p.9]
1. **Bit-level (BLP):** bit-serial to word-level (4, 8, 16, 32, 64 bit).
2. **Instruction-level (ILP):** many instructions at a time: pipelining, superscalar, VLIW, multithreading. Needs branch prediction, dynamic scheduling, speculation and compiler support.
3. **Data-level (DLP):** SIMD and vector machines. Needs more hardware and compiler support.
4. **Task-level (TLP):** multicore processors and chip multiprocessors (CMPs). Hard to program well.
5. **Job-level (JLP):** in distributed processing. **Coarse-grain parallelism is built on top of fine-grain parallelism.**

**Innovative applications:** HPC and HTC want **transparency** in data access, resource allocation, process location, concurrency, job replication and failure recovery. Example: banking needs **consistency of replicated transaction records**; transactions are 90% of the market for reliable banking systems. [H p.9-10]

**Utility computing** is a **business model in which customers receive computing resources from a paid service provider.** All grid and cloud platforms are utility providers. Cloud computing is a **broader** concept than utility computing. The utility paradigms share three attributes: **ubiquitous** (reliable, scalable), **autonomic** (self-organized, dynamic discovery) and **composable** (QoS, SLAs). [H p.10]

**Hype cycle (Gartner):** expectations rise from the **technology trigger** to the **peak of inflated expectations**, drop to the **trough of disillusionment**, climb the **slope of enlightenment** and reach the **plateau of productivity**. In August 2010 the cloud had just passed the peak, and it needed 2 to 5 more years to reach productivity. [H p.11]

### 1.5 IoT and cyber-physical systems

The **IoT** is the **networked interconnection of everyday objects, tools, devices or computers**, introduced at MIT in 1999. Each object carries RFID, a sensor or GPS. **IPv6 gives 2^128 addresses.** Each person may be surrounded by **1,000 to 5,000 objects**; the IoT must track **100 trillion objects**. Three patterns: **H2H** (human-to-human), **H2T** (human-to-thing), **T2T** (thing-to-thing). [H p.11-13]

A **cyber-physical system (CPS)** is the result of interaction between computational processes and the physical world. It merges the **"3C": computation, communication and control** into an intelligent **closed feedback system** between the physical and information worlds. **IoT** emphasizes networking among physical objects; **CPS** emphasizes **virtual reality (VR)** applications in the physical world. [H p.13]

---

## 2. Technologies for Network-Based Systems

### 2.1 Multicore CPUs and multithreading

Processor speed grew from **1 MIPS (VAX 780, 1978)** to **1,800 MIPS (Pentium 4, 2002)** and **22,000 MIPS (Sun Niagara 2, 2008)**. Clock rate rose from 10 MHz (Intel 286) to 4 GHz (Pentium 4), then stopped: **few chips run above 5 GHz because of heat and power limits.** Modern CPUs exploit **ILP and TLP**; GPUs exploit **DLP and TLP** with hundreds to thousands of simple cores. [H p.14]

In a **multicore CPU**, each core has a **private L1 cache**; an **on-chip L2 cache is shared** by all cores; L3 or DRAM is off chip. Example: **Niagara II = 8 cores x 8 threads = 64** maximum ILP and TLP. The CPU has reached its limit for massive DLP because of the **memory wall**, which led to **many-core GPUs**. [H p.15]

![Hwang Fig. 1.6: five micro-architectures](img/cndc_h1_6.png)
*Fig. 1.6 [H p.16]: five threads dispatched to four functional units. Blank cells = idle slots.*

- **Superscalar (4-issue):** single thread; only instructions of one thread run.
- **Fine-grain multithreading:** switches thread **every cycle**.
- **Coarse-grain multithreading:** runs **many instructions of one thread for several cycles**, then switches.
- **Dual-core CMP:** each core runs its own thread (two-way superscalar per core).
- **SMT (simultaneous multithreading):** issues instructions of **different threads in the same cycle**.

More blank cells mean **lower scheduling efficiency**. [H p.16]

### 2.2 GPU computing (brief)

A **GPU** is a graphics coprocessor with hundreds of cores. It has a **throughput architecture: many concurrent threads run slowly**, not one thread fast. The CPU is optimized for **latency** (caches); the GPU for **throughput** with explicit on-chip memory. The CPU offloads data-intensive floating-point work to the GPU (CUDA model). Power: **CPU about 2 nJ per instruction, GPU about 200 pJ**; in 2010 a GPU core gave 5 Gflops/W, a CPU core less than 1. **Data movement dominates power.** [H p.17-20] (Unit V covers GPUs in depth.)

### 2.3 Memory, storage and networking

- **Memory:** DRAM capacity grew **4x every three years** (16 KB in 1976 to 64 GB in 2011). **Access time did not improve much**, so the **memory wall** (processor-memory gap) grows. [H p.20]
- **Disk:** about **10x capacity every eight years**; **7 orders of magnitude in 33 years**. SSD handles 300,000 to 1 million write cycles per block. Power grows **linearly with clock frequency and quadratically with voltage**. [H p.20-21]
- **WAN:** Ethernet grew from 10 Mbps (1979) to 1 Gbps (1999) and 40-100 GE (2011). Network performance doubles each year, **faster than Moore's law**. [H p.22]

**System-area interconnects:** [H p.21-22]
- **LAN** connects **client hosts to big servers**.
- **SAN (storage area network)** connects **servers to network storage** (disk arrays).
- **NAS (network attached storage)** connects **client hosts directly to disk arrays**.

![Hwang Fig. 1.11: LAN, SAN, NAS](img/cndc_h1_11.png)
*Fig. 1.11 [H p.22].*

### 2.4 Virtual machines and virtualization middleware

**Need for VMs:** a conventional computer has a **single OS image**, which **tightly couples application software to one hardware platform**. Software for one instruction set may not run on another. VMs solve **underutilized resources, application inflexibility, software manageability and security**. Clouds need virtualized processors, memory and I/O, aggregated as a **single system image**. [H p.22]

![Hwang Fig. 1.12: three VM architectures](img/cndc_h1_12.png)
*Fig. 1.12 [H p.23].*

- **(a) Physical machine:** OS directly on hardware.
- **(b) Native (bare-metal) VM:** the **VMM (hypervisor)** runs in **privileged mode directly on the hardware** (e.g. **Xen**); guest OS (e.g. Linux) runs on it.
- **(c) Hosted VM:** the VMM runs in **nonprivileged mode** on a host OS. **The host OS need not be modified.**
- **(d) Dual-mode VM:** **part of the VMM runs at user level and part at supervisor level.** The host OS may need modification.

The VM gives **hardware independence** of OS and applications. An application with its OS can be bundled as a **virtual appliance** that runs on any hardware. [H p.23]

**VM primitive operations** (Rosenblum): with **full virtualization**, the VMM exports a VM identical to the physical machine, so an unmodified OS runs. [H p.23-24]

![Hwang Fig. 1.13: VM operations](img/cndc_h1_13.png)
*Fig. 1.13 [H p.24].*

1. **Multiplexing:** VMs share hardware machines.
2. **Suspension:** a VM is suspended and stored in stable storage.
3. **Provision (resume):** a suspended VM resumes on a new platform.
4. **Live migration:** a VM moves from one platform to another.

These operations let a VM run on any available hardware and **consolidate** many server functions on one machine. **VMware claimed server utilization rises from 5-15% to 60-80%.** [H p.24] **VM migration** moves a running VM between physical machines **without disconnecting the client**; memory, storage and network connectivity move to the destination. [SL s33]

**Virtual infrastructure** is the **dynamic mapping of system resources to specific applications**; hardware and software are separated. Result: lower cost, higher efficiency and responsiveness. [H p.24]

### 2.5 Data center virtualization

Clouds use **commodity x86 servers, terabyte disks and Gigabit Ethernet.** Data center design values **performance/price over raw speed**; storage and energy efficiency matter more. About **43 million servers** were in use in 2010. **Utility cost exceeds hardware cost after three years.** [H p.25]

**Cost breakdown (IDC 2009):** **IT equipment 30%**, **chiller 33%**, **UPS 18%**, **CRAC 9%**, power distribution, lighting and transformer **7%**. So **about 60% of running cost is management and maintenance.** Electricity and cooling rose from 5% to 14% in 15 years. [H p.25]

**Low-cost design:** high-end switches are too expensive; **commodity switches and x86 servers** are preferred; **software handles traffic balancing, fault tolerance and expandability.** [H p.25-26]

**Convergence of technologies** that enabled clouds: (1) hardware virtualization and multicore chips; (2) utility and grid computing; (3) SOA, Web 2.0 and mashups; (4) autonomic computing and data center automation. [H p.26]

---

## 3. System Models for Distributed and Cloud Computing

Distributed and cloud systems are built from **many autonomous nodes** connected by **SANs, LANs or WANs in a hierarchy**. Massive systems fall into **four groups: clusters, P2P networks, computing grids, Internet clouds.** [H p.27]

| Feature | Computer clusters | P2P networks | Data/computational grids | Cloud platforms |
|---|---|---|---|---|
| Architecture | Compute nodes linked by SAN, LAN or WAN hierarchically | Flexible network of client machines, logically connected by an overlay | Heterogeneous clusters linked by high-speed links over selected sites | Virtualized cluster of servers over data centers via SLA |
| Control and resources | Homogeneous nodes, distributed control, UNIX/Linux | Autonomous client nodes, free in and out, self-organizing | Centralized control, server-oriented, authenticated security | Dynamic provisioning of servers, storage and networks |
| Applications | HPC, search engines, web services | Business file sharing, content delivery, social networking | Distributed supercomputing, global problem solving, data center services | Web search, utility computing, outsourced services |
| Examples | Google search engine, SunBlade, IBM Road Runner, Cray XT4 | Gnutella, eMule, BitTorrent, Napster, KaZaA, Skype, JXTA | TeraGrid, GriPhyN, UK EGEE, D-Grid, ChinaGrid | Google App Engine, IBM Bluecloud, AWS, Microsoft Azure |
[H p.27, Table 1.2]

In 2009, **417 of the Top 500** supercomputers were clusters. **Clusters laid the foundation for grids and clouds.** P2P appeals most to business. Cloud advantages: **low cost and simplicity** for providers and users. [H p.28]

### 3.1 Clusters of cooperative computers

A **cluster** is a set of **interconnected stand-alone computers that work together as a single integrated computing resource.** [H p.28]

![Hwang Fig. 1.15: server cluster](img/cndc_h1_15.png)
*Fig. 1.15 [H p.28].*

**Architecture:** servers on a **low-latency, high-bandwidth network** (SAN such as Myrinet, or LAN such as Ethernet; larger clusters use Gigabit Ethernet, Myrinet or InfiniBand switches in levels). The cluster connects to the Internet through a **VPN gateway**; **the gateway IP address locates the cluster.** Most clusters are **loosely coupled**: each node has its own OS, so the cluster has **multiple system images**. [H p.28]

**Single-system image (SSI):** an **illusion, made by software or hardware, that shows a collection of resources as one integrated, powerful resource.** SSI makes the cluster look like **one machine** to the user. A cluster with multiple system images is only a collection of independent computers. [H p.29]

**Hardware, software, middleware:** clusters with massive parallelism are **MPPs**. Building blocks: nodes (PCs, workstations, servers, SMP), communication software (**PVM, MPI**), a NIC per node; most run **Linux**. Special middleware gives **SSI or high availability (HA)**. Distributed memory can be shared as **distributed shared memory (DSM)**. Many SSI features are expensive, so many clusters stay loosely coupled. **Virtualization builds virtual clusters on demand.** [H p.29]

**Major cluster design issues (Table 1.3):** a cluster-wide OS for full sharing **is not available yet**; middleware gives SSI at selected levels. [H p.29-30]

| Feature | Implementation |
|---|---|
| Availability and support | Failover, failback, checkpointing, rollback recovery, nonstop OS; no single point of failure |
| Hardware fault tolerance | Component redundancy, hot swapping, RAID, multiple power supplies |
| Single system image | Hardware/software support, middleware or OS extensions (DSM) |
| Efficient communication | Fast message passing, active messages, enhanced MPI library |
| Cluster-wide job management | Global job management (LSF, Codine) |
| Dynamic load balancing | Workload monitoring, process migration, job replication, gang scheduling |
| Scalability and programmability | Scalable interconnect, performance monitoring, distributed execution environment |
[H p.30]

### 3.2 Grid computing

**Telnet** connects a local computer to a remote one; **HTTP** gives remote access to web pages; **grids** let applications on distant computers **interact closely at the same time.** [H p.29]

A **computational grid**, like an electric power grid, **couples computers, software/middleware, special instruments, people and sensors.** It spans LAN, WAN or Internet backbones at regional, national or global scale. Organizations present it as an **integrated resource pool**, a **virtual platform for virtual organizations**. Grid nodes are workstations, servers, clusters and supercomputers; PCs, laptops and PDAs are access devices. [H p.30]

![Hwang Fig. 1.16: computational grid](img/cndc_h1_16.png)
*Fig. 1.16 [H p.31]: resource sites of different organizations (equipment, clusters, databases) on an IP broadband network.*

The grid integrates **computing, communication, contents and transactions as rented services**. Two grid families: **computational/data grids** (national scale: TeraGrid, ChinaGrid, e-Science) and **P2P grids** (open grid from client machines; unreliable user resources). [H p.30-31]

### 3.3 P2P networks

In **client-server** systems, clients connect to a central server. In a **P2P system**, **every node is both client and server.** Peers **join and leave freely**; **no master-slave relationship, no central coordination, no global view**. The system is **self-organizing with distributed control.** There is no dedicated interconnection; the physical network is an **ad hoc network** over TCP/IP. [H p.32]

![Hwang Fig. 1.17: P2P physical network and overlay](img/cndc_h1_17.png)
*Fig. 1.17 [H p.32].*

Peer IDs form an **overlay network** at the logical level (a virtual network). Two types: [H p.33]
- **Unstructured:** a **random graph**, no fixed route; queries use **flooding**, so traffic is heavy and search results nondeterministic.
- **Structured:** fixed topology and rules for adding and removing nodes; routing uses the structure.

**Application families:** file sharing (Gnutella, Napster, BitTorrent), collaboration (Skype, MSN), distributed computing (**SETI@home: 25 Tflops over 3 million hosts**), platforms (JXTA, .NET). [H p.33]

**Challenges:** heterogeneity in **hardware, software and network**; scalability; data locality, network proximity and interoperability. **No single point of failure**, but management is hard, there is **no security**, and peers are not trusted. **P2P suits a small number of peers and low-security data.** [H p.33-34]

### 3.4 Cloud computing over the Internet

Bell, Gray and Szalay: science is data-intensive; in future we **send the computation to the data**, not copy the data to workstations. This data explosion started the cloud idea. [H p.34]

**IBM definition:** "A cloud is a pool of virtualized computer resources. A cloud can host a variety of different workloads, including batch-style backend jobs and interactive and user-facing applications." A cloud therefore: [H p.34]
- deploys and **scales out workloads quickly** by rapid provisioning of virtual or physical machines;
- supports **redundant, self-recovering, highly scalable** programming models that recover from hardware and software failures;
- **monitors resource use in real time** to rebalance allocations.

![Hwang Fig. 1.18: virtualized resources form an Internet cloud](img/cndc_h1_18.png)
*Fig. 1.18 [H p.35]: users submit requests; the cloud provisions hardware, software, storage, network and services.*

The cloud ecosystem must be **secure, trustworthy and dependable**. **Cloud landscape:** traditional on-premise systems suffer **constant maintenance, poor utilization and rising upgrade cost**; the on-demand cloud removes these. [H p.35]

![Hwang Fig. 1.19: three service models and providers](img/cndc_h1_19.png)
*Fig. 1.19 [H p.36].*

- **IaaS:** servers, storage, networks and data center fabric. The user deploys VMs with guest OSes. **The user does not manage the infrastructure but chooses when to request and release resources.**
- **PaaS:** user-built applications on a **virtualized platform** with middleware, databases, development tools and runtime (Web 2.0, Java). The provider supplies **API and tools** (Java, Python, .NET). **The user does not manage the infrastructure.**
- **SaaS:** **browser-initiated application software** for thousands of paying customers (CRM, ERP, HR). **No upfront investment** for the customer; low cost for the provider. [H p.35]

**Deployment modes:** private, public, managed, hybrid. **Security responsibility is shared** among providers, consumers and third-party software providers. [H p.36]

**Eight reasons to adopt the cloud:** [H p.36]
1. Location in protected space with higher energy efficiency.
2. Sharing of peak-load capacity among many users, better utilization.
3. Separation of infrastructure maintenance from application development.
4. Much lower cost than traditional paradigms.
5. Cloud programming and application development.
6. Service and data discovery, content/service distribution.
7. Privacy, security, copyright and reliability issues.
8. Service agreements, business models and pricing.

### 3.5 Evolution of SOA

SOA applies to **grids, clouds, grids of clouds, clouds of grids, clouds of clouds (interclouds)** and systems of systems. [H p.39]

![Hwang Fig. 1.21: evolution of SOA](img/cndc_h1_21.png)
*Fig. 1.21 [H p.39]: raw data → data → information → knowledge → wisdom → decisions.*

**Sensor services (SS)** (ZigBee, Bluetooth, WiFi, phones) collect raw data. They interact with computers, grids, databases and **compute, storage, filter and discovery clouds**. **Filter services (fs)** remove unwanted raw data; a set of filter services forms a **filter cloud**. SOA sorts useful data from raw data → **information → knowledge → wisdom → intelligent decisions.** Messages finally converge at a **portal**. [H p.39-40]

### 3.6 Grids versus clouds

[H p.40]
- The **boundary is blurred.**
- **A grid uses static resources; a cloud emphasizes elastic resources.**
- For some researchers the difference is only **dynamic resource allocation based on virtualization and autonomic computing.**
- **A grid can be built from many clouds.** It can do better than a pure cloud because it **supports negotiated resource allocation.**
- Result: **systems of systems** - cloud of clouds, grid of clouds, cloud of grids, interclouds.

Buyya adds the grid's problems that clouds solve (see Sec. 4.2): **no QoS guarantee, no performance isolation, and a portability barrier** from diverse software configurations. [B p.9]

---

## 4. Cloud Computing in a Nutshell and Its Roots

### 4.1 Cloud computing in a nutshell

**Analogy:** we plug a device into a socket without caring how power is made. **Electricity is virtualized**: the socket hides the power stations and grid. Computing is fully virtualized when it hides how internal functions work. [B p.3]

**Utility computing** is a **business model for on-demand delivery of computing power; consumers pay providers by usage ("pay-as-you-go")**, like water, electricity, gas and telephone. [B p.3]

**Definitions:** [B p.4]
- **Buyya et al.:** "Cloud is a parallel and distributed computing system consisting of a collection of inter-connected and virtualised computers that are dynamically provisioned and presented as one or more unified computing resources based on service-level agreements (SLA) established through negotiation between the service provider and consumers."
- **NIST:** "a pay-per-use model for enabling available, convenient, on-demand network access to a shared pool of configurable computing resources (e.g. networks, servers, storage, applications, services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."
- **Berkeley (Armbrust et al.):** (1) the **illusion of infinite computing resources**; (2) **no up-front commitment**; (3) **pay for use as needed**.

**Common characteristics:** (i) **pay-per-use**, (ii) **elastic capacity and the illusion of infinite resources**, (iii) **self-service interface**, (iv) **abstracted or virtualized resources.** [B p.4]

### 4.2 Roots of cloud computing

Clouds grew from four areas: **hardware** (virtualization, multicore chips), **Internet technologies** (web services, SOA, Web 2.0), **distributed computing** (clusters, grids) and **systems management** (autonomic computing, data center automation). [B p.5]

![Buyya Fig. 1.1: convergence of technologies](img/cndc_b1_1.png)
*Fig. 1.1 [B p.6].*

**From mainframes to clouds:** in the 1970s, time-shared mainframes ran as utilities near 100% load. Cheap microprocessors moved work to **dedicated commodity servers**, which isolated workloads (software incompatibility) and left servers **underutilized**. Fast fiber networks now allow sharing over distance, like long-distance power lines. Consumers gain **lower IT cost**; providers gain **faster ROI and lower TCO.** [B p.5-7]

**SOA, web services, Web 2.0, mashups:** web services **glue applications** on different platforms; standards sit on **HTTP and XML**. In SOA, software is packaged as **services: well-defined, self-contained modules with standard business function, independent of the state or context of other services.** In the consumer web, services combine into **mashups** (e.g. Google Maps + Flickr). [B p.7-8]

**Grid computing:** aggregates distributed resources with transparent access. Resources are "discovered, accessed, allocated, monitored, accounted for, and billed for ... managed as a single virtual system." **OGSA** standardizes core grid capabilities; **Globus Toolkit** implements them. Problems: **no QoS or performance isolation**, and a **portability barrier** (different OSes, libraries, compilers). **Virtualization fixes these.** [B p.8-9]

**Utility computing:** grid users had **no incentive** to be flexible on resources or deadlines. In utility environments, users give jobs a **"utility" value** that captures **QoS constraints (deadline, importance, satisfaction)** = what they will pay. Providers maximize their own utility (profit); the system becomes a **marketplace**. [B p.9-10]

**Hardware virtualization:** the **VMM (hypervisor)** presents each guest OS a VM. Enablers: **multicore chips, paravirtualization, hardware-assisted virtualization, live migration.** Old benefits: sharing, manageability, reliability. New emphasis: **isolation** (a failure inside one VM does not affect others; better security and performance control), **consolidation** (better utilization; legacy and new OS together) and **migration** (maintenance, load balancing, disaster recovery). [B p.10-11]

| Hypervisor | Key point |
|---|---|
| **VMware ESXi** | **Bare-metal**; memory **ballooning and page sharing** let it **overcommit memory** (more VMs per server) |
| **Xen** | Open source; pioneered **paravirtualization** (modified guest kernel talks to the hypervisor; better performance); base of Citrix XenServer, Oracle VM |
| **KVM** | **Linux kernel subsystem** (since 2.6.20); kernel does memory management and scheduling, so it is **simpler and smaller**; uses **hardware-assisted virtualization**, runs unmodified guests |
[B p.11-12]

**Virtual appliances and OVF:** a **virtual appliance** is an application plus its environment (OS, libraries, databases), usually a VM disk image. Image formats are incompatible (Amazon AMI, XenServer, Hyper-V, VMware). The **Open Virtualization Format (OVF)** packages VM hardware details, disks and metadata in a portable way. [B p.12]

**Autonomic computing:** systems manage themselves with high-level human guidance. Parts: **sensors** (monitoring probes), **autonomic manager** (adaptation engine), **effectors**. IBM's four properties: **self-configuration, self-optimization, self-healing, self-protection.** Control loop: **MAPE-K (Monitor, Analyze, Plan, Execute - Knowledge).** Data center automation applies these to service levels, capacity, disaster recovery and VM provisioning. [B p.13]

---

## 5. Layers and Types of Clouds

### 5.1 Service models

Services are classed by **abstraction level**: **IaaS, PaaS, SaaS**. Higher layers can be **composed from lower layers.** [B p.13]

![Buyya Fig. 1.3: the cloud computing stack](img/cndc_b1_3.png)
*Fig. 1.3 [B p.14].*

| Class | Access tool | Content | Example |
|---|---|---|---|
| **SaaS** | Web browser | Cloud applications: social networks, office suites, CRM | Salesforce.com |
| **PaaS** | Cloud development environment | Programming languages, frameworks, mashup editors, structured data | Google AppEngine |
| **IaaS** | Virtual infrastructure manager | Compute servers, storage, firewall, load balancer | Amazon EC2 |

- **IaaS:** **virtualized resources (computation, storage, communication) on demand**; the bottom layer. On **EC2**, users start and stop servers, install software, attach virtual disks and set access permissions and firewall rules. [B p.13-14]
- **PaaS:** a higher abstraction where developers build and deploy applications **without knowing how many processors or how much memory** they use. **AppEngine** uses Python or Java and a proprietary data store, with memcache, mail, XMPP, image service and Google Accounts. [B p.14-15]
- **SaaS:** applications at the top, used through **web portals**; replaces locally installed programs (word processing, spreadsheets). **Removes the maintenance burden for customers.** [B p.15]

### 5.2 Deployment models

![Buyya Fig. 1.4: types of clouds](img/cndc_b1_4.png)
*Fig. 1.4 [B p.15].*

- **Public cloud:** "made available in a pay-as-you-go manner to the general public."
- **Private cloud:** "internal data center of a business or other organization, not made available to the general public." Built by adding virtualization and cloud interfaces to existing infrastructure.
- **Community cloud:** "shared by several organizations and supports a specific community that has shared concerns (e.g., mission, security requirements, policy, and compliance considerations)."
- **Hybrid cloud:** a private cloud **supplemented with capacity from public clouds.** **Cloud-bursting** = temporarily renting capacity to handle load spikes. [B p.15-16]

---

## 6. Desired Features of a Cloud

[B p.16-17]
1. **Self-service:** customers **request, customize, pay and use** services **without a human operator**; on-demand, nearly instant access.
2. **Per-usage metering and billing:** **no up-front commitment**; short-term pricing (**by the hour**); release resources and stop paying. Clouds need **pricing, accounting and billing**, metering per service type (storage, processing, bandwidth), and prompt usage reports for **transparency**.
3. **Elasticity:** the **illusion of infinite resources**; resources are **provisioned (possibly automatically) when load rises and released when load falls (scale up and down).**
4. **Customization:** a multi-tenant cloud has very different users. IaaS customization = **deploy special virtual appliances with root access.** PaaS and SaaS are less flexible but still allow some customization.

### 6.1 Cloud infrastructure management (VIM)

The **virtual infrastructure manager (VIM)** **orchestrates** physical and virtual servers, storage and networks to **provision resources rapidly and dynamically**. It **resembles an OS but aggregates many computers**, giving one uniform view. Other names: **"cloud operating system", "infrastructure sharing software", "virtual infrastructure engine".** [B p.17]

**VIM features:** [B p.18-21]
- **Virtualization support:** multi-tenancy on one infrastructure; resources sized and resized.
- **Self-service, on-demand provisioning:** users create and configure servers **without an administrator**.
- **Multiple backend hypervisors:** a uniform management layer with **pluggable drivers** (e.g. **libvirt** API).
- **Storage virtualization:** logical storage separated from physical; virtual disks independent of device and location; SAN over **Fibre Channel, iSCSI, NFS**.
- **Interface to public clouds:** borrow public capacity in demand spikes (hybrid cloud); leased resources ideally **transparent** to applications.
- **Virtual networking:** isolated networks over physical topology; **VLAN** isolates traffic in one broadcast domain; **VPN** is a secure overlay on a public network.
- **Dynamic resource allocation:** **consolidate VMs on fewer servers** to save energy; turn off idle machines; move load from **hotspots**; remap VMs at intervals for SLAs.
- **Virtual clusters:** manage groups of VMs (multi-tier applications).
- **Reservation and negotiation:** **advance reservations (AR)** for a fixed time vs **best-effort** requests; **leases**, queues, priorities; renegotiation (**OpenPEX** bilateral negotiation of offers and counter-offers).
- **High availability and data recovery:** **failover** restarts VMs on healthy hosts (protects from **host** failure, not VM failure); for mission-critical work, **redundant synchronized VMs** on a secondary server; **incremental backups** of VM images through proxies.

### 6.2 IaaS provider features

[B p.26-28]
- **Geographic presence:** AWS **availability zones** ("distinct locations ... insulated from failures in other availability zones", low-latency links in one region) and **regions** (separate geographic areas or countries).
- **User interfaces:** GUI, CLI and web service APIs.
- **Advance reservation of capacity:** most clouds give only best-effort. **Amazon Reserved Instances**: pay a fixed amount in advance for a guarantee over **1 to 3 years**, then a discounted hourly rate.
- **Automatic scaling and load balancing:** users set rules on metrics (**transactions per second, simultaneous users, latency**); new servers get traffic automatically; better fault tolerance.
- **SLA:** availability and performance guarantees, agreed metrics and **penalties**. **Amazon EC2: if annual uptime drops below 99.95%, the customer gets a service credit of 10% of the bill.**
- **Hypervisor and OS choice:** IaaS was based on customized **Xen**; turnkey platforms (**VMware vCloud, Citrix C3**) lowered the entry barrier.

### 6.3 PaaS provider features

[B p.31-32]
- **Programming models, languages, frameworks:** **MapReduce** for large data sets, request-based web apps, **workflows** for business processes, high-performance distributed tasks. Languages: **Python and Java (AppEngine), .NET (Azure), Ruby (Heroku)**; Force.com has its own language **Apex**. Frameworks: Ruby on Rails, Spring, Java EE, .NET.
- **Persistence options:** relational databases lack scalability to petabytes. **Distributed, schema-less storage** (Amazon SimpleDB, AppEngine datastore) is automatically indexed; **no joins**, for scalability.

---

## 7. Challenges and Risks

Issues: **privacy, data security, data lock-in, service availability, disaster recovery, performance, scalability, energy efficiency, programmability.** [B p.34]

- **Security, privacy and trust:** public offerings expose systems to more attacks; third-party services host critical data, so **trust in the provider** is basic. **Legal issues:** the **data center location decides which laws apply** (some cryptography is banned in some countries; patient records may have to stay within national borders). [B p.35]
- **Data lock-in and standardization:** providers use **non-standard storage**, so data is **not portable**. Answer: **standardization** - **CCIF** (Intel, Sun, Cisco) and its **Unified Cloud Interface (UCI)**; **OVF** for portable virtual appliances. [B p.35]
- **Availability, fault tolerance, disaster recovery:** users want a **warranty** before moving business; an **SLA with QoS** gives availability and performance guarantees, metrics and penalties. [B p.36]
- **Resource management and energy efficiency:** slicing CPU, disk and bandwidth among VMs is a **multi-dimensional mapping** problem. Migration questions: **when to migrate, which VM, where to.** Trade-off: **live migration cost vs benefit.** Large VM data from migration (space) and checkpointing (time). **HP: 100 racks use 1.3 MW + 1.3 MW for cooling = USD 2.6 million per year**, plus CO2. Fix: **consolidate workload on fewer servers and turn off idle ones.** [B p.36-37]

---

## 8. The Eight Fallacies of Distributed Computing

**Origin:** **L. Peter Deutsch** and colleagues at **Sun Microsystems (c. 1994)**; **James Gosling** added the eighth. A **fallacy** is a **plausible but false assumption** that developers make when they move from one machine to a networked system. Each one later appears as **an outage, a slow page, a security breach or a costly redesign.** In microservices and clouds **every call is a network call**, so the fallacies matter more. [SL s87]

| # | Fallacy | Typical failure | Mitigation |
|---|---|---|---|
| 1 | **The network is reliable** | Timeouts, duplicate requests, cascading failure | Timeouts, **retries with exponential backoff and jitter**, **idempotency keys**, **circuit breakers and bulkheads**, queues |
| 2 | **Latency is zero** | Slow chatty calls, **N+1** requests | **Coarse-grained APIs, batching**, caching/CDN, asynchronous calls, keep chatty parts in one zone |
| 3 | **Bandwidth is infinite** | Saturated links, oversized payloads | **Pagination, compression, binary formats (Protocol Buffers)**, send deltas, move compute to data |
| 4 | **The network is secure** | Sniffing, spoofing, replay, insiders | **TLS / mutual TLS**, authenticate and authorize every request, least privilege, **zero trust** |
| 5 | **Topology doesn't change** | Hard-coded IPs break (autoscaling, failover, rescheduling) | **DNS and service discovery**, load balancers with health checks, no host-specific config |
| 6 | **There is one administrator** | Version and policy conflicts across teams, vendors, clouds | **Versioned, backward-compatible APIs**, SLAs and ownership, **infrastructure as code**, shared monitoring |
| 7 | **Transport cost is zero** | Serialization CPU cost, **cloud egress bills** | Efficient encoding, caching, data and compute in one region, monitor egress |
| 8 | **The network is homogeneous** | Interoperability failures (mixed OS, devices, protocols) | **Open standards (HTTP, gRPC, JSON, Protobuf)**, platform-neutral APIs, gateways and adapters |
[SL s88-92]

**Key details:** [SL s88-89]
- **Fallacy 1:** a **slow peer looks the same as a dead peer**; the caller **cannot tell whether the request ran**, so **blind retries create duplicate orders or payments.** That is why retries need **idempotent operations**.
- **Fallacy 2:** a local call takes **nanoseconds**; a network call takes **about 0.5 ms inside a data center** and **tens to hundreds of ms across regions**. "One call per item" (N+1) multiplies the delay.
- **Fallacy 3:** **throughput is lower than raw link bandwidth.**

---

## 9. CAP Theorem and Trade-offs

### 9.1 Why CAP: replication

We **replicate** data to **survive node failures (availability)**, serve users from **nearby copies (latency)** and spread **read load (throughput)**. Every replica must get every update over the network, and the **network is not reliable** (Fallacy 1). So **replicas can disagree for a time.** CAP describes how the system behaves then. [SL s93]

### 9.2 Definitions

[SL s94]
- **C - Consistency:** every read returns the **most recent completed write, or an error**. All clients see one up-to-date copy (**linearizability**). Example: after a bank transfer, every branch shows the new balance. **Not the C of ACID** (which means integrity constraints).
- **A - Availability:** every request to a **non-failed node** gets a **non-error response**; it need not be the latest data. Example: the shopping cart always accepts items. **Slow forever counts as unavailable.**
- **P - Partition tolerance:** the system keeps working when the network **drops or delays messages** between nodes, so nodes split into groups that cannot talk. **In real networks partitions will happen.**

### 9.3 The theorem and the proof idea

**During a partition, a system cannot be both consistent and available.** [SL s95]

![Slide 95: CAP partition argument](img/cndc_s95.png)
*[SL s95].*

**Proof by contradiction** (write this in the exam):
1. Assume a system with both C and A.
2. Partition nodes N1 and N2 so they cannot exchange messages.
3. A write x = 1 goes to N1. A later read of x goes to N2, which still has x = 0.
4. By **A**, N2 must answer. It cannot know about the write.
5. If it answers x = 0, it breaks **C** (this is the **AP** choice). If it refuses or waits, it breaks **A** (this is the **CP** choice).
6. Contradiction: **C and A cannot both hold during a partition.** [SL s95]

### 9.4 CP versus AP

![Slide 96: CP vs AP](img/cndc_s96.png)
*[SL s96].*

- **P is not optional:** real networks partition, so a distributed system must tolerate it. **The real choice is C vs A, and only while a partition lasts.**
- **CA** exists only **without partitions** (single node or one LAN).
- **CAP is not "pick any two" forever.** With no partition, a system can give both C and A.
- **Choose per operation:** e.g. **payments CP, product catalog AP.** [SL s96]

| | CP systems | AP systems |
|---|---|---|
| During partition | Side **without quorum rejects or blocks** | Every reachable node **keeps serving** |
| Keeps | Latest data, or an error | A response from every live node |
| Gives up | Availability | Consistency (stale or conflicting reads) |
| Examples | **ZooKeeper, etcd, HBase, Google Spanner, MongoDB (majority writes)** | **Cassandra, DynamoDB, Riak, CouchDB, DNS** |
| Good for | Payments, inventory, leader election, configuration | Shopping carts, feeds, caches, telemetry |
| After healing | Resumes when quorum returns | Replicas **reconcile**: last-write-wins, vector clocks, **CRDTs** |
[SL s97]

Many systems are **tunable** (Cassandra QUORUM, DynamoDB strongly consistent reads), so the class depends on configuration. [SL s97]

### 9.5 Consistency models and quorums

From **strongest** (higher latency, lower availability) to **weakest** (lower latency, higher availability): [SL s98]
1. **Linearizable:** behaves like one copy; reads see the latest write.
2. **Sequential:** all clients see the **same order** of operations.
3. **Causal:** **causes appear before their effects.**
4. **Read-your-writes:** you always see **your own** updates.
5. **Eventual:** replicas **converge if writes stop**; reads may be stale.

![Slide 98: consistency models and quorums](img/cndc_s98.png)
*[SL s98].*

**Quorum rule:** N replicas; a write must be acknowledged by **W**, a read consults **R**. **If R + W > N, every read set overlaps the latest write set, so reads see the latest value.** [SL s98]

**Worked example (slide, N = 3):** [SL s98]

| W, R | R + W > 3? | Behavior |
|---|---|---|
| W = 2, R = 2 | 4 > 3, yes | **Consistent reads; tolerates one node failure** |
| W = 3, R = 1 | 4 > 3, yes | **Fast reads; writes fail if any node is down** |
| W = 1, R = 3 | 4 > 3, yes | **Fast writes; slow reads** |
| W = 1, R = 1 | 2 > 3, no | **Fastest; may read stale data (eventual)** |

**Method for a quorum question:** (1) compute R + W; (2) compare with N; (3) failures tolerated by writes = N - W, by reads = N - R; (4) say which operation is fast (the one that needs fewer replies).

### 9.6 PACELC and designing for partitions

**PACELC (Abadi):** **if Partition, choose Availability or Consistency; Else, choose Latency or Consistency.** Even without a partition, **coordinating replicas costs latency.** [SL s99]

| Class | Examples |
|---|---|
| PA / EL | Cassandra, Dynamo, Riak |
| PA / EC | MongoDB (default settings) |
| PC / EC | VoltDB, Megastore |
[SL s99]

**Designing for partitions:** detect failures with **timeouts and health checks**; **degrade gracefully** (read-only mode, cached data); make operations **idempotent**; reconcile conflicts (**last-write-wins, vector clocks, CRDTs**); use **sagas and compensating actions** instead of distributed transactions; test with **failure injection (chaos engineering).** [SL s99]

---

## 10. Cloud-Native Computing and the 12-Factor App

### 10.1 What cloud-native means

**Cloud-native (CNCF):** building and running applications that **exploit the cloud model: elastic, automated and resilient.** [SL s100]
- **Loosely coupled microservices** packaged in **containers**.
- **Orchestrators** manage them; **declarative APIs describe desired state**.
- **Immutable infrastructure: replace, never patch.**
- **Automated CI/CD** for frequent, low-risk releases.
- **Designed for failure** and **observable by default**; **elastic** scale out and in.

| | Cloud-hosted (lift and shift) | Cloud-native |
|---|---|---|
| Architecture | Monolith on a VM | Microservices |
| Packaging | VM images | Containers |
| Scaling | Vertical, manual | **Horizontal, automatic** |
| Releases | Infrequent, manual | Frequent, CI/CD |
| Failure | Try to prevent it | **Design for it** |
[SL s100]

**Building blocks** (bottom to top): **cloud infrastructure (IaaS)** → **orchestration (Kubernetes)**: scheduling, self-healing, autoscaling, declarative desired state → **service mesh and API gateway** (Istio, Linkerd): discovery, load balancing, retries, mutual TLS → **containers (Docker/OCI)**: portable, immutable packages → **microservices**: small, independently deployable, API-first, each owns its data. **Cross-cutting:** observability (logs, metrics, traces), CI/CD and GitOps, zero-trust security. [SL s101]

![Slide 101: cloud-native building blocks](img/cndc_s101.png)
*[SL s101].*

### 10.2 The 12-factor app

| # | Factor | Principle | Cloud-native practice |
|---|---|---|---|
| I | **Codebase** | One codebase in version control, many deploys | One Git repo per service; same code in dev, staging, production |
| II | **Dependencies** | Explicitly declare and isolate dependencies | Manifests (pom.xml, requirements.txt) and a container image |
| III | **Config** | **Store config in the environment, not in code** | Environment variables, Kubernetes ConfigMaps and Secrets |
| IV | **Backing services** | Treat databases, queues, caches as **attached resources** | Swap a local DB for a managed one by changing a URL |
| V | **Build, release, run** | Strictly separate the three stages | CI builds an image, tags a release, the platform runs it |
| VI | **Processes** | Run as **stateless, share-nothing** processes | Stateless pods; state in a database or cache |
| VII | **Port binding** | Export services by binding to a port; app is self-contained | Container exposes a port; a Kubernetes Service routes to it |
| VIII | **Concurrency** | **Scale out via the process model** | Add replicas; Horizontal Pod Autoscaler |
| IX | **Disposability** | **Fast startup and graceful shutdown** | Handle SIGTERM; readiness and liveness probes |
| X | **Dev/prod parity** | Keep dev, staging and production similar | Same container image everywhere |
| XI | **Logs** | **Treat logs as event streams** | Write to stdout; Fluentd or ELK collects |
| XII | **Admin processes** | Run admin tasks as one-off processes | Kubernetes Jobs and CronJobs for migrations |
[SL s102-103]

**Beyond 12-factor** adds **API-first design, telemetry, and authentication and authorization.** **Summary:** assume the network will fail, decide consistency deliberately, keep services **stateless, disposable and observable.** [SL s104]

### Exam practice - Unit I

1. Distinguish centralized, parallel, distributed and cloud computing. (4) Compare HPC and HTC. (6)
2. Explain the degrees of parallelism from BLP to JLP. (5) Explain the five micro-architectures of Fig. 1.6. (5)
3. Draw the three VM architectures and explain each. (6) List the four VM primitive operations. (4)
4. Classify the four families of massive systems (Table 1.2). (6) Define SSI and list four cluster design issues. (4)
5. Explain grid computing with a diagram. (5) Compare grids and clouds. (5)
6. Explain P2P networks and structured vs unstructured overlays. (5) Give the IBM definition of a cloud and its three consequences. (5)
7. Explain the roots of cloud computing. (6) Explain isolation, consolidation and migration in hardware virtualization. (4)
8. Draw the cloud stack and explain IaaS, PaaS, SaaS with examples. (6) Explain the four deployment models. (4)
9. Explain the four desired features of a cloud. (4) Explain six features of a VI manager. (6)
10. Explain four challenges and risks of cloud computing. (6) Explain the SLA and availability zones in IaaS. (4)
11. List the eight fallacies with one failure and one mitigation each. (8) Why do retries need idempotency? (2)
12. State and prove the CAP theorem. (6) Compare CP and AP systems with examples. (4)
13. N = 5. Is (W = 3, R = 3) consistent? What failures does it tolerate? Repeat for (W = 2, R = 2). (5) Explain PACELC. (5)
14. Define cloud-native and compare with lift-and-shift. (4) Explain any six of the twelve factors. (6)

---

# Part II - Unit II: Service-Oriented and Cloud-Native Application Architectures

## 11. Services and SOA

### 11.1 SOA

Building systems from **services** is the core idea of most distributed systems. **Loose coupling and support for heterogeneous implementations make services more attractive than distributed objects.** SOA designs a system that **uses services of new or legacy applications through published or discoverable interfaces**, with **loose coupling, published interfaces and a standard communication model.** [H p.272]

**W3C properties of SOA:** [H p.272-273]
- **Logical view:** an abstract view of programs, databases and processes, defined by **what it does** (a business-level operation), in terms of **messages exchanged** between provider and requester.
- **Message orientation:** the internal structure (language, process, database) is **deliberately hidden**. Benefit: **legacy systems** can be wrapped to meet the service definition.
- **Description orientation:** a service is described by **machine-executable metadata**; only public details.
- **Granularity:** **few operations with relatively large, complex messages.**
- **Network orientation:** used over a network (not required).
- **Platform-neutral:** messages in a standard, platform-neutral format (**XML**).

**SOA vs components:** component models (**CORBA, DCOM**) build **tightly coupled** components inside one enterprise. SOA builds **loosely coupled** applications **across administrative domains** on common protocols (**HTTP, XML**). [H p.273]

In SOA, capabilities are delivered by **loosely coupled, reusable, coarse-grained, discoverable, self-contained services** that interact by **messages**. [H p.277]

### 11.2 REST

**REST (Representational State Transfer)** is a **software architecture style** for distributed hypermedia systems such as the web. **Roy Fielding** introduced it in his **2000 doctoral dissertation**, together with HTTP/1.1. **REST is not a standard; it is a design style.** [H p.273, p.275]

![Hwang Fig. 5.1: simple REST interaction](img/cndc_h5_1.png)
*Fig. 5.1 [H p.273]: client sends an HTTP request (POST/GET/PUT/DELETE) to a REST web server; the response carries a representation (HTML, XML, JSON, ...).*

**Four principles:** [H p.273-274]
1. **Resource identification through URIs:** any named information is a **resource**, identified by a **URI**. URIs give a **global address space** and help discovery.
2. **Uniform, constrained interface:** a fixed set of **four CRUD verbs**: **PUT** creates a resource, **GET** reads its state, **POST** transfers a new state onto it, **DELETE** removes it.
3. **Self-descriptive messages:** a message carries enough information to process it; resources are **decoupled from their representation** (HTML, XML, JSON, PDF, JPEG). Metadata serves caching, error detection, authentication and access control.
4. **Stateless interactions:** a message's meaning **does not depend on conversation state**. This improves **visibility** (a monitor looks at one request), **reliability** (easy recovery from partial failure) and **scalability** (the server frees resources between requests). **Cost:** more repeated data per request. State, when needed, moves by URI rewriting, cookies or hidden form fields.

**Strengths:** cheap, easy to adopt, test from a browser, scales with **caching, clustering and load balancing**. **Limits:** few toolkits; GET limited to about **4 KB** of data in the URI. Description language: **WADL**. Java frameworks: **Restlet, JAX-RS (JSR-311), Jersey**. [H p.274-275]

**Example - Amazon S3 (REST):** S3 stores **objects** (data + metadata) in **buckets** (unique key). Resources: list of buckets, one bucket, one object at `https://s3.amazonaws.com/{bucket}/{object}`. **GET** lists buckets or reads an object; **PUT** creates a bucket or sets an object; **DELETE** removes; **HEAD** gets metadata. Authentication goes in the standard HTTP **Authorization** header (access key ID + signature). [H p.275-276]

**Mashups** combine existing web applications (e.g. Flickr images on Google Maps). [H p.276-277]

### 11.3 Web services (SOAP)

A **web service** (W3C) is "a software system designed to support interoperable machine-to-machine interaction over a network." It has an interface in **WSDL**; other systems use **SOAP** messages, usually over HTTP with XML. [H p.277]

![Hwang Fig. 5.2: provider, requester and UDDI registry](img/cndc_h5_2.png)
*Fig. 5.2 [H p.277]: provider publishes the WSDL in UDDI; requester finds it, reads the WSDL, then calls with SOAP.*

**Core technologies:** [H p.278]
- **SOAP:** standard packaging of XML documents over **SMTP, HTTP, FTP**. A message = **envelope** with an optional **header** (routing, authentication, transactions, QoS) and a **body** (payload). Errors return a **Fault** element. [H p.278, p.281]
- **WSDL:** describes the **interface**: operations, input/output parameters and **protocol binding**.
- **UDDI:** a **global registry** to advertise and discover services.

SOAP evolved from **XML-RPC** (1999). Web services are **standardized and language-neutral**; HTTP tunnels through **firewalls and proxies**, unlike CORBA and J2EE. SOAP services are called **"big web services"**; they can be **synchronous or asynchronous**. [H p.278]

![Hwang Fig. 5.3: WS-I protocol stack](img/cndc_h5_3.png)
*Fig. 5.3 [H p.279]: transport (HTTP, SMTP, FTP, JMS, IIOP) → messaging (SOAP, WS-Addressing, WS-Transaction, WS-Coordination) → description (WSDL, UDDI, WS-Policy) → quality of service (WS-Security, WS-ReliableMessaging) → processes and composition (BPEL4WS, WS-Notification).*

**Cost of SOAP:** XML tags often make up **half or more of the bytes**; XML **increases data by a factor of 4 to 10**; parsing is CPU and memory heavy, so it suits **limited devices** badly. **About 100 WS-\* specifications**; their number and complexity pushed users **toward REST**. Amazon S3 prefers **REST** because SOAP handles large binary objects badly. [H p.279-281]

**REST vs SOAP:** [H p.38, p.274, p.278-281]

| | REST | SOAP web services |
|---|---|---|
| Nature | Architecture style | Protocol with ~100 WS-* standards |
| Principle | **Simplicity**; problems moved to the application | **Full specification** carried in messages |
| Interface | Uniform HTTP verbs on URIs | WSDL operations |
| Message | Minimal header; any format (JSON, XML) | XML envelope, header, body |
| QoS (security, reliability, transactions) | Not covered | WS-Security, WS-RM, WS-Transaction |
| Cost | Light, cacheable, stateless | XML overhead 4-10x, heavy parsing |
| Fit | Rapidly changing (Web 2.0) environments | Mature enterprise systems |

### 11.4 Enterprise multitier architecture

**Multitier** = client/server where **presentation, application processing and data management are separate processes.** Two-tier (client/server) makes change hard. **Three-tier:** [H p.282-283]
- **Presentation layer:** shows information and takes requests.
- **Business/application logic (middleware):** implements the operations; can do authentication and part of query processing.
- **Resource management (data) layer:** the data sources.

![Hwang Fig. 5.4: three-tier system](img/cndc_h5_4.png)
*Fig. 5.4 [H p.282].*

**N-tier** splits the data tier into **data storage and data access** tiers. **Each tier is managed and scaled independently**; benefits: **reusability, simplicity, extensibility, clear separation.** [H p.283]

### 11.5 Grid services and OGSA (brief)

**OGSA** (Open Grid Forum) is a **service-oriented architecture for grids**: everything (registries, tasks, data) is a service. A **grid service** is "a web service that provides a set of well-defined interfaces, following specific conventions (expressed using WSDL)." Seven service areas: **infrastructure, execution management, data management, resource management, security, information, self-management.** Key properties of a grid service: **transience and statefulness** (factory pattern). [H p.283-285]

---

## 12. Message-Oriented Middleware and Event-Driven Architecture

### 12.1 Enterprise bus

Services exchange messages in many formats and protocols. **Message-oriented middleware (MOM) abstracts the communication**, so a service author need not care about ports, firewalls or transport. A wrapper lets services that use **SOAP, REST or Java RMI** talk to each other. An **enterprise service bus (ESB)** supports **integration of many components in different styles.** [H p.289-290]

![Hwang Fig. 5.6: message bus](img/cndc_h5_6.png)
*Fig. 5.6 [H p.290]: (a) bus between services; (b) bus as a network of distributed brokers.*

The sender **does not open a channel to the destination**. It **injects a message into the bus** with enough information for delivery. A distributed bus is a set of **brokers**: special servers that **receive, transform and route** messages. **Many brokers let the bus scale.** Buses support **point-to-point, broadcast and selective multicast.** [H p.290]

**Message queues:** brokers often **manage queues** (e.g. IBM **MQSeries / WebSphereMQ**; Azure and Amazon have queues). **Master-worker ("farm") use:** the master puts work items in a queue; workers take the next item. This gives **dynamically load-balanced parallel execution.** [H p.290]

### 12.2 Publish-subscribe and notification

In **publish-subscribe**, the **publisher labels a message with topic names**; **subscribers say which topics they want.** Alternative: **content-based delivery** (query the content, e.g. SQL). Topic or content selection = **message filtering**. The relation is **many-to-many.** Pub-sub enables **notification and event-based programming models**: a message labeled with a topic (e.g. an error or completion code) **notifies** all subscribers. [H p.291]

**Event-driven architecture** builds on this: producers emit **events**; consumers react, without knowing each other. In serverless platforms, **"functions are invoked as a result of an event triggered by an event source,"** and event sources map to functions **n:m**. [H p.291; CN]

### 12.3 Queuing and messaging standards

- **JMS (Java Message Service):** a set of **interfaces (API)** for pub-sub and queuing semantics.
- **AMQP:** a **wire format**; unlike APIs, wire formats are **cross-platform** (e.g. **RabbitMQ**).
- **WS-Eventing, WS-Notification:** competing web service standards; weak following.
- Systems: **Amazon Simple Queue, Azure Queue, MuleMQ (ESB Mule), ActiveMQ, WebSphereMQ, NaradaBrokering.** The four non-cloud ones support JMS.
- **Key properties:** security, **delivery guarantees**, **time-decoupled delivery** (producer and consumer **need not be present at the same time**), **fault tolerance** (backup of messages). [H p.291]

**Examples (NaradaBrokering):** environmental sensor data (GOAT, Clemson), Internet meetings (Anabas), and **QuakeSim** GPS sensor workflows for earthquake science. [H p.291-293]

---

## 13. Workflow in SOA

### 13.1 Basic concepts

A real system is many interacting services ("**grid of grids**"). **Workflow is "programming the interaction between services."** Other names: service orchestration, coordination, web or grid scripting, software bus. [H p.314-315]

**Two-level programming model:** each service is written in a traditional language (C, Java, Python); **workflow describes the coarse-grained interaction** between services. Same idea as **shell pipes** linking programs; in workflow, **TCP channels or pub-sub messaging replace pipes.** [H p.315-316]

**Business workflow** (Allen, Workflow Management Coalition): "automation of a business process ... during which documents, information, or tasks are passed from one participant to another for action, according to a set of procedural rules" - often with **human** steps. **Grid workflow** (Hwang, Sec. 5.1.2): "the automation of the processes, which involves the orchestration of a set of Grid services, agents and actors that must be combined together to solve a problem or to define a new service." Roots: Linda, HeNCE, AVS, Khoros, shell scripts, **Petri nets**. [H p.279-280, p.316]

### 13.2 Standards

Standards (2000-2005) from **OASIS, OMG, W3C** assumed interoperability by **complete specification**; this gave **heavyweight** architectures, so today **lightweight** systems dominate. The key standard is **BPEL** (from **WSFL and XLANG**). Others: WS-CDL (choreography), WS-Coordination, WS-AtomicTransaction, BPMN. **XML is poor at expressing loops and conditionals**; a scripting language may be better. [H p.316-317]

**BPEL4WS:** an OASIS XML language to **compose web services into processes**. A BPEL **business process is a large-grained stateful service** whose steps **invoke partner services**; it **orchestrates** them. Tools: **jBPM, Taverna.** [H p.279-280]

### 13.3 Architecture and execution engine

Two components: **workflow specification** (the language) and **workflow execution engine** (the runtime), linked by interface documents such as BPEL. Specification can be **scripting** (Python-like) or, most often, **graphical** (Microsoft **Trident**, **Taverna**). Example: **Pan-STARRS** astronomy Load and Merge workflows. [H p.317-318]

**Functional vs data parallelism:** concurrency in workflow is **functional parallelism** (different services; fixed by the problem). **Data parallelism** divides a large data set; its degree depends on the **number of cores** (MPI, threads, MapReduce). [H p.319]

**Execution engine issues:** [H p.319-321]
- Workflow has **weak performance constraints**: nodes run long, so overhead and network latency matter less than in MPI.
- **BPEL specifies control flow, not data flow.**
- Structures: **pipeline**, **DAG** (directed edges, **no cycles**), and loops. **DAGMan (Condor)** and **Pegasus** schedule DAG workflows. Most engines allow **hierarchical** workflows (sub-workflows).
- **Data transfer:** simplest = each node **reads and writes disk**, so each node is an **independent job** run when its inputs exist; simpler fault tolerance. Alternatives: messaging systems, a central control node (does not scale), CORBA.
- Two networks: **control** (small messages) and **data**. **Proxy model:** a node is a service that holds metadata to start a remote job (e.g. Amber) and detect completion.

**Swift:** a **parallel scripting language**; applications are functions and variables map to **files**; **data-flow execution where all statements are implicitly parallel**. Example: 100 processors run **100 BLAST searches in parallel**. [H p.321]

---

## 14. From Monoliths to Microservices

### 14.1 The monolith and its problems

A **monolith** is "a single logical executable": the server application handles HTTP requests, runs domain logic, uses the database and builds HTML views. Any change means **building and deploying a new version of the whole application.** [MF]

Two frustrations: [MF]
- **"Change cycles are tied together"**: a small change needs a rebuild and redeploy of the whole monolith.
- **"Scaling requires scaling of the entire application rather than parts of it that require greater resource."**
- Also, **module boundaries decay** over time.

### 14.2 Definition

There is **no precise definition**. The microservice style develops **one application as "a suite of small services, each running in its own process"**, communicating with **lightweight mechanisms, often an HTTP resource API.** Services are **built around business capabilities** and are **"independently deployable by fully automated deployment machinery."** Central management is minimal; services may use **different languages and data stores.** [MF]

### 14.3 Nine characteristics (principles)

[MF]
1. **Componentization via services:** a **component** is a unit of software that is **independently replaceable and upgradeable**. A **library** is linked in and called **in memory**; a **service** is an **out-of-process** component called by **web request or RPC**. Main reason for services: **independent deployment**. Remote calls cost more, so APIs must be **coarser-grained**.
2. **Organized around business capabilities:** **cross-functional teams** own a full stack for one business area, not one technology layer (UI, logic, database).
3. **Products not projects:** a team owns a product for its whole life ("**you build, you run it**", Amazon).
4. **Smart endpoints and dumb pipes:** services hold the logic and use simple RESTish protocols or a light message bus, not a smart ESB. The pipe "acts as a message router only."
5. **Decentralized governance:** "the right tool for the job"; teams share proven tools, not written standards.
6. **Decentralized data management:** **"each service manage[s] its own database"** (**polyglot persistence**). **Distributed transactions are avoided**; services use **eventual consistency with compensating operations.**
7. **Infrastructure automation:** continuous delivery, automated tests and deployment.
8. **Design for failure:** "applications need to be designed so that they can tolerate the failure of services"; clients **degrade gracefully** (Netflix Simian Army). This is a **cost** compared with a monolith.
9. **Evolutionary design:** decomposition controls change; services are often **replaced, not evolved**; "drive modularity through the pattern of change."

### 14.4 Service decomposition

[MF]
- **Split by business capability**, not by technical layer.
- **Conway's law (1968):** an organization "will produce a design whose structure is a copy of the organization's communication structure." Teams by layer give layered systems; teams by capability give capability-based services.
- **Split by change:** things that **change together belong in one service.** If two services always change together, **merge** them.
- **Size:** no fixed rule; Amazon's **"two pizza team"** (about a dozen people) is the largest reported.
- **Risk:** boundaries are hard to get right; **refactoring across service boundaries is harder** than in-process. One approach: **start with a monolith and split later.** A good in-process interface is usually **not** a good service interface.

**Microservices vs SOA (from the sources):** both build systems from services. SOA (Hwang) used **ESBs, WS-\* standards and BPEL orchestration**; microservices prefer **smart endpoints and dumb pipes**, **decentralized governance and data**, and **independent deployment**. [H p.279-290; MF]

### 14.5 Monolith vs microservices

| | Monolith | Microservices |
|---|---|---|
| Unit of deploy | One executable | Many independent services |
| Change | Whole app rebuilt and redeployed | One service redeployed |
| Scaling | Whole app | Only the service under load |
| Data | One shared database | Each service owns its data |
| Calls | In-memory function calls | Remote calls (network: see the eight fallacies) |
| Consistency | Local transactions | Eventual consistency, compensation (sagas) |
| Failure | One process | Partial failure; design for failure |
[MF; SL s87, s99, s101]

---

## 15. Inter-Service Communication

Services communicate **synchronously** (request-response: REST, gRPC) or **asynchronously** (message queues, pub-sub). Each remote call meets the **eight fallacies**, so use **timeouts, retries with idempotency, circuit breakers and service discovery.** [SL s88-92]

### 15.1 REST

See Sec. 11.2: resources by URI, uniform HTTP verbs, self-descriptive messages, stateless. Usually **JSON or XML over HTTP**. Simple, cacheable, browser-testable. [H p.273-275]

### 15.2 gRPC

In gRPC, **"a client application can directly call a method on a server application on a different machine as if it were a local object."** It is built around a **service definition** that lists methods with parameters and return types. The **server** implements the methods and runs a gRPC server; the **client** has a local **stub** with the same methods. gRPC works **across languages** (e.g. Java server, Go or Python clients). [GR]

**Protocol Buffers** are the default **IDL** "for describing both the service interface and the structure of the payload messages," and the **message interchange format**. A message is "a small logical record of information containing a series of name-value pairs called fields," defined in a `.proto` file; **protoc** generates data-access classes. Recommended version: **proto3**. [GR]

```proto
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
[GR]

**Four kinds of method:** [GR]

| Kind | Behavior | Signature |
|---|---|---|
| **Unary** | One request, one response, "just like a normal function call" | `rpc SayHello(HelloRequest) returns (HelloResponse);` |
| **Server streaming** | One request; client reads a **stream** of replies; order kept | `rpc LotsOfReplies(HelloRequest) returns (stream HelloResponse);` |
| **Client streaming** | Client writes a stream, then waits for one response | `rpc LotsOfGreetings(stream HelloRequest) returns (HelloResponse);` |
| **Bidirectional streaming** | Both send streams; the two streams are **independent** | `rpc BidiHello(stream HelloRequest) returns (stream HelloResponse);` |

**Core concepts:** [GR]
- **Synchronous vs asynchronous:** blocking calls are "the closest approximation to the abstraction of a procedure call"; networks are asynchronous, so non-blocking calls are also offered.
- **Deadlines/timeouts:** the client sets how long it waits; if exceeded, the RPC ends with **DEADLINE_EXCEEDED**.
- **Cancellation:** client or server can cancel at any time; **"Changes made before a cancellation are not rolled back."**
- **Metadata:** key-value pairs about a call (e.g. authentication).
- **Channel:** "provides a connection to a gRPC server on a specified host and port"; used to create a stub.

### 15.3 Message queues

See Sec. 12: the sender puts a message on a **queue or topic**; brokers route it. Benefits: **time-decoupled delivery**, **load balancing** across workers, buffering of load spikes, **fault tolerance** with message backup. Standards: **JMS (API), AMQP (wire format).** [H p.290-291]

### 15.4 Choosing a style

| | REST | gRPC | Message queue / pub-sub |
|---|---|---|---|
| Pattern | Synchronous request-response | Synchronous or asynchronous RPC, with streaming | **Asynchronous** |
| Contract | URIs + HTTP verbs | `.proto` service definition (IDL) | Message format + topic/queue name |
| Payload | Text (JSON, XML) | **Binary** Protocol Buffers | Any |
| Coupling | Caller waits for callee | Caller waits (unless async) | **Producer and consumer decoupled in time** |
| Good for | Public APIs, browsers | Internal service-to-service, streams | Events, background work, load leveling |
[H p.273-291; GR; SL s89, s92]

---

## 16. Serverless Computing and FaaS

### 16.1 Definitions

**Serverless computing** "refers to the concept of building and running applications that do not require server management." It **does not mean there are no servers**: the provider runs them. [CN]

- **Function-as-a-Service (FaaS):** "typically provides event-driven computing." Developers "deploy small units of code to the FaaS, which are executed as needed as discrete actions." Examples: **AWS Lambda, Azure Functions.**
- **Backend-as-a-Service (BaaS):** "third-party API-based services that replace core subsets of functionality in an application." [CN]

### 16.2 Benefits

[CN]
- **Zero server ops:** no provisioning, updating or managing server infrastructure.
- **Flexible scalability:** the platform "can instantly and precisely scale to handle each individual incoming request"; there is **no pre-planned capacity**.
- **No compute cost when idle:** "no charge when code is not running" (storage still costs).
- FaaS is **"the most granular 'pay-as-you-go' computing model"**; functions are **stateless and ephemeral**.

### 16.3 Processing model

[CN]
- **Event sources:** "trigger or stream events into one or more function instances."
- **Function instances:** one function or microservice, **scaled with demand**.
- **FaaS controller:** deploys, controls and monitors function instances and their sources.
- **Platform services (BaaS).**
- **Trigger:** a request to execute a function. **Invocation:** the act of executing it.
- **Lifecycle:** code + specification → **builder** makes an artifact (binary, package or container image) → controller **deploys** and scales instances by event load. **Publish** makes an **immutable version**; **aliases** ("beta", "production") route traffic, e.g. **90% stable, 10% beta (canary update).**
- **Invocation types:** synchronous request (req/rep); **asynchronous message queue (pub/sub)**; message/record streams; batch jobs.
- **Function definition** includes **execution timeout**, CPU and memory, **dead letter queue**, and execution semantics (**at least once, at most once, exactly once**).

### 16.4 When to use it

**Good fit** when the workload is: **asynchronous, concurrent, easy to parallelize**; **infrequent or sporadic**; **stateless and ephemeral** without a need for instant cold start; **highly dynamic**. Use cases: multimedia processing, database change data capture, IoT sensor messages, stream processing, chat bots, batch and scheduled jobs, HTTP REST APIs, mobile backends, business logic, CI pipelines. [CN]

**Drawbacks:** less mature documentation, **harder debugging**, potentially **slower response times**, **lack of standardization**, **platform lock-in**. **Cold start:** "could be a performance issue if the runtime removes all instances of a function when idle." **Cold start** = start from an **undeployed** state; **warm start** = from a stopped but deployed state. [CN]

### 16.5 Serverless vs other cloud-native models

| | Container orchestration (CaaS) | PaaS | Serverless (FaaS) |
|---|---|---|---|
| Examples | Kubernetes, Docker Swarm, Mesos | Cloud Foundry, OpenShift, Heroku | AWS Lambda, Azure Functions |
| Control | Most | Less (no OS control) | Least |
| Ops burden | **More**: OS patches, load balancing, scaling, monitoring | Platform does most | **"lowest requirement for infrastructure management"** |
| Weakness | Longer start-up times | Vendor lock-in | Cold starts, debugging, lock-in |
[CN]

---

## 17. Cloud Programming Models: Parallel and Distributed Paradigms

### 17.1 Parallel and distributed programs

A **parallel and distributed program** is a parallel program running on a distributed computing system. **Distributed computing system:** computers connected by a network for a common job. **Parallel computing:** simultaneous use of **more than one engine** (networked or not). **Users gain lower response time; the system gains throughput and utilization.** [H p.343-344]

**System issues** in running a parallel program: [H p.344]
- **Partitioning:** **computation partitioning** (split the program into tasks that can run concurrently) and **data partitioning** (split input or intermediate data).
- **Mapping:** assign parts or pieces to workers (**resource allocator**).
- **Synchronization:** prevent **race conditions** and manage **data dependency**.
- **Communication:** triggered when intermediate data goes to workers.
- **Scheduling:** when tasks outnumber workers, the **scheduler picks the next task** by a **scheduling policy**; the **allocator** does the actual mapping.

**Why paradigms:** handling this data flow by hand is slow and needs special skill. Paradigms **hide the data flow** behind an abstraction. Goals: (1) **programmer productivity**, (2) **shorter time to market**, (3) **efficient use of resources**, (4) **higher throughput**, (5) **higher abstraction**. Main examples: **MapReduce, Hadoop, Dryad**; their **loose coupling** suits VMs and gives **better fault tolerance and scalability**. [H p.344-345]

### 17.2 MapReduce

**MapReduce** is a software framework for parallel and distributed computing on **large data sets**. The user writes only **two functions, Map and Reduce**; the framework **hides partitioning, mapping, synchronization, communication and scheduling.** The user fills a **Spec** object (input/output files, tuning parameters, function names) and calls **MapReduce(Spec, &Results)**. [H p.345-346]

![Hwang Fig. 6.1: MapReduce framework](img/cndc_h6_1.png)
*Fig. 6.1 [H p.345].*

**Logical data flow:** input = **(key, value)** pairs (e.g. key = line offset, value = line). **Map** turns each pair into **zero or more intermediate (key, value) pairs**, in parallel. The library **sorts** them and **groups** values by key → **(key, [values])**. **Reduce** processes each group in parallel and outputs (key, value) pairs. [H p.346-347]

**Formal notation:** [H p.348]
- Map: (key1, val1) → List(key2, val2)
- Reduce: (key2, List(val2)) → List(val2)

**Worked example - word count** [H p.347-348]. Input: line 1 "most people ignore most poetry", line 2 "most poetry ignores most people".

![Hwang Fig. 6.3: word-count data flow](img/cndc_h6_3.png)
*Fig. 6.3 [H p.347].*

1. **Map:** each word → (word, 1), e.g. (most, 1), (people, 1), (ignore, 1).
2. **Sort:** pairs ordered by key.
3. **Group:** (most, [1,1,1,1]), (people, [1,1]), (poetry, [1,1]), (ignore, [1]), (ignores, [1]).
4. **Reduce:** sum → (most, 4), (people, 2), (poetry, 2), (ignore, 1), (ignores, 1).

**Strategy for MapReduce problems:** after grouping, **each key is unique**, so **first find the unique key**; the intermediate value follows. [H p.348]

| Problem | Unique key | Intermediate value |
|---|---|---|
| 1. Count each word | Each word | Number of occurrences (1) |
| 2. Count words of the same size | Each word (book's answer) | Size of the word |
| 3. Count anagrams | **Alphabetically sorted letters** (e.g. "listen" → "eilnst") | Number of occurrences |
[H p.348]

**Trap (Problem 2):** the book prints key = word, value = size. To count words per size, the grouping key must be the **size** (key = word length, value = 1). Write the book's answer only if the examiner follows the book, and state the correction.

**Actual data and control flow (11 steps):** [H p.348-351]
1. **Data partitioning:** split input (in GFS) into **M pieces = M map tasks**.
2. **Computation partitioning:** implicit; the library **forks copies** of the user program.
3. **Master and workers:** one copy is the **master**; it assigns map and reduce tasks to **idle workers**.
4. **Read input:** each map worker reads its **input split**.
5. **Map function:** produces intermediate pairs.
6. **Combiner (optional):** runs the Reduce code **locally on each map worker** to **cut network traffic**.
7. **Partitioning function:** splits each map worker's output into **R regions** (R = reduce tasks) so **identical keys go to the same region**, e.g. **Hash(key) mod R**. Region locations go to the master.
8. **Synchronization:** reduce workers start communication **only when all map tasks finish**.
9. **Communication:** reduce worker i reads **region i of all map workers** by RPC: **all-to-all communication, a major bottleneck** (network congestion).
10. **Sorting and grouping:** on the reduce worker, by key.
11. **Reduce function:** for each unique key; output to files.

![Hwang Fig. 6.4: partitioning function links map and reduce workers](img/cndc_h6_4.png)
*Fig. 6.4 [H p.350].*

**Compute-data affinity:** Google's MapReduce (in C) runs on **GFS**, which already stores files as **64 MB blocks** on nodes. The framework **sends the Map program to the nodes that hold the data**: **"sending computation toward data rather than sending data toward computation."** [H p.351]

**Iterative MapReduce (Twister):** MapReduce communicates through **files** and sends **full data**; MPI sends only the **δ (change)**. Twister **streams data between steps without disk** and uses **long-running processes** for the δ flow; it separates **static data (never reloaded)** from **dynamic δ data**. Faster (about **20x Hadoop** on PageRank, ClueWeb) but with **poorer fault tolerance**. [H p.351-355]

### 17.3 Hadoop

**Hadoop** = Apache's open-source **Java** MapReduce, on **HDFS** instead of GFS. Two layers: **MapReduce engine** (computation) over **HDFS** (storage). [H p.355]

![Hwang Fig. 6.11: HDFS and MapReduce in Hadoop](img/cndc_h6_11.png)
*Fig. 6.11 [H p.357].*

**HDFS:** [H p.355-357]
- **Master/slave:** one **NameNode** (metadata, namespace, block-to-DataNode mapping) and many **DataNodes** (store and serve blocks).
- Files split into **64 MB blocks**.
- **Fault tolerance:** failure is common on cheap hardware. **Block replication** (default factor **3**); **replica placement**: one on the original node, one on another node **in the same rack**, one on a node **in a different rack** (reliability vs inter-rack cost); **Heartbeat** (node alive) and **Blockreport** (list of blocks) messages to the NameNode.
- **High throughput over latency:** built for **batch**; large blocks mean **less metadata** and **fast streaming reads**. **Security was not supported.**
- **Read:** client asks NameNode for block locations → reads each block from the **closest DataNode**.
- **Write:** client asks NameNode to **create** the file → blocks go to a **data queue**; a **data streamer** gets a DataNode list → block written to the first DataNode, which **forwards it in a pipeline** to the next until all replicas exist.

**MapReduce engine:** one **JobTracker** (master: monitors jobs, assigns tasks) and many **TaskTrackers** (run map/reduce tasks). Each TaskTracker has **slots = N CPUs x M threads**. **One map task per data block.** [H p.357-358]

**Running a job:** [H p.358-359]
1. **Submission:** user node gets a **job ID**, computes **input splits**, copies JAR, config and splits, calls **submitJob()** (started by **runJob(conf)**).
2. **Task assignment:** **one map task per split**, placed with **data locality**; reduce tasks (number set by user) placed **without locality**.
3. **Execution:** TaskTracker copies the JAR and runs the task in a **JVM**.
4. **Running check:** **heartbeats** tell the JobTracker the TaskTracker is alive and free.

### 17.4 Other paradigms (brief)

**Dryad (Microsoft):** a job is a **DAG** - vertices are programs, edges are data channels - so the **data flow is arbitrary**, unlike fixed MapReduce. A **job manager** builds the graph and schedules it; a **name server** lists resources; data moves on channels **without the job manager**. **DryadLINQ** compiles LINQ queries to Dryad. **Sawzall** and **Pig Latin** are high-level data analysis languages on MapReduce. [H p.359-367]

### Exam practice - Unit II

1. List the W3C properties of SOA. (5) Compare SOA with component models such as CORBA. (5)
2. Explain the four REST principles. (6) Explain REST with the Amazon S3 example. (4)
3. Explain SOAP, WSDL and UDDI with Fig. 5.2. (6) Compare REST and SOAP. (4)
4. Explain the three-tier architecture. (5) What is an enterprise service bus? Explain with Fig. 5.6. (5)
5. Explain publish-subscribe and how it supports event-driven programming. (5) Compare JMS and AMQP; define time-decoupled delivery. (5)
6. What is workflow in SOA? Explain the two-level programming model. (5) Explain the workflow execution engine issues and DAG workflows. (5)
7. Give two problems of a monolith and define microservices. (4) Explain any six characteristics of a microservice architecture. (6)
8. How do you decompose an application into services? Explain Conway's law. (5) Compare monolith and microservices. (5)
9. Explain gRPC and Protocol Buffers with a .proto example. (5) Explain the four gRPC method types. (5)
10. Compare REST, gRPC and message queues for inter-service communication. (6) Explain deadlines and cancellation in gRPC. (4)
11. Define serverless, FaaS and BaaS. (4) Explain the serverless processing model and cold start. (6)
12. List the system issues in running a parallel program. (5) Give five motivations for programming paradigms. (5)
13. Explain the MapReduce logical data flow with word count for "most people ignore most poetry / most poetry ignores most people". (6) Give the key and value for counting anagrams. (4)
14. Explain the 11 steps of MapReduce actual data and control flow. (6) Explain the partitioning and combiner functions. (4)
15. Explain the HDFS architecture, replica placement and the write operation. (6) Explain how Hadoop runs a job. (4)

---

# Appendix: Revision Notes

**Paradigms:** centralized (one OS, tightly coupled) / parallel (shared memory or message passing) / distributed (autonomous, private memory, message passing) / cloud (centralized or distributed, virtualized). HPC = speed (flops); HTC = tasks per unit time. DoP: BLP → ILP → DLP → TLP → JLP.

**Technology:** multicore: private L1, shared L2; Niagara II 8 x 8 = 64. Fine-grain MT switches each cycle; coarse-grain after many; SMT mixes threads in one cycle. Memory 4x/3 years, disk 10x/8 years, memory wall. LAN client-server, SAN server-storage, NAS client-storage. VM: native (bare-metal, privileged), hosted (nonprivileged, host OS unchanged), dual-mode. Ops: multiplex, suspend, provision, migrate; utilization 5-15% → 60-80%. Data center: IT 30%, chiller 33%, UPS 18%, CRAC 9%, other 7%.

**System models:** clusters (SSI, VPN gateway, MPI), P2P (overlay: unstructured flooding / structured), grids (static, virtual organizations, OGSA), clouds (elastic, SLA). Grid = static resources; cloud = elastic.

**Cloud basics:** Buyya and NIST definitions. Characteristics: pay-per-use, elastic, self-service, virtualized. Roots: hardware, Internet tech, distributed computing, systems management. Virtualization benefits: isolation, consolidation, migration. ESXi (ballooning), Xen (paravirtualization), KVM (kernel module, HW-assisted). MAPE-K. IaaS (EC2) / PaaS (AppEngine) / SaaS (Salesforce). Public, private, community, hybrid (cloud-bursting). Features: self-service, metering, elasticity, customization. EC2 SLA 99.95% → 10% credit. Risks: security/legal location, lock-in (CCIF, UCI, OVF), availability (SLA), energy (1.3 + 1.3 MW = USD 2.6 M).

**Fallacies:** reliable, zero latency, infinite bandwidth, secure, fixed topology, one admin, zero transport cost, homogeneous. Fix: timeouts, backoff, idempotency, circuit breaker, batching, compression, mTLS, discovery, versioned APIs, open standards.

**CAP:** during a partition choose C or A; P is mandatory. CP: ZooKeeper, etcd, Spanner. AP: Cassandra, DynamoDB, DNS. R + W > N → consistent reads. PACELC: else Latency vs Consistency. Sagas, CRDTs, chaos testing.

**Cloud-native / 12 factors:** microservices, containers, orchestration, immutable infra, CI/CD, design for failure. Codebase, Dependencies, Config, Backing services, Build-release-run, Processes, Port binding, Concurrency, Disposability, Dev/prod parity, Logs, Admin processes.

**SOA:** logical view, message, description, granularity, network, platform-neutral. REST: URI, uniform verbs (PUT create, GET read, POST update state, DELETE), self-descriptive, stateless. SOAP envelope/header/body; WSDL; UDDI; XML overhead 4-10x. Three-tier: presentation, logic, data.

**MOM:** ESB, brokers, queues (master-worker), pub-sub (topics, content filter, many-to-many, events). JMS = API, AMQP = wire format. Time-decoupled delivery.

**Workflow:** programming the interaction between services; two-level model; BPEL (control flow, orchestration); spec + engine; DAG, pipeline; functional vs data parallelism; Swift implicit parallel.

**Microservices:** suite of small services, own process, lightweight comms, business capability, independent deploy. Nine traits; decentralized data (eventual consistency); smart endpoints dumb pipes; Conway's law; split by change.

**Communication:** REST (JSON/HTTP), gRPC (stub, Protobuf IDL, unary / server / client / bidi streaming, deadlines, cancel not rolled back), queues (asynchronous, decoupled).

**Serverless:** no server management; FaaS event-driven, BaaS APIs. Zero ops, per-request scaling, no idle cost. Event source → trigger → function instance; canary aliases. Cold start. Fit: async, sporadic, stateless.

**Paradigms:** partitioning, mapping, synchronization, communication, scheduling. MapReduce: Map (k1,v1) → list(k2,v2); sort, group; Reduce (k2, list(v2)) → list(v2). Combiner local; partition Hash(key) mod R; all-to-all shuffle bottleneck; computation to data (64 MB blocks). Twister iterative δ flow. HDFS NameNode/DataNodes, replication 3 (same node, same rack, other rack), heartbeat/blockreport, pipeline write. JobTracker/TaskTracker, slots = N x M.
