# User Manual

## Purpose
Welcome to the Upcore Nexus User Manual! This guide explains how to install, configure, and use the Upcore Nexus Chrome Extension. 

Upcore Nexus is a helpful tool that lives in your browser's side panel. It allows you to easily collect job vacancies, company details, and professional profiles from websites like LinkedIn and Indeed, and securely send them to your central database with just a few clicks.

## Content
1. [Installing the Extension (Developer Mode)](#1-installing-the-extension-developer-mode)
2. [Configuring Entra ID (Azure AD) Authentication](#2-configuring-entra-id-azure-ad-authentication)
3. [Getting Started & Logging In](#3-getting-started--logging-in)
4. [Scraping Job Vacancies](#4-scraping-job-vacancies)
5. [Using the LinkedIn Session](#5-using-the-linkedin-session)
6. [Adding a New Job Board (Advanced)](#6-adding-a-new-job-board-advanced)
7. [Frequently Asked Questions (FAQs)](#7-frequently-asked-questions-faqs)

---

### 1. Installing the Extension (Developer Mode)
To use the extension before it is published to the Chrome Web Store, you must load it as an "unpacked" extension.

1. Open Google Chrome and type `chrome://extensions/` in the address bar.
2. In the top right corner, toggle the switch to turn on **Developer mode**.
3. Click the **Load unpacked** button that appears in the top left.
4. Select the folder on your computer that contains the extension files (specifically, the folder containing the `manifest.json` file).
5. The Upcore Nexus extension will now appear in your list of extensions. Click the puzzle piece icon next to your address bar and "pin" it for easy access.

![Image1](./Image1.png)

---

### 2. Configuring Entra ID (Azure AD) Authentication
The main UpcoreNexus Chrome Extension is already registered in Microsoft Entra ID (Client ID: `64abcefa-b960-4672-a587-2ad3b3538b0c`). However, because you installed the extension locally in Developer Mode, it has generated a unique ID on your computer. You just need to add your local extension's redirect URI to the existing Azure app registration so it is allowed to log in.

1. First, find your local redirect URI: open the background service worker console, and run this command: `chrome.identity.getRedirectURL()` (you probably need to enable pasting). It will output a URL that looks like this: `https://[personalToken].chromiumapp.org/`. Copy this URL.
![Image2](./Image2.png)
![Image3](./Image3.png)
2. Go to the **Azure Portal** and navigate to **Microsoft Entra ID**.
3. Go to **App registrations** and select the existing application named **UpcoreNexus Chrome Extension**.
4. In the left menu, click on **Authentication**.
5. Click **Add Redirect URI** and select **Single-page application**
![Image4](./Image4.png)
![Image5](./Image5.png)
6. Paste the redirect URI you copied in Step 1.
7. Click **Configure** at the bottom of the page. Your local extension is now authorized to authenticate!

![Image6](./Image6.png)

---

### 3. Getting Started & Logging In
Before you can send any data, you need to log in to the extension.

1. Open the Upcore Nexus extension. It will open in the **Side Panel** on the right side of your browser screen.
2. Click on the **"Inloggen"** (Login) tab at the top right of the extension menu.
3. Click the blue **"Inloggen met Entra Id"** button.
4. A Microsoft login window will pop up. Sign in with your company credentials.
5. Once successful, the status will change to a green dot saying *"Je bent succesvol ingelogd!"* (You are successfully logged in).

![Image7](./Image7.png)
![Image8](./Image8.png)

---

### 4. Scraping Job Vacancies
You can use the **Menu** tab to quickly grab job vacancies from supported websites (like Indeed).

1. Go to a job board website and search for vacancies.
2. Open the **"Menu"** tab in the Upcore Nexus extension.
3. The extension will automatically detect if the page is supported. If it is, the status will turn green and say *"Vacaturepagina gedetecteerd"*.
4. You will see a preview of the found data in the **"Gevonden data"** (Found data) box.
5. Click the blue **"Data verzenden"** (Send Data) button to securely upload the jobs to the database.
6. If the page loads new jobs while you scroll, you can click **"Data verversen"** (Refresh Data) to make the extension look for new items.

![Image9](./Image9.png)
---

### 5. Using the LinkedIn Session
LinkedIn works a bit differently. Because it contains both Companies and People, we have a dedicated **"LinkedIn sessie"** tab for it.

**To save a LinkedIn Profile (Person):**
1. Navigate to a person's LinkedIn profile.
2. Open the **"LinkedIn sessie"** tab. The status should say *"Person pagina gedetecteerd"*.
3. Click the **"Data Ophalen"** (Fetch Data) button. 
4. The extension will read the profile. A pop-up might appear asking which of their past companies you also want to save. Check the boxes you need and click **"Data ophalen"**.

**To save a LinkedIn Company:**
1. Navigate to a company's LinkedIn page. **Important:** You must click on their **"About"** (Info) tab so the extension can read their website and headquarters details.
2. Click **"Data Ophalen"** in the extension.

**Reviewing and Sending:**
- As you browse LinkedIn and click "Data Ophalen", the extension builds a shopping cart of Companies and Persons.
- You can review your list in the extension. You can click on items to expand their details or click "Delete" to remove them.
- When you are ready, click **"Data verzenden"** to upload everything at once.

![Image10](./Image10.png)
![Image11](./Image11.png)

---

### 6. Adding a New Job Board (Advanced)
If you visit a job board that the extension doesn't recognize yet, you can teach the extension how to read it using the **"Bron toevoegen"** (Add Source) tab.

1. Go to the new job website.
2. Open the **"Bron toevoegen"** tab and click **"Voeg deze bron toe"** (Add this site) to pre-fill the website's name.
3. Fill in the specific CSS Selectors (the HTML "addresses" for the job title, company name, etc.). 
4. If you don't know what CSS Selectors are, click the **"ⓘ Wat betekenen de selectors?"** link for a detailed, beginner-friendly guide.
5. Click **"Bron opslaan"** (Save Source). The extension will now be able to read jobs from this website!

![Image12](./Image12.png)

---

### 7. Frequently Asked Questions (FAQs)

**Q: I clicked "Data verzenden" but I got a red error saying "Je bent niet ingelogd!"**
**A:** Your login session might have expired. Go to the "Inloggen" tab and sign in with Microsoft again.

**Q: Why does the LinkedIn tab say "Open de About pagina van het bedrijf"?**
**A:** LinkedIn hides important company info (like the website link and phone number) on the main page. You have to click the "About" or "Info" tab on the company's LinkedIn profile before the extension can fetch the full data.

**Q: How do I know my data was sent successfully?**
**A:** After clicking send, look at the "Info" box at the bottom of the extension. It will turn green and say "Succes" with the number of items successfully placed in the queue.