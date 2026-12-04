# PIRATINI LA 9DART

منصة جزائرية لتعلم الأمن السيبراني بالدارجة. تحديات، XP، Leaderboard، شارات.

## كيفاش تخدم
- الموقع ملفات ثابتة (`index.html` + `config.js`) على GitHub Pages.
- كل شيء حساس في Supabase: الـ flags محفوظة كـ hash فقط في `private.lab_flags` ولا يقراها المتصفح.
- التحقق في دالة `submit_flag` (حد 8 محاولات في الدقيقة، تمنح XP والشارات).
- الدوال: `submit_flag`, `get_leaderboard`, `get_my_stats`, `get_public_stats`, `set_username`.

## النشر
1. ارفع هاد الملفات لـ repo (الـ workflow موجود في `.github/workflows`).
2. Supabase ← Authentication ← URL Configuration: حط رابط الموقع في Site URL وفي Redirect URLs.
3. Google OAuth (اختياري): فعله من Authentication ← Providers.

## تحذير مهم
**ما ترفعش `SOLUTIONS_PRIVATE.md` لـ GitHub أبداً.** فيه حلول كل التحديات. الـ workflow ينشر مجلد الـ repo كامل، فخليه برا المجلد. (`.gitignore` يمنعو كحماية إضافية.)

## إضافة تحدي جديد
```sql
insert into public.labs (id,module_id,title_ar,title_en,description_ar,difficulty,lab_type,xp_reward,estimated_minutes,sort_order,publication_status,category,brief_ar,artifact,hint_ar)
values ('ctf-jdid','web-threats','عنوان','Title','وصف قصير',2,'browser',80,20,50,'published','Web','القصة','البيانات','تلميح');
insert into private.lab_flags (lab_id, flag_hash)
values ('ctf-jdid', extensions.digest('PIRATINI{flag_jdid}','sha256'));
```
(`estimated_minutes` لازم يكون ≥ 5 تقريباً.)

## الأمان
- أسماء الـ Leaderboard هي username فقط، ما يظهر إيميل أبداً.
- الواجهة تكتب النصوص بـ textContent فقط (ما كاين innerHTML) وتقبل روابط http/https فقط.
- RLS مفعل، و`anon` يقرا المحتوى المنشور فقط.

## المختبرات Docker
في حزمة منفصلة `piratini-labs`. تبقى `draft` حتى تتنشر على VPS مع HTTPS، وبعدها:
```sql
update public.labs set lab_url='https://labs.xxx.dz/sqli', publication_status='published' where id='lab-sqli';
```
