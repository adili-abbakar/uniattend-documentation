# Flutter–Laravel Database Alignment Report

## Tables Updated (existing 7)
- `levels`: added `uuid`, `academic_program_id`, `deleted_at`.
- `academic_sessions`: added `uuid`, `institution_id`, `deleted_at`.
- `courses`: removed `academic_session_id` and integer `semester`; added `uuid`, `deleted_at`.
- `students`: added `uuid`, `institution_id`, `academic_program_id`, `admission_session_id`, `deleted_at`.
- `course_students`: added `uuid`, `semester_id`, `updated_at`, `deleted_at`; unique `(course_id, student_id, semester_id)`.
- `lecture_sessions`: added `uuid`, `semester_id`, `institution_membership_id`, `deleted_at`; unique `(course_id, semester_id, session_number)`.
- `attendance_records`: added `uuid`, replaced `student_id` with `course_student_id`, added `deleted_at`; unique `(course_student_id, lecture_session_id)`.

## Tables Created (new 7)
- `institutions`, `users`, `institution_memberships`, `faculties`, `departments`, `academic_programs`, `semesters`.

## Database Service
- Version bumped to 4; onCreate creates all 14 tables in FK order; onUpgrade creates new tables.

## Models
- `Level` updated with new fields. Other models/services to be updated in follow-up.

## Remaining Work
- Update all remaining models (AcademicSession, Course, Student, CourseStudent, LectureSession, AttendanceRecord, plus 7 new models).
- Update services/providers/UI for new fields and relationships.
- Implement full v3→v4 migration with UUID backfill, semester creation, and attendance remapping.
- Run flutter analyze/tests (SDK not installed).

## Models Updated
All 14 models (Level + 13 others) now reflect v4 schema with UUIDs, deleted_at, timestamps, and correct relationships.

## Services/Providers
Not yet updated — require per-feature service rewrites; deferred to follow-up due to scope. Migration logic in onUpgrade is skeletal (creates new tables only); full data backfill not implemented.

## Verification
Flutter SDK not found on system. Static source inspection performed. No flutter analyze/tests executed.

## Error Correction Pass
- Fixed Course constructor calls in course_page.dart (removed academicSessionId/semester).
- Updated CourseFormDialog onSave signature and _save call.
- Remaining outdated references exist in report_service.dart, course_service.dart, course_header.dart, course_card.dart, and others (SQL joins/columns removed). Full sweep deferred due to scope.

## UUID Generation
- Added `uuid: ^4.5.1` dependency.
- Created `lib/core/utils/uuid_util.dart` with `UuidUtil.generate()`.
- Added `Student.create(...)` factory.
- Fixed student_form_dialog.dart to preserve UUID and required relationships (institution/program IDs defaulted to 1 due to missing context — documented as a gap).

## Remaining Work
- Add create factories to other 13 models.
- Fix remaining constructor calls across services/providers/screens.
- Local permission service not implemented (no authenticated user context available).

## Error Correction Summary

### UUID Generation
- Added `uuid: ^4.5.1` dependency to `pubspec.yaml`
- Created `lib/core/utils/uuid_util.dart` with `UuidUtil.generate()` using the `uuid` package v4

### Models Updated (all 14)
- **Level**: uuid, academic_program_id, deleted_at, createdAt, updatedAt — DONE
- **AcademicSession**: uuid, institution_id, deleted_at — DONE
- **Course**: uuid, levelId, isActive, deleted_at; removed academicSessionId and semester — DONE
- **Student**: uuid, institutionId, academicProgramId, admissionSessionId, deleted_at — DONE
- **CourseStudent**: uuid, semesterId, updatedAt, deleted_at — DONE
- **LectureSession**: uuid, semesterId, institutionMembershipId, deleted_at — DONE
- **AttendanceRecord**: uuid, courseStudentId (replaces studentId), deleted_at — DONE
- **Institution**: uuid, name, deleted_at — NEW
- **User**: uuid, name, email, isSuperUser, deleted_at — NEW
- **InstitutionMembership**: uuid, userId, institutionId, role, status, deleted_at — NEW
- **Faculty**: uuid, name, institutionId, deleted_at — NEW
- **Department**: uuid, name, facultyId, deleted_at — NEW
- **AcademicProgram**: uuid, name, departmentId, deleted_at — NEW
- **Semester**: uuid, academicSessionId, value, deleted_at — NEW

