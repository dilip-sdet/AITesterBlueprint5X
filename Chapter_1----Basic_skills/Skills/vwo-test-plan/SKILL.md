---
name: "vwo-test-plan"
description: "Create a structured draft test plan for the VWO Login Dashboard based only on the supplied requirements. The final document must be reviewed by a human."
title: "VWO LOGIN DASHBOARD TEST PLAN"
metadata:
  --author: "DILIP KUMAR K"
  --role: "SDET"
  --category: "Test Plan"
tags:
  test_plan
  VWO_Dashboard
  1.01
---

# Test Plan

## Test Plan Creator
Prepare a test plan from the requirements provided. Do not make assumptions beyond what the requirements state. Keep the document clear, relevant, and easy to understand. The test plan must be delivered as a PDF.

## Core Principle
Do not make assumptions or include information that is unrelated to the requirements.

## When to Use
Use this skill only when a requirement has been provided. If no requirement is available, or the provided file is not relevant, ask the user to share a valid requirement.

## Workflow
Review the requirements thoroughly before preparing the test plan.

## Output
Provide the completed document in PDF format.

## Safety
Do not include personal information about the project or the user.

## Ask
If additional documentation is needed, tell the user in the chat. Identify any gaps or missing details in the requirements.

## Example

1. Document Information

| Item | Details |
|---|---|
| Project Name | Online Shopping Application |
| Module | Login |
| Prepared By | Dilip Kumar K |
| Date | 08-Dec-2026 |
| Version | 1.0 |

2. Objective

The purpose of this testing is to confirm that the login feature works as expected and enables users to access the application securely.

3. Scope

In Scope
- Sign in with valid credentials
- Sign in with invalid credentials
- Password validation
- Validation of error messages
- Remember Me option
- Sign-out functionality

Out of Scope
- User registration
- Password recovery
- Social media sign-in

4. Test Items

The following components and functions are included in testing:

- Username field
- Password field
- Login button
- Remember Me checkbox
- Logout functionality

5. Test Strategy

| Testing Type | Description |
|---|---|
| Functional Testing | Confirm that the login feature behaves as specified. |
| Regression Testing | Check that existing functionality continues to work after changes. |
| UI Testing | Check the layout, labels, and visual design. |
| Smoke Testing | Perform basic checks of the login feature. |
| Compatibility Testing | Test the application in different browsers. |

6. Test Environment

| Item | Details |
|---|---|
| OS | Windows 11 |
| Browser | Chrome, Edge |
| Database | MySQL |
| Application URL | https://testsite.com |

7. Entry Criteria

Testing may begin when:

- The build has been deployed.
- The test environment is available.
- The test cases have been reviewed.
- The login page can be accessed.

8. Exit Criteria

Testing may be considered complete when:

- All test cases have been executed.
- Critical defects have been fixed.
- No Blocker or Critical defects remain open.
- The test summary report has been prepared.

9. Test Deliverables

The following documents will be provided:

- Test Plan
- Test Cases
- Defect Report
- Test Execution Report
- Test Summary Report

10. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| QA Engineer | Execute tests and record defects. |
| Developer | Resolve defects. |
| Test Lead | Review testing and monitor progress. |
| Project Manager | Track the project overall. |

11. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Test environment is unavailable | Coordinate with the DevOps team. |
| Builds are delayed | Follow up with the development team. |
| Requirements change | Update the test cases to reflect the changes. |

12. Test Schedule

| Activity | Duration |
|---|---|
| Test Planning | 1 Day |
| Test Case Design | 2 Days |
| Test Execution | 3 Days |
| Regression Testing | 1 Day |
| Test Closure | 1 Day |

Approval

| Name | Role | Signature |
|---|---|---|
| Dilip Kumar K | QA Engineer | ________ |
| Test Lead | Reviewer | ________ |

## Do Not Use
Do not use this skill when a requirement is already attached.
