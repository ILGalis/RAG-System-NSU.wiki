## 1. Overview

The frontend provides a web interface for accessing educational courses, managing course materials and participants, and interacting with the RAG assistant.

The current implementation uses:

- HTML5
- CSS3
- Vanilla JavaScript
- Fetch API

HTML pages and static resources are served by the FastAPI application. No separate frontend server or JavaScript build process is required.

The frontend is responsible for user interaction, interface state management, client-side validation, document rendering, and displaying API responses.

Authentication, authorization, data storage, document processing, retrieval, and answer generation are handled by the backend and RAG components.

## 2. Architecture

### Project Structure

| Directory | Responsibility |
|---|---|
| `frontend/templates/pages/` | Application pages |
| `frontend/templates/pages/course/` | Course workspace pages |
| `frontend/static/js/` | Client-side logic and API integration |
| `frontend/static/css/` | Global styles, layout, and design tokens |
| `frontend/static/css/components/` | Component-specific styles |
| `frontend/static/css/assets/` | Interface graphical assets |
| `frontend/static/img/` | Additional graphical resources |
| `frontend/static/vendor/` | Third-party browser libraries |

### JavaScript Components

| Component | Responsibility |
|---|---|
| `auth.js` | Registration, email verification, and login |
| `all-courses.js` | Public course catalog and search |
| `my-courses.js` | Owned and joined courses, invitation acceptance |
| `course-create.js` | Course creation and initial document upload |
| `course.js` | Shared course workspace logic and navigation |
| `course-settings.js` | Course editing and deletion |
| `members.js` | Member and invitation management |
| `materials.js` | Document management and processing status tracking |
| `chat.js` | Question submission and answer rendering |
| `source-preview.js` | Document retrieval, PDF rendering, and preview lifecycle |
| `source-text-preview.js` | DOCX and TXT rendering and quotation highlighting |
| `profile.js` | User information and account management |

### Visual Structure

The visual structure is based on shared design tokens, global layout styles, and component-specific CSS.

The application uses a consistent green and white color palette and graphical elements inspired by the NSU visual identity.

Shared styles provide consistent forms, cards, dialogs, navigation elements, and course workspace layouts.

## 3. Navigation and Course Workspace

The main navigation contains three sections:

- **All Courses** — public course catalog and search.
- **My Courses** — courses owned by or joined by the current user.
- **Profile** — user information and account management.

My Courses is divided into two subsections:

- **Owned** — courses created by the current user.
- **Joined** — courses in which the current user participates.

Selecting a course opens its workspace. The course identifier is passed through the `space_id` URL parameter.

The workspace provides the following sections and actions:

| Element | Responsibility |
|---|---|
| AI Assistant | RAG chat interface |
| Materials | Document list and document operations |
| Members | Member and invitation management |
| Settings | Course editing and deletion |

The Members tab and Settings button are available to the course owner.

The shared workspace header displays the course name, faculty when available, access mode, and navigation back to the course catalog.

### Course Management

Students can create private courses, while teachers can also create public courses.

Available creation options depend on the user role returned by the backend.

The course creation form supports selecting initial documents. The space is created first, followed by document upload requests.

The course owner can edit the course name and faculty. The access mode is displayed as read-only information.

Course deletion requires explicit confirmation.

### Access Management

Authorized users can open available courses and access their materials.

Course modification, document management, and participant management actions are restricted to course owners in the interface.

Public course access and course membership are separate concepts. A public course can be accessible without being included in the user's Joined course list.

Client-side visibility checks do not replace backend authorization.

## 4. Authentication and Profile

Authentication is implemented through separate registration, email verification, and login pages.

### Registration and Email Verification

The registration form collects:

- First name.
- Last name.
- NSU email address.
- Password and password confirmation.

The frontend validates the form before submitting the registration request.

User roles are assigned by the backend.

After successful registration, the user is redirected to the email verification page.

The verification interface supports:

- Verification code submission.
- Validation and error messages.
- Verification code resending.
- A resend cooldown.

After successful email verification, the user is redirected to the login page.

### Authentication State

After successful authentication, the user is redirected to All Courses.

The access token and basic user information are stored in `localStorage`.

Protected API requests include the access token in the Authorization header:

`Authorization: Bearer <access_token>`

Temporary email verification information is stored in `sessionStorage`.

The registration password is not persisted in browser storage by the application.

### Profile

The Profile page retrieves current user information through `/auth/me`.

Displayed information includes the user's first name, last name, email address, and role.

The page provides logout and account deletion actions.

Logout clears locally stored authentication data.

Account deletion requires the current password and explicit confirmation.

## 5. Members and Invitations

Member and invitation management is implemented in `members.js`.

### Member Management

