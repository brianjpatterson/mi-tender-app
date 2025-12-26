# MI TENDER - Mobile App Design Document

## Project Overview

MI TENDER is a mobile application that connects bartenders with bars/venues. The platform enables:
- Bartenders to create profiles and find work opportunities
- Bars to register, create profiles, and find qualified bartenders
- Users to discover bars on an interactive map
- E-commerce functionality for branded merchandise

## Technology Stack

### Mobile App
- **Framework**: React Native
- **Language**: JavaScript/TypeScript
- **State Management**: Redux Toolkit or React Context
- **Navigation**: React Navigation
- **Maps**: React Native Maps
- **HTTP Client**: Axios

### Backend API
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: PostgreSQL (relational data) + Redis (caching)
- **Authentication**: JWT (JSON Web Tokens)
- **File Storage**: AWS S3 or Cloudinary (for profile images)
- **Payment Processing**: Stripe

### DevOps & Deployment
- **Version Control**: Git
- **API Hosting**: AWS, Heroku, or Railway
- **Database Hosting**: AWS RDS or Supabase
- **CI/CD**: GitHub Actions

## Core Features

### 1. User Authentication
- Email/password registration and login
- Social auth (Google, Apple Sign-In)
- Password reset functionality
- JWT-based session management
- Role-based access (Bartender, Bar Owner, Regular User)

### 2. Bartender Features
- Create and edit bartender profile
  - Name, photo, bio
  - Experience level
  - Certifications
  - Availability
  - Location/willing to travel
  - Specialties (cocktails, wine, beer, etc.)
- Search for bar opportunities
- Application/contact system
- Portfolio/reviews

### 3. Bar Features
- Register and create bar profile
  - Bar name, logo, photos
  - Address and location
  - Hours of operation
  - Description
  - Atmosphere/vibe
  - Drink specialties
- Post job opportunities
- Search for bartenders
- Contact/hire bartenders
- Reviews and ratings

### 4. Map & Discovery
- Interactive map showing all registered bars
- Filter bars by:
  - Distance from user
  - Type of venue
  - Ratings
  - Currently hiring
- Click on map markers to view bar details
- Directions to bars

### 5. Search & Browse
- Search bartenders by:
  - Location
  - Experience
  - Availability
  - Specialties
- Search bars by:
  - Location
  - Type
  - Atmosphere
  - Currently hiring

### 6. Gift Shop / E-commerce
- Browse MI TENDER branded merchandise
- Product catalog with images and descriptions
- Shopping cart
- Secure checkout with Stripe
- Order history
- Shipping information

### 7. User Profiles
- View and edit profile
- Upload profile pictures
- Manage account settings
- Privacy controls

## Database Schema (Preliminary)

### Users Table
```sql
users
- id (UUID, primary key)
- email (string, unique)
- password_hash (string)
- role (enum: 'bartender', 'bar_owner', 'user')
- created_at (timestamp)
- updated_at (timestamp)
```

### Bartenders Table
```sql
bartenders
- id (UUID, primary key)
- user_id (UUID, foreign key -> users.id)
- name (string)
- bio (text)
- photo_url (string)
- experience_years (integer)
- certifications (jsonb)
- availability (jsonb)
- location (geography/point)
- specialties (string[])
- created_at (timestamp)
- updated_at (timestamp)
```

### Bars Table
```sql
bars
- id (UUID, primary key)
- owner_id (UUID, foreign key -> users.id)
- name (string)
- description (text)
- logo_url (string)
- photos (string[])
- address (string)
- location (geography/point)
- hours_of_operation (jsonb)
- atmosphere_tags (string[])
- is_hiring (boolean)
- created_at (timestamp)
- updated_at (timestamp)
```

### Products Table
```sql
products
- id (UUID, primary key)
- name (string)
- description (text)
- price (decimal)
- images (string[])
- inventory_count (integer)
- category (string)
- created_at (timestamp)
- updated_at (timestamp)
```

