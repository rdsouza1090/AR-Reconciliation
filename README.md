# Subway AR Reconciliation

The Accounts Receivable Reconciliation board for every tender, April to November 2026 (FY 2026-27), with the issue register. It's a static site: one self-contained HTML page with no server, database or build step. It's hosted on Azure Static Web Apps behind Microsoft sign-in.

## Repository layout
```
subway-ar-reconciliation/
├── README.md
├── .gitignore
└── app/
    ├── index.html                 the AR board (9.5 MB, self-contained)
    ├── denied.html                shown to signed-in users without access
    └── staticwebapp.config.json   access rules (Microsoft sign-in + invited role)
```

## Files
- `app/index.html`: the AR Reconciliation board (9.5 MB, self-contained).
- `app/denied.html`: the page shown to someone who signs in without an invitation.
- `app/staticwebapp.config.json`: access rules. Every page needs sign-in with a Microsoft account plus the `arviewer` role, which you give by invitation.

## A. Put the files on GitHub (about 5 minutes, browser only)
1. Go to github.com and sign in, or create a free account.
2. Click **New repository**.
   - Name: `ar-reconciliation`
   - Visibility: **Private**, because the board holds company figures.
   - Click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip the package on your PC and open the `subway-ar-reconciliation` folder. Select **app**, **README.md** and **.gitignore** and drag them into the upload box together. Drag the app folder itself, not just its contents.
5. Click **Commit changes**.

## B. Create the Static Web App in Azure (about 5 minutes)
6. Go to portal.azure.com, then **Create a resource**, search **Static Web App**, and click **Create**.
7. On the **Basics** tab:
   - Subscription: your company subscription
   - Resource group: **Create new**, `rg-ar-recon`
   - Name: `subway-ar-recon`
   - Plan type: **Free**
   - Deployment source: **GitHub**. Click **Sign in with GitHub** and authorise Azure.
   - Organization: your GitHub account
   - Repository: `ar-reconciliation`
   - Branch: `main`
   - Build presets: **Custom**
   - App location: `/app`
   - Api location: leave empty
   - Output location: leave empty
8. Click **Review + create**, then **Create**. Wait about 2–3 minutes.
9. In GitHub, open the repository's **Actions** tab. Wait for the run to show a green tick.

## C. Give people access
10. In Azure, open the Static Web App and go to **Settings**, then **Role management**, then **Invite**.
    - Authorization provider: **Microsoft Entra ID**
    - Invitee details: the person's work email
    - Domain: the app's default `…azurestaticapps.net` address
    - Role: `arviewer` (exactly this spelling)
    - Invitation expiration: 24 hours or more
11. Click **Generate** and copy the link. Send it to the person; they open it once and sign in with that same email.
12. Invite yourself first and test. The Free plan allows 25 invited users.

## D. Open the board
13. In Azure, go to **Overview** and copy the **URL**. That is the board's address.
14. Anyone without an invitation is sent to Microsoft sign-in, then sees "You don't have access yet".

## E. Monthly update
15. In GitHub, open the **app** folder, click **Add file**, then **Upload files**, and upload the new `index.html` with the same name.
16. Click **Commit changes**. The site updates by itself in about 2 minutes.

## Alternative: deploy without GitHub (needs Node.js on your PC)
- In Azure, create the Static Web App with Deployment source **Other**.
- Open the app's **Overview**, click **Manage deployment token**, and copy the token. Keep it private.
- In a command prompt inside the unzipped folder, run:
  `npx @azure/static-web-apps-cli deploy ./app --deployment-token <TOKEN> --env production`

## Notes
- On the Free plan, any Microsoft account can reach the sign-in page, but only invited people see the board.
- To allow sign-in from your company's Microsoft accounts only, with no per-person invitations, use the Standard plan (about $9 a month) with custom Microsoft Entra ID authentication.
- To make the board public instead, delete `staticwebapp.config.json`. Not recommended for this data.

## Data in this version (3 Dec 2026)
- **September and October:** full order-level reconciliation for Swiggy, Zomato, Ownly, card, UPI, cash, ODC and bank.
- **April–August:** DSR-level issues by store. These are cash shortages, card and UPI shortages (with PhonePe and other UPI credits counted) and DSR Summary errors, raised with the same rules as October. Order-level matching for these months isn't built yet.
- **November:** void bills awaiting approval (11–20 Nov).

## Notes on Azure
- Azure adds its own deploy file (`.github/workflows/azure-static-web-apps-….yml`) to the repository when you connect it in step 7. Leave it there.
- Keep the repository **private**.