The Members page displays:

- Member list.
- Member count.
- Course owner identification.
- Available member removal actions.

The course owner can remove other members. Member removal requires confirmation.

### Invitation Management

Invitation codes can be created for both public and private courses.

The interface supports invitation lifetimes of:

- 1 hour.
- 24 hours.
- 72 hours.
- 168 hours.

The default lifetime is 24 hours.

Invitation codes are generated by the backend and displayed after successful creation. The current interface treats them as single-use invitations.

The active invitation list displays expiration information without exposing the original codes.

Used, revoked, and expired invitations are excluded from the active list.

The owner can revoke an active invitation.

Closing the invitation creation dialog clears the displayed code but does not revoke the invitation.

Invitation codes are not intentionally persisted in browser storage.

Users can accept invitations through My Courses → Joined. After successful acceptance, the frontend refreshes the user's course list.

### Membership Detection

Owned courses are identified using the `owner_id` field.

Private courses returned for a non-owner are treated as joined courses under the current API assumptions.

For public courses, the frontend requests member lists to determine membership.

This mechanism depends on the permissions and membership information provided by the backend. Restricted access to member lists may prevent correct membership detection.

## 6. Document Management

Document management is implemented in `materials.js` and partially in `course-create.js`.

### Upload and Validation

The current frontend supports uploading the following file formats:

- PDF
- DOCX
- TXT

Client-side validation checks:

- Supported file extension.
- Non-zero file size.
- Maximum file size of 20 MiB.

Documents can be selected using a file input or drag and drop.

Multiple initial documents can be selected during course creation. The Materials page supports individual file uploads.

Failed upload attempts can be retried.

The supported frontend upload formats are distinct from the formats supported internally by the RAG document processing layer.

