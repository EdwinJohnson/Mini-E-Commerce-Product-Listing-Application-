# Mini E-Commerce Product Listing Application

A modern, responsive e-commerce product listing application built with Next.js 14, TypeScript, and Tailwind CSS.

## Features

### 🏠 Home Page
- Display a grid of products with images, names, and prices
- Responsive design that works on mobile and desktop
- "View Details" button for each product

### 📱 Product Details Page
- Large product image display
- Product title and price
- Detailed product description
- "Add to Cart" functionality
- Product features list

### 🛒 Shopping Cart
- Global cart state management using React Context
- Cart item count displayed in navigation
- Add to cart functionality with visual feedback

### 🎨 Design & UX
- Clean, modern UI with Tailwind CSS
- Responsive navigation bar with logo and cart icon
- Mobile-friendly design
- Smooth transitions and hover effects
- Professional typography and spacing

### 🔧 Technical Features
- Next.js 14 with App Router
- TypeScript for type safety
- API routes for product data
- Server-side rendering for home page
- Client-side data fetching for product details
- Mock product data with realistic product information

## Project Structure

```
├── app/
│   ├── api/
│   │   └── products/
│   │       ├── route.ts              # GET /api/products
│   │       └── [id]/route.ts         # GET /api/products/[id]
│   ├── context/
│   │   └── CartContext.tsx           # Global cart state management
│   ├── globals.css                    # Global styles and Tailwind imports
│   ├── layout.tsx                     # Root layout with CartProvider
│   ├── page.tsx                       # Home page with product listing
│   └── products/
│       └── [id]/
│           └── page.tsx               # Product details page
├── components/
│   ├── Navigation.tsx                 # Responsive navigation bar
│   └── ProductCard.tsx                # Product card component
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Clone or download the project
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   npm install
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## API Endpoints

### GET /api/products
Returns a list of all products with their details.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Wireless Headphones",
    "price": 79.99,
    "description": "Premium wireless headphones...",
    "image": "https://images.unsplash.com/..."
  }
]
```

### GET /api/products/[id]
Returns a single product by ID.

**Response:**
```json
{
  "id": 1,
  "name": "Wireless Headphones",
  "price": 79.99,
  "description": "Premium wireless headphones...",
  "image": "https://images.unsplash.com/..."
}
```

## Technologies Used

- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **React Context** - State management

## Key Features Implementation

### Responsive Design
- Mobile-first approach with Tailwind CSS
- Grid layouts that adapt to screen size
- Responsive navigation with hamburger menu (can be extended)

### State Management
- React Context for global cart state
- Cart count persists across page navigation
- Simple and efficient state updates

### API Integration
- Next.js API routes for backend functionality
- Server-side rendering for optimal performance
- Error handling and loading states

### User Experience
- Smooth transitions and hover effects
- Loading states for better perceived performance
- Error handling with user-friendly messages
- Intuitive navigation flow

## Future Enhancements

- Shopping cart page with item management
- Product search and filtering
- User authentication
- Order management system
- Payment integration
- Product reviews and ratings
- Wishlist functionality
- Admin dashboard for product management

## License

This project is open source and available under the [MIT License](LICENSE).
