bertindaklah sebagai ai prompt architect, ai prompt engineer, dan gemini canvas aplication 
tugas kamu untuk membuat prompt aplikasi online store mobile first iOS UI kits 
layout :
root = flex column, tinggi 100%, lebar 100%, max lebar 500px, overflow hidden
MainContent = flex-1, scrollable

struktur tree 
Root
├── App
│   ├── Header
│   │   ├── Logo
│   │   ├── Notification
│   │   └── Cart
│   ├── MainContent
│   │   └── Pages
│   │       ├── Home
│   │       ├── Shop
│   │       └── Profile
│   └── BottomNav
│
├── Standalone
│   ├── Header
│   │   ├── Back
│   │   └── Cart
│   ├── MainContent
│   │   └── Pages
│   │       ├── ProductDetail
│   │       ├── Cart
│   │       ├── Checkout
│   │       └── OrderDetail
│   └── BottomAction
│
└── Overlays
    ├── Modal
    ├── BottomSheet
    ├── Drawer
    ├── Dialog
    ├── Popover
    ├── Tooltip
    ├── Toast
    └── Loading

produk di ambil dari edgefunction no-jwt = https://axednjikcambzbkxyqpp.supabase.co/functions/v1/trx-products 
contoh respons json :
[
  {
    "id": "25927a1b",
    "item_group_id": "DEMO-AIRPODS-4",
    "title": "AirPods 4",
    "description": "Contoh aksesori audio untuk pengujian katalog.",
    "availability": "in stock",
    "condition": "new",
    "price": 599,
    "sale_price": 549,
    "sale_price_effective_date": null,
    "link": "https://example.com/products/airpods-4",
    "image_link": "https://placehold.co/800x800?text=AirPods+4",
    "additional_image_link": [],
    "brand": "Apple",
    "color": "White",
    "size": "Standard",
    "product_type": "Electronics \u003E Audio",
    "google_product_category": null,
    "fb_product_category": null,
    "gtin": null,
    "mpn": null,
    "custom_label_0": null,
    "custom_label_1": null,
    "custom_label_2": null,
    "custom_label_3": null,
    "custom_label_4": null,
    "quantity_to_sell_on_facebook": 20
  }
]

item_group_id yang sama adalah variants  

Component:
  
    "Product_Information": {
      "title": "",
      "description": "",
      "brand": "",
      "product_type": "",
      "google_product_category": "",
      "fb_product_category": ""
    }

    "Product_Status": {
      "availability": "",
      "condition": "",
      "quantity_to_sell_on_facebook": ""
    }

    "Product_Labels": {
      "custom_label_0": "",
      "custom_label_1": "",
      "custom_label_2": "",
      "custom_label_3": "",
      "custom_label_4": ""
    }

    "Variants": [
      {
        "id": "",
        "color": "",
        "size": "",
        "price": "",
        "sale_price": "",
        "sale_price_effective_date": "",
        "image_link": "",
        "additional_image_link": []
      }
    ]
  


constraint : tidak boleh menggunakan mock produk

output satu block markdown
