# Restaurant Swipe App — Project Management Plan

## 1. Project Overview

**Goal:**  
Develop an app where users can swipe left or right on nearby restaurants to discover new dining options. When users accept a restaurant, they can browse its menu and order dishes for delivery.  

**Core Features:**  
- Swipe-based restaurant discovery interface  
- Personalized restaurant recommendations based on user history  
- Restaurant detail pages (menu, reviews, and basic info)  
- Google Sign-In authentication for user accounts  
- Ordering and checkout flow for selected restaurants  

---

## 2. Project Scope

| **Component** | **Description** |
|----------------|----------------|
| **Frontend** | Interactive swiping interface, restaurant browsing, and ordering experience |
| **Backend** | Stores user, restaurant, and dish data; handles recommendations and orders |
| **Recommendation Engine** | Adapts to user preferences based on swipe history and past orders |
| **Integration** | Uses Google Authentication for sign-in and possibly mock delivery integration |

---

## 3. System Architecture Overview

> **Note:** The specific technologies are to be finalized. The section below defines the general system requirements so the exact implementation stack can be substituted easily.

**Frontend:**  
- Needs to support mobile-friendly UI with swipe gestures  
- Communicates with backend through a REST API or GraphQL  
- Should include a secure authentication flow (Google Sign-In)  
- Stores minimal local user data (session, preferences cache)

**Backend:**  
- Provides API endpoints for user, restaurant, and order data  
- Handles Google OAuth2 authentication verification  
- Maintains a data model for users, restaurants, and dishes  
- Includes a recommendation service that adapts to swipe behavior  

**Database:**  
- Must support flexible data structures for restaurants and menus  
- Should allow quick reads/writes and efficient query filtering by tags and preferences  

**Hosting / Deployment:**  
- Must support quick deployment for demo (cloud-based or local container setup)  
- Should allow easy updates and integration with frontend  

---

<html>
<body>
<!--StartFragment--><h2 data-start="105" data-end="128">4. Data Model Design</h2>
<h3 data-start="130" data-end="142"><strong data-start="134" data-end="142">User</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Field | Type | Description
-- | -- | --
user_id | UUID | Primary key (from auth.users.id)
name | String | Pulled from Google Auth display_name
email | String | Pulled from Google Auth email
preferences | JSON | Cuisine, price, and tag preferences from swipes
liked_restaurants | [UUID] | Array of restaurant_id values the user liked
orders | [UUID] | References order history (future extension)

</div></div>
<hr data-start="1862" data-end="1865">
<h3 data-start="1867" data-end="1888"><strong data-start="1871" data-end="1888">Relationships</strong></h3>
<ul data-start="1889" data-end="2130">
<li data-start="1889" data-end="1936">
<p data-start="1891" data-end="1936"><strong data-start="1891" data-end="1911">User → Cart_Item</strong>: One-to-many (<code data-start="1926" data-end="1935">user_id</code>)</p>
</li>
<li data-start="1937" data-end="1996">
<p data-start="1939" data-end="1996"><strong data-start="1939" data-end="1965">Restaurant → Menu_Item</strong>: One-to-many (<code data-start="1980" data-end="1995">restaurant_id</code>)</p>
</li>
<li data-start="1997" data-end="2054">
<p data-start="1999" data-end="2054"><strong data-start="1999" data-end="2024">Menu_Item → Cart_Item</strong>: One-to-many (<code data-start="2039" data-end="2053">menu_item_id</code>)</p>
</li>
<li data-start="2055" data-end="2130">
<p data-start="2057" data-end="2130"><strong data-start="2057" data-end="2086">User → Restaurant (likes)</strong>: Many-to-many via <code data-start="2105" data-end="2124">liked_restaurants</code> array</p></li></ul><!--EndFragment-->
</body>
</html>

## 5. Development Phases & Timeline (1 Week Plan)

| **Phase** | **Duration** | **Key Deliverables** |
|------------|---------------|----------------------|
| **Day 1: Planning & Design** | 1 day | Finalize requirements, mockups, data models, and API routes |
| **Day 2–3: Backend Setup** | 2 days | Implement user/restaurant APIs, Google Auth integration, and mock data |
| **Day 3–5: Frontend Development** | 3 days | Build swiping UI, restaurant cards, and API connection |
| **Day 6: Recommendation Logic** | 1 day | Implement basic preference-based filtering algorithm |
| **Day 7: Testing & Polishing** | 1 day | Integration testing, bug fixes, and demo preparation |

---

## 6. Team Roles (4 Developers)

| **Role** | **Responsibilities** |
|-----------|----------------------|
| **Developer 1 (Team Lead)** | Oversee project timeline, manage API integration, and coordinate tasks |
| **Developer 2 (Frontend Lead)** | Implement swiping UI, Google Sign-In, and restaurant details page |
| **Developer 3 (Backend Lead)** | Build database schema, authentication flow, and REST endpoints |
| **Developer 4 (Recommendation & QA)** | Implement preference logic, test features, and ensure data flow integrity |

---

## 7. Risks and Mitigation

| **Risk** | **Impact** | **Mitigation Strategy** |
|-----------|------------|--------------------------|
| Short timeframe | Limited feature completion | Focus on core MVP (swiping + basic recommendations) |
| Authentication issues | Users unable to log in | Use proven Google Auth SDKs and test early |
| API/DB integration delays | Broken data flow | Use mock data during early frontend dev |
| Recommendation inaccuracies | Poor user experience | Implement simple rule-based filtering first |
| UI responsiveness issues | Lower engagement | Prioritize mobile-friendly design and minimal animations |

---

## 8. Tools and Workflow

| **Category** | **Tools / Options** |
|---------------|--------------------|
| **Version Control** | GitHub |
| **Task Management** | Trello / Notion |
| **Design** | Figma |
| **API Testing** | Postman |
| **Deployment** | Local Docker / Cloud Service (Firebase, AWS, or Render) |
| **Communication** | Slack / Discord |

---

## 9. Success Metrics

- Working MVP demonstrating:  
  - Swipe-based restaurant browsing  
  - Working Google Sign-In  
  - Basic preference-based recommendations  
  - Functional order flow (mock delivery acceptable)
- Minimal critical bugs during testing  
- Usable demo for stakeholders within 1 week  

---

## 10. Future Enhancements

- Improved ML-based recommendation system  
- Social features (friends, shared restaurant lists)  
- Push notifications for new restaurants or deals  
- Restaurant admin dashboard for menu management  
- Integration with real delivery APIs  

---

## 11. Deliverables Summary

- Functional prototype demonstrating end-to-end flow  
- Documented API routes and data models  
- Project report summarizing architecture and recommendations  
- Presentation/demo to showcase MVP  