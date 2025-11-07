# Menu Image Guide

## How to Add Images to Menu Cards

### Basic Usage

To add an image to any menu card, insert the image tag **before** the `card-header` div:

```html
<div class="menu-card">
    <!-- Add your image here -->
    <img src="images/your-image.jpg" alt="Item Name" class="menu-card-image">
    
    <div class="card-header">
        <h3>Item Name</h3>
        <span class="price">$5.00</span>
    </div>
    <p class="description">Item description</p>
</div>
```

### With Vintage Filter

For a vintage/sepia effect that matches your cafe theme:

```html
<img src="images/espresso.jpg" alt="Espresso" class="menu-card-image vintage-filter">
```

### Without Vintage Filter

For normal, full-color images:

```html
<img src="images/latte.jpg" alt="Latte" class="menu-card-image">
```

## Image Recommendations

- **Size**: 600x400px or similar landscape ratio
- **Format**: JPG or PNG
- **Location**: Place images in the `images/` folder
- **File naming**: Use lowercase with hyphens (e.g., `chocolate-cake.jpg`)

## Features

✅ Automatic rounded corners with border  
✅ Hover zoom effect  
✅ Optional vintage sepia filter  
✅ Responsive on all devices  
✅ Consistent height (200px) across all cards  

## Example

```html
<!-- Hot Chocolate with vintage filter -->
<div class="menu-card">
    <img src="images/hot-chocolate.jpg" alt="Hot Chocolate" class="menu-card-image vintage-filter">
    <div class="card-header">
        <h3>Hot Chocolate</h3>
        <span class="price">$4.00</span>
    </div>
    <p class="description">Rich Belgian chocolate with whipped cream</p>
</div>
```
