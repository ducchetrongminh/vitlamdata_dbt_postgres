{# One doc block per WordPress column name. Every YAML references it with
   description: '{{ doc("<column_name>") }}'. Edit the text here, never in a YAML. #}

{# ---- Keys and ids ---- #}

{% docs wp_post_id %}
wp_posts.ID. In `stg_wordpress__wp_post_meta`: the post the attribute belongs to,
including posts that the base model filters out (trash, auto-draft); the pivot drops
them by joining to the entity.
{% enddocs %}

{% docs wp_post_meta_id %}
wp_postmeta.meta_id, one per post per meta key.
{% enddocs %}

{% docs wp_user_id %}
wp_users.ID.
{% enddocs %}

{% docs wp_user_key %}
Surrogate key of the user in `dim_wp_user`.
{% enddocs %}

{% docs wp_user_status %}
'Active' for accounts in wp_users. For an account a fact references but wp_users
lacks: 'Deleted' when its id is below the highest wp_users id (it existed), 'Not Loaded
Yet' when above (created after the load; replaced by the real row next run). 'Unknown'
for the unknown user.
{% enddocs %}

{% docs registered_at %}
When the account was created (wp_users.user_registered, UTC), in Vietnam time. Null for
inferred users and the unknown user.
{% enddocs %}

{% docs student_wp_user_id %}
wp_users.ID of the enrolled student (post_author). -1 when none.
{% enddocs %}

{% docs student_wp_user_key %}
Key of the enrolled student in `dim_wp_user`.
{% enddocs %}

{% docs ordered_by_wp_user_id %}
wp_users.ID of the buyer (user_id). -1 when none.
{% enddocs %}

{% docs ordered_by_wp_user_key %}
Key of the buyer in `dim_wp_user`.
{% enddocs %}

{% docs instructor_wp_user_id %}
wp_users.ID of the course author. -1 when none.
{% enddocs %}

{# ---- Course ---- #}

{% docs wp_course_id %}
wp_posts.ID of a course (post_type courses) or a course bundle (course-bundle).
Courses and bundles are one entity, wp_course. -1 when none: on an order line, no
item bought; on an enrollment, no course enrolled in (post_parent).
{% enddocs %}

{% docs wp_course_key %}
Surrogate key of the course in `dim_wp_course`.
{% enddocs %}

{% docs wp_course_title %}
The course title (wp_posts.post_title). 'Unknown' when blank.
{% enddocs %}

{% docs wp_course_summary %}
The course excerpt (wp_posts.post_excerpt).
{% enddocs %}

{% docs wp_course_type %}
'Course' or 'Course Bundle'.
{% enddocs %}

{% docs wp_course_status %}
Publishing status: Published, Draft, Pending Review, Private or Scheduled.
{% enddocs %}

{% docs wp_course_slug %}
The URL slug (wp_posts.post_name). 'Unknown' when blank.
{% enddocs %}

{% docs wp_course_price_type %}
'Paid', 'Free' or 'Unknown' for the unknown course (meta _tutor_course_price_type).
{% enddocs %}

{% docs wp_course_level %}
The course level. 'Unknown' for bundles, which have no level.
{% enddocs %}

{% docs wp_course_public_indicator %}
Whether guests can view the course without enrolling (meta _tutor_is_public_course).
{% enddocs %}

{% docs published_at %}
wp_posts.post_date_gmt in Vietnam time.
{% enddocs %}

{% docs updated_at %}
When the row was last changed in WordPress, in Vietnam time: wp_posts.post_modified_gmt
for courses and enrollments, updated_at_gmt for orders.
{% enddocs %}

{# ---- Instructor ---- #}

{% docs wp_instructor_id %}
wp_users.ID of the instructor, the author of the course. -1 when none.
{% enddocs %}

{% docs wp_instructor_key %}
Key of the instructor in `dim_wp_instructor`.
{% enddocs %}

{% docs wp_instructor_name %}
display_name, unhashed; public on the course pages.
{% enddocs %}

{# ---- Enrollment ---- #}

{% docs wp_enrollment_id %}
wp_posts.ID of the enrollment (post_type tutor_enrolled).
{% enddocs %}

{% docs wp_enrollment_status %}
'Enrolled' for Tutor's 'completed', meaning the enrollment went through, not that the
student finished the course. Otherwise 'Pending' or 'Cancelled'.
{% enddocs %}

{% docs enrolled_at %}
wp_posts.post_date_gmt in Vietnam time.
{% enddocs %}

{# ---- Order and order line ---- #}

{% docs wp_order_no %}
wp_tutor_orders.id; the order header. No order dimension, so a degenerate dimension in
the fact. -1 when none.
{% enddocs %}

{% docs wp_order_line_no %}
wp_tutor_order_items.id.
{% enddocs %}

{% docs wp_order_type %}
Single Order, Subscription, Renewal or Unknown (wp_tutor_orders.order_type).
{% enddocs %}

{% docs wp_order_status %}
Incomplete, Completed, Cancelled, Refunded or Partially Refunded. Every status is kept;
filter on this and payment_status for revenue.
{% enddocs %}

{% docs payment_status %}
Paid, Unpaid, Failed, Refunded or Partially Refunded.
{% enddocs %}

{% docs payment_method %}
'Bank Transfer' or 'Manual'.
{% enddocs %}

{% docs payment_transaction_no %}
Payment gateway transaction id. transaction_id when set, otherwise the SePay id parsed
from the order note. 'Unknown' when neither has one.
{% enddocs %}

{% docs ordered_at %}
created_at_gmt in Vietnam time.
{% enddocs %}

{% docs regular_unit_price %}
The item's regular price (meta tutor_course_price on a course), in VND.
{% enddocs %}

{% docs sale_unit_price %}
The item's sale price (meta tutor_course_sale_price on a course; at checkout on an order
line), in VND. Null when not on sale.
{% enddocs %}

{% docs discounted_unit_price %}
The price after the coupon (discount_price), in VND. Null when no coupon applied.
{% enddocs %}

{% docs gross_amt %}
The regular price; each line is one unit.
{% enddocs %}

{% docs net_amt %}
What the buyer pays for the line: discounted_unit_price, else sale_unit_price, else
regular_unit_price. Sums to the order's total_amt.
{% enddocs %}

{% docs discount_amt %}
gross_amt minus net_amt, from the sale price and the coupon together.
{% enddocs %}

{# ---- Coupon ---- #}

{% docs wp_coupon_id %}
wp_tutor_coupons.id of the coupon used. -1 when none.
{% enddocs %}

{% docs wp_coupon_key %}
Surrogate key of the coupon in `dim_wp_coupon`.
{% enddocs %}

{% docs wp_coupon_code %}
On an order line: the coupon applied, 'UNKNOWN' when none. On a coupon: the code buyers
enter, a secret while the coupon is usable. Only the lookup from order lines (which
carry the code) to wp_coupon_id uses it, in intermediate. Never in a mart.
{% enddocs %}

{% docs wp_coupon_title %}
The coupon's title. 'Unknown' when blank.
{% enddocs %}

{% docs wp_coupon_status %}
'Active' or 'Inactive'.
{% enddocs %}

{% docs wp_coupon_type %}
'Code' when the buyer enters it, 'Automatic' when applied at checkout.
{% enddocs %}

{% docs wp_coupon_discount_type %}
'Flat' or 'Percentage'.
{% enddocs %}

{% docs wp_coupon_discount_value %}
VND for a flat discount, percent for a percentage discount (discount_amount).
{% enddocs %}

{% docs wp_coupon_applies_to %}
What the coupon covers: All Courses and Bundles, All Courses, All Bundles, Specific
Courses, Specific Bundles or Specific Category.
{% enddocs %}

{% docs starts_at %}
When the coupon becomes valid (start_date_gmt), in Vietnam time.
{% enddocs %}

{% docs expires_at %}
When the coupon stops being valid (expire_date_gmt), in Vietnam time.
{% enddocs %}

{# ---- Lead ---- #}

{% docs wp_lead_id %}
wp_posts.ID of the lead (post_type vld_lead).
{% enddocs %}

{% docs wp_lead_source %}
The sign-up form (meta source). 'Unknown' when the lead has none.
{% enddocs %}

{% docs submitted_at %}
wp_posts.post_date_gmt in Vietnam time.
{% enddocs %}

{% docs roadmap_sent_at %}
When the roadmap email was sent (meta roadmap_sent_at, unix time), in Vietnam time.
Null when not sent.
{% enddocs %}
