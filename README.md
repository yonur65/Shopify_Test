# Shopify Collection Variant Implementation

This repository contains a customized Shopify theme based on "Dawn". The goal was to enhance the collection page by displaying individual product color variations as separate cards in the product grid.

## Key Accomplishments
- **Variant Grid Rendering**: Modified the collection template to iterate over product variants instead of just products.
- **Color Swatch Logic**: Implemented logic to filter and display variants based on their 'Color' option.
- **Link Integrity**: Each variant card links directly to its specific variant URL on the product page.
- **Theme Customization**: Maintained the clean aesthetics of the Dawn theme while adding advanced functionality.

## Implementation Details
- **Base Theme**: Dawn 15.3.0
- **Liquid Modifications**: 
  - Updated `main-collection-product-grid.liquid` to handle variant iteration.
  - Created/Modified `card-variant.liquid` for specialized rendering.
- **CSS**: Subtle styling adjustments for responsive variant layouts.

## Usage
1. Upload the theme to your Shopify store.
2. Navigate to any collection page to see variants displayed as individual grid items.
3. Use the theme customizer to toggle variant display settings (if applicable).
