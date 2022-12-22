# Security model
## Threat Model Information
**Application Version:** 1.0

**Description:** Web chat app for users, that provides an easy-to-use experience. Find friends, create group chats, and communicate. As this is the first version of the web app, the functionality will be limited for now. We are working on updates, right now and will deliver it to you soon.

**Document Owner:** Denys Rudyk
**Participants:** Andrii Pryima
**Reviewer:** Marian Soloshchak

## External Dependencies
| Dependency | Description |
| --- | --- |
| Firestore | Similar to how Firebase Authentication makes it easy for you to authenticate your users, Firebase Security Rules for Cloud Storage makes it easy for you to authorize users and validate requests. Cloud Storage Security Rules manage the complexity for you by allowing you to specify path based permissions. In just a few lines of code, you can write authorization rules that restrict Cloud Storage requests to a certain user or limit the size of an upload. |
| Firebase | Firebase is an app development platform that helps you build and grow apps and games users love. Backed by Google and trusted by millions of businesses around the world. |

## Entry Points

| Name | Description | Trust Levels
| -- | -- | -- |
| HTTPS Port | The web chat app website will be only accessible via login flow. All pages within the chat app are layered on this entry point. | Anonymous Web User, User with Valid Login Credentials, User with Invalid Login Credentials |
| Login Page | Users, that are already registered, or want to? must log in to the web chat app website before they can carry out any of the use cases. | Anonymous Web User, User with Login Credentials, User with Invalid Login Credentials |
| Login Function | The login function accepts user-supplied credentials and compares them with those in the database. | User with Valid Login Credentials, User with Invalid Login Credentials |
| Chat app home page | The home page for the web chat app website is the entry point for all users. | User with Valid Login Credentials |

## Assets

| Name | Description | Trust Levels |
| -- | -- | -- |
| Users with Valid Login Credentials | Assets relating to users with Valid Login Credentials. |  |
| User Login Details | The login credentials that a user will use to log into the chat web app. | User with Valid Login Credentials, Database Server Administrator, web server User Process, Database Read User, Database Read/Write User |
| Personal Data | The web chat app website will store personal information relating to the users. | Database Server Administrator, Website Administrator, web server User Process, Database Read User, Database Read/Write User |
| System | Assets relating to the underlying system. |  |
| Availability of Web chat app | The web chat app website should be available 24 hours a day and can be accessed by all users. | Database Server Administrator, Website Administrator |
| Ability to Execute Code as a web server User | This is the ability to execute source code on the web server as a web server user. | Website Administrator, web server User Process |
| Ability to Execute SQL as a Database Read User | This is the ability to execute SQL select queries on the database, and thus retrieve any information stored within the Web chat app database. | Database Server Administrator, Database Read User, Database Read/Write User |
| Ability to Execute SQL as a Database Read/Write User | This is the ability to execute SQL. Select, insert, and update queries on the database and thus have read and write access to any information stored within the chat app database. | Database Server Administrator, Database Read/Write User |
| Website | Assets relating to the web chat app website. |  |
| Login Session | This is the login session of a user to the Web chat app website. | User with Valid Login Credentials |
| Access to the Database Server | Access to the database server allows you to administer the database, giving you full access to the database users and all data contained within the database. | Database Server Administrator |
| Ability to Create Users | The ability to create users would allow an individual to create new users on the system. | Website Administrator |
| Access to Audit Data | The audit data shows all auditable events that occurred within the Web chat application by all users. | Website Administrator |

## Trust Levels

| Name | Description |
| -- | -- |
| Anonymous Web User | A user who has connected to the web chat app but has not provided valid credentials.
| User with Valid Login Credentials | A user who has connected to the web chat app and has logged in using valid login credentials. |
| User with Invalid Login Credentials | A user who has connected to the web chat app and is attempting to log in using invalid login credentials. |
| Database Server Administrator | The database server administrator has read and write access to the database that is used by the web chat app. |
| Website Administrator | The Website administrator can configure the web chat app. |
| Web server User Process | This is the process/user that the web server executes code as and authenticates itself against the database server as.
| Database Read User | The database user account used to access the database for reading access.
| Database Read/Write User | The database user account is used to access the database for read and write access.

## Data Flow Diagram
![Data Flow Diagram](https://user-images.githubusercontent.com/44254379/209220295-9a055de6-6739-440f-8496-6c4ff69f9636.png)

## Mitigation categories

| Category | Description| 
| -- | -- |
| Auditing and Logging | Who did what and when? Auditing and logging refer to how your application records security-related events |
| Authentication | Who are you? Authentication is the process where an entity proves the identity of another entity, typically through credentials, such as a username and password |
| Authorization | What can you do? Authorization is how your application provides access controls for resources and operations |
| Communication Security | Who are you talking to? Communication Security ensures all communication done is as secure as possible |
| Configuration Management | Who does your application run as? Which databases does it connect to? How is your application administered? Do you know how these settings are secured? Configuration management refers to how your application handles these operational issues |
| Cryptography | How are you keeping secrets (confidentiality)? How are you tamper-proofing your data or libraries (integrity)? How are you providing seeds for random values that must be cryptographically strong? Cryptography refers to how your application enforces confidentiality and integrity |
| Exception Management | When a method call in your application fails, what does your application do? How much do you reveal? Do you return friendly error information to end users? Do you pass valuable exception information back to the caller? Does your application fail gracefully? |
| Input Validation | How do you know that the input your application receives is valid and safe? Input validation refers to how your application filters, scrubs, or rejects input before additional processing. Consider constraining input through entry points and encoding output through exit points. Do you trust data from sources such as databases and file shares? |
| Sensitive Data | How does your application handle sensitive data? Sensitive data refers to how your application handles any data that must be protected either in memory, over the network, or in persistent stores |
| Session Management | How does your application handle and protect user sessions? A session refers to a series of related interactions between a user and your Web application |
