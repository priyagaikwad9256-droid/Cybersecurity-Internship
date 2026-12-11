# Practical 03: Basic Authentication Testing

## Objective
To understand and test Basic Authentication in a web application.

## Tools Used
- Google Chrome
- httpbin.org

## Procedure
1. Opened https://httpbin.org/basic-auth/student/Priya.
2. Entered the username: student.
3. Entered the password: Priya.
4. Submitted the login credentials.
5. Observed the JSON response.

## Response

```json
{
  "authenticated": true,
  "user": "student",
  "authorized": true
}
```

## Observations
- Authentication: Successful
- Username: student
- Authorization: true

## Result
Successfully tested Basic Authentication using httpbin.org and understood the difference between authentication and authorization.
