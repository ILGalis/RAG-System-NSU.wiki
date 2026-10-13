# Frontend — Interface Structure

## 1. Overview

The frontend provides the interface for browsing educational courses, accessing course materials, and interacting with the RAG chat.

The interface includes the course catalog, the user's courses, and the user profile. Course owners and participants share the same course workspace, but the available actions depend on the user's role.

## 2. Application Navigation

The main application navigation contains three sections.

| **Section** | **Responsibility** |
|---|---|
| All Courses | Displays the available course catalog. |
| My Courses | Provides access to courses owned by the user and courses the user participates in. |
| Profile | Provides access to the user's profile. |

The My Courses section contains two subsections:

- **Owned** — courses created by the current user. Course creation is available here.
- **Joined** — courses in which the current user participates.

Course creation is not a separate item in the main navigation.

## 3. Course Workspace

Selecting a course card opens the course workspace on the Chat page.

The workspace contains the following elements:

| **Element** | **Responsibility** |
|---|---|
| Chat | Allows users to ask questions about the course materials. This page is displayed when the course is opened. |
| Materials | Opens the course materials page. All course users can view and open materials, but only the course owner can manage them. |
| Course Menu | Opens when the gear icon is clicked. It provides access to the participants page and other course management actions. |

The Chat page and the Materials page are sections of the same course workspace.

## 4. Course Management and Role-Based Access

The owner and participants use the same course workspace. Available actions depend on the user's role.

| **Capability** | **Owner** | **Participant** |
|---|---|---|
| Use the chat | Yes | Yes |
| View and open materials | Yes | Yes |
| Manage materials | Yes | No |
| Access the participants page | Yes | No |
| Perform course management actions | Yes | No |

The Course Menu opens when the gear icon in the course workspace is clicked. A small panel appears with the available actions.

The menu includes:

- **Participants** — opens the course participants page.
- **Course management actions** — for example, deleting the course.

The Course Menu is available only to the course owner.

## 5. Navigation Flow

- After successful authentication, the user is directed to All Courses.
- A course can be opened from All Courses or My Courses.
- Opening a course displays the Chat page by default.
- The user can navigate from the Chat page to the course materials.
- All course users can view and open materials. Only the owner can manage them.
- The owner can open the Course Menu using the gear icon.
- From the Course Menu, the owner can navigate to the participants page or select another course management action.
- Course creation is available under My Courses → Owned.
- The Profile section is accessible through the main navigation.