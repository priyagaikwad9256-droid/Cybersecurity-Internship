# Practical 02: Cookies Testing

## 1. Objective
To understand how cookies work in web applications and how they store user-related information.

## 2. Tool Used
- Google Chrome Browser
- Chrome Developer Tools
- httpbin.org

## 3. Practical Steps
1. Opened https://httpbin.org/cookies
2. Observed the cookies response.
3. Used Chrome Developer Tools.
4. Opened the Network tab.
5. Reloaded the page.
6. Selected the cookies request.
7. Checked the Headers and Response tabs.

## 4. Response

```json
{
  "cookies": {
    "student": "Priya"
  }
}
```

## 5. Observation
The server returned the cookie named `student` with the value `Priya`.

The HTTP response status was 200 OK.

## 6. Conclusion
Successfully observed cookie information using the httpbin website and Chrome Developer Tools. Learned how cookies can store and return user-related information.
