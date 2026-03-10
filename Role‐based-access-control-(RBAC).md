Below is a **structured, security testing environment and experiment plan** tailored to **Fix-and-Ride** RBAC application (USER + ADMIN roles)**.


# 1. Testing Environment Architecture

## Logical Test Topology

```
Attacker Machine (Kali Linux / Browser + Burp)
        |
        | HTTP/HTTPS
        v
Spring Boot Application (Localhost)
        |
        v
Database (Sqlite3)
```

---

## Components that are Use

| Component               | Purpose                          |
| ----------------------  | -------------------------------- |
| Spring Boot application | Target system                    |
| Docker                  | Isolation and reproducibility    |
| SQLite                  | Backend DB                       |
| Postman                 | API manipulation                 |
| Burp Suite Community    | Intercept & modify requests      |
| OWASP ZAP               | Automated vulnerability scanning |
| Kali Linux (optional)   | Attack simulation                |
| JMeter                  | Load and abuse testing           |

---

# 2. Experimental Design Overview

experiments that has been simulate:

1. Vertical privilege escalation
2. Horizontal privilege escalation
3. Broken access control
4. Token manipulation attacks
5. Session hijacking simulation
6. Business logic abuse
7. Brute force attack simulation
8. Rate limit testing
9. IDOR testing
10. Admin panel exposure test

---

# 3. Experiment List with Execution Steps

---

## Experiment 1 — Vertical Privilege Escalation

### Objective

Determine whether a USER can access ADMIN endpoints.

### Method

1. Login as USER.
2. Captured JWT/session cookie using:

   * Browser DevTools or Burp
3. Manually call admin endpoints:

   ```
   GET /admin/users
   GET /admin/orders
   DELETE /admin/user/{id}
   ```

Use:

* Postman
* curl
* Burp Repeater

### Expected Secure Behavior

HTTP 403 Forbidden

### Vulnerable Behavior

HTTP 200 OK

### What to Document

* Response codes
* Response body
* Logs
* Screenshots

---

## Experiment 2 — Horizontal Privilege Escalation (IDOR)

### Objective

Check if a user can access another user's purchase.

### Method

1. Create:

   * User A
   * User B
2. Login as User A
3. Access:

   ```
   GET /orders/{orderIdOfUserB}
   ```

Modify order ID manually in Postman.

### Secure Behavior

403 or 404

### Vulnerable Behavior

200 with User B’s data

This demonstrates Broken Access Control.

---

## Experiment 3 — JWT Manipulation

### Objective

Test if token signature validation is properly implemented.

### Method

1. Decode JWT at jwt.io
2. Modify:

   ```
   "role": "USER"
   ```

   to:

   ```
   "role": "ADMIN"
   ```
3. Re-send modified token.

### Secure Behavior

Invalid signature → 401 Unauthorized

### Vulnerable Behavior

Access granted

If vulnerable, signature verification is broken.

---

## Experiment 4 — Expired Token Reuse

### Objective

Test session invalidation policy.

### Method

1. Login and get token.
2. Wait until expiration.
3. Try using old token.
4. Try logout → reuse token again.

### Secure Behavior

401 Unauthorized

### Vulnerable Behavior

Token still valid

---

## Experiment 5 — Brute Force Login Test

### Objective

Test login rate limiting.

### Tool

Hydra (optional) or JMeter

Example:

```
hydra -l testuser -P passwords.txt http-post-form "/login:username=^USER^&password=^PASS^:Invalid"
```

### Secure Behavior

Account lockout or rate limit

### Vulnerable Behavior

Unlimited attempts allowed

---

## Experiment 6 — Business Logic Abuse (Purchase Manipulation)

### Objective

Test whether price or quantity can be modified.

### Method

1. Intercept purchase request in Burp.
2. Modify:

   * price
   * quantity
   * discount
3. Forward modified request.

### Secure Behavior

Server recalculates price

### Vulnerable Behavior

Modified price accepted

---

## Experiment 7 — Admin Endpoint Enumeration

### Objective

Discover hidden admin endpoints.

### Tool

OWASP ZAP spider

Scan:

```
/admin/*
/manage/*
/internal/*
```

### Goal

Check if any endpoint lacks authorization annotation.

---

## Experiment 8 — CSRF Protection Test

### Objective

Check if state-changing endpoints require CSRF token.

### Method

1. Disable CSRF in config (if applicable).
2. Send POST from external HTML form.
3. Observe if request succeeds.

### Secure Behavior

403 or CSRF token required

---

## Experiment 9 — Concurrent Purchase Race Condition

### Objective

Test transactional integrity.

### Tool

JMeter

1. Send 50 concurrent purchase requests.
2. Monitor stock values.

### Secure Behavior

Stock decremented correctly

### Vulnerable Behavior

Negative stock or inconsistent data

---

## Experiment 10 — Logging and Audit Validation

### Objective

Check accountability.

### Method

Perform:

* Failed login
* Role change
* Admin delete user

Then inspect logs.

### Evaluate

* Is action logged?
* Is timestamp recorded?
* Is user ID recorded?

---

# 4. Metrics You Should Collect

| Metric                    | Why                         |
| ------------------------- | --------------------------- |
| Response code             | Access control validation   |
| Time to block brute force | Rate limiting effectiveness |
| Log completeness          | Accountability              |
| Token expiration behavior | Session management          |
| Data leakage volume       | Impact assessment           |

---

# 5. Structure for Your Academic Report

Use this structure:

1. Testing Environment Setup
2. Experimental Design
3. Attack Simulation Procedures
4. Results
5. Risk Evaluation
6. Mitigation Recommendations
7. Conclusion

---

# 6. Optional: Advanced Academic Angle

To strengthen your paper:

* Map each experiment to OWASP Top 10
* Map risks to CIA triad
* Compare static RBAC vs ABAC
* Include attack tree diagram
* Include DFD (Data Flow Diagram)

---

# Example Academic Wording

Instead of saying:

> I tested admin access.

Write:

> A controlled vertical privilege escalation experiment was conducted by invoking administrative REST endpoints using a valid non-privileged JWT token.
