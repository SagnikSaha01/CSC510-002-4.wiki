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

## 4. Data Model Design

### User

| Field | Type | Description |
|-------|------|-------------|
| user_id | UUID | Primary key (from auth.users.id) |
| name | String | Pulled from Google Auth display_name |
| email | String | Pulled from Google Auth email |
| preferences | JSON | Cuisine, price, and tag preferences from swipes |
| liked_restaurants | [UUID] | Array of restaurant_id values the user liked |
| orders | [UUID] | References order history (future extension) |
| created_at | Timestamp | Account creation date |

### Restaurant

| Field | Type | Description |
|-------|------|-------------|
| restaurant_id | UUID | Primary key |
| name | String | Restaurant name |
| address | String | Restaurant location |
| banner_image_url | URL | Restaurant banner image |
| bio | String | Short description of the restaurant |
| created_at | Timestamp | Creation date |
| cuisine_tags | [String] | e.g., "Italian", "Asian", "Fast Food" |
| price_level | Integer | 1–5 scale for pricing |
| dishes | [UUID] | References dishes in menu_items |
| rating | Numeric | Average rating (optional) |
| phone | String | Contact phone number |

### Menu_Item

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| restaurant_id | UUID | Foreign key → restaurants.restaurant_id |
| name | String | Name of the dish |
| description | String | Description of the dish |
| category | String | e.g., "Appetizer", "Main", "Dessert" |
| price | Numeric | Dish price |
| image_url | URL | Image of the dish |
| created_at | Timestamp | Creation date |
| is_available | Boolean | Availability status |

### Cart_Item

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID | Foreign key → auth.users.id |
| menu_item_id | UUID | Foreign key → menu_items.id |
| quantity | Integer | Quantity of the menu item in cart |
| added_at | Timestamp | When item was added to cart |

### Relationships

- **User → Cart_Item**: One-to-many (user_id)
- **Restaurant → Menu_Item**: One-to-many (restaurant_id)
- **Menu_Item → Cart_Item**: One-to-many (menu_item_id)
- **User → Restaurant (likes)**: Many-to-many via liked_restaurants array

---

## API Endpoints

### Authentication Endpoints

#### `POST /auth/google`
- **Description**: Authenticate user via Google OAuth
- **Request Body**: `{ token: string }`
- **Response**: `{ user_id: UUID, email: string, name: string, session: object }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 500 (Server Error)

#### `POST /auth/logout`
- **Description**: Log out current user
- **Response**: `{ message: "Logged out successfully" }`
- **Status Codes**: 200 (Success), 401 (Unauthorized)

#### `GET /auth/session`
- **Description**: Get current user session
- **Response**: `{ user: object, session: object }`
- **Status Codes**: 200 (Success), 401 (Unauthorized)

---

### Restaurant Endpoints

#### `GET /api/restaurants`
- **Description**: Get all restaurants with optional filters
- **Query Parameters**: 
  - `cuisine_tags` (optional): Filter by cuisine type
  - `price_level` (optional): Filter by price level
  - `limit` (optional): Number of results
  - `offset` (optional): Pagination offset
- **Response**: `{ restaurants: [Restaurant], total: number }`
- **Status Codes**: 200 (Success), 500 (Server Error)

#### `GET /api/restaurants/:id`
- **Description**: Get restaurant details by ID
- **Path Parameters**: `id` (UUID)
- **Response**: `{ restaurant: Restaurant, menu_items: [Menu_Item] }`
- **Status Codes**: 200 (Success), 404 (Not Found), 500 (Server Error)

#### `POST /api/restaurants`
- **Description**: Create a new restaurant (admin only)
- **Request Body**: Restaurant object
- **Response**: `{ restaurant: Restaurant }`
- **Status Codes**: 201 (Created), 400 (Bad Request), 403 (Forbidden), 500 (Server Error)

#### `PUT /api/restaurants/:id`
- **Description**: Update restaurant details (admin only)
- **Path Parameters**: `id` (UUID)
- **Request Body**: Partial Restaurant object
- **Response**: `{ restaurant: Restaurant }`
- **Status Codes**: 200 (Success), 400 (Bad Request), 403 (Forbidden), 404 (Not Found), 500 (Server Error)

#### `DELETE /api/restaurants/:id`
- **Description**: Delete a restaurant (admin only)
- **Path Parameters**: `id` (UUID)
- **Response**: `{ message: "Restaurant deleted successfully" }`
- **Status Codes**: 200 (Success), 403 (Forbidden), 404 (Not Found), 500 (Server Error)

#### `GET /api/restaurants/swipe`
- **Description**: Get restaurants for swiping based on user preferences
- **Query Parameters**: 
  - `limit` (optional): Number of restaurants to return
- **Response**: `{ restaurants: [Restaurant] }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 500 (Server Error)

