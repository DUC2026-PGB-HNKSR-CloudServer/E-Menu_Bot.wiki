# រចនាសម្ព័ន្ធទិន្នន័យ (Supabase✅ / PostgreSQL)

គម្រោងនេះប្រើប្រាស់ **Supabase** ដើម្បីផ្ទុកទិន្នន័យ។ ខាងក្រោមនេះជាតារាង (Tables) ទាំង ៤ ដែលត្រូវមាននៅក្នុង Database៖

### 1. `all_users`
ប្រើសម្រាប់សន្សំ ID អតិថិជន ដើម្បីឱ្យ Admin អាចប្រើ Command `/broadcast` បាន។
* `user_id` (BIGINT) - PRIMARY KEY
* `joined_at` (TIMESTAMP) - ថ្ងៃខែដែលប្រើប្រាស់ដំបូង

### 2. `users_profile`
ផ្ទុកការកំណត់ផ្ទាល់ខ្លួនរបស់ភ្ញៀវ។
* `user_id` (BIGINT) - PRIMARY KEY
* `phone` (TEXT) - លេខទូរស័ព្ទ
* `table_number` (TEXT) - លេខតុចុងក្រោយដែលអង្គុយ
* `language` (TEXT) - ភាសាដែលបានរើស (`km` ឬ `en`)

### 3. `menu_items`
ផ្ទុកបញ្ជីមុខម្ហូប ងាយស្រួលកែប្រែដោយមិនបាច់ប៉ះពាល់កូដ។
* `id` (BIGINT) - PRIMARY KEY (Auto Increment)
* `category` (TEXT) - ប្រភេទម្ហូប (ឧ. Pizza, Drinks)
* `name_km` (TEXT) - ឈ្មោះខ្មែរ
* `name_en` (TEXT) - ឈ្មោះអង់គ្លេស
* `price` (REAL) - តម្លៃ ($)
* `photo_url` (TEXT) - តំណភ្ជាប់រូបភាពអាហារ

### 4. `orders_history`
សៀវភៅកត់ត្រាការលក់ និងវិក័យបត្រ។
* `id` (BIGINT) - PRIMARY KEY
* `order_id` (BIGINT) - លេខវិក័យបត្រ (៥ ខ្ទង់)
* `user_id` (BIGINT) - ID អ្នកទិញ
* `table_number` (TEXT) - លេខតុ
* `items` (JSONB) - មុខម្ហូបដែលបានទិញ (វេចខ្ចប់ជា JSON)
* `total_price` (REAL) - តម្លៃសរុប
* `status` (TEXT) - ស្ថានភាព (Pending, Accepted, Serving, Rejected)
* `created_at` (TIMESTAMP) - កាលបរិច្ឆេទបញ្ជាទិញ