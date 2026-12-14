
## 1. Introduction

RAG-System NSU is a web-based system for the educational process at Novosibirsk State University (NSU). It reduces the time students spend searching lectures, study guides, presentations and supplementary materials by allowing them to ask questions in natural language and receive answers grounded in the materials of a selected course.

Each course is an isolated RAG space maintained by its instructor. Course identification shall distinguish faculty, educational program, discipline, instructor and academic year. Students may also create their own private spaces. Teachers may create private or public spaces. Owners may invite users to public and private spaces through time-limited invitation codes without granting editing rights. Membership grants access to private spaces; public spaces remain accessible to all authenticated NSU users regardless of membership.

Access is restricted to verified NSU email accounts. The visitor submits personal details, an email address and a password, then confirms the email address using a code delivered by the email verification bot. Until successful verification within the same registration attempt, the submitted data remains temporary and no user account is created. The system assigns the student or teacher role automatically. Answers include verifiable source references and quotations; users may preview and download original documents. The system abstains when the available course materials do not support an answer.

This specification defines the target system requirements based on the project Vision and Wiki, including the agreed email-code verification procedure. Parameters awaiting team agreement are marked TBD (to be determined).

## 2. Glossary

**NSU:** Novosibirsk State University.

**RAG:** Retrieval-Augmented Generation: generating an answer using retrieved source material.

**RAG space / course:** An isolated collection of documents and its associated chat and access permissions. A personal private space need not represent a taught course.

**Public space:** A space readable by any authenticated NSU user; only its owner can modify it.

**Private space:** A space accessible only to its owner and admitted members.

**Owner:** The creator and manager of a particular space; independent of the global student or teacher role.

**Member:** A user admitted to a space through an invitation, with read, ask and download permissions. Membership is required for non-owner access to a private space but is not required for access to a public space.

**Verification code:** A time-limited, single-use code sent to the submitted email address and valid only for the corresponding registration attempt.

**Registration attempt:** A temporary, expiring record of the submitted registration data and password hash, bound to a protected registration session. It does not constitute a user account or grant access to the system.

**Invitation code:** A time-limited, single-use code granting membership in a space.

**Chunk:** A portion of parsed document text retained with its source metadata.

**Embedding / hybrid search:** A semantic vector representation of text / retrieval combining dense semantic and sparse lexical (BM25-style) search.

**Reranker:** A component that reorders retrieved candidates by relevance before generation.

**Grounded answer / citation:** An answer supported by retrieved course text / a reference to the original document, available pages or slides and verified quotation.

**Abstention:** A response indicating that the answer cannot be found in the course materials, distinct from an operational failure.

**Chat history:** Earlier messages associated with a user's conversation in the selected space, used for follow-up questions.

## 3. Actors

**Visitor:** An unauthenticated person who wants to register, verify an NSU email address or sign in.

**Authenticated user:** A verified student or teacher who wants to discover and access permitted spaces, read materials and ask questions.

**Student:** A verified NSU user not identified in the instructor database. May read public courses, join invited spaces and create private spaces.

**Teacher:** A verified NSU user identified in the instructor database. May create public and private spaces and maintain teaching materials.

**Space owner:** A contextual role held by the creator of a space. Manages space details, documents, invitations and members. Both a student and a teacher can hold this role.

**Invited member:** A contextual role held by an authenticated user who accepted a valid invitation. May read, ask and download but cannot edit that space.

**Public-space reader:** An authenticated user reading a public space without membership. Has read, ask and download rights, not ownership or membership-management rights.

**Email verification bot:** Supporting service that delivers verification codes to the email address provided during registration or resend.

**LLM provider:** Supporting external service that generates an answer from the question and retrieved context; it does not decide access permissions.

Student and Teacher specialize Authenticated user. Owner, Invited member and Public-space reader describe permissions in a specific space, not additional global account roles. The database, document parser and vector store are internal components rather than independent user actors.

## 4. Functional requirements

### 4.1. Strategic Use-cases

#### 4.1.1. Use-case UC-S-1 — Obtain access to the system

Visitor submits registration data, confirms an NSU email address within the same registration attempt and signs in as a student or teacher. Includes UC-A-1–UC-A-4.

#### 4.1.2. Use-case UC-S-2 — Find and use educational materials

Authenticated users discover accessible spaces, ask questions, verify answers and read or download original documents. Includes UC-U-1–UC-U-7.

