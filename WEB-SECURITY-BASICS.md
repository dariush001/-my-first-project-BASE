

# Web Security Basics

## 1. What Is Web Security?

Web security involves protecting websites, applications, and user data from unauthorized access and attacks.

## 2. Use HTTPS

HTTPS encrypts communication between a browser and a website.

Always use HTTPS for websites that handle sensitive information.

## 3. Validate User Input

Never trust user input automatically.

```javascript
function validateUsername(username) {
  if (typeof username !== "string") {
    return false;
  }

  return username.trim().length >= 3;
}
```

## 4. Prevent Cross-Site Scripting (XSS)

XSS happens when malicious scripts are injected into a webpage.

- Avoid inserting untrusted content with `innerHTML`.
- Prefer `textContent` for plain text.
- Use appropriate output encoding.

## 5. Protect Sensitive Information

- Never place passwords or API secrets in public repositories.
- Do not store sensitive credentials in browser Local Storage.
- Use environment variables for server-side secrets.
- Apply appropriate access controls.

## 6. Keep Dependencies Updated

Outdated libraries can contain known security vulnerabilities.

Review dependencies regularly and update them carefully.

## 7. Practice

Review a small web application and identify three ways to improve its security.

