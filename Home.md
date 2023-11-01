# Remiges Alya

Remiges Alya is an open source web services development framework for Go programmers. It allows programmers to rapidly write web service calls as per our standards and conventions.

## Why do we need it?

There is a superb, powerful, Gin framework for writing web service calls in Go. We have built Alya on top of Gin, without modifying Gin. Alya is necessary because it provides lots of helper functions and other hooks to allow the programmer to build secure, bug-free web service calls without having to re-invent various wheels. All these things could have been developed by you too, but it makes no sense developing this set of components for every project. What we have added:
* middleware which plugs into Gin and intercepts each incoming request and validates the token against [Remiges IDshield](https://github.com/remiges-tech/idshield/wiki) or [Keycloak](https://www.keycloak.org/). Token validation is therefore automatic, and uses Redis to cache valid tokens if Redis is available, reducing load on IDshield. If the token is invalid, the call does not even reach the business logic.
* extensions to [a popular validator library](https://github.com/go-playground/validator) to help validate new data types which the base Validator does not support. For instance, mobile number validation is now possible by integrating with [Google's `libphonenumber`](https://github.com/google/libphonenumber). This allows the programmer to validate all the common types of parameters which the request receives. We're adding new data types every day.
* a library to build the response data structure which the request will return, in the data structure and format we use for our projects. This response format includes support for multi-lingual messages.
* support for long-running queries.
* support for batch processing.