#### 4.1.3. Use-case UC-S-3 — Create and maintain a knowledge base

Students and teachers create permitted spaces; owners maintain their content and membership. Includes UC-ST-1, UC-T-1 and UC-O-1–UC-O-8.

### 4.2. Use-cases for Visitor

#### 4.2.1. Use-case UC-A-1 — Registration

**Actors:** Visitor; email verification bot (supporting).

**Goals:** Visitor: submit registration data and request email verification. Bot: deliver a verification code.

**Precondition:** Visitor is not signed in; no completed account exists for the email address.

**Trigger condition:** Visitor selects registration.

**Extensions:** UC-A-2; UC-A-3.

**Main success scenario:**

1. Visitor enters first name, last name, university email address and password.
2. System validates the submitted data and checks whether a completed account exists. It creates a separate temporary registration attempt containing the submitted details and a secure password hash. No user account is created. An existing incomplete attempt does not reserve the email address or prevent a new attempt, subject to rate limits.
3. System binds the attempt to a protected registration session and, subject to issuance limits, generates a single-use code specific to that attempt. The bot sends the code to the submitted email address.
4. System opens the email verification page, indicating the recipient and requesting the code.

**Alternative scenario — Invalid input:** The submitted details, email address or password do not satisfy the requirements.

1. System identifies invalid fields and allows correction without creating an account.

**Alternative scenario — Existing account:** The email belongs to a completed account.

1. System does not create another account or modify existing credentials. The visitor can use the sign-in page.

**Alternative scenario — Rate limit or delivery failure:** Code issuance is restricted or the mail service cannot accept the request.

1. System reports the restriction or failure and does not create an account. The visitor may retry when permitted.

#### 4.2.2. Use-case UC-A-2 — Verify email

**Actors:** Visitor.

**Goals:** Visitor: prove control of the email address and complete the registration attempt.

**Precondition:** The visitor has a valid registration session associated with a pending attempt and a verification code; no completed account exists for the email address.

**Trigger condition:** Visitor submits the received code.

**Extensions:** UC-A-3; UC-A-4.

**Main success scenario:**

1. Visitor enters the code received by email.
2. System checks the registration session, the code's association with that attempt, expiration, prior use and verification-attempt limits.
3. System atomically checks email uniqueness, creates the verified account from the data of that attempt only and consumes the code. Other pending attempts for the address and their codes are invalidated.
4. System confirms successful registration and directs the visitor to sign in (UC-A-4). The registration session does not grant authenticated access.

**Alternative scenario — Invalid code:** The code is incorrect, expired, already used or belongs to another attempt.

1. System rejects verification without creating or changing an account. The visitor may retry or request a new code within the applicable limits.

**Alternative scenario — Invalid session or concurrent completion:** The registration session is missing or expired, or another attempt has already created the account.

1. System rejects completion without modifying an existing account. The visitor may start registration again or sign in.

**Notes:** Email verification is performed by entering the code within the registration session, not by opening a confirmation link. The email message identifies the purpose of the code and advises recipients not to use or share codes for registration they did not initiate.

#### 4.2.3. Use-case UC-A-3 — Resend verification code

**Actors:** Visitor; email verification bot (supporting).

**Goals:** Visitor: obtain a new code. Bot: deliver the new code.

**Precondition:** The visitor holds a valid registration session associated with a pending registration attempt; no completed account exists for that address.

**Trigger condition:** Visitor requests another code.

**Extensions:** UC-A-2.

**Main success scenario:**

1. System identifies the attempt and recipient from the protected registration session.
2. System checks issuance limits and the state of that attempt.
3. System issues a new code for that attempt only, invalidates the previous code for the same attempt and requests delivery via the bot. Codes of other attempts are unaffected.
4. System acknowledges the request and shows when another request is available.

**Alternative scenario — Rate limit:** The resend interval or hourly limit is exceeded.

1. System rejects the request without invalidating the existing code and explains the restriction.

**Alternative scenario — No eligible attempt:** The registration session is missing, invalid or expired, or registration has already been completed.

1. System rejects the request without changing any account or unrelated attempt. The visitor may start registration again or sign in.

#### 4.2.4. Use-case UC-A-4 — Sign in

**Actors:** Visitor.

**Goals:** Visitor: obtain authorized access.

