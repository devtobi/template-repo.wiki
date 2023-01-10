System scope and context - as the name suggests - delimits your system
(i.e. your scope) from all its communication partners (neighboring
systems and users, i.e. the context of your system). It thereby
specifies the external interfaces.

If necessary, differentiate the business context (domain specific inputs
and outputs) from the technical context (channels, protocols, hardware).

The domain interfaces and technical interfaces to communication partners
are among your system's most critical aspects. Make sure that you
completely understand them.

Various options:

-   Context diagrams
-   Lists of communication partners and their interfaces.

#### Business Context ####

Specification of **all** communication partners (users, IT-systems, ...)
with explanations of domain specific inputs and outputs or interfaces.
Optionally you can add domain specific formats or communication
protocols.

All stakeholders should understand which data are exchanged with the
environment of the system.

All kinds of diagrams that show the system as a black box and specify
the domain interfaces to communication partners.

Alternatively (or additionally) you can use a table. The title of the
table is the name of your system, the three columns contain the name of
the communication partner, the inputs, and the outputs.

Add explanation of external domain interfaces.

---

ADD IMAGE OF BUSINESS CONTEXT HERE

| Item | Explanation |
| ------ | ------ |
| Dispatcher (User) | ... |
| External Data Provider (Third-party system) | ... |

#### Technical Context ####

Technical interfaces (channels and transmission media) linking your
system to its environment. In addition a mapping of domain specific
input/output to the channels, i.e. an explanation which I/O uses which
channel.

Many stakeholders make architectural decision based on the technical
interfaces between the system and its context. Especially infrastructure
or hardware designers decide these technical interfaces.

E.g. UML deployment diagram describing channels to neighboring systems,
together with a mapping table showing the relationships between channels
and input/output.

Add explanation of technical interfaces.

---

ADD IMAGE OF TECHNICAL CONTEXT HERE

| Item | Explanation |
| ------ | ------ |
| Browser | Gives access to the front-end part of the application using HTTP protocol and renders the GUI |
| External Data Provider (Third-party system) | Public REST-APIs used to fetch external data |