# LAB-01: User Registration Security

## 1. Objective

Understand how user registration APIs work and identify security weaknesses in registration functionality.

## 2. Target Applications

**Vulnerable application**
- Base URL: `http://127.0.0.1:8001`

**Secure application**
- Base URL: `http://127.0.0.1:8002`

## 3. API Endpoint

- Method: POST
- Endpoint: `/api/auth/register/`
- Content-Type: `application/json`

## 4. Testing Tools

- Burp Suite Community Edition
- PowerShell
- Python
- Django REST Framework

## 5. Security Testing Areas

1. Username validation
2. Email validation
3. Password strength
4. Password confirmation
5. Missing required parameters
6. Mass assignment
7. User enumeration
8. Registration rate limiting
9. Password storage security

## 6. Testing Methodology

1. Understand the registration API.
2. Capture a valid registration request.
3. Inspect request parameters.
4. Modify individual parameters.
5. Observe server responses.
6. Compare vulnerable and secure implementations.
7. Identify security weaknesses.
8. Document findings.
9. Recommend remediation.

## 7. Safety

All testing must remain within the local JustABank environment using simulated accounts and data.

## 8. Lab Status

Initial registration API implementation and basic validation testing completed. Detailed security testing is pending.