
# WhiteHole API Testing

This repository contains my API testing work for the WhiteHole video processing APIs. Testing was performed using Postman.

## Tools Used

- Postman
- Excel
- Microsoft Word

## APIs Tested

### Basic APIs
- Health Check API
- Extract API
- Download API

### Video Editing APIs
- Trim API
- Split API
- Crop API
- Mute API
- Adjust API

## Testing Performed

The APIs were tested using positive and negative test scenarios. The following were verified:

- API response status codes
- Request parameters
- Request body and form-data
- File upload functionality
- Response body
- Response content type
- Video download and playback
- Error handling
- Video editing functionality

## Test Results

The basic APIs were working successfully during testing.

The Download API successfully returned the video, and the downloaded MP4 video was playable in Postman Preview.

The video editing APIs encountered backend errors during testing:

- Trim – 500 Internal Server Error (ENOENT file-not-found error)
- Split – 502 Bad Gateway
- Crop – 500 Internal Server Error (ENOENT file-not-found error)
- Mute – 500 Internal Server Error (ENOENT file-not-found error)
- Adjust – 500 Internal Server Error (ENOENT file-not-found error)

These issues have been documented in the bug report.

## Repository Contents

- `API_Test_Cases.xlsx` – API test cases and execution results
- `API_Bug_Report.docx` – Documented API bugs
- `WhiteHole_API_Testing.json` – Postman collection containing the API requests

## Bug Reporting

Each identified bug includes:

- Bug ID
- API/Module
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Status
- Screenshot/Evidence

## Testing Status

**API Testing Completed**

Basic API functionality was verified successfully, while the identified video editing issues were documented for resolution and retesting.
