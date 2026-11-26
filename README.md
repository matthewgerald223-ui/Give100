# Give100

**Give100** is a community-driven Nigerian micro-relief and starter-business support platform built to create an everyday safety net for emergency aid and small-business startup capital through collective `₦100` contributions.

## Vision & Purpose
Everyday Nigerians often face sudden emergencies or need modest starter capital to launch or grow a small hustle/business—such as petty trade, foodstuffs, soap/detergent production, or starter tools. **Give100** pools small, regular contributions from many community members so real people can get meaningful support without putting an unsustainable burden on any single person.

## How Give100 Works

### 1. Pre-Launch Phase (Setup & Readiness)
- During pre-launch, users register on the platform, complete verification/KYC checks, and fund their inbuilt wallets with an initial deposit (typically `₦1,000–₦2,000`).
- **Deductions are strictly paused during pre-launch.** No `₦100` wallet deductions happen until official go-live.

### 2. Inbuilt Wallet & Weekly Deduction Cap
- Every participant uses an inbuilt pre-funded wallet.
- Each active contribution deduction is **`₦100`**.
- **Weekly Cap:** A user can have a **maximum of 2 deductions (`₦200` total) per week**. Once a user hits 2 deductions in a week, they are automatically skipped for further deductions until the next weekly cycle.

### 3. Beneficiary Cooldown Rule (90 Days)
- After a beneficiary receives funding through the platform, there is a mandatory **90-day (3-month) cooldown period** before they are eligible to request support again.
- This keeps support fair and helps spread relief and starter capital across more members of the community.

### 4. Donor Badges
Contributors earn recognition milestones as they participate consistently:
- **Badge 1:** Unlocked at **`1` contribution** (`₦100`).
- **Badge 2:** Unlocked at **more than `70` contributions (`71+` contributions)**, recognizing long-term commitment over time.

### 5. Throughput & Request Matching
- Requests are matched to eligible donors who still have open weekly deduction slots (`< 2` deductions this week) and sufficient wallet balance.
- Funding targets and daily/weekly waves are structured so the pool supports steady, realistic impact over time.

## Technical Architecture & Security
- **Core Stack:** **Firebase** (Authentication, Firestore, Cloud Functions, and Security Rules) hosted in this repository (`Give100`).
- **Server-Side Enforcement:** Wallet balances, weekly deduction limits (`max 2/week`), `90-day` beneficiary cooldown checks, and badge unlocks (`1` and `71+`) are enforced on the backend using atomic transactions (`runTransaction`) rather than trusting client-side code.
- **Access Control:** Firebase Security Rules prevent unauthorized reading or tampering with user balances, deduction counts, cooldown timestamps, or badges.

## Team & Collaboration Workflow
- **Builders & Product Lead:** You and your co-founder building and testing the platform together with AI technical assistance.
- **Repo Discipline:** Keep `main` clean, use clear commit messages, never commit secret keys or `.env` files, and test rules/flows thoroughly before opening wider access.
