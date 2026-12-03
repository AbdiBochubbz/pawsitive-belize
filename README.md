# Pawsitive Belize

Pawsitive Belize is a web prototype for a cat rescue concept in Belmopan, Cayo District, Belize. It has two parts:

- **Public site** (`index.html`): visitors browse resident cats, read their stories, save cats, try a simulated sponsorship, and submit a practice adoption application.
- **Staff portal** (`admin.html`): shelter staff use a kanban board to move cats from intake, through medical and meal tracking, to the public listing, and to review adoption requests.

This is a course prototype. The cats, stories, facilities, and visiting hours are sample content. Nothing is sent to a server, no payment is processed, and no account is required.

## Where to open the prototype

The prototype runs in a web browser. You do not need to install any software.

- Public site: [https://abdibochubbz.github.io/pawsitive-belize/](https://abdibochubbz.github.io/pawsitive-belize/)
- Staff portal: [https://abdibochubbz.github.io/pawsitive-belize/admin.html](https://abdibochubbz.github.io/pawsitive-belize/admin.html)

The public header and footer link to the staff portal. The staff portal links back to the public site.

## Installation requirements

None for the hosted prototype. Open either link above in a current browser (Chrome, Edge, Firefox, or Safari).

To keep a copy on your computer:

1. On the [GitHub repository](https://github.com/AbdiBochubbz/pawsitive-belize), choose **Code**, then **Download ZIP**, and unzip it.
2. Open `index.html` in your browser. Open `admin.html` for the staff portal.

The files are plain HTML, CSS, and JavaScript. There is no build step, database, or server to set up. A local file server is optional. It is only useful if a browser restricts saved data when pages are opened directly from disk.

## Operating instructions

### Public site

1. Open the public site.
2. Under **Resident cats**, filter by **All cats**, **Ready to adopt**, **Needs care**, **Kitten nursery**, or **In foster**. You can also search by name, breed, story, or Belmopan area, or filter by rescue area.
3. Choose **View profile** to read a cat's story and care details.
4. Use the heart on a cat card to save it. Open **Saved cats** in the header to see saved cats, or to sponsor them together.
5. Choose **Sponsor $15** on a card, or **Open donation** in the care fund section. Pick an amount and a payment method (DigiWallet, Belize Bank, or Card), then confirm. This is simulated. Nothing is charged.
6. From a cat profile, choose **Adoption application**. Use a fictional display name and response, check the acknowledgement, and submit. This is a practice form, not a real application.
7. Choose **Staff portal** in the header or footer to open the staff board.

### Staff portal

1. Open the staff portal. The board has three columns:
   - **1. Intake queue**
   - **2. Medical and meal tracking**
   - **3. Ready and public listing**
2. On a cat card, choose **Advance** to move it to the next column, or **Back** to move it to the previous column.
3. Choose **New intake** to register a cat. You can add a name, breed, gender, age, rescue area, photo, medical notes, a weekly meal or care-fund goal, profile tags, and a short story.
4. Choose **Edit record** to change those details, set the board column, update the care-fund amounts, and check **List this cat on the public site** so the cat appears for visitors.
5. For a photo, use **Upload photo** (JPEG, PNG, or WebP, up to 8 MB) or **Take photo** if the device and browser allow the camera.
6. When a visitor submits a practice adoption application, the cat's card shows **Adoption request received**. Open that notice to read the request, then mark it reviewed.
7. Choose **Reset sample data** to restore the original six sample cats in this browser.

## Limitations

- There is no server or shared database. Cats, saved cats, simulated donations, and adoption requests are stored only in this browser's `localStorage`.
- Opening the site in another browser or on another device starts again from the six sample cats. Clearing the browser's site data also resets it.
- Donations and sponsorships are simulated. No money is collected, and the payment-method choice is visual only.
- Adoption applications are practice submissions stored in the same browser. They are not sent to the rescue, and they are not a real application.
- The staff portal has no login. Anyone who can open `admin.html` can change the sample records in that browser.
- **Take photo** depends on the device and browser allowing camera access. If it is blocked, use **Upload photo**.
- Photos must be JPEG, PNG, or WebP and no larger than 8 MB. SVG files are not accepted.
- Sample content, including facilities and visiting hours, is for the prototype and is not an official rescue record.

## Contributors

- Abdi B.
- Ian R.
- George A.

Class: Human Computer Interface
Class ID: CMPS3141