**Precondition:** Registration has been completed (UC-A-2), the account exists and the email is verified.

**Trigger condition:** Visitor submits credentials.

**Main success scenario:**

1. System verifies email and password.
2. System checks that registration is complete and the email is verified.
3. System resolves the current global role against the instructor database.
4. System establishes an authenticated session and opens All Courses.

**Alternative scenario — Invalid credentials:** Email or password is incorrect.

1. System rejects sign-in and displays a general credential error.

**Alternative scenario — Incomplete registration:** No completed account exists, or a legacy account has not been verified.

1. System rejects sign-in without issuing a session. The visitor may start a new registration attempt (UC-A-1). Previously stored credentials of an unverified legacy account shall not become active through email verification alone.

### 4.3. Use-cases for Authenticated user

#### 4.3.1. Use-case UC-U-1 — Browse accessible courses

**Actors:** Authenticated user (Student or Teacher).

**Goals:** User: locate the intended course or personal space.

**Precondition:** User is signed in.

**Trigger condition:** User opens All Courses or My Courses.

**Extensions:** UC-U-2; UC-U-7.

**Main success scenario:**

1. System lists public courses and private spaces accessible to the user as owner or member.
2. System displays identifying course information so similarly named courses can be distinguished.
3. In My Courses, system separates Owned and Joined spaces without duplicating an owned space in Joined. Joined lists public and private spaces in which the user is a member, not every public space that the user can access.
4. User selects the intended space.

**Alternative scenario — Empty list:** There are no spaces for the selected view.

1. System displays a meaningful empty state and available actions.

**Alternative scenario — Request failure:** Catalog cannot be loaded.

1. System shows an error and allows the user to retry.

#### 4.3.2. Use-case UC-U-2 — Open a course workspace

**Actors:** Authenticated user.

**Goals:** User: work with the selected course.

**Precondition:** The user is authorized to access the selected space.

**Trigger condition:** User selects a course or opens its workspace.

**Main success scenario:**

1. System checks access to the selected space.
2. System opens its Chat page and displays course identity.
3. User can navigate to Materials; owner-only management actions are shown only to the owner.
4. System maintains the selected space context during navigation.

**Alternative scenario — Access denied or space missing:** Access was revoked or the space no longer exists.

1. System prevents access and displays a clear error with a way back to the catalog.

#### 4.3.3. Use-case UC-U-3 — Ask a question

**Actors:** Authenticated user; LLM provider (supporting).

**Goals:** User: receive a course-grounded answer. Provider: synthesize an answer from authorized context.

**Precondition:** User has access to a selected space.

**Trigger condition:** User submits a non-empty question.

**Extensions:** UC-U-4; UC-U-5.

**Main success scenario:**

1. System accepts the question and shows a processing state.
2. System preprocesses the query, obtains a semantic embedding and searches only the selected space, combining dense and lexical retrieval.
3. System selects relevant context using the retrieval configuration approved on the basis of evaluation, including reranking if enabled; the selected context is sent for generation.
4. System validates the generated answer's source identities and quotations against retrieved text.
5. System displays the answer in the question's language with source names, available page or slide numbers and short, exact, verified quotation fragments supporting the answer; the exchange is retained in the space's chat history.

**Alternative scenario — Insufficient context:** No relevant material supports an answer.

1. System explicitly states that the answer was not found in course materials and does not fabricate sources.

**Alternative scenario — Operational failure:** Retrieval, generation or source validation fails.

1. System reports the failure separately from an insufficient-context response and allows a retry where appropriate.

**Notes:** The Vision calls for evaluation of hybrid retrieval, reranking and relevance thresholds. The final configuration and thresholds require team approval.

#### 4.3.4. Use-case UC-U-4 — Ask a follow-up question

**Actors:** Authenticated user; LLM provider (supporting).

**Goals:** User: clarify or continue an earlier answer. Provider: generate a grounded follow-up.

**Precondition:** A conversation exists for the selected space.

**Trigger condition:** User submits a follow-up question.

**Main success scenario:**

1. System associates the question with the current conversation and relevant prior messages.
2. System performs scoped retrieval and generation according to UC-U-3.
3. System appends the exchange to the same conversation and preserves earlier messages.

**Alternative scenario — Insufficient evidence:** The follow-up cannot be answered from the selected space.

1. System abstains even if earlier messages contain unsupported information.

