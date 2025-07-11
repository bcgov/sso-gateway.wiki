# **SSO Gateway**

Based on [OpenID Client](https://www.npmjs.com/package/openid-client).

**Benefits:**
- **Standards-Based & Provider-Agnostic:** Can be modified to support any OpenID Connect-compliant provider, not just Keycloak.
- **Backend Focused:** Designed for Node.js server-side use (Express, etc.).
- **Modern, Actively Maintained OIDC Libraries:** Trusted by the broader Node.js/OAuth community.
- **Explicit & Flexible:** You control the OIDC flow, token handling, refresh, and session storage (e.g., Redis).
- **No Keycloak Lock-In:** You can switch OIDC providers.

**Costs/Limitations:**
- **Less Keycloak-Specific Features:** Doesn’t expose Keycloak-specific features (e.g., Keycloak session status, Keycloak-specific token endpoints, or easily handling Keycloak SSO logout).
- **More Complex:** Uses NGINX Reverse proxy and Redis external session storage, token refresh, and user management.
- **No Frontend Integration:** Not intended for browser apps (SPAs); only backend/server use.

---

## Node.js/JavaScript Adapter [keycloak-js](https://www.keycloak.org/securing-apps/javascript-adapter)

**Benefits:**
- **Keycloak-Specific:** Deep integration with Keycloak, including session status, SSO logout, and fine-grained Keycloak features.
- **Easy Frontend SSO:** Designed for use in browser apps (React, Angular, Vue, plain JS).
- **Automatic Token Handling:** Manages token refresh and Keycloak session for you.
- **Official Support:** Maintained by the Keycloak team, versioned alongside Keycloak server releases.

**Costs/Limitations:**
- **Frontend Only:** Not suitable for Node.js backends; meant for browser-based SPAs.
- **Keycloak Lock-In:** Tightly coupled to Keycloak; switching to another IdP is difficult.
- **Heavier:** Loads the Keycloak JS library into the browser, which may affect bundle size.
- **Less Flexibility:** Less control over the authentication flow and token storage.

---

## **Summary Table**

| Feature                         | SSO Gateway (openid-client)         | JS Adapter (keycloak-js)               |
|----------------------------------|------------------------|---------------------------|
| Use Case                        | Node.js backend        | Browser (SPA)             |
| Provider Support                | Any OIDC               | Keycloak only             |
| Flexibility                     | High                   | Medium/Low                |
| Keycloak-specific features       | No                     | Yes                       |
| Session & Token Management       | Redis (external)                 | Automatic                 |
| Lock-in                         | No                     | Yes                       |
| Official Keycloak Support        | No                     | Yes                       |
| Frontend Token Handling          | No                     | Yes                       |

---

### **Which Should You Use?**

- **For Node.js backends:**  
  Stick with SSO Gateway ([openid-client](https://www.npmjs.com/package/openid-client)). Can use for any OIDC provider, including Keycloak.

- **For browser-based SPAs (React, Angular, etc.):**  
  Use the JS adapter if you want seamless Keycloak SSO, session management, and features like silent refresh and SSO logout.
