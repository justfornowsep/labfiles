# Stack Trace Forensics Report - PRD-INC-201

## 1. Exception Chain (outermost first)

| Level | Exception class | Role (Wrapper / Root Cause) |
|---|---|---|
| 1 | org.springframework.web.util.NestedServletException | Wrapper |
| 2 | java.lang.NullPointerException | Root Cause |

## 2. First Application Frame (the line YOU own)

- **Class:** com.ecommerce.customer.CustomerProfileService
- **Method:** calculateDiscount
- **Source line:** CustomerProfileService.java:19

## 3. Why the framework frames are noise

Frames under `org.springframework.*` and `org.apache.*` represent servlet dispatch, filter chains, and HTTP request routing boilerplate that wrap the request rather than cause the failure. Frames under `java.base/*` reflect internal JVM reflection and method invocation plumbing used to call the controller handler. Ignoring them isolates `CustomerProfileService.calculateDiscount` at line 19, where a null `CustomerProfile` triggers the `NullPointerException`.