**Notes:** History retention duration and persistence across sessions are TBD.

#### 4.3.5. Use-case UC-U-5 — Inspect a cited source

**Actors:** Authenticated user.

**Goals:** User: verify an answer against its original document.

**Precondition:** A displayed answer contains at least one source reference.

**Trigger condition:** User selects a source reference.

**Extensions:** UC-U-6.

**Main success scenario:**

1. System checks access to the referenced document within the current space.
2. System opens a document preview panel without leaving the chat.
3. System navigates to a referenced page or slide where available and highlights a verified quotation where it can be located reliably.
4. User may inspect the original context, navigate available pages or slides or request download.
5. User closes the panel; the chat history remains unchanged.

**Alternative scenario — Preview or quote unavailable:** The format cannot be rendered, page or slide information is absent or the quotation cannot be reliably located.

1. System shows the available document content and metadata or a clear preview error; it never invents page or slide numbers or highlights unrelated text.
2. System offers authorized original download when available.

**Alternative scenario — Access denied or file missing:** The document is removed or access is revoked.

1. System displays an appropriate error and does not expose the original file.

**Notes:** PDF page or PPTX slide coverage can refer to an entire chunk. DOCX, TXT and Markdown need not have page or slide numbers. Multiple verified fragments may belong to one source.

#### 4.3.6. Use-case UC-U-6 — View and download course materials

**Actors:** Authenticated user.

**Goals:** User: read or obtain the original educational file.

**Precondition:** User has access to the space.

**Trigger condition:** User opens Materials or selects Download in a source preview.

**Main success scenario:**

1. System shows the accessible documents and their available metadata and processing statuses.
2. User selects a document to view or download.
3. System checks the session, space access and document identity on the server.
4. System returns the original file under its source filename.

**Alternative scenario — Empty materials:** There are no documents.

1. System displays an empty state; upload controls are available only to the owner.

**Alternative scenario — Unavailable document:** File is missing or access is denied.

1. System reports the failure without exposing private data or a direct storage path.

#### 4.3.7. Use-case UC-U-7 — Accept an invitation

**Actors:** Authenticated user (Student or Teacher).

**Goals:** User: become a member of a public or private space using an invitation code.

**Precondition:** User is signed in and has an invitation code.

**Trigger condition:** User submits the code.

**Main success scenario:**

1. System validates the code, its status and expiration, and checks existing membership.
2. System grants membership in the associated space and marks the code as used.
3. For a private space, membership grants permission to read materials, ask questions and download documents. Public space access does not require membership.
4. System makes the joined space available in My Courses and allows it to be opened.

**Alternative scenario — Invalid invitation:** The code is incorrect, expired, used or revoked.

1. System rejects the request and grants no membership.

**Alternative scenario — Already a member:** User already belongs to the space.

1. System reports existing membership and does not create a duplicate record.

### 4.4. Use-cases for Student

#### 4.4.1. Use-case UC-ST-1 — Create a private space

**Actors:** Student (or Teacher).

**Goals:** User: create a personal or private educational knowledge base.

**Precondition:** User is signed in.

**Trigger condition:** User selects creation under My Courses → Owned.

**Extensions:** UC-O-1; UC-O-3; UC-O-5.

**Main success scenario:**

1. User provides a space name and applicable identifying information.
2. System offers private access mode; teacher users may also select public mode (UC-T-1).
3. System validates the data, assigns ownership to the authenticated user and creates an isolated empty space.
4. System makes the new space available in Owned and opens its workspace.

**Alternative scenario — Invalid data or unauthorized visibility:** Input is invalid or a student requests a public space.

1. System rejects the request and allows permitted values to be submitted.

#### 4.4.2. Use-case UC-U-3 — Ask a question

**Actors:** Student; LLM provider.

The detailed description is provided in 4.3.3.

#### 4.4.3. Use-case UC-U-7 — Accept an invitation

**Actors:** Student.

The detailed description is provided in 4.3.7.

### 4.5. Use-cases for Teacher

#### 4.5.1. Use-case UC-T-1 — Create a public course

**Actors:** Teacher.

**Goals:** Teacher: publish a course knowledge base for verified NSU users.

**Precondition:** User is signed in and has the teacher role.

**Trigger condition:** Teacher selects creation under My Courses → Owned.

**Extensions:** UC-O-3.