See [Document Processing](https://github.com/ILGalis/RAG-System-NSU/wiki/Document-Processing) for details about document extraction and processing.

### Document List and Processing Status

Each document card displays the document name, file size, processing status, and available actions.

The frontend displays document statuses returned by the backend.

| Status | Meaning |
|---|---|
| `pending` | Waiting for processing |
| `processing` | Document processing is in progress |
| `ready` | Document is available for RAG |
| `failed` | Document processing failed |

A successful file upload does not necessarily mean that document processing has completed.

While at least one document is pending or processing, the frontend schedules another document list request after three seconds.

Polling stops when no documents require status updates or when the user leaves the page.

The frontend does not calculate processing progress or modify document processing statuses.

### Document Operations

Original documents are downloaded through the authenticated backend API.

The frontend receives the original file as a Blob and initiates a browser download.

Document deletion is available to the course owner and requires confirmation.

Download and deletion actions are hidden while a document is pending or processing.

Document storage, indexing, and deletion of associated vector data are backend responsibilities.

## 7. RAG Chat

The chat interface is implemented in `chat.js`.

The interface provides:

- Question input.
- Question submission.
- User and assistant messages.
- Loading indicators.
- Error messages.
- Interactive source references.
- Source document preview.

Empty questions cannot be submitted.

A request-state flag prevents another question from being submitted while the current request is in progress.

### Question Submission

The frontend sends questions to the backend using authenticated HTTP requests.

The currently configured frontend endpoint is:

`POST /spaces/{space_id}/ask`

Request body:

```json
{
    "question": "User question"
}
```

The current frontend expects the following response fields:

| Field | Description |
|---|---|
| `answer` | Generated answer text |
| `found` | Whether supporting information was found |
| `sources` | References to supporting documents |

This describes the current frontend request configuration rather than a finalized backend API contract.

### Answer and Source Rendering

User questions and assistant answers are rendered as text rather than executable HTML.

When supporting information is unavailable, the interface can display a corresponding fallback message.

Source references are created when the response indicates that supporting information was found.

The interface displays document names and available page numbers.

Selecting a source opens the document preview panel.

### Chat History

Chat messages are maintained in the current page DOM.

Opening and closing a source preview does not reset the conversation.

Chat history is not preserved after a page reload.

## 8. Source Document Preview

Source preview is divided into two components:

- `source-preview.js` — document retrieval, PDF rendering, preview state, and lifecycle management.
- `source-text-preview.js` — DOCX and TXT rendering, text indexing, and quotation highlighting.

The original document is retrieved through an authenticated download request using the course and document identifiers.

The preview mechanism supports PDF, DOCX, and TXT documents.

### PDF Preview

PDF documents are rendered in the browser using PDF.js.

The library is loaded dynamically when required. Document processing uses a separate PDF.js worker.

The preview supports:

- Opening the referenced page.
- Navigation between document pages.
- Loading and error states.
- Downloading the original document.

If the referenced page is unavailable, the first document page is displayed.

PDF.js auxiliary resources, including character maps, standard fonts, WebAssembly modules, and ICC profiles, are stored locally.

PDF rendering is configured with `isEvalSupported: false`.

### DOCX Preview

DOCX documents are converted to HTML using Mammoth.

The generated HTML is sanitized with DOMPurify before insertion into the page.

This approach provides access to the document text through the browser DOM and allows quotation matching and highlighting.

Mammoth focuses on the semantic structure of documents rather than reproducing their original visual layout.

Therefore, exact Microsoft Word formatting and pagination are not guaranteed.

### TXT Preview

TXT documents are decoded and rendered as text.

The frontend does not interpret TXT document contents as executable HTML.

### Quotation Highlighting

The DOCX and TXT preview implementation uses the following source fields:

| Field | Description |
|---|---|
| `quote` | Source quotation |
| `quote_start_char` | Quotation start offset |
| `quote_end_char` | Quotation end offset |

Quotation matching follows this procedure:

1. Convert Python character offsets to JavaScript string offsets.
2. Validate the extracted text against the supplied quotation.
3. If offset validation fails, search for the quotation while allowing whitespace differences.
4. Highlight the corresponding document range when a valid match is found.
5. Report missing or ambiguous matches instead of highlighting an arbitrary occurrence.

The implementation accounts for differences between Python Unicode indexing and JavaScript UTF-16 indexing.

Quotation provenance is validated by the RAG component.

The frontend locates and displays the supplied text. It does not independently determine whether the quotation semantically supports the generated answer.

### Preview Lifecycle

The preview uses `AbortController` to cancel pending document requests when the active source changes or the preview closes.

PDF rendering tasks and document resources are released when the preview is reset.

Outdated asynchronous responses are prevented from replacing the currently selected document.

Closing the preview preserves the existing chat messages.

## 9. Backend and RAG Integration

The frontend communicates with the backend through the Fetch API.

The main API groups are:

| API group | Responsibility |
|---|---|
| `/auth/*` | Registration, verification, authentication, and account management |
| `/spaces` | Course listing and creation |
| `/spaces/{id}` | Course information, editing, and deletion |
| `/spaces/{id}/members` | Member management |
| `/spaces/{id}/invitations` | Invitation management |
| `/invitations/accept` | Invitation acceptance |
| `/spaces/{id}/documents` | Document management |
| `/spaces/{id}/documents/{document_id}/download` | Original document retrieval |

See [API](https://github.com/ILGalis/RAG-System-NSU/wiki/API) for backend API documentation.

### Source Data

The current frontend uses the following source fields:

| Field | Responsibility |
|---|---|
| `document_id` | Document identification |
| `source_name` | Document name |
| `page_numbers` | Referenced document pages |
| `quote` | Source quotation |
| `quote_start_char` | Quotation start offset |
| `quote_end_char` | Quotation end offset |

The frontend currently renders numbered references as pages and uses the primary quotation for text preview.

The RAG source model additionally supports slide references and multiple supporting quotations through `reference_kind` and `supporting_quotes`.

See [RAG Pipeline](https://github.com/ILGalis/RAG-System-NSU/wiki/RAG-Pipeline) for details about retrieval, source structure, and quotation validation.

The frontend does not communicate directly with PostgreSQL, Qdrant, or language models.

## 10. Third-Party Libraries

Third-party browser libraries are stored locally in `frontend/static/vendor/`.

| Library | Purpose |
|---|---|
| PDF.js | Browser-based PDF rendering |
| Mammoth | DOCX to HTML conversion |
| DOMPurify | HTML sanitization |

Document preview components and their dependencies are loaded when required.

A separate JSZip dependency is not required by the current implementation.

Required auxiliary library resources and license files are retained in the vendor directories.

## 11. Error Handling and Security

### Interface States

The frontend implements interface states for:

- Initial data loading.
- Pending form submissions.
- Empty course, document, and invitation lists.
- Invalid form input.
- Network and API errors.
- Insufficient permissions.
- Document processing failures.

Operation-state flags and disabled submission controls reduce duplicate requests while operations are pending.

Missing or invalid authentication tokens are handled by redirecting the user to the login page where appropriate.

### Security Considerations

The frontend implements:

- Bearer-token authentication for protected API requests.
- Client-side role and ownership checks.
- Client-side file and form validation.
- Confirmation of destructive operations.
- HTML sanitization for DOCX preview.
- Text-based rendering of user questions and assistant answers.
- Clearing temporary invitation codes and account deletion passwords from the interface.

Client-side validation, browser storage, and interface visibility must not be treated as trusted security boundaries.

The backend remains responsible for authentication, authorization, permission enforcement, and validation of request data.
