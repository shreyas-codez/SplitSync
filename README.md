# 💸 SplitSync

### Split Smarter. Settle Faster.

SplitSync is a smart expense management and bill-splitting web application designed to simplify shared expenses among friends, students, roommates, travellers and groups.

It combines intelligent receipt scanning, item-wise expense distribution, automated calculations and settlement recommendations with a modern, responsive user interface.

🌐 **Live Demo:** [SplitSync](https://splitsync-web.vercel.app/)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Latest Features](#-latest-features)
- [Technology Stack](#-technology-stack)
- [Algorithms Used](#-algorithms-used)
- [AI and Machine Learning](#-ai-and-machine-learning)
- [System Architecture](#-system-architecture)
- [Example Workflow](#-example-workflow)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Security and Privacy](#-security-and-privacy)
- [Future Enhancements](#-future-enhancements)
- [Developer](#-developer)

---

## 🚀 Project Overview

Managing shared expenses becomes complicated when different people purchase different items, contribute unequal amounts or share only selected expenses.

SplitSync solves these problems by providing flexible expense distribution, receipt recognition and automatic settlement calculations.

### Problems Addressed

- Manual bill calculations
- Unequal expense distribution
- Confusion over individual item consumption
- Multiple people paying for the same expense
- Tracking pending payments
- Manual receipt data entry
- Rounding errors during bill splitting
- Difficulty managing group expenses

---

## ✨ Key Features

### 1. Smart Expense Splitting

- Equal expense splitting
- Custom amount splitting
- Individual expense allocation
- Item-by-item splitting
- Selected participant splitting
- Multiple payer support
- Automatic remaining amount distribution
- Manual amount locking
- Real-time calculation updates
- Tax, service charge and discount adjustments

### 2. Smart Receipt Scanner

- Image-based receipt scanning
- Optical Character Recognition (OCR)
- Automatic item name extraction
- Automatic price detection
- Quantity recognition
- Currency symbol detection
- Editable scanned items
- Filtering of unnecessary receipt information
- Rupee symbol recognition improvements
- Individual item assignment after scanning

### 3. Group Management

- Create and manage groups
- Add and remove members
- Reusable friend groups
- Group expense tracking
- Group balance calculation
- Virtual group fund management
- Group invitation support with cloud configuration

### 4. Settlement Management

- Automatic settlement suggestions
- Outstanding balance tracking
- Multiple payer calculations
- Partial payment tracking
- Payment history
- Individual contribution tracking
- WhatsApp reminder sharing
- UPI payment details support

### 5. Expense Analytics

- Personal spending overview
- Category-wise expense analysis
- Monthly spending insights
- Friend-wise spending analysis
- Pending and settled expense tracking
- Budget monitoring
- Spending limit alerts
- Expense history
- Search, filtering and sorting

### 6. Export and Backup

- Compact PDF receipt generation
- Dynamic PDF page sizing
- Excel spreadsheet export
- QR code expense summaries
- Local data backup and restoration
- Receipt attachments
- Expense records export

### 7. User Experience

- Responsive desktop and mobile layout
- Light and dark mode
- Persistent theme preferences
- Animated category-based transitions
- Custom SVG background doodles
- Interactive sidebar navigation
- Browser Back navigation
- Unsaved expense confirmation
- English and partial Hindi interface
- Undo and redo functionality

---

## 🆕 Latest Features

| Feature | Description |
|---------|-------------|
| Smart Receipt OCR | Extracts item names, quantities and prices from receipt images |
| Rupee Symbol Classifier | Helps distinguish ₹ from incorrectly recognized digits |
| Smart Item Assignment | Assigns individual items to selected group members |
| Automatic Redistribution | Distributes remaining expenses among participants |
| Amount Locking | Preserves manually fixed contributions |
| GSTIN Validator | Checks GSTIN format and checksum |
| Multi-Currency Support | Recognizes supported currencies with manual INR conversion |
| Compact PDF | Automatically adjusts receipt height according to content |
| Dark Mode | Provides a darker interface with saved preferences |
| Voice Input | Supports speech-based expense entry on compatible browsers |
| Smart Text Parsing | Converts supported natural-language expense descriptions into drafts |
| Category Animations | Displays expense-specific animated SVG illustrations |
| Recurring Expenses | Supports repeated expense generation |
| Local Account Encryption | Protects local account records using browser cryptography |
| PWA Support | Provides install metadata and cached application assets |

---

## 📂 Expense Categories

SplitSync currently supports 22 built-in expense categories.

| Category | Examples |
|----------|----------|
| Tea and Coffee | Chai, coffee, beverages |
| Snacks | Chips, biscuits, sandwiches |
| Meals | Lunch, dinner, restaurant bills |
| Cold Drinks | Soft drinks and juices |
| Desserts | Ice cream, cakes |
| Travel | Trips and flights |
| Auto / Cab | Taxi and shared rides |
| Bus / Metro | Public transportation |
| Fuel | Petrol and diesel |
| Groceries | Daily household purchases |
| Shopping | Clothing and accessories |
| Rent | Apartment rent |
| Hostel | Hostel expenses |
| Electricity | Electricity bills |
| Wi-Fi / Recharge | Internet and mobile recharge |
| Books & Stationery | Academic purchases |
| Printing | Printing and photocopy expenses |
| Movies | Cinema tickets |
| Gym & Sports | Fitness and sports expenses |
| Medical | Medicines and healthcare expenses |
| Gifts | Birthday and celebration gifts |
| Other | Miscellaneous expenses |

Users can also create custom expense categories.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|------------|---------|
| React.js 19 | Component-based user interface development |
| TypeScript | Type-safe application development |
| JavaScript | Application logic and browser interactions |
| HTML5 | Web application structure |
| CSS3 | Styling, animations and responsive layouts |
| Tailwind CSS 4 | Utility-based styling |
| Vite 6 | Development server and production build |
| Lucide React | Application icons |
| SVG | Custom illustrations and animated doodles |

### AI and Image Processing

| Technology | Purpose |
|------------|---------|
| Tesseract.js | Optical Character Recognition |
| Logistic Regression | Currency symbol classification |
| Canvas API | Image preparation and pixel extraction |
| Regular Expressions | Receipt data extraction and filtering |
| Image Feature Extraction | Character shape analysis |
| Python | Offline classifier training |
| Scikit-learn | Logistic Regression model training |
| NumPy | Numerical data processing during training |
| Pillow | Synthetic training image generation |

### Data Storage and Security

| Technology | Purpose |
|------------|---------|
| LocalStorage | Local preferences and application data |
| IndexedDB | Receipt images and file attachments |
| Web Crypto API | Local account encryption |
| AES-256-GCM | Encryption of local account records |
| PBKDF2 | Password-based encryption key derivation |
| SHA-256 | Hashing and key derivation |

### External Libraries

| Library | Purpose |
|---------|---------|
| jsPDF | Dynamic PDF receipt generation |
| SheetJS (xlsx) | Excel report generation |
| QRCode | QR code generation |
| Tesseract.js | Receipt text recognition |
| Lucide React | UI icons |
| Firebase SDK | Optional authentication, synchronization and messaging |

### Browser APIs

| API | Purpose |
|-----|---------|
| Web Speech API | Voice-based expense input |
| Contact Picker API | Contact selection on supported browsers |
| Notifications API | Local reminders |
| Canvas API | Receipt image processing |
| History API | Browser Back navigation |
| Web Crypto API | Local account security |
| Service Worker API | Application asset caching |
| Clipboard API | Copying expense summaries and GSTIN |

### Cloud Integration

The following integrations are implemented in the source code and require additional Firebase configuration.

| Technology | Purpose |
|------------|---------|
| Firebase Authentication | Cloud user authentication |
| Cloud Firestore | Cloud database and real-time synchronization |
| Firebase Cloud Messaging | Push notifications |
| Node.js | Reminder scheduling scripts |
| GitHub Actions | Optional automated reminder execution |

### Deployment

| Platform | Purpose |
|----------|---------|
| GitHub | Source code management and version control |
| Vercel | Production hosting and deployment |
| npm | Package and dependency management |
| Vite | Production asset bundling |

---

## 🧠 Algorithms Used

### 1. Equal Expense Distribution Algorithm

Divides an expense equally among selected participants.

**Formula**

```text
Individual Share = Total Amount / Number of Participants
```

Example:

```text
Total Amount = ₹1,000
Participants = 5

Individual Share = ₹1,000 / 5
                 = ₹200
```

The implementation performs calculations using integer paise to reduce floating-point rounding errors.

**Time Complexity:** O(n)

**Source:** `src/App.tsx`

**Function:** `allocateEqually()`

---

### 2. Remainder Distribution Algorithm

Handles situations where an amount cannot be divided equally into whole paise.

Example:

```text
Total Amount = ₹100
Participants = 3

Person A = ₹33.34
Person B = ₹33.33
Person C = ₹33.33

Total = ₹100.00
```

The remaining paise are distributed in participant order to preserve the exact total.

**Time Complexity:** O(n)

**Source:** `src/App.tsx`

---

### 3. Custom Expense Redistribution Algorithm

Allows users to manually assign expenses while automatically distributing the remaining balance.

**Formula**

```text
Remaining Amount = Total Amount - Fixed Amounts

Automatic Share = Remaining Amount / Automatic Participants
```

Example:

| Participant | Initial Share | Updated Share |
|-------------|--------------:|--------------:|
| A | ₹300 | ₹400 🔒 |
| B | ₹300 | ₹250 |
| C | ₹300 | ₹250 |
| Total | ₹900 | ₹900 |

If Participant B is subsequently assigned ₹300, Participant A's locked amount remains unchanged.

| Participant | Final Share |
|-------------|------------:|
| A | ₹400 🔒 |
| B | ₹300 🔒 |
| C | ₹200 |
| Total | ₹900 |

**Time Complexity:** O(n)

**Source:** `src/LocalSuite.tsx`

**Function:** `divide()`

---

### 4. Item-Based Expense Allocation Algorithm

Calculates expenses according to the items consumed by each participant.

Each item contains:

- Item name
- Unit price
- Quantity
- Category
- Assigned participants
- Allocation method

**Formula**

```text
Item Total = Unit Price × Quantity

Shared Item Cost = Item Total / Selected Participants

Individual Expense = Sum of Assigned Item Shares
```

An item can be assigned to everyone, a single person or a selected subset of participants.

**Source:** `src/App.tsx`

**Function:** `calculateBillSplit()`

---

### 5. Greedy Debt Settlement Algorithm

Uses a greedy matching approach to generate settlement recommendations between participants.

**Working Principle**

1. Calculate the total amount paid by each participant.
2. Calculate the total amount owed by each participant.
3. Determine the net balance.
4. Separate creditors and debtors.
5. Sort participants according to outstanding balances.
6. Match debtors with creditors.
7. Repeat until outstanding balances are cleared.

**Formula**

```text
Net Balance = Amount Paid - Individual Expense
```

Existing repayments are also considered when calculating remaining balances.

```text
Positive Balance → Receives Money
Negative Balance → Pays Money
Zero Balance     → Settled
```

**Pseudocode**

```text
Sort debtors by outstanding debt
Sort creditors by outstanding credit

i = 0
j = 0

While debtors and creditors remain:

    amount = min(debtor[i].debt, creditor[j].credit)

    Record payment from debtor[i] to creditor[j]

    debtor[i].debt -= amount
    creditor[j].credit -= amount

    If debtor[i].debt == 0:
        i++

    If creditor[j].credit == 0:
        j++
```

**Sorting and Matching Complexity:** O(n log n)

**Auxiliary Space Complexity:** O(n)

This algorithm generates efficient settlement suggestions without guaranteeing the mathematically minimum number of transactions.

**Source:** `src/App.tsx`

**Functions:**

- `generateSmartSettlements()`
- `multiSettlement()`

---

### 6. Largest Remainder Method

Used for proportional expense adjustments and accurate financial rounding.

This method is useful for distributing:

- Taxes
- Service charges
- Discounts
- Additional expenses
- Proportional adjustments

**Working Principle**

1. Calculate each participant's proportional share.
2. Round down each calculated share.
3. Calculate the remaining paise.
4. Sort fractional remainders in descending order.
5. Distribute the remaining paise according to the largest remainders.

**Formula**

```text
Proportional Share =
(Individual Weight / Total Weight) × Adjustment Amount
```

**Time Complexity:** O(n log n)

**Source:** `src/App.tsx`

**Function:** `allocateProportionally()`

---

### 7. GSTIN Checksum Validation

SplitSync includes GST Identification Number validation using a rule-based checksum algorithm.

The validation process includes:

- 15-character length validation
- Standard GSTIN structural validation
- Alphanumeric pattern matching
- Base-36 character conversion
- Alternating multiplication factors
- Check digit calculation
- Checksum comparison

**Time Complexity:** O(1), because GSTIN has a fixed length.

A successful checksum confirms structural consistency. Official registration status must be verified through the GST portal.

**Source:** `src/receipt.ts`

**Functions:**

- `detectGSTIN()`
- `gstCheck()`

---

### 8. Rule-Based Text Parsing

Regular expressions and pattern matching are used to extract structured information from receipt text and expense descriptions.

Example input:

```text
240 pizza with Aman and Aditi
```

Extracted information:

```json
{
  "title": "pizza",
  "amount": "240",
  "category": "Meals",
  "friends": ["Aman", "Aditi"]
}
```

The application supports selected English and Hinglish expense patterns.

**Sources:**

- `src/V6.tsx`
- `src/receipt.ts`
- `src/LocalSuite.tsx`

---

## 🤖 AI and Machine Learning

### 1. Optical Character Recognition

SplitSync uses Tesseract.js to recognize text from receipt images directly inside the browser.

### OCR Processing Pipeline

```mermaid
flowchart TD
    A[Upload Receipt Image] --> B[Image Preparation]
    B --> C[Canvas Processing]
    C --> D[Tesseract OCR]
    D --> E[Character Bounding Boxes]
    E --> F[Currency Symbol Classification]
    F --> G[Text Cleaning]
    G --> H[Item and Price Extraction]
    H --> I[Editable Item List]
    I --> J[Participant Assignment]
    J --> K[Expense Calculation]
    K --> L[Settlement Suggestions]
```

The receipt parser attempts to identify:

- Item names
- Unit prices
- Quantities
- Line totals
- Currency symbols
- GSTIN

It filters common non-item information such as:

- Restaurant addresses
- Invoice numbers
- Phone numbers
- Customer details
- Payment references
- Tax summary rows
- Subtotals and grand totals

---

### 2. Custom Rupee Symbol Classification Model

A custom machine learning classifier was developed to address incorrect recognition of the Indian Rupee symbol.

For example, a receipt containing ₹75 may be incorrectly recognized as 275 by the OCR engine.

### Model Details

| Parameter | Description |
|-----------|-------------|
| Algorithm | Logistic Regression |
| Learning Type | Supervised Learning |
| Classification Type | Binary Classification |
| Training Data | Synthetic character images |
| Font Variations | 146 fonts used during dataset generation |
| Training Samples | 13,572 |
| Held-out Samples | 3,510 |
| Feature Grid | 10 × 12 |
| Input Features | 120 |
| Activation Function | Sigmoid |
| Training Environment | Python |
| Inference Environment | TypeScript / Browser |

### Training Process

1. Generate synthetic character images using different fonts.
2. Introduce variations in size, rotation, cropping and blur.
3. Generate positive samples containing the ₹ symbol.
4. Generate negative samples containing visually similar characters.
5. Extract pixel-density features.
6. Train a Logistic Regression classifier using Scikit-learn.
7. Export the trained model weights.
8. Perform inference directly inside the browser.

### Mathematical Model

```text
Z = W₁X₁ + W₂X₂ + ... + W₁₂₀X₁₂₀ + b
```

The sigmoid function converts the weighted input into a classification score.

```text
P = 1 / (1 + e^(-Z))
```

Where:

- X represents extracted image features.
- W represents trained model weights.
- b represents the bias.
- P represents the classification score.

### Prediction Logic

```text
If classification score >= 0.99:
    Recognize candidate character as ₹

Otherwise:
    Preserve the original OCR result
    Flag selected uncertain predictions for review
```

The classifier supplements the OCR engine. Real-world accuracy depends on receipt quality, font style, lighting and image resolution.

The repository contains the trained inference weights. The original synthetic dataset and offline training script are not included.

**Source Files:**

- `src/rupee.ts`
- `src/rupeeWeights.ts`
- `src/receipt.ts`

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[React and TypeScript Interface]

    B --> C[Expense Management]
    B --> D[Receipt Scanner]
    B --> E[Account Management]

    D --> F[Tesseract OCR]
    F --> G[Logistic Regression Classifier]
    G --> H[Receipt Parser]
    H --> C

    C --> I[Bill Calculation Engine]
    I --> J[Expense Allocation]
    J --> K[Greedy Settlement Engine]

    K --> L[Dashboard and Analytics]
    K --> M[PDF Excel and QR Export]

    E --> N[Web Crypto API]
    N --> O[LocalStorage]

    C --> P[IndexedDB Attachments]

    B -. Optional .-> Q[Firebase Authentication]
    Q -.-> R[Cloud Firestore]
    R -.-> S[Firebase Cloud Messaging]
```

---

## 💡 Example Workflow

Consider five friends visiting a restaurant.

### Step 1 — Scan the Receipt

| Item | Quantity | Unit Price | Total |
|------|---------:|-----------:|------:|
| Pizza | 2 | ₹250 | ₹500 |
| Momos | 3 | ₹100 | ₹300 |
| Coffee | 2 | ₹50 | ₹100 |
| **Total** | | | **₹900** |

### Step 2 — Assign Items

| Item | Participants |
|------|--------------|
| Pizza | A, B, C, D, E |
| Momos | A, B, C |
| Coffee | D, E |

### Step 3 — Automatic Expense Calculation

| Person | Pizza | Momos | Coffee | Total |
|--------|------:|------:|-------:|------:|
| A | ₹100 | ₹100 | ₹0 | ₹200 |
| B | ₹100 | ₹100 | ₹0 | ₹200 |
| C | ₹100 | ₹100 | ₹0 | ₹200 |
| D | ₹100 | ₹0 | ₹50 | ₹150 |
| E | ₹100 | ₹0 | ₹50 | ₹150 |
| **Total** | **₹500** | **₹300** | **₹100** | **₹900** |

### Step 4 — Automatic Settlement

Assuming Person A paid the entire ₹900 bill:

| From | To | Amount |
|------|----|-------:|
| B | A | ₹200 |
| C | A | ₹200 |
| D | A | ₹150 |
| E | A | ₹150 |

Person A receives ₹700 after accounting for their own ₹200 expense.

---

## 📁 Project Structure

```text
SplitSync/
│
├── public/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── manifest.webmanifest
│   ├── sw.js
│   └── push/
│       └── firebase-messaging-sw.js
│
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── V6.tsx
│   ├── LocalSuite.tsx
│   ├── Cloud7.tsx
│   ├── Live.tsx
│   ├── Doodles.tsx
│   ├── categories.ts
│   ├── receipt.ts
│   ├── rupee.ts
│   ├── rupeeWeights.ts
│   ├── billPdf.ts
│   ├── localAccount.ts
│   ├── push.ts
│   └── style.css
│
├── scripts/
│   └── send-due-reminders.mjs
│
├── .github/
│   └── workflows/
│       └── due-reminders.yml
│
├── .env.example
├── .gitignore
├── firebase.json
├── firestore.rules
├── firestore.indexes.json
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
├── vite.preview.config.ts
├── vercel.json
└── README.md
```

### Source Code Responsibilities

| File | Responsibility |
|------|----------------|
| `App.tsx` | Main application, routing, bill calculations and settlements |
| `main.tsx` | React application entry point |
| `V6.tsx` | Landing page, dashboard, templates and text parsing |
| `LocalSuite.tsx` | Expense editor, OCR integration, custom splitting and exports |
| `Cloud7.tsx` | Optional cloud collaboration and shared groups |
| `Live.tsx` | Real-time collaborative expense tables |
| `Doodles.tsx` | SVG illustrations and category transitions |
| `categories.ts` | Expense category definitions |
| `receipt.ts` | Receipt parsing, currency detection and GSTIN validation |
| `rupee.ts` | Image feature extraction and classifier inference |
| `rupeeWeights.ts` | Trained Logistic Regression model parameters |
| `billPdf.ts` | Dynamic PDF layout and receipt generation |
| `localAccount.ts` | Local authentication and encrypted storage |
| `push.ts` | Optional Firebase push notification integration |
| `style.css` | Responsive design, themes and animations |
| `sw.js` | Application caching and service worker functionality |
| `firestore.rules` | Firebase database access rules |
| `vercel.json` | Deployment configuration |

---

## ⚙️ Installation

### Prerequisites

- Node.js 22
- npm
- Git
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/SplitSync.git
```

### 2. Navigate to the Project

```bash
cd SplitSync
```

### 3. Install Dependencies

```bash
npm ci
```

### 4. Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### 5. Generate Production Build

```bash
npm run build
```

The production files will be generated inside the `dist` directory.

---

## ☁️ Firebase Configuration

Firebase configuration is optional for local usage.

To activate cloud functionality:

1. Create a Firebase project.
2. Register a web application.
3. Enable the required authentication providers.
4. Create a Cloud Firestore database.
5. Configure and review Firestore security rules.
6. Copy `.env.example` to `.env.local`.
7. Add the Firebase web configuration.

```env
VITE_FIREBASE_CONFIG={"apiKey":"","authDomain":"","projectId":"","appId":"","messagingSenderId":""}

VITE_FCM_VAPID_KEY=
```

Rebuild the application after configuring environment variables.

Never expose private service account credentials through frontend environment variables.

---

## 🔐 Security and Privacy

SplitSync includes the following local account protection mechanisms.

- AES-256-GCM encryption
- PBKDF2 password-based key derivation
- SHA-256 hashing
- 600,000 PBKDF2 iterations
- Random cryptographic salts
- Encrypted local account records
- Browser-based receipt processing
- Input and expense validation

### Current Storage Behaviour

- Local accounts are stored within the current browser.
- Local account passwords cannot be recovered through email.
- Guest data and preferences use separate browser storage.
- Receipt attachments are stored using IndexedDB.
- Clearing browser storage may permanently remove local records.
- Exported files and all browser storage areas are not covered by account encryption.

---

## 🌍 Supported Currencies

| Currency | Code | Symbol |
|----------|------|--------|
| Indian Rupee | INR | ₹ |
| US Dollar | USD | $ |
| Euro | EUR | € |
| British Pound | GBP | £ |
| UAE Dirham | AED | د.إ |
| Japanese Yen | JPY | ¥ |

Foreign currency conversion currently requires a manually entered exchange rate.

---

## 📱 Platform Compatibility

| Platform | Support |
|----------|---------|
| Windows | Responsive Web Application |
| macOS | Responsive Web Application |
| Linux | Responsive Web Application |
| Android | Mobile Browser |
| iOS | Mobile Browser |
| Tablet | Responsive Layout |

Camera access, voice recognition, contact selection, notifications and installation capabilities depend on browser and device support.

---

## 🧪 Testing and Validation

The application includes calculation tests and validation logic for:

- Equal expense distribution
- Custom expense distribution
- Item-wise expense allocation
- Multiple payer calculations
- Tax and discount adjustments
- Rounding consistency
- Settlement calculations
- Invalid expense detection
- Unassigned item detection

Additional development testing has covered:

- Receipt text extraction
- Currency symbol recognition
- Rupee classifier inference
- GSTIN checksum validation
- Local account creation and login
- Dark mode persistence
- Back navigation
- Dynamic PDF generation

The built-in calculation tests are available through the **QA & Docs** section.

---

## 📊 Feature Implementation Status

| Feature | Status |
|---------|--------|
| Equal splitting | ✅ Implemented |
| Custom splitting | ✅ Implemented |
| Item-wise splitting | ✅ Implemented |
| Multiple payer support | ✅ Implemented |
| Greedy settlement algorithm | ✅ Implemented |
| OCR receipt scanning | ✅ Implemented |
| Custom ML currency classifier | ✅ Implemented |
| GSTIN checksum validation | ✅ Implemented |
| PDF and Excel export | ✅ Implemented |
| Dark mode | ✅ Implemented |
| Expense analytics | ✅ Implemented |
| Local encrypted accounts | ✅ Implemented |
| Responsive UI | ✅ Implemented |
| Vercel deployment | ✅ Live |
| Firebase authentication | ⚙️ Configuration required |
| Cloud synchronization | ⚙️ Configuration required |
| Real-time group collaboration | ⚙️ Configuration required |
| Background push notifications | ⚙️ Configuration required |
| Automatic live exchange rates | 📌 Planned |
| Automated payment verification | 📌 Planned |

---

## 🔮 Future Enhancements

- Improved receipt recognition using real-world training data
- Advanced expense categorization using machine learning
- Automatic currency exchange rate integration
- Cross-device synchronization
- Google authentication
- Real-time collaborative bill editing
- Advanced spending predictions
- Intelligent budget recommendations
- Multi-language support
- Native Android and iOS applications
- Automated payment reconciliation
- Improved offline synchronization
- Automated recurring payment reminders

---

## 📚 Technologies and References

The following technologies and libraries are used in the development of SplitSync.

| Resource | Official Website |
|----------|------------------|
| React | https://react.dev |
| TypeScript | https://www.typescriptlang.org |
| Vite | https://vite.dev |
| Tailwind CSS | https://tailwindcss.com |
| Tesseract.js | https://github.com/naptha/tesseract.js |
| Scikit-learn | https://scikit-learn.org |
| NumPy | https://numpy.org |
| Pillow | https://python-pillow.org |
| Firebase | https://firebase.google.com |
| jsPDF | https://github.com/parallax/jsPDF |
| SheetJS | https://sheetjs.com |
| Lucide Icons | https://lucide.dev |
| QRCode | https://github.com/soldair/node-qrcode |
| Vercel | https://vercel.com |
| MDN Web APIs | https://developer.mozilla.org/en-US/docs/Web/API |

---

## 🎯 Learning Outcomes

This project demonstrates practical applications of:

- Data Structures and Algorithms
- Greedy Algorithms
- Machine Learning
- Logistic Regression
- Image Processing
- Optical Character Recognition
- Pattern Matching
- Financial Calculation Techniques
- Web Development
- Responsive UI/UX Design
- Browser-Based Cryptography
- Database Management
- Cloud Integration
- Software Engineering
- Version Control and Deployment

---

## 👨‍💻 Developer

### Shreyas Shree

B.Tech Computer Science and Engineering  
KIIT University  
Batch of 2028

**Areas of Interest**

- Artificial Intelligence
- Machine Learning
- Data Structures and Algorithms
- Software Development
- Intelligent Web Applications

---

## 🌐 Live Application

**Experience SplitSync:** [https://splitsync-web.vercel.app](https://splitsync-web.vercel.app)

---

## ⭐ Support

If you find this project useful, consider giving the repository a star.

Suggestions, feedback and improvements are always welcome.

---

<div align="center">

### SplitSync

**Split Smarter. Settle Faster.**

Developed with ❤️ by Shreyas Shree

</div>
