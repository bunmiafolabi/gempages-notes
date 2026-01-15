# **GemPages V7 Page Build Documentation**

---

## **Section 1: Hero Section**

* I searched for the **Hero element** and dragged it into the editor.
* In the **Hero Element settings**, I changed the **Height** under the **Size** section to **Fit Screen (100vh)**.
* Under **Background settings**, I removed the default background image and applied a background color of **#efd1b699** (very light orange).
* I removed the default **Heading (H2)**, **Paragraph**, and **Button** elements inside the Hero section, leaving only the row.
* I created a **row layout with two columns (1 row, 2 columns)**.
* In the **left column**:

  * I added headings, paragraph text, and buttons.
  * Under **Text Style**, I set the **Align** option to **Left**.
  * Appropriate margins were applied between elements.
* In the **right column**:

  * I dragged in an **Image element** and replaced the default image by browsing from the system gallery.
  * A **gap of 32px** was applied between the columns.
  * The image was styled with a **border radius of 12px**.
  * A **medium box shadow** was applied under **Shape settings**, using the color **#121212 (black)**.
* Since the right column was taller than the left:

  * I set the **left column height** to **Full** under **Size settings**, allowing it to stretch to **100% of the parent height**.
  * The left column vertical alignment remained **Align Top**.
* Text styling:

  * Applied text colors **#8a4a2d**, **#121212**, and **#636363** to headings and paragraphs.
  * Used **Inter** font for all text.
  * Adjusted **font weights** (bold, semi-bold, normal), **text transform** (uppercase where required), and **line-height** appropriately.
* Button customization:

  * Updated button labels to **“Explore Collection”** and **“View Lookbook.”**
  * “Explore Collection” button:

    * Background color: **#8a4a2d (brown)**
    * Text color: **white**
  * “View Lookbook” button:

    * Background color: **white**
    * Text color: **black**
  * Under **Shape settings**, set **border radius to 8px** and removed border colors.
  * Under **Effects**, removed the **Hover effects** by clicking the cancel (✕) icon.
* Button row layout:

  * Under **Column Width**, selected **Fit to Content**.
  * Under **Column Spacing**, applied a **gap of 8px**.

---

## **Section 2: Feature / Product Section**

* I created a **new section** by dragging a row below the Hero section.
* Applied **80px padding** to both the **top and bottom** of the section.
* Set the **background color to white**.
* For the first three text elements (paragraph and headings):

  * Under **Text Style**, alignment was set to **Center**.
  * Font sizes were adjusted.
  * Vertical margins were applied between the texts.
* Product creation (Shopify Admin):

  * Exited GemPages and navigated to **Shopify Admin → Products**.
  * Clicked **Add Product** and created **four products**:

    * Luxury Watch
    * Silk Scarf
    * Leather Handbag
    * Designer Sunglasses
  * Added title, description, media, category, price, compare-at price, and inventory quantity.
  * Set **unit price to 1** for all products.
  * No variants were added, but **category metafields** were included.
  * Ensured **Online Store** and **Point of Sale** sales channels were enabled.
  * Set product **Status to Active** and saved each product.
* Back in **GemPages Builder**:

  * Opened the **Template Editor**.
  * Searched for **Product List** and dragged it into the editor.
  * Under **Product Source**, clicked **Sync Products** to fetch the newly created products.
  * Clicked **Edit** and rearranged products manually by dragging them into the desired order.
* Product styling:

  * Adjusted text fonts and sizes for **price** and **compare-at price**.
  * Changed the **button color** to brown.
  * Each product card was placed inside its own row to create a bordered layout.
  * Each row had:

    * White background
    * **Border radius of 12px** under **Shape settings**
  * Removed **Variants** and **Swatches** elements since they were not configured in Shopify.
  * On hover, the product button background changed to **white** and text to **white**.
  * Under **Icon settings**, changed the cart icon to a **supermarket-style cart**.
  * Aligned the **price and compare-at price** row vertically to **Center**.
  * Updated the **line-through color** of the compare-at price to **#636363 (gray)**.

---

## **Section 3: Story Section**

* Applied **80px vertical padding** and a **very light orange background color**.
* Set a **two-column row layout**.
* Left column:

  * Added an image with **border radius of 20px**.
* Right column:

  * Added heading and paragraph text with varying sizes and colors (primarily brown and black).
  * Inserted **four stacked rows**:

    * Premium Quality
    * Authentic Craftsmanship
    * Sustainable Practices
    * Expert Curation
  * Each stacked row used a **two-column layout**:

    * Left column: emoji icons 🌱 ✨ 🎨 👑
    * Right column: **H3 heading** and paragraph text.
* Applied a **32px gap** between the two main columns.

---

## **Section 4: Testimonial Section**

* Text styling matched **Section 2**:

  * First three text elements were **center-aligned**.
* Selected a **three-column layout**.
* Each testimonial column contained:

  * Icon list with **5 orange stars** (**#e8943a**)
  * Paragraph text
  * Nested row:

    * Left column: circular profile image
    * Right column: customer name and occupation (displayed under the name)

---

## **Section 5: Contact Section**

* Left column:

  * Contained text and icon elements.
* Right column:

  * Contained a **Contact Form element**.
* Form customization:

  * Changed **Name** to **Full Name**.
  * Changed **Email** to **Email Address**.
  * Removed the **Phone field**.
  * Set name and email fields to **single-column layout** so they stack vertically.
  * Applied vertical and horizontal padding to the form row.
  * Updated placeholders:

    * Full Name: *John Doe*
    * Email Address: *[john@example.com](mailto:john@example.com)*
    * Text Area: *Tell us about your inquiry…*
  * Set input and textarea rows to **95% width**.
  * Increased text weight to **semi-bold** for darker appearance.
  * Applied margins between input fields.
  * Added a **#ccc border** and **24px border radius** to the form container.
* Section styling:

  * Light orange background
  * **80px vertical padding**
* Set the **contact form button width to 100%**.

---

## **Responsiveness (Tablet & Mobile)**

* Responsive adjustments were done **after completing the desktop layout**.
* Each main section row width was set to **90%**.
* **Hero Section**:

  * Image display was set to **NO** on mobile.
  * Text was center-aligned.
  * Buttons were centered.
  * Buttons stacked vertically with:

    * Single-column layout
    * **16px gap**
    * **100% width**
  * Hero height adjusted to approximately **46vh**.
* **Section 2 (Product List)**:

  * Layout changed from **Grid to Slider**.
  * Product title lines reduced from **2 to 1** under **Display settings**.
* Font sizes were reduced appropriately across sections for tablet and mobile.
* **Testimonial Section**:

  * Layout changed to **single column**, stacking testimonials vertically with spacing.
* **Contact Section**:

  * Left and right columns stacked vertically, with the contact form appearing below the text.
* Under **Mobile Display settings**, all layouts were set to **1 column**.