### Orders Table
```sql
orders
- id (UUID, primary key)
- user_id (UUID, foreign key -> users.id)
- total_amount (decimal)
- status (enum: 'pending', 'paid', 'shipped', 'delivered', 'cancelled')
- stripe_payment_id (string)
- shipping_address (jsonb)
- created_at (timestamp)
- updated_at (timestamp)
```

### Order Items Table
```sql
order_items
- id (UUID, primary key)
- order_id (UUID, foreign key -> orders.id)
- product_id (UUID, foreign key -> products.id)
- quantity (integer)
- price_at_purchase (decimal)
```

## API Endpoints (Preliminary)

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `POST /api/auth/refresh` - Refresh JWT token
- `POST /api/auth/reset-password` - Request password reset
- `PUT /api/auth/reset-password/:token` - Reset password with token

### Bartenders
- `GET /api/bartenders` - List all bartenders (with filters)
- `GET /api/bartenders/:id` - Get bartender details
- `POST /api/bartenders` - Create bartender profile
- `PUT /api/bartenders/:id` - Update bartender profile
- `DELETE /api/bartenders/:id` - Delete bartender profile
- `POST /api/bartenders/:id/photo` - Upload bartender photo

### Bars
- `GET /api/bars` - List all bars (with filters)
- `GET /api/bars/:id` - Get bar details
- `POST /api/bars` - Create bar profile
- `PUT /api/bars/:id` - Update bar profile
- `DELETE /api/bars/:id` - Delete bar profile
- `POST /api/bars/:id/photos` - Upload bar photos
- `GET /api/bars/nearby` - Get bars near location

### Products
- `GET /api/products` - List all products
- `GET /api/products/:id` - Get product details
- `POST /api/products` - Create product (admin only)
- `PUT /api/products/:id` - Update product (admin only)
- `DELETE /api/products/:id` - Delete product (admin only)

### Orders
- `GET /api/orders` - Get user's orders
- `GET /api/orders/:id` - Get order details
- `POST /api/orders` - Create new order
- `POST /api/orders/:id/payment` - Process payment with Stripe
- `PUT /api/orders/:id` - Update order status

### User Profile
- `GET /api/users/me` - Get current user profile
- `PUT /api/users/me` - Update user profile
- `PUT /api/users/me/password` - Change password
- `DELETE /api/users/me` - Delete account

## Mobile App Structure

```
mi-tender-app/
├── mobile/                    # React Native app
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── screens/          # Screen components
│   │   │   ├── Auth/
│   │   │   ├── Bartenders/
│   │   │   ├── Bars/
│   │   │   ├── Map/
│   │   │   ├── Shop/
│   │   │   └── Profile/
│   │   ├── navigation/       # Navigation configuration
│   │   ├── services/         # API calls
│   │   ├── store/            # State management
│   │   ├── utils/            # Helper functions
│   │   ├── constants/        # App constants
│   │   └── assets/           # Images, fonts, etc.
│   ├── android/              # Android native code
│   ├── ios/                  # iOS native code
│   └── package.json
│
└── backend/                   # Node.js API
    ├── src/
    │   ├── controllers/      # Request handlers
    │   ├── models/           # Database models
    │   ├── routes/           # API routes
    │   ├── middleware/       # Custom middleware
    │   ├── services/         # Business logic
    │   ├── utils/            # Helper functions
    │   ├── config/           # Configuration files
    │   └── app.js            # Express app setup
    ├── migrations/           # Database migrations
    ├── seeds/                # Seed data
    └── package.json
```

## Development Phases

### Phase 1: Foundation (Weeks 1-2)
- [ ] Set up React Native project with TypeScript
- [ ] Set up Node.js/Express backend
- [ ] Set up PostgreSQL database
- [ ] Design database schema
- [ ] Create database migrations
- [ ] Set up basic authentication (JWT)
- [ ] Create basic UI/UX wireframes

### Phase 2: Core Backend (Weeks 3-4)
- [ ] Implement user authentication endpoints
- [ ] Implement bartender CRUD endpoints
- [ ] Implement bar CRUD endpoints
- [ ] Set up file upload (S3/Cloudinary)
- [ ] Implement geolocation queries
- [ ] Write API documentation

