### next

* TODO: Replace this bullet point with an actual description of a change.

### 1.9.0

* Upgraded PostgreSQL to 18.7 (#41)

### 1.8.0

* Upgraded PostgreSQL to 18.6 (#40)

### 1.7.0

* Upgraded to node.js 26 (#39)

### 1.6.0

* Upgraded PostgreSQL to 18.4 (#38)

### 1.5.0

* Upgraded to node.js 25 (#37)
* Upgraded the test suite to stanza.io 10.3 (#37)

### 1.4.0

* Upgraded PostgreSQL to 18.3 (#36)

### 1.3.0

* Upgraded PostgreSQL to 18.2 (#35)

### 1.2.1

* Upgraded to Ubuntu 24.04 on Github Actions (#34)

### 1.2.0

* Upgraded to PostgreSQL 15.2 and Redis 7.0 (#17)
* Upgraded PostgreSQL to 16.4 (#19)
* Upgraded PostgreSQL to 16.6 (#20)
* Upgraded PostgreSQL to 17.2 (#21)
* Upgraded PostgreSQL to 17.4 (#22)
* Upgraded PostgreSQL to 17.5 (#23)
* Upgraded PostgreSQL to 17.6 (#25)
* Upgraded PostgreSQL to 18.1 (#31)

### 1.1.0

* Migrated from Travis CI to Github Actions (#6)

### 1.0.4

* Improved the MAM result manipulation to directly change the XML elements
  instead of using the XMPP parsed variant, this will keep user defined
  non-XMPP custom XML elements (stanzas) in place

### 1.0.3

* Added a testing chat client to debug bugs and the implementation easily
* Corrected the MAM result matching and made it more robust to varying element
  order

### 1.0.2

* Do not remove the meta.user data from a MUC packet in order to not interfere
  with other modules (eg. mod_mam2sidekiq)

### 1.0.1

* Corrected a module boot up configuration bug, we just fall back to the
  original [mod_read_markers](https://github.com/hausgold/ejabberd-read-markers)
  solution

### 1.0.0

* Initial release of the ejabberd-unread (mod_unread) module
* Implementation of the initial concept (IQ handler, database (SQL) backend)
* Added a simple test suite to verify the functional state of the module