#### `POST /api/restaurants/:id/like`
- **Description**: Like/save a restaurant
- **Path Parameters**: `id` (UUID)
- **Response**: `{ message: "Restaurant liked", liked_restaurants: [UUID] }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 404 (Not Found), 500 (Server Error)

#### `DELETE /api/restaurants/:id/like`
- **Description**: Unlike/remove a restaurant from favorites
- **Path Parameters**: `id` (UUID)
- **Response**: `{ message: "Restaurant unliked", liked_restaurants: [UUID] }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 404 (Not Found), 500 (Server Error)

---

### Menu Item Endpoints

#### `GET /api/menu-items`
- **Description**: Get all menu items with optional filters
- **Query Parameters**: 
  - `restaurant_id` (optional): Filter by restaurant
  - `category` (optional): Filter by category
  - `limit` (optional): Number of results
  - `offset` (optional): Pagination offset
- **Response**: `{ menu_items: [Menu_Item], total: number }`
- **Status Codes**: 200 (Success), 500 (Server Error)

#### `GET /api/menu-items/:id`
- **Description**: Get menu item details by ID
- **Path Parameters**: `id` (UUID)
- **Response**: `{ menu_item: Menu_Item }`
- **Status Codes**: 200 (Success), 404 (Not Found), 500 (Server Error)

#### `POST /api/menu-items`
- **Description**: Create a new menu item (admin only)
- **Request Body**: Menu_Item object
- **Response**: `{ menu_item: Menu_Item }`
- **Status Codes**: 201 (Created), 400 (Bad Request), 403 (Forbidden), 500 (Server Error)

#### `PUT /api/menu-items/:id`
- **Description**: Update menu item details (admin only)
- **Path Parameters**: `id` (UUID)
- **Request Body**: Partial Menu_Item object
- **Response**: `{ menu_item: Menu_Item }`
- **Status Codes**: 200 (Success), 400 (Bad Request), 403 (Forbidden), 404 (Not Found), 500 (Server Error)

#### `DELETE /api/menu-items/:id`
- **Description**: Delete a menu item (admin only)
- **Path Parameters**: `id` (UUID)
- **Response**: `{ message: "Menu item deleted successfully" }`
- **Status Codes**: 200 (Success), 403 (Forbidden), 404 (Not Found), 500 (Server Error)

---

### Cart Endpoints

#### `GET /api/cart`
- **Description**: Get current user's cart items
- **Response**: `{ cart_items: [Cart_Item with menu_item details], total: number }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 500 (Server Error)

#### `POST /api/cart`
- **Description**: Add item to cart
- **Request Body**: `{ menu_item_id: UUID, quantity: number }`
- **Response**: `{ cart_item: Cart_Item, message: "Item added to cart" }`
- **Status Codes**: 201 (Created), 400 (Bad Request), 401 (Unauthorized), 404 (Not Found), 500 (Server Error)

#### `PUT /api/cart/:id`
- **Description**: Update cart item quantity
- **Path Parameters**: `id` (UUID - cart item id)
- **Request Body**: `{ quantity: number }`
- **Response**: `{ cart_item: Cart_Item, message: "Cart updated" }`
- **Status Codes**: 200 (Success), 400 (Bad Request), 401 (Unauthorized), 404 (Not Found), 500 (Server Error)

#### `DELETE /api/cart/:id`
- **Description**: Remove item from cart
- **Path Parameters**: `id` (UUID - cart item id)
- **Response**: `{ message: "Item removed from cart" }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 404 (Not Found), 500 (Server Error)

#### `DELETE /api/cart`
- **Description**: Clear entire cart
- **Response**: `{ message: "Cart cleared" }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 500 (Server Error)

---

### AI Service Endpoints

#### `POST /api/ai/recommend`
- **Description**: Get AI-powered restaurant recommendations based on user preferences
- **Request Body**: `{ preferences: object, context: string }`
- **Response**: `{ recommendations: [Restaurant], reasoning: string }`
- **Status Codes**: 200 (Success), 400 (Bad Request), 401 (Unauthorized), 500 (Server Error)

#### `POST /api/ai/chat`
- **Description**: Chat with AI assistant about restaurants/food
- **Request Body**: `{ message: string, context: object }`
- **Response**: `{ response: string, suggestions: [string] }`
- **Status Codes**: 200 (Success), 400 (Bad Request), 401 (Unauthorized), 500 (Server Error)

---

### User Preferences Endpoints

#### `GET /api/users/preferences`
- **Description**: Get current user's preferences
- **Response**: `{ preferences: object }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 500 (Server Error)

#### `PUT /api/users/preferences`
- **Description**: Update user preferences
- **Request Body**: `{ preferences: object }`
- **Response**: `{ preferences: object, message: "Preferences updated" }`
- **Status Codes**: 200 (Success), 400 (Bad Request), 401 (Unauthorized), 500 (Server Error)

#### `GET /api/users/liked-restaurants`
- **Description**: Get user's liked restaurants
- **Response**: `{ liked_restaurants: [Restaurant] }`
- **Status Codes**: 200 (Success), 401 (Unauthorized), 500 (Server Error)
Relationships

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