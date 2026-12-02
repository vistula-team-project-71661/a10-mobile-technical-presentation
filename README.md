# A10 – Cross-Platform Mobile Applications: Android and iOS

Vistula University, Team Project IT. Basic track (grade 3.0). Study Tasks is a worked design for a shared Flutter client, Java REST service, and SQL database. The presentation and its examples are in English. The narration and walkthrough plan is 64 minutes. The actual recording must run for at least 40 minutes.

## Authors and planned presenter contributions

| Student | ID | GitHub | Assigned presentation work |
| --- | --- | --- | --- |
| Denys Rybka | 71661 | [vistula-team-project-71661](https://github.com/vistula-team-project-71661) | Flutter foundations, API architecture, SQL, successful edit and restart walkthroughs |
| Kateryna Kalyna | 72354 | Pending | Lifecycle, errors, mobile testing, signing and store release, timeout and build exercises |

## Submission links
- [GitHub repository](https://github.com/vistula-team-project-71661/a10-mobile-technical-presentation)
- [PowerPoint presentation (.pptx)](https://github.com/vistula-team-project-71661/a10-mobile-technical-presentation/blob/main/presentation.pptx)
- YouTube recording — pending

## Learning objectives
- Explain what Dart shares and what Android and iOS still own.
- Trace a task create or edit through the screen, REST endpoint and SQL database.
- Plan tests for validation, network failures, lifecycle changes and persistence.
- Describe the Android and iOS signing, beta testing and review paths.

## Contents and outline

| Section | Slides | Planned start | Planned end |
| --- | --- | --- | --- |
| Opening | 1 | 00:00:00 | 00:01:00 |
| Foundation | 2–6 | 00:01:00 | 00:12:00 |
| Architecture | 7–12 | 00:12:00 | 00:27:00 |
| Verification | 13–17 | 00:27:00 | 00:38:00 |
| Release | 18–21 | 00:38:00 | 00:46:00 |
| Worked examples | 22–26 | 00:46:00 | 01:03:00 |
| References | 27 | 01:03:00 | 01:04:00 |

Open `presentation.pptx` in PowerPoint Presenter View. Each slide has the assigned speaker, start time, spoken text, walkthrough prompts and references. The timestamps are rehearsal targets and include time for whiteboard traces and discussion.

### Supporting materials
- [Architecture and request flow](architecture.md)
- [Worked HTTP, SQL and release examples](worked-examples.md)

## References
- [Course assessment requirements](https://vistula.devlabs.pl/grading/?doc=student-assessment-requirements)
- [Topic catalogue](https://vistula.devlabs.pl/grading/?doc=presentation-topics)
- [Presentation repository guide](https://vistula.devlabs.pl/grading/?doc=presentation-repository-guide)
- [Flutter architecture](https://docs.flutter.dev/resources/architectural-overview)
- [Flutter HTTP client example](https://docs.flutter.dev/cookbook/networking/fetch-data)
- [Flutter lifecycle](https://api.flutter.dev/flutter/widgets/AppLifecycleListener-class.html)
- [Flutter testing](https://docs.flutter.dev/testing/overview)
- [HTTP semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)
- [JDBC prepared statements](https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html)
- [PostgreSQL UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
- [Android emulator networking](https://developer.android.com/studio/run/emulator-networking)
- [Flutter Android release](https://docs.flutter.dev/deployment/android)
- [Flutter iOS release](https://docs.flutter.dev/deployment/ios)
- [Google Play internal testing](https://support.google.com/googleplay/android-developer/answer/9845334)
- [Apple TestFlight](https://developer.apple.com/testflight/)
- [Apple app privacy details](https://developer.apple.com/app-store/app-privacy-details/)
- [Google Play Data safety guidance](https://support.google.com/googleplay/android-developer/answer/10787469)
