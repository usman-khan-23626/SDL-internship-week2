First PR edit
<div align="center">
  <h1>🛡️ Secure Dev Lab - Ethical Hacking Internship</h1>
  <h3>Week 2: Web Application Mapping & Input Discovery</h3>
  <p><em>Student: Usman Khan | Batch 1</em></p>
  <p><em>Instructor: Saad Rajput | Submission Date: May 1, 2026</em></p>
</div>

<hr />

## 📋 Task Overview
This repository contains the report and practical findings for Week 2 of the Ethical Hacking Internship. The core objective of this week was to understand web application architecture, HTTP communications, and the setup of vulnerable environments for testing.

The task involved setting up a local vulnerable environment, capturing and manipulating HTTP traffic, and understanding the theoretical foundations of web security testing.

## 🛠️ Tools Used
- **Burp Suite:** Used as a proxy to intercept, inspect, and modify HTTP/S traffic.
- **DVWA (Damn Vulnerable Web App):** The target environment for mapping and practical application.
- **Draw.io:** Used for diagramming architectural concepts like HTTP communication and Session management.

<hr />

## 🚀 Practical Tasks Performed

### 1. Vulnerable Web Application Setup
- Successfully set up and configured **DVWA** as the local target environment.

### 2. Endpoint Mapping & Traffic Interception
- Mapped user-controlled endpoints within the application.
- Captured the first HTTP request using **Burp Suite Proxy**.
- Forwarded captured requests to **Burp Suite Repeater** for manual testing and manipulation.

### 3. HTTP Communications & Sessions
- Analyzed browser requests to the website and the corresponding HTTP responses.
- Examined login requests to identify and analyze `Cookie` and `Session` headers.
- Modeled the request/response lifecycle and cookie mechanics using diagramming tools.

### 4. Network Discovery
- Performed and analyzed **DNS (Domain Name System)** requests and results.

<hr />

## 📚 Theoretical Concepts Covered

> [!NOTE]
> **Burp Suite vs. Nmap:** 
> Burp Suite is a web security testing tool for capturing and modifying HTTP/S traffic, while Nmap is a network scanner used for host, port, and service discovery.

- **HTTP Requests/Responses:** A request is data sent by a client asking for a resource; a response is the server's reply (status, headers, content).
- **Common Status Codes:** `200 OK`, `301 Moved Permanently`, `302 Found`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`.
- **Authentication vs. Authorization:** Authentication (AUTHN) verifies identity. Authorization (AUTHZ) determines permissions *after* identity verification.
- **Cookies & Sessions:** Used to remember users, maintain login state, and personalize interactions across stateless HTTP requests.
- **DNS:** Translates human-readable domain names into machine-readable IP addresses.

<hr />

## 🎯 Conclusion
This week's task significantly improved the understanding of how web applications communicate and exactly where user input enters the system. Mapping endpoints, capturing network traffic, and reviewing session tokens are foundational skills crucial for the advanced vulnerability testing that will follow in upcoming weeks.

<div align="center">
  <br />
  <p><i>Report compiled for Secure Dev Lab</i></p>
</div>
