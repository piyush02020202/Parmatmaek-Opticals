# Parmatma Ek Opticals - Optical Store Website

Professional optical store e-commerce website with shopping cart and payment functionality.

## 📋 Features

- **Product Catalog**: Browse eyeglasses, sunglasses, lenses, and accessories
- **Shopping Cart**: Add/remove items with quantity management
- **5% GST Tax**: Automatic tax calculation
- **Payment Checkout**: UPI and Card payment options
- **Responsive Design**: Mobile-friendly interface
- **Professional SVG Graphics**: High-quality product images
- **Local Storage**: Cart persistence across browser sessions

## 📁 Project Structure

```
├── index.html          # Home page
├── products.html       # Products catalog with cart functionality
├── services.html       # Services page
├── about.html         # About page
├── cart.html          # Shopping cart & checkout page
├── glasses*.svg       # Eyeglass product images
├── sunglasses*.svg    # Sunglasses product images
├── lens*.svg          # Lens product images
├── accessories*.svg   # Accessories product images
├── vercel.json        # Vercel deployment config
└── .gitignore         # Git ignore rules
```

## 🎨 Design System

- **Primary Color**: #1a5f7a (Teal)
- **Accent Color**: #a0d995 (Green)
- **Background**: #f8f9fa (Light Gray)
- **Font**: Segoe UI, Tahoma, Geneva, Verdana

## 🛍️ How to Use

1. **Browse Products**: Visit the Products page to view all items
2. **Add to Cart**: Click "Add to Cart" on any product
3. **View Cart**: Click the cart icon or visit cart.html
4. **Adjust Quantities**: Use +/- buttons to modify quantities
5. **Checkout**: Click "Proceed to Checkout"
6. **Payment**: Select UPI or Card payment method
7. **Confirmation**: Payment confirmation with order summary

## 🚀 Deployment

### Deploy to Vercel (Recommended)

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/parmatma-optical-store.git
   git push -u origin main
   ```

2. **Connect to Vercel**:
   - Visit [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will auto-detect it as a static site
   - Click "Deploy"

3. **Your site will be live at**: `https://your-project.vercel.app`

### Environment Setup

No environment variables required for this static site.

## 💳 Payment System

- **Type**: Simple local payment simulation
- **Methods**: UPI and Card
- **Features**:
  - Order summary with itemization
  - Automatic tax calculation
  - Payment history tracking (localStorage)
  - Success/failure alerts

## 📊 Shopping Cart Features

- **Persistent Storage**: Cart data saved in browser localStorage
- **Quantity Management**: Increase/decrease items
- **Item Removal**: Delete products from cart
- **Real-time Totals**: Live calculation of subtotal, tax, and total
- **Empty Cart Handling**: Show empty message when no items

## 🎯 Next Steps

To enhance the website:
- [ ] Connect real payment gateway (Razorpay, Stripe, etc.)
- [ ] Add backend server for order management
- [ ] Implement user authentication
- [ ] Add product search and filtering
- [ ] Create admin dashboard
- [ ] Setup email notifications
- [ ] Add inventory management

## 📞 Contact Information

**Parmatma Ek Opticals**
- 📞 Phone: +91 8806115215
- 📧 Email: info@parmatmaekopticals.com
- 📍 Location: Behind ST BusStand Mauda, Nagpur, 441104

## 📄 License

MIT License - Feel free to use and modify

## ✨ Credits

Built with HTML5, CSS3, and Vanilla JavaScript
