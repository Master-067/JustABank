**# LAB-01: Registration Security Test Cases**

| ID     | Test Case                       | Expected Secure Behaviour              |
| ------ | ------------------------------- | -------------------------------------- |
| REG-01 | Valid registration              | HTTP 201                               |
| REG-02 | Duplicate username              | Reject duplicate                       |
| REG-03 | Duplicate email                 | Reject duplicate                       |
| REG-04 | Password mismatch               | HTTP 400                               |
| REG-05 | Weak password                   | Reject weak password                   |
| REG-06 | Missing username                | HTTP 400                               |
| REG-07 | Missing email                   | HTTP 400                               |
| REG-08 | Unexpected fields               | Reject or safely ignore                |
| REG-09 | Excessive registration attempts | Apply rate limiting                    |
| REG-10 | Password storage                | Store password hashes, never plaintext |

## Evidence to Collect

For each test, record:

- Test ID
- Target application
- HTTP request
- HTTP response
- Status code
- Actual behaviour
- Expected behaviour
- Security impact
- Remediation

## Testing Progress

- [ ] REG-01 Valid registration
- [ ] REG-02 Duplicate username
- [ ] REG-03 Duplicate email
- [ ] REG-04 Password mismatch
- [ ] REG-05 Weak password
- [ ] REG-06 Missing username
- [ ] REG-07 Missing email
- [ ] REG-08 Unexpected fields
- [ ] REG-09 Registration rate limiting
- [ ] REG-10 Password storage verification