### Phase 3: Mobile App - Authentication & Profiles (Weeks 5-6)
- [ ] Create authentication screens (login, register, password reset)
- [ ] Implement JWT token management
- [ ] Create bartender profile screens
- [ ] Create bar profile screens
- [ ] Implement image upload from mobile
- [ ] Connect to backend API

### Phase 4: Map & Discovery (Week 7)
- [ ] Integrate React Native Maps
- [ ] Display bars on map with markers
- [ ] Implement map filtering
- [ ] Create bar detail view from map
- [ ] Add user location detection

### Phase 5: Search & Browse (Week 8)
- [ ] Create bartender search/browse screen
- [ ] Create bar search/browse screen
- [ ] Implement filters and sorting
- [ ] Add pagination for lists

### Phase 6: E-commerce (Weeks 9-10)
- [ ] Create product catalog backend
- [ ] Integrate Stripe payment processing
- [ ] Create shop screens in mobile app
- [ ] Implement shopping cart
- [ ] Create checkout flow
- [ ] Implement order management

### Phase 7: Polish & Testing (Weeks 11-12)
- [ ] UI/UX refinement
- [ ] Performance optimization
- [ ] Bug fixes
- [ ] Write unit tests
- [ ] Write integration tests
- [ ] Beta testing with real users

### Phase 8: App Store Preparation (Weeks 13-14)
- [ ] Create app icons and splash screens
- [ ] Prepare screenshots for both platforms
- [ ] Write app descriptions and metadata
- [ ] Set up Apple Developer account
- [ ] Set up Google Play Developer account
- [ ] Generate iOS certificates and provisioning profiles
- [ ] Generate Android signing keys
- [ ] Test on physical devices
- [ ] Prepare privacy policy and terms of service

### Phase 9: Deployment (Week 15)
- [ ] Deploy backend to production server
- [ ] Set up production database
- [ ] Configure environment variables
- [ ] Build production iOS app
- [ ] Build production Android app
- [ ] Submit iOS app to App Store
- [ ] Submit Android app to Play Store
- [ ] Respond to review feedback
- [ ] Launch!

## Design Considerations

### Security
- Use HTTPS for all API communication
- Implement rate limiting to prevent abuse
- Sanitize all user inputs
- Use prepared statements to prevent SQL injection
- Store passwords with bcrypt hashing
- Implement CORS properly
- Use environment variables for secrets

### Performance
- Implement Redis caching for frequently accessed data
- Use database indexes on commonly queried fields
- Implement pagination for large data sets
- Optimize images before upload
- Use lazy loading in mobile app
- Implement offline support where appropriate

### User Experience
- Smooth animations and transitions
- Fast load times
- Clear error messages
- Intuitive navigation
- Consistent design language
- Accessibility considerations

### Scalability
- Design API to handle increased load
- Use database connection pooling
- Consider CDN for static assets
- Plan for horizontal scaling of backend

## Open Questions & Decisions Needed

1. **Should we migrate existing Squarespace data?**
   - If yes, we need export/import strategy
   - If no, start fresh with new database

2. **Social features?**
   - Direct messaging between bartenders and bars?
   - Reviews and ratings system?
   - Social media sharing?

3. **Subscription model?**
   - Should bars pay for premium features?
   - Should bartenders pay for premium visibility?
   - Or keep it free and monetize through gift shop?

4. **Push notifications?**
   - New job postings for bartenders?
   - New bartender applications for bars?
   - Order updates?

5. **Admin panel?**
   - Web-based admin interface to manage users, products, etc.?
   - Or handle admin tasks through API only?

6. **Analytics?**
   - What metrics do we want to track?
   - Use Google Analytics, Mixpanel, or custom solution?

## Next Steps

1. Review and finalize this design document
2. Make decisions on open questions
3. Create detailed wireframes/mockups
4. Set up development environment
5. Initialize React Native project
6. Initialize Node.js backend project
7. Begin Phase 1 implementation

---

**Last Updated**: 2025-12-25
**Version**: 1.0