**Main success scenario:**

1. Teacher enters the course name, faculty, program, discipline, instructor identity and year.
2. Teacher selects public access mode.
3. System checks the teacher role, validates course information and creates an isolated space owned by the teacher.
4. System makes the course discoverable by authenticated NSU users.

**Alternative scenario — Invalid course or role:** Information is invalid or the current role does not permit public creation.

1. System rejects creation and allows correction or private creation.

**Notes:** Course program and year are Vision requirements; the current space API does not expose separate fields for them.

#### 4.5.2. Use-case UC-ST-1 — Create a private space

**Actors:** Teacher.

The detailed description is provided in 4.4.1.

#### 4.5.3. Use-case UC-U-3 — Ask a question

**Actors:** Teacher; LLM provider.

The detailed description is provided in 4.3.3.

#### 4.5.4. Use-case UC-U-7 — Accept an invitation

**Actors:** Teacher.

The detailed description is provided in 4.3.7.

### 4.6. Use-cases for Space owner

#### 4.6.1. Use-case UC-O-1 — Edit space details

**Actors:** Space owner.

**Goals:** Owner: keep course identification and access settings up to date.

**Precondition:** User owns the selected space.

**Trigger condition:** Owner opens the space management menu.

**Main success scenario:**

1. System displays editable space details and permitted visibility options.
2. Owner changes the information or access mode and submits the changes.
3. System checks ownership, validates input and verifies the teacher role for public visibility.
4. System saves the changes and updates the catalog and access policy.

**Alternative scenario — Unauthorized or invalid change:** User no longer owns the space or a visibility or field value is invalid.

1. System rejects the change and preserves the existing space.

#### 4.6.2. Use-case UC-O-2 — Delete a space

**Actors:** Space owner.

**Goals:** Owner: remove an obsolete knowledge base.

**Precondition:** User owns the selected space.

**Trigger condition:** Owner selects Delete space.

**Main success scenario:**

1. System warns that the space and its associated materials will be removed and requests confirmation.
2. Owner confirms. System rechecks ownership.
3. System removes the space, associated access records, document files and indexed chunks, and makes its conversations inaccessible.
4. System returns the user to the available spaces list.

**Alternative scenario — Cancelled:** Owner declines confirmation.

1. System leaves the space unchanged.

**Alternative scenario — Deletion failure:** Deletion cannot be completed.

1. System reports the failure and prevents continued use of removed content.

#### 4.6.3. Use-case UC-O-3 — Upload and process a document

**Actors:** Space owner.

**Goals:** Owner: make current educational material available for RAG.

**Precondition:** User owns the space.

**Trigger condition:** Owner chooses to upload a file.

**Main success scenario:**

1. System reminds the owner to remove outdated or conflicting materials and displays the applicable file-size and document-count limits.
2. Owner selects a supported file. System checks ownership, file format, contents, size and document-count limit.
3. System checks similarity to existing documents and warns the owner if the configured similarity threshold is exceeded.
4. After acceptance, system saves the original and reports the processing status.
5. System extracts text, splits it into overlapping chunks, preserves source metadata and indexes it within the selected space.
6. System marks the document ready when processing succeeds.

**Alternative scenario — Invalid file or quota:** File is empty, unsupported, oversized, malformed or the space quota is exceeded.

1. System rejects the upload with a reason; the owner may choose a different file.

**Alternative scenario — Similar document:** A potentially conflicting or duplicate document is detected.

1. System shows a warning so the owner can decide whether to proceed or cancel.

**Alternative scenario — Processing failure:** Parsing or indexing fails.

1. System reports failed status and a safe error message; incomplete or failed content must not be used to answer questions.

**Notes:** PDF, DOCX, TXT, PPTX and Markdown are target formats. The frontend and HTTP upload API supported PDF, DOCX and TXT at the baseline documented in the previous SRS. File size limit: 20 MiB in that API; count and similarity thresholds are TBD.

#### 4.6.4. Use-case UC-O-4 — Delete a document

**Actors:** Space owner.

**Goals:** Owner: remove outdated, conflicting or unwanted material.

**Precondition:** User owns the space and the document belongs to it.

**Trigger condition:** Owner selects document deletion.

**Main success scenario:**

1. System displays the document name and requests confirmation.
2. Owner confirms; system checks ownership and document-space association.
3. System removes the document record, original file and associated indexed chunks.
4. System updates the materials list and no longer retrieves deleted content.

