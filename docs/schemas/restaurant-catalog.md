# Restaurant Catalog Schema

## Table of Contents

- [Overview](#overview)
- [Schema Definition](#schema-definition)
- [Field Reference](#field-reference)
- [JSON Example](#json-example)
- [Cuisine Taxonomy](#cuisine-taxonomy)
- [Price Tier Reference](#price-tier-reference)

---

## Overview

The restaurant catalog is the core entity in the system. Each restaurant record combines structured operational data with ML-generated enrichments (embeddings, NLP tags, sentiment scores).

- **Storage**: PostgreSQL (primary), S3 Parquet (offline feature store), Redis (online feature store)
- **Update mechanism**: Daily batch refresh + real-time webhooks from partners
- **Unique identifier**: `restaurant_id` (stable UUID, never reused)

---

## Schema Definition

```yaml
Restaurant:
  type: object
  required:
    - restaurant_id
    - name
    - location
    - cuisine
    - operations
    - pricing
    - status
  properties:

    # --- Basic Info ---
    restaurant_id:
      type: string
      description: Globally unique restaurant identifier
      example: "rst_3b7c9e1a2f4d5e6b"

    name:
      type: string
      maxLength: 200
      example: "Pho Saigon House"

    description:
      type: string
      maxLength: 2000
      description: Free-text description; used for NLP tag generation and text embedding

    phone:
      type: string
      example: "+84-28-3812-3456"

    website:
      type: string
      format: uri
      nullable: true
      example: "https://phosaigonhouse.vn"

    # --- Location ---
    location:
      type: object
      required: [address, city, country, lat, lng, geohash]
      properties:
        address:
          type: string
          example: "123 Nguyen Hue Boulevard"
        district:
          type: string
          example: "District 1"
        city:
          type: string
          example: "Ho Chi Minh City"
        country:
          type: string
          format: iso-3166-1-alpha-2
          example: "VN"
        lat:
          type: number
          minimum: -90
          maximum: 90
          example: 10.7769
        lng:
          type: number
          minimum: -180
          maximum: 180
          example: 106.7009
        geohash:
          type: string
          description: Geohash precision 7 (~153m × 153m)
          example: "w3gv2c5"

    # --- Cuisine ---
    cuisine:
      type: object
      required: [primary_cuisine, cuisine_types]
      properties:
        cuisine_types:
          type: array
          items:
            type: string
          description: All applicable cuisine types (from taxonomy)
          example: ["vietnamese", "asian", "noodles", "soup"]
        primary_cuisine:
          type: string
          description: Main cuisine type (single value)
          example: "vietnamese"

    # --- Operations ---
    operations:
      type: object
      properties:
        operating_hours:
          type: object
          description: Opening hours per weekday (24h format, local timezone)
          properties:
            monday:    { $ref: "#/DayHours" }
            tuesday:   { $ref: "#/DayHours" }
            wednesday: { $ref: "#/DayHours" }
            thursday:  { $ref: "#/DayHours" }
            friday:    { $ref: "#/DayHours" }
            saturday:  { $ref: "#/DayHours" }
            sunday:    { $ref: "#/DayHours" }
        timezone:
          type: string
          example: "Asia/Ho_Chi_Minh"
        is_open_now:
          type: boolean
          description: Computed field at query time; not stored persistently
        reservation_required:
          type: boolean
          default: false
        accepts_walk_ins:
          type: boolean
          default: true

    DayHours:
      type: object
      properties:
        open:
          type: string
          pattern: "^([01][0-9]|2[0-3]):[0-5][0-9]$"
          example: "07:00"
        close:
          type: string
          pattern: "^([01][0-9]|2[0-3]):[0-5][0-9]$"
          example: "22:00"
        closed:
          type: boolean
          default: false
          description: Set to true for weekly closed days

    # --- Pricing ---
    pricing:
      type: object
      properties:
        price_tier:
          type: string
          enum: ["$", "$$", "$$$", "$$$$"]
          description: "$ <$15 | $$ $15-$30 | $$$ $30-$60 | $$$$ >$60 per person"
        avg_meal_price_usd:
          type: number
          description: Average meal price per person in USD
          example: 12.50

    # --- Ratings ---
    ratings:
      type: object
      properties:
        avg_rating:
          type: number
          minimum: 0
          maximum: 5
          example: 4.3
        total_reviews:
          type: integer
          example: 1842
        rating_breakdown:
          type: object
          properties:
            food:
              type: number
              minimum: 0
              maximum: 5
            service:
              type: number
              minimum: 0
              maximum: 5
            ambiance:
              type: number
              minimum: 0
              maximum: 5
            value:
              type: number
              minimum: 0
              maximum: 5

    # --- Dietary ---
    dietary:
      type: object
      properties:
        vegetarian_options:
          type: boolean
        vegan_options:
          type: boolean
        halal:
          type: boolean
        gluten_free:
          type: boolean
        allergen_info:
          type: array
          items:
            type: string
          description: Known allergens present in menu items
          example: ["peanuts", "shellfish", "gluten"]

    # --- Ambiance ---
    ambiance:
      type: object
      properties:
        tags:
          type: array
          items:
            type: string
            enum:
              - romantic
              - family-friendly
              - business
              - casual
              - fine-dining
              - quick-bite
              - outdoor
              - live-music
              - rooftop
              - pet-friendly
          description: Ambiance descriptors (ML-tagged from reviews + manual)

    # --- Capacity ---
    capacity:
      type: object
      properties:
        total_seats:
          type: integer
          example: 80
        private_rooms:
          type: integer
          default: 0
        outdoor_seating:
          type: boolean
          default: false
        parking:
          type: boolean
          default: false

    # --- Media ---
    media:
      type: object
      properties:
        photos:
          type: array
          items:
            type: string
            format: uri
          description: CDN URLs for restaurant photos
        menu_url:
          type: string
          format: uri
          nullable: true

    # --- ML Embeddings (internal) ---
    embeddings:
      type: object
      description: ML-generated embeddings; not returned in API responses
      properties:
        text_embedding:
          type: array
          items:
            type: number
          minItems: 768
          maxItems: 768
          description: Sentence-BERT embedding (768d) from name + description + cuisine tags
        image_embedding:
          type: array
          items:
            type: number
          minItems: 512
          maxItems: 512
          description: ResNet-50 embedding (512d) from primary photo

    # --- Metadata ---
    metadata:
      type: object
      properties:
        popularity_score:
          type: number
          minimum: 0
          maximum: 1
          description: Time-decayed popularity score (updated hourly)
        status:
          type: string
          enum: [active, temporarily_closed, permanently_closed, pending_review]
        data_sources:
          type: array
          items:
            type: string
          example: ["partner_api", "google_places"]
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time
```

---

## Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `restaurant_id` | string | ✅ | Unique stable identifier |
| `name` | string | ✅ | Restaurant display name |
| `location.lat` | float | ✅ | Latitude (WGS84) |
| `location.lng` | float | ✅ | Longitude (WGS84) |
| `location.geohash` | string | ✅ | Geohash precision 7 for ANN proximity |
| `cuisine.primary_cuisine` | string | ✅ | Single primary cuisine from taxonomy |
| `cuisine.cuisine_types` | string[] | ✅ | All applicable cuisines |
| `operations.is_open_now` | bool | Computed | Computed at query time, not stored |
| `pricing.price_tier` | enum | ✅ | $, $$, $$$, $$$$ |
| `ratings.avg_rating` | float | — | Updated daily from review ingestion |
| `dietary.*` | bool | — | Explicit dietary flags |
| `embeddings.text_embedding` | float[768] | Internal | Not exposed in API responses |
| `metadata.popularity_score` | float | — | Updated hourly by batch job |

---

## JSON Example

```json
{
  "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
  "name": "Pho Saigon House",
  "description": "Authentic Vietnamese pho and street food in a casual setting. Known for our rich, slow-cooked bone broth and fresh herbs.",
  "phone": "+84-28-3812-3456",
  "website": "https://phosaigonhouse.vn",
  "location": {
    "address": "123 Nguyen Hue Boulevard",
    "district": "District 1",
    "city": "Ho Chi Minh City",
    "country": "VN",
    "lat": 10.7769,
    "lng": 106.7009,
    "geohash": "w3gv2c5",
    "timezone": "Asia/Ho_Chi_Minh"
  },
  "cuisine": {
    "cuisine_types": ["vietnamese", "asian", "noodles", "soup"],
    "primary_cuisine": "vietnamese"
  },
  "operations": {
    "operating_hours": {
      "monday":    { "open": "07:00", "close": "22:00" },
      "tuesday":   { "open": "07:00", "close": "22:00" },
      "wednesday": { "open": "07:00", "close": "22:00" },
      "thursday":  { "open": "07:00", "close": "22:00" },
      "friday":    { "open": "07:00", "close": "23:00" },
      "saturday":  { "open": "08:00", "close": "23:00" },
      "sunday":    { "open": "08:00", "close": "21:00" }
    },
    "timezone": "Asia/Ho_Chi_Minh",
    "is_open_now": true,
    "reservation_required": false,
    "accepts_walk_ins": true
  },
  "pricing": {
    "price_tier": "$$",
    "avg_meal_price_usd": 12.50
  },
  "ratings": {
    "avg_rating": 4.3,
    "total_reviews": 1842,
    "rating_breakdown": {
      "food": 4.5,
      "service": 4.1,
      "ambiance": 4.0,
      "value": 4.6
    }
  },
  "dietary": {
    "vegetarian_options": true,
    "vegan_options": false,
    "halal": true,
    "gluten_free": false,
    "allergen_info": ["peanuts", "shellfish"]
  },
  "ambiance": {
    "tags": ["casual", "family-friendly", "quick-bite"]
  },
  "capacity": {
    "total_seats": 80,
    "private_rooms": 0,
    "outdoor_seating": true,
    "parking": false
  },
  "media": {
    "photos": [
      "https://cdn.example.com/restaurants/rst_3b7c9e/photo_1.jpg",
      "https://cdn.example.com/restaurants/rst_3b7c9e/photo_2.jpg"
    ],
    "menu_url": "https://cdn.example.com/restaurants/rst_3b7c9e/menu.pdf"
  },
  "metadata": {
    "popularity_score": 0.82,
    "status": "active",
    "data_sources": ["partner_api", "google_places"],
    "created_at": "2022-06-01T08:00:00Z",
    "updated_at": "2024-03-15T02:30:00Z"
  }
}
```

---

## Cuisine Taxonomy

The system uses a hierarchical cuisine taxonomy with 120+ types. Top-level categories:

| Category | Examples |
|----------|---------|
| Asian | Vietnamese, Japanese, Chinese, Korean, Thai, Indian, Indonesian |
| European | Italian, French, Spanish, Greek, German, Mediterranean |
| American | American, Mexican, Tex-Mex, BBQ, Cajun |
| Middle Eastern | Lebanese, Turkish, Persian, Israeli |
| African | Ethiopian, Moroccan, Nigerian |
| Fusion | Asian Fusion, Modern Australian, Pan-Asian |
| Dietary-specific | Vegan, Vegetarian, Raw Food, Gluten-Free |
| Meal type | Breakfast, Brunch, Desserts, Coffee & Tea, Seafood, Steakhouse |

---

## Price Tier Reference

| Tier | Symbol | Avg Price per Person | Target Segment |
|------|--------|---------------------|----------------|
| 1 | `$` | Under $15 | Budget, casual, fast food |
| 2 | `$$` | $15 – $30 | Mid-range, family dining |
| 3 | `$$$` | $30 – $60 | Upscale casual, business lunch |
| 4 | `$$$$` | Over $60 | Fine dining, special occasions |

Price tier is updated quarterly based on aggregated order data per restaurant.
