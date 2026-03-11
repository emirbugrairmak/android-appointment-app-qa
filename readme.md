# Manual QA Test Project – Android Appointment Booking App

## Overview

This repository contains a manual QA portfolio project based on a real-life testing effort performed on an Android mobile appointment booking application.

The application under test is intentionally anonymized. No product name, company name, store link, credentials, or private project details are included in this repository.

Since no formal business requirements, user stories, or acceptance criteria were provided, the testing approach was based primarily on:

- exploratory testing
- functional validation
- UI/content verification
- negative testing
- edge case analysis

This repository is intended to demonstrate my practical QA workflow using TestRail and Jira in a real-world scenario.

## Project Scope

The test coverage included major user-facing areas such as:

- Home screen
- Service listing and selection
- Appointment creation flow
- Notifications
- Messaging
- Profile section
- Appointment-related screens

## Test Approach

Because no official requirement document was available, testing was performed from an end-user perspective by validating:

- core user flows
- screen behavior
- navigation consistency
- content correctness
- visual issues
- state handling
- basic offline behavior
- data-dependent scenarios
- role-dependent scenarios

The focus was on identifying observable defects, usability issues, flow breaks, and areas requiring product clarification.

### Test Design Techniques Used

- Exploratory session-based testing
- Risk-based prioritization for high-traffic user paths
- Equivalence partitioning (valid/invalid input classes)
- Boundary value checks (especially text length and state transitions)
- State transition checks for appointment lifecycle screens
- Negative testing for connectivity and invalid user states

## Platform

- Platform: Android
- Testing Type: Manual Testing
- Test Design Style: Exploratory + Functional
- Tools Used: TestRail, Jira

## Repository Structure

```text
/test_cases
	/runs
		-Test Run Result.pdf
	/summary_reports
		-summary_report.pdf
	-all_cases.xlsx
/bugs
	-[#RA-1] TC-01 There is a toolbar design issue when scrolling down on the home page_.pdf
	-[#RA-2] TC-03 A typo in the home page_.pdf
	-[#RA-4] TC-05 The user name overflows in the greeting section_.pdf
	-[#RA-5] TC-08 A typo in the _Hizmet_ step in the _Randevu Al__.pdf
	-[#RA-6] TC-26 It is possible to make an appointment without an internet connection_.pdf
	-[#RA-7] TC-38 The application freezes after changing the profile photo_.pdf
	-[#RA-8] TC-44 When _Randevu Geçmişi_ is tapped, the user is redirected to the _Randevularım_ tab_.pdf
	-[#RA-9] TC-45 The app opens without internet connection_.pdf
	-[#RA-10] TC-46 Share function is not working properly.pdf
```

## Test Execution Summary

- Total Test Cases: 46
- Passed: 33
- Failed: 9
- Blocked: 4
- Pass Rate: 72%

### Coverage Matrix (High-Level)

| Feature Area | Test Cases | Passed | Failed | Blocked |
| --- | ---: | ---: | ---: | ---: |
| Home & Navigation | 8 | 6 | 2 | 0 |
| Service Selection & Booking Flow | 12 | 8 | 3 | 1 |
| Appointment Screens | 10 | 7 | 1 | 2 |
| Profile & Account Actions | 8 | 6 | 2 | 0 |
| Messaging & Notifications | 8 | 6 | 1 | 1 |
| **Total** | **46** | **33** | **9** | **4** |

## Key Defects Identified

The following defects were observed during testing:

| Defect ID | Severity | Priority | Area | Current Status |
| --- | --- | --- | --- | --- |
| RA-1 | Medium | P2 | Home UI / Toolbar | Open |
| RA-2 | Low | P3 | Content / Copy | Open |
| RA-4 | Medium | P2 | Home UI / Dynamic Text | Open |
| RA-5 | Low | P3 | Booking Flow / Copy | Open |
| RA-6 | High | P1 | Booking Flow / Offline Logic | Open |
| RA-7 | Critical | P0 | Profile / Media Update | Open |
| RA-8 | Medium | P2 | Navigation / History Flow | Open |
| RA-9 | Medium | P2 | App Launch / Offline Behavior | Open |
| RA-10 | High | P1 | Appointment Detail / Share | Open |

- Toolbar visual issue on home screen
While scrolling down on the home screen, the toolbar appears visually unstable or inconsistent.

- Spelling issue in service card
A spelling issue was identified in the "Services" section for the beard shaving service text.

- Long username causes layout overflow
When the user updates their name with a very long value, the greeting area on the home screen overflows visually. This indicates a missing character limit or an insufficient responsive UI handling strategy.

