# Security sources

## security-01

- [OWASP Secrets Management Cheat Sheet, §§2.3–2.4](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Secrets_Management_Cheat_Sheet.md#L23-L32). It recommends giving each user or service only the access it needs, and creating credentials when they are needed.
- [OWASP Logging Cheat Sheet, Data to exclude](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Logging_Cheat_Sheet.md#L182-L198). It lists the passwords, tokens and other secrets that should be kept out of logs.
- [Saltzer and Schroeder, The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html), §I.A.3(f), "Least privilege". It explains how limiting access reduces the damage that a mistake or misuse can cause.

## security-02

- [OWASP Authorization Cheat Sheet, Deny by Default and Validate the Permissions on Every Request](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Authorization_Cheat_Sheet.md#L30-L41). It recommends refusing access unless a rule allows it, and checking permission on every request.
- [Saltzer and Schroeder, §I.A.3(b), (c) and (h)](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html). It explains why systems should refuse access by default, check every request and be easy to use correctly. It also warns that a saved approval may be out of date.
