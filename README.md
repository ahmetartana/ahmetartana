# Ahmet Artan

Senior full-stack software engineer focused on software architecture. I build business applications end to end, from React and TypeScript interfaces to .NET APIs, workflow logic, and integrations.

## Featured project

[**Approval Workflow Architecture Reference**](https://github.com/ahmetartana/workflow-architecture-reference) · A small React + ASP.NET Core approval flow. It shows how to model terminal states and handle retries without applying the same decision twice. Includes a system diagram, two architecture decision records, and tests for replay and concurrent decisions.

## Focus

- **Application architecture:** Service and UI boundaries, explicit workflow states, and integrations that make failures visible.
- **Full-stack delivery:** React and TypeScript interfaces, .NET APIs, and changes that teams can test and release safely.

## How I make architecture decisions

Start with the workflow and who owns each change. Prefer a modular application until separate deployments solve a real coordination problem. Record what would change the decision, then test the failure path as well as the happy path.
