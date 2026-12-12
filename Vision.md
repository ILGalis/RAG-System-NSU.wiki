# RAG-System NSU

## Introduction

A student preparing for an exam may remember a definition from a lecture but have no idea which slide or study guide contains it. Finding it in Google Classroom can mean opening several files and searching each one separately. A web search may turn up a different definition from the one the instructor expects.

Our goal is to give NSU students a single place to ask questions about a course in their own words, get a clear explanation based on the instructor’s materials, and check the original passage.

## Relevance

Two instructors can teach a course with the same title and use different terminology, reading lists, or assessment criteria. Even a correct answer for last year’s class can mislead this year’s students.

We envision a separate **space** for each course offering. Students should be able to identify the right space by faculty, program, discipline, instructor, and academic year. Instructors would maintain one shared collection of materials, so students could ask questions without having to find and upload the relevant files themselves.

The service is intended for users with a verified NSU email address. At each sign-in, the system should assign the instructor or student role automatically based on the university’s instructor list. Both students and instructors should be able to create private spaces for individual or group study. Instructors should also be able to publish course spaces for the NSU community.

## Goal

We aim to build a web application that uses retrieval-augmented generation (RAG) to help students study independently while giving instructors control over the materials behind each answer.

**Keep course materials up to date.** Instructors should be able to add, replace, and remove PDF, DOCX, TXT, PPTX, and Markdown files throughout the course. When an upload closely resembles an existing document, the system should flag the possible duplicate so the instructor can decide which version to keep. The upload form should remind owners to review outdated or conflicting materials and show limits on file size and document count.

**Make sharing explicit.** Owners should be able to share private spaces through expiring invitation codes. Members should be able to read and download files and ask questions. Only owners should be able to change the collection or manage access. The application must check permissions and restrict every search to the selected space.

**Support follow-up questions.** Students should be able to return to a conversation and ask follow-up questions without repeating the original context. For example, after asking how to submit an assignment, a student could ask “When is it due?” The system should use the conversation to identify the assignment and look for the deadline in the same course’s materials.

**Make answers verifiable.** The system should explain the answer in the student’s language and support its claims with short, exact quotations. Each citation should identify the source file and, where available, the page or slide. Students should be able to open or download the original document to check the surrounding context. If the guide explains how to submit the assignment but gives no deadline, the system should say that it could not find a deadline in the course materials.

**Measure answer quality.** Search should find relevant passages whether a student uses an exact course term or paraphrases it. We plan to evaluate hybrid semantic and keyword search, reranking, and relevance thresholds against 50–100 questions. Answerable questions should include reference answers and supporting passages. Questions outside the materials should test whether the system recognizes gaps. The evaluation should track retrieval quality, answer correctness, and whether the cited passages support the claims.