**Alternative scenario — Cancelled:** Owner declines confirmation.

1. System preserves the document.

**Alternative scenario — Deletion failure:** Removal cannot be completed.

1. System reports the failure and prevents deleted or inaccessible content from appearing in future answers.

#### 4.6.5. Use-case UC-O-5 — Create an invitation

**Actors:** Space owner.

**Goals:** Owner: invite another verified user to become a member of the space without granting editing rights.

**Precondition:** User owns a public or private space.

**Trigger condition:** Owner selects invitation creation.

**Main success scenario:**

1. Owner selects a permitted validity period.
2. System checks ownership and creates a single-use invitation with an expiration time.
3. System displays the code and expiration; the owner can copy and share the code with the intended user.
4. System records its status as active.

**Alternative scenario — Invalid duration or access:** The validity period is outside the permitted range or ownership is absent.

1. System refuses creation and explains the error.

**Notes:** The current API permits 1–320 whole hours, with a default of 168 hours; plaintext is returned at creation only.

#### 4.6.6. Use-case UC-O-6 — View and revoke invitations

**Actors:** Space owner.

**Goals:** Owner: review invitations and prevent unused codes from granting membership.

**Precondition:** User owns the space.

**Trigger condition:** Owner opens invitation management.

**Main success scenario:**

1. System displays invitations and their statuses (active, used, expired or revoked) and expiration times.
2. Owner selects an active invitation to revoke.
3. System checks ownership and the invitation's space identity, then revokes the code.
4. System updates the list; the revoked code cannot be accepted.

**Alternative scenario — Invitation no longer active:** The code has already been used, expired or revoked.

1. System refreshes the status and does not grant further membership.

**Notes:** Revoking a used invitation does not remove an existing member; use UC-O-8.

#### 4.6.7. Use-case UC-O-7 — View space members

**Actors:** Space owner.

**Goals:** Owner: identify the users admitted to the space.

**Precondition:** User owns the space.

**Trigger condition:** Owner opens the Participants page.

**Main success scenario:**

1. System checks permission and displays the current membership list with available user and membership details.
2. System distinguishes the owner from other members and provides management actions only for eligible members.

**Alternative scenario — No invited members:** Only the owner is present.

1. System shows a clear empty or owner-only state.

#### 4.6.8. Use-case UC-O-8 — Remove a member

**Actors:** Space owner.

**Goals:** Owner: remove a member from the space.

**Precondition:** User owns the space; the target is a member and is not the owner.

**Trigger condition:** Owner selects removal of a member.

**Main success scenario:**

1. System identifies the selected member and requests confirmation.
2. Owner confirms. System checks ownership and membership.
3. System removes the membership and updates the participant list.
4. The space is no longer listed in the removed user's Joined courses.
5. For a private space, the removed user loses permission to read materials, ask questions and download documents. For a public space, these permissions remain available under the general public access policy.

**Alternative scenario — Cancelled or invalid target:** Owner cancels, the member is absent, or the target is the owner.

1. System preserves valid membership records and explains any rejection.

### 4.7. Use-cases for Invited member and Public-space reader

#### 4.7.1. Use-case UC-U-2 — Open a course workspace

**Actors:** Invited member; Public-space reader.

The detailed description is provided in 4.3.2.

#### 4.7.2. Use-case UC-U-3 — Ask a question

**Actors:** Invited member; Public-space reader; LLM provider.

The detailed description is provided in 4.3.3.

#### 4.7.3. Use-case UC-U-5 — Inspect a cited source

**Actors:** Invited member; Public-space reader.

The detailed description is provided in 4.3.5.

#### 4.7.4. Use-case UC-U-6 — View and download course materials

**Actors:** Invited member; Public-space reader.

The detailed description is provided in 4.3.6.

These actors have no owner-only modification use cases. Access to a private space depends on current membership; public-space readers do not need to join to use its read-only functionality.

## 5. System-wide functional requirements

**FR-01 — Identity:** The system shall accept verified NSU email accounts, including @nsu.ru and @g.nsu.ru, and identify accounts by the complete normalized email address. First and last names shall be non-blank, at most 100 characters; registration passwords shall contain 8–128 characters. The final allowlist of any additional NSU subdomains is TBD.

