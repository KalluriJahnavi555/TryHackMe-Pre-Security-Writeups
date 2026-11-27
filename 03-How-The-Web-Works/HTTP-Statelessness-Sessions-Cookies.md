
## The question that started my learning

While exploring web fundamentals, I came across a statement that HTTP is a stateless protocol.

My immediate question was:

**If HTTP is stateless, how does a website remember that I am logged in?**

And if my browser remembers my browsing history, why is HTTP still considered stateless?

These questions led me to explore several interconnected concepts rather than simply memorising the definition of HTTP.

## Visual Learning Map

<img width="1536" height="1024" alt="adf90efc-a9c6-46b5-8a1a-f1ffdd2acd61" src="https://github.com/user-attachments/assets/45ec36f9-339f-4c08-88c5-eed9ad95ba50" />


## Concepts Explored

- HTTP statelessness
- Application state
- Client-server architecture
- Browser history and cache
- Cookies
- Session identifiers
- Set-Cookie and Cookie headers
- Server-side session stores
- Authentication
- Session management

## What I Understood

HTTP does not automatically remember previous interactions.

When a user successfully logs in, a web application can create a session and associate it with a unique session identifier.

The server sends this identifier to the browser through the Set-Cookie response header.

The browser stores the cookie and includes it in subsequent applicable HTTP requests. The application uses the session identifier to retrieve the associated session information.

HTTP continues to remain stateless, while the application maintains state separately.

## Connecting This to Cybersecurity

Understanding session management also helped me understand why session identifiers need to be protected.

If an attacker obtains a valid authentication session cookie, they may be able to impersonate the authenticated user.

This connects HTTP fundamentals to several security concepts:

| Concept | Security significance |
|---|---|
| Session hijacking | Unauthorized use of a valid session |
| Session fixation | Manipulating a victim into using a known session identifier |
| XSS | Malicious scripts may access unprotected cookies or perform actions within a user's session |
| CSRF | Abusing a browser's authenticated context to trigger unwanted requests |
| HttpOnly | Prevents JavaScript from directly reading the cookie |
| Secure | Restricts cookie transmission to secure connections |
| SameSite | Helps restrict cookies in cross-site requests |
| Session timeout | Limits the lifetime of an authenticated session |

## My Biggest Misconceptions

- Browser history does not make HTTP stateful.
- HTTPS provides encrypted communication but does not automatically maintain application state.
- A persistent network connection does not make HTTP stateful.
- Cookies and sessions are related but are not the same thing.

## Attacker and Defender Perspectives

**Attacker:** Can I obtain or misuse an authenticated session identifier?

**Defender:** How can I protect session identifiers, prevent unauthorized reuse and invalidate compromised sessions?

## Key Takeaway

HTTP is the messenger, not the memory.

Understanding where information is stored, who manages it and how it travels across a system is an important foundation for understanding web security.

This is part of my ongoing cybersecurity learning journey, where I am exploring how individual technologies connect to form larger systems.

*Learning platform: TryHackMe*

*Visualisation: AI-assisted educational illustration*

*Learning status: Foundational understanding; further practical exploration in progress.*
