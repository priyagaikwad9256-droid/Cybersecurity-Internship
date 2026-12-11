# Practical 04: Session Management Testing

## Objective
To understand how cookies are used to maintain session-related information in a web application.

## Tools Used
- Google Chrome
- httpbin.org

## Procedure
1. Opened https://httpbin.org/cookies.
2. Observed the existing student cookie.
3. Opened https://httpbin.org/cookies/set/session_id/12345.
4. A session_id cookie was set with the value 12345.
5. Reopened https://httpbin.org/cookies to verify both cookies.

## Response

```json
{
  "cookies": {
    "session_id": "12345",
    "student": "Priya"
  }
}
```

## Observations
- Student cookie: Priya
- Session ID cookie: 12345
- Both cookies were returned by the server.

## Result
Successfully tested cookie-based session-related data handling using httpbin.org.

Note: This practical demonstrates cookie handling. It does not test a complete server-side login session system.
