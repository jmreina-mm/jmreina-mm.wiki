
# Collaborating with Copilot on Code & Task Processing

## Overview

This page outlines effective methods and considerations for working together with Copilot AI to process code, port applications, and manage development tasks. Following these guidelines will help maximize productivity, maintain clarity, and ensure smooth collaboration.

* [[Example ‐ EngineAttribToC Port]]

* [[How I keep these running ‐ Secure AI Copilot Conversations to Generate new code]]

* [[VS Code vs MS 365 Desktop]]

* [AI Tooling at Work](https://erisdar.atlassian.net/wiki/spaces/erisdar/pages/16515084/AI+Tooling+at+Work)  <span style="color:red;">_Jreina Wiki_</span>

---

This is so confusing, answer my questions directly please

So if I keep the Copilot application open to our conversation and check-in every 15 minutes for a status update, will you stay working at 100%?

Copilot said:

To answer your question directly and clearly:

If you keep the MS365 Copilot application open to our conversation and check in every 15 minutes with a message or request, I will stay working at 100% during this task.

I only generate responses and perform work when you actively interact with me.
Your periodic check-ins every 15 minutes will prompt me to continue working and provide updates.
Minimizing or leaving the app open but not interacting will pause progress until you send a message.
So as long as you send a message every 15 minutes, the work will continue without interruption.
No risk of me stopping early if you check in regularly with a message.

Does that clear it up?

---

And careful, Copilot pauses when you lock the screen or go away - 

<img width="817" height="227" alt="image" src="https://github.com/user-attachments/assets/c77be41b-de71-4fb1-b0b0-1e1d0c869732" />

_"So, if you lock your computer and do not send any input, the work will effectively pause until you check back in, even in the Visual Studio Copilot plugin."_

---

And be VERY CAREFUL, your running conversation doesn't max and time out - or code generation work is lost. A risk with Copilot, that Justin has encountered a few times.

---

## Methods for Effective Collaboration

### 1. Clear and Specific Requests

- Provide detailed context and objectives for each task.
- Share relevant source files, examples, or references upfront.
- Specify preferred coding styles, conventions, or output formats.

### 2. Incremental Development

- Break complex tasks into smaller, manageable parts.
- Review and validate each part before proceeding.
- Use iterative feedback to refine outputs and implementations.

### 3. Use of Structured Inputs

- Supply structured data (e.g., JSON, code snippets) for parsing or transformation.
- Provide sample inputs and expected outputs for testing and validation.
- Maintain consistent folder structures and naming conventions.

### 4. Validation and Testing

- Employ automated test harnesses to verify output correctness.
- Use golden files or reference outputs for byte-for-byte comparisons.
- Run smoke tests early to catch integration issues.

### 5. Documentation and Communication

- Maintain clear README files with usage instructions.
- Document assumptions, limitations, and open questions.
- Use comments and docstrings to clarify code intent.

## Considerations When Working with Copilot

### Real-Time Interaction

- Copilot operates reactively and requires your input to proceed.
- Progress happens during active sessions; it does not work autonomously.
- Regular check-ins help keep tasks on track and clarify requirements.

### Automation and Scheduling

- For long-running or overnight tasks, consider local automation scripts.
- Use Copilot to help design and debug these workflows.
- Bring results back to Copilot for analysis or next steps.

### Version Control and Collaboration

- Commit generated code and test vectors to version control regularly.
- Use branches or tags to manage different phases or iterations.
- Share repository links or file sets for efficient review.

### Security and Privacy

- Avoid sharing sensitive or proprietary information unnecessarily.
- Use sanitized or anonymized data when possible.
- Follow company policies on data handling and intellectual property.

## Recommended Workflow Example

1. **Prepare Inputs:** Organize source files, JSON configs, and test vectors.
2. **Initial Port:** Generate skeleton code with Copilot’s help.
3. **Iterate:** Refine serialization, logic, and output formatting.
4. **Validate:** Run automated tests and compare against golden outputs.
5. **Package:** Prepare executables or deployable artifacts.
6. **Document:** Update README and wiki pages with usage and notes.

## Additional Resources

- GitHub Copilot Documentation
- Python Packaging Guide
- Effective Code Review Practices

&nbsp;

&nbsp;

&nbsp;

&nbsp;

*This page is maintained by Justin Reina, Embedded Connectivity Engineering

[Home](https://github.com/jmreina-mm/jmreina-mm/wiki)