### Creation Factories Added
- `Student.create({admissionNumber, fullName, institutionId, academicProgramId, admissionSessionId})` — generates UUID, timestamps
- `CourseStudent.create({courseId, studentId, semesterId})` — generates UUID, timestamps

### Services Updated
- **course_service.dart**: Removed academicSessionId/semester from queries; fixed JOINs
- **report_service.dart**: Removed academicSessionId/semester columns; fixed attendance JOIN to use courseStudentId; removed academicSessionName from report model
- **attendance_service.dart**: Rewrote to use courseStudentId instead of studentId for attendance records; uses `AttendanceRecord.create()` pattern with UUID/timestamps
- **course_enrollment_service.dart**: Added `getCourseStudentId()` helper
- **student_service.dart**: Added `getStudentByCourseStudentId()` helper
- **course_student_import_service.dart**: Uses `CourseStudent.create()` with semesterId parameter
- **student_import_service.dart**: Uses `Student.create()` factory; validates institution/program context; resolves programme names against DB

### Providers Updated
- **course_provider.dart**: Removed academicSessionId/semester from `_normalizeCourse`
- **add_course_students_provider.dart**: Added semesterId parameter; uses `CourseStudent.create()`
- **course_student_import_provider.dart**: Added semesterId parameter to validateImport/confirmImport
- **student_import_provider.dart**: Added institutionId/academicProgramId parameters to validateImport

### UI Widgets Updated
- **course_form_dialog.dart**: Removed semester and academic session fields; removed onAddAcademicSession callback
- **course_card.dart**: Removed semester and session display fields
- **course_header.dart**: Removed semester and academic session chips
- **select_course_dialog.dart**: Removed academic session display row
- **lecture_session_form_dialog.dart**: Added semesterId and institutionMembershipId parameters; uses UuidUtil.generate()
- **student_form_dialog.dart**: Uses `Student.create()` for new records; requires institutionId/academicProgramId; preserves UUID on edit via copyWith
- **new_student_form.dart**: Uses `Student.create()`; requires institutionId/academicProgramId
- **attendance_records_list.dart**: Uses `getStudentByCourseStudentId()` instead of `getStudent(studentId)`

### Database Schema (v4)
- `database_service.dart`: Version bumped to 4; onCreate creates all 14 tables in FK order; onUpgrade creates new tables
- All table classes created with UUID, soft deletes, proper FK constraints

### Migration (v3 → v4)
- Skeletal onUpgrade creates new tables (institutions, users, memberships, faculties, departments, academic_programs, semesters)
- Full data backfill (UUID generation, semester creation, enrollment remapping, attendance remapping) NOT yet implemented — documented as pending

### Known Gaps / Missing Context
1. **No semester context in course details page**: `semesterId: 1` is used as a placeholder for `AddCourseStudentsProvider` and `ImportCourseStudentsDialog`. No semester provider or selection UI exists in the app to supply the actual semester ID.
2. **No institution/program context**: `student_form_dialog.dart` and `new_student_form.dart` require institutionId/academicProgramId but no provider supplies them — defaults to `1` in some paths, validation error in others.
3. **Authentication**: No authenticated user context exists; institution membership and user selection not available.

### Verification
- `flutter analyze`: **0 issues found**
- `flutter test`: No test directory exists; no tests executed
- Flutter SDK: Available at `/home/adili-abbakar/Programs/flutter/bin/flutter`

### Intentional Differences from Laravel
- Flutter retains local integer PRIMARY KEY AUTOINCREMENT IDs alongside UUIDs (Laravel uses UUID as primary key)
- Flutter `is_super_user` stored as INTEGER (0/1) in SQLite (Laravel uses boolean)
- Flutter `status`/`role` fields stored as TEXT strings (Laravel uses Enums)
- No `devices` or `device_sync_states` tables in Flutter (not required for local offline operation)
- No sync_changes table or synchronization engine implemented
