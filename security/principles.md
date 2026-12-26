# Security

This covers how to limit the access that agents and services hold, how to keep credentials away from agents, and which access can be granted without asking a person.

## security-01

### Position

Build least privilege, just-in-time access and zero standing privileges into infrastructure. Keep credentials and tokens out of agent context wherever possible. The system granting authority should enforce its boundaries.

### Reasoning

Least privilege, just-in-time access and zero standing privileges each limit access in a different way. Least privilege means that an agent or service is given only the permissions its task needs. An agent that has to read one storage bucket gets read access to that bucket, and not write access to every bucket in the account. Just-in-time access means that the permission is granted when the task needs it and removed when the task ends, instead of being set up in advance and left in place. Zero standing privileges means that no person, agent or service holds privileged access while no task needs it, so every elevated permission exists only because a task is using it at that moment.

Narrow permissions limit the harm that a mistake or misuse can do. Jerome Saltzer and Michael Schroeder, in their paper on protecting information in computer systems, give two reasons for least privilege. A component that can do only what its job requires can do only that much damage when it fails or is misused. And if someone suspects that a privilege has been misused, they only have to examine the few components that held it, instead of everything in the system.

Limiting what a grant allows and limiting how long it lasts reduce different risks, so infrastructure needs both. A narrow scope limits what the holder can do with a grant. A short lifetime limits how long it can be used, so a credential that leaks after it has expired is worthless. But a short-lived credential still works for whoever holds it until it expires. A token that lasts an hour and can delete every database can delete every database for that hour, whether the agent or someone who copied the token is using it.

The OWASP guidance on secrets management describes how infrastructure can provide these limits. It restricts each identity's access to the operations it needs, and it describes credentials that are created on demand when a workload needs them and are tied to that workload's session.

Keep credentials and tokens out of the agent's context wherever possible. An agent's context is everything it reads and writes while it works: its instructions, the files and command output it reads, and what it produces. That material is often kept in transcripts and logs, so a secret that enters it can end up in places that many people and tools can read. The OWASP guidance on logging lists raw tokens, passwords and other secrets as data to leave out of logs or to protect, because anyone who can read the log could use them. The most reliable way to keep a secret out of an agent's context is to have infrastructure perform the privileged action. The agent asks for the action, the infrastructure uses a credential that it holds itself, and the agent receives only the result.

The system that grants the authority should also enforce its limits. If the only thing that keeps an agent within its task is an instruction to the agent, the limit holds only while the agent follows the instruction. When the granting system refuses anything outside the grant, the limit holds whatever the agent does.

### Scope and limits

Some tools only work if the credential is present where the agent runs, so keeping it out of the agent's context is not always possible. When a tool needs the credential, give the agent the narrowest and shortest-lived credential that will do the job, and keep it out of logs and output.

There is no fixed credential lifetime. Choose one that lasts as long as the task needs and no longer.

