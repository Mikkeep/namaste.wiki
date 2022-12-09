## Information of different vulnerabilities.

### OWASP top 10 mobile vulnerabilities and common ground with our application:

```
1. Improper Platform Usage:
```
    Storing orders in global accessible local file
    Tools such as Drozer can access Android intents without proper authorization
---
```
2.  Insecure Data Storage:
```
    Orders being placed within the app, along the Credit Card numbers
    Possible vulnerability within the local downloaded PDF for Terms & Services, when file has been tampered
---
```
3. Insecure Communication:
```
    No TLS verification, leads to potential MiTM attack
---
```
4. Insecure Authentication:
```
    SQL injection when logging in to the application
    Also in a way, the hard coded credentials within the source code
---
```
5. Insufficient Cryptography:
```
    Flask uses weak key for secret key, used to sign cookies:
        current key: dev
    Can be used for exploiting API endpoints
---
```
6. Insecure Authorization:
```
    Insecure authorization includes possibility to tamper the user actor id from the client requests
---
```
7. Poor Code Quality:
```
    No checks for authenticating any resources.
---
```
8. Code Tampering:
```
    User could redirect the calls to back-end to another server using MiTM proxy This could be legit vulnerability
---
```
9. Reverse Engineering:
```
    Hard coded credentials, vulnerable to reverse engineering attempts.
---
```
10. Extraneous Functionality:
```
    Exposure of back-end methods and vulnerabilities
    User inspects how the back-end communicates with the client and tries to deduct some weak-points from this
    Since communication is important with back-end on the app, some of the logic can be deducted based on front-end.

### Setting up tools

#### Drozer

#### MiTM

### Vulnerability walk-through

#### SQL Injection

#### Insecure data storage

#### 