**FR-02 — Verification and registration:** Registration data, including a secure password hash, shall be kept in an expiring temporary attempt, separate from user accounts. Each attempt shall be bound to a protected registration session and its own single-use verification code. The code shall expire after 24 hours or when the attempt expires, whichever occurs first. Issuance shall be limited to one code per 60 seconds and at most three codes per rolling hour per email address, including initial registration. Verification attempts shall be rate-limited; additional abuse controls shall limit automated requests. Resend shall require the corresponding registration session and invalidate only that attempt's previous code. The bot shall deliver codes to the submitted address. A completed account shall be created only after successful verification in the same attempt. Account creation, uniqueness enforcement and code consumption shall be atomic; successful registration shall invalidate all other attempts for that email. Pending attempts shall not reserve the email address or overwrite each other. Expired and invalidated attempts shall be removed, including their password hashes. An existing completed account shall never be changed by registration. Legacy unverified accounts shall require a new registration attempt and fresh verification; their old password hashes and codes shall not be reused.

**FR-03 — Authentication and roles:** The system shall reject sign-in until registration is complete and the email is verified. It shall assign the student or teacher role from trusted instructor records and re-check the role at every sign-in. Users shall not choose or modify their own role. Sessions shall expire (current configured lifetime: seven days); expired or invalid sessions shall be rejected and the interface shall direct the user to sign in again.

**FR-04 — Authorization:** All protected operations shall use centralized server-side authorization. Public read, ask and download access shall be available to authenticated users regardless of membership; private read, ask and download access shall require ownership or membership. Only an owner may modify a space, its materials or memberships. Only teachers may create or change a space to public. UI visibility is not an authorization control.

**FR-05 — Space isolation:** All ingestion, retrieval, generation context, chat history access, document preview and download shall be scoped to the authorized space. Document IDs shall be checked against their associated space; a forged ID or direct request shall not bypass permissions.

**FR-06 — Data lifecycle:** Documents shall have observable pending, processing, ready and failed states. Only ready and authorized content shall be used for answers. Deletion shall remove corresponding index data and original files, with no cross-space side effects.

**FR-07 — Grounding:** Generation shall use the selected course's retrieved materials, with temperature 0. Every accepted answer shall have verified source identifiers and short, exact supporting quotations; page or slide numbers shall be provided only when available. An insufficient-context result shall not contain invented citations. Quote provenance alone does not establish semantic correctness.

**FR-08 — Source verification:** The system shall preserve source names, document IDs, available pages or slides and verified quote offsets through retrieval and response construction. Multiple supporting fragments may be displayed. The original document shall be downloadable through an authorized server request, not a public storage URL.

**FR-09 — History:** The system shall keep prior messages for follow-up questions within the selected space and preserve them when a preview opens or closes. History shall not be mixed between users or spaces; persistence duration and cross-device behavior are TBD.

**FR-10 — Consistent interaction:** The interface shall display meaningful loading, empty, validation and error states, disable repeated submissions while a request is pending, and request confirmation for destructive actions. It shall distinguish missing evidence from service failure and never present unauthorized modification actions.

**FR-11 — Secret handling:** Passwords shall be stored on the server only as secure password hashes, including during pending registration. Passwords shall not be stored in browser session or local storage, URLs or ordinary logs. Verification codes, registration-session credentials and invitation codes shall be treated as secrets; server storage of these credentials shall use non-reversible representations. Registration-session credentials shall be protected against disclosure and unauthorized use and shall not grant access to authenticated operations. Untrusted document and generated content shall be rendered safely.

**FR-12 — Navigation:** The web interface shall provide All Courses, My Courses (Owned and Joined) and Profile navigation. Course creation shall be available in Owned, the workspace shall open on Chat and provide Materials, and the owner shall have a management menu. Profile-specific operations are not defined by the supplied Vision and require agreement.

## 6. Non-functional requirements

### 6.1. Environment

**NFR-E1:** The system shall be accessible through a desktop web browser. Supported browser versions and mobile layout requirements are TBD; current frontend targets desktop browsers.

**NFR-E2:** The project environment uses a Python 3.12 backend with FastAPI, PostgreSQL, Qdrant and a browser frontend based on HTML, CSS and JavaScript. Deployment shall provide the required services, model runtime, original-file storage and connectivity to the configured LLM provider and email verification bot. Detailed setup remains in the Wiki.

