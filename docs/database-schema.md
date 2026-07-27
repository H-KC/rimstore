# Database Schema — Digital Voucher Platform

## Tables Overview

### `products`
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PRIMARY KEY, DEFAULT gen_random_uuid() |
| name | text | NOT NULL |
| category | text | NOT NULL |
| image_url | text | |

### `product_variants`
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PRIMARY KEY, DEFAULT gen_random_uuid() |
| product_id | uuid | REFERENCES products(id) ON DELETE CASCADE |
| title | text | NOT NULL |
| cost_price_usd | numeric(10,2) | NOT NULL |
| retail_price_mru | numeric(12,2) | NOT NULL |
| region | text | NOT NULL DEFAULT 'Global' |
| is_active | boolean | NOT NULL DEFAULT true |

### `inventory_codes`
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PRIMARY KEY, DEFAULT gen_random_uuid() |
| variant_id | uuid | REFERENCES product_variants(id) ON DELETE CASCADE |
| digital_code | text | NOT NULL UNIQUE |
| status | text | NOT NULL DEFAULT 'available' CHECK (status IN ('available','reserved','sold')) |

### `orders`
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PRIMARY KEY, DEFAULT gen_random_uuid() |
| whatsapp_number | text | NOT NULL |
| variant_id | uuid | REFERENCES product_variants(id) |
| expected_mru | numeric(12,2) | NOT NULL |
| payment_method | text | NOT NULL CHECK (payment_method IN ('Bankily','Sedad')) |
| receipt_url | text | NOT NULL |
| status | text | NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','completed','rejected')) |
| assigned_code | text | |
| created_at | timestamptz | NOT NULL DEFAULT now() |

## Row Level Security Policies

```sql
-- products: public read, admin write
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public read active products" ON products FOR SELECT USING (true);
CREATE POLICY "Admin write products" ON products FOR ALL USING (auth.role() = 'admin');

-- product_variants: public read active, admin write
ALTER TABLE product_variants ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public read active variants" ON product_variants FOR SELECT USING (is_active = true);
CREATE POLICY "Admin write variants" ON product_variants FOR ALL USING (auth.role() = 'admin');

-- inventory_codes: admin only
ALTER TABLE inventory_codes ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Admin only inventory" ON inventory_codes FOR ALL USING (auth.role() = 'admin');

-- orders: public insert, admin read/write
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public insert orders" ON orders FOR INSERT WITH CHECK (true);
CREATE POLICY "Admin manage orders" ON orders FOR ALL USING (auth.role() = 'admin');
```

## Storage Buckets

```sql
-- Receipt images (private, signed URLs for admin review)
INSERT INTO storage.buckets (id, name, public) VALUES ('receipts', 'receipts', false);
CREATE POLICY "Admin full access" ON storage.objects FOR ALL USING (bucket_id = 'receipts' AND auth.role() = 'admin');
CREATE POLICY "Upload receipts" ON storage.objects FOR INSERT WITH CHECK (bucket_id = 'receipts');
```

## Key Indexes
```sql
CREATE INDEX idx_variants_product ON product_variants(product_id);
CREATE INDEX idx_inventory_variant ON inventory_codes(variant_id) WHERE status = 'available';
CREATE INDEX idx_orders_variant ON orders(variant_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created ON orders(created_at DESC);
```