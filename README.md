# A10 – Cross-Platform Mobile Applications: Android and iOS

Vistula University, Team Project IT. Basic track (grade 3.0). Study Tasks is a worked design for a shared Flutter client, Java REST service, and SQL database. The presentation and its examples are in English. The speaker notes carry a complete narration script of about 6,900 words, and the recording of that script runs 00:43:09. The required minimum is 40 minutes.

## Authors and planned presenter contributions

| Student | ID | GitHub | Assigned presentation work |
| --- | --- | --- | --- |
| Denys Rybka | 71661 | [vistula-team-project-71661](https://github.com/vistula-team-project-71661) | Flutter foundations, API architecture, SQL, successful edit and restart walkthroughs |
| Kateryna Kalyna | 72354 | [vistula-team-project-72354](https://github.com/vistula-team-project-72354) | Lifecycle, errors, mobile testing, signing and store release, timeout and build exercises |

## Submission links
- [GitHub repository](https://github.com/vistula-team-project-71661/a10-mobile-technical-presentation)
- [PowerPoint presentation (.pptx)](https://github.com/vistula-team-project-71661/a10-mobile-technical-presentation/blob/main/presentation.pptx)
- [YouTube recording](https://www.youtube.com/watch?v=kyFTqjC0MVs)

## Learning objectives
- Explain what Dart shares and what Android and iOS still own.
- Trace a task create or edit through the screen, REST endpoint and SQL database.
- Plan tests for validation, network failures, lifecycle changes and persistence.
- Describe the Android and iOS signing, beta testing and review paths.

## Contents and outline

| Section | Slides | Start | End |
| --- | --- | --- | --- |
| Opening | 1 | 00:00:00 | 00:01:31 |
| Foundation | 2–6 | 00:01:31 | 00:09:11 |
| Architecture | 7–12 | 00:09:11 | 00:18:33 |
| Verification | 13–17 | 00:18:33 | 00:26:25 |
| Release | 18–21 | 00:26:25 | 00:32:45 |
| Worked examples | 22–26 | 00:32:45 | 00:41:32 |
| References | 27 | 00:41:32 | 00:43:09 |

Open `presentation.pptx` in PowerPoint Presenter View. Each slide has the assigned speaker, start time, spoken text, walkthrough prompts and references. The timestamps are measured from the recording, which runs 00:43:09 in total. The on-screen walkthrough prompts in each slide's notes describe a live delivery and are not part of the narration timeline.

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