**NFR-E3:** Production communication shall protect authentication and private document traffic in transit; production deployment shall use HTTPS. Credentials for external services shall be kept in server-side configuration, not exposed to browsers. Hardware sizing and deployment topology are TBD.

### 6.2. Performance

**NFR-P1:** The system shall enforce per-file and per-space upload limits and display them in the upload interface. The baseline per-file limit is 20 MiB (20 × 1024 × 1024 bytes); maximum documents per space is TBD.

**NFR-P2:** Document processing shall not require the user to keep an upload form open while indexing completes; users shall be able to observe processing status. The interface shall provide feedback during potentially long requests.

**NFR-P3:** Answer latency, ingestion time and throughput shall be measured under representative document sizes and concurrent requests. Target maximum/percentile answer latency, concurrent users, ingestion time and hardware configuration are TBD. Historical Wiki measurements are benchmarks, not acceptance thresholds.

### 6.3. Reliability

**NFR-R1:** Access isolation shall be verified by positive and negative tests of public, private, owner and member scenarios, including forged space/document identifiers, expired sessions and removed membership. Membership tests shall verify that accepting invitations adds both public and private spaces to Joined, that removal removes the space from Joined, and that removal revokes private access without revoking general public access. Registration tests shall cover independent attempts for the same email, confirmation in the wrong session, expired or reused codes and sessions, resend isolation, rate limits, concurrent completion, attempts to overwrite a completed account and migration of legacy unverified accounts without retaining their old passwords. A successful confirmation shall activate only the credentials of the corresponding attempt. The acceptance criterion is zero unauthorized disclosures or modifications in these tests.

**NFR-R2:** Empty, corrupt and unsupported documents, unavailable storage, retrieval failures, provider timeouts and invalid generated quotations shall be handled without exposing confidential data or misleading the user into treating an operational failure as an answer. Recovery and safe retry behavior shall be tested.

**NFR-R3:** Answer quality shall be evaluated on 50–100 labeled questions with reference answers and relevant passages for answerable questions, including exact course terms, paraphrases and out-of-scope questions. Evaluation shall assess answer correctness, retrieval quality, source identity, quote provenance, whether cited passages semantically support the answer's claims, and correct abstention. Metrics and pass thresholds shall be approved before acceptance; historical smaller experiments are not a substitute for this evaluation set.

**NFR-R4:** Source preview and download shall be tested for available and missing page or slide metadata, repeated quotations, multiple fragments, missing files and denied access. Opening and closing previews shall preserve the conversation.

**NFR-R5:** The system shall maintain consistent visible state when an operation fails. Availability target, backup frequency and recovery-time/recovery-point objectives are TBD.

### 6.4. Extensibility

**NFR-X1:** Document format support, embedding and retrieval components, generation provider and frontend presentation shall be separable so that supported formats and retrieval strategies can evolve without changing user-level access rules.

**NFR-X2:** The integration shall preserve stable space and document identities and a structured answer contract (answer, found, sources), with source metadata that can be extended compatibly.

**NFR-X3:** Limits and retrieval settings shall be configurable where appropriate. Changes to the embedding model or index representation shall allow controlled reindexing without mixing incompatible vectors or losing source identity. Scale targets are TBD.

## Open decisions for team review

The following requirements and acceptance parameters remain subject to team agreement.

**TBD-01:** Confirm whether any NSU email domains other than @nsu.ru and @g.nsu.ru are permitted.

**TBD-01a:** Agree on the registration attempt and session lifetimes, verification-attempt limits and additional abuse controls.

**TBD-02:** Confirm fields and validation for program, discipline and academic year; current space API lacks separate program/year fields.

**TBD-03:** Confirm delivery scope for PPTX and Markdown through the HTTP upload and preview interfaces, maximum document count and similarity detection policy/threshold. All five formats are target requirements in the Vision.

**TBD-04:** Confirm retrieval relevance threshold, whether/when to enable the reranker, and quality acceptance metrics. Wiki records hybrid RRF as the current default.

**TBD-05:** Confirm the HTTP chat integration contract and history persistence/retention.

**TBD-06:** Confirm profile and account-management scope, including sign-out, account deletion, independent joining of public spaces and independent leaving of spaces.

**TBD-07:** Confirm supported browsers, deployment hardware, performance/capacity targets, availability and recovery objectives.
