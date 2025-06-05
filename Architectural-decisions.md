# Documentation of central architectural decisions

The following decisions were discussed and carefully decided by the team through the course of the project.

## (DONE) Runtime and programming language

* Runtime will be _nodejs_ (at least 24.1.0)
* Programming language will be _TypeScript_ (at least 5.8.3)

## (IN DISCUSSION) Framework and libraries

* (PENDING) Fullstack-Framework: _SvelteKit_
* (PENDING) UI Components: _Bits UI_
* (DONE) Database and ORM: _Drizzle_ with _PostgreSQL_ 
* (PENDING) Validation: _zod_
* (PENDING) Hashing: Argon2id via _argon2_ (node), _argon2-browser_ (WASM, Browser), _@noble/hashes_ (Pure JS Fallback)
* (PENDING) Synchronous Encryption for data encryption: AES256 via _crypto_ (node), _Web Crypto API_ (Browser)
* (PENDING) Asynchronous Encryption for key exchange: Crystal KYBER via _@noble/post-quantum_
* (PENDING) Shamir's secret sharing: _secrets.js_

* (PROPOSED) Unit testing: _vitest_
* (PROPOSED) E2E testing: _playwright_