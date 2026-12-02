# UDIR – Universal Digital Identity Reader

Product website (concept stage). Static, no build step:

- `index.html` – main page (Hero, Product, Benefits, Use cases, Integration, Specifications, FAQ, Contact)
- `privacy-policy.html` – Privacy Policy (customer draft; text in [brackets] still has to be filled in)
- `specifications.html` – older standalone specifications page, no longer linked from the main page
- `uc-*.webp` – use-case photos and three-step infographics
- `product.webp`, `benefit-device*.webp`, `step-*.webp`, `doc-*.webp`, `eudi-mark.webp` – section images
- `UDIR_Technical_Datasheet_Rev08.pdf`, `UDIR_Technical_Specifications_Rev09.pdf` – downloadable documents

- Brand: Midnight Blue #102B50, Royal Blue #2455A6, Steel Blue #8CA9CC, Titanium Silver #C4CDD8, white; fonts Space Grotesk + DM Sans
- The hero has two layouts for review (switcher in the bottom-left corner, or `?hero=a` / `?hero=b`). Remove the `#rv` block once the customer has chosen.
- Three.js r128 is loaded from cdnjs; fonts from Google Fonts
- The contact form is a preview only and is not connected to a mail service yet; email and phone in the contact section are placeholders
