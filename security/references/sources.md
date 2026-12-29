# Security sources

## security-01

Zero standing privileges is the owner's goal and doesn't come from these sources.

- [OWASP Secrets Management Cheat Sheet, §§2.3–2.4](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Secrets_Management_Cheat_Sheet.md#L23-L32): each identity is limited to the operations it requires, and credentials can be created on demand and tied to a workload's session.
- [OWASP Logging Cheat Sheet, Data to exclude](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Logging_Cheat_Sheet.md#L182-L198): raw tokens, passwords and other secrets should be left out of logs or protected. The passage is about logs and doesn't mention an agent's context.
- [Saltzer and Schroeder, The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html), §I.A.3(f), "Least privilege": narrow authority limits the damage a failure or misuse can do, and it reduces how many privileged components have to be examined. They limit what authority allows, whereas the owner also limits how long it lasts.

## security-02

- [OWASP Authorization Cheat Sheet, Deny by Default and Validate the Permissions on Every Request](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Authorization_Cheat_Sheet.md#L30-L41): each grant has to be explicitly justified, and permissions are enforced consistently on every request.
- [Saltzer and Schroeder, §I.A.3(b), (c) and (h)](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html): they set out fail-safe defaults, complete mediation and psychological acceptability, and they warn that a remembered authorisation can outlive a change in authority. The paper doesn't require a person to approve each operation.
