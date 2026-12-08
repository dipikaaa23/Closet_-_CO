# CLOSET & CO. — Fashion E-Commerce Website

## Project Description

CLOSET & CO. is a frontend fashion e-commerce website developed as an academic Web Development project.

The website provides an online clothing shopping experience where users can explore fashion products, browse different categories, save their favourite items, manage a shopping cart and experiment with outfit colour combinations using an interactive Colour Studio.

The project focuses on creating a simple, user-friendly and visually appealing fashion shopping experience using frontend web technologies.

## Features

### 1. Home Page
- Attractive homepage with a fashion-focused design.
- Navigation between different website sections.
- Featured products and clothing categories.
- Quick access to the Shop and Colour Studio.

### 2. Shopping Catalogue
- 42 starter product entries.
- Women's, men's and other clothing categories.
- Product names, descriptions, prices and images.
- Product search and category filtering.
- Sorting and product details.
- Product prices displayed in NPR.

### 3. Colour Styling Studio
- Separate women's and men's fashion illustrations.
- Independent top and trouser colour customisation.
- Hair colour customisation.
- Predefined colour swatches.
- Ready-made outfit colour combinations.
- Height and weight sliders for approximate visual scaling.
- Body-shape selection.
- Reset option to restore default colours and settings.

### 4. Wishlist
- Add products to favourites.
- Remove products from the wishlist.
- View saved products.

### 5. Shopping Cart
- Add products to the cart.
- Increase or decrease product quantities.
- Remove products from the cart.
- View the shopping total.

### 6. Checkout
- Delivery information form.
- Demonstration payment options:
  - Cash on Delivery
  - eSewa
  - Khalti
- Demo order placement.

### 7. Shopkeeper / Admin Section
- Add new products.
- Edit existing product information.
- Delete products.
- View current product listings.
- View demonstration orders.

### 8. About Section
- Information about the CLOSET & CO. concept and project.

## Technologies Used

- **HTML5:** Used to create the structure and content of the website.
- **CSS3:** Used for styling, layouts, colours, responsive design and visual presentation.
- **JavaScript:** Used to implement interactive features and website functionality.
- **Browser Local Storage:** Used to store shopping cart data, wishlist items, product information and demonstration orders.
- **Canvas API:** Used for image processing and independent colour customisation in the Colour Studio.

## Project Structure

```text
CLOSET_AND_CO_FINAL/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
└── assets/
    ├── closet-co-icon.svg
    │
    └── models/
        ├── women-base.png
        ├── women-top-mask.png
        ├── women-bottom-mask.png
        ├── women-hair-mask.png
        ├── women-skin-mask.png
        ├── men-base.png
        ├── men-top-mask.png
        ├── men-bottom-mask.png
        ├── men-hair-mask.png
        └── men-skin-mask.png
```

## How to Run the Project

1. Download or clone this repository.
2. Extract the project folder if downloaded as a ZIP file.
3. Open the project folder in Visual Studio Code.
4. Install the **Live Server** extension if it is not already installed.
5. Open `index.html`.
6. Right-click inside the HTML file and select **Open with Live Server**.
7. The website will open in your default browser.

**Note:** An internet connection is required to load the externally hosted product photographs and Google Fonts.

## Project Limitations

- This is a frontend-only academic project.
- No backend server or database is connected.
- User accounts and authentication are not implemented.
- Shopping data is stored locally in the browser using Local Storage.
- Checkout and payment options are demonstrations only. No real transactions are processed.
- Product photographs depend on external image URLs and may not load if the image host is unavailable.
- The Colour Studio provides illustrative colour customisation, not realistic 3D garment fitting or fabric simulation.
- Height and weight controls provide approximate visual scaling rather than actual body measurements or clothing-size calculations.

## Purpose of the Project

The purpose of CLOSET & CO. is to apply practical frontend web development concepts by building an interactive fashion e-commerce website.

Through this project, I explored HTML page structuring, CSS styling, JavaScript DOM manipulation, event handling, browser Local Storage and Canvas-based image processing.

---

**Project:** CLOSET & CO.  
**Project Type:** Frontend Web Development  
**Technologies:** HTML, CSS and JavaScript