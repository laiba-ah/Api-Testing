# API Testing Portfolio

This repository contains my API testing work completed using Postman. It includes API test cases, execution results, bug reports, and the Postman collection used during testing.

## Project Overview

The purpose of this project was to test the functionality, responses, file handling, and video processing features of the APIs.

## Tools Used

- Postman
- Microsoft Excel
- Microsoft Word

## APIs Tested

### Basic APIs
- Health Check
- Extract
- Download

### Video Editing APIs
- Trim
- Split
- Crop
- Mute
- Adjust

## Testing Areas

- API request and response validation
- HTTP status code validation
- Query parameters
- Form-data and file uploads
- Response body validation
- Content-Type validation
- Video download and playback
- Error handling
- Video editing functionality

## Test Documentation

### Test Cases
`API_Test_Cases.xlsx`

Contains the API test scenarios, test steps, expected results, actual results, and execution status.

### Bug Report
`API_Bug_Report.docx`

Contains the bugs identified during API testing, including steps to reproduce, expected result, actual result, severity, and status.

### Postman Collection
`WhiteHole_API_Testing.json`

Contains the Postman requests used for API testing.

## Test Execution Summary

The basic APIs were successfully tested and were working as expected during execution.

The Download API successfully downloaded the test video and the video was playable in Postman Preview.

The following video editing APIs were found to have issues during testing:

- Trim – 500 Internal Server Error
- Split – 502 Bad Gateway
- Crop – 500 Internal Server Error
- Mute – 500 Internal Server Error
- Adjust – 500 Internal Server Error

The identified issues have been documented in the bug report for further investigation and retesting.

## Repository Structure

```text
API-Testing/
│
├── README.md
├── API_Test_Cases.xlsx
├── API_Bug_Report.docx
└── WhiteHole_API_Testing.json
