# MageSuite_CatalogProductListingCompatibility

## Overview

- Module: `MageSuite_CatalogProductListingCompatibility`
- Namespace: `MageSuite\CatalogProductListingCompatibility` (no PHP classes; XML, templates and JS only)
- Package: `creativestyle/magesuite-catalog-product-listing-compatibility`
- GitLab repo: `magesuite/catalog-product-listing-compatibility`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`: recently viewed / compared widgets and the UI listing component
  - `MageSuite_ProductsRenderer`: `products_renderer/recommendation/carousel` endpoint that renders the carousel HTML
  - `MageSuite_ContentConstructorFrontend` (not declared): `Block\Component` used by the `products_list` templates
  - `Magento_CatalogWidget` (not declared): `products_list` widget

## Summary

Lets admins render Magento's catalog widgets with MageSuite components: the Recently Viewed and Recently Compared Products widgets get a "MageSuite Products Carousel" template, and the Catalog Products List widget gets MageSuite carousel, grid (with rows per mobile/tablet/desktop) and product-teaser templates. Recently viewed/compared carousels are fetched as server-rendered HTML from the ProductsRenderer endpoint and re-initialised on the client.

## Features

### 1. Recently viewed / compared as MageSuite carousel (TOYS-891, TOYS-674, MGS-5291)

- Entry: `etc/widget.xml` adds a template option to `catalog_recently_viewed` (selected by default) and `catalog_recently_compared`; templates `view/frontend/templates/product/widget/{viewed,compared}/magesuite-products-carousel.phtml` call `renderApp()` with `displayAsMagesuiteCarousel: true`
- JS: `view/frontend/requirejs-config.js` adds mixin `web/js/product/list/listing-carousel-ext.js` to `Magento_Catalog/js/product/list/listing` and replaces `Magento_Catalog/template/product/list/listing` by `web/template/product/list/listing.html` via `paths`
- Logic:
  - on the first non-empty `filteredRows`, GETs `/products_renderer/recommendation/carousel/` with `id[]` = product IDs, once per component
  - injects `content` into `carouselMarkup`, runs `mage.apply()` and triggers `contentUpdated` on the widget container, so tile widgets such as daily-deal countdowns initialise (TOYS-674)
  - overwrites `form_key` inputs in the injected HTML with the `form_key` cookie, otherwise add-to-cart fails with a session error on cached markup (MGS-5291)
- Gotchas:
  - the `listing.html` replacement applies to every Magento UI product listing, not just these widgets; it is a copy aligned with Magento 2.4.4 and must be re-aligned on core changes
  - the endpoint URL is root-relative and hardcoded in the mixin defaults; with store codes in URLs the store prefix is not added (not verified whether this matters)
  - the product limit of the carousel comes from ProductsRenderer config, not from the widget
  - the container selector is built from `additionalClasses`; a widget without them breaks the `contentUpdated` / form-key step

### 2. Catalog Products List templates (KRA-84, LOWA-164)

- Entry: `etc/widget.xml` adds options `mgs_carousel`, `mgs_grid`, `mgs_product_teaser` to `products_list`, templates in `view/frontend/templates/product/widget/content/`
- Config: widget parameters `grid_rows_mobile` (1), `grid_rows_tablet` (2), `grid_rows_desktop` (2), all `required="true"`
- Logic:
  - each template renders an optional `headline` component, then a content-constructor component (`product-carousel`, `product-grid` or `product-teaser`) with the IDs of the widget's product collection
  - product teaser uses only the SKU of the first product in the collection
- Gotchas:
  - the three `grid_rows_*` parameters are added to every `products_list` widget instance and are required in the widget form, whatever template is chosen
  - layout containers declare only `mgs_carousel` and `mgs_grid`, not `mgs_product_teaser`

## Known inaccuracies

- `module.xml` lacks `MageSuite_ContentConstructorFrontend` and `Magento_CatalogWidget`
- the viewed/compared templates point to the mixin at `/Magento_Catalog/web/js/product/list/listing-carousel-ext.js`; it lives in this module's `view/frontend/web/js/product/list/`
- `etc/changelog.xml` omits the tickets of 1.0.3 (TOYS-891), 1.1.0 (KRA-84) and 1.1.1 (LOWA-164)

## Tests

- None