Automatic grants are covered by [security-02](#security-02). They are still subject to this principle, so each one is as narrow and as short-lived as the task allows.

### Illustration

Editorial example. An agent fixing a failed release needs to restart one service in the staging environment. Instead of reading a cloud administrator key from a configuration file, the agent asks the team's deployment tool to restart the service. The tool checks the request against policy, obtains a credential that can restart only that service and expires after fifteen minutes, performs the restart and returns the outcome. The agent never sees the credential, the log records the action without the token, and once the restart is done nothing remains that could be used again. The arrangement it replaces had an administrator key that could change anything in the account, worked until someone rotated it, and appeared in the agent's transcript each time the agent read the configuration file.

### Basis

**Owner.** The position: build least privilege, just-in-time access and zero standing privileges into infrastructure, keep credentials and tokens out of agent context wherever possible, and have the system granting authority enforce its boundaries. Zero standing privileges is the owner's goal and does not come from the sources below.

**Source.** [OWASP Secrets Management Cheat Sheet, §§2.3–2.4](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Secrets_Management_Cheat_Sheet.md#L23-L32) limits access to the operations an identity requires and describes on-demand credentials tied to a workload's session. [OWASP Logging Cheat Sheet, Data to exclude](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Logging_Cheat_Sheet.md#L182-L198) explains why raw tokens, passwords and other secrets should be excluded from logs or protected. Saltzer and Schroeder, [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html), §I.A.3(f), "Least privilege", tie narrow authority to limiting damage and to reducing how many privileged components must be audited.

**Editorial inference.** Saltzer and Schroeder limit what authority allows, and the owner also limits how long it lasts. The explanation that these reduce different risks, and that a short-lived credential still works until it expires, is this repository's. So are the description of agent context, the advice to have infrastructure perform privileged actions so that the secret never reaches the agent, and the advice for tools that need the credential where the agent runs.

## security-02

### Position

Allow preapproved low-risk grants automatically. Security policy should avoid unnecessary interruptions to ordinary agent work. This permission is limited to the operations already authorised by infrastructure policy.

### Reasoning

When infrastructure policy has already approved an action as low risk, grant it automatically instead of stopping to ask a person. Ordinary agent work involves many such requests, such as reading the logs of a test environment or running a test suite. If each one waits for a person, the work stalls, and the person is asked to repeat a decision that the policy has already made. Saltzer and Schroeder count ease of use among their principles of protection, under the name psychological acceptability: a protection mechanism should be easy enough to use that people apply it routinely and correctly.

An automatic grant stays within its limits because the system that makes it checks every request against rules written in advance. The OWASP guidance on authorisation gives two rules for this. Deny by default means that a request is refused unless a rule explicitly allows it, so an action the policy does not mention is not allowed. Saltzer and Schroeder call the same idea fail-safe defaults. Validating permissions on every request means that the check happens each time a request arrives, and not once at the start of a session. A service can apply both rules without a person, and that is what makes an automatic grant possible.

The check must use the policy as it stands when the request arrives. Saltzer and Schroeder call this complete mediation, and they warn about systems that remember an earlier answer. Suppose a service decides once that an agent may read a log and then reuses that answer for later requests. If the policy is tightened, or the agent's access is withdrawn, the remembered answer keeps letting the agent in. So the enforcing system checks each request against current policy, and a revocation takes effect from the next request. A credential that was issued before the change may keep working until it expires, which is another reason to keep credential lifetimes short.

The automatic route covers only actions that the policy already authorises. An action outside the policy is not granted automatically, however routine or harmless it seems to the agent at the time.

### Scope and limits

An automatic grant is different from standing administrative access. An automatic grant covers a narrow operation on the resources the policy names. It is checked when the request is made. Once the policy withdraws it, no new grant is made, and any credential already issued for it stops working when it expires. Standing administrative access lets its holder do almost anything, at any time, whether or not a task needs it. Automatic grants are still subject to [security-01](#security-01), so each one is as narrow and as short-lived as the task allows.

The policy decides in advance which actions are low risk, and the agent making the request does not. An action outside the policy needs a separate decision, which this principle does not provide.

### Illustration

Editorial example. A team's policy preapproves two actions for its agents: reading the logs of the team's own services in the staging environment, and running the test suite in continuous integration. When an agent asks to read a staging log, the access system checks the policy, grants read access to that log for the length of the task, and no person is asked. When the same agent asks to read the production customer database, the request is not in the policy, so it is not granted automatically. After an incident, an administrator removes staging log access from the policy, and the agent's next request for a staging log is refused, because the system checks current policy instead of an answer it gave earlier. None of this gives the agent what an administrator account has, which is the ability to read every log and every database at any time.

### Basis

**Owner.** The position: grant preapproved low-risk access automatically so that security does not interrupt ordinary agent work, and limit this to operations already authorised by infrastructure policy.

**Source.** [OWASP Authorization Cheat Sheet, Deny by Default and Validate the Permissions on Every Request](https://github.com/OWASP/CheatSheetSeries/blob/9b44ea2c3c0cda4ae91bfb46874151cdf60c2dd0/cheatsheets/Authorization_Cheat_Sheet.md#L30-L41) calls for each grant to be explicitly justified and for permissions to be enforced consistently on every request. Saltzer and Schroeder, [§I.A.3(b), (c) and (h)](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html), set out fail-safe defaults, complete mediation and psychological acceptability, and warn that a remembered authorisation can outlive a change in authority. The paper does not require a person to approve each operation.

**Editorial inference.** That a service can apply these checks without a person, and that automatic grants fit the sources when the enforcing system checks current policy and respects revocation, are this repository's interpretation. So are the point that asking a person to approve a preapproved action repeats a decision the policy has already made, and the distinction between an automatic grant and standing administrative access. So is the point that a credential issued before a revocation may keep working until it expires.