- Repeated spelling issue in appointment creation flow
The same text issue appears again during the appointment creation step.

- Appointment can be created while offline
The appointment flow allows submission without an internet connection, and the appointment appears to be created once connectivity is restored. This behavior should be reviewed and aligned with the expected product logic.

- App freezes after profile photo update
When the profile photo is updated, the application freezes. After restarting the app, the new profile photo is visible, which suggests that the update is eventually applied but the user experience is broken during the action.

- Incorrect redirection from appointment history action
The "Appointment History" button in the profile section redirects the user to the general appointments page instead of a dedicated history view.

- App can be opened without internet connection
The application can be launched without an internet connection. Whether this is acceptable or not should be clarified with stakeholders, depending on the intended product behavior.

- Share action opens blank page
After creating an appointment, the "Detail" flow for the upcoming appointment shows a share button. When the share button is tapped, the user is taken to a blank page.

### Defect Reproduction Samples (Expected vs Actual)

#### RA-7: App freezes after profile photo update

- Steps:
  1. Go to Profile.
  2. Tap profile photo and select a new image.
  3. Confirm update.
- Expected:
  - Profile photo updates and app remains responsive.
- Actual:
  - App freezes immediately after update action.
  - After restart, new photo appears.

#### RA-6: Appointment can be created while offline

- Steps:
  1. Disable internet connection.
  2. Start appointment creation flow.
  3. Complete required fields and submit.
- Expected:
  - User receives a clear offline error and submission is blocked or queued explicitly.
- Actual:
  - Flow allows submission; behavior appears deferred and outcome is unclear to user.

#### RA-10: Share action opens blank page

- Steps:
  1. Create appointment.
  2. Open upcoming appointment details.
  3. Tap Share button.
- Expected:
  - OS share sheet opens with appointment details.
- Actual:
  - A blank page is opened instead of a share interface.

## Blocked Test Areas

Some test scenarios could not be completed due to missing roles, missing data, or environment limitations.

- Messaging a barber from upcoming appointment
A messaging test from the "Upcoming Appointments" area could not be completed because no barber-type user was available in the message flow.

- Approved and completed appointment states
The "Approved" and "Completed" appointment sections could not be fully tested because no demo/admin-level account was available to drive those states.

- Sending a new message to a barber
The new message scenario could not be executed because the selectable list did not include any barber-role user.

- Notification coverage
Notification-related testing could not be completed fully because there was not enough sample data under categories such as appointments, messages, announcements, and system notifications.

## Risks and Limitations

This project has a few important limitations that should be considered when reviewing the findings:

- No formal requirements or acceptance criteria were provided
- Some expected behaviors were inferred from common UX patterns and end-user expectations
- Certain role-based and data-driven scenarios could not be completed
- Offline behavior was testable from the UI perspective, but the intended business logic was not formally defined
- Some findings may require stakeholder confirmation before being classified as product defects versus design decisions

## Recommendations

Based on the testing results, the following improvements are recommended:

- Define expected behavior for offline scenarios
- Provide proper test accounts for role-based validation
- Seed enough test data for notifications and messaging
- Add UI protection for long dynamic values such as usernames
- Review navigation logic for history-related actions
- Fix freeze behavior during profile image updates
- Validate share functionality and handle empty-state navigation properly
- Perform a regression pass after defect fixes

## What I Would Test Next

- API and response validation for booking and profile update endpoints
- Network throttling and unstable connectivity scenarios (2G/3G packet loss simulation)
- Crash and ANR validation using logcat during media upload and navigation transitions
- Deep-link and back-stack behavior across appointment detail and history routes
- Focused regression suite for previously failed and blocked areas once test data/roles are provided

## Included Artifacts

This repository includes anonymized QA documentation such as:

- Test case document
- Test run result
- Summary report

All files are shared only for demonstration of QA process, documentation, and reporting skills.

## Confidentiality Note

This repository is based on a real testing project, but all sensitive or identifiable information has been removed or generalized.

The following items are intentionally excluded:

- application name
- company or owner identity
- Play Store link
- account credentials
- private URLs
- internal project identifiers
- personal or business-sensitive data

## Skills Demonstrated

This project demonstrates:

- manual functional testing
- exploratory testing
- test case design
- bug reporting
- defect documentation
- blocker tracking
- risk identification
- test execution reporting
- TestRail usage
- Jira usage

## Author

Prepared as part of my QA portfolio to demonstrate hands-on experience in testing a real Android mobile application using structured manual QA practices.
