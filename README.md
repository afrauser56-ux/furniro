
Furniro — Furniture Store Frontend

Project README

Project Overview

A responsive furniture e-commerce frontend built with Next.js, TypeScript, and Tailwind CSS. This project is part of my frontend development practice, where I explore modern React and Next.js workflows while working with a complete furniture-store interface.

Furniro presents a modern online furniture shopping experience. Visitors can browse products, view product details, filter and sort the catalogue, and manage a shopping cart, wishlist, and product comparison list.

The project is based on the free Furniro template by ThemeWagon. The existing template implementation is used as the starting point for learning and further development; it should not be mistaken for a design or application built entirely from scratch.

Features

Home page — furniture collections, category browsing, featured products, room inspiration, and image gallery.

Shop page — product filtering, sorting, grid/list views, and pagination.

URL-based filters — shop filter and sorting state is represented in the URL, making views easier to bookmark and share.

Product details — product images, descriptions, specifications, reviews, and related products.

Shopping cart — add products, update quantities, and view cart totals.

Wishlist — save favourite products in the browser.

Product comparison — compare up to three products.

Checkout demo — billing form, order summary, payment-method selection, and confirmation flow.

Contact page — contact information and a demo contact form.

Responsive interface — layouts for mobile, tablet, and desktop screens.

Static export — build the frontend as static files for hosting.

Tech Stack

Next.js — React framework and application routing

TypeScript — type-safe JavaScript

Tailwind CSS — styling and responsive layouts

Hummingbird React — UI components and interface interactions

Lucide — icons

localStorage — browser-side persistence for cart, wishlist, and comparison data

pnpm — package management

Getting Started

Requirements

Node.js 20.9 or later

pnpm

Installation

Clone the repository and install its dependencies:

git clone <your-repository-url>
cd furniro
pnpm install

Run the development server

pnpm dev

Open http://localhost:3000/furniro in your browser.

Build for production

pnpm build

The static site is generated in the out/ directory.

Preview the production build

pnpm preview

Open http://localhost:4313/furniro/ to preview the exported site.

Project Structure

src/
├── app/                 # Pages, routes, layouts, and global styles
├── assets/              # Product, room, and gallery images
├── components/          # Reusable UI components grouped by feature
└── lib/                 # Product data, cart store, and helper functions

build/                   # Build, preview, and image-optimization scripts

Implementation Notes

Product catalogue content is maintained in src/lib/data.ts.

Product details and related product information are maintained in src/lib/catalog.ts.

Cart, wishlist, and comparison state are handled in src/lib/cart.tsx and persisted with browser localStorage.

Shop filtering and sorting use URL query parameters.

The project supports static export through the Next.js build configuration.

Current Scope and Limitations

This repository is a frontend demonstration project.

Cart, wishlist, and comparison data are stored in the browser.

Checkout is a demonstration flow; it does not process payments or create real orders.

The contact form is a demonstration and is not connected to a backend.

No production database, authentication system, or payment gateway is included.

What I'm Practising

Building and understanding applications with Next.js and TypeScript.

Organising reusable components by feature.

Working with product data and dynamic product pages.

Managing client-side state and browser storage.

Implementing URL-driven filtering, sorting, and pagination.

Creating responsive user interfaces.

Preparing a frontend for static deployment.

Credits and Attribution

The starting design and template are based on the free Furniro template by ThemeWagon, with design by UI-UX Expert.

Icons: Lucide — https://lucide.dev/

Fonts: Poppins and Montserrat — https://fonts.google.com/

UI components: Hummingbird React — https://react.hbui.dev/

This project retains the original template attribution. Any future customisations or additional features should be described separately and accurately.

License

This project is distributed under the MIT License. See the LICENSE file for details.
