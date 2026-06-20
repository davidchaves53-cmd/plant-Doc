# 🌿 PlantCare AI: Complete Plant & Cannabis Diagnostics Tracker

PlantCare AI is an all-in-one assistant designed to help you care for, diagnose, and maintain your plants. From common houseplants to specialized cannabis cultivation, this app provides actionable care plans, identifies pest infestations, and protects your household pets by checking plant toxicity.

## ✨ Core Features

### 🏡 Houseplant Care & Maintenance
*   **Instant Diagnostics:** Upload photos or describe symptoms to identify diseases early.
*   **Custom Care Plans:** Get tailored schedules for watering, lighting, and soil requirements.
*   **Pest & Bug Infestation Control:** Identify common pests (spider mites, fungus gnats) and get organic or chemical treatment steps.
*   **General Maintenance:** Tracking logs for repotting, pruning, and seasonal adjustments.

### 🐾 Pet Safety & Toxicity Checker (Crucial Feature)
*   **Animal Safety Alerts:** Instantly checks if a plant is toxic or safe for dogs, cats, and other household animals.
*   **Symptom Warnings:** Provides information on what to look for if an animal accidentally ingests a toxic plant.

### 🍁 Advanced Cannabis Cultivation Suite
The app includes a dedicated engine built specifically for cannabis growers, tracking micro-environments and sensitive conditions:
*   **Fungal Detection:** Specialized identification for high-risk issues like Powdery Mildew and Bud Rot (Botrytis).
*   **pH & Nutrient Tracking:** Monitor runoff pH, PPM, and EC levels to prevent nutrient lockouts.
*   **Advanced Pest Management:** Targets cannabis-specific pests like fungus gnats, thrips, and root aphids.
*   **Deficiency Guides:** Visual and textual guides for Nitrogen, Phosphorus, Potassium, and Cal-Mag deficiencies.

---

## 🛠️ Local Installation & Setup

Since this project has been migrated away from cloud hosting, you can run it locally on your computer.

### Prerequisites
*   [Node.js](https://nodejs.org) OR [Python](https://python.org) *(Keep whichever one applies to your project code)*

### Setup Instructions
1.  **Clone the repository:**
    ```bash
    git clone https://github.com
    cd YOUR_REPO_NAME
    ```

2.  **Configure environment variables:**
    Create a `.env` file in the root folder and add any required API keys or secrets that were previously stored in your hosting dashboard:
    ```env
    API_KEY=your_secret_key_here
    PORT=3000
    ```

3.  **Install dependencies & run:**
    *   *For Node.js apps:*
        ```bash
        npm install
        npm start
        ```
    *   *For Python apps:*
        ```bash
        pip install -r requirements.txt
        python main.py
        ```

---

## 📋 File Cleanup Notes (Post-Migration)
This codebase was originally structured for a cloud-IDE environment. The following files are deprecated and can be safely ignored or deleted during local deployment:
*   `.replit`
*   `replit